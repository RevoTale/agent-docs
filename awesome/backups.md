# Awesome: Backups

| capability | status | package | source | notes |
| --- | --- | --- | --- | --- |
| encrypted-snapshots | required | restic | https://github.com/restic/restic | Client-side encryption, snapshots, integrity checks, and recovery. |
| append-only-filesystem-receiver | required | rest-server | https://github.com/restic/rest-server | Independent authenticated HTTPS receiver with append-only enforcement and persistent filesystem storage. |
| declarative-backup-jobs | preferred | resticprofile | https://github.com/creativeprojects/resticprofile | Static profiles, preparation hooks, scheduling, and monitoring. Run scheduling inside the backup container; isolate maintenance credentials. |
| snapshot-browsing | preferred | restic-browser | https://github.com/emuell/restic-browser | Optional desktop viewer. Recovery must remain possible with restic CLI. |

Apply these choices when adopting the [backup module](../modules/backups/doc.md). Existing backup systems require an explicit migration decision and verified recovery before replacement. Orchestration and viewing interfaces do not define the backup format or storage protection.
