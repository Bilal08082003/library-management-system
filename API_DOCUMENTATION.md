# API Documentation

Base URL `http://localhost:5003/api`; JSON bodies. Except health/login, use `Authorization: Bearer <token>`. Roles: admin/librarian.

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | API/database state and name |
| POST | `/auth/login` | Public | Login; 8-hour JWT |
| GET | `/me` | Authenticated | Current staff |
| GET/POST | `/books` | Admin/librarian | Search/paginate catalog or add title |
| PATCH/DELETE | `/books/:id` | Admin/librarian update; admin deactivate | Update or deactivate title; deletion blocked by active loan |
| GET/POST | `/members` | Admin/librarian | Search/paginate or add member |
| PATCH/DELETE | `/members/:id` | Admin/librarian update; admin deactivate | Update or deactivate; active loans block deactivation |
| GET | `/loans?status=loaned|returned|overdue` | Admin/librarian | Filter circulation |
| POST | `/loans` | Admin/librarian | Issue available copy with `{book,member,dueAt}` |
| PATCH | `/loans/:id/return` | Admin/librarian | Return once; response includes loan, fine, overdueDays |
| GET | `/dashboard` | Admin/librarian | Collection, member, overdue and fine counters |
| GET | `/reports/loans?from=ISO&to=ISO` | Admin | Issue/return/fine summary by day |

Book input: `{isbn,title,author,category,description?,copiesTotal,availableCopies}` with available no greater than total. Member input: `{memberNo,name,email,phone?,memberType}`. Invalid input is 400; auth/role failures 401/403; missing records 404; duplicate ISBN/member or unavailable copy 409. Fines are calculated at return using server `DAILY_FINE_PKR`.
