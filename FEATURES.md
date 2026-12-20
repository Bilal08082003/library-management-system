# Features

- Admin and librarian login with JWT, bcrypt, and role checks.
- Book catalog with ISBN uniqueness, authors/categories, copy counts, search, pagination, and availability.
- Member create/edit/deactivate, unique membership identifiers, contact details, and member types.
- Issue and return book workflow, due dates, overdue queue, and automatic per-day fine calculation.
- Conditional stock decrement prevents issuing unavailable copies; returns are idempotent.
- Dashboard analytics for books, members, active loans, overdue items, and recorded fines.
- Admin circulation report by issue date.
- Responsive screens with loading/error feedback and repeatable synthetic data.
