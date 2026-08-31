# Requirements — Library System

## Findings from the scenario (numbered facts pulled from the librarian's account)

1. There are multiple physical copies of the same title (five of one title mentioned).
2. Each copy has a sticker with a unique number on it, but this is currently ignored.
3. Students can borrow up to three books at a time.
4. Staff can borrow up to five books at a time (the librarian thinks so, but it is not written down).
5. The standard loan period is two weeks.
6. A due date can be extended by another two weeks, unless someone else is waiting for the book.
7. When a book is all out and a student needs it, the librarian writes the student's name on a slip and puts it in a box — a manual waiting queue.
8. When a copy returns, the librarian looks through the box and tries to remember who asked first — order is by memory, not tracked.
9. If the librarian cannot reach the waiting person in a day or two, they give the book to whoever is standing there — no FIFO enforcement.
10. Some books come back damaged; some never come back at all.
11. Records of who had a lost/damaged book must be kept — nothing is ever crossed out.
12. Fines are charged per day for late returns.
13. Fines stop accumulating once they reach the book's cost (cap at replacement cost).
14. A member with an overdue book or unpaid fines should not be allowed to borrow more — but the librarian tries to remember this and usually forgets.
15. There are two assistants who should be able to look things up and help students find books.
16. Assistants must NOT be allowed to write off a lost book or change what someone owes — only the librarian can.
17. At end of semester, the head of department asks which books everyone is fighting over so they can buy more — the librarian has no way to answer.

## Rules extracted from the scenario (more than ten)

| # | Rule | Source in scenario |
|---|------|-------------------|
| R1 | Each physical copy of a book is tracked individually, not just by title. | "we have five of the same title — three might be out and two still on the shelf" |
| R2 | Each copy has a unique identifier (the sticker number). | "Each one has a sticker with a number on it" |
| R3 | A student member can have at most 3 books on loan at once. | "Students can take three books" |
| R4 | A staff member can have at most 5 books on loan at once. | "Staff can take more — five, I think" |
| R5 | The default loan period is 14 days (two weeks). | "Books are due back in two weeks" |
| R6 | A due date can be extended by 14 days, unless another member is waiting for that title. | "I let them keep it another two weeks, unless somebody else is waiting for it" |
| R7 | When a book is all out, members can join a waiting queue. | "I write their name on a slip of paper and put it in a box" |
| R8 | The waiting queue is FIFO — first person to ask is first to get the book when it returns. | "I look through the box and try to remember who asked first" / "If I cannot reach them in a day or two I just give it to whoever is standing there" (the rule is FIFO; the failure is that it's not enforced by the system) |
| R9 | Lost or damaged books are recorded but never deleted from history. | "We keep those in the notebook because we still need to know who had it last. We never cross anything out" |
| R10 | Fines accrue per day for each day a book is overdue. | "There are fines for late books, so much per day" |
| R11 | Fines are capped at the book's cost (replacement cost). | "we stop counting once it reaches what the book cost" |
| R12 | A member with an overdue book may not borrow more. | "If someone already has a book that is late... they should not be taking more out" |
| R13 | A member with unpaid fines may not borrow more. | "or owes us money, they should not be taking more out" |
| R14 | Assistants can look up information and help students find books. | "They should be able to look things up and help students find a book" |
| R15 | Assistants cannot write off a lost book. | "they should not be the ones writing off a lost book" |
| R16 | Assistants cannot change what someone owes. | "or changing what someone owes. That is my job" |
| R17 | The system must produce a report of most-demanded / least-available books at semester end. | "which books everyone is fighting over so we can buy more. I have no way of answering that" |

## Functional requirements

### Borrowing & copies

- **FR-1 (MUST):** The system records each physical copy as a distinct entity with a unique copy ID.
- **FR-2 (MUST):** The system records the title, author, and cost (replacement cost) for each title, and links copies to their title.
- **FR-3 (MUST):** The system records the current status of each copy: on shelf, on loan, reserved/waiting, lost, damaged.
- **FR-4 (MUST):** A checkout records: which member, which copy, checkout date, due date, and whether it has been returned.
- **FR-5 (MUST):** If a book is lost or damaged, the copy's status is updated to "lost" or "damaged" and the record is retained — it is never deleted.
- **FR-6 (MUST):** A member's active loan count is computed from non-returned checkouts and checked against their limit before allowing a new checkout.

### Borrowing limits

- **FR-7 (MUST):** Students may not check out a new book if they already have 3 active loans.
- **FR-8 (MUST):** Staff may not check out a new book if they already have 5 active loans.
- **FR-9 (MUST):** FR-7 and FR-8 are enforced at checkout time by a system check, not by librarian memory.

### Overdue & fines

- **FR-10 (MUST):** The system computes whether a loan is overdue as of today (due date < today and not returned).
- **FR-11 (MUST):** Fines accrue at a configurable per-day rate for each day a loan is overdue, up to the book's replacement cost.
- **FR-12 (MUST):** The system stores the fine amount owed by each member, capped per book at its replacement cost.
- **FR-13 (MUST):** A member with any overdue book may not check out new books (FR-7/FR-8 plus this condition).
- **FR-14 (MUST):** A member with unpaid fines greater than zero may not check out new books.
- **FR-15 (MUST):** The librarian can record a payment against a member's fine balance (reducing it), but assistants cannot.

### Due-date extension

- **FR-16 (MUST):** A member with an active loan can request a 14-day extension.
- **FR-17 (MUST):** An extension is granted only if no other member is currently waiting for that title.
- **FR-18 (MUST):** The new due date is set to current due date + 14 days.

### Waiting list

- **FR-19 (MUST):** When a book is all out and a member wants it, the member can join a waiting queue for that title.
- **FR-20 (MUST):** The waiting queue is FIFO — the member who joined first is next in line.
- **FR-21 (MUST):** When a copy of a title is returned, the first person in the waiting queue is offered it (status changes to "reserved").
- **FR-22 (MUST):** The system records who is waiting for which title and in what order.

### Permissions

- **FR-23 (MUST):** There are at least two roles: Librarian and Assistant.
- **FR-24 (MUST):** Assistants can: look up book availability, search by title/author, see who has a book, see a member's borrowing history, see current loans and overdue list, add a waiting-list entry, record a checkout, record a return.
- **FR-25 (MUST):** Assistants CANNOT: write off a lost book (set a copy to lost with a financial record), change a member's fine balance, delete any record.
- **FR-26 (MUST):** Only the Librarian can: mark a copy as lost/damaged with a write-off record, adjust (increase or decrease) a member's fine balance directly, delete or suppress any record (deletion is not permitted at all — see R9).

### Reporting

- **FR-27 (MUST):** The system can answer: "Is this book available right now, and how many copies are free?" — returns count of copies with status "on shelf" for a given title.
- **FR-28 (MUST):** The system can answer: "What is currently out, and what is overdue today?" — list of active loans, filtered by overdue status.
- **FR-29 (MUST):** The system can answer: "Everything this member has ever borrowed" — full loan history for a member, including returned and lost/damaged books.
- **FR-30 (MUST):** The system can answer: "Who is waiting for a book that is currently all out, and who is next?" — waiting list for a title, ordered by join date.
- **FR-31 (MUST):** The system can answer: "Which books are asked for most often but rarely available?" — a report ranking titles by (waiting-list entries) vs (average availability), for end-of-semester purchase decisions.
- **FR-32 (MUST):** The system can produce an end-of-semester demand-vs-availability report for the head of department.

## Non-functional requirements

- **NFR-1 (MUST):** The system is a desk-side tool used by the librarian and assistants — it does not need to be public-facing or mobile-first, but it must be usable on a single workstation at the front desk.
- **NFR-2 (MUST):** Data must persist — the paper notebook is replaced, so no data loss is acceptable.
- **NFR-3 (MUST):** The system must preserve the audit requirement: records of who had a lost/damaged book are retained; nothing is deleted (R9).
- **NFR-4 (MUST):** Fine amounts, replacement costs, per-day fine rate, and borrowing limits are configurable without code changes (they may change by policy).
- **NFR-5 (SHOULD):** The system logs who changed what and when — at minimum for fine adjustments and write-offs (this supports the "who changed it" expectation from the scenario's wider context, and directly supports FR-26 accountability).
- **NFR-6 (COULD):** The system shows a member their own borrowing history and current fines on demand (students asked for this; the librarian would rather they look it up themselves).

## Out of scope (explicit)

- Public web catalog or self-service online booking.
- Barcode/scanner hardware integration.
- Online payment gateway for fines.
- Inter-library loans.
- Email/SMS notifications to members about due dates or availability.
- Scheduling or room booking.
- Any feature not listed above.
