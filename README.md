# Revenue Protection Monitor documentation

**Official product page: [Revenue Protection Monitor by SignalNeural](https://signalneural.com/revenue-protection-monitor/)**

Revenue Protection Monitor (RPM) is a WordPress monitoring plugin intended to help store operators investigate WooCommerce checkout, technical SEO and selected site-health signals. It brings incident evidence and local backup tools into an operational workflow: observe, verify, prioritize and escalate. It is not a payment guarantee, an external uptime service, a replacement for independent backups or proof of lost revenue.

This repository is **documentation only**. It distributes no plugin source or plugin ZIP, is not a release channel, and has no LICENSE file granting rights to the documentation or plugin. Obtain any available authorized download and current commercial information through the official product page. Do not assume that a download or paid plan is currently available.

## Start here

- [Installation, updates and first checks](guides/getting-started.md)
- [WooCommerce checkout and incident investigation](guides/checkout-incidents.md)
- [Technical SEO and canonical URL troubleshooting](guides/technical-seo.md)
- [Alerts, scheduling and operations](guides/alerts-operations.md)
- [Local encrypted backup and safe recovery](guides/backup-recovery.md)
- [Agency playbook, FAQ and glossary](guides/agency-faq.md)
- [Polski przewodnik dla właścicieli sklepów i agencji](guides/przewodnik-pl.md)
- [Capability and status matrix](capabilities.md)
- [AI-agent operating boundaries](AGENTS.md), [agent navigation](llms.txt) and [public product facts](product-facts.json)

## What an operator can learn

An incident is an indication worth investigating, not a verdict. Checkout signals depend on the installed version, configuration, customer activity, scheduling and the specific integration. A successful page response does not prove that a customer can complete payment. Likewise, an SEO check describes a bounded set of observations, not a search ranking. Local encrypted database archives are useful only within their stated scope; they are not off-host disaster recovery.

Free local operation includes eligible critical P0 email alerts and a separately enabled weekly summary. There is no automatic trial. Email requires correct settings and background processing; acceptance by WordPress mail is not delivery. See the official page for the current offer rather than relying on a historical price or an unverified account flow.

## Document provenance and release caution

Documentation edition 1.0, prepared 3 December 2026. The descriptions were reviewed against a local **0.34.3 development candidate** and existing local product documentation; that candidate is **not represented as a public release**. Canonical context improvements and full runtime order/restore follow-up were still in progress at review. Account email/site connection and billing were being fixed. These areas must not be assumed to be shipped, operational or verified for your installation.

Exact screens, features and limits can differ in an authorized release. Check the installed version and its release notes before acting. An unknown, stale or missing result is not a healthy result. This documentation was not validated against a live store, a payment provider, an email inbox, or a deployed release.

The [publication inventory](publication-manifest.json) lists this documentation-only repository's public text files and their hashes for review; it is not a plugin release manifest or a download-integrity statement. Indexing, ranking and AI training are not guaranteed by creating these files.
