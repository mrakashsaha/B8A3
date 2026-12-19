# EventHive Event Management System

## Project Overview
EventHive is a PostgreSQL database project for an event management platform.  
It stores users, events and bookings, and answers practical questions such as what the full booking history looks like, which events have never been booked, which tech events still have seats, and how much each popular event has earned.

The project shows relational design (primary keys, foreign keys, constraints, ENUM types) together with the four core SQL query types: joins, existence checks, filtering and grouping.

---

## Design Considerations
- The database has three tables: users, events and bookings.
- One user can book the same event more than once, and one event can be booked by many users.
- Roles (`attendee`, `organizer`) and booking statuses (`confirmed`, `cancelled`) use PostgreSQL ENUM types, so only valid values can be stored.
- A booking keeps its `total_price` as it was on the day of booking. A later change to an event's ticket price does not change old bookings.
- Cancelled bookings stay in the table with the status `cancelled`, so the booking history is never lost. Sales and revenue reports count only `confirmed` bookings.
- The number of available seats of an event always stays between zero and the total number of seats.
- Prices and totals use `DECIMAL(8, 2)` to keep exactly two decimal places and can never be negative.
- Event dates use `TIMESTAMPTZ`, so every event time carries its time zone (Dhaka is UTC+06:00).
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically when a row is created.
- Different events can share the same title, so the title is not unique.

---

## Database Tables

### Users Table
Stores the people who use the platform, both attendees and organizers.

Attributes:
- id (Primary Key, auto-generated)
- name (required)
- email (Unique, required)
- password (required, hashed)
- role (`attendee` or `organizer`, default `attendee`)
- created_at, updated_at

---

### Events Table
Stores the events that organizers run.

Attributes:
- id (Primary Key, auto-generated)
- title (required, not unique because different events can share a title)
- description (required)
- category (required)
- date (required, date and time with time zone)
- location (required)
- total_seats (greater than 0)
- available_seats (between 0 and total_seats)
- price (0 or more, two decimal places)
- organizer_id (Foreign Key referencing Users)
- created_at, updated_at

---

### Bookings Table
Stores every time a user books tickets for an event. It links users and events.

Attributes:
- id (Primary Key, auto-generated)
- event_id (Foreign Key referencing Events)
- attendee_id (Foreign Key referencing Users)
- tickets_booked (greater than 0)
- total_price (0 or more, fixed at booking time)
- status (`confirmed` or `cancelled`, default `confirmed`)
- created_at, updated_at

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User organizes Events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User makes Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event receives Bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events (attendance) | M:N | M:N | A user can attend many events and an event can have many attendees. The bookings table sits in the middle and holds the extra data such as tickets, total price and status. |

---

## ERD
[EventHive ERD Design](https://drawsql.app/teams/mrakashsaha/diagrams/eventhive-erd-design)

---

## queries.sql Explanation

All four queries are written in the `queries.sql` file, in order, and each one is labelled with a comment.

---

### Query 1: INNER JOIN
Requirement:  
Show every booking with the attendee's name and the event's title, including cancelled bookings, ordered by booking ID.

Explanation:  
The bookings table is joined to events through `event_id` and to users through `attendee_id`, both with INNER JOIN.  
Every booking has a valid event and a valid user because of the foreign keys, so no booking is lost.  
Confirmed and cancelled bookings both appear, and the original `total_price` is shown as it was saved at booking time.  
ORDER BY booking ID (lowest to highest) gives the required order.

---

### Query 2: NOT EXISTS
Requirement:  
Find events that have never received a booking.

Explanation:  
For each event, the inner SELECT looks for any row in bookings that points to it.  
NOT EXISTS keeps the event only when that search finds nothing.  
An event whose bookings were all cancelled still has booking history, so it is not listed.  
The result is sorted by event ID.

---

### Query 3: WHERE
Requirement:  
List tech events that have at least one available seat and start on or after 1 February 2027, 09:00 in Dhaka.

Explanation:  
Three conditions are joined with AND: the category is `tech`, `available_seats` is at least 1, and the event date is on or after the fixed cutoff `2027-02-01 09:00:00+06`.  
Because `>=` is used, an event starting exactly at the cutoff is included.  
A tech event with no free seat is filtered out.  
The result is sorted by start time, then by event ID.

---

### Query 4: GROUP BY and HAVING
Requirement:  
Find events with more than two confirmed bookings and show the number of confirmed bookings, tickets sold and revenue for each.

Explanation:  
WHERE removes cancelled bookings before the grouping happens, because WHERE filters rows.  
GROUP BY event ID (together with the title) makes one group per event, which keeps two events with the same title separate.  
HAVING then removes groups with two or fewer confirmed bookings, because HAVING filters groups after COUNT and SUM are calculated.  
The result is sorted by revenue (highest first), then by event ID (smallest first) when revenue is equal.

---

## Key Features
- Clean three-table design with proper keys, ENUM types and constraints
- Price snapshot stored on each booking at booking time
- Cancelled bookings kept as history instead of being deleted
- Use of INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT and SUM
- Queries match the provided sample dataset (5 users, 7 events, 15 bookings), including column names and row order

---

## Viva Video
Viva video link (one Google Drive folder or unlisted YouTube playlist containing all four answers, labelled Q1 to Q4):  
`<paste your public Google Drive folder or YouTube playlist link here>`

---

## Conclusion
EventHive shows how an event platform can be modelled with three related tables and queried with joins, existence checks, filters and grouped reports.
