# Workflow screenshots

Actual n8n development-draft canvases captured from the user's workspace. The final V6 onboarding package is separate and contains six inactive production workflows, including the additional Dispatch Queue Worker and newer safeguards. These screenshots do not establish live WhatsApp sending or production delivery. No credentials, full endpoint URLs or customer data are included.

## 01. Workflow overview
Five existing drafts in the production-drafts folder. The V6 queue worker is in the private onboarding package.

![Workflow overview](01-workflow-overview.png)

## 02. Registration
Form submission, mobile validation, safe registration write and verified confirmation.

![Registration workflow](02-registration.png)

## 03. Owner Offers
Owner authorization in Slack, campaign preview and approval, recipient claims and dispatch result checks.

![Owner Offers workflow](03-owner-offers.png)

## 04. Birthday Offers
Scheduled customer selection, eligibility and sending gates, claim and dispatch verification.

![Birthday Offers workflow](04-birthday-offers.png)

## 05. Delivery Tracking
Asynchronous WhatsApp status events are matched to existing campaign jobs. The WhatsApp trigger requires client-specific configuration before go-live.

![Delivery Tracking workflow](05-delivery-tracking.png)

## 06. Error Alerts
Centralized error trigger, redacted details and a private Slack alert.

![Error Alerts workflow](06-error-alerts.png)

## 07. Separate no-send smoke test
Testing-only workflow, excluded from the V6 production package. Send Template is deactivated; the checked dispatch gate and assertion passed. **Zero real WhatsApp messages were sent.**

![No-send test](07-no-send-test.png)
