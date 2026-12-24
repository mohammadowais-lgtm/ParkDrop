# ParkDrop

List empty parking spots. Book nearby parking in seconds.

**ParkDrop** is a hyper-local parking marketplace MVP that lets property owners and commercial/semi-commercial lot managers list unused spaces with custom hours and pricing, while drivers discover nearby spots, check availability, and book on demand—starting with a manual/WhatsApp-assisted concierge flow before automating payments and gate access.

## Core Problem & Approach

Traditional peer-to-peer driveway apps fail on overstays, society gate restrictions, low-ticket fees, and off-platform leakage. **ParkDrop** is scoped around high-density choke points (metro stations, transit corridors, hospitals, IT parks, and commercial buildings) with support for both hourly reservations and recurring passes.

## MVP Scope

- **Spot Discovery & Filtering:** Browse nearby spots by distance, price, time window, and vehicle type (two-wheeler / car).
- **Spot Listing Flow:** Capture exact map coordinates, photos, clearance/size notes, operating hours, and rate cards.
- **Booking & Plate Verification:** Collect booking window, vehicle registration number, and payment confirmation (UPI/payment link or WhatsApp handoff in v1).
- **Host Handoff:** Notify the spot owner with arrival window, driver details, and booking status.

## Planned Architecture

```text
├── frontend/        # Minimalist web UI (high-contrast light layout, flat cards)
├── api/             # Listings, availability windows, booking & auth endpoints
├── payments/        # Checkout links, holds, refunds, and payout ledger
└── docs/            # Ops playbooks, dispute rules, and zone rollout notes
