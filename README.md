# AutoLeadGen V3 — Evaluation Preview

> **Public preview only — this repository contains no source code.**
> The complete codebase is held in a separate private repository and access is granted to serious evaluators under an evaluation arrangement.

AutoLeadGen is a local-first system for discovering local and international businesses, cleaning and deduplicating their contact data, scoring them (0–100), managing them in a local CRM, and running supervised outreach via WhatsApp, email, Instagram, and Facebook — **with no paid subscriptions or paid API keys required**.

---

## Key capabilities

| Capability | Status |
|---|---|
| Google Maps discovery (real numbers only — never fabricated) | ✅ Live-verified |
| OpenStreetMap discovery via Overpass API | ✅ Live-verified |
| Wikidata discovery via SPARQL | ✅ Working |
| International phone normalization + landline detection | ✅ Tested |
| Five-level duplicate detection + smart merging | ✅ Tested |
| Lead scoring (0–100) | ✅ Tested |
| Local industry classification (TF-IDF, no external APIs) | ✅ Tested |
| Local CRM (SQLite/WAL) with lifecycle and follow-ups | ✅ Tested |
| WhatsApp: direct links + supervised web session | Requires buyer's own account |
| Email SMTP/IMAP with encrypted stored passwords | Requires buyer's own mailbox |
| Facebook Business Finder (official Meta Graph API) | Requires buyer's Meta developer app |
| Instagram DM (buyer's own browser/session) | Experimental — see limitations |
| REST API + WebSocket (JWT + RBAC) | ✅ Tested |
| Secure backup and restore | ✅ Tested |

---

## Architecture at a glance

```text
Streamlit UI (Arabic interface)
        |
        v
Services layer
        |-- Pipeline: Clean → Deduplicate → Score
        |-- Database: SQLite (WAL)
        '-- Integrations: Maps / Overpass / Wikidata / WhatsApp / Email / Facebook / Instagram

FastAPI + WebSocket (JWT/RBAC) sits on top of the same services layer.
```

Full details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Quality evidence (verifiable by the buyer)

- **185 automated tests — 185 passed / 0 failed** (in the development environment, in a clean virtual environment, and in the delivery copy itself).
- **Clean install proven:** fresh virtual environment from scratch → `pip check` clean → all tests green.
- **Google Maps live discovery proven:** real businesses extracted (name / phone / address / GPS), duplicate prevention verified live, and save + merge into the database verified.
- **Security:** Argon2id password hashing, JWT sessions with RBAC, Fernet-encrypted SMTP passwords, secrets generated locally only, API bound to localhost by default.
- **No customer data, sessions, or secrets in the delivery copy** — an empty database is created on first run, and the first admin account is created by the buyer (no default passwords).

Details: [docs/EVALUATION_SUMMARY.md](docs/EVALUATION_SUMMARY.md).

---

## Known limitations (stated transparently)

- Browser automation against Google Maps / WhatsApp Web / Instagram may violate those platforms' terms of use and can lead to account restrictions; use is the operator's responsibility. See [docs/KNOWN_LIMITATIONS.md](docs/KNOWN_LIMITATIONS.md).
- SQLite targets a single machine — not a multi-tenant SaaS backend in this build.
- Live sending on any platform requires the buyer's own accounts and permissions; no untested live-send success is claimed.

---

## Request access / contact

To request evaluation access to the full private codebase:

- Open an issue here titled **"Evaluation access request"** with your company name, **or**
- Email: **taiemfahmy19@gmail.com**

> Access is granted for evaluation only. Copying, redistribution, or commercial use without a written agreement is prohibited (see [LICENSE](LICENSE)).
