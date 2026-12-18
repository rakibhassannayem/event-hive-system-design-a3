## About EventHive

EventHive is an event ticketing and booking database schema designed for PostgreSQL. It manages two types of user roles (`attendee` and `organizer`), events with seat capacity and pricing rules, and ticket bookings with their booking histories, booking statuses (`confirmed` and `cancelled`), and seat availability.

## Table Relationships

All three tables use `id` as their primary key and track record timestamps with `created_at` and `updated_at`.

- **User organizes events (`1:N` / `N:1`):** `events.organizer_id` references `users.id`. An organizer can run zero or more events, and each event belongs to one organizer.
- **User makes bookings (`1:N` / `N:1`):** `bookings.attendee_id` references `users.id`. A user can make zero or more bookings, and each booking belongs to one user.
- **Event receives bookings (`1:N` / `N:1`):** `bookings.event_id` references `events.id`. An event can have zero or more bookings, and each booking is for one event.
- **Attendance (`M:N` via `bookings`):** Users and events have a many-to-many attendance relationship resolved through `bookings` (`attendee_id` and `event_id`), separate from the organizer relationship.
