# Centralized encrypted project backup and recovery
December 8, 2026 (Central time) | Operator: Bobby Falero, FALE Network Solutions | AI-assisted planning and documentation: AI-JAKK (ChatGPT).

## Objective
Extend the December 7 test repository into a verified workstation-to-server-to-offsite backup workflow. Preserve project files without interrupting running services.

```mermaid
flowchart TD
 A[Linux workstation: original] -->|Rsync over SSH| B[Linux backup server: restricted staging]
 B -->|Restic encrypted SFTP| C[Offsite storage]
 C -->|Restore and verify| D[Isolated recovery directory]
 B -->|Checksum comparison| D
```

## Execution
1. Checked server uptime, storage, memory, monitoring services and negotiated 1 Gbps full-duplex Ethernet.
2. Inventoried Docker bind mounts and database volumes without starting stopped services.
3. Created staging directories with mode 700; corrected an intermediate directory initially created with mode 775.
4. Transferred a synthetic 58-byte test file using rsync over SSH, matched SHA-256 at both ends, backed up to Restic, restored and confirmed byte equality.
5. Dry-ran a website project transfer, copied the selected source, deployment and supporting assets, then used checksum-mode rsync dry run to confirm no differences.
6. Created encrypted offsite snapshot, restored into an isolated directory with Restic verification, and compared the recovered tree against staging using checksum-mode rsync dry run with deletion detection.

## Observed results
| Metric | Result |
|---|---:|
| Regular files | 9,812 |
| Symbolic links | 10 |
| Logical data | 371.997 MiB |
| Added repository storage | 130.888 MiB |
| Reduction in added storage | 64.8% |
| Backup elapsed | 1m 50s |
| Restore elapsed | 13s |
| Restic verified files | 9,812 / 9,812 |
| Comparison transfer / deletion | 0 / 0 |

Sanitized terminal evidence (transcribed from actual output):
```text
9812 / 9812 files verified
Number of created files: 0
Number of deleted files: 0
Number of regular files transferred: 0
Total transferred file size: 0 bytes
```

## Scope and limitations
Three copies exist across separate systems including one offsite copy; this is a foundation for 3-2-1, not proof of distinct media types or immutable retention. File-level recovery passed; isolated application startup has not been tested. Staging encryption at rest is unverified. Authentication is manual and repeated passphrase prompts remain. Database project backup, scheduling, retention policy, monitoring alerts and independent rebuild remain open. Client retention/offsite authorization was not independently verified. No customer content, identifiers, paths, credentials or infrastructure addresses are published.

## Skills demonstrated
Linux administration, Docker storage discovery, least-privilege directory permissions, SSH, rsync, Restic, SFTP, integrity testing, recovery validation and operational documentation.
