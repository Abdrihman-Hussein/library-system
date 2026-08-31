# User Stories — Library System

## Legend
- **MUST** = must have for the system to be usable
- **SHOULD** = important but not blocking
- **COULD** = nice to have

---

## Story 1 — Look up whether a book is available right now

**As a** library assistant or librarian,
**I want to** search for a title and see how many copies are on the shelf and how many are out,
**so that** I can tell a student or staff member whether the book is available without checking the paper notebook.

**Acceptance criteria:**
- Given a title search, the system returns every copy of that title with its current status (on shelf / on loan / lost / damaged).
- The system shows the count of copies that are currently "on shelf".
- The search works by title and by author.
- The assistant can perform this action. ✓ (within assistant permissions)

**Who is NOT allowed:** No one is blocked from reading availability — it is a public-lookup operation within the desk.

---

## Story 2 — Record a new book title and its copies

**As a** librarian,
**I want to** add a new title and register each physical copy with its sticker number,
**so that** the system knows about books the library owns.

**Acceptance criteria:**
- Given a title, author, and replacement cost, the system creates a title record.
- The librarian can add one or more copies for that title, each with a unique copy ID (the sticker number).
- Each copy is initially recorded as "on shelf".
- A title with zero copies is not allowed (every title must have at least one copy).

---

## Story 3 — Record a member

**As a** librarian,
**I want to** register a student or staff member in the system,
**so that** we can track who has borrowed what.

**Acceptance criteria:**
- The system records the member's name, membership type (student or staff), and a unique member ID.
- The member type determines the borrowing limit (student = 3, staff = 5).
- A member cannot be deleted once created (records must persist — R9).

---

## Story 4 — Check out a book to a member

**As a** library assistant,
**I want to** record that a member has borrowed a specific copy,
**so that** the book is marked as on loan and we know who has it and when it is due.

**Acceptance criteria:**
- Given a member and an available copy, the system creates a loan record with today's date as checkout date and a due date 14 days later.
- The copy's status changes to "on loan".
- **Before** creating the loan, the system checks:
  - The member's active loan count against their limit (student ≤ 3, staff ≤ 5) — FR-7, FR-8.
  - The member has no overdue books — FR-13.
  - The member has no unpaid fines — FR-14.
- If any check fails, the system blocks the checkout and tells the assistant why (e.g. "Member has 3 active loans", "Member has overdue books", "Member owes fines").
- The assistant can perform this action. ✓ (within assistant permissions)

**Who is NOT allowed:** A member cannot check themselves out (the assistant/librarian performs the checkout). A system without role enforcement would allow this — that is out of scope / not permitted.

---

## Story 5 — Record a book return

**As a** library assistant,
**I want to** record that a member has returned a copy,
**so that** the copy is back on the shelf (or flagged damaged) and the loan is closed.

**Acceptance criteria:**
- Given a loan record, the system marks it as returned with today's date as return date.
- The copy's status changes back to "on shelf" unless the book is being returned damaged.
- If the book is returned after the due date, the system calculates the fine (per-day rate × overdue days, capped at replacement cost) and adds it to the member's fine balance — FR-10, FR-11, FR-12.
- If the book is returned damaged, the assistant can flag it as damaged and the librarian is notified to handle the write-off (assistants cannot write off — FR-25).
- The assistant can perform the return recording. ✓ (within assistant permissions)

---

## Story 6 — Extend a due date

**As a** member (via the librarian or assistant),
**I want to** extend my loan by 14 days,
**so that** I can keep the book longer without it becoming overdue.

**Acceptance criteria:**
- Given a loan that is not yet overdue, the system adds 14 days to the due date — FR-16, FR-18.
- The extension is refused if any other member is waiting for that title — FR-17.
- If refused, the system tells the user that someone is waiting.
- The extension is performed by the librarian or assistant on behalf of the member.

**Who is NOT allowed:** A member cannot extend their own loan directly in the desk system — the extension is done by staff. A self-service extension without staff involvement is out of scope.

---

## Story 7 — Join the waiting list for an all-out book

**As a** member (via the librarian or assistant),
**I want to** put my name on the waiting list for a title that is all out,
**so that** I get it when a copy comes back.

**Acceptance criteria:**
- Given a member and a title that has no copies on shelf, the system adds the member to the waiting queue for that title — FR-19.
- The waiting entry records the member, the title, and the date/time they joined — FR-20 (FIFO order).
- A member already on the waiting list for that title is not added again.
- A member with overdue books or unpaid fines is not allowed to join the waiting list (same borrowing-block rule applies — FR-13, FR-14).
- The assistant can perform this action. ✓ (within assistant permissions)

---

## Story 8 — Give a returned book to the next person on the waiting list

**As a** librarian or assistant,
**I want to** see who is next in the waiting queue when a copy is returned,
**so that** I can offer the book to the right person in FIFO order.

**Acceptance criteria:**
- When a copy of a title is returned, the system shows the first person in the waiting queue for that title (oldest join date) — FR-21.
- The librarian/assistant can mark that person as "reserved" for the returned copy.
- The waiting entry is removed from the queue once the person is offered the book.
- If no one is waiting, the copy goes back to "on shelf".

**Who is NOT allowed:** The system enforces FIFO by join date — Assistants cannot skip the queue and give the book to whoever is standing there (the current manual failure mode described in the scenario — R8).

---

## Story 9 — View a member's full borrowing history

**As a** librarian or assistant,
**I want to** see everything a member has ever borrowed,
**so that** I can answer questions about past loans, lost books, and fines.

**Acceptance criteria:**
- Given a member, the system returns all loan records for that member, including returned, overdue, and lost/damaged books — FR-29.
- Each loan shows: copy, title, checkout date, due date, return date (if returned), and whether it was lost/damaged.
- This includes books that were never returned (lost) — R9 is satisfied because the record is retained.
- The assistant can perform this action. ✓ (within assistant permissions)

---

## Story 10 — See who is waiting for a book and who is next

**As a** librarian or assistant,
**I want to** see the waiting list for a title that is all out,
**so that** I know who to contact when a copy comes back.

**Acceptance criteria:**
- Given a title, the system returns the waiting list ordered by join date (oldest first) — FR-30.
- Each entry shows the member's name and the date they joined.
- The first entry is clearly marked as "next".
- The assistant can perform this action. ✓ (within assistant permissions)

---

## Story 11 — Mark a book as lost or damaged (librarian only)

**As a** librarian,
**I want to** mark a copy as lost or damaged and keep the record,
**so that** we know it is no longer available but we still know who had it last.

**Acceptance criteria:**
- Given a copy, the librarian can set its status to "lost" or "damaged" — FR-5, FR-26.
- The last loan record for that copy is retained and linked to the write-off — R9.
- The copy is no longer available for checkout.
- **Assistants cannot perform this action** — FR-25. The UI or system must reject assistant attempts.

---

## Story 12 — Record a fine payment (librarian only)

**As a** librarian,
**I want to** record that a member has paid some or all of their fines,
**so that** their fine balance is reduced and they can borrow again.

**Acceptance criteria:**
- Given a member and a payment amount, the system reduces the member's fine balance by that amount — FR-15, FR-26.
- The fine balance cannot go below zero.
- A payment record is kept (who paid, how much, when) for audit — NFR-5.
- **Assistants cannot perform this action** — FR-25.

---

## Story 13 — View all currently-out and overdue books

**As a** librarian or assistant,
**I want to** see a list of all books currently on loan and which ones are overdue today,
**so that** I can follow up on late returns.

**Acceptance criteria:**
- The system shows all active loans (not yet returned) — FR-28.
- Overdue loans are clearly marked (due date < today, not returned).
- Each entry shows: member, title, copy ID, checkout date, due date, days overdue (if applicable).
- The assistant can perform this action. ✓ (within assistant permissions)

---

## Story 14 — End-of-semester demand report

**As a** librarian,
**I want to** generate a report of which books are most requested but rarely available,
**so that** I can tell the head of department which books to buy more of.

**Acceptance criteria:**
- The system produces a ranked list of titles by demand (number of waiting-list entries) against availability (average number of copies on shelf over the period, or current availability) — FR-31, FR-32.
- The report can be filtered to a specific semester or date range.
- The report includes: title, author, total copies, copies on shelf, number of waiting-list entries, and a demand score.
- Only the librarian can generate this report (it is a librarian-level view, but reading it is not restricted).

---

## Story 15 — Member self-service: view my own history and fines (COULD)

**As a** student or staff member,
**I want to** look up my own borrowing history and current fines,
**so that** I don't have to ask the librarian every time.

**Acceptance criteria:**
- A member can look up their own record by member ID or name.
- The member sees their active loans, due dates, and current fine balance.
- The member sees their full borrowing history (same as Story 9 but scoped to their own record).
- A member cannot see anyone else's record.
- This is a COULD — the desk system is the priority; a self-service view is secondary.

**Out of scope for this story:** Online/DIY self-service portal with login — that is out of scope for the desk system. This story is about a clerk-assisted lookup where the member asks and the clerk shows them, or a simple read-only terminal at the desk the member can use themselves.

---

## Summary of permission boundaries

| Action | Assistant | Librarian |
|--------|-----------|-----------|
| Look up availability (Story 1) | ✅ | ✅ |
| Add title + copies (Story 2) | ❌ | ✅ |
| Add member (Story 3) | ❌ | ✅ |
| Check out a book (Story 4) | ✅ | ✅ |
| Record a return (Story 5) | ✅ | ✅ |
| Extend a due date (Story 6) | ✅ | ✅ |
| Add to waiting list (Story 7) | ✅ | ✅ |
| Serve next in queue (Story 8) | ✅ | ✅ |
| View member history (Story 9) | ✅ | ✅ |
| View waiting list (Story 10) | ✅ | ✅ |
| Mark book lost/damaged (Story 11) | ❌ | ✅ |
| Record fine payment (Story 12) | ❌ | ✅ |
| View currently-out/overdue (Story 13) | ✅ | ✅ |
| Demand report (Story 14) | ❌ | ✅ |
| Member self-service (Story 15) | N/A | N/A (member self-service) |
