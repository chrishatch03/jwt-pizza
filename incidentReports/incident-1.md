# Incident: 2026-12-04 22-41-33

## Summary

The upstream pizza factory dependency began returning HTTP 500 ("chaos monkey")
for every order-fulfillment request. Because the service has no fallback for a
hard factory failure, every diner checkout failed with a 500. Severity: high —
core revenue path (ordering pizza) fully down. Customer impact lasted ~3 minutes
(22:41:33Z–22:44:34Z UTC) from first failed order to resolution.

## Detection

Detected by the Grafana alert **"Pizza service server errors"**, which fires on
`sum(increase(responses_total{status="5xx"}[5m]))` crossing threshold. The metric
anomaly began at 22:41:33Z; the alert moved Pending → Firing at 22:44:04Z.
Time-to-detection could be roughly halved by alerting on the factory-call failure
ratio directly (rather than total 5xx volume) and by shortening the pending
window, so a 100%-failure dependency trips the alert in ~1 min instead of ~2.5.

## Impact

Window: 22:41:33Z – 22:44:34Z UTC (~3 min). Every diner attempting to place an
order received a 500 at checkout; order→factory fulfillment failed 100% during
the window (20/20 synthetic orders failed). Authentication, menu browsing, and
all non-order endpoints were unaffected. No data loss and no payment data
involved.

## Timeline

All times are UTC.

- _22:39:10_ - Service revision `20261204.223910` goes live and begins calling the factory with the restored vendor credential.
- _22:41:33_ - First failed order observed: `500 "Failed to fulfill order at factory"` (factory returning "chaos monkey").
- _22:42:00_ - 5xx crosses threshold; alert enters Pending (Normal → Pending).
- _22:44:00_ - "Pizza service server errors" alert transitions to **Firing** (Pending → Alerting; evaluated 5xx = 100).
- _22:44:34_ - On-call follows the factory remediation link (`followLinkToEndChaos`); factory responds *"Problem resolved. Pizza is back on the menu!"*
- _22:45:00_ - Orders return 200 through both the factory directly and the service; impact ends.
- _22:54:00_ - Alert returns to Normal (Alerting → Normal) once the 5-minute error window rolls off.

## Response

Single on-call responder. On the alert, pulled the failed-order response bodies
from the logs, which included the factory's `followLinkToEndChaos` remediation
URL. Confirmed the factory itself was the failure source (direct factory order
also returned `500 "chaos monkey"`), then followed the remediation link to clear
the fault. No obstacles; resolution was ~30s after the alert fired because the
fix link was emitted on every failed order.

## Root cause

The external pizza factory dependency returned HTTP 500 for all `/api/order`
fulfillment calls. The service treats any non-OK factory response as a hard 500
to the diner, with no retry, circuit breaker, or degraded-mode fallback, so a
single upstream fault took the entire ordering path down.

Contributing factor: an earlier, incomplete `FACTORY_API_KEY` rotation had left
the deployed service calling the factory with a stale key, which masked the
dependency's true health. Restoring the current vendor key made the factory's
real state observable.

## Resolution

Followed the remediation link the factory included in each failure response.
Verified recovery by confirming `/api/order` returns 200 both directly against
the factory (with the vendor key) and through the service as an authenticated
diner. Confirmed the 5xx metric stopped climbing and the alert cleared.

## Prevention

The same root cause — an upstream factory fault with no fallback — would take the
order path down every time the factory degrades. Graceful degradation and
dependency-level alerting prevent recurrence; completing the credential rotation
ensures factory health stays observable so future faults aren't masked.

## Action items

1. Add a retry-with-backoff + circuit breaker around the factory call so a
   transient or partial factory fault degrades gracefully instead of 500ing every
   order. — owner: service team, due 2026-12-11.
2. Add an alert on factory-call failure ratio (`factory 5xx / factory total`)
   with a 1-minute window to cut time-to-detection roughly in half. — owner:
   service team, due 2026-12-11.
3. Finish and verify the `FACTORY_API_KEY` rotation and add a deploy-time check
   that the configured key matches the active vendor key, so factory health is
   never masked by a stale credential. — owner: service team, due 2026-12-08.
