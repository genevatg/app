# Geneva TG Hospitality V4 — isolated mobile preview

This folder is an **unconnected prototype**, not a production application.

## Structure
- `index.html`: mobile navigation and screen markup
- `styles.css`: responsive styling
- `app.js`: local-only preview interactions

## Architecture for implementation
Keep the existing production app and Supabase data untouched until acceptance testing.

1. **Volunteer access (anonymous):** browse upcoming visits and public hospitality needs; submit a scoped offer via existing secure portal workflow. Never expose private addresses or contact details.
2. **Authenticated volunteer:** verified email identity, own offers/assignments, limited notification preferences, private photo access only after authorization.
3. **Coordinator:** manage speaker visits, precise needs and eligibility, assign or withdraw volunteers, confirm restaurants and participants, publish a privacy-filtered Hospitality Team overview.
4. **Meals:** speaker, date, meal, capacity, optional dish.
5. **Accommodation:** coordinator-defined need category (brothers/sisters/couple/family), volunteer matching, capacity, stay dates.
6. **Transport:** coordinator-defined plane/bus/train/other, exact pickup/drop-off, time, number of passengers, contact details shared only with confirmed driver.
7. **Restaurant:** organizer or joiner, Geneva directory, cuisine and observed price filters, personal favorites, actual volunteer count versus covers, reservation confirmation, address/time shared to participants and coordinator.
8. **Photos:** private Google Drive albums; no upload/download until verified authentication, permission model and consent/moderation are implemented.
9. **Archive:** historical visits and assignments retained, expired needs not offered as new opportunities.

## Non-negotiable checks before launch
- Existing live needs, offers, assignments and email invitations remain functional.
- No real submission from preview UI until backend and authorization are ready.
- Anonymous users cannot access private contacts, addresses, photos or administrative actions.
- Every state transition and restaurant booking is server-validated and auditable.
- Verify iPhone Safari and Android Chrome, including small screens and safe areas.
- Test withdrawal, duplicate joining, changing organizer, participant totals, meal capacity and historical archive.
- Review third-party photo licensing and the non-official Geneva tower-inspired logo.
- Never publish private API keys, portal tokens or Supabase service-role secrets.

## Status
Preview navigation and illustrative filters are implemented. Backend integration, real restaurant search, favorites persistence, identity, photos, production deployment and end-to-end tests are **not implemented**.
