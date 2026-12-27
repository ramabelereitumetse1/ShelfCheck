# Shelf Check

Small clinics, independent pharmacies and salon suppliers lose money when stock expires at the back of the shelf. Shelf Check tracks batches by expiry date and dispenses them FEFO (First Expired, First Out).

Built with React, Vite, Tailwind CSS and Lucide icons. Data stays in the browser's localStorage.

## Features
- Unit counts and Rand value for expired, 7 day, 30 day and healthy stock
- Batch entry, search and category filter
- FEFO dispensing with a history log
- Markdown discount list and printable disposal log

## FEFO edge cases handled
- A request larger than one batch spills into the next (5 + 10 in stock, 12 requested: 5 then 7)
- Expired stock is never dispensed, with a warning when it is all that remains
- Over-requests are rejected in full, so quantities never go negative
- Zero, negative, fractional and non-numeric quantities are rejected
- Dates are compared at local midnight, avoiding UTC day shifts
- Stock expiring today is still usable

## Run locally
Needs Node.js 20 or newer.

    npm install
    npm run dev      # open the link it prints
    npm test         # FEFO logic tests
    npm run build    # production files in dist/

## Deploy to Netlify
Import the GitHub repo in Netlify. `netlify.toml` sets the build command and publish folder.

## Limitations
This is an MVP: no accounts or sync, and data is per browser. Sample data is loaded on first visit.
