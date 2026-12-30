# EventHive — Event Booking System

EventHive is a relational database design and SQL reporting project built with PostgreSQL. This project models an event booking platform where users can create or attend events and book tickets, with clean relational constraints and analytical SQL queries.

---

## Project Overview

The goal of this project is to design a well-structured database schema for an event booking system (**EventHive**) and write SQL reports to extract meaningful business insights such as booking history, unbooked events, available tech events, and confirmed ticket revenue.

**Core Components:**
- **Database Schema & ERD:** 3 normalized tables (`users`, `events`, `bookings`) designed on drawSQL.
- **SQL Reporting (`queries.sql`):** 4 SQL queries covering joins, subqueries/filtering, grouping, and aggregation.
- **Viva Explanation:** Short video answers explaining core database concepts.

---

## Design Considerations

- **Relational Integrity:** Primary Keys (`PK`) uniquely identify every record, while Foreign Keys (`FK`) enforce valid relationships between `users`, `events`, and `bookings`.
- **Constraints & Validation:** Required (`NOT NULL`) fields, `UNIQUE` constraints (such as user email), valid default values, and status/range checks ensure clean and reliable data.
- **Separate Same-Title Events:** Grouping by both `e.id` and `e.title` ensures that two different events with the same title are never merged together in revenue reports.
- **Accurate Revenue Calculation:** Only `confirmed` bookings are included when calculating ticket sales and revenue; `cancelled` bookings are filtered out before aggregation.

---

## Database Schema & Table Attributes

### 1. `users`
Stores information about people using EventHive (organizers and attendees).
- `id` — **Primary Key (PK)**, unique identifier for each user
- `name` — User's full name (`NOT NULL`)
- `email` — Unique email address (`UNIQUE`, `NOT NULL`)
- `role` — User role (e.g., attendee / organizer)

### 2. `events`
Stores details about events listed on the platform.
- `id` — **Primary Key (PK)**, unique identifier for each event
- `title` — Event title (`NOT NULL`)
- `category` — Event category (e.g., `tech`, `music`, etc.)
- `date` — Scheduled date and time of the event
- `price` — Ticket price per seat (`>= 0`)
- `available_seats` — Number of remaining available seats (`>= 0`)

### 3. `bookings`
Stores ticket booking records linking attendees to events.
- `id` — **Primary Key (PK)**, unique identifier for each booking
- `attendee_id` — **Foreign Key (FK)** referencing `users(id)` (`NOT NULL`)
- `event_id` — **Foreign Key (FK)** referencing `events(id)` (`NOT NULL`)
- `tickets_booked` — Number of tickets reserved in the booking (`> 0`)
- `total_price` — Total booking cost (`tickets_booked * price`)
- `status` — Booking status (e.g., `confirmed`, `cancelled`)

---

## Table Relationships

- **`users` to `bookings` (`1:N` / `N:1`):** One user can make multiple bookings, while each booking belongs to exactly one user (`bookings.attendee_id` → `users.id`).
- **`events` to `bookings` (`1:N` / `N:1`):** One event can have multiple bookings, while each booking is associated with exactly one event (`bookings.event_id` → `events.id`).

---

## Entity Relationship Diagram (ERD)

- **Viewable drawSQL ERD Link:** https://drawsql.app/draw?t=4e5e4511-192b-4ef2-9b63-a5089618f68e&view=1

*(Make sure the link is publicly viewable without login.)*

---

## SQL Queries Explanation (`queries.sql`)

All four report queries are stored sequentially in `queries.sql` with comment labels (`-- Query 1` to `-- Query 4`):

1. **Query 1 — Booking history**
   - Uses `INNER JOIN` to combine `bookings`, `users`, and `events`.
   - Lists each booking with its `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, and `status`, ordered by `b.id ASC`.

2. **Query 2 — Events with no booking history**
   - Uses a `WHERE NOT EXISTS` subquery to identify events that have no matching records in the `bookings` table.
   - Displays `event_id`, `title`, and `category`, ordered by `e.id ASC`.

3. **Query 3 — Available tech events**
   - Filters `events` using `WHERE` for `category = 'tech'`, at least one available seat (`available_seats >= 1`), and upcoming date (`date >= '2027-02-01 09:00:00+06'`).
   - Displays `event_id`, `title`, `available_seats`, and `price`, ordered by `date ASC, id ASC`.

4. **Query 4 — Ticket sales and revenue**
   - Joins `events` and `bookings`, filters only `confirmed` bookings with `WHERE b.status = 'confirmed'`.
   - Groups by both `e.id` and `e.title` so events with the same title remain separate.
   - Uses `COUNT(b.id)` and `SUM(...)` to calculate `confirmed_bookings`, `tickets_sold`, and `revenue`.
   - Filters grouped results with `HAVING COUNT(b.id) > 2` to keep only events with more than two confirmed bookings.
   - Orders by highest revenue first (`revenue DESC`), breaking ties with smaller event ID first (`e.id ASC`).

---

## Viva Video

- **Viva Video Link (Google Drive Folder):** https://drive.google.com/drive/folders/1txcOPFeaEhS6npePGAEg7LDIUsKQtxPJ?usp=sharing

Topics covered:
1. Primary keys (properties and importance)
2. Foreign keys (maintaining valid relationships)
3. Filtering (`WHERE` vs `HAVING`)
4. Joins (`INNER JOIN` vs `LEFT JOIN`)

---

## Conclusion

Building **EventHive** provided hands-on experience in designing normalized relational schemas, enforcing data integrity with Primary and Foreign Keys, and writing analytical PostgreSQL queries using joins, subqueries, grouping, and aggregations.