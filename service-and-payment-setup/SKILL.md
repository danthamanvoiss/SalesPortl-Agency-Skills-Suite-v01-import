---
name: service-and-payment-setup
description: Set up how a new SalesPortl account serves and charges customers, from the Build Spec: bookings, resources, walk-in handling, and invoices, products or subscriptions.
version: 0.1.0
tags: [account-build, salesportl, bookings, calendars, payments, invoices]
---

## Purpose
Match the account to how this business actually serves and gets paid, whether that is appointments, classes, rentals, walk-ins, quotes and invoices, a product catalog, or memberships. Only what discovery found gets built.

## Use when
- The Build Spec lists bookings, resources, walk-in or queue handling, invoices, products or subscriptions.
- Skip with a reason when it lists none (for example, a retail shop with walk-in sales and no booking need).

## Required inputs
- Approved Build Spec (operating model, how payment happens).
- The sub-account id; calls run through `run_in_sub_account`.

## Safety/authority
- Bookables are created inactive; activation is an owner step after onboarding.
- No payment integration is connected and nothing is charged during a build; connecting payments is an owner task.
- Prices come only from the business; otherwise leave a placeholder and list it for onboarding.

## Workflow
1. **Read first:** `get_scheduling_context`, `get_booking_context`, `list_bookables`, `list_payment_integrations`.
2. **Serving customers**, by what discovery found:
   - Appointments or consults → `create_bookable` per service, with duration and buffers; staff are placeholders until onboarding.
   - Classes or group sessions → a bookable with capacity (and recurring times when the business runs a schedule).
   - Rentals or rooms → `save_scheduling_resource` for each resource, plus `save_bookable_add_on` for extras.
   - Walk-in first → no booking page unless discovery found a booked side (reservations, catering); capture visits through forms or check-in workflows instead.
3. **Getting paid**, by what discovery found:
   - Quotes and invoices, products or subscriptions → set up what the agency connection can; product, invoice and subscription setup that has no tool here goes to the sub-account's own assistant or the app, recorded in the Build Manifest.
   - Every payment path adds an owner task: connect a payment integration, set invoice details.
4. Every bookable adds owner tasks: connect a calendar, set hours and staff, then activate.
5. Fill the Account Guide section and append to the Build Manifest.

## Output format
```
- Serving: bookables / resources / walk-in handling (ids, inactive)
- Payments: what was set up / handed to the account assistant / not needed
- Owner items added: ...
- Skipped: ... (reason)
```

## Quality checks
- Nothing built that discovery didn't call for.
- All bookables are inactive.
- No price invented.
- Every payment and booking dependency has an owner item.

## Related skills
account-build-router, business-discovery-intake, automation-buildout, onboarding-project-builder, salesportl-mcp-operator
