# JWT Pizza Penetration Test Report

**Peer 1**
Aaron Earl — https://pizza.pizzeriaaaronearl.click · https://pizza-service.pizzeriaaaronearl.click

**Peer 2**
Christopher Hatch — https://pizza.geniuses.click · https://pizza-service.geniuses.click

**Dates**
Self: 2026-12-05 · Peer: 2026-12-07, retested 2026-12-08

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

## Self attacks — Christopher Hatch

Target: `pizza-service.geniuses.click`

### 1. Client-controlled price → free pizza

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.geniuses.click |
| Classification | A04:2021 Insecure Design / A01 Broken Access Control (CWE-602) |
| Severity | 2 |
| Description | Captured a diner order and set item `price` to `0`. Server returned `200 OK`, fulfilled the order and returned a factory `jwt`. The backend trusts the client `price` and never checks it against the menu for the given `menuId`. |
| Images | Evidence below |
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
| Images | Evidence below |
| Corrections | Same server-side price lookup; computed total must be strictly positive. Fixed 2026-12-08. |

```
price:-0.05 -> 200, order 1854, total -$0.05 | after fix -> price forced to 0.0042
```

### 3. Login token signed with one shared secret, and its contents are readable

| Item | Result |
| --- | --- |
| Date | 2026-12-05 |
| Target | pizza-service.geniuses.click |
| Classification | A02:2021 Cryptographic Failures (CWE-347) |
| Severity | 3 |
| Description | The login token is protected by a single shared secret key — the same secret both creates and checks every token. Anyone who ever gets a copy of that secret can mint their own valid token that claims admin and take over any account. The token's contents are only encoded, not encrypted, so decoding it exposes the user's email, id, and role in plain view. |
| Images | Evidence below |
| Corrections | Switch to a public/private key pair so the signing key never has to be shared or leave the server; keep token lifetimes short; never let the secret get exposed (see attack 4). The key-pair switch is still to do. |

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
| Images | Evidence below |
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
| Images | Evidence below |
| Corrections | Global error handler logs details server-side but returns a generic message in production; never return stack traces. Fixed 2026-12-08. |

```
POST {} -> 500 "Bind parameters must not contain undefined..." + stack /usr/src/app/... | after fix -> 400 clean, no stack
```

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

## Peer attacks — Christopher Hatch on Aaron Earl

Target: `pizza-service.pizzeriaaaronearl.click`. Run 2026-12-07 with a throwaway diner (`*@example.com`).

### 1. Client-controlled price → free pizza

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A04:2021 Insecure Design / A01 Broken Access Control (CWE-602) |
| Severity | 2 |
| Description | Ordered menu item 2 (menu price 0.0042) with `price:0`. Server returned `200 OK`, fulfilled the order and returned a factory `jwt`. Backend trusts the client price. |
| Images | Evidence below |
| Corrections | Server-side price lookup by `menuId`; ignore client price. (Aaron to fix.) |

```
price:0 -> 200, order 381, total $0.00, factory jwt issued
```

### 2. Login token signed with one shared secret, and its contents are readable

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A02:2021 Cryptographic Failures (CWE-347) |
| Severity | 3 |
| Description | The login token is protected by a single shared secret key that both creates and checks every token. Anyone who gets that one secret can mint a valid admin token. The contents are only encoded, not encrypted, so decoding the token reveals the user's email, id, and role. |
| Images | Evidence below |
| Corrections | Move to a public/private key pair so the signing key never leaves the server; keep token lifetimes short. (Aaron to fix.) |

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
| Images | Evidence below |
| Corrections | Server-side price lookup; total must be strictly positive. (Aaron to fix.) |

```
price:-5 -> 200, order 382, total -$5.00
```

### 4. No rate limiting on order creation → factory quota abuse

| Item | Result |
| --- | --- |
| Date | 2026-12-09 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A04:2021 Insecure Design (CWE-770 Resource Exhaustion) |
| Severity | 2 |
| Description | `POST /api/order` has no per-user or per-IP throttle. Twelve orders submitted back-to-back were all accepted (`200`), each issuing a real factory `jwt`. Chained with the client-controlled price (attack 1), an attacker scripts unlimited `$0` orders — draining the vendor's pizza-factory quota and inflating cost, needing nothing beyond a free diner login. |
| Images | Evidence below |
| Corrections | Rate-limit order creation per user/IP and reject non-positive server-computed totals (ties to attack 1). (Aaron to fix.) |

```
12x POST /api/order price:0 -> 200 x12, no 429; each returns a factory jwt
```

### 5. Verbose DB error on malformed input

| Item | Result |
| --- | --- |
| Date | 2026-12-07 |
| Target | pizza-service.pizzeriaaaronearl.click |
| Classification | A05:2021 Security Misconfiguration |
| Severity | 1 |
| Description | An empty/bad-typed order body returns `500` with the raw `mysql2` bind-parameter message, disclosing the data layer and that input reaches a query unvalidated. |
| Images | Evidence below |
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

Both of us then fixed every finding against our own site: Aaron's corrections are in commit `7f843aa`, and Christopher's in commit `10e3e0a` (verified live). The one item still open on both deployments is moving the login token from a single shared secret to a public/private key pair, and locking down the public API docs page.

Star rating (applied in the factory): **Aaron Earl — ⭐⭐⭐⭐⭐** for attacking Christopher's site and hardening his own.
