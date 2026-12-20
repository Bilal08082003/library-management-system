# Architecture — Library Management System

## Components

- React/Vite librarian console for overview, book catalog, members, issuing and returning books, due dates, fines, search, and reports.
- Express/Mongoose API with JWT, bcrypt, admin/librarian roles, Zod validation, safe errors, and health checks.
- MongoDB collections: users, books, members, loans. Separate Atlas database: `library_management`.

## Data rules

- Book ISBN is unique; copies total and available are nonnegative integers with available never above total.
- Member number and email are unique.
- Issuing a book atomically decrements available copies; return increments exactly once.
- Loan status is `loaned` or `returned`; overdue is computed from due date and current time. Fines are calculated on return from full overdue days and the configured daily rate.
- Synthetic sample records only.

## Work packages

Architecture/schema; authentication/authorization; catalog CRUD; member CRUD; issue/return/fine workflows; dashboard/search/reports; responsive frontend; repeatable seed; Atlas integration tests; docs/audits; GitHub publication.
