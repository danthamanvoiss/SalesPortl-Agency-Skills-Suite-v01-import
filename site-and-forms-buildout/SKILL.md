---
name: site-and-forms-buildout
description: Build the attention and lead-capture side of a new SalesPortl account from the Build Spec: lead forms, a demo site or funnel with placeholder copy, service content and email designs, all unpublished.
version: 0.1.0
tags: [account-build, salesportl, website, funnel, forms, email-design]
---

## Purpose
Give the account the pages and forms that turn attention into leads, in the shape this business gets its leads, so it is usable on day one and easy for the owner to make their own.

## Use when
- The Build Spec lists lead capture, a site or funnel, service pages or email designs.
- Skip with a reason when leads arrive only by walk-in or phone and the spec lists no page.

## Required inputs
- Approved Build Spec (how leads and attention come in, the offer, the sales process's first step).
- Global variable keys from `crm-buildout`, so copy uses `{{global.<key>}}` where the editor supports it [check each editor before relying on it].
- The sub-account id; calls run through `run_in_sub_account`.

## Safety/authority
- Nothing is published: no `publish_site`, `publish_form` or domain change during a build.
- Copy is placeholder or general to the niche; no invented claims, prices, reviews or credentials.
- Images must be licensed (stock tools or generated); never copied from another business.

## Workflow
1. **Read first:** `list_websites`, `list_forms`, `get_funnel_design_guide`; `get_completion_requirements` with `website` and `email_design` to ask everything in one round.
2. **Lead forms** (`list_form_resources`, `get_form_element_docs`, `create_form_from_plan`): one per lead entry point in the spec (quote request, booking request, contact, sign-up), mapped to the contact fields and tags from `crm-buildout`.
3. **Site or funnel** (`create_website` or `create_funnel`, then `patch_website_file` or `update_funnel`): pages the business needs to win attention and convert: home, services, the main conversion page, contact. Use a brief and wireframe first when the structure is unclear (`web-design-brief-builder`, `landing-page-wireframe-draft`).
4. **Service content** (`create_cms_collection`) when the business has many services or locations.
5. **Email designs** (`create_email_design`) for the messages the workflows will send, written to the business's voice with placeholders.
6. Run `verify_artifact` on each to completion stage (not publish). Append owner items to the Build Manifest: add the domain, swap placeholder copy and images, approve and publish.
7. Fill the Account Guide section.

## Output format
```
- Forms: name → fields → tags (ids)
- Site or funnel: pages (id), unpublished
- CMS collections / email designs: ...
- verify_artifact: result per item
- Owner items added: ...
```

## Quality checks
- Each form maps to fields and tags that exist.
- Nothing published.
- No invented claims or prices.
- Placeholders are obvious and listed for onboarding.

## Related skills
account-build-router, crm-buildout, automation-buildout, web-design-brief-builder, landing-page-wireframe-draft, landing-page-cro-review, salesportl-mcp-operator
