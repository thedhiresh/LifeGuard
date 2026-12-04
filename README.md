# LifeGuard — Personal Emergency Response Website

A responsive frontend starter built with HTML5, CSS3 and vanilla JavaScript.

## Run locally

1. Extract `lifeguard.zip`.
2. Open the `lifeguard` folder in VS Code.
3. Start a local server (recommended):
   - VS Code: install/use **Live Server**, then choose **Open with Live Server**.
   - Or run `python -m http.server 5500` from this folder and open `http://localhost:5500`.
4. Allow network access for the CDN libraries and OpenStreetMap tiles.
5. Allow browser location permission when you explicitly request GPS.

Geolocation generally requires HTTPS or `localhost`; opening the HTML directly with `file://` may block it.

## Included

- Responsive dashboard and navigation
- SOS confirmation flow, one-time GPS retrieval, prepared SOS message
- SMS and WhatsApp hand-off to the user's device/app (manual send confirmation)
- Editable regional emergency service numbers (blank until configured)
- Medical profile form, text export, PDF export and printable view
- Consent-gated QR code with a selected medical summary
- Emergency contact CRUD, click-to-call and contact selection
- Session-only document upload, preview-independent download and delete
- One-time GPS coordinates, Leaflet/OpenStreetMap map, copy/share links
- First-aid and safety information, activity history, theme toggle and JSON export

## Important limitations — not production-ready

This is a **frontend prototype**, not a certified emergency dispatch system. It does not contact emergency services, verify phone numbers, automatically send SMS/WhatsApp messages, or confirm message delivery.

- The current implementation stores data in JavaScript memory only. Reloading/closing the page clears the session data and uploaded files.
- Do not use this demo to store real medical records, identity documents, passwords or other sensitive information.
- QR codes contain the selected medical summary directly. Anyone who scans the QR can read it.
- GPS is requested only after a user action. No silent/background tracking is implemented.
- SMS and WhatsApp open the user's messaging app. The user must review and send the message.
- Emergency phone numbers are intentionally blank. Configure and verify local numbers before any testing; do not rely on example numbers.
- Third-party CDN libraries, Google Fonts, Leaflet tiles and OpenStreetMap require internet access.

## Production backend architecture

For real deployment, add:

1. **Authentication:** Node.js + Express, secure sessions or short-lived access tokens, MFA for privileged access, rate limiting and CSRF protection.
2. **Database:** MongoDB or PostgreSQL. Store medical data with encryption at rest and strict user-level authorization.
3. **Transport:** HTTPS only. Validate and sanitize every server-side input. Use secure, HttpOnly, SameSite cookies.
4. **Documents:** private object storage (not public URLs), malware scanning, file type/signature validation, size limits and short-lived signed download links.
5. **SOS messaging:** integrate a trusted SMS gateway (for example, a locally supported provider) from the backend. Keep credentials in environment variables, never frontend JavaScript. Record provider message IDs and delivery callbacks; report delivery only when the provider confirms it.
6. **Audit & privacy:** explicit consent, access logs, retention/deletion policy, data export, session timeout and breach response plan.
7. **Emergency data:** verify phone numbers and operational procedures with local authorities. Clearly state geographic coverage and service limitations.

Example backend environment variables (do not commit real values):

```env
PORT=3000
DATABASE_URL=
SESSION_SECRET=
SMS_PROVIDER_API_KEY=
SMS_SENDER_ID=
```

## External libraries

- Font Awesome 6.5.2
- Leaflet 1.9.4 + OpenStreetMap tiles
- jsPDF 2.5.1
- QRCode.js 1.0.0

These are loaded from public CDNs in `index.html`. Pin versions and review licenses/security before production use.
