---
name: onboarding-project-builder
description: Turn everything a new SalesPortl account build depends on into an Onboarding project on the task board, one task per owner setup step with a walkthrough the account's AI assistant uses to guide the owner in chat.
version: 0.1.0
tags: [account-build, salesportl, onboarding, tasks, knowledge-base]
---

## Purpose
Leave no gaps between what was built and what the owner must do for it to work. The owner gets one checklist, can do each step alone, and can ask the account's assistant to walk them through any of it.

## Use when
- `account-build-router` reaches the onboarding step (always runs, after every build step).
- The build changed and new owner steps appeared.

## Required inputs
- The Build Manifest: every built part and the owner setup it depends on.
- The sub-account id.

## Safety/authority
- Tasks describe steps; they don't do them. Nothing is bought, connected or activated by this skill.
- Walkthroughs point to where in the account the owner does each step, in plain words; they never ask the owner to paste a password or key into a chat.

## Workflow
1. **Collect owner items** from the Build Manifest. Typical ones, only when the build uses them:
   - connect an email account or sending domain (email steps, email channel)
   - buy a phone number and complete texting registration (text steps, texting agent)
   - buy or port a number and route it to the answering agent (call agent)
   - fill in each global variable (business name, phone, hours, links, and the rest)
   - connect a calendar, set hours and staff, activate booking pages
   - connect a payment integration, set invoice details
   - add the domain, swap placeholder copy and images, publish the site and forms
   - connect social and review profiles (social or review workflows)
   - invite team members (team roles in workflows)
   - add the API key for each pre-installed connector
   - review and activate each agent and workflow
2. **Order them** so each task's dependencies come first (a number before texting registration, texting registration before activating text workflows).
3. **Create the project:** `create_project` named "Onboarding", then `create_tasks`, one per item, each with: what it unlocks, where to do it, the steps, and how to check it worked.
4. **Walkthrough docs:** save one short doc per task, or one onboarding guide, in the account's library (`save_library_file`), and give it to the assistant's knowledge (`configure_agent_knowledge` where an agent serves the owner) so the assistant can guide the owner step by step; the onboarding guide skill from `niche-skill-creator` uses these docs. Confirm which store the account's assistant reads before relying on it.
5. Check every Build Manifest dependency has a task. Fill the Account Guide section.

## Output format
```
- Project: Onboarding (id)
- Tasks: order → title → unlocks → where (ids)
- Walkthrough docs: names, where saved, assistant access
- Dependencies without a task: none | list
```

## Quality checks
- Every manifest dependency maps to exactly one task.
- Order respects dependencies.
- Each task says how the owner knows it worked.
- No task asks for a secret in chat.

## Related skills
account-build-router, crm-buildout, automation-buildout, agent-and-connector-setup, niche-skill-creator, account-qa-handoff, client-onboarding-plan
