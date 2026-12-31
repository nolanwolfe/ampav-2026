# American Pavilion POS (Cannes 2026)

How I built this: [HOW_I_BUILT_THIS.md](HOW_I_BUILT_THIS.md)

Point-of-sale web app for the restaurant and bar at the American Pavilion during the Cannes Film Festival 2026. Staff take orders on a simple menu screen, charge cards on Stripe Terminal readers, and review the day's sales on a rapport page. The app is Python/Flask with a local SQLite database.

Copy `.env.example` to `.env` and fill in the Stripe key, reader IDs, and admin password before running. Do not commit `.env`.
