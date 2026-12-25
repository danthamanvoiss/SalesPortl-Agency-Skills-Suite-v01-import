---
name: prospect-b2c-local-business-export
description: Pull a targeted local-business lead list (restaurants, cafes, salons, gyms and similar) from Prospect's Find B2C local businesses tool through the browser: search by business type, country and city, save leads into a named list, and download the CSV.
version: 0.1.0
tags: [tools-and-products, prospecting, lead-generation, prospect, browser-use, local-businesses, b2c, export]
---

## Purpose
Pull a targeted list of local businesses (restaurants, cafes, pizzerias, salons, barbershops, gyms, dentists and similar independents) out of Prospect's "Find B2C local businesses" tool using its flow verified live on 2026-12-15/16. This is the local-business sibling of `prospect-browser-use-company-export`, which covers B2B companies only.

## Use when
- A lead list of local consumer-facing businesses is needed for a city or region, by business type.
- The user wants enriched local-business leads (phone, email) rather than company-firmographics data.

## Required inputs
- Business type keyword (for example "restaurant", "pizzeria", "hair salon"), country, and city or region.
- The named list to save into, and where to save the downloaded file.
- Sign-in details held in a saved login or environment, and a browser tool.

## Safety/authority
- Run `dgtldash-capability-check` first (browser tool, credentials, subscription).
- Only use the search, save, lists and download flows. Do not open billing, plan, subscription, or settings pages.
- Saving a lead triggers a paid-style unlock (phone lookup plus email search). Confirm before bulk saving or running the one-by-one automation saver, and state the intended count before starting.
- Exports contain business contact data: save them where the user said, keep them out of public repos, and keep each export as its own raw file rather than merging into a master without approval.

## Workflow
1. Sign in at the product's login page (email and password), open the dashboard, then Enrichment -> Find B2C local businesses. The search page lives under the enrichment suite alongside Find Contacts, Find B2B companies and Convert names to domains.
2. Fill the form in this order: TYPE OF LOCAL BUSINESS (for example "restaurant"), COUNTRY (type-to-filter, for example "United States"), then a city/region field appears (type-to-filter, for example "Portland, OR, United States"). Do not accept the region default silently: it can be an unrelated city.
3. Click Search businesses. Results render as cards, about 20 per page, with numeric pagination.
4. Choose or create the destination list FIRST (niche plus city, for example "Restaurants - Portland OR") in the list selector on the search form. Leads compile into whatever list is selected at save time; if nothing is chosen they accumulate in the account's Default list, which mixes everything.
5. Enrich a lead by clicking its "Save this lead (unlock phone + search email)" button. The button flips to a saved state and cannot be double-saved. Only saved leads carry email and phone data downstream.
6. For bulk, the page offers a one-by-one automation saver. Confirm scope and spend with the user before running it.
7. Open "My lists (leads saved)": each list row shows counts for Prospects, Emails, Phones and Websites, with "View the data", "Download" and "Transfer data to campaigns".
8. Click Download on the target list. The CSV lands in the browser's download folder with no prompt. If the file cannot be found on disk, the signed download URL appears in browser history in the form `/api-product/download-report-local-businesses/<id>/csv`.
9. Check the file: row count against what was saved, how many rows carry an email and a phone.
10. Report counts and next steps (segmentation, icebreakers, campaign transfer).

## What testing showed (2026-12-15/16)
- Search "restaurant" + United States + "Portland, OR, United States" returned 20 cards per page across 9 pages (about 180 businesses in the search).
- Enrichment is per-lead: unsaved rows export with business name, category and location only; saved leads were the only ones with an email and phone in the export. In a 45-row city cut, 5 saved leads had emails and 40 unsaved rows had none.
- The export CSV holds: business name, latitude/longitude, address, website, phone, emails, review count/rating, and social profile links (Facebook, Instagram, Twitter, LinkedIn, YouTube).
- The search page re-renders continuously and element references go stale between actions. Snapshot and act in one atomic batch; if a reference misses once, re-snapshot and retry once, then stop and report instead of retry-looping.
- A "View all tutorials" popup can overlay the form area and swallow clicks until dismissed; close it before working the form.
- The city/region dropdown may not expose its options to browser automation; type-to-filter inside the dropdown's own search box works, with the real screen as fallback.
- Plural vs singular search terms change results: "food carts" returns pods and food halls (Cartopia, Hawthorne Asylum, Pine Street Market); "food cart" mixes in individual carts. Single-establishment queries ("pizzeria") return single-establishment results.
- The per-lead email search scrapes the business website and can return junk such as npm package names or placeholder addresses. Filter those before counting an email as usable.
- In a 37-row Portland food-cart cut, saving every result yielded 12 phones and 6 usable emails (about 1 in 3 contactable).

## Output format
```
- Selection: business type / country / city
- Results seen vs leads saved (and into which list)
- Rows with email / phone in the export
- File location and issues found
- Suggested next step
```

## Quality checks
- A named list was used (not the Default list by accident).
- Saved-lead count matches the export row count for that list.
- Junk emails (npm names, placeholders) filtered before counting.
- No credentials or personal data appear in the report.

## Related skills
dgtldash-capability-check, prospect-browser-use-company-export, prospect-list-segmentation, prospect-source-tracing, prospect-api-playbook, prospecting-router