---
name: account-qa-handoff
description: Check a finished SalesPortl account build end to end, complete its Account Guide, and hand it off with a snapshot item list (template sandbox) or a client handoff (client spin-up).
version: 0.1.0
tags: [account-build, salesportl, qa, handoff, snapshot]
---

## Purpose
Prove the build matches its spec, leave an account anyone can open and understand without context, and hand the next step to the person who owns it.

## Use when
- `account-build-router` reaches the last step.
- A person asks whether a build is ready to snapshot or hand over.

## Required inputs
- The Build Spec, Build Manifest and Account Guide.
- The sub-account id and the approver.

## Safety/authority
- This skill reads and reports; it doesn't publish, activate or apply anything.
- Creating and applying the snapshot is a person's step (`create_snapshot`, `apply_snapshot` need their approval and are not run here).

## Workflow
1. **Verify every artifact:** `verify_artifact` on each site, form, workflow and agent at completion stage; `run_account_audit` (deterministic) on the sub-account.
2. **Trace:** every Build Spec component is built or skipped with a reason; every built part is in the manifest; every manifest dependency has an onboarding task (`list_projects`, `list_tasks`); the account's niche skills exist and match the build.
3. **Fix or flag:** fix small gaps through the owning step; anything else becomes an open item for the approver.
4. **Finish the Account Guide** (`save_library_file`): what the account is, how the business works (short), each area and what's in it, what is off and why, the Onboarding project, open items. A stranger should be able to work in the account from this page alone.
5. **Hand off:**
   - Template sandbox: list the snapshot items by type and name (pipelines, custom fields, global variables, tags, forms, websites or funnels, calendars, workflows, agents, subagents, workers, scheduled tasks, dashboards, skills), note what arrives disabled, and hand it to the person who creates the snapshot.
   - Client spin-up: hand the Onboarding project and Account Guide to the client owner; pair with `salesportl-account-handoff` and `client-onboarding-plan` when the agency manages the account.
6. Write general lessons (what worked, what to ask earlier) where the agency keeps its working knowledge, without any client data.

## Output format
```
- verify_artifact: pass/fail per item
- Account audit: summary
- Trace: spec components built / skipped / missing
- Onboarding coverage: complete | gaps
- Account Guide: saved
- Handoff: snapshot item list | client handoff
- Open items for the approver: ...
```

## Quality checks
- No item called done without a passing check.
- Every dependency has an onboarding task.
- The Account Guide reads on its own.
- Snapshot creation left to a person.

## Related skills
account-build-router, onboarding-project-builder, niche-skill-creator, salesportl-account-handoff, client-onboarding-plan, release-readiness-check, salesportl-mcp-operator
