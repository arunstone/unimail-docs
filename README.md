# Unimail — documentation

**Unimail is a self-hosted, web-based email client that brings all your mailboxes
— Gmail, Outlook, Yahoo, or any IMAP account — into one fast, modern dashboard.**
It pairs with a hardened self-hosted mail server (docker-mailserver) so you can
run real mailboxes on your own domain, end-to-end — and the production stack
scores **10/10 on mail-tester.com**.

This repository is documentation only — the story, features, setup guide, and
the real-world blockers hit along the way. The application source code lives in
a private repository.

| Document | What's in it |
|---|---|
| [ABOUT.md](ABOUT.md) | Why Unimail exists, what it feels like to use, tech at a glance |
| [FEATURES.md](FEATURES.md) | The complete feature list |
| [SETUP.md](SETUP.md) | From-zero deployment guide — VPS, domain, DNS, HTTPS, mail DNS explained for beginners |
| [CHALLENGES.md](CHALLENGES.md) | The blockers we faced building it, and how each one was solved |

## Tech at a glance

- **Backend:** FastAPI · SQLAlchemy · PostgreSQL · APScheduler (background IMAP sync)
- **Frontend:** React · TypeScript · Vite · Tailwind · Zustand
- **Storage:** MinIO (S3-compatible) for attachments
- **Security:** Fernet-encrypted credentials at rest · JWT auth · nginx rate limiting · HTTPS
- **Mail server:** docker-mailserver — DKIM, SPF, DMARC, TLS, rspamd, fail2ban
- **Deploy:** Docker Compose behind an nginx reverse proxy
