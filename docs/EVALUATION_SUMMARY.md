# Technical evaluation summary (buyer-verifiable)

## Tests and quality

| Metric | Result |
|---|---|
| Total automated tests | 185 |
| Passed | 185 |
| Failed | 0 |
| Skipped | 0 |
| Run in a fresh virtual environment | ✅ 185/185 |
| Run inside the delivery copy itself | ✅ 185/185 |

Coverage is strong on: phone cleaning/normalization, deduplication and merging, scoring, database and concurrency, authentication and RBAC, the API, email (safe mocked SMTP/IMAP), recovery/resume, and UI rendering (AppTest). Coverage of live third-party sending is necessarily limited because it requires the buyer's own accounts.

## Google Maps live discovery (actually executed during verification)

- A limited live search (3 results) returned real businesses with names, phones, addresses, and GPS coordinates.
- Duplicate prevention was verified live: a second run excluding already-seen phones returned entirely different results (overlap = empty).
- Save + merge into the database was verified: 3 saved; re-inserting the same business merged correctly with no duplicate row.
- Per-search cap is honestly documented in code and docs: **50 results per search** (anti-ban protection).

## Clean install

1. `pip install -r requirements.txt` in a fresh venv — succeeded.
2. `pip check` — clean, no conflicts.
3. `python -m pytest tests -q` — 185 green.
4. First run creates an empty database; the first admin account is created from the UI setup form (no default passwords).

## Security and privacy

- No secrets, customer data, or sessions in the delivery copy or its git history (history was scanned in full).
- Passwords: Argon2id. API sessions: JWT (24h) with RBAC and login rate limiting.
- SMTP passwords are Fernet-encrypted before storage.
- Phone-based email QR linking, the phone remote-control UI, and the mobile app were **completely removed** from the delivery build (those routes return 404).

## What the buyer must provide

| Integration | Buyer provides |
|---|---|
| WhatsApp session | Own WhatsApp account + QR scan |
| Email SMTP/IMAP | Own mailbox + app password |
| Official Facebook | Meta developer app + OAuth permissions |
| Instagram | Own account (experimental — see limitations) |
| Live Google Maps | Installed Chromium (no account needed) |
| Overpass / Wikidata | Nothing (public) |
