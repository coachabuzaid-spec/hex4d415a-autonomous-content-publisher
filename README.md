# HEX4D415A | Autonomous Content Publisher

**Private evaluation preview - v0.2.1-preview**

Offline scheduling, content handoff validation and transactional simulated delivery.

| Product information | Status |
| --- | --- |
| Availability | Not available for purchase |
| Planned pricing | USD 39/month per workspace |
| Proprietary integration | Private |
| Preview runtime | Python 3.12; standard library only |
| Evidence | 18 local tests; latest qualification evidence |

## Verified preview capabilities

- Persistent scheduling with explicit due times and cancellation.
- Deterministic job digests and duplicate suppression for identical specifications.
- Simulated review metadata bound to the exact job digest.
- Transactional local receipt recording and concurrent-worker protection.
- Media filename, category and digest validation.

## Demonstration

[Machine-readable synthetic results](demo-results.json)

| Test | Observed outcome |
| --- | --- |
| Identical scheduling request | Same job ID |
| Before due time | Zero simulated deliveries |
| At due time | One simulated delivery |
| Repeat after restarting | Zero additional simulated deliveries |
| Missing review, future schedule, cancelled job | Not delivered |
| Actual external posts | Zero |

No real account, social network, media upload or billing was connected. These results verify local simulation only; external platform idempotency and delivery are not established.

## Open-source foundation

[Media Delivery Guard](https://github.com/coachabuzaid-spec/hex4d415a-media-delivery-guard) — Apache-2.0.

## Before commercial availability

Real platform adapters and permissions, authenticated approval, actual asset verification, external delivery reconciliation, recurring scheduler, independent security review, service terms, support and verified billing remain pending. The displayed subscription price is planned, not a checkout offer. Public issues are for non-confidential product questions only.
## Latest qualification: v0.2.1-preview

Verifies actual local asset bytes before scheduling metadata. The internal 590926-byte showcase passed SHA-256 verification; identical requests yielded the same job, one simulated receipt at due time, zero duplicate receipts and zero external posts. No platform adapter or upload.

[Qualification summary](latest-qualification.json). Private release verified; not available for purchase.

## Schedule integrity qualification
An isolated 100-job, six-worker test produced 100 simulated receipts with no duplicates. The due timestamp is now checked against the reviewed canonical job before committing a receipt; an inconsistent batch rolls back. 18 local tests on Windows with two installed Python versions. No external account or real post; no commercial approval.
