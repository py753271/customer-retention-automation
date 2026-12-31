# V6 QA summary

## Test results (synthetic unless stated otherwise)

| Scenario | Expected | Result |
| --- | ---: | --- |
| QR registration submissions | 6,100 | 5,000 inserted; 1,000 duplicates blocked; 100 invalid rejected |
| Festival campaign | 1,000 | 1,000 mock accepted and delivered; 40 duplicate replays blocked |
| Festival campaign | 2,000 | 2,000 mock accepted and delivered; 80 replay attempts blocked |
| Festival campaign | 5,000 | 5,000 mock accepted and delivered; 200 replay attempts blocked |
| Birthday selection | 1,000 | 1,000 eligible selected |
| Birthday selection | 2,000 | 2,000 eligible selected |
| Birthday campaign | 5,000 | 5,000 eligible selected and mock delivered; 200 replay attempts blocked |
| Recovery | 100 | 80 accepted, 15 uncertain, 5 failed; 100 unsafe reclaims refused |

All eight load scenarios matched expected outcomes. The QR test simulated 100 concurrent arrivals; the 5,000-birthday run rejected 1,000 wrong-date and 100 unauthorized control rows. No real WhatsApp messages were sent.

## Additional validation

- 88 V5 isolated checks, 10 actual n8n staging scenarios, 14 actual Google Sheets / Apps Script integration tests.
- V6: 34 regression checks, five focused queue tests and three actual staging executions.
- Six candidate workflow JSONs imported inactive into staging.

## Limitations and production gates

Mock provider statuses are not real message receipts. Synthetic concurrency is not a live load test of Apps Script or hosted n8n. Physical QR, client-specific authorization, credentials, hosting and execution quotas, real template and webhook configuration, and controlled live delivery verification remain before go-live.
