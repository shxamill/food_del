# Contributing

This repository holds one Node.js application: the Express API in `backend/`.

## Local setup

```bash
cd backend
npm ci
cp .env.example .env
```

Never commit `.env` files or real credentials.

## Before opening a pull request

- Run `npm test` in `backend/`. The tests need no database or Stripe key.
- Add or update a test when you change authentication, payments, the cart or orders.
- Keep Stripe secret keys on the server only.
- Don't commit uploads, customer records or database exports.

## Pull requests

Say what changed and why, and list new environment variables or database changes.
