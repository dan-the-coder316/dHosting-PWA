# dHosting all-flows prototype v2

## Run
Extract the ZIP, open a terminal in the folder and run:
`python -m http.server 8080`
Then visit `http://localhost:8080`.

## Routes
- Public site: `/#home`
- Customer account: `/#account`
- Admin dashboard: `/#admin`

## Added in v2
- Custom server address add-on (+£0.10/month; included on Iron and above)
- Plugin packs: 5 (+£0.05/month) or 10 (+£0.10/month)
- Approved plugin picker with example catalogue
- Priority support (+£0.02/month)
- Cross-play (+£1.00/month)
- Free Pterodactyl panel called out in the setup summary
- Whitelist, game mode, difficulty and selected gamerules in setup
- Admin plugin catalogue publishing fields (name, version, HTTPS download URL)
- Admin site notices, site options, account management and payment request form supporting Pay by Bank link or cash / manual instructions

## Important
This is a frontend prototype. It does not authenticate users, persist changes, send emails, charge payments, download or scan plugins, provision servers, connect to Pterodactyl, or enforce admin permissions. All demo records are fictional. The plan specs and prices are drafts. Review plugin downloads before approval; do not treat an entered URL as safe automatically. Legal pages are placeholders and are not ready to publish.


## PWA support (v3)
- Web app manifest and 192px / 512px icons
- Service worker with cached app shell and basic offline fallback
- Install button where the browser supports the install prompt
- iPhone instructions: open in Safari → Share → Add to Home Screen

Serve over HTTPS for real-device installation (localhost is accepted for local development). The external Chillax font uses Fontshare and may not be available offline until cached by the browser. This is an installable frontend shell only; accounts, requests, payments, push notifications and server actions still require the production backend.
