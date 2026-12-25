---
name: business-discovery-intake
description: Learn how a business drives business, sells and serves its customers through simple questions grouped by flywheel stage, then write the Build Spec an account build follows.
version: 0.1.0
tags: [account-build, discovery, intake, salesportl, sub-account, snapshot]
---

## Purpose
Understand the business before anything is built: how it gets attention, talks to people, closes customers and keeps them coming back. The answers decide which SalesPortl parts the account needs. Nothing is chosen from a fixed list of business types; every component traces to an answer.

## Use when
- `account-build-router` starts a build (always the first step).
- A build's Build Spec needs changing because the business works differently than assumed.

## Required inputs
- The niche (template sandbox) or the client business (client spin-up).
- Who answers: the owner, the agency, or research only [mark answers from research as unconfirmed].
- Optional: a niche pack's setup guide or market playbook, read as reference only.

## Safety/authority
- Ask simple questions; don't interrogate. Batch what's missing into one list.
- Research answers stay `unconfirmed` until a person confirms them.
- Another client's account may be read only to understand a repeated workflow pattern, with approval; never copy its content, contacts or copy.
- Discovery writes nothing in SalesPortl except the Build Spec file once a sub-account exists.

## Workflow
1. **How does the business drive business?** Pick what fits, more than one if needed, and confirm:
   - a shop or location people walk into
   - a service delivered at a location people visit (walk-in first, some bookings)
   - a local service that goes to the customer across a service area
   - a professional service sold to other businesses
   - a consumer service people sign up for
   - a contracted service driven by sales teams and outreach
2. **How do leads and attention come in?** Foot traffic, website traffic, search and maps, referrals, social, ads, cold outreach, events. Where does each lead land today?
3. **The sales process:** "How would you describe your sales process? What steps or stages are in it, and what happens at each stage?" Record each stage, who acts, and what triggers the next one.
4. **The operating model.** Ask, never assume: contracts or agreements; quotes and invoices, products, subscriptions or walk-in payment; bookings, rentals, classes or none; a team or a solo operator; phone answering, call routing or telemarketing; dispatch of jobs to people in the field (job board, travel distance) or deals moved by salespeople; admin workflows.
5. **Walk the flywheel** and note what each stage needs:
   - **A (attention, awareness, audience, affinity):** who the customers are, how the business gets noticed, what it wants more of.
   - **C (communication, channels, connections):** channels customers use, messages that go out, warm or cold approach, who answers and how fast.
   - **C (conversion):** the sales process from step 3, how payment happens.
   - **L (leverage):** after the sale: delivery, check-ins, reviews, referrals, loyalty, upsells.
   - **R8 (repeat):** which steps must run for every lead and customer without a person.
6. **Write the Build Spec:** one line per component: what to build, the answer it comes from, and the build step that owns it (`crm-buildout`, `service-and-payment-setup`, `site-and-forms-buildout`, `automation-buildout`, `agent-and-connector-setup`). Mark steps not needed, with the reason. List open questions.
7. Send the spec for approval. After approval, save it in the sub-account's library (`save_library_file`) once the account exists.

## Output format
```
# Build Spec — <niche or business>   mode: template | client   status: draft | approved (by, date)
## How it drives business
## Leads and attention
## Sales process (stage → who → what happens → next trigger)
## Operating model
## Flywheel needs (A / C / C / L / R8)
## Components (component → source answer → owning step)
## Not needed (step → reason)
## Open questions
```

## Quality checks
- Every component traces to an answer, not to a business-type assumption.
- The sales process is in the business's own words and stages.
- Unconfirmed research is marked.
- Open questions were asked once, in one list.

## Related skills
account-build-router, sub-account-spin-up, crm-buildout, discovery-call-prep, brand-client-context-onboarding
