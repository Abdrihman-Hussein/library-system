# Data Model — Library System

## Design principles

- Every physical copy is tracked individually — never collapse copies into a single title row (R1, R2).
- No record is ever deleted — lost/damaged books and write-offs are retained with status changes only (R9).
- Role-based permissions are enforced at the application level (database role column + application checks).
- Fines are stored per-member as a running balance, with per-transaction records for audit (NFR-5).
- Waiting-list order is explicit and queryable by join date (R8, R20).

---

## Tables

### `members`

| Column | Type | Constraint | Description |
|--------|------|------------|-------------|
| `member_id` | INTEGER | PK, auto-increment | Unique member identifier |
| `name` | TEXT | NOT NULL | Member's full name |
| `member_type` | TEXT | NOT NULL, CHECK IN ('student', 'staff') | Determines borrowing limit |
| `email` | TEXT | | Contact email (optional) |
| `created_at` | DATETIME | NOT NULL, default now | When the member was registered |
| `is_active` | BOOLEAN | NOT NULL, default TRUE | Soft block — inactive members cannot borrow |

**Borrowing limit derived from `member_type`:**
- student → 3
- staff → 5

This mapping is enforced in application code (or a lookup table `borrowing_limits` if we want it configurable without code — see NFR-4). We use a small lookup table to make limits configurable.

---

### `borrowing_limits`

| Column | Type | Constraint | Description |
|--------|------|------------|-------------|
| `member_type` | TEXT | PK, CHECK IN ('student', 'staff') | Matches `members.member_type` |
| `max_active_loans` | INTEGER | NOT NULL, > 0 | Maximum books this type can have out |

**Initial data:**
- ('student', 3)
- ('staff', 5)

This makes the limit configurable without code changes (NFR-4). If policy changes, update this table.

---

### `titles`

| Column | Type | Constraint | Description |
|--------|------|------------|-------------|
| `title_id` | INTEGER | PK, auto-increment | Unique title identifier |
| `title` | TEXT | NOT NULL | Book title |
| `author` | TEXT | NOT NULL | Author/s |
| `replacement_cost` | DECIMAL(10,2) | NOT NULL, >= 0 | Used as the fine cap (R11) |

---

### `copies`

| Column | Type | Constraint | Description |
|--------|------|------------|-------------|
| `copy_id` | INTEGER | PK, auto-increment | Unique copy identifier (the sticker number — R2) |
| `title_id` | INTEGER | FK → titles.title_id, NOT NULL | Which title this copy belongs to |
| `sticker_number` | TEXT | NOT NULL, UNIQUE | The physical sticker number on the book (R2) |
| `status` | TEXT | NOT NULL, CHECK IN ('on_shelf', 'on_loan', 'reserved', 'lost', 'damaged') | Current status (R3) |
| `status_updated_at` | DATETIME | NOT NULL, default now | When the status last changed |

**Index:** `idx_copies_title_id` on `title_id` — for availability queries (Q1, Q4, Q5).

---

### `loans`

| Column | Type | Constraint | Description |
|--------|------|------------|-------------|
| `loan_id` | INTEGER | PK, auto-increment | Unique loan record |
| `member_id` | INTEGER | FK → members.member_id, NOT NULL | Who borrowed it |
| `copy_id` | INTEGER | FK → copies.copy_id, NOT NULL | Which copy (R1 — each copy tracked) |
| `checkout_date` | DATE | NOT NULL, default today | When it was borrowed |
| `due_date` | DATE | NOT NULL | When it is due (checkout_date + 14 days — R5) |
| `return_date` | DATE | | When it was returned (NULL = still out) |
| `is_overdue` | BOOLEAN | | Derived: due_date < today AND return_date IS NULL |
| `was_lost` | BOOLEAN | NOT NULL, default FALSE | Set to TRUE if the book was never returned and written off as lost (R9) |
| `was_damaged` | BOOLEAN | NOT NULL, default FALSE | Set to TRUE if returned damaged (R9) |
| `created_by` | TEXT | NOT NULL | Role or name of the person who recorded the checkout (audit — NFR-5) |

**Indexes:**
- `idx_loans_member_id` on `member_id` — for member history (Q3) and active-loan count checks (FR-7, FR-8).
- `idx_loans_copy_id` on `copy_id` — for return lookup.
- `idx_loans_due_date` on `due_date` — for overdue queries (Q2).
- `idx_loans_return_date` on `return_date` — for filtering active vs returned.

**Active loan definition:** `return_date IS NULL`. This is what FR-7 and FR-8 count.

---

### `fines`

| Column | Type | Constraint | Description |
|--------|------|------------|-------------|
| `fine_id` | INTEGER | PK, auto-increment | Unique fine record |
| `member_id` | INTEGER | FK → members.member_id, NOT NULL | Who owes the fine |
| `loan_id` | INTEGER | FK → loans.loan_id, NOT NULL | Which loan generated the fine |
| `amount_per_day` | DECIMAL(10,2) | NOT NULL, >= 0 | Configurable per-day fine rate (NFR-4) |
| `overdue_days` | INTEGER | NOT NULL, >= 0 | Days overdue at time of calculation |
| `calculated_amount` | DECIMAL(10,2) | NOT NULL, >= 0 | amount_per_day × overdue_days (before cap) |
| `capped_amount` | DECIMAL(10,2) | NOT NULL, >= 0 | min(calculated_amount, title.replacement_cost) — R11 |
| `paid_amount` | DECIMAL(10,2) | NOT NULL, default 0 | How much has been paid against this fine |
| `recorded_at` | DATETIME | NOT NULL, default now | When the fine was assessed |
| `recorded_by` | TEXT | NOT NULL | Who recorded it (audit — NFR-5) |

**Fine cap enforcement:** `capped_amount = MIN(calculated_amount, titles.replacement_cost)` — computed at fine-creation time using a join to `titles` via `loans → copies → titles`. This is R11.

**Index:** `idx_fines_member_id` on `member_id` — for checking whether a member owes money (FR-14).

---

### `payments`

| Column | Type | Constraint | Description |
|--------|------|------------|-------------|
| `payment_id` | INTEGER | PK, auto-increment | Unique payment record |
| `member_id` | INTEGER | FK → members.member_id, NOT NULL | Who paid |
| `fine_id` | INTEGER | FK → fines.fine_id, NOT NULL | Which fine this payment applies to |
| `amount` | DECIMAL(10,2) | NOT NULL, > 0 | Amount paid |
| `paid_at` | DATETIME | NOT NULL, default now | When the payment was made |
| `paid_by` | TEXT | NOT NULL | Role or name of the librarian who recorded it (FR-26, NFR-5) |

**Only the librarian can insert into this table** — enforced at the application level (FR-15, FR-26).

**Index:** `idx_payments_member_id` on `member_id` — for member financial history.

---

### `waiting_queue`

| Column | Type | Constraint | Description |
|--------|------|------------|-------------|
| `queue_id` | INTEGER | PK, auto-increment | Unique waiting-list entry |
| `member_id` | INTEGER | FK → members.member_id, NOT NULL | Who is waiting |
| `title_id` | INTEGER | FK → titles.title_id, NOT NULL | Which title they are waiting for |
| `joined_at` | DATETIME | NOT NULL, default now | When they joined — determines FIFO order (R8, R20) |
| `status` | TEXT | NOT NULL, CHECK IN ('waiting', 'served', 'cancelled') | Whether they are still waiting, have been served, or cancelled |
| `added_by` | TEXT | NOT NULL | Who added them (audit) |

**FIFO enforcement:** Order by `joined_at ASC`. The first row with `status = 'waiting'` is the next person (FR-20, FR-21).

**Constraints:**
- A member can only have one active waiting entry per title: unique constraint on `(member_id, title_id)` where `status = 'waiting'` (or enforced in application code).
- A member with overdue books or unpaid fines cannot join — checked at insertion time (FR-7/FR-8/FR-13/FR-14 applied to waiting-list joins too).

**Index:** `idx_waiting_title_id` on `title_id` — for Q4 and for finding the next person when a book returns.
**Index:** `idx_waiting_joined_at` on `joined_at` — for FIFO ordering.

---

### `roles` (optional — for stricter role enforcement)

| Column | Type | Constraint | Description |
|--------|------|------------|-------------|
| `role_id` | INTEGER | PK | |
| `role_name` | TEXT | NOT NULL, UNIQUE | 'librarian' or 'assistant' |

This table exists only if we want to store user accounts in the database. If the system is a single-desk tool with a simple login, the role can be a column on a `users` table instead. For the data model, the key point is that **every mutating action records who did it** (`created_by`, `recorded_by`, `added_by` columns above), and the application enforces what each role can do.

---

## Relationships (ER diagram, text version)

```
members 1 ──── N loans
members 1 ──── N fines
members 1 ──── N payments
members 1 ──── N waiting_queue

titles 1 ──── N copies
titles 1 ──── N waiting_queue

copies 1 ──── N loans

loans 1 ──── 1 fines  (each loan that goes overdue generates one fine record)
fines 1 ──── N payments
```

**Key relationships:**
- A `member` has many `loans`, many `fines`, many `payments`, many `waiting_queue` entries.
- A `title` has many `copies`, many `waiting_queue` entries.
- A `copy` has many `loans` over time (one at a time when on loan, but history of all loans).
- A `loan` generates at most one `fine` (when it goes overdue and is returned — or assessed at return time).
- A `fine` can have many `payments` (partial payments allowed).

---

## How each rule is enforced

| Rule | Where it is enforced | How |
|------|----------------------|-----|
| R1 — Each copy tracked individually | `copies` table — one row per physical copy, linked to `titles` | `copy_id` is the PK; `loans.copy_id` references a specific copy, not a title |
| R2 — Each copy has a unique sticker number | `copies.sticker_number` is UNIQUE | UNIQUE constraint prevents duplicate sticker numbers |
| R3 — Five copies of same title can have different statuses | `copies` rows for the same `title_id` have independent `status` values | Five rows in `copies`, each with its own status |
| R4 — Students can borrow 3, staff can borrow 5 | `borrowing_limits` table + application check at checkout | Check `COUNT(loans WHERE member_id = ? AND return_date IS NULL) < borrowing_limits.max_active_loans` |
| R5 — Default loan period = 14 days | Application at checkout time | `due_date = checkout_date + 14 days` |
| R6 — Extension = +14 days unless someone waiting | Application at extension time | Check `waiting_queue` for `title_id` of the loan; if any `status='waiting'` row exists, refuse |
| R7 — Waiting queue when all out | `waiting_queue` table | Insert a row when a member wants an all-out title |
| R8 — FIFO waiting queue | `waiting_queue.joined_at` + ORDER BY | Query `SELECT * FROM waiting_queue WHERE title_id = ? AND status = 'waiting' ORDER BY joined_at ASC` |
| R9 — Lost/damaged books retained, never deleted | `copies.status` set to 'lost'/'damaged'; `loans.was_lost`/`was_damaged` set; no DELETE anywhere | No DELETE operations in the schema. Status changes only. `loans` rows for lost books remain with `return_date` NULL and `was_lost = TRUE`. |
| R10 — Fines per day for overdue | `fines.amount_per_day` × `fines.overdue_days` | Calculated at return time (or end-of-day batch) |
| R11 — Fine cap at replacement cost | `fines.capped_amount = MIN(calculated, titles.replacement_cost)` | Join `loans → copies → titles` to get the cost; cap the amount |
| R12 — No borrowing with overdue books | Application check at checkout and waiting-list join | Check `EXISTS (SELECT 1 FROM loans WHERE member_id = ? AND return_date IS NULL AND due_date < today)` |
| R13 — No borrowing with unpaid fines | Application check at checkout and waiting-list join | Check `SUM(fines.capped_amount - fines.paid_amount) > 0` for the member, or a computed `outstanding_fine` column |
| R14 — Assistants can look up and help | Application permission check | Assistants can SELECT all lookup queries; UI allows search, history, waiting list |
| R15 — Assistants cannot write off lost books | Application permission check on the write-off action | UI/backend rejects assistant attempts to set `copies.status = 'lost'` or insert `loans.was_lost = TRUE` |
| R16 — Assistants cannot change what someone owes | Application permission check on `payments` and `fines` | Only librarian role can INSERT into `payments` or update `fines.paid_amount` |
| R17 — End-of-semester demand report | Query across `waiting_queue`, `copies`, `titles` | See queries table below (Q5) |

---

## How each question is answered

| Question | Tables joined | Index needed on |
|----------|---------------|-----------------|
| **Q1: Is this book available right now, and how many are free?** | `titles` → `copies` (JOIN on `title_id`) | `copies.title_id` (for the JOIN), `copies.status` (for filtering on_shelf) — a composite index on `(title_id, status)` is ideal |
| **Q2: What is currently out, and what is overdue today?** | `loans` LEFT JOIN `members` LEFT JOIN `copies` LEFT JOIN `titles` | `loans.return_date` (filter NULL), `loans.due_date` (filter < today), composite `(return_date, due_date)` or separate indexes. `loans.member_id` for member name. |
| **Q3: Everything this member has ever borrowed** | `loans` LEFT JOIN `copies` LEFT JOIN `titles` WHERE `member_id = ?` | `loans.member_id` (the primary lookup). `copies.copy_id` and `titles.title_id` for the join. |
| **Q4: Who is waiting for a book that is all out, and who is next?** | `waiting_queue` JOIN `members` WHERE `title_id = ?` AND `status = 'waiting'` ORDER BY `joined_at` | `waiting_queue.title_id` + `waiting_queue.status` (composite), `waiting_queue.joined_at` (for ordering). Also `copies.title_id` + `copies.status` to confirm the title is all out (no on_shelf copies). |
| **Q5: Which books are asked for most often but rarely available?** | `titles` LEFT JOIN `copies` (count on_shelf) LEFT JOIN `waiting_queue` (count waiting) GROUP BY `title_id` ORDER BY (waiting_count / (on_shelf_count + 1)) DESC | `copies.title_id` + `copies.status` (for the availability count), `waiting_queue.title_id` + `waiting_queue.status` (for the demand count). A composite `(title_id, status)` on both tables is the key index. |

---

## Sample queries

### Q1 — Availability for a title

```sql
SELECT
    t.title,
    t.author,
    COUNT(c.copy_id) AS total_copies,
    SUM(CASE WHEN c.status = 'on_shelf' THEN 1 ELSE 0 END) AS on_shelf,
    SUM(CASE WHEN c.status = 'on_loan' THEN 1 ELSE 0 END) AS on_loan,
    SUM(CASE WHEN c.status = 'lost' THEN 1 ELSE 0 END) AS lost,
    SUM(CASE WHEN c.status = 'damaged' THEN 1 ELSE 0 END) AS damaged
FROM titles t
JOIN copies c ON c.title_id = t.title_id
WHERE t.title_id = ?
GROUP BY t.title_id;
```

### Q2 — Currently out and overdue today

```sql
SELECT
    m.name AS member_name,
    t.title,
    c.sticker_number,
    l.checkout_date,
    l.due_date,
    CASE WHEN l.due_date < date('now') THEN 'OVERDUE' ELSE 'ON TIME' END AS status
FROM loans l
JOIN members m ON m.member_id = l.member_id
JOIN copies c ON c.copy_id = l.copy_id
JOIN titles t ON t.title_id = c.title_id
WHERE l.return_date IS NULL
ORDER BY l.due_date ASC;
```

### Q3 — Member borrowing history

```sql
SELECT
    t.title,
    t.author,
    c.sticker_number,
    l.checkout_date,
    l.due_date,
    l.return_date,
    CASE
        WHEN l.was_lost THEN 'LOST'
        WHEN l.was_damaged THEN 'DAMAGED'
        WHEN l.return_date IS NOT NULL THEN 'RETURNED'
        ELSE 'OUT'
    END AS current_state
FROM loans l
JOIN copies c ON c.copy_id = l.copy_id
JOIN titles t ON t.title_id = c.title_id
WHERE l.member_id = ?
ORDER BY l.checkout_date DESC;
```

### Q4 — Waiting list for a title

```sql
SELECT
    m.name AS member_name,
    w.joined_at,
    w.status,
    CASE WHEN w.queue_id = (
        SELECT queue_id FROM waiting_queue
        WHERE title_id = ? AND status = 'waiting'
        ORDER BY joined_at ASC LIMIT 1
    ) THEN 'NEXT' ELSE '' END AS position
FROM waiting_queue w
JOIN members m ON m.member_id = w.member_id
WHERE w.title_id = ? AND w.status = 'waiting'
ORDER BY w.joined_at ASC;
```

### Q5 — Demand vs availability report

```sql
SELECT
    t.title,
    t.author,
    COUNT(DISTINCT c.copy_id) AS total_copies,
    SUM(CASE WHEN c.status = 'on_shelf' THEN 1 ELSE 0 END) AS on_shelf,
    COUNT(DISTINCT w.queue_id) AS waiting_count,
    CAST(COUNT(DISTINCT w.queue_id) AS REAL) / (SUM(CASE WHEN c.status = 'on_shelf' THEN 1 ELSE 0 END) + 1.0) AS demand_ratio
FROM titles t
LEFT JOIN copies c ON c.title_id = t.title_id
LEFT JOIN waiting_queue w ON w.title_id = t.title_id AND w.status = 'waiting'
GROUP BY t.title_id
HAVING waiting_count > 0
ORDER BY demand_ratio DESC;
```

---

## What the database does NOT do (intentionally)

- The database does not enforce the 14-day loan period at the schema level — it is set by application logic at checkout. We could add a CHECK constraint on `due_date` but the business rule is "14 days from checkout", which is a computation, not a static constraint.
- The database does not auto-calculate fines — fines are assessed at return time by the application, which computes `overdue_days` and writes a `fines` row.
- The database does not block assistants from writing off books at the schema level — there is no "role" column on `copies` or `loans` that the database can check. Role enforcement is at the application/UI layer. If we wanted database-level enforcement, we would need separate database users per role with GRANT/REVOKE, which is overkill for a desk system.
- The database does not auto-serve the next person in the waiting queue — when a book is returned, the application shows the next waiting person and the librarian/assistant decides when to mark them as served.
