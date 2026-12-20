# Eventora

Eventora is an event discovery and booking app with a React/Vite client and an
Express/MongoDB API.

## Requirements

- Node.js 20 or later
- MongoDB running locally, or a MongoDB connection URI

## Configure and run

Configure the API first:

1. In `server`, copy `.env.example` to `.env`.
2. Set `MONGO_URI` if MongoDB is not available at
   `mongodb://localhost:27017/eventora`.
3. Set a private `JWT_SECRET`. Set `EMAIL_USER` and `EMAIL_PASS` to enable
   account and booking OTP emails.
4. Run `npm install` and `npm run dev` from `server`.

In another terminal, run `npm install` and `npm run dev` from `client`. Open
the Vite URL shown in the terminal (normally `http://localhost:5173`). The API
uses `http://localhost:5000`.

## Seed data

Run `npm run seed` from `server` only when you intend to replace existing
users, events, and bookings in the configured database.
