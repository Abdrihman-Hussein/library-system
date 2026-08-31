# Stack — Library System

## Chosen stack

| Layer | Choice | Why |
|-------|--------|-----|
| **Database** | SQLite 3 | Single-file, zero-config, desk-side tool. No server to maintain. Perfect for a single-workstation library desk application. Supports the full relational model we need: foreign keys, CHECK constraints, indexes, JOINs. |
| **Backend** | Python + Flask (or FastAPI) | Lightweight. We need a small REST or server-rendered app for the desk UI. Python is easy for the team to work with and has good SQLite tooling (`sqlite3` stdlib, or SQLAlchemy). Flask is simpler; FastAPI gives us automatic validation and docs. Either is fine — we pick Flask for simplicity if the team is less experienced with async, FastAPI if we want automatic OpenAPI docs and Pydantic validation for free. |
| **Frontend** | Server-rendered HTML (Flask/Jinja2) or a small HTMX + HTML setup | The system is a desk-side tool, not a public website. A server-rendered interface keeps it simple: forms for checkout, return, waiting-list management; tables for lookups. HTMX gives us interactivity (click to extend, click to serve next in queue) without a separate SPA. |
| **Hosting** | Run locally on the library desk workstation. No cloud deployment needed for the core system. | The scenario describes a physical desk tool. A local install is appropriate. If the library later wants remote access, the same app can be put behind a simple nginx reverse proxy, but that is out of scope. |
| **Version control** | Git + GitHub | Required by the assignment. One repository, branch protection on `main`, issues per story, project board. |
| **Diagramming** | dbdiagram.io or draw.io for the ER diagram; Mermaid for inline diagrams in Markdown | The data model diagram needs to be readable and presentable. dbdiagram.io produces clean ERDs from a simple DSL. Mermaid is good for quick inline diagrams in the docs. |

## Why this stack

The library system is a **read-heavy, write-occasionally** desk application with a small number of concurrent users (1–2 people at the front desk at a time). It does not need:

- A web-scale database (no PostgreSQL clusters needed).
- A separate API and SPA (no React/Vue/Angular required).
- User authentication with OAuth, password resets, email verification (the desk tool can have a simple login or even just a role switch).
- Real-time updates across multiple terminals (no WebSockets needed).
- Horizontal scaling (one workstation, one database file).

SQLite is the right engine: it is reliable, production-grade (it is used in aircraft, browsers, and phones), and requires zero administration. The risk of file corruption is far lower than the risk of a team over-engineering a PostgreSQL setup for a desk tool.

Python + Flask/FastAPI is the right backend: the team can build the whole system in one language, the ORM/tooling is mature, and the deployment story is "copy the folder to the desk machine and run it".

Server-rendered HTML + HTMX is the right frontend: it keeps the team in one stack, avoids the complexity of a separate frontend build pipeline, and gives a responsive enough experience for a desk tool.

## What we rejected

| Option | Why rejected |
|--------|-------------|
| **PostgreSQL** | Overkill for a single-desk application. Adds a server to maintain, a connection string to manage, and backup logistics that a SQLite file does not need. If the library grows to multiple branches with concurrent writers, we revisit. |
| **MySQL/MariaDB** | Same argument as PostgreSQL — unnecessary server component. |
| **MongoDB / document store** | The data is highly relational (members ↔ loans ↔ copies ↔ titles ↔ waiting queue ↔ fines ↔ payments). A document store would make the waiting-list FIFO query and the fine-cap join harder to express and reason about. Relational is the right model here. |
| **React/Vue/Angular SPA + separate API** | Unnecessary complexity for a desk tool used by 1–2 people at a time. A server-rendered interface with HTMX gives us the interactivity we need (form submissions, inline updates, queue management) without building and maintaining two codebases. |
| **Django** | Django would work and gives us an admin interface for free, but it is heavier than we need and the ORM can hide the SQL we need to show in the data-model document (the assignment wants us to show the JOINs and indexes explicitly). Flask/FastAPI keeps the SQL closer to the surface, which is better for the assignment's "show how each question is answered" requirement. |
| **No-code / Airtable / Glide** | These tools are useful but they hide the data model, the constraints, and the enforcement logic — the assignment is explicitly about designing and explaining the data model, the rules, and the queries. A no-code tool would make it harder to show our work. Also, role-based permission enforcement (assistants cannot write off books) is harder to guarantee in a no-code platform. |
| **Excel / Google Sheets** | The scenario already uses a paper notebook; moving to a spreadsheet would not solve the copy-level tracking problem in a reliable way, would not enforce the borrowing limits or fine caps, and would not give us an audit trail for who changed what. A spreadsheet also cannot enforce FIFO waiting order or block assistants from financial actions. |
| **Desktop GUI framework (Tkinter, PyQt)** | A desktop GUI is a valid option, but a web interface has advantages: easier to review and iterate on as a team, easier to make look presentable for the presentation, and if the library later wants to open it to a second terminal or remote access, a web app is easier to extend than a desktop GUI. We are not ruling out a desktop GUI as a future option, but the web app is the cleaner starting point. |

## Biggest risk identified

**The hardest requirement is the copy-level tracking + waiting-list FIFO + fine-cap combination, and the most likely failure is building a title-level system and trying to bolt copy tracking on later.**

The scenario's hardest requirement (as flagged in the assignment warning) is that a naive data model treats each title as one row and tracks "how many are out" as a single number. That fails immediately when three of five copies are out and two are on the shelf — you cannot tell which specific copy a member is waiting for, you cannot serve the waiting queue in FIFO order against a specific returning copy, and you cannot track fines per copy (fine cap is per-book-cost, but you need to know which copy was lost to know its replacement cost — all copies of the same title have the same cost, so this particular point is title-level, but the copy tracking is still essential for the waiting queue and for "who had this specific copy last").

Our data model addresses this by having `copies` as a first-class table with its own PK and status, and `loans` pointing to a specific `copy_id`. The waiting queue points to a `title_id` (you wait for a title, not a specific copy), but when a copy returns, the application queries the waiting queue for that title and serves the oldest entry — which is correct because the member is waiting for any copy of that title.

A secondary risk is **role enforcement drifting into the database layer or disappearing entirely**. The cleanest approach is: application-level role checks on every mutating endpoint, and every mutating record carries a `created_by` / `recorded_by` column. If we skip the audit columns, the "who changed what" requirement (NFR-5) becomes much harder to add later. We must include them from the start.
