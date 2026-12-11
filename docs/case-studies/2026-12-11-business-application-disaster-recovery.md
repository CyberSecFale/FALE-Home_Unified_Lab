# Operation LENNY — Business application preservation and offsite disaster recovery

December 10–11, 2026 (Central time) | Operator: Bobby Falero, FALE Network Solutions | AI-assisted planning and documentation: AI-JAKK (ChatGPT).

**Outcome: PASS — 100% of the selected recovery archive and its checksum file successfully restored and verified.**

## Incident and objective

A newer client website preview appeared to be missing from the version previously reviewed. An original deep link supplied by the operator revealed the expected content on mobile and desktop. The objective was to locate and preserve the working deployment before changing any application files or rebuilding the site.

## Investigation

- Inspected Tailscale serving configuration, Docker container status and the Nginx read-only bind mount.
- Identified the actual deployment directory and matched the visible homepage headline to the on-disk HTML.
- Inventoried the homepage, three species planner files, service guide, images and supporting resources. The deployment occupied approximately 33 MiB of disk space.
- Distinguished development source from deployed content; no evidence yet establishes that the earlier backup was missing the newer files.
- Identified a URL fragment that can cause a visitor to land partway down a page. Supplied the fragment-free homepage URL for client review; broader navigation testing remains separate.

## Recovery architecture

```mermaid
flowchart TD
 A[LENNY - Live Nginx deployment] -->|Read-only inspection and archive| B[Independent tar.gz archive]
 B -->|SHA-256 and rsync over SSH| C[CW-NODE01 - Backup staging]
 C -->|Restic encrypted backup over SFTP| D[Hetzner offsite repository]
 D -->|Restore with verification| E[Isolated recovery directory]
 B -->|Original SHA-256 reference| F[Integrity comparison]
 C -->|Staged SHA-256| F
 E -->|Restored SHA-256| F
 F --> G[PASS - All selected files verified]
```

## Execution and results

1. Created a timestamped gzip-compressed tar archive outside the live deployment at 22:55 Central on December 10.
2. Tested gzip integrity and generated a SHA-256 fingerprint.
3. Transferred the archive and checksum file to the secondary Linux server using rsync over SSH; independently calculated the staged archive hash and matched the original.
4. Confirmed access to the existing encrypted Restic repository and retained earlier snapshots.
5. Created a dedicated deployment-recovery snapshot at approximately 23:04 Central.
6. Restored that exact snapshot into a separate directory using Restic verification, then independently calculated the restored archive SHA-256. All three archive hashes matched.

| Metric | Observed result |
|---|---:|
| Live deployment disk usage | 33 MiB (rounded) |
| Recovery data processed | 30.489 MiB |
| Additional repository data stored | 30.495 MiB |
| Backup elapsed | 82 seconds |
| Restore elapsed | 4 seconds |
| Restic file verification | 2 / 2 (100%) |
| SHA-256 discrepancies | 0 |
| Archive recovery outcome | PASS |

### Sanitized terminal evidence

Transcribed from operator-provided terminal screenshots; this is not a raw terminal capture.

```text
Files: 2 new, 0 changed, 0 unmodified
processed 2 files, 30.489 MiB in 1:22
snapshot [redacted] saved

Summary: Restored 7 files/dirs (30.489 MiB) in 0:04
[0:00] 100.00% 2 / 2 files verified
finished verifying 2 files
```

The original, staged and cloud-restored archive fingerprints were identical. No live deployment restart or overwrite was performed during recovery. The operator subsequently prepared a guided video and website review for stakeholders.

## Scope and next steps

The archive recovery was 100% successful: both selected files were verified and the archive was byte-identical by SHA-256 comparison. This is not yet an isolated application redeployment test or proof that every interactive feature works. The four-second restore measures the archive retrieval step, not total business recovery time. Source/deployment reconciliation, navigation testing, application startup from restored files, scheduled backups, retention policy and maintenance remain separate objectives. Three copies across separate systems including offsite storage support a 3-2-1 strategy; distinct media types and immutability have not been independently verified. Client identity, URLs, raw screenshots, credentials, private paths and repository identifiers are withheld; offsite retention authorization was not independently verified.

## Related engineering work

- [Initial encrypted cloud backup and recovery](2026-12-07-cloud-backup-recovery.md)
- [Centralized project backup and recovery](2026-12-08-project-cloud-backup-recovery.md)

## Skills demonstrated

Linux administration, Docker/Nginx deployment inspection, secure remote access, incident triage, archive creation, SHA-256 integrity validation, Rsync, SSH, SFTP, Restic, isolated restore testing and business continuity documentation.
