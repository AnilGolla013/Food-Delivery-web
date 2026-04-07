(# Food Delivery — Monorepo)

Lightweight food delivery app (frontend, admin, backend) — demo/learning project.

## Project overview

- **frontend/**: customer-facing React app (Vite).
- **admin/**: admin dashboard (Vite).
- **backend/**: Express API with MongoDB, authentication, food, cart, and orders.

## Key features

- Browse food items, add to cart, place orders
- Admin panel to add/manage foods and view orders
- Image uploads for food items
- JWT-based authentication for users and admins

## Prerequisites

- Node.js 18+ and npm
- MongoDB (local or hosted)

## Quick start

1. Clone repository

2. Backend

```bash
cd backend
npm install
# run dev server (uses nodemon)
npm run server
```

The backend reads the MongoDB connection string from `MONGO_URL`.

3. Frontend (customer)

```bash
cd frontend
npm install
npm run dev
```

4. Admin panel

```bash
cd admin
npm install
npm run dev
```

## Environment variables

Create a `.env` in `backend/` with at least:

- `MONGO_URL` — MongoDB connection string
- `PORT` — optional, defaults in code
- `JWT_SECRET` — secret for signing tokens

## Scripts (summary)

- `backend`: `npm run server` (nodemon server.js)
- `frontend`: `npm run dev` (Vite)
- `admin`: `npm run dev` (Vite)

## Repository structure

- `backend/` — API, models, controllers, routes
- `frontend/` — customer React app
- `admin/` — admin React app

## Contributing

PRs and issues welcome. For code changes, follow the existing style and run the appropriate `npm install` and `npm run dev` in the workspace you change.

## License

This project is provided as-is for learning/demo purposes.