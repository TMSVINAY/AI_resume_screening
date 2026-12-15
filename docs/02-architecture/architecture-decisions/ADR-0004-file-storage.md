# ADR-0004 — Resume File Storage: Private S3-Compatible Object Storage

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

Uploaded resumes are personal data. Files can be up to 10 MB, batches up to
100 files. Files must be private, deleted on retention expiry, and stored
independently of application servers.

## Options

| Option | Pros | Cons |
|---|---|---|
| A. Local filesystem | Simple | Not shareable across workers/servers; disk loss risk; path traversal risk |
| B. Database BLOBs | Single backup | Large DB, slow queries, bloated backups |
| C. S3-compatible object storage (MinIO self-hosted, or S3 provider) | Private buckets, presigned URLs, scales, easy lifecycle rules | One more service; must keep bucket private |

## Decision

Choose **Option C**. Use a private bucket with:

- Random object keys: `resumes/{resume_uuid}/{random}.{ext}` (no original name,
  no user input in path).
- Server-side encryption (SSE-S3 or volume encryption).
- Block all public access.
- Access only through the API. API streams the file after authorisation, or
  issues a presigned URL valid ≤ 5 minutes (used for the PDF viewer).
- `Content-Disposition: attachment` for download; inline PDF preview only in a
  sandboxed viewer.
- Daily lifecycle check aligns with DB retention job.

## Consequences

- Local development uses MinIO in Docker Compose.
- Backup includes the bucket (see `docs/09-deployment/backup-and-recovery.md`).
- Access logs record `resume.viewed` and `resume.downloaded`.
