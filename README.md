# Remnant Book

The public booking page for Remnant Workspace (Calendly replacement). One static file, served by
GitHub Pages. A link looks like `https://nejohnson2678.github.io/remnant-book/?p=<page-name>`.

It holds **no secrets and no personal data**. It calls two public functions in Remnant Cloud:
`booking_slots` (free start times only, never busy times or other bookings) and `book_slot`
(checks the time is still free, refuses bots that fill a hidden field, and limits bookings per
hour and per email). Booking pages are set up, and bookings read, in Remnant Workspace.
