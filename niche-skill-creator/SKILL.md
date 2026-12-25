---
name: niche-skill-creator
description: Create the niche-specific skills a new SalesPortl account's AI assistant needs, inside that sub-account, from its Build Spec and build, so they ride along when the account becomes a snapshot.
version: 0.1.0
tags: [account-build, salesportl, skills, niche, snapshot, assistant]
---

## Purpose
Give the account's own AI assistant skills written for this niche and this build: how the business runs inside the account, how to guide the owner through onboarding, and how to handle the niche's recurring work. The skills are created in the sub-account itself, so a snapshot of a niche sandbox carries them to every business that receives it, and each new niche adds to the set.

## Use when
- `account-build-router` reaches the niche skills step (always for a template sandbox; for a client spin-up only when asked).
- A niche sandbox changed and its skills need to match the build again.
- Not for writing skills for the agency's own skill packs.

## Required inputs
- Approved Build Spec, Build Manifest and Account Guide from the build so far.
- The sub-account id.
- Optional: a niche skill pack you have access to, read as reference for the niche's language, offers, seasonality and compliance. Nothing is copied from another business.

## Safety/authority
- Skills describe and guide; they never tell the assistant to send, publish, buy, activate or delete without the owner's approval.
- Facts come from the Build Spec or the owner; anything else is a question for the owner, not a claim.
- No secrets, client data or personal data in any skill.
- Keep the set small; one skill per real job.

## Workflow
1. **Find where skills live in this account.** In the sub-account, read `get_assistant_setup_context` (what the assistant has, including existing skills and subagents). Skills are created through the account's own assistant or its settings; record which path this account uses.
2. **Choose the skills from the build**, only those the build needs:
   - **Account operator** (always): what each pipeline or job board, form, workflow and agent in this account is for, the daily routine, and which tool to use for each task.
   - **Onboarding guide** (always): walks the owner through the Onboarding project in order, explains why each task matters, and checks each one off with them.
   - **Niche workflows** (when the Build Spec lists them): one skill per recurring niche job the account supports, such as job dispatch and scheduling, quotes and follow-up, memberships or renewals, review and referral asks.
   - **Customer conversations** (when the account has a customer-facing agent): the niche's common questions, the business's voice, what to hand off.
3. **Write each skill** in one consistent shape: name, one-line description with when to use it, purpose, steps, the SalesPortl tools each step uses, what needs the owner's approval, and what to ask when a fact is missing. Use `{{global.<key>}}` names for business facts instead of fixed values.
4. **Create them in the sub-account** through the path found in step 1, named `<niche>-<job>` so they read clearly in the assistant and in a snapshot's item list. Save the source of each to the account's library (`save_library_file`) so a person can read and edit it.
5. **Check them:** ask the assistant a sample request for each skill and confirm it picks the right one and follows the approval rules. Fix and re-check once.
6. Add the skills to the Build Manifest and to the snapshot item list (type: skill), and fill the Account Guide section.

## Output format
```
- Where skills live in this account: ...
- Skills created: name → job → tools used → approvals required
- Library copies: file names
- Check results: sample request → skill picked → pass/fix
- Added to snapshot item list: yes
```

## Quality checks
- Every skill maps to something the build contains or the Build Spec lists.
- Business facts use global variable names, not fixed values.
- Approval rules match the rest of the build.
- The assistant picks the right skill for each sample request.

## Related skills
account-build-router, business-discovery-intake, onboarding-project-builder, agent-and-connector-setup, account-qa-handoff
