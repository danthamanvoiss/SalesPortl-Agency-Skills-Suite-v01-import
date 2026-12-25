---
name: automation-buildout
description: Build the workflows, workers and scheduled tasks a new SalesPortl account needs across the flywheel (lead routing, nurture, outreach, follow-up, reviews, referrals, win-back), left switched off until onboarding.
version: 0.1.0
tags: [account-build, salesportl, workflows, automation, workers]
---

## Purpose
Turn the business's described sales process and after-sale steps into automations that run for every lead and customer, so the owner repeats what works without doing it by hand.

## Use when
- The Build Spec lists any workflow, worker or scheduled task.
- After `crm-buildout` (pipelines, fields and tags exist to key off).

## Required inputs
- Approved Build Spec: sales process stages and triggers, channels, flywheel needs.
- Ids of the pipelines, tags, forms, bookables and email designs built so far.
- The sub-account id.

## Safety/authority
- Every automation is built off. No activation, send, call or enrollment during a build.
- No message goes to real contacts in tests; use a test contact.
- Workers and scheduled tasks can't be created through `run_in_sub_account`; the sub-account's own assistant creates them, and copies arrive disabled in a snapshot anyway.

## Workflow
1. **Read the platform's options before writing:** `search_workflow_capabilities`, then `get_workflow_capability_docs` for every trigger and step you will use. `get_completion_requirements` with `agent_workflow`.
2. **Map automations to the spec**, only where the business needs them:
   - Attention and communication: new-lead routing and tagging by source, speed-to-lead reply, nurture for leads not ready, outreach sequences when the business sells outbound.
   - Conversion: stage-change follow-ups along the sales process, booking confirmations and reminders, quote and invoice follow-ups, no-show rebooking.
   - Leverage: post-service check-in, review request after satisfaction is confirmed, referral ask, loyalty or win-back.
   - Repeat: the scheduled or event triggers that keep each loop running.
3. **Build** each with `create_agent_workflow`, then `test_agent_workflow` on a test contact. Leave it inactive.
4. **Workers and scheduled tasks:** write their instructions and hand them to the sub-account's assistant to create (`create_worker`, `create_scheduled_task`); record that they are disabled.
5. **Dependencies:** for each automation, note what it needs to work and add an owner item: a text step needs a phone number and texting registration; an email step needs a connected email or sending domain; a call step needs a number; a review step needs review profiles; a team step needs invited users.
6. Run `verify_artifact` on each workflow to completion stage. Fill the Account Guide section and the Build Manifest.

## Output format
```
- Workflow: name → trigger → steps → stage it serves (A/C/C/L/R8) → status off (id)
- Workers / scheduled tasks: handed to account assistant (disabled)
- Test results: ...
- Owner items added: ...
```

## Quality checks
- Each automation traces to a spec line and a stage.
- Every channel used has a matching owner item.
- Nothing active; tests used a test contact.
- Capability docs were read for every trigger and step.

## Related skills
account-build-router, crm-buildout, service-and-payment-setup, agent-and-connector-setup, onboarding-project-builder, salesportl-mcp-operator
