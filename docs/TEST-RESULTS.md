# Connected test results

These results are from the hosted Supabase and Paystack test environment. The payment scenarios below were run on 8 November 2026; the unlinked sign-in check was run on 1 December 2026. The members, charges and all payments in these scenarios were fictional or test-mode records. Payment and balance results were checked against before-and-after database snapshots. Provider receipts corroborated the three successful test payments.

| Scenario | Observed result |
| --- | --- |
| Annual dues payment | Paystack’s signed success event was stored and processed. Server verification recorded one ₦15,000 payment, one allocation and one ledger receipt. Member outstanding fell from ₦30,000 to ₦15,000. The associated overdue reminder was cancelled before sending. |
| Reopened payment return | Reopening the successful return URL left payments, receipts, allocations and balances unchanged. The return check looked up the stored confirmation in the database and, as implemented for already-confirmed attempts, did not contact Paystack again. |
| Two successful checkouts for one charge | A newer checkout replaced an older unsubmitted attempt in the ledger. Both Paystack checkout pages could still accept payment. The first successful ₦5,000 payment settled the charge. The second produced its own receipt and an officer review task, with the full ₦5,000 held as credit and no additional allocation. |
| Declined and closed checkout | The attempts ended as failed and abandoned. Neither created a payment, allocation or receipt. The member’s balance stayed the same. The close-button retest also confirmed that the app showed the provider-checked status when the user returned. |
| Member-reported discrepancy | Reporting a problem created one officer review task, one audit entry and one analytics event. Payment records and balances stayed the same. |
| Access checks | Four linked members and an officer signed in. The hosted access run returned 222 passes, zero failures and four inconclusive adjustment checks because there were no adjustment rows. Local tests exercise populated adjustments and an unlinked account. Some probes that could change records were left out of the hosted run. |
| Scheduled worker and analytics | The worker ran on the Supabase test schedule. PostHog’s test query returned all five expected events and a completed payment funnel. The verification run found no sensitive properties in those events. |

## Unlinked sign-in, 1 December 2026

| Scenario | Observed result |
| --- | --- |
| Unlinked sign-in | A confirmed test account with no member link and no officer role signed in and saw “Your account isn’t linked yet”, with no member or officer data. The hosted unlinked access run returned 63 passes, zero failures and one inconclusive adjustment check because the adjustments table was empty. Before-and-after database snapshots showed that only the new test account was added; member links, officer roles, ledger, audit and analytics records were unchanged. Signing out and back in as a linked member restored that member’s records. |

## Limits of this evidence

The original webhook acknowledgement is inferred from the handler and the stored event. The Paystack delivery log was outside this check.

Hosted Paystack webhook redelivery is unverified. The current Paystack dashboard restricted access for the test business, and the legacy transaction page offered no resend control, so no redelivery was sent. Duplicate delivery is covered by local tests only: `tests/db/payments.test.ts`, “a repeated webhook and a second event for the same transaction change nothing”.

Reopening a payment return exercised the lookup of the stored confirmation. Provider re-verification of an already-confirmed payment through the app was not tested; the return check keeps its shortcut for confirmed attempts.

The older checkout’s replacement reason is stored on the attempt and has no separate audit entry.
