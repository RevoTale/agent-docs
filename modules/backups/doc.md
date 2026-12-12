# Overview
Encrypted backup and recovery policy for persistent services, including Docker Compose and Docker Swarm. Clients prepare and encrypt snapshots; an independently administered receiver enforces append-only access.

# Project structure
Keep backup configuration, preparation scripts, and recovery instructions in the existing infrastructure layout. Keep credentials and writable runtime state outside tracked configuration.

# Strict rules
- MUST load tool choices from [awesome/backups.md](../../awesome/backups.md).
- MUST inventory databases, objects, files, application encryption keys, and configuration needed for recovery. Define the acceptable data-loss window, recovery time, schedule, retention, and owner per recoverable service.
- MUST keep source selection, exclusions, schedules, and retention in readable version-controlled configuration. Supply credentials through secret files or the deployment's secret mechanism.
- SHOULD use resticprofile with an in-container scheduler for independent jobs, preparation hooks, and notifications. MAY use Dagu for explicit workflow dependencies or distributed orchestration.
- MUST use a compatible pg_dump client for PostgreSQL and online backup for SQLite. MUST NOT treat a raw copy of an active database volume as a consistent backup.
- MUST define S3 source coverage explicitly, including whether versions, metadata, and bucket configuration are preserved. Independent database and object copies MUST NOT be described as an atomic cross-system snapshot.
- SHOULD execute near the data and upload directly. MAY collect prepared remote data over verified TLS or SSH. Swarm jobs reading node-local volumes MUST be constrained to the node holding those volumes.
- MUST fail when required preparation or source reads fail, including restic's incomplete-snapshot exit status. Independent services SHOULD have independent jobs.
- MUST encrypt snapshots with restic before upload, verify HTTPS certificates, protect plaintext staging, and keep an independent recovery copy of the repository password.
- MUST operate the default rest-server receiver outside the protected workload's administrative boundary, with authentication, persistent disk storage, HTTPS, and append-only enforcement. Production credentials MUST NOT bypass enforcement through SSH, filesystem access, or another storage API.
- MUST treat rest-server as a REST receiver backed by a filesystem, not an S3 proxy. The receiver does not need the restic decryption password.
- MUST isolate repositories and credentials across trust boundaries. Append-only permits reads and additions; it does not prevent disclosure after a client holding the repository password is compromised.
- MUST run forget/prune from a separate trusted maintenance environment. MAY use resticprofile there with separate configuration and credentials. Production MUST NOT hold maintenance credentials. Viewer credentials SHOULD have read-only storage access.
- MUST protect a recent recovery window with keep-within when pruning append-only repositories and monitor suspicious timestamps and snapshot growth. Count-based retention alone is insufficient against injected snapshots. The protected window MUST exceed the expected compromise-detection and response time.
- MUST retain an independently protected offsite or offline copy and monitor capacity. Append-only does not prevent storage exhaustion, compromise of the receiver, or deletion by an authorized maintenance client.
- MAY use direct S3 with a documented equivalent protection design. Denying DeleteObject alone is insufficient because writes can replace keys. Versioning and Object Lock protect object versions; recovery from overwritten keys or delete markers and compatibility with repository locks and pruning MUST be tested for the selected provider.
- MUST report the actual snapshot ID, source coverage, file counts, sizes, exclusions, and failures. MUST monitor missed successful runs independently of the runner's status file.
- MUST periodically verify stored data and restore representative files and databases into an isolated target. Basic restic check or pg_restore --list alone does not establish successful recovery.
- MUST prove backup, browsing, restore, and denial of overwrite/deletion using production-equivalent restricted credentials before declaring adoption complete. Existing backup coverage MUST remain available until replacement recovery is verified.

References: [rest-server](https://github.com/restic/rest-server), [append-only retention](https://restic.readthedocs.io/en/stable/060_forget.html#security-considerations-in-append-only-mode), [repository checks](https://restic.readthedocs.io/en/stable/045_working_with_repos.html), [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html), [resticprofile status limitation](https://github.com/creativeprojects/resticprofile/issues/619).

# Working Agreements
- MUST clarify unresolved recovery requirements and document approved exceptions before finalizing the backup policy.
