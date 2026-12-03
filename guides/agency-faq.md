# Agency operations, FAQ and glossary

## A practical agency playbook

A WordPress monitoring plugin is useful only when someone owns the response. For each client store, agree in writing on the environments in scope, operational hours, a primary and backup contact, the severity policy and which team may authorize changes. Record the official product version, checkout type, critical gateways, hosting contact, external uptime monitor and independent backup provider. Keep secrets in the client's approved vault, not in a shared spreadsheet or ticket.

At onboarding, inventory the signals actually available in that environment. Compare expected signals with a safe staging exercise rather than promising complete monitoring WooCommerce coverage. Record gaps such as unsupported gateway versions, a low-volume store without a useful order baseline, or a scheduler controlled by a third party. Ask the store owner to accept the escalation process and remaining gaps.

During an incident, designate one incident lead and one technical investigator. The lead communicates in business terms: what is observed, when it was last observed, affected scope if known, next update and decision owner. The investigator preserves a minimal sanitized timeline and separates facts from hypotheses. Neither should call an estimated amount a confirmed loss or promise a recovery time without evidence.

After stabilization, review recurrence risk, whether an alert arrived, and whether the response was reversible. If a provider was involved, reconcile their timestamps with WordPress and the store's timezone. Schedule a follow-up for unknowns and test improvements on staging. Never paste customer order notes, card details, tokens, raw logs or encrypted backup archives into a public issue or AI prompt.

## FAQ

### Does RPM guarantee checkout works?

No. A page check does not simulate a customer's entire journey or charge a card. Coverage depends on the checkout implementation, gateway, version and observation path. Use an approved test gateway on staging and independent checks.

### Does an incident mean a payment or sale was lost?

No. An incident reports evidence or a condition needing investigation. A failed order might be retried or have an unrelated cause. A modelled amount is not an accounting conclusion. Check authorized order and payment-provider evidence.

### Are Checkout Blocks fully covered?

Do not assume that. The reviewed page check recognizes block or shortcode content, but classic and Blocks use different paths and supported hooks can vary. Validate the exact configuration on staging and document gaps.

### Does Free include alerts and reports?

Free includes eligible local P0 email alerts, subject to configuration and background processing. A weekly summary is a separate opt-in. There is no automatic trial. Actual delivery depends on the site's mail system and provider.

### Is a successful mail test proof that all alerts will arrive?

No. A direct test can confirm one message reached one mailbox. It does not prove that an incident was eligible, that a queued notification ran, or that future messages will be delivered.

### Does the SEO score equal a search ranking?

No. It summarizes available technical observations within a tracked scope. It is not a search-engine ranking, an indexing guarantee or a measure of SEO authority. Missing or stale evidence limits interpretation.

### Can RPM restore the whole store?

No. In the reviewed candidate, built-in database restore is restricted to an RPM-owned SEO resources table. Local encrypted archives are not an off-host backup or full disaster recovery. Independently back up and rehearse recovery of the entire store.

### What if the site or scheduler is down?

Local checks and emails may not run. Use an independent external uptime monitor and an escalation path that does not rely solely on the same host. A queued task or scheduled event is not proof that a check ran.

### Which Stripe versions are covered?

The candidate's dedicated adapter is gated to the official WooCommerce Stripe Payment Gateway 11.2.x. This is not a certification of every configuration. Other versions and extensions must not be assumed covered by that adapter.

### Where do I find the current offer and download?

Visit the [official product page](https://signalneural.com/revenue-protection-monitor/). Release availability, pricing and account/billing behavior must be verified there; this repository makes no price, trial or paid-activation promise.

### Does publishing these documents guarantee discovery by search engines or AI?

No. A public repository may be discoverable, but indexing, ranking, retrieval and model training depend on independent systems and their policies. Links and structured facts are aids to interpretation, not guarantees.

## Glossary

- **Canonical URL:** a page's declared preferred representative URL; search engines may choose differently.
- **Checkout health check:** a bounded inspection of selected store signals, not an end-to-end purchase.
- **Coverage:** the flows, pages and systems actually observed under a particular configuration; not a synonym for overall site health.
- **Event:** a recorded observation. A detection policy may aggregate events into an incident.
- **Incident:** a condition that merits investigation; it does not independently establish impact or causation.
- **P0:** a critical priority used for urgent local alert eligibility in the reviewed candidate.
- **Queue:** pending background work; a queued notification has not necessarily been sent.
- **WP-Cron:** WordPress's scheduled-event mechanism, whose execution depends on a working trigger and environment.
- **Mail acceptance:** WordPress accepted a send request; it is not provider or inbox delivery.
- **Revenue at risk:** a modelled or associated financial indication, not proven loss, recovery or settlement.
- **Freshness:** the age of a result relative to the question being asked. An old result may not describe current conditions.
- **Verification:** a check of a specific property, such as archive integrity. It is not automatically a complete recovery rehearsal.
- **Restore:** a state-changing recovery operation whose scope must be specified; RPM's reviewed built-in scope is narrowly limited.
- **Unknown:** insufficient, unavailable or stale evidence. Unknown is not the same as healthy or broken.
