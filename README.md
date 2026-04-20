# E-Commerce Store with Admin Dashboard

A simple Node.js e-commerce backend with an admin dashboard front-end (practice project).

## Features

- User authentication (signup/login/logout)
- Admin dashboard (frontend folder)
- MongoDB connection

## Tech Stack

- Node.js (ES modules)
- Express
- MongoDB

## Prerequisites

- Node.js 16+ and npm
- A running MongoDB instance (local or cloud)

## Install

From project root:

```bash
cd backend
npm install
```

## Run (development)

From `backend/`:

```bash
npm run dev
```

Or start normally:

```bash
node server.js
```

The server registers routes under `/api/auth`.

## API Endpoints (observed)

- `GET /api/auth/signup` — signup handler
- `GET /api/auth/login` — login handler
- `GET /api/auth/logout` — logout handler

Note: The implementation uses GET handlers for these routes in `backend/routes/auth.route.js`.
