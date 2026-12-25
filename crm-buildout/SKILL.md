---
name: crm-buildout
description: Set up the CRM side of a new SalesPortl account from the Build Spec: global variables, contact fields, tags, pipelines or job boards, and saved views, created from scratch in the sub-account.
version: 0.1.0
tags: [account-build, salesportl, crm, global-variables, custom-fields, pipelines, custom-objects]
---

## Purpose
Shape the account around how this business sells and delivers: the fields it collects, the stages work moves through, and the values the owner fills once at onboarding. Nothing is borrowed from another account; the definitions live in the Build Spec and are created here.

## Use when
- `account-build-router` reaches the CRM step (always runs).
- The Build Spec's sales process or operating model changed after the CRM was built.

## Required inputs
- Approved Build Spec (sales process, operating model, what the business collects).
- The sub-account id; all calls run through `run_in_sub_account`.

## Safety/authority
- Reuse before create: read what exists first and never duplicate a field, tag, pipeline or object type.
- Global variables get placeholder values only; real values are the owner's onboarding task.
- Name everything in the business's own words.

## Workflow
1. **Read first:** `get_global_variable_context`, `list_contact_fields`, `list_pipelines`, `list_custom_objects`, `list_contact_views`.
2. **Global variables** (`create_global_variable`, string type with a placeholder value): the business facts that messages, agents, pages and workflows reuse, for example business name, phone, email, address or service area, hours, booking or quote link, review link, owner first name. Add pipeline-type or sender-type variables only once those exist. Record each `{{global.<key>}}` in the Build Manifest as an onboarding item.
3. **Contact fields** (`create_custom_field`, then `update_contact_layout`): only what the business collects to sell or deliver (from discovery), each with a reason. Dropdowns use the business's own options.
4. **Tags** (`create_tags`): lead source, interest and lifecycle tags the workflows will key off.
5. **Where work moves:**
   - Deals moved by salespeople → `create_pipeline` with the stages from the sales process, in order, named as the business names them.
   - Jobs dispatched to people in the field → a job board as a custom object linked to customers (`create_custom_object_type`, `link_custom_object_contacts` once records exist), with stages from schedule to done and fields for address and travel distance where the business routes by location.
   - Both, when the business sells and then delivers jobs.
6. **Saved views** (`create_contact_view`): the daily lists the team works from (new leads, follow-ups due, open jobs).
7. Fill the CRM section of the Account Guide and append ids and owner items to the Build Manifest.

## Output format
```
- Global variables: key → placeholder → used by
- Contact fields: label → type → why
- Tags: ...
- Pipelines / job boards: name → stages
- Views: ...
- Owner items added to the Build Manifest: ...
```

## Quality checks
- Stages match the business's described sales process.
- No field, tag, pipeline or object duplicates an existing one.
- Every global variable is listed for onboarding.
- Field count stays small; each field has a reason.

## Related skills
account-build-router, business-discovery-intake, automation-buildout, onboarding-project-builder, crm-workflow-blueprint, salesportl-mcp-operator
