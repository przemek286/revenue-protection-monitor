# Local encrypted backup and safe recovery

Backup creation, archive integrity and successful recovery are different outcomes. RPM's reviewed candidate supports a bounded encrypted database archive stored on the same hosting. Its built-in database restore is restricted to one RPM-owned SEO resources table. It is **not** a full WordPress, WooCommerce, file, order, customer, payment or inventory restore, and it is not off-host disaster recovery.

Keep a separate, appropriately protected off-host full-site backup and rehearse that provider's recovery procedure on staging. Host loss, account compromise, ransomware or a storage failure can affect both the site and a local archive. Encryption does not provide availability, authorization, key backup or a complete restore plan by itself.

## Archive scope and prerequisites

The reviewed candidate restricts database capture to supported transactional tables with primary keys; it enforces a maximum of 50,000 rows, 16 MiB of encoded database data and 64 KiB per row. Multisite database backup is unsupported. These are candidate limits, not promises for another release. A successful job should be interpreted against its preview and actual included and excluded data, not the words “database backup” alone.

Experimental file capture is disabled by default pending independent security review; RPM does not provide file restoration. Do not enable experimental features merely to increase a perceived coverage percentage. Archives may contain sensitive store data even when encrypted. Restrict access and retention, and never put an archive or path in a public issue.

An authorized operator must arrange an existing private writable backup directory outside both the WordPress root and web document root, without a web-server alias exposing it. The candidate uses the `RPM_BACKUP_DIRECTORY` configuration constant; `RPM_BACKUP_DOCUMENT_ROOT` identifies the real document root when a background context does not provide it. This is not an instruction for an agent to change production configuration. Ask the hosting administrator to verify permissions and exposure in the actual environment.

Protect the WordPress authentication salts and the stored backup key identifier through the organization's established secret-management procedure. Losing required key material can make existing archives unreadable. Do not publish salts, keys, archive contents, paths or recovery credentials. Consider what happens if the host is unavailable, not just whether a local job succeeded.

## Verify without overclaiming

A permitted backup request writes an archive and depends on background processing. Inspect the job outcome, creation time and scope. Where the installed release provides verification and preview, an authorized operator can use them to examine integrity and included/excluded tables; verification may itself perform a limited restore rehearsal using temporary tables, so it is not a strictly read-only action. An archive that passes this check is not proof of a complete site recovery or an independent off-host copy.

If a job is stuck or fails, inspect sanitized status, available storage, directory protection, supported database constraints and the scheduler. Do not move sensitive archives into a public directory to make a check pass. An optional pre-update archive is off by default in the reviewed candidate, and a failure does not necessarily stop the update; maintain an independent update backup and rollback plan.

## Limited restore workflow

Restore is a high-impact operation even when limited to a plugin-owned table. Full runtime restore follow-up was still in progress for the reviewed candidate; confirm what the actual installed release supports before relying on any step below.

1. Stop and identify the incident, affected environment, data owner and intended recovery objective. If orders, customers, files or the whole site need recovery, use a separately managed full-site recovery process rather than RPM's limited restore.
2. Preserve the current state and take an independent, restorable safety backup. Identify the archive, its origin, age and included/excluded tables without exposing its content. Establish a maintenance window and a rollback/escalation owner.
3. Rehearse the exact procedure on isolated staging with representative, protected data. Confirm the archive can be decrypted and verified, that the preview matches expectations and that unrelated tables remain untouched. Verify independently; a green badge alone is insufficient.
4. Obtain explicit human approval for the specific production restore, scope, timing and rollback. The candidate requires an authorized single-site administrator, HTTPS, relevant permissions, password reauthentication, explicit confirmation and a verified safety backup. The installed release may differ.
5. Perform the approved operation only through the supported interface. Observe completion and compare the restored table's intended function with the pre-agreed checks. Do not assume the site's orders or other data have been restored.
6. If a post-swap verification fails, treat the outcome as uncertain. Preserve evidence and escalate for manual review; do not blindly retry, delete retained tables or run additional recovery actions. Document what was and was not established.

An AI agent must not execute a restore, delete an archive, change backup configuration or create a public copy autonomously. Human approval and access to a tested independent recovery plan are essential.
