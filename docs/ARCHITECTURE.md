# Architecture (evaluation overview)

```text
Streamlit UI (app.py + ui/views/*)
        |  calls services directly (same process)
        v
Services (lead_service, outreach_service, export_service, ai_service)
        |
        |-- Pipeline (cleaner -> deduplicator -> scorer)
        |-- Database (repository -> SQLite/WAL)
        '-- Integrations (maps / overpass / wikidata / whatsapp / instagram / facebook / email)

FastAPI (api/main.py) -- same services and repository -- JWT + RBAC + WebSocket
```

There is no network layer between the UI and business logic: the UI calls services in the same process. The API is a thin second layer over the same services (for external automation), bound to localhost by default.

## Modules

| Folder | Responsibility |
|---|---|
| `config/` | Settings, statuses, templates, scoring weights, country data |
| `core/` | Security (Argon2id / JWT / Fernet / RBAC), user management, cancellable background tasks |
| `database/` | SQLite in WAL mode, atomic transactions, Online Backup API backups, safe migrations |
| `pipeline/` | Phone/website cleaning and normalization, five-level deduplication + smart merge, 0–100 scoring |
| `services/` | Lead save/merge/classification, outreach queue and message templates, export, local TF-IDF classification |
| `integrations/` | Live Google Maps, Overpass, Wikidata, WhatsApp, Instagram, Facebook (official Meta OAuth), SMTP/IMAP email |
| `api/` | REST + WebSocket: auth, leads, discovery, tasks, email inbox/poll, metrics, notifications, backup |

## Design decisions

- **SQLite + WAL:** right-sized for a single machine — strong transactions and consistent backups without locking writers. Not multi-tenant (no per-tenant data separation) — see KNOWN_LIMITATIONS.
- **No paid keys:** free discovery sources (Maps via browser, OSM, Wikidata) and local TF-IDF classification instead of an external LLM.
- **Supervised outreach:** DO_NOT_CONTACT and NOT_VERIFIED are blocked at the service layer, every interaction is logged, and human-like delays plus daily caps are built in.

## Security (summary)

Argon2id password hashing, 24h JWT sessions with RBAC, Fernet encryption for SMTP passwords, rate limiting on login, secrets generated locally in the data folder only (never in code), API on localhost by default, and no default passwords anywhere.
