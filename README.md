# Afterhours — Fest 2027

**Live app:** [https://keertanrayala-wq.github.io/afterhours-fest-booking/](https://keertanrayala-wq.github.io/afterhours-fest-booking/)

A responsive, browser-runnable prototype for a 100-seat college fest: event discovery, attendee and organizer views, five-minute holds, a checkout outcome simulator, digital pass display, and single-use check-in.

## Run locally

Open `index.html` in a modern browser. No build tools or dependencies are required. State is stored in browser `localStorage` under `afterhours_v1`. To reset the demo, clear that key in the browser's developer tools.

**Demo access:** choose either Attendee or Organizer demo at sign-in. The role selector is intentionally open in this preview; it is not production authentication. To exercise bookings, use separate browser profiles or clear local storage between flows. The organizer dashboard shows confirmed sales and validates a ticket code once.

## Technical choices

- Static HTML/CSS/JavaScript keeps the preview frictionless and dependency-free.
- A 100-seat capacity, ₹199 price, and 300-second hold are modeled in client state. A successful simulated checkout creates a ticket; failure or cancellation releases the hold.
- The ticket code is unique for the demo and can be checked in once. The displayed grid mark is only a visual stand-in, **not a standards-compliant QR code**.
- This is a front-end prototype, not a deployed production booking service. Browser local storage is per browser, can be edited by the user, and cannot coordinate simultaneous bookings across devices. The prototype cannot guarantee no overbooking under real concurrent demand.

## Production architecture and Razorpay Test Mode

A production deployment needs a trusted API and transactional database. Store users, inventory holds, orders, payment attempts, tickets and scan events in PostgreSQL. Acquire a seat by atomically inserting a hold only when `confirmed_count + active_hold_count < 100`, with a unique capacity/seat constraint and database transaction. Expire holds server-side after five minutes; a scheduled cleanup can reclaim expired holds, while every booking operation must also ignore expired holds. Use idempotency keys for reservation and payment creation.

Create Razorpay Orders on the server for exactly 19,900 paise using Test Mode keys (`RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`). Return only the public key and order details to the browser. Verify the checkout signature on the server with HMAC SHA-256 and the secret; never trust a browser success callback as payment proof. Confirm the booking only after verified payment, and reconcile webhook events (`payment.captured`, `payment.failed`, `order.paid`) with signature verification and idempotent event handling. Handle late payment after hold expiry with a defined refund/manual-review path; never silently issue a ticket beyond capacity or charge twice. If a payment succeeds but the response is lost, retry using the same order/payment identifiers and reconcile before creating another order.

For fair handling under sudden traffic, place a rate-limited waiting room or queue before reservation creation, then allocate holds in queue order. Use Postgres row/advisory locks or a single atomic inventory update; do not rely on application memory locks across multiple instances. Add retry/backoff for transient database errors, per-user hold limits, request throttling, monitoring and load tests. Ticket QR payloads should contain a high-entropy opaque ticket ID or signed token (no personal data), rendered by a QR library. Check-in must atomically mark an unused ticket as used and return the existing result on duplicate scans. Organizer routes require server-enforced role authorization and audit logs.

## Edge cases covered in the preview

- Sold out capacity disables booking.
- Failed/cancelled checkout releases the held seat and creates no ticket.
- Five-minute hold expiration automatically releases the seat.
- Organizer check-in rejects unknown and already-used ticket codes.

## Limitations before launch

No real Razorpay SDK/API call, verified identity, server-side inventory lock, cryptographic QR, cross-device state, email delivery, refund handling, or deployment is included. Publishing a real application and creating a GitHub repository require connected hosting/GitHub credentials and a configured Razorpay Test Mode account; none are available in this workspace session. Do not collect real payments using this prototype.
