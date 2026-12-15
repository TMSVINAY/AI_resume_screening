# Backup and Recovery

**Document ID:** DEP-004

## 1. What Is Backed Up

| Data | Method | Frequency | Retention |
|---|---|---|---|
| PostgreSQL | `pg_dump` full + WAL archiving for point-in-time recovery (PITR) | Daily full; WAL continuous | Daily 30 days; weekly 12 weeks |
| Object storage (resume files) | Bucket replication or `mc mirror` to backup bucket | Daily incremental | 30 days (matches DB retention) |
| Configuration / secrets | Secret store export (encrypted) | On change | Versioned in secret manager |
| Application images | Registry retention | Per release | Last 5 releases |

Backups are encrypted at rest. Backup access is limited to operators.

## 2. Retention vs Backups

Backups may contain deleted resumes until the backup expires (≤ 30 days). The
operator should know this: a deletion request is fully applied after backup
retention expires, or backups can be purged if required. Document this in the
privacy notice if applicable.

## 3. Recovery Targets

| Metric | Target |
|---|---|
| RPO (max data loss) | ≤ 15 minutes with WAL/PITR; ≤ 24 h with daily dump only |
| RTO (time to restore) | ≤ 4 hours on a single host |

## 4. Restore Procedure

### Database
1. Stop api and workers (prevent writes).
2. Create a new database instance or restore in place.
3. `pg_restore` latest dump (or PITR to timestamp).
4. Run `alembic current` to confirm revision matches the released app version.
5. Start api, verify `/health/ready`.
6. Spot-check: job list, candidate count, latest audit rows.

### Object storage
1. Sync backup bucket to primary bucket (or restore affected keys).
2. Verify a sample resume download through the API.
3. Check that DB rows reference existing keys (`storage_key` audit query).

### Consistency check after restore
- Count resumes where the storage object is missing.
- Count `resume_extractions` with no resume (FK prevents in DB).
- Report discrepancies in the drill notes.

## 5. Restore Drill

- Required in staging before Phase 7 sign-off and then quarterly.
- Use synthetic data in staging.
- Record: date, backup used, time taken, discrepancies, issues.
- A drill that has not been performed is a failed backup (report it as such).

## 6. Failure Handling

| Failure | Response |
|---|---|
| Daily dump failed | Alert on-call; rerun manually; check disk space |
| WAL archive interrupted | Alert; PITR window shrinks; fix archiving |
| Storage sync failed | Alert; rerun; compare object counts |
| Disk full | Alert; retention cleanup; expand volume |

## 7. What Is Not Backed Up

- Redis sessions and queue: acceptable to lose on restart (users log in again,
  queued tasks are recreated only if the DB shows statuses `queued`; Phase 7
  adds a startup requeue scan for stuck `queued` resumes older than 5 minutes).

## 8. Testing

- Monthly restore test in staging (Phase 7 onward).
- Verify restored app completes one upload → match flow.

## 9. Open Items

- Backup storage location and encryption key ownership (OQ-10).
- Whether the operator needs cross-region backup (OQ-10).
