# Database Schema

Database `library_management`; Mongoose collections pluralized.

- `libraryusers`: name, unique lowercase email, hidden bcrypt hash, admin/librarian role, active flag.
- `books`: unique uppercase ISBN, title, author, category, description, total and available copy counts, active flag; text search index.
- `librarymembers`: unique member number and email, name, phone, student/faculty/public type, active.
- `libraryloans`: book/member/staff references, issue/due/return dates, fine amount, loaned/returned status. Indexed for overdue and member history queries.

References are ObjectIds; all collections have timestamps. Issue and return state transitions use conditional updates so copies are changed once per transition.
