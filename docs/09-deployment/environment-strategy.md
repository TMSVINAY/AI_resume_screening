# Environment Strategy

**Document ID:** DEP-001

## 1. Environments

| Environment | Purpose | Data | Access | URL example |
|---|---|---|---|---|
| Local | Developer machine with Docker Compose | Synthetic seeds only | Developer | `http://localhost:3000`, API `:8000` |
| Development (shared) | Integration of phase work | Synthetic + test data only | Dev team, CI deploy | `https://dev.example.internal` |
| Staging | Pre-production verification, restore drills | Synthetic data only (no real resumes) | Dev team, product owner | `https://staging.example.internal` |
| Production | Live use | Real candidate data | Operators, users | `https://app.example.org` |

**Rule:** real candidate resumes are allowed only in production. Staging uses
synthetic data so restores and debugging do not expose real personal data.

## 2. Parity

All environments run the same containers and the same stack. Differences:

| Item | Local | Dev | Staging | Production |
|---|---|---|---|---|
| TLS | No (http) | Yes | Yes | Yes |
| Workers | 1 | 1 | 2 | 4+ |
| LLM enabled | Optional | Off | Off | Off by default |
| Backups | No | No | Daily | Daily + PITR |
| Data | Synthetic | Synthetic | Synthetic | Real |
| Auto-deploy | No | Yes from `dev` | Manual/tag | Manual approval |
| Rate limits | Loose | On | On | On |

## 3. Promotion Path

```text
feature branch ──PR──▶ dev branch ──deploy──▶ dev env
                           │
                           └──tag rc──▶ staging env (tests + drills)
                                          │
                                          └──approve──▶ production
```

## 4. Configuration

All configuration is environment variables (see
`configuration-management.md`). No environment-specific code branches. The
frontend gets public config at build time (API base URL) and secrets never
reach the browser.

## 5. Seed Data

- Local and dev seed: roles, permissions, one admin user (random password
  printed once by the seed command or set via env), default settings, sample
  skill taxonomy, and synthetic example resumes optionally.
- No default production password. Production bootstrap admin uses
  `BOOTSTRAP_ADMIN_EMAIL` + one-time generated password shown once in logs of
  the bootstrap command (not stored in logs of the app).

## 6. Release Versioning

- Tag format: `vMAJOR.MINOR.PATCH`.
- `MATCHER_VERSION` and DB migration revision are stored at runtime and shown
  in Settings.

## 7. Open Items

- Hosting provider choice (cloud VM vs managed services) is open (OQ-09).
- Backup storage location and encryption key ownership (OQ-10).
