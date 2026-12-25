---
name: prospect-api-playbook
description: Prospecting skill for finding and enriching leads with Prospect (a dgtldash.com product): company enrichment, email finding and verification, and suppression, read-only first.
version: 0.4.0
tags: [tools-and-products, prospecting, lead-generation, prospect, enrichment, email, api]
---

## Purpose
Guide safe, efficient use of Prospect (the outreach and enrichment product) for enriching companies, finding and verifying emails, and managing suppression. Works through Prospect's API today and through its MCP tools when they are connected.

## Use when
- A lead list needs company enrichment, email discovery, or email verification.
- An address must be suppressed or unsubscribed across campaigns.

## Required inputs
- The leads or domains to process and what outcome is wanted.
- Confirmation that Prospect access is configured. If it is not, use `dgtldash-product-access-setup` first.
- For any write action: the exact records and an explicit approval.

## Safety/authority
- Credentials live in a secret or the tool connection, never in chat, files, logs, or examples. If a key is exposed anywhere, treat it as compromised and rotate it.
- Use the endpoint host and tool names shown in your own Prospect account; do not guess them.
- Read-only actions first (enrich company, extract emails from URLs, verify email) on a small sample before batches.
- Write or outreach actions (adding contacts, sending, unsubscribing, stopping sends) need explicit user approval for the specific records, and suppression requests are honored immediately.
- Do not log full responses that contain personal data.

## Product map (verified 2026-12-15)
- Web app: prospect.dgtldash.com (login at /login with email and password). The dashboard "All software" page groups every tool.
- ENRICHMENT suite: Find Contacts (upload a company list, get contacts with emails and phones, with per-company caps and title filters), Find B2B companies (Company Explorer: export companies by country, industry and size), Find B2C local businesses (local independents by business type, country and city; see `prospect-b2c-local-business-export`), Convert names to domains (clean company-name lists into domains before enrichment).
- DATA EXTRACTOR: Extract LinkedIn (browser extension harvests emails and phones from LinkedIn, including Premium and Sales Navigator, into lists; also extracts from any browsed website) and Extract Emails (email, phone and social extractor from a list of websites).
- EMAIL DISCOVERY: Find Emails (domains registered that day, for fresh-domain leads) and Build Emails (construct addresses from first name, last name and company).
- EMAIL VERIFY: address classification before outreach.
- CAMPAIGNS: Send Emails (sequences and newsletters; lists move into campaigns via "Transfer data to campaigns").
- Also present: CRM and API/Webhooks sections.
- Lists ("My lists") are where saved leads compile. Each list shows Prospects / Emails / Phones / Websites counts and supports view-as-table, CSV download, and transfer to campaigns. A Default list accumulates everything unless a named list is selected at save time; prefer named lists per niche and city so exports come out pre-segmented.

## Browser-use notes (2026-12-15)
- The enrichment-suite search pages re-render continuously; element references go stale between browser actions. Snapshot and act in one atomic batch; if a reference misses once, re-snapshot and retry once, then stop and report instead of retry-looping. A wrong click on a shifting page can navigate away from the form.
- A "View all tutorials" popup can overlay the form area and swallow clicks until dismissed; close it before working the form.
- Downloads land in the browser's download folder with no prompt; if a file cannot be found on disk, the signed download URL is recoverable from browser history.

## What testing showed (2026-10-22)
- Treat Prospect as a low-priority, low-cost first pass. It is free to call but its coverage is partial, so run it before paid sources and fall through to them for the rest.
- Company enrichment returns the people it has on file for a domain (with business emails, titles, LinkedIn URLs and the company's email pattern). In a 60-lead test of small-business owners, about half the domains had any people and about a quarter yielded the target person's email by name match. The email pattern was often known even when the person was not, which lets you build candidate addresses to verify elsewhere.
- Website extraction returns social links, phones and emails from a site, but is noisy (placeholder emails, junk phone numbers). Filter it and treat results as unverified. A dead site returns an error line ahead of the data.
- The email check only classifies business vs disposable. It does not prove a mailbox exists, so use a real verifier before any send.
- Responses come back as HTTP 200 even on errors and the success flag can be true on an error message. Check for the data you expect, not the status.
- Send an ordinary User-Agent header; the default of some HTTP libraries is blocked.
- Credits can run out: after about 470 enrichment calls one account started returning "You don't have anymore credits, please upgrade to use more." (HTTP 200, in the event field) and was still blocked hours later. Confirm the account's real allowance before a large batch, stop on the first credits message rather than retrying, and use one probe call per retry.
- Rate limits are undocumented. Drip-feed: about one call per second, chunks of 50 to 100, and stop on any error or slowdown. No throttling appeared in 60 calls at that pace.
- Match people by first and last name, and keep the matched address in a separate enrichment file rather than overwriting the source list.

## What testing showed (2026-12-15)
- An active browser session against the live app confirmed the product map above. In-app per-lead saving (not the API) is what unlocks phone and email for local-business leads; unsaved search results export without contact data.

## Workflow
1. Confirm access (check for a key, API connection, or Prospect tool; if none is available, do not guess or fabricate results: offer `dgtldash-product-access-setup` (or sign-up at dgtldash.com) and continue the rest of the task with the data the user has) and pick 3 to 5 sample records.
2. Run read-only calls on the sample (small test list first, then drip-feed larger batches) and review the results for quality and gaps.
3. Check response shape and failures, then size the full batch and ask for approval.
4. Run the batch in controlled chunks, saving results alongside the original records without overwriting them.
5. Verify emails before any outreach list is built; route failures to a review list.
6. Report what was enriched, what failed, and what needs a decision.

## Output format
```
- Task and sample result
- Counts: processed / enriched / verified / failed
- Issues and gaps
- Actions awaiting approval
```

## Quality checks
- Sample was reviewed before the batch ran.
- No credentials appear in any output.
- Original data is preserved and writes were approved.

## Related skills
dgtldash-product-access-setup, prospecting-router, prospect-b2c-local-business-export, prospect-browser-use-company-export, prospect-list-segmentation, prospect-source-tracing, email-deliverability-checklist