# Testing

Run `npm.cmd test` from server for health/auth/validation and configured Atlas workflow tests. Run `npm.cmd run test:db` to specifically exercise staff login, admin report restriction, book/member creation, future-date validation, issue, unavailable-copy rejection, return, fine calculation, return idempotency, book availability, and report access. Tests create unique synthetic records and delete only those records; they never drop collections. Run `npm.cmd run build` in client. Log actual results in `TESTING_RESULTS.md`.
