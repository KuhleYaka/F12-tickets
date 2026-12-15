# F12 Tickets

A demo ticketing platform for Four12 Global (F12) events: conferences, Regional Equips and gatherings. It is built as an alternative to Quicket and TicketPro.

**Live demo:** https://kwakhanya.github.io/f12-tickets/ (update after GitHub Pages is on)

## What it does
- **Members:** browse events, choose tickets, pay online and get QR tickets. They can request refunds up to 14 days before the event.
- **Organisers:** see sales, create events, manage attendees, approve or decline refunds, and check people in at the door.

## Demo notes
- Payments and refunds are in **test mode**. No real money moves.
  - Card ending 4081: approved.
  - Card ending 5555: asks for an OTP; enter 123456.
  - Card ending 0002: declined.
- Data is saved in your browser (localStorage), so each device sees its own bookings.
- You don't need a login.

## Run locally
Open `index.html` in a browser. There is no build step.

## Tech
A single HTML file with plain JavaScript and CSS, using the Quicksand font. QR codes come from qrcodejs (cdnjs).
