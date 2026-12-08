# Peer Pentest Report

Isaac Smith, Kallai Dresen

# Self Attacks

## Isaac Smith Self Pentest

### Attack 1: Brute force login

- **Date:** 12/3/26
- **Target:** pizza-service.isaacws.online
- **Classification:** Identification and Authentication Failures (OWASP A07)
- **Severity:** 3
- **Description:** I sent the `PUT /api/auth` login request to Burp Suite Intruder and ran a list of guessed passwords against the seed admin account `a@jwt.com`. There's no rate limiting on the endpoint, so I could run a normal dictionary attack and guess the password pretty easily. The endpoint returned a 200 for the correct password and returned a 404, which probably should have been a 401 for the wrong password.
- **Corrections:** Add rate limiting so that an attacker can't have unlimited guesses at a password, and add force users to create more complex passwords.

![Intruder brute force result](images/bruteforce-intruder.png)

`admin` returns 200 and every other guess returns 404.

### Attack 2: SQL Injection

- **Date:** 12/6/26
- **Target:** pizza-service.isaacws.online
- **Classification:** Injection (OWASP A03)
- **Severity:** 2
- **Description:** The `GET /api/franchise` endpoint takes a `limit` query parameter that gets aded straight into the SQL. I sent `GET /api/franchise?page=0&limit=abc` through Burp Repeater and the server returned a 500 with the error `Undeclared variable: abc1`. My input in the query parameter reached the raw SQL query. This endpoint requires no authentication, so anyone can hit this endpoint. There's also a 500 error that is leaked with some of the source code, so that would give an attacker more information.
- **Corrections:** sanitize the input in the query parameter in the URL before building the query. The `limit` and `page` should be coerced so that the input can never actually land in a SQL string. Also, stop returning the error responses outside of local development.

![SQL injection via limit parameter](images/sqli-franchise.png)

Sending `limit=abc` returns a 500 with the actual SQL error.

### Attack 3: Sensitive information disclosure via /api/docs

- **Date:** 12/6/26
- **Target:** pizza-service.isaacws.online
- **Classification:** Security Misconfiguration (OWASP A05)
- **Severity:** 1
- **Description:** I hit `GET /api/docs` without logging in and got back a 200 with the entire API dumped out, every endpoint, method, and example request and response. At the bottom there's a `config` block that shows internal stuff like the database host and the pizza factory URL. None of that should be visible to someone who isn't even logged in, and it basically hands an attacker a map of the backend to start from.
- **Corrections:** Take the `config` block out of the `/api/docs` response entirely and take the docs out of production.

![Full API dump via /api/docs](images/docs-disclosure-endpoints.png)

`GET /api/docs` returns 200 with the entire API surface documented, no authentication required.

![Config disclosure via /api/docs](images/docs-disclosure.png)

At the bottom of the same response, the config block leaks the database host and factory URL.

### Attack 4: CORS misconfiguration

- **Date:** 12/7/26
- **Target:** pizza-service.isaacws.online
- **Classification:** Security Misconfiguration (OWASP A05)
- **Severity:** 1
- **Description:** The server just reflects back whatever `Origin` header you send it in `Access-Control-Allow-Origin`, and it also sets `Access-Control-Allow-Credentials: true`. I sent `GET /api/order/menu` with the origin of `https://evil.com` and it came right back with credentials allowed. That combo means any random malicious site could make logged-in requests as a victim and read the responses back. This is bad because any other site a logged-in user visits could quietly call the pizza API as them and read back private data like their orders and profile.
- **Corrections:** Don't reflect whatever origin comes in. Keep a list of trusted origins, which would just be the pizza site itself.

![CORS reflects attacker origin](images/cors-reflect.png)

Sending `Origin: https://evil.com` is reflected back in `Access-Control-Allow-Origin` with credentials allowed.

### Attack 5: Broken access control (blocked)

- **Date:** 12/7/26
- **Target:** pizza-service.isaacws.online
- **Classification:** Broken Access Control (OWASP A01)
- **Severity:** 0
- **Description:** I tried to pull the full user list from `GET /api/user` without sending any auth token, hoping anyone could grab everyone's accounts. The server returned a 401, so this one didn't work. The endpoint actually requires auth and an admin role, so access control works great here.
- **Corrections:** Nothing to fix, this one worked the way it should. Just keep requiring auth and admin role on the user list and other admin-only endpoints.

![Access control blocks anonymous user list](images/access-control.png)

`GET /api/user` with no token returns 401 unauthorized.

## Kallai Dresen Self Pentest

# Peer Attacks

## Isaac Smith attack's Kallai Dresen's site


## Kallai Dresen attack's Isaac Smith's site

# Learning Summary

