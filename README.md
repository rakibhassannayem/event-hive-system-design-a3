# EventHive — Database Design & Queries

## Project Overview

EventHive is an event ticketing and booking database schema designed for PostgreSQL. The goal of this database is to manage user accounts (`attendee` and `organizer`), event details (capacity, pricing, and scheduling), and ticket bookings while preserving historical pricing, cancellation records, and seat availability rules.

## Design Considerations

- **Data Integrity & Constraints:** Used `NOT NULL`, `UNIQUE` (`email`), and `CHECK` constraints (`total_seats > 0`, `available_seats` within `0` to `total_seats`, `price >= 0`, `tickets_booked >= 1`, and valid `role`/`status` values) to prevent invalid data at the database level.
- **Historical Pricing Snapshot:** Stored `total_price` inside the `bookings` table so that future changes to an event's ticket price do not alter earlier booking totals.
- **Soft History for Cancellations:** Cancelled bookings are retained in the database with `status = 'cancelled'` instead of being deleted, preserving full booking history while excluding them from sales and revenue reports.
- **Temporal Accuracy:** Used `timestamp` columns for event schedules and record tracking (`created_at`, `updated_at`), with `updated_at` refreshed whenever a row changes.
- **Application-Level Business Rules:** Enforcing that an organizer cannot book their own event and atomically updating `available_seats` during booking/cancellation transactions are handled at the application/transaction layer.

## Table Details

### 1. `users`

- `id` (`serial`, PK, NOT NULL): Unique identifier for each user.
- `name` (`varchar(100)`, NOT NULL): Full name of the user.
- `email` (`varchar(150)`, NOT NULL, UNIQUE): Unique email address for the account.
- `password` (`varchar(150)`, NOT NULL): Hashed password.
- `role` (`varchar(50)`, NOT NULL, DEFAULT `'attendee'`): User role, restricted to `'attendee'` or `'organizer'`.
- `created_at`, `updated_at` (`timestamp`, NOT NULL, DEFAULT `current_timestamp`): Record creation and last-updated timestamps.

### 2. `events`

- `id` (`serial`, PK, NOT NULL): Unique identifier for each event.
- `title` (`varchar(100)`, NOT NULL): Event title (different events may share the same title).
- `description` (`text`, NOT NULL): Detailed description of the event.
- `category` (`varchar(50)`, NOT NULL): Event category (e.g., `tech`, `music`, `workshop`).
- `date` (`timestamp`, NOT NULL): Event start date and time.
- `location` (`varchar(100)`, NOT NULL): Venue name/city or `Online`.
- `total_seats` (`int`, NOT NULL): Total seating capacity (`> 0`).
- `available_seats` (`int`, NOT NULL): Remaining available seats (`0` to `total_seats`, inclusive).
- `price` (`decimal(10, 2)`, NOT NULL): Price per ticket (`>= 0`).
- `organizer_id` (`int`, FK -> `users.id`, NOT NULL): Reference to the user organizing the event.
- `created_at`, `updated_at` (`timestamp`, NOT NULL, DEFAULT `current_timestamp`): Record creation and last-updated timestamps.

### 3. `bookings`

- `id` (`serial`, PK, NOT NULL): Unique identifier for each booking.
- `event_id` (`int`, FK -> `events.id`, NOT NULL): Reference to the booked event.
- `attendee_id` (`int`, FK -> `users.id`, NOT NULL): Reference to the user who made the booking.
- `tickets_booked` (`int`, NOT NULL): Number of tickets reserved (`>= 1`).
- `total_price` (`decimal(10, 2)`, NOT NULL): Total booking price captured at the time of booking (`>= 0`).
- `status` (`varchar(50)`, NOT NULL, DEFAULT `'confirmed'`): Booking status, restricted to `'confirmed'` or `'cancelled'`.
- `created_at`, `updated_at` (`timestamp`, NOT NULL, DEFAULT `current_timestamp`): Record creation and last-updated timestamps.

## Table Relationships

- **User organizes events (`1:N` / `N:1`):** `events.organizer_id` references `users.id`. An organizer can run zero or more events, and each event belongs to one organizer.
- **User makes bookings (`1:N` / `N:1`):** `bookings.attendee_id` references `users.id`. A user can make zero or more bookings, and each booking belongs to one user.
- **Event receives bookings (`1:N` / `N:1`):** `bookings.event_id` references `events.id`. An event can have zero or more bookings, and each booking is for one event.
- **Attendance (`M:N` via `bookings`):** Users can attend many events and events can have many attendees. This many-to-many relationship is resolved through the `bookings` table and is separate from the organizer relationship.

## ERD

- **Diagram:** `![EventHive ERD](./erd.png)`
- **Viewable Link:** [DrawSQL ERD Link](https://drawsql.app/teams/nayem23/diagrams/eventhive-a3)

## Query Explanations

- **Query 1 (Booking history):** Joins `bookings`, `users`, and `events` to display all 15 bookings—including cancelled ones—ordered by `booking_id` ascending for a complete transaction history.
- **Query 2 (Events with no booking history):** Uses a `NOT EXISTS` subquery to find events that have no records at all in the `bookings` table (events with only cancelled bookings are still considered to have booking history).
- **Query 3 (Upcoming tech events with seats):** Uses `WHERE`, `AND`, and `ORDER BY` to filter `tech` events that have at least one available seat and start on or after `2027-02-01 09:00:00+06`, sorted by start time and event ID.
- **Query 4 (Ticket sales and revenue):** Filters out cancelled bookings with `WHERE b.status = 'confirmed'`, groups by `e.id` and `e.title` (keeping events with identical titles separate), applies `HAVING COUNT(b.id) > 2`, and uses `COUNT` and `SUM` to report confirmed bookings, tickets sold, and revenue ordered by highest revenue first.

## Viva Video Link

- **Presentation / Viva:** [Watch Viva Video](https://drive.google.com/drive/folders/1a7nwTqjV0ZCwzTH_RKA0OcWOGA1ZatwN?usp=sharing)

## Conclusion

Through this project, I learned how to translate real-world business rules into a normalized relational schema, enforce data integrity using primary keys, foreign keys, and `CHECK` constraints, and write practical PostgreSQL queries using `JOIN`, `NOT EXISTS`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`.
