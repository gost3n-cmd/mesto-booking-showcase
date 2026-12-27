# Backend verification

**Result:** PASS — narrow local appointment-lifecycle scenario.

The independent check used the existing TypeScript availability, booking, listing and cancellation controllers, their repositories, five schema migrations and actual PostgreSQL 15 in an isolated local database. The test harness supplied synthetic authenticated request objects; notifications were intercepted rather than sent.

| Check | Result |
|---|---|
| Migrations applied | 5 |
| Initial available slots | 5 |
| Creation | 201, confirmed |
| Idempotent retry | 200, same booking ID |
| Available slots after booking | 3 |
| Overlapping appointment | 409 |
| Bookings list | 200 |
| Persisted booking count before cancellation | 1 |
| Cancellation | 200, cancelled |
| Available slots after cancellation | 5 |
| Notification calls intercepted | 3 |

Status codes are outcomes of direct controller calls, not network HTTP requests. No production database, customer records, Telegram account, online deployment or integrated browser-to-backend path was used. The temporary database was stopped after the test. This summary reflects an independent audit test, not a claim that the author personally wrote or previously executed the harness.
