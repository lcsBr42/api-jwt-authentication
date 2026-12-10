# API JWT Authentication

A minimal **Flask** API that shows how to protect a route with **JWT (JSON Web Token)** authentication.

The project is a learning example. In a few lines of code it covers the basic JWT flow:

1. A client asks the server for a token (`POST /auth`).
2. The server signs a token with a secret key and returns it. The token **expires after 40 seconds**.
3. The client calls a protected route (`GET /secret`) and sends the token in the `Authorization` header.
4. The server checks the token's signature and expiry. If the token is valid, access is granted (`200`). If not, it is refused (`401`).

---

## Table of contents

- [What problem it solves](#what-problem-it-solves)
- [What is a JWT?](#what-is-a-jwt)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [How to run](#how-to-run)
- [Endpoints](#endpoints)
- [Step-by-step usage example](#step-by-step-usage-example)
- [How the code works (line by line)](#how-the-code-works-line-by-line)
- [Request flow diagram](#request-flow-diagram)
- [Response reference](#response-reference)
- [Known limitations and quirks](#known-limitations-and-quirks)
- [Ideas for improvement](#ideas-for-improvement)

---

## What problem it solves

Many APIs have routes that only certain clients may use. The usual old approach is a **server-side session**: the server stores who is logged in and gives the client a session ID cookie. Every request then needs a lookup in that session store.

JWT replaces that with **stateless authentication**:

- The server **does not store anything** about issued tokens.
- All the information the server needs (for example the expiry time) lives **inside the token**.
- The token is **signed** with a secret only the server knows. If anyone changes a single character, the signature no longer matches and the server rejects it.
- The server only has to **verify the signature** and the **expiry date** on each request.

This project shows exactly that mechanism, without extras: issue a signed token with an expiry, then verify it on a protected route.

---

## What is a JWT?

A JWT is a string made of three Base64URL-encoded parts separated by dots:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3OTY5NDM4MjJ9.gS192mRQAOhQqfl40O4AETO_DgLjVaYYaa7CNS3Ehhk
└────────────── HEADER ─────────────┘└────── PAYLOAD ──────┘└──────────────── SIGNATURE ───────────────┘
```

| Part          | Content in this project                         | Meaning                                                              |
|---------------|-------------------------------------------------|----------------------------------------------------------------------|
| **Header**    | `{"alg": "HS256", "typ": "JWT"}`                | Which algorithm signed the token (HMAC + SHA-256).                   |
| **Payload**   | `{"exp": 1796943822}`                           | The "claims". `exp` = expiry time as a Unix timestamp (seconds).     |
| **Signature** | `HMACSHA256(header + "." + payload, "1234")`    | Proves the token was created by someone who knows the secret key.   |

> ⚠️ The header and payload are only **encoded**, not encrypted. Anyone can decode them (try pasting a token on https://jwt.io). Never put passwords or private data in a JWT payload. The signature guarantees **integrity** (no one changed it), not **secrecy**.

---

## Tech stack

| Tool                                              | Role                                          |
|---------------------------------------------------|-----------------------------------------------|
| [Python 3](https://www.python.org/)               | Language                                      |
| [Flask](https://flask.palletsprojects.com/)       | Web framework (routes, requests, responses)   |
| [PyJWT](https://pyjwt.readthedocs.io/)            | Creating (`encode`) and checking (`decode`) JWTs |

Tested with Python 3.13, Flask 3.1 and PyJWT 2.15.

> Note: the package is installed as **`PyJWT`** but imported as **`jwt`**. Do **not** install the package called `jwt`; it is a different library with the same import name and the code will break.

---

## Project structure

```
api-jwt-authentication/
├── app.py       # The whole API: config, the two routes and the server start-up
└── README.md    # This file
```

---

## How to run

### 1. Prerequisites

- Python 3.8 or newer
- `pip`

### 2. Clone the repository

```bash
git clone https://github.com/lcsBr42/api-jwt-authentication.git
cd api-jwt-authentication
```

### 3. Create and activate a virtual environment (recommended)

```bash
# Linux / macOS
python3 -m venv venv
source venv/bin/activate

# Windows (PowerShell)
python -m venv venv
venv\Scripts\Activate.ps1
```

### 4. Install the dependencies

```bash
pip install flask pyjwt
```

### 5. Start the server

```bash
python app.py
```

You should see something like:

```
 * Serving Flask app 'app'
 * Debug mode: on
 * Running on http://127.0.0.1:5000
```

The API is now available at **http://127.0.0.1:5000**. Stop it with `Ctrl+C`.

> The server runs in **debug mode** (`debug=True`): it reloads when you save `app.py` and shows detailed error pages. This is fine for learning but must never be used in production.

---

## Endpoints

| Method | Route     | Auth needed? | Description                                       |
|--------|-----------|--------------|---------------------------------------------------|
| `POST` | `/auth`   | No           | Creates a new JWT, valid for 40 seconds.          |
| `GET`  | `/secret` | Yes (JWT)    | Protected route. Only answers `200` with a valid token. |

### `POST /auth` — get a token

No body or parameters are needed.

**Request**

```bash
curl -X POST http://127.0.0.1:5000/auth
```

**Response** — `200 OK`

```json
[
  {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE3OTY5NDM4MjJ9.gS192mRQAOhQqfl40O4AETO_DgLjVaYYaa7CNS3Ehhk"
  },
  200
]
```

> Note that the response is a **list**, not a plain object: the token is at `response[0]["token"]`. The reason is explained in [Known limitations and quirks](#known-limitations-and-quirks).

### `GET /secret` — protected route

The token must be sent in the `Authorization` header using the **Bearer** scheme:

```
Authorization: Bearer <token>
```

**Request**

```bash
curl http://127.0.0.1:5000/secret \
  -H "Authorization: Bearer <paste-your-token-here>"
```

**Response with a valid token** — `200 OK`

```json
{ "msg": "autorizado" }
```

**Response with a missing, invalid or expired token** — `401 Unauthorized`

```json
{ "error": "Nao autorizado" }
```

(The messages are in Portuguese: *autorizado* = "authorized", *Não autorizado* = "not authorized".)

---

## Step-by-step usage example

Run these commands in a second terminal while the server is running.

```bash
# 1. Without a token -> 401
curl -i http://127.0.0.1:5000/secret

# 2. Get a token and save it in a shell variable
#    (python is used here only to read token from the JSON list)
TOKEN=$(curl -s -X POST http://127.0.0.1:5000/auth \
  | python3 -c 'import sys, json; print(json.load(sys.stdin)[0]["token"])')
echo $TOKEN

# 3. With the token -> 200 {"msg": "autorizado"}
curl -i http://127.0.0.1:5000/secret -H "Authorization: Bearer $TOKEN"

# 4. Wait more than 40 seconds and try again -> 401 (token expired)
sleep 41
curl -i http://127.0.0.1:5000/secret -H "Authorization: Bearer $TOKEN"

# 5. A made-up token -> 401 (bad signature / bad format)
curl -i http://127.0.0.1:5000/secret -H "Authorization: Bearer abc"
```

You can do the same in **Postman** or **Insomnia**:

1. `POST http://127.0.0.1:5000/auth` → copy the value of `token`.
2. `GET http://127.0.0.1:5000/secret` → *Authorization* tab → type **Bearer Token** → paste the token.

---

## How the code works (line by line)

The whole API is in [`app.py`](app.py).

### Imports and setup

```python
from flask import Flask, request, jsonify, request
import jwt
from datetime import datetime, timedelta

app = Flask(__name__)

secret_key = "1234"
```

- `Flask` creates the application; `request` gives access to the incoming HTTP request (headers, body…); `jsonify` turns Python dicts into JSON HTTP responses. (`request` is imported twice by mistake; it does no harm.)
- `jwt` is the PyJWT library.
- `datetime` and `timedelta` are used to compute the expiry time.
- `app = Flask(__name__)` creates the Flask app object that the routes attach to.
- `secret_key` is the **secret used to sign and verify every token**. Whoever knows it can create valid tokens, so in a real project it must be long, random and kept out of the code (see [Ideas for improvement](#ideas-for-improvement)).

### Route `POST /auth` — issuing the token

```python
@app.route('/auth', methods=["POST"])
def auth_token():
    token = jwt.encode(
        {'exp': datetime.utcnow() + timedelta(seconds=40)},
        key=secret_key,
        algorithm="HS256",
    )
    return jsonify({'token': token}, 200)
```

1. `@app.route('/auth', methods=["POST"])` registers the function for `POST /auth`. Any other method (e.g. `GET`) gets `405 Method Not Allowed`.
2. The **payload** is `{'exp': now (UTC) + 40 seconds}`. `exp` ("expiration time") is a standard JWT claim: PyJWT turns the `datetime` into a Unix timestamp, and checks it automatically when decoding.
3. `jwt.encode(payload, key, algorithm="HS256")` builds the header + payload and signs them with HMAC-SHA256 using `secret_key`. It returns the token as a string.
4. The token is returned as JSON.

Notice there is **no login check**: anyone who calls `/auth` gets a valid token. In a real app this is where you would check a username and password before issuing the token.

### Route `GET /secret` — checking the token

```python
@app.route('/secret', methods=["GET"])
def secret_route():
    raw_token = request.headers.get("Authorization")
    if not raw_token:
        return jsonify({"error": "Nao autorizado"}), 401

    print(raw_token)
    token = raw_token.split()[1]
    try:
        token_information = jwt.decode(token, key=secret_key, algorithms="HS256")
        print(token_information)
        return jsonify({"msg": "autorizado"}), 200
    except:
        return jsonify({"error": "Nao autorizado"}), 401
```

1. **Read the header.** `request.headers.get("Authorization")` returns the header value, e.g. `"Bearer eyJhbGci..."`, or `None` if it was not sent.
2. **No header → 401.** If the header is missing (or empty), the request is refused immediately.
3. **Extract the token.** `raw_token.split()` splits on spaces: `"Bearer eyJ..."` → `["Bearer", "eyJ..."]`, and `[1]` takes the token itself. (The word `Bearer` is not checked; any first word works.)
4. **Verify it.** `jwt.decode(token, key=secret_key, algorithms="HS256")`:
   - decodes the header and payload;
   - recomputes the signature with `secret_key` and compares it with the one in the token → if different, raises `InvalidSignatureError`;
   - checks that the algorithm is `HS256` → prevents attacks that change the algorithm (like `"alg": "none"`);
   - checks `exp` against the current time → if it has passed, raises `ExpiredSignatureError`;
   - if the string is not a JWT at all, raises `DecodeError`.

   If everything is fine it returns the payload as a dict (e.g. `{'exp': 1796943822}`), which is printed to the server console.
5. **Answer.** Success → `200 {"msg": "autorizado"}`. Any exception → the bare `except:` catches it → `401 {"error": "Nao autorizado"}`.

### Starting the server

```python
if __name__ == "__main__":
    app.run(debug=True)
```

This only runs when you start the file directly (`python app.py`), not when it is imported. It starts Flask's built-in development server on `127.0.0.1:5000` in debug mode.

---

## Request flow diagram

```
 Client                                        Server (app.py)
   │                                                 │
   │  POST /auth                                     │
   │────────────────────────────────────────────────▶│ payload = {exp: now + 40s}
   │                                                 │ token = sign(payload, "1234", HS256)
   │  200  [{"token": "eyJ..."}, 200]                │
   │◀────────────────────────────────────────────────│
   │                                                 │
   │  GET /secret                                    │
   │  Authorization: Bearer eyJ...                   │
   │────────────────────────────────────────────────▶│ header missing?        → 401
   │                                                 │ token = header.split()[1]
   │                                                 │ jwt.decode(token, "1234"):
   │                                                 │   bad signature/format → 401
   │                                                 │   expired (exp < now)  → 401
   │  200  {"msg": "autorizado"}                     │   OK                   → 200
   │◀────────────────────────────────────────────────│
```

---

## Response reference

All of these were checked by running the API.

| Request                                                         | Status | Body                                  |
|-----------------------------------------------------------------|--------|---------------------------------------|
| `POST /auth`                                                    | 200    | `[{"token": "..."}, 200]`             |
| `GET /secret` with `Authorization: Bearer <valid token>`        | 200    | `{"msg": "autorizado"}`               |
| `GET /secret` without `Authorization` header                    | 401    | `{"error": "Nao autorizado"}`         |
| `GET /secret` with an expired token (> 40 s old)                | 401    | `{"error": "Nao autorizado"}`         |
| `GET /secret` with a token signed with another key / garbage    | 401    | `{"error": "Nao autorizado"}`         |
| `GET /secret` with `Authorization: <token>` (no `Bearer ` part) | 500    | Flask error page (`IndexError`)       |
| `GET /auth` or `POST /secret` (wrong method)                    | 405    | Method Not Allowed                    |

---

## Known limitations and quirks

This is a study project, so it has some simplifications and small bugs worth knowing about:

1. **The secret key is hard-coded and weak (`"1234"`).** Anyone who reads the code can forge tokens. PyJWT even warns about it in the console (`InsecureKeyLengthWarning: The HMAC key is 4 bytes long…`).
2. **`/auth` gives a token to anyone.** There is no username/password check, so the "protected" route is in practice open to anyone who calls `/auth` first.
3. **`/auth` returns a list instead of an object.** `jsonify({'token': token}, 200)` passes `200` *into* `jsonify`, which serializes both arguments as a JSON array. The intended code was `return jsonify({'token': token}), 200` (the `200` outside the parentheses, as is done in `/secret`).
4. **Header without a space causes a 500.** If `Authorization` has only one word (e.g. just the token), `raw_token.split()[1]` raises `IndexError` *outside* the `try`, so the server crashes for that request instead of answering 401. Also, the `Bearer` prefix itself is never checked.
5. **A token without `exp` never expires.** `jwt.decode` only checks `exp` if it is present. A token signed with the same key but with no `exp` claim is accepted forever. This can be prevented with `options={"require": ["exp"]}`.
6. **Bare `except:`** hides the reason for the failure (expired vs. invalid) and would also catch unrelated errors.
7. **`datetime.utcnow()` is deprecated** in Python 3.12+ (you'll see a `DeprecationWarning`). The modern form is `datetime.now(timezone.utc)`.
8. **`print()` is used for logging**, which prints the full token to the console.
9. **Debug mode is on**, which must never be used in production (it exposes an interactive debugger).
10. **No `requirements.txt`**, so the dependencies must be installed by hand (see [How to run](#how-to-run)).

---

## Ideas for improvement

A possible next version, fixing the points above:

```python
import os
from datetime import datetime, timedelta, timezone

import jwt
from flask import Flask, jsonify, request

app = Flask(__name__)
SECRET_KEY = os.environ["JWT_SECRET_KEY"]   # e.g. generated with: python -c "import secrets; print(secrets.token_hex(32))"
TOKEN_TTL = timedelta(minutes=15)


@app.route("/auth", methods=["POST"])
def auth_token():
    data = request.get_json(silent=True) or {}
    # TODO: check data["username"] / data["password"] against a real user store
    if data.get("username") != "admin" or data.get("password") != "admin":
        return jsonify({"error": "Invalid credentials"}), 401

    now = datetime.now(timezone.utc)
    token = jwt.encode(
        {"sub": data["username"], "iat": now, "exp": now + TOKEN_TTL},
        SECRET_KEY,
        algorithm="HS256",
    )
    return jsonify({"token": token}), 200


@app.route("/secret", methods=["GET"])
def secret_route():
    auth_header = request.headers.get("Authorization", "")
    scheme, _, token = auth_header.partition(" ")
    if scheme.lower() != "bearer" or not token:
        return jsonify({"error": "Missing or malformed token"}), 401

    try:
        claims = jwt.decode(token, SECRET_KEY, algorithms=["HS256"],
                            options={"require": ["exp", "sub"]})
    except jwt.ExpiredSignatureError:
        return jsonify({"error": "Token expired"}), 401
    except jwt.InvalidTokenError:
        return jsonify({"error": "Invalid token"}), 401

    return jsonify({"msg": f"Hello, {claims['sub']}"}), 200
```

Other common next steps:

- Add a `requirements.txt` (`flask`, `pyjwt`).
- Write a **decorator** (e.g. `@token_required`) so any route can be protected with one line.
- Add **refresh tokens** so users don't have to log in again every few minutes.
- Add automated tests with `pytest` and Flask's `app.test_client()`.
- Run behind a production server such as `gunicorn` and always over **HTTPS** (a stolen token can be reused until it expires).
