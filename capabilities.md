# Capability and status matrix

Documentation edition 1.0, reviewed 2026-12-03 against a local 0.34.3 development candidate and local product documentation. **This is not a released-version feature list.** Actual availability, behavior and interfaces must be checked against an authorized installed release and environment. Runtime, canonical context, order/restore follow-up, account connection and billing were still being worked on.

| Area | Evidence from reviewed candidate | Boundaries and status |
| --- | --- | --- |
| Local monitoring | Selected events, incidents and site health checks | Observation depends on configuration, activity, scheduler and supported paths; no universal coverage or uptime guarantee. |
| Checkout health | Settings, cart/checkout page responses and selected order-flow checks | Does not place orders or transact; a successful response is not a successful checkout. |
| Classic and Blocks | Page content recognition includes a shortcode or block | Different flows and hooks; equivalent or complete monitoring is not established. Test the actual configuration. |
| Stripe adapter | Official WooCommerce Stripe Payment Gateway 11.2.x source gate | Gate is not a certification; no claim about other versions or extensions. |
| Free critical alerts | Eligible local P0 email with configured recipient and processing | WordPress mail acceptance is not delivery. No guarantee when the site or scheduler is unavailable. |
| Weekly summary | Separate Free opt-in, disabled by default in candidate | Uses site mail and background processing; not equivalent to incident alerting. |
| Technical SEO | Selected public-page, canonical, indexability and sitemap observations | Bounded scope and freshness; no search ranking or indexing guarantee. Canonical context improvements remain in progress. |
| Revenue indications | Associated order evidence and estimates where available | Not confirmed losses, causation or recovery; mixed-currency figures may be unavailable. |
| Local backup | Encrypted, bounded database archives on the same hosting | No off-host protection; database and configuration constraints apply. File capture is experimental and disabled by default. |
| Built-in restore | Restricted to an RPM-owned SEO resources table in candidate | Not full-site, file or WooCommerce recovery; runtime follow-up remains open and an authorized human must approve. |
| Free/trial | Local Free operation; no automatic trial | Exact shipped terms depend on the official offer; no price or trial promise here. |
| Account and paid billing | Optional features exist in development context | Email/site connection and billing fixes are ongoing; do not assume paid activation, provisioning or delivery. |
| Agent use | Documentation supports safe human-directed investigation | No autonomous live payments, changes, tests, notifications or restores; approval is needed for side effects. |

For procedures see [installation](guides/getting-started.md), [checkout](guides/checkout-incidents.md), [SEO](guides/technical-seo.md), [alerts](guides/alerts-operations.md) and [backup](guides/backup-recovery.md). The [official product page](https://signalneural.com/revenue-protection-monitor/) is the starting point for the current offer and any authorized download.
