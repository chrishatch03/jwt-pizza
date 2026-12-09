# JWT Pizza Penetration Test Report

**Peer 1**
Aaron Earl — https://pizza.pizzeriaaaronearl.click · https://pizza-service.pizzeriaaaronearl.click

**Peer 2**
Christopher Hatch — https://pizza.geniuses.click · https://pizza-service.geniuses.click

**Dates**
Self: 2026-12-05 · Peer: 2026-12-07, retested 2026-12-08

**Severity scale (0–4):** 0 Unsuccessful · 1 Low (config / non-critical data) · 2 Medium (credentials stolen, minor perf/feature loss) · 3 High (admin escalation, significant data/perf) · 4 Critical (app down / unusable).

---

## Self attacks — Aaron Earl

Target: `pizza-service.pizzeriaaaronearl.click`

### 1. SQL injection → account takeover

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A03:2021 Injection |
| Severity | 4 |
| Description | `PUT /api/user/:id` interpolated `name`/`email` into `UPDATE user SET ...`. Injecting `x', password='<hash>' WHERE id=69 -- ` into `name` overwrote a victim account's password; login with the injected password then succeeded. |
| Images | Evidence below |
| Corrections | Parameterized `UPDATE` with a column whitelist (`7f843aa`). |

```
injection -> 200 | victim login with injected password -> 200 | old password -> 404
```

### 2. Unauthenticated franchise deletion

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A01:2021 Broken Access Control |
| Severity | 3 |
| Description | `DELETE /api/franchise/:id` had no auth middleware or role check. Tested with id 999999 so no data was lost. |
| Images | Evidence below |
| Corrections | Requires token + `admin` role (`7f843aa`). |

```
no token -> 200 {"message":"franchise deleted"} | after fix -> 401
```

### 3. SQL injection via `limit`

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A03:2021 Injection |
| Severity | 2 |
| Description | Query-string `limit` was concatenated into `LIMIT ${limit + 1}`; `limit=abc` produced `LIMIT abc1` and a SQL error. |
| Images | Evidence below |
| Corrections | `normalizePage()` clamps page/limit to integers 1–100 (`7f843aa`). |

```
?limit=abc -> 500 "Undeclared variable: abc1" | after fix -> 200
```

### 4. JWTs never expire

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A07:2021 Authentication Failures |
| Severity | 2 |
| Description | `jwt.sign` had no `expiresIn`; decoded tokens contained no `exp`, so a leaked token stayed valid indefinitely. |
| Images | Evidence below |
| Corrections | `expiresIn: '1h'`, HS256 pinned on verify (`7f843aa`). |

```
JWT keys = name,email,roles,id,iat | exp = MISSING
```

### 5. No login throttling

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A07:2021 Authentication Failures |
| Severity | 2 |
| Description | Twelve consecutive wrong passwords were all processed with no delay or lockout, allowing online guessing at full rate. |
| Images | Evidence below |
| Corrections | 10 failures per email+IP per 15 min, then 429 (`7f843aa`). |

```
12 failed logins -> 404 x12, no 429
```

_Additional finding (fixed): `/api/docs` exposed the RDS hostname, error bodies returned stack traces, and CORS reflected any origin with credentials — A05, severity 1. All corrected in `7f843aa`._

---

## Peer attacks — Aaron Earl on Christopher Hatch

Target: `pizza-service.geniuses.click` (version `20261204.223910`)

### 1. Default administrator credentials

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.geniuses.click |
| Classification | A07:2021 Authentication Failures |
| Severity | 3 |
| Description | The seeded admin still used its default password. `a@jwt.com` / `admin` returned a token with `role: admin`, granting full control with no prior access. |
| Images | Evidence below |
| Corrections | Christopher to fix. |

```
PUT /api/auth {a@jwt.com, admin} -> 200, roles [{"role":"admin"}] (still true 2026-12-08)
```

### 2. SQL injection → account takeover

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.geniuses.click |
| Classification | A03:2021 Injection |
| Severity | 4 |
| Description | Same interpolated `UPDATE` as my attack 1. Injection into `name` changed a second account's password, which then authenticated successfully. |
| Images | Evidence below |
| Corrections | Christopher to fix. |

```
injection -> 200 | victim login with attacker password -> 200 (user 17)
```

### 3. Unauthenticated franchise deletion

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.geniuses.click |
| Classification | A01:2021 Broken Access Control |
| Severity | 3 |
| Description | Anonymous `DELETE /api/franchise/999999` returned success. Non-existent id used to avoid data loss. |
| Images | Evidence below |
| Corrections | Christopher to fix. |

```
no token -> 200 {"message":"franchise deleted"} (still true 2026-12-08)
```

### 4. No login throttling

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.geniuses.click |
| Classification | A07:2021 Authentication Failures |
| Severity | 2 |
| Description | Twelve consecutive wrong passwords processed with no 429, delay, or lockout. |
| Images | Evidence below |
| Corrections | Christopher to fix. |

```
12 failed logins -> 404 x12, no 429
```

### 5. JWTs never expire

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.geniuses.click |
| Classification | A07:2021 Authentication Failures |
| Severity | 2 |
| Description | Issued tokens carried no `exp` claim, so any leaked token remained valid indefinitely. |
| Images | Evidence below |
| Corrections | Christopher to fix. |

```
JWT keys = name,email,roles,id,iat | exp = MISSING
```

_Additional findings: `GET /api/franchise?limit=abc` returned a 500 SQL error (A03, severity 2), and `/api/docs` still publishes the database hostname with CORS reflecting any origin and credentials (A05, severity 1). Stack traces were present on 12-07 and removed by the 12-08 retest._

_An attempted privilege escalation via `roles: [{ "role": "admin" }]` at registration was blocked — the server forced `diner` (severity 0, successful defence)._

---

## Self attacks — Christopher Hatch

Target: `pizza-service.geniuses.click`. Found interactively in Burp Suite (Proxy → Repeater → Decoder); evidence PNGs in `images/` are reproducible `curl` captures of the same attacks (`$TOKEN` shown as a variable, factory JWTs redacted).

### 1. Client-controlled price → free pizza

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.geniuses.click |
| Classification | A04:2021 Insecure Design / A01 Broken Access Control (CWE-602) |
| Severity | 2 |
| Description | Captured a diner order and set item `price` to `0`. Server returned `200 OK`, fulfilled the order and returned a factory `jwt`. The backend trusts the client `price` and never checks it against the menu for the given `menuId`. |
| Images | ![price zero](images/attack1-price-zero.png) |
| Corrections | Look up each item's price server-side by `menuId`, compute the total on the server, ignore the client `price`. Fixed 2026-12-08. |

```
price:0 -> 200, order 1853, total $0.00, factory jwt issued | after fix -> 200 but price forced to 0.0042
```

### 2. Negative price accepted → self-credit

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.geniuses.click |
| Classification | A04:2021 Insecure Design (business logic, CWE-602) |
| Severity | 2 |
| Description | Escalation of attack 1: set `price` to `-0.05`. Server returned `200 OK` and accepted the order. No sign / lower-bound check on the total. |
| Images | ![negative price](images/attack2-price-negative.png) |
| Corrections | Same server-side price lookup; computed total must be strictly positive. Fixed 2026-12-08. |

```
price:-0.05 -> 200, order 1854, total -$0.05 | after fix -> price forced to 0.0042
```

### 3. Forgeable HS256 auth token / readable claims

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.geniuses.click |
| Classification | A02:2021 Cryptographic Failures (CWE-347) |
| Severity | 3 |
| Description | Decoded the diner JWT in Burp Decoder: header `alg: HS256` (symmetric), payload Base64 (signed, not encrypted) exposing `email`, `id`, `roles`. Integrity rests entirely on `JWT_SECRET`; anyone with the secret can forge `roles:[{"role":"admin"}]` for full admin takeover. |
| Images | ![jwt decode](images/attack3-jwt-decode.png) |
| Corrections | Prefer asymmetric signing (RS256) so the key never leaves the server; short TTLs; never expose the secret (see attack 4). HS256 pinned on verify 2026-12-09; RS256 migration still open. |

```
header {"alg":"HS256"} | payload keys = name,email,roles,id,iat (no exp)
```

### 4. Credentials exposed via CI/CD artifacts

| Item | Result |
| --- | --- |
| Date | 2026-12-05 (artifacts dated 2026-10-29) |
| Target | GitHub Actions artifacts, `chrishatch03/jwt-pizza-service` (public) |
| Classification | A08:2021 Software and Data Integrity Failures (CWE-798) |
| Severity | 3 |
| Description | A deploy step (`cp -r src/* dist`) shipped the live `config.js` into publicly downloadable workflow artifacts, exposing `JWT_SECRET` and `FACTORY_API_KEY`. With the secret an attacker forges admin tokens (attack 3); with the factory key they call the pizza factory directly as this vendor. |
| Images | ![leaked artifact](images/attack4-ci-leak.png) |
| Corrections | Removed `config.js` from the `dist` build, deleted the five leaked artifacts, rotated both `JWT_SECRET` and `FACTORY_API_KEY`. Completed. |

```
unzip dist-artifact.zip -> dist/config.js with JWT_SECRET + FACTORY_API_KEY present
```

### 5. Verbose error / stack-trace leakage

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.geniuses.click |
| Classification | A05:2021 Security Misconfiguration |
| Severity | 1 |
| Description | Malformed requests (empty-body `POST /api/order`) returned a full stack trace exposing server file paths under `/usr/src/app` and the `mysql2` driver internals via a raw bind-parameter error. |
| Images | ![stack trace](images/attack5-stacktrace.png) |
| Corrections | Global error handler logs details server-side but returns a generic message in production; never return stack traces. Fixed 2026-12-08. |

```
POST {} -> 500 "Bind parameters must not contain undefined..." + stack /usr/src/app/... | after fix -> 400 clean, no stack
```

---

## Peer attacks — Christopher Hatch on Aaron Earl

Target: `pizza-service.pizzeriaaaronearl.click`. Run 2026-12-07 with a throwaway diner (`*@example.com`); evidence PNGs in `images/peer-attack*.png`.

### 1. Client-controlled price → free pizza

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A04:2021 Insecure Design / A01 Broken Access Control (CWE-602) |
| Severity | 2 |
| Description | Ordered menu item 2 (menu price 0.0042) with `price:0`. Server returned `200 OK`, fulfilled the order and returned a factory `jwt`. Backend trusts the client price. |
| Images | ![free](images/peer-attack1-free.png) |
| Corrections | Server-side price lookup by `menuId`; ignore client price. (Aaron to fix.) |

```
price:0 -> 200, order 381, total $0.00, factory jwt issued
```

### 2. Forgeable HS256 token / readable claims

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A02:2021 Cryptographic Failures (CWE-347) |
| Severity | 3 |
| Description | Header `alg:HS256` (symmetric); payload Base64 exposing `email`, `id`, `roles`. Integrity depends entirely on `JWT_SECRET` secrecy. |
| Images | ![jwt](images/peer-attack2-jwt.png) |
| Corrections | Asymmetric signing (RS256); short TTLs. (Aaron to fix.) |

```
header {"alg":"HS256"} | payload email/roles/id readable
```

### 3. Negative price accepted

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A04:2021 Insecure Design (CWE-602) |
| Severity | 2 |
| Description | Escalation of attack 1: `price:-5`. Server returned `200 OK` and accepted the order. No lower-bound / sign check. |
| Images | ![negative](images/peer-attack3-negative.png) |
| Corrections | Server-side price lookup; total must be strictly positive. (Aaron to fix.) |

```
price:-5 -> 200, order 382, total -$5.00
```

### 4. Open API documentation / endpoint enumeration

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A05:2021 Security Misconfiguration |
| Severity | 1 |
| Description | `/api/docs` is public and returns the full endpoint map, including the admin/ops `/api/chaos` (POST/DELETE) routes — a free blueprint of the attack surface with no auth. |
| Images | ![docs](images/peer-attack4-docs.png) |
| Corrections | Gate `/api/docs` behind auth or disable in production. (Aaron to fix.) |

```
GET /api/docs -> 200, full endpoint list incl. /api/chaos POST/DELETE
```

### 5. Verbose DB error on malformed input

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A05:2021 Security Misconfiguration |
| Severity | 1 |
| Description | An empty/bad-typed order body returns `500` with the raw `mysql2` bind-parameter message, disclosing the data layer and that input reaches a query unvalidated. |
| Images | ![500](images/peer-attack5-500.png) |
| Corrections | Validate bodies before the DB call; generic error message, log server-side only. (Aaron to fix.) |

```
POST {} -> 500 "Bind parameters must not contain undefined..."
```

---

## Combined summary of learnings

Three lessons stood out when we compared notes:

- **Both forks shipped the same flaws.** Same authorization gap, same interpolated `UPDATE`, same uncast `limit`, same permissive CORS. A shared pre-deployment checklist would have caught all of them in one pass.
- **The tests encoded the bugs.** The unauthenticated franchise delete passed CI because the unit test asserted `200` without a token. Security tests must assert denial, not just the happy path.
- **Default credentials outrank exploits.** Christopher's `admin`/`admin` was more dangerous than every injection finding combined, because it needed no exploit and no account.

**Remediation status.** Aaron fixed all five of his self-attack findings plus the `/api/docs`/CORS disclosure in commit `7f843aa`. Christopher fixed the CI leak (removed `config.js` from `dist`, deleted artifacts, rotated `JWT_SECRET` + `FACTORY_API_KEY`), added server-side order-price lookup and a sanitized error handler (2026-12-08), and then resolved all five of Aaron's peer findings against his site (commit `10e3e0a`, 2026-12-09): parameterized the `UPDATE user` query, clamped pagination, added auth + admin role to franchise delete, added `expiresIn: '1h'` with HS256 pinned on verify, added login throttling (429 after 10 failures), removed the default admin password from the seed, and rotated the live admin credential — all verified live against version `20261209.172630`.

**Still open / next:** migrate auth from symmetric `HS256` to asymmetric `RS256` so the signing key never leaves the server, and lock down `/api/docs` (DB hostname + CORS) on both deployments.

---

## Star rating (agreed, applied in the factory)

**Aaron Earl — ⭐⭐⭐⭐⭐.** Coordination was scheduled and held, his site was available, and he both attacked Peer 2's deployment (five documented findings, independently corroborated in Christopher's telemetry by the "Active users" alert at 14:31 UTC on 2026-12-07) and made a significant effort to harden his own — all five self-attack findings plus the `/api/docs`/CORS disclosure fixed in commit `7f843aa`. Meets every tier of the scale.
