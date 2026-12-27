# Food Delivery API

[![CI](https://github.com/shxamill/food_del/actions/workflows/ci.yml/badge.svg)](https://github.com/shxamill/food_del/actions/workflows/ci.yml) [![CodeQL](https://github.com/shxamill/food_del/actions/workflows/codeql.yml/badge.svg)](https://github.com/shxamill/food_del/actions/workflows/codeql.yml)

A Node.js, Express and MongoDB API for a food-ordering app: accounts, menu, cart, orders and Stripe checkout.

**This is a learning project.** It starts from the "Tomato" food-delivery course by [GreatStack](https://www.youtube.com/@GreatStackDev). The course's customer and admin websites are not included here, because they are GreatStack's work. What this repository is for is the security and testing work done on top of the course backend.

## What was changed from the course version

| Problem in the starting code | What this version does |
| --- | --- |
| Anyone could add or remove menu items and change order status | Admin routes need a valid token and the admin role (401 without a token, 403 for customers) |
| Order totals were taken from the browser | Prices and totals are recalculated from the menu on the server |
| An order could be marked paid by calling the verify route | An order is only marked paid after Stripe confirms the checkout session |
| Uploads were accepted before any permission check | Permission is checked first, so rejected requests never write a file |
| Request fields could carry MongoDB query operators | Emails, passwords and ids must be plain strings |
| Unlimited login attempts | 20 login or sign-up requests, and 300 API requests, per 15 minutes per IP |
| No tests | 22 API tests that run on every push |

## Run it

You need Node.js 22 or later and a MongoDB database.

```bash
cd backend
npm ci
cp .env.example .env
npm run server
```

Fill in `backend/.env` before starting. The API runs on http://localhost:4000.

| Variable | Purpose |
| --- | --- |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign login tokens |
| `STRIPE_SECRET_KEY` | Stripe secret key (use a test key) |
| `FRONTEND_URL` | Site Stripe returns to after checkout. Defaults to http://localhost:5173 |

To manage the menu, register an account and then make it an admin:

```bash
npm run make-admin -- you@example.com
```

## Test it

The tests start a temporary in-memory MongoDB, so you don't need a database or a Stripe key.

```bash
cd backend
npm test
```

## Routes

| Access | Routes |
| --- | --- |
| Public | `POST /api/user/register`, `POST /api/user/login`, `GET /api/food/list`, `POST /api/order/verify` |
| Logged-in customer | `/api/cart/*`, `POST /api/order/place`, `POST /api/order/placecod`, `POST /api/order/userorders` |
| Admin | `POST /api/food/add`, `POST /api/food/remove`, `GET /api/order/list`, `POST /api/order/status` |

Send the login token in a `token` header.

## Known limits

- It has not been deployed or used with real payments.
- Tokens don't expire, and CORS is open to every origin. Both need changing before real use.
- Uploaded images are stored on the server's disk.

## Contributing, security and license

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). The [MIT License](LICENSE) covers the changes made in this repository. The original course code belongs to GreatStack.
