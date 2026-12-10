# API JWT Authentication

A small Flask API that shows how JWT authentication works: one endpoint gives you a token, another accepts requests only when they bring a valid one.

## How it works

| Endpoint | Method | What it does |
|---|---|---|
| `/auth` | POST | Creates a JWT signed with HS256 that expires after **40 seconds**. No username or password is checked. |
| `/secret` | GET | Protected route. Reads the token from the `Authorization: Bearer <token>` header and checks its signature and expiry. Returns `200 {"msg": "autorizado"}` if it is valid, otherwise `401 {"error": "Nao autorizado"}`. |

Tokens are signed and checked with the `secret_key` set in `app.py`.

## Running it

Requires Python 3.8+.

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install flask pyjwt
python app.py
```

The server starts at `http://127.0.0.1:5000` in debug mode.

## Trying it out

```bash
# 1. Get a token
curl -X POST http://127.0.0.1:5000/auth
# → [{"token": "eyJhbGciOi..."}, 200]

# 2. Call the protected route within 40 seconds
curl http://127.0.0.1:5000/secret -H "Authorization: Bearer <token>"
# → {"msg": "autorizado"}

# Without a token, or after it expires
curl http://127.0.0.1:5000/secret
# → {"error": "Nao autorizado"}  (401)
```

> Note: `/auth` returns a JSON **list** (`[{"token": ...}, 200]`) rather than a plain object, because the status code is passed inside `jsonify(...)`. Read the token from the first item.

## Limitations

This is a learning project, not production code:

- The signing key is hard-coded and short (`"1234"`). In real code, load a long random key from an environment variable.
- `/auth` gives a token to anyone; there is no login.
- An `Authorization` header without the `Bearer ` prefix makes `/secret` crash with a 500 error instead of returning 401.
