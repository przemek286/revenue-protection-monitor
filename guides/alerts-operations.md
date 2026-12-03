# Alerts, WP-Cron and daily operations

An alerting system has several stages. A detector must observe an eligible condition, an incident must be created or updated, a notification must be eligible for a recipient, background work must run, WordPress must submit a message to its mail system, and the mail provider must deliver it to a mailbox. A break at any stage can leave an operator uninformed. Monitor these stages separately.

## Local alerts and weekly summary

The reviewed Free behavior includes local critical P0 incident email, subject to monitoring, email, eligibility, verification and background processing. It is not a promise that every incident or lower priority produces an email. Ensure an intended recipient is active, verified and enabled for the relevant channel and priority. The correct routing can depend on the installed version and configuration.

The Free weekly report is separate and must be explicitly enabled. It is off by default in the reviewed candidate and uses the WordPress administrator email. A weekly digest does not replace urgent incident routing; an urgent alert does not mean a weekly report is enabled. There is no automatic trial. Account connection and paid billing flows were being fixed at review; verify the current offer and actual entitlement with the official product site before relying on them.

## Mail acceptance is not delivery

When `wp_mail` returns success, WordPress accepted the send request; it does not establish that the mail provider sent the message, that a remote server accepted it, or that a person received it. Provider events, mailbox folders and, when appropriate, recipient confirmation supply later evidence. A direct test message is not the same path as an incident notification processed through the queue.

For a missing critical alert, ask in order:

1. Was monitoring enabled, and was a qualifying P0 incident actually observed? Is the incident new or a repeated update governed by a notification policy?
2. Was email enabled, and was the intended contact active, verified and eligible for the incident's priority? Check the installed version's routing rules.
3. Was the work queued and processed? Compare task timestamps and any backlog with the incident time. A queued item is not a sent message.
4. Did WordPress accept a send request? If so, check provider-side delivery, rejection, suppression and mailbox spam using authorized, minimized evidence.
5. Does the weekly report have its own opt-in and a valid administrator mailbox? It can fail independently of the urgent alert.

Do not paste SMTP passwords, verification links, provider credentials or customer messages into tickets. Sending a test email, retrying a queue or changing SMTP/DNS is a state-changing operation and requires an explicit authorized request.

## WP-Cron and queues

WordPress scheduled events are target times, not guarantees. WP-Cron is normally triggered by site requests unless the operator provides a reliable separately configured trigger. A quiet site, host restrictions, task errors, resource exhaustion or an unavailable database may delay work. A local monitoring plugin may not run or notify if the host or WordPress itself is down; use independent external availability monitoring.

The inspected candidate registers background workers for queue processing, pending checks, notifications, backups, SEO and weekly reporting. Exact schedules and task names can change. Rather than relying on nominal frequency, compare last successful runs, pending work and actual output with the expected operating window. Avoid treating a scheduled timestamp as proof of execution.

A read-only investigation should prefer existing sanitized exports and host-side scheduler or provider status that the owner has authorized. Loading WordPress admin or command-line tools can itself schedule missing events or run a schema migration. Assess that risk and get approval before bootstrap. Running a worker, retrying a job, triggering cron, or generating a report may send mail or make other changes; do not perform these operations automatically.

## Operating rhythm

At handover, confirm the named primary and backup contacts, severity definition, time zone and escalation path. During the day, inspect fresh critical issues first and verify the incident before taking action. Periodically sample alert delivery, queue age, backup status and the external uptime service with approved tests. Record who owns a failed test and when it must be retested.

After an incident, separate observation, impact, hypothesis, approved response and verified outcome. Keep a timeline with the time source. If the exact start time is unknown, record a range rather than inventing precision. Close only when the responsible person accepts the remaining uncertainty. See [agency operations](agency-faq.md) for a repeatable handoff and privacy checklist.
