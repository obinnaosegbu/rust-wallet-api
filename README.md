# Rust Wallet & Ledger API

A wallet service that simulates transfers between users, built to explore correctness under concurrency. It handles no real money and is not production ready.

**Status:** in development. Unchecked items below are not built yet.

## Features

- [ ] Registration and login (Argon2id, JWT)
- [ ] NGN wallets, with amounts stored as integer kobo
- [ ] Atomic transfers with a double-entry ledger
- [ ] Idempotent transfer requests
- [ ] Paginated transaction history
- [ ] Integration and concurrency tests, CI

## Stack

Rust, Axum, Tokio, SQLx, PostgreSQL, Docker Compose, GitHub Actions

## Running locally

Requires Rust, Docker and `sqlx-cli`. These steps assume `compose.yaml` defines a PostgreSQL service named `db`.

```bash
cp .env.example .env
docker compose up -d db
sqlx migrate run
cargo run
```

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` | Token signing secret |

## Tests

```bash
cargo test
```

Integration tests need a running PostgreSQL instance.

## API

Base path: `/api/v1`. All routes except register and login need `Authorization: Bearer <token>`.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/auth/register` | Create an account |
| POST | `/auth/login` | Get a token |
| GET | `/users/me` | Own profile |
| POST, GET | `/wallets` | Create or list wallets |
| GET | `/wallets/:id` | Wallet and balance |
| GET | `/wallets/:id/ledger` | Ledger entries |
| POST, GET | `/transfers` | Make or list transfers |
| GET | `/transfers/:id` | One transfer |

`POST /transfers` requires an `Idempotency-Key` header. A funding route for development is still to be designed.

Errors have the shape `{"error": {"code": "...", "message": "..."}}`.

## Design decisions

- **Atomicity:** balances, the transfer record and both ledger entries commit in one database transaction.
- **Concurrency:** wallet rows are locked with `SELECT ... FOR UPDATE` in ascending ID order, under `READ COMMITTED`.
- **Idempotency:** `(user_id, key)` is unique. Reusing a key with a different request returns 409. Failed transfers roll back the claim, so only successful ones are replayed.
- **Funding:** a system wallet, the only one allowed to go negative, is the source of all simulated money.
- **Ledger:** wallet balances are cached values that must agree with the ledger entries. The application never updates or deletes entries.

## Known limitations

- Single currency
- No deposits, withdrawals or payment provider
- Database-level ledger permissions are not yet set up
