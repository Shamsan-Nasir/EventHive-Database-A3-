# EventHive — Database Design & SQL Reports

## Project Overview

EventHive is a PostgreSQL database design project for an event booking system. It manages user accounts, events, and ticket bookings while supporting reports on booking history, event availability, ticket sales, and revenue.

The project demonstrates relational database design, entity relationships, constraints, and SQL queries using PostgreSQL. It focuses on handling multiple bookings, cancellations, and historical ticket prices correctly.

## Design Considerations

- **User roles:** Each user has either an `attendee` or `organizer` role. The default role is `attendee`. Both roles can make bookings, but only organizers can host events. Organizers cannot book their own events.
- **Event identification:** Each event has a unique ID, allowing multiple events to share the same title.
- **Booking relationships:** The `bookings` table acts as a junction table between users and events. A booking can contain multiple tickets, and the same user can book the same event multiple times.
- **Seat availability:** Event capacity must be positive. New events start with all seats available, and availability must remain between zero and the total capacity.
- **Price handling:** Monetary values use exact decimal types. Each booking stores the total price at the time of booking, so later event price changes do not affect previous bookings.
- **Cancellation:** Cancelling a confirmed booking restores its reserved seats while preserving the booking record and history.
- **Timestamps:** All tables include automatically populated `created_at` and `updated_at` fields. The `updated_at` value is refreshed whenever a row changes.

## Database Tables

### 1. Users

Stores account information and user roles.

| Column | Data Type | Description |
|---|---|---|
| id | INTEGER | Primary key, identity |
| name | VARCHAR(150) | User's name |
| email | VARCHAR(254) | Unique email address |
| password | TEXT | Hashed password |
| role | VARCHAR(20) | `attendee` or `organizer`; defaults to `attendee` |
| created_at | TIMESTAMPTZ | Account creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

### 2. Events

Stores event information and seat availability.

| Column | Data Type | Description |
|---|---|---|
| id | INTEGER | Primary key, identity |
| title | VARCHAR(200) | Event title |
| description | TEXT | Event description |
| category | VARCHAR(50) | Event category |
| date | TIMESTAMPTZ | Event date and time |
| location | VARCHAR(200) | Event location |
| total_seats | INTEGER | Total event capacity; must be positive |
| available_seats | INTEGER | Currently available seats; between zero and total capacity |
| price | NUMERIC(12,2) | Ticket price; cannot be negative |
| organizer_id | INTEGER | Foreign key referencing `users.id` |
| created_at | TIMESTAMPTZ | Event creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

### 3. Bookings

Stores ticket reservations and their payment totals.

| Column | Data Type | Description |
|---|---|---|
| id | INTEGER | Primary key, identity |
| event_id | INTEGER | Foreign key referencing `events.id` |
| attendee_id | INTEGER | Foreign key referencing `users.id` |
| tickets_booked | INTEGER | Number of tickets; at least one |
| total_price | NUMERIC(14,2) | Original booking total |
| status | VARCHAR(20) | `confirmed` or `cancelled`; defaults to `confirmed` |
| created_at | TIMESTAMPTZ | Booking creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

All attributes are required (`NOT NULL`). Primary keys use identity generation, and the tables enforce the relevant unique, default, and valid-range constraints.

## Table Relationships

The database contains three one-to-many relationships:

| Relationship | Cardinality | Description |
|---|---|---|
| Users → Events | 1:N | One organizer can host multiple events. Each event belongs to one organizer. |
| Users → Bookings | 1:N | One user can make multiple bookings. Each booking belongs to one user. |
| Events → Bookings | 1:N | One event can receive multiple bookings. Each booking belongs to one event. |

The `bookings` table acts as the junction table representing the many-to-many (M:N) attendance relationship between users and events. The organizer relationship is separate.

## Entity Relationship Diagram (ERD)

The ERD illustrates the three database tables, their attributes, primary and foreign keys, and relationships.

**DrawSQL Diagram:**  
https://drawsql.app/teams/shamsan-nasir/diagrams/eventhive

## SQL Queries — queries.sql Explanation

The `queries.sql` file contains four PostgreSQL queries demonstrating different SQL concepts.

### Query 1 — Booking History

Uses `INNER JOIN` across the `bookings`, `users`, and `events` tables to retrieve booking information along with the attendee's name and event title.

Both confirmed and cancelled bookings are included, preserving the complete booking history. Results are ordered by booking ID in ascending order.

**Concepts used:** `INNER JOIN`, `ORDER BY`.

### Query 2 — Events with No Booking History

Uses a correlated `NOT EXISTS` subquery to find events that have never received a booking.

An event with only cancelled bookings is still considered to have booking history and is therefore excluded.

**Concepts used:** `NOT EXISTS`, correlated subquery, `ORDER BY`.

### Query 3 — Available Tech Events

Filters events in the `tech` category that have at least one available seat and start on or after **1 February 2027 at 09:00 Dhaka time (UTC+06:00)**.

The fixed timestamp ensures the query produces consistent results regardless of when it is executed. Results are sorted by event date and then event ID, both in ascending order.

**Concepts used:** `WHERE`, `AND`, `ORDER BY`, `TIMESTAMPTZ`.

### Query 4 — Ticket Sales and Revenue

Calculates confirmed bookings, total tickets sold, and revenue for events with more than two confirmed bookings.

Cancelled bookings are excluded before aggregation. Events are grouped by their IDs and titles, ensuring that events with identical titles remain separate. Revenue is sorted in descending order, with event ID ascending as the tie-breaker.

**Concepts used:** `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`, `ORDER BY`.

**Expected sample output:**

| event_id | title | confirmed_bookings | tickets_sold | revenue |
|---:|---|---:|---:|---:|
| 101 | SQL Bootcamp | 3 | 6 | 3000.00 |
| 107 | Photo Walk | 3 | 5 | 3000.00 |
| 104 | SQL Bootcamp | 4 | 6 | 1950.00 |

## Key Features

- Relational database structure with primary keys and foreign key relationships.
- Unique email addresses and predefined user roles.
- Event capacity and seat availability constraints.
- Multiple bookings by the same user for the same event.
- Booking cancellation with preserved history.
- Historical booking totals unaffected by later ticket price changes.
- SQL reports using joins, subqueries, filtering, grouping, and aggregation.
- Timestamp tracking for record creation and updates.

## Viva Video

**Public Viva Video Link:**  
https://drive.google.com/drive/folders/1Ndcqf1ZLGJKLxOysA8p3hO99_o99sKvM

## Conclusion

EventHive demonstrates how relational database design and SQL can be used to manage an event booking system. By separating users, events, and bookings, the database supports multiple bookings, event availability tracking, cancellations, and historical pricing.

The four SQL reports demonstrate practical use of joins, subqueries, filtering, grouping, and aggregate functions while addressing the assignment's reporting requirements.
