# UserFlow — MERN User Management System

A full-stack user management application built with MongoDB, Express, React, and Node.js.

## Features

- Create, view, update, and delete users
- Search users by name or email
- Pagination
- User roles (`USER` and `ADMIN`)
- Password hashing with bcryptjs
- MongoDB Atlas integration
- Responsive dashboard

## Project structure

```text
MERN-FSD/
├── config/                 # MongoDB connection
├── controllers/            # HTTP request handlers
├── middleware/             # 404 and error handling
├── models/                 # Mongoose schemas
├── routes/                 # API routes
├── services/               # Database/business logic
├── postman/                # Postman API test collection
├── frontend/
│   ├── public/
│   └── src/                # React application and styles
├── .env.example            # Backend environment template
├── index.js                # Express app and server entry point
├── package.json
└── README.md
```

## Requirements

- Node.js (LTS recommended)
- npm
- MongoDB Atlas account or a local MongoDB instance

## Setup

### 1. Backend

From the project root:

```bash
npm install
```

Copy `.env.example` to `.env` and add your MongoDB connection string:

```env
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
```

Start the backend:

```bash
npm run dev
```

The API runs at `http://localhost:5000` by default. Check `http://localhost:5000/health` to verify the server.

### 2. Frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Copy `frontend/.env.example` to `frontend/.env`:

```env
VITE_API_URL=http://localhost:5000
```

Start the frontend:

```bash
npm run dev
```

Open the local URL printed by Vite.

## API endpoints

Base URL: `http://localhost:5000/api/users`

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/users` | List users (supports `page`, `limit`, and `search`) |
| GET | `/api/users/:id` | Get one user |
| POST | `/api/users` | Create a user |
| PATCH | `/api/users/:id` | Update a user |
| DELETE | `/api/users/:id` | Delete a user |

Health check: `GET /health`

## Postman

Import `postman/User-Management-26-Tests.postman_collection.json` into Postman to run the API tests. Ensure the backend is running first.

## Important security note

This project is an educational CRUD exercise. The current API does not include authentication or authorization, so its user-management endpoints should not be exposed publicly as-is. Add authentication and role-based access control before production use.
