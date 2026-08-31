# Library System — Plan a System

## Problem (in our own words)

The university library runs entirely on a paper notebook kept at the front desk. The notebook cannot distinguish between individual copies of the same title — five copies of one book are treated as one entry, so the librarian cannot tell which specific copy is on the shelf and which is out. There is no reliable way to answer basic questions: whether a book is available right now, who is waiting for an all-out title, which books everyone is fighting over, or who owes fines. The librarian relies on memory for enforcement rules (blocking borrowing when fines are owed, respecting due-date extensions), and the two assistants have no system-governed limits on what they can and cannot do. At semester end there is no data to answer the head of department's question about which books to buy more of.

## Stakeholders

### Librarian (head librarian)
- **Wants:** Accurate availability info per copy; a waiting-list queue for all-out books; fine tracking with a cap; the ability to write off lost/damaged books and adjust what someone owes; a report of most-demanded/least-available books at semester end; control over who can do what.
- **Fears:** Giving out a book that isn't really available; losing track of who is waiting; someone taking more books than allowed because fines weren't flagged; assistants changing financial records they shouldn't.

### Library assistants (two)
- **Wants:** Fast lookups — is this book available, who has it, who's waiting; help students find books; record returns and checkouts quickly.
- **Fears:** Giving wrong availability info because the notebook is ambiguous; not knowing whether a member is blocked from borrowing.

### Students (borrowers)
- **Wants:** Know if a book is on the shelf before walking to the desk; know their place in a waiting queue; see their own borrowing history and current fines; extend a due date easily.
- **Fears:** Arriving to find the book is out with no queue visibility; being charged more fines than the book's value; not knowing when a book is due.

### Staff borrowers
- **Wants:** Higher borrowing limit than students; same availability and history visibility.

### Head of department
- **Wants:** End-of-semester report: which books are most requested but rarely available, to guide purchasing.

## Scope

### In scope (MUST)
- Track each physical copy of a book individually (copy-level, not just title-level).
- Record who borrowed which copy, when, and when it is due.
- Enforce per-member borrowing limits (students = 3, staff = 5).
- Enforce a 2-week default loan period.
- Allow due-date extension by 2 weeks unless another member is waiting.
- Maintain a waiting list (FIFO) for books that are all out.
- Track fines: per-day charge, capped at the book's cost.
- Block borrowing for members with overdue books or unpaid fines.
- Track damaged/lost books without deleting history (no deletion of records).
- Role-based permissions: assistants can look up and help, but only the librarian can write off lost books or change owed amounts.
- Answer the five required questions (availability, currently-out/overdue, member history, waiting list, most-demanded/least-available).
- End-of-semester popularity report.

### Out of scope (explicit)
- Online catalog or public-facing website (this is a desk-system first).
- Barcode/scanning hardware integration.
- Automatic fine payment processing (fines are recorded; payment is a manual clerk action, not an online payment gateway).
- Inter-library loan.
- Reservation of books before they are returned (the slip-box queue is the reservation mechanism).
- Email/SMS notifications (the system records the data; notification delivery is a separate concern).

## Team
- **Abdrihman Hussein** — data model, requirements, stakeholder analysis
- ** teammate 2 ** — user stories, acceptance criteria
- ** teammate 3 ** — stack evaluation, rule-enforcement mapping, queries
- ** teammate 4 ** — documentation, review, presentation

## Working agreement
- One issue per user story, labelled and assigned.
- Every document arrives via a pull request reviewed by a teammate. No direct commits to `main`.
- Branch protection on `main`: require at least one approving review before merge.
- Daily standup: each member reports what they did, what they're doing next, and any blockers.
- All analysis is done from the scenario text and real interviews — no invented requirements.
