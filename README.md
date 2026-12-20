# Reading Room Library Management

A responsive library operations app for book catalog, members, circulation, availability, due dates, overdue fines, and loan reports. Demo records are synthetic.

## Stack

React/Vite, Node/Express, Mongoose/MongoDB Atlas, JWT, bcryptjs, Zod.

## Run locally

1. Use Node.js 20 or newer.
2. Copy `server/.env.example` to `server/.env`; set the private Atlas connection URI with database `library_management`, a strong `JWT_SECRET`, and a local demo password.
3. From `server`, run `npm.cmd install`, `npm.cmd run seed`, and `npm.cmd start`.
4. Copy `client/.env.example` to `client/.env`; from `client`, run `npm.cmd install` and `npm.cmd run dev`.
5. Open `http://localhost:5176`; API port 5003.

Accounts: `admin@readingroom.demo` and `librarian@readingroom.demo`. Their generated password stays in ignored local `server/.env`; the seed does not replace existing account passwords.

## Core workflows

Admins/librarians search and manage books and members, issue an available copy with a future due date, and return active loans. The API decrements availability atomically when issuing, increments exactly once on return, computes fines from overdue time using `DAILY_FINE_PKR`, blocks book/member deactivation when active loans exist, and reports active/overdue counts. Admins can see circulation reports.

## Seed data

Repeatable upserts create two staff accounts, six synthetic books, five synthetic members, one active future-due loan, and one synthetic overdue loan. Seed reconciles available copies against active demo loans and never drops collections.

## Security and limits

Passwords use bcrypt. JWTs last eight hours. Helmet, role checks, Zod input validation, safe errors, body-size limits, explicit CORS, and login rate limiting are configured. Fine calculation rounds each started overdue day up to a full daily fee. No notifications, online renewal, fine payment provider, or public deployment is configured.

Run `npm.cmd test`, `npm.cmd run test:db` in server and `npm.cmd run build` in client. Results are recorded in [TESTING_RESULTS.md](TESTING_RESULTS.md).
