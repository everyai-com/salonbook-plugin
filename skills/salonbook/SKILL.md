---
name: salonbook
description: Plan salon visits with SalonBook's tools (find slots, quote service, compare salons, build booking request, rebook schedule, appointment reminders). Use when someone asks for help with any of these.
---

# SalonBook

The plugin connects the `salonbook` MCP server. Pick the tool that matches the question:

- **Find slots** (`find_slots`): List appointment start times, every 30 minutes from each window start (or the 'after' time), where a service of a given length fits inside the salon availability windows the user provides; filter by weekday and time range (earliest 40 slots, Monday first).
- **Quote service** (`quote_service`): Quote one service plus optional add-ons from a salon menu the user provides: price and minutes per line, total price and total time.
- **Compare salons** (`compare_salons`): Rank 2-6 salons the user is considering from their own price, rating and travel-time numbers (score: 50% rating, 30% price, 20% distance) and name the top pick.
- **Build booking request** (`build_booking_request`): Draft a booking-request message the user can send to a salon for a service, date and time, with optional phone and party size.
- **Rebook schedule** (`rebook_schedule`): Compute the next N rebooking dates (1-12, default 4) every K weeks (1-26, default 6) after the last salon visit.
- **Appointment reminders** (`appointment_reminders`): Compute reminder times (UTC ISO datetimes) a set number of hours before a salon appointment, default 24h and 2h before.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
