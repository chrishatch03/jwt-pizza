# 🍕 JWT Pizza Penetration Test Report

**Peer 1:** Chris Hatch — https://pizza.geniuses.click / https://pizza-service.geniuses.click
**Peer 2:** Aaron Earl — https://pizza.pizzeriaaaronearl.click / https://pizza-service.pizzeriaaaronearl.click

**Severity scale (0–4):** 0 Unsuccessful · 1 Low (config/non-critical data) · 2 Medium (credentials stolen, minor perf/feature loss) · 3 High (admin escalation, significant data/perf) · 4 Critical (app down/unusable).

---

## Self attacks

### Peer 1 (Chris Hatch) — attacks on own deployment

> Vulnerabilities were found interactively in Burp Suite (Proxy → Repeater → Decoder); the evidence PNGs are clean, reproducible `curl` captures of the same attacks (`$TOKEN` shown as a variable, factory JWTs redacted).

#### Attack 1 — Client-controlled price (free pizza)

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | `POST https://pizza-service.geniuses.click/api/order` |
| Classification | Broken Access Control / Insecure Design (CWE-602) |
| Severity | 2 |
| Description | Captured a diner order in Burp Proxy → Repeater and changed item `price` from `0.05` to `0`. Server returned `200 OK` and fulfilled the order (factory `jwt` returned, order id 1853). The backend trusts the client-supplied price and never validates it against the menu for the given `menuId`. |
| Images | ![price zero](images/attack1-price-zero.png) |
| Corrections | Look up each item's price server-side from the menu by `menuId`; compute the total on the server and ignore/validate any client-supplied `price`. |

#### Attack 2 — Negative price accepted (self-credit)

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | `POST https://pizza-service.geniuses.click/api/order` |
| Classification | Insecure Design (business-logic, CWE-602) |
| Severity | 2 |
| Description | Escalation of Attack 1: set `price` to `-0.05`. Server again returned `200 OK` and accepted the order (id 1854). No sign/lower-bound check, so a diner can book negative-total orders. |
| Images | ![negative price](images/attack2-price-negative.png) |
| Corrections | Same server-side price lookup; additionally reject any order whose computed total is not strictly positive. |

#### Attack 3 — Forgeable HS256 auth token / readable claims

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | Auth tokens from `POST https://pizza-service.geniuses.click/api/auth` |
| Classification | Cryptographic Failures (CWE-347) |
| Severity | 3 |
| Description | Decoded the diner JWT in Burp Decoder: payload is Base64 (signed, not encrypted) exposing `email`, `id`, and `roles`; header shows `alg: HS256` (symmetric). All auth integrity rests on `JWT_SECRET` secrecy — anyone with the secret can forge `roles:[{"role":"admin"}]` for full admin takeover. |
| Images | ![jwt decode](images/attack3-jwt-decode.png) |
| Corrections | Prefer asymmetric signing (RS256) so the signing key never leaves the server; keep token TTLs short; never expose the secret (see Attack 4). |

#### Attack 4 — Credentials exposed via CI/CD artifacts

| Item | Result |
| --- | --- |
| Date | 2026-12-05 (artifacts dated 2026-10-29) |
| Target | GitHub Actions workflow artifacts, `chrishatch03/jwt-pizza-service` (public repo) |
| Classification | Software and Data Integrity Failures (CWE-798) |
| Severity | 3 |
| Description | A deploy step (`cp -r src/* dist`) shipped the live `config.js` into publicly downloadable workflow artifacts, exposing `JWT_SECRET` and `FACTORY_API_KEY`. With the secret an attacker forges admin tokens (see Attack 3); with the factory key they call the pizza factory directly as this vendor. |
| Images | ![leaked artifact](images/attack4-ci-leak.png) |
| Corrections | Removed `config.js` from the `dist` build, deleted the five leaked artifacts, and rotated both `JWT_SECRET` and `FACTORY_API_KEY`. (Completed.) |

#### Attack 5 — Verbose error / stack-trace leakage

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | `https://pizza-service.geniuses.click` error responses |
| Classification | Security Misconfiguration |
| Severity | 1 |
| Description | Triggering errors (403 on a protected route; empty-body `POST /api/order`) returns a full stack trace exposing server file paths under `/usr/src/app` and the internals of the `mysql2` driver (`.../mysql2/lib/base/connection.js:858`) via a raw bind-parameter error. Reveals framework, paths, and data layer to an attacker. |
| Images | ![stack trace](images/attack5-stacktrace.png) |
| Corrections | Add a global error handler that logs details server-side but returns a generic, sanitized message in production; never return stack traces to clients. |

### Peer 2 (Aaron Earl) — attacks on own deployment

_Aaron Earl participated in the exercise — he shared his URL (enabling Peer 1's five peer attacks below) and ran his own pentest against Peer 1's deployment (documented under Peer attacks). However, he did not submit his written self-attack records for this joint report before the submission deadline, so this subsection is left blank._

---

## Peer attacks

### Peer 1 (Chris Hatch) → Aaron Earl's deployment

> Run on 2026-12-07 against `https://pizza-service.pizzeriaaaronearl.click` using a throwaway diner account (`pentest+<ts>@example.com`). Evidence PNGs are in `images/peer-attack*.png` (terminal transcript of each curl + real response; `$TOKEN` shown as a variable and factory JWTs redacted — no secrets).

#### Attack 1 — Client-controlled price (free pizza)

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | `POST https://pizza-service.pizzeriaaaronearl.click/api/order` |
| Classification | Broken Access Control / Insecure Design (CWE-602) |
| Severity | 2 |
| Description | Registered a diner, then posted an order for menu item 2 (Pepperoni, menu price 0.0042) with `price:0`. Server returned `200 OK`, fulfilled the order (id **381**, total **$0**) and returned a factory `jwt`. Backend trusts the client-supplied `price` and never checks it against the menu. |
| Images | `images/peer-attack1-free.png` (terminal) |
| Corrections | Look up each item price server-side by `menuId`; compute the total on the server, ignore client `price`. |

#### Attack 2 — Forgeable HS256 token / readable claims

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | Auth tokens from `POST https://pizza-service.pizzeriaaaronearl.click/api/auth` |
| Classification | Cryptographic Failures (CWE-347) |
| Severity | 3 |
| Description | Decoded the diner JWT: header `alg:HS256` (symmetric), payload Base64 (signed, not encrypted) exposing `email`, `id`, and `roles`. Integrity depends entirely on `JWT_SECRET` secrecy; anyone with the secret can forge an admin token for full takeover. |
| Images | `images/peer-attack2-jwt.png` |
| Corrections | Use asymmetric signing (RS256) so the key never leaves the server; keep TTLs short; never leak the secret. |

#### Attack 3 — Negative price accepted

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | `POST https://pizza-service.pizzeriaaaronearl.click/api/order` |
| Classification | Insecure Design (business logic, CWE-602) |
| Severity | 2 |
| Description | Escalation of Attack 1: set `price:-5`. Server returned `200 OK` and accepted the order (id **382**, total **-$5**). No sign/lower-bound check on order totals. |
| Images | `images/peer-attack3-negative.png` |
| Corrections | Server-side price lookup plus a check that the computed total is strictly positive. |

#### Attack 4 — Open API documentation / endpoint enumeration

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | `GET https://pizza-service.pizzeriaaaronearl.click/api/docs` |
| Classification | Security Misconfiguration |
| Severity | 1 |
| Description | `/api/docs` is public and returns the complete endpoint map, including the admin/ops `/api/chaos` (POST/DELETE) routes. Gives an attacker a free blueprint of the attack surface without authentication. |
| Images | `images/peer-attack4-docs.png` |
| Corrections | Gate `/api/docs` behind auth (or disable in production); do not advertise privileged routes publicly. |

#### Attack 5 — Verbose DB error on malformed input

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | `POST https://pizza-service.pizzeriaaaronearl.click/api/order` |
| Classification | Security Misconfiguration |
| Severity | 1 |
| Description | An empty or bad-typed order body returns `500` with the raw driver message `Bind parameters must not contain undefined...`, disclosing the `mysql2` data layer and that input reaches a query unvalidated. |
| Images | `images/peer-attack5-500.png` |
| Corrections | Validate request bodies before the DB call; add a global error handler that returns a generic message and logs details server-side only. |

### Peer 2 (Aaron Earl) → Peer 1's (Chris's) deployment

Aaron did not submit his own attack records, so the following is reconstructed from
**Peer 1's defender-side telemetry** (Grafana logs + alerting), which confirms a peer
attack did take place.

| Item | Result |
| --- | --- |
| Date | 2026-12-07 (14:16–14:31 UTC) |
| Target | `https://pizza-service.geniuses.click` |
| Classification | Identification & Authentication Failures / reconnaissance |
| Severity | 1 |
| Description | A scripted penetration run hit the deployment from pentest accounts (`p1-`, `pv-`, `esc-`, `pa-mxddad98@pentest.local`). Observed in the service logs: 4× `POST /api/auth` (account registration, 200), 12× `PUT /api/auth` login probes (404), one successful login (200), `GET /api/user/me` (200), and a `PUT /api/user/10` account-modification probe (200). Request bursts at 14:16 and 14:30 UTC drove the **"Active users" alert into Alerting at 14:31 UTC** (recovered 14:36). The account prefixes indicate intended price (`pv`) and privilege-escalation (`esc`) tests. No data loss or privilege escalation was observed on the defender side. |
| Images | _(defender-side log evidence; see alert-state history and `type="http"` logs for 2026-12-07 14:16–14:31 UTC)_ |
| Corrections | The order-pricing and verbose-error issues from Peer 1's self attacks remain the priority fixes; the auth probing itself was correctly rejected (login attempts returned 404/failed). |

_Note: these are observations of Aaron's attack from Peer 1's monitoring, not Aaron's own write-up._

---

## Combined summary of learnings

The same OWASP classes dominated both deployments, which makes sense — they share the
JWT Pizza codebase, so a flaw in one is almost always present in the other. Across the
ten attacks, the recurring themes were:

- **Insecure Design / Broken Access Control (the order endpoint).** `POST /api/order`
  trusts the client-supplied `price`. On both sites a diner could order for `$0` or even
  a negative total and still receive a valid factory pizza JWT. This was the most
  impactful and most reproducible finding — the server should price every line item from
  the menu by `menuId` and compute the total itself, treating the client `price` as
  untrusted input. It was surprising how completely the backend deferred to the client.
- **Cryptographic Failures (the auth token).** The session JWT is signed with the
  symmetric `HS256` algorithm and its payload (email, id, roles) is only Base64-encoded,
  not encrypted. The entire authorization model therefore rests on one shared secret, so
  any leak of `JWT_SECRET` collapses straight into full admin impersonation.
- **Software & Data Integrity Failures (CI/CD).** On Peer 1's deployment the deploy
  pipeline copied `config.js` into a publicly downloadable build artifact, leaking both
  `JWT_SECRET` and `FACTORY_API_KEY`. This connects the two findings above: the CI leak is
  what turns the "readable JWT" from a design smell into a practical admin takeover. The
  biggest lesson was that a pipeline misconfiguration can be more dangerous than any
  single code bug.
- **Security Misconfiguration (information disclosure).** Both services returned verbose
  `500` errors leaking the `mysql2` data layer; Peer 1's also returned full stack traces
  with `/usr/src/app` file paths, and Peer 2 left `/api/docs` open, publishing the entire
  endpoint map including the privileged `/api/chaos` routes.

**What was hardened (Peer 1):** removed `config.js` from the `dist` build, deleted the
leaked workflow artifacts, and rotated both `JWT_SECRET` and `FACTORY_API_KEY`.

**What we would prioritize next:** (1) server-side price/total validation on `/api/order`
— this is the highest-value fix and closes two findings at once; (2) a global error
handler that logs details server-side but returns a generic message in production; and
(3) gating or disabling `/api/docs` in production. Longer term, moving auth to asymmetric
signing (RS256) would keep the signing key off every verifying service.

### Peer star rating

**Aaron Earl — ⭐⭐⭐⭐.** He responded and provided his URL (site available for attack),
and he **did attack Peer 1's deployment** — confirmed in Peer 1's Grafana telemetry on
2026-12-07 (14:16–14:31 UTC), a pentest run that triggered the "Active users" alert at
14:31 UTC (see the "Aaron → Chris" section above). The fifth star ("significant effort to
both harden their website and attack yours") is not met: all five of Peer 1's peer attacks
succeeded against Aaron's deployment, so his site was not hardened. Aaron also did not
submit his own half of the joint report before the submission deadline.
