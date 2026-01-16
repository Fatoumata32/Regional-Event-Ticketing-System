# HadatHub – REST API Design
## Summary
This document describes the design of a REST API for HadatHub, an event and ticketing platform.  
The API is designed to manage events, venues, users, and tickets in a simple and organized way.  
This design helps developers build the system without confusion before writing any code.

## Domain Analysis
HadatHub is a platform that manages events and ticket sales.  
The system needs to track events, the venues where they happen, the users attending them, and the tickets sold.

An event happens at one venue, and a venue can host many events.  
Users can buy tickets for events, and each ticket belongs to one user and one event.

The main actions users perform are creating events, browsing events, buying tickets, and attending events.

## Domain Analysis
HadatHub is a platform that manages events and ticket sales.  
The system needs to track events, the venues where they happen, the users attending them, and the tickets sold.

An event happens at one venue, and a venue can host many events.  
Users can buy tickets for events, and each ticket belongs to one user and one event.

The main actions users perform are creating events, browsing events, buying tickets, and attending events.

## Resource Specifications

### Event
**Purpose:** Stores information about events users can attend.

Fields:
- id (UUID)
- name (String)
- description (String)
- date (ISO 8601 String)
- venue_id (UUID)

Rules:
- An event must have a venue
- An event date must be in the future

### Venue
**Purpose:** Stores information about places where events happen.

Fields:
- id (UUID)
- name (String)
- city (String)
- capacity (Integer)

Rules:
- Capacity must be greater than zero

### Ticket
**Purpose:** Represents a ticket bought by a user for an event.

Fields:
- id (UUID)
- event_id (UUID)
- user_id (UUID)
- price (Decimal)
- status (String)

Rules:
- Tickets cannot be sold if venue capacity is reached
- A ticket can be used only once

## Endpoint Documentation

| Resource | Action | Method | URL |
|--------|--------|--------|-----|
| Event | Create event | POST | /events |
| Event | Get all events | GET | /events |
| Event | Get one event | GET | /events/{id} |
| Event | Update event | PUT | /events/{id} |
| Event | Delete event | DELETE | /events/{id} |
| Venue | Create venue | POST | /venues |
| User | Create user | POST | /users |
| Ticket | Buy ticket | POST | /tickets |

## Advanced Features

- Get all tickets for a user: GET /users/{id}/tickets
- Search events by city: GET /events?city=Kampala
- Cancel an event: POST /events/{id}/cancel

## Rationale
This API design is simple and easy to understand.  
It follows basic REST principles and focuses on the main business needs.  
The structure makes it easy for developers to build the system step by step.

## AI Usage Disclosure
ChatGPT were used to help format the document and clarify REST concepts.  
All design decisions were made by me thanks to researches and documentation.
