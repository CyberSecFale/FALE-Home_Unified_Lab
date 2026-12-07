# Encrypted off-site backup and recovery validation

**Date:** December 7, 2026 · **Project:** Operation LENNY / FALE Network Solutions

## Objective
Establish a budget-conscious off-site backup target for the Linux home lab and demonstrate an end-to-end recovery before introducing production data.

## Implementation
Bobby Falero provisioned a 5 TB Hetzner Storage Box, enabled account MFA, configured a dedicated passphrase-protected ED25519 key, disabled unnecessary SMB and WebDAV access, and verified SSH and SFTP connectivity from an Ubuntu backup coordinator. Restic 0.18.1 was installed and an encrypted repository initialized over SFTP. A temporary SSH agent was used for interactive testing; unattended authentication is not yet configured.

A local SSH timeout was traced to a changed DHCP address. Connecting to the currently assigned address restored access. Ethernet negotiation at 100 Mbps was observed; the cause remains unverified.

## Evidence and results
| Validation | Result |
| --- | --- |
| SSH and SFTP access | Passed |
| Repository initialization | Passed |
| Initial backup | One non-sensitive 59-byte file; 39 seconds |
| Snapshot listing | One snapshot verified |
| Restore to separate directory | Passed |
| SHA-256 comparison | Original and restored hashes identical |
| Full repository data check | One snapshot and two packs checked; no errors found |

## Scope and limitations
The test demonstrates recovery of one harmless file, not production coverage, automated backups, full-system recovery, or a service-level guarantee. Production credential readiness must be verified before real data is stored. Remaining work: define backup scope and exclusions, secure unattended authentication, retention and scheduling, monitoring and alerting, additional hosts, DHCP stability, Ethernet diagnosis and restart testing.

## Attribution
Hands-on implementation and terminal validation: Bobby Falero. Technical guidance and documentation: AI-JAKK (ChatGPT by OpenAI). Credentials, endpoint addresses, raw logs and operational identifiers are intentionally excluded from this public case study.
