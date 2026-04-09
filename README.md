# Comic-Con Parking System - Database Design

Database design (ER diagram) for a multi-zone event parking system at Comic-Con India, managing vehicles, parking spots, sessions, tickets, and payments across zones and levels.

For the full problem statement, see [PROBLEM.md](PROBLEM.md).

## ER Diagram

![ER Diagram](Comic-Con_Parking_System.svg)

## Entities

| Entity | Purpose |
|---|---|
| **vehicle_categories** | Lookup table for vehicle types -- bike, car, SUV, cab, EV |
| **vehicles** | Registered vehicles with license plate and owner contact details |
| **parking_zones** | Top-level venue areas (Zone A, Zone B, etc.) |
| **parking_levels** | Levels within each zone (Ground, Level 1, Level 2) containing the actual spots |
| **spot_categories** | Lookup table for spot types -- general, VIP, exhibitor, cosplayer, staff, EV charging -- each with its own hourly rate |
| **parking_spots** | Individual parking spots with their level, category, and current availability status |
| **parking_sessions** | The core entry/exit record linking a vehicle to a spot with timestamps and calculated charges |
| **parking_tickets** | Ticket number issued to a vehicle when a session begins |
| **payments** | Payment record for each completed parking session |

## Key Design Decisions

- **`vehicle_categories` and `spot_categories` as lookup tables** rather than hardcoded strings -- new types like "accessible" or "motorcycle bay" can be added without schema changes.
- **`spot_categories.hourly_rate` on the category**, not the spot -- all VIP spots charge the same rate; rates are managed in one place.
- **`parking_sessions` as the central table** -- it links a vehicle to a spot with entry and exit timestamps, enabling one vehicle to enter multiple times across event days and one spot to be reused across many sessions.
- **`parking_tickets` separate from sessions** -- a ticket is issued at entry; the session is updated at exit. Keeping them separate avoids null fields on a single table.
- **`parking_spots.availability_status`** as a string column for real-time tracking of which spots are free, occupied, or reserved.
- **Zone → Level → Spot hierarchy** models the physical venue structure without flattening it into a single table.

## Relationships

- One vehicle category classifies many vehicles.
- One vehicle can have many parking sessions (multiple visits across event days).
- One parking zone contains many parking levels.
- One parking level contains many parking spots.
- One spot category categorizes many parking spots (e.g., all EV charging spots share one category).
- One parking spot can host many parking sessions over time (spot reuse across visits).
- One parking session issues one parking ticket.
- One parking session has one payment record.

## Tools Used

- [Mermaid](https://mermaid.js.org/) for ER diagram generation
