# WooCommerce checkout monitoring and incident investigation

A checkout can fail in many places: a page may be unavailable, a browser script may break, a payment method may be misconfigured, a gateway may time out, or a customer may abandon a working flow. Revenue Protection Monitor supplies bounded observations to help focus an investigation. It does not watch every shopper or prove that the entire purchase journey works. Maintain independent monitoring and approved end-to-end tests.

## What the check can and cannot establish

The reviewed development candidate's checkout health check considers whether WooCommerce is active, whether payment methods are enabled, whether configured cart and checkout pages exist and respond, and whether recent order counts depart from its baseline. A missing or inaccessible measurement can be unknown or a warning. The self-request may see something different from a customer: caching, geography, authentication, firewall rules and third-party browser scripts all matter.

A successful HTTP response establishes only that the check received a successful response. It does not prove that a cart can be built, shipping or tax is correct, a payment method appears for every country, a gateway accepts credentials, an order is created, or an email is received. The health check does not place an order or charge a card. An enabled payment method can still fail for specific products, currencies, customer locations or browsers.

Order-flow comparisons need adequate history. Quiet trading, promotions, stock changes, advertising changes, holidays and time zones can affect results without a checkout defect. A failed order, a decline or an old pending order is not alone evidence of a technical outage. Investigate a pattern and its context before escalating it as a payment-system incident.

## Classic checkout and Checkout Blocks

Classic WooCommerce checkout and the newer Checkout Blocks use different interaction paths. The candidate's page check recognizes the presence of a WooCommerce cart or checkout shortcode or block, but that is not an end-to-end verification of either flow. Some observations depend on specific hooks and can differ between classic and Blocks, gateway extensions, custom checkout code and browser behavior. Do not assume identical coverage or complete Blocks support from a page being detected.

Build a staging test matrix for the actual checkout implementation: guest and account paths where relevant, representative currencies and regions, shipping choices, discount rules, mobile and desktop browsers, and each important payment method. Record which signals appear and which are missing. With the owner's separate authorization, use a gateway's test mode and synthetic test data. A real payment or live order requires separate explicit approval and an agreed cleanup procedure; never create one as a routine diagnostic.

## Gateway-specific evidence

In the reviewed candidate, the dedicated adapter for the official WooCommerce Stripe Payment Gateway is gated to versions **11.2.x**: 11.2.0 or later and below 11.3.0. This is a source-code boundary, not a compatibility certification. Other versions, other Stripe extensions and other gateways must not be assumed covered by that adapter. The general checkout observations may still apply where supported.

The adapter distinguishes selected gateway system errors from ordinary customer card declines. A provider response, timeout or processing indication is not equivalent to a settled payment. Check the authorized provider dashboard and the associated order timeline when a human investigator has permission; avoid copying account identifiers, card information or raw request bodies into incident notes.

## Triage a possible incident

1. **Scope and safety.** Identify the store and environment, the observation time and timezone, the installed release, the checkout type and affected component. Assign an owner. Do not begin by changing gateways or disabling plugins.
2. **Classify evidence.** Record the symptom, the source, its freshness and whether the result is observed, inferred or unknown. Distinguish a failed page request from a browser failure, a gateway system error from a customer decline, and an incident from a single event.
3. **Check impact without collecting customer data.** Compare aggregate order counts and relevant time windows, subject to authorized access. Review whether the issue affects one method, country, browser or product type. Ask the provider or hosting operator for corroborating status evidence.
4. **Look for competing explanations.** Compare recent approved changes, traffic levels and expected trading patterns. A correlation with an update suggests a question, not causation. Check whether the alert could be stale or whether scheduling stopped.
5. **Agree on a reversible response.** Propose a staging reproduction, an independent health check or a provider escalation. Changes to settings, deployment, DNS, mail, backups or payments require explicit human approval and an appropriate rollback plan.
6. **Verify and follow up.** After an approved change, gather fresh, independent evidence. A clean page check is one data point; a permitted staging checkout and provider evidence answer different questions. Record remaining unknowns and an owner for follow-up.

A useful handoff states: “Observed checkout page response at time T; scope and visitor impact unknown; gateway status not yet checked; next owner is X.” Avoid claims such as “all customers failed” unless independent evidence supports them.

## Revenue estimates and currencies

A revenue-risk number is an estimate or a time-associated observation, not proven loss, causation or money recovered. Even a failed order during an incident may have been retried, abandoned for another reason, canceled or paid later. A baseline based on historical sales cannot reveal purchases that never existed, and future demand may differ from past demand. A recovery indication is not a settlement or accounting reconciliation.

Check the measurement period, order statuses, sample size and freshness. The reviewed candidate suppresses some monetary figures if it detects mixed or missing currency information instead of adding unlike currencies. If the installed version displays an amount, label its currency and assumptions, and do not add it to another currency without an explicitly approved conversion method and date. Use accounting and provider records for confirmed financial conclusions.

## When there is no alert

No incident can mean no qualifying event, unsupported integration, inadequate traffic, delayed background work, configuration differences or an observation gap. It is not proof of a working checkout. Review monitoring settings, recent check times, integration boundaries and scheduler health; then arrange an approved representative test. See [alerts and operations](alerts-operations.md) for the distinction between an incident and a delivered notification.
