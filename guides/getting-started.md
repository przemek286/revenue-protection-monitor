# Installation, updates and first checks

This guide is for a store owner or administrator who wants to introduce store health checks without treating a dashboard as a guarantee. The product is described at the [official product page](https://signalneural.com/revenue-protection-monitor/). This repository contains no installer. Documentation edition 1.0 reflects a development snapshot, not a verified public release; confirm every step against the authorized package and the actual environment.

## Before installation

1. Identify the store, owner, technical contact, production environment and staging environment. Record the installed WordPress, PHP, WooCommerce, theme and payment gateway versions without exposing credentials.
2. Confirm that an authorized release is actually available from the official product page or a verified channel identified there. Record the release version and check the file against any official checksum published for that exact release. No download link or release checksum is asserted in this repository.
3. The reviewed candidate declares WordPress 6.5 and PHP 8.1 as minimums, and WooCommerce 8.0 when WooCommerce features are used. These are source declarations, not certification of all newer combinations. Verify requirements for the package you receive. WooCommerce is needed for WooCommerce monitoring, not necessarily for every general site or SEO observation.
4. Prepare an independent, off-host full-site backup and verify a restoration in a safe environment. RPM's local archive is not a substitute. Check disk capacity and hosting access, and arrange a maintenance window if appropriate.
5. Test on a staging copy. Prevent staging from sending real customer emails, taking real payments or contacting live services unless explicitly authorized. Use only approved test data and a test gateway.

## Install and configure

If a final authorized ZIP is available, a WordPress administrator can use **Plugins → Add New → Upload Plugin**, select it, install and activate it. Labels can vary by WordPress version. The candidate describes single-site activation; do not assume network activation or multisite backup support. If activation fails, record a sanitized error and stop rather than changing server configuration blindly.

Open the product's setup guide and review its controls before enabling monitoring. Identify an eligible alert recipient and follow the interface's verification process. A recipient can be present but not eligible, verified or enabled for a particular priority. The first checkout health check examines selected settings, pages and order-flow information. Running a check may write results and make network requests; it is not a passive inspection. Ask the owner before initiating it.

After a permitted check, note its time, environment and result. Review which observations are unknown. If mail is tested, the test sends a real message: obtain approval and verify receipt independently. A received test is useful evidence of one mailbox route, but it does not prove that incident processing, every future alert or every recipient works.

## Update safely

Record the current version, the target package version and the approved rollback owner. Read the target release notes, including data migration and compatibility notes, if provided. Take an independent, restorable backup and rehearse the upgrade on staging using representative but protected data. Verify the gateway, checkout type, theme, caching and scheduler in the staging environment.

Use WordPress's normal plugin upload/update flow and review the replacement prompt. Do not delete existing settings or database records as a shortcut. After the update, confirm the version and inspect notices, scheduling, incident freshness and relevant integrations. Compare the resulting state with the pre-update baseline. WordPress administration or command-line startup can itself schedule events or perform a needed schema migration; this matters when a strictly read-only investigation is required.

An optional RPM pre-update archive, where available, is not an independent full backup and its failure does not necessarily block an update. Do not mistake an update warning for a verified rollback plan. If a significant check fails, stop and escalate to the operator who owns the change; use the independently rehearsed recovery procedure only with specific approval.

## Establish a baseline

Document which public pages and store flows matter, who is on call, how the host schedules WordPress tasks, and how delivery is verified. Note expected activity patterns: a low-volume shop may not have enough orders for an order-flow comparison. Agree how unknown or stale results are handled. Keep external uptime checks, gateway-provider status and independent backup monitoring in place.

For continuing operation see [checkout investigation](checkout-incidents.md), [alerts and scheduling](alerts-operations.md), and [backup recovery](backup-recovery.md). Account connection and billing are being corrected; do not use a checkout success page or a test transaction as proof that a paid entitlement has been provisioned.
