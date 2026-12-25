---
name: sub-account-spin-up
description: Create the SalesPortl sub-account for a build (an agency-owned niche sandbox or a client account), name it so anyone can tell what it is, and start its Account Guide.
version: 0.1.0
tags: [account-build, salesportl, sub-account, snapshot, setup]
---

## Purpose
Give every build a clean, separate sub-account so template and client work never mix with the agency's own account, and make the account legible to anyone who opens it later.

## Use when
- `account-build-router` reaches the spin-up step with an approved Build Spec.
- Not when the sub-account already exists (record its id and move on).

## Required inputs
- Mode: template sandbox (agency-owned, no client, no plan charge) or client spin-up (the client's package).
- Account name: the niche name or a branded niche name (template), or the client's business name.
- Owner email given by a person [never compose one], and for a client spin-up the package.

## Safety/authority
- Creating a sub-account needs a person's approval of the name, owner email and package.
- Template sandboxes use `for_main_account: true` so there is no plan charge; client accounts use the package the person names. Never substitute a paid package.
- Check for an existing account first; never create a duplicate.

## Workflow
1. `whoami` to confirm the agency account; `list_sub_accounts` with the intended name to rule out a duplicate.
2. Ask for approval of name, owner email and, for clients, package.
3. `create_sub_account`: template → `for_main_account: true`, `company_name` = account name; client → the named package.
4. Confirm it appears in `list_sub_accounts`; record its id in the Build Manifest.
5. From here, run build tools inside it with `run_in_sub_account` (sub-account, tool, arguments). Check the first line of each answer names this sub-account. Workers, scheduled tasks and the sub-account's own assistant can't be run this way; those steps go to the sub-account's assistant.
6. Start the **Account Guide** in the sub-account's library (`save_library_file`): what this account is (mode, niche or client), who built it and when, the Build Spec link, and an empty section per build step. Every later step fills its section.

## Output format
```
- Sub-account: name, id, mode, package or for_main_account
- Duplicate check: none found | existing id used
- Account Guide: saved (file name)
- Next step: crm-buildout
```

## Quality checks
- No duplicate sub-account was created.
- Name tells a stranger what the account is.
- Owner email came from a person.
- The Account Guide exists before the next step.

## Related skills
account-build-router, business-discovery-intake, crm-buildout, account-qa-handoff, salesportl-mcp-operator
