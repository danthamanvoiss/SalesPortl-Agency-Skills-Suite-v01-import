---
name: account-build-router
description: Route a SalesPortl account build (a niche template sandbox for a snapshot, or a new client sub-account) through discovery, setup and handoff, one step at a time.
version: 0.1.0
tags: [core, routing, account-build, salesportl, sub-account, snapshot]
---

## Purpose
Run a whole SalesPortl sub-account build from an empty account to a finished, self-explaining account: understand the business first, then build only the parts it needs, then hand it off. Works for two modes:
- **Template sandbox:** an agency-owned sub-account built for a niche, later turned into a snapshot by a person.
- **Client spin-up:** a new sub-account set up for one client, by the agency or an authorized reseller.

## Use when
- Someone asks to build, spin up or set up a SalesPortl sub-account, a niche sandbox, or an account that will become a snapshot.
- A build is in progress and the next step is unclear.
- Not for daily work inside an existing account (use `dgtldash-tools-router` or `salesportl-mcp-operator`).

## Required inputs
- Mode (template sandbox or client spin-up) and the niche or business [ask if unknown].
- Who approves the Build Spec and each go-live.
- For a client spin-up: the client's own answers, or permission to research them.

## Safety/authority
- Build only inside the target sub-account. Never build in the agency's own account, and never copy anything out of another client's account; another account may be read only to understand a repeated workflow pattern, with approval.
- Nothing is bought during a build: no phone numbers, domains, ad spend or paid plans. Those become owner tasks.
- Nothing customer-facing goes live (publish, activate, send) without a named approval.
- Creating and applying the snapshot is a person's step; this collection ends at a handoff note.

## Workflow
1. Confirm the mode, the niche or business, and the approver. Run `whoami` (agency connection).
2. Always start with `business-discovery-intake`. No build step runs until its Build Spec is approved.
3. Route the approved Build Spec in this order, skipping any step the spec marks "not needed":
   1. `sub-account-spin-up` (always, unless the sub-account already exists)
   2. `crm-buildout` (always: fields, global variables, pipelines or job boards)
   3. `service-and-payment-setup` (when the spec lists bookings, resources, walk-in handling, invoices, products or subscriptions)
   4. `site-and-forms-buildout` (when the spec lists lead capture, a demo site, a funnel or email designs)
   5. `automation-buildout` (when the spec lists any workflow, worker or scheduled task)
   6. `agent-and-connector-setup` (when the spec lists an AI agent or a pre-installed connector)
   7. `niche-skill-creator` (always for a template sandbox; for a client spin-up only when asked)
   8. `onboarding-project-builder` (always)
   9. `account-qa-handoff` (always, last)
4. Each step appends to the Build Manifest: what it built (with ids) and what the owner must set up for it to work.
5. When an answer is missing mid-build, ask once, record it in the Build Spec, and continue. When a step's tool is unavailable through the agency connection, hand that step to the sub-account's own AI assistant and record it.

## Output format
```
- Mode: template sandbox | client spin-up
- Account: name and id (or not created yet)
- Build Spec status: draft | approved (by, date)
- Steps: done / next / skipped (reason)
- Waiting on: approval | answer | owner
- Next step prompt: ...
```

## Quality checks
- Discovery ran first and its spec was approved before any write.
- Every built part traces to a Build Spec line.
- Skipped steps carry a reason.
- No purchase, send, publish or activation ran without approval.

## Related skills
agency-router, business-discovery-intake, sub-account-spin-up, crm-buildout, service-and-payment-setup, site-and-forms-buildout, automation-buildout, agent-and-connector-setup, niche-skill-creator, onboarding-project-builder, account-qa-handoff, salesportl-mcp-operator
