# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Security
- Go 1.26.11 and patched `chi`, `go-redis`, `pgx`, `x/net` and `x/text`: `govulncheck` now
  reports 0 vulnerabilities reachable from the API (previously 43, mostly in the Go 1.23 standard library).
- Worker: `py7zr` 1.1.3 and `pyzipper` 0.4.0, the libraries that open untrusted archives
  (8 known advisories fixed).
- Web: lockfile refresh and Vitest 5 remove the critical and high advisories in build and test tooling.
- Docker images: Go 1.26 for the API, Node 22 for the web app.
- `CONTRIBUTING.md`, `SECURITY.md` and issue templates.

### Added
- Free-tier hosted deployment: Render blueprint with Neon, Cloudflare R2 and Aiven; optional VM
  deployment with Caddy; 10 MB hosted upload cap.
- Azure support: pluggable object storage (`STORAGE_BACKEND=minio|azure`) with Azure Blob SAS
  uploads, `upload_headers` in the upload-initiate response, and `REDIS_TLS` for TLS-only Redis.
- `docker-compose.azurite.yml` to exercise the Azure Blob path locally against Azurite.
- Manual Azure deployment guide, an OIDC-authenticated `Deploy to Azure` workflow, and a Static
  Web Apps SPA fallback config.

### Changed
- The worker exits between jobs on SIGTERM instead of mid-job, so scale-to-zero cannot strand jobs.
- The Azure SDK's per-request INFO logging is suppressed.

### Security
- `API_KEY` is now enforced on `/api/v1/*` (constant-time compare) when `AUTH_ENABLED=true`; it was
  previously ignored, leaving hosted APIs, including admin settings via a spoofed `X-User-Roles`
  header, open. Startup fails if auth is enabled without a key. The UI sends `VITE_API_KEY`.

## [1.0.0] - 2026-10-24

First tagged release.

### Added
- Presigned direct-to-MinIO uploads (multi-GB) through an nginx proxy tuned for large bodies.
- Recursive archive extraction for ZIP, RAR4/RAR5, TAR, TAR.GZ/TGZ and 7Z, with password
  support (`PASSWORD_REQUIRED` → unlock → resume) and depth, count, size and expansion-ratio guards.
- Parsers for TXT/LOG, CSV, JSON/JSONL and generic text. XML, XLSX and PDF are registered scaffolds.
- IOC extraction: IPv4, emails, URLs, domains, timestamps, MD5/SHA1/SHA256, CVE IDs, Bitcoin addresses.
- Infostealer log handling: filename/directory routing, a credential-block grammar across
  stealer families, and SHA-256 password hashing.
- Categorized job view in the UI (Credentials, Cookies, Autofill, System Info, …).
- OpenSearch indexing of records and files, the search API, a dashboard API and the admin settings API.
- Architecture diagram, demo recording, MIT license and this changelog.

### Fixed
- Stealer-log passwords are hashed again; one commit had stored them in plaintext.
- Raw `PASS:` lines in password dumps are redacted before they are persisted or indexed.
- Every multi-file `.7z` failed CRC checks after its first member.
- AES-encrypted ZIPs (the 7-Zip/WinZip default) failed after the correct password was given.
- RAR extraction never worked in the worker image: no `unar`/`unrar` backend was installed.
- The ingestion queue was consumed LIFO (`RPUSH` + `BRPOP`) and is now FIFO.
- Credential entities rendered as `[object Object]` in the UI.
- `.env.example` pointed the UI at an unpublished API port, so a fresh clone could not connect.
- `create_sample_archives.py` resolved fixtures under `infra/` and always failed.
- CI only triggered on `main`; the default branch is `master`.

[1.0.0]: https://github.com/chanchalvdev/parser-app/releases/tag/v1.0.0
