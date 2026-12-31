# Customer Retention Automation

> A reusable, rules-based customer registration and WhatsApp offer automation system for local businesses.

**Portfolio showcase · V6 · Staging-tested, not live-deployed**

Designed for restaurants, furniture stores, salons and other businesses that want to retain existing customers with timely offers, without manually managing customer lists and sending individual messages.

## Problem statement

Local businesses often collect customer details informally, lose track of birthdays, manage festival offers manually, and cannot easily tell whether a message was sent, delivered or failed. This creates repetitive work for owners, duplicate registrations and missed opportunities for repeat visits.

**Solution:** a reusable six-workflow system using one business-specific customer database, owner-controlled offers, consent-aware eligibility checks, queued dispatch and reliable status tracking. It is designed to reduce repetitive follow-up while keeping campaign control with the business owner.

## What it does

- QR-based registration and optional import of a business's existing customer list.
- Normalizes mobile numbers, prevents duplicate registrations, and rejects invalid numbers.
- Festival campaigns are previewed and approved by an authorized owner through Slack.
- Automated birthday offers use the owner's configured discount.
- Bounded message batches, durable job state and duplicate protection.
- Asynchronous delivery tracking and private error alerts.

## System architecture

```mermaid
flowchart LR
  Q[Customer QR form] --> R[Registration]
  I[Reviewed customer import] --> R
  R --> D[(Google Sheets)]
  S[Owner on Slack] --> O[Owner Offers]
  T[Daily schedule] --> B[Birthday Offers]
  D --> O
  D --> B
  O --> A[Approved message jobs]
  B --> A
  A --> W[Dispatch Queue Worker]
  W --> P[WhatsApp Business API]
  P --> H[Delivery Tracking]
  H --> L[(Campaign Log)]
  W --> L
  E[Error Alerts] --> S
```

The workflows are independent because registration submissions, owner commands, birthday schedules, queue processing, provider callbacks and failures occur at different times. Shared Google Sheets data and Apps Script services coordinate the system.

## Six production workflows

| Workflow | Trigger | Responsibility |
| --- | --- | --- |
| Registration | Form submission | Validate and save customer data |
| Owner Offers | Slack event | Manage offers and approve campaigns |
| Birthday Offers | Daily schedule | Select eligible birthdays and start jobs |
| Dispatch Queue Worker | Recurring schedule | Process pending jobs in bounded batches |
| Delivery Tracking | WhatsApp status event | Match and record provider status |
| Error Alerts | Error trigger | Send sanitized failure alerts |

## Workflow screenshots

The following are screenshots of the existing **development drafts**, not a live V6 deployment. The final V6 private package includes additional safety branches and the sixth workflow (Dispatch Queue Worker).

![Production draft workflow overview](screenshots/01-workflow-overview.png)

![Owner-approved festival offer workflow](screenshots/03-owner-offers.png)

[View all seven annotated screenshots](screenshots/README.md), including the registration, birthday, delivery tracking, error alert and separate no-send test.

## Technology

**n8n** · **JavaScript** · **Google Apps Script** · **Google Sheets** · **Slack** · **REST APIs / Webhooks** · **WhatsApp Business API**

No AI service is required to run the workflows.

## Validation

| Scenario | Expected outcomes observed |
| --- | --- |
| QR registration | 6,100 synthetic submissions: 5,000 new, 1,000 duplicate, 100 invalid |
| Festival campaigns | 1,000 / 2,000 / 5,000 mock messages |
| Birthday automation | 5,000 eligible mock messages; wrong dates and unauthorized records excluded |
| Duplicate prevention | Replay attempts blocked |
| Recovery | Accepted, failed and uncertain outcomes distinguished |

All eight reported load scenarios matched expected simulated outcomes. A separate recheck of the archived V6 source passed **368/368 isolated behavior cases**, with six JSON structure checks, 30 JavaScript syntax checks and Python import-helper syntax verified. Actual Google Sheets / Apps Script integration and isolated n8n staging were also tested. **No real customer messages were sent.** These results do not establish real provider throughput or delivery success.

Read the [QA summary](docs/QA.md) and [demo walkthrough](docs/DEMO.md).

## Deployment status

The private V6 onboarding package contains the six inactive workflow JSON exports, Apps Script source, empty sheet templates and client configuration instructions. Before real deployment: configure an authorized business account and messaging templates, verify consent and opt-outs, connect client credentials, select capacity-appropriate hosting, validate physical QR scanning and webhooks, and run a supervised live pilot.

This public repository is a case study, not the commercial source package or a live messaging endpoint. It does not contain credentials, customer records, or deployable proprietary workflow exports.

## Scope

Customer registration, offer automation, delivery tracking and operational alerts only. No POS, billing, receipts, inventory or payment processing.
