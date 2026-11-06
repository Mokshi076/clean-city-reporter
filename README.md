# Clean City Reporter

An AI-assisted community platform for reporting waste and cleanliness issues. The project contains a React frontend, an Express API, and MongoDB storage.

## Project structure

```text
backend/
  middleware/   JWT authentication and Cloudinary uploads
  models/       Mongoose User and Report schemas
  routes/       Auth, reports, users, AI, and statistics APIs
  server.js
  seed.js       Recreates the demo database (destructive)
frontend/
  src/components/
  src/context/  Authentication state
  src/pages/    Application screens
docker-compose.yml
```

## Run locally

Requirements: Node.js 18 or newer, MongoDB, and (for image uploads and AI) Cloudinary and Anthropic credentials.

1. Start MongoDB and create `backend/.env` with:

   ```env
   PORT=5000
   MONGO_URI=mongodb://localhost:27017/cleancity
   JWT_SECRET=replace_with_a_long_random_secret
   CLIENT_URL=http://localhost:3000
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   ANTHROPIC_API_KEY=your_anthropic_api_key
   ```

2. Start the API:

   ```bash
   cd backend
   npm install
   npm run dev
   ```

3. In a second terminal, start the frontend:

   ```bash
   cd frontend
   npm install
   npm start
   ```

The frontend runs at `http://localhost:3000` and proxies `/api` requests to `http://localhost:5000` in development.

## Run with Docker Compose

From the repository root, provide the optional Cloudinary and Anthropic values through the shell or a root `.env` file, then run:

```bash
docker compose up --build
```

Compose starts MongoDB, the API, and the frontend. Its MongoDB URI is configured for the Compose network. Change the example `JWT_SECRET` in `docker-compose.yml` before using this setup outside local development.

## Demo data

With the API environment configured, run `node seed.js` from `backend/`. **This deletes all existing users and reports in the configured database before recreating the demo data.** Demo accounts:

- Admin: `admin@cleancity.com` / `admin123`
- Officer: `officer@cleancity.com` / `user123`
- Citizen: `user@cleancity.com` / `user123`

## Main features

- JWT-based registration, login, and role-gated administration
- Report creation with up to five Cloudinary-hosted photos
- Status tracking, comments, upvotes, and location-based map views
- Dashboard analytics and a community leaderboard
- Optional Anthropic-powered report analysis and EcoBot chat

## API overview

- Auth: `/api/auth/register`, `/api/auth/login`, `/api/auth/me`
- Reports: `/api/reports`, `/api/reports/:id`, `/api/reports/nearby`
- Statistics: `/api/stats/overview`, `/api/stats/leaderboard`
- Users: `/api/users` (administrative routes require an authorized role)
- AI: `/api/ai/analyze`, `/api/ai/chat`
- Health: `/api/health`

Most report mutations require a JWT. Report listing supports `status`, `category`, `severity`, `search`, `page`, and `limit` query parameters.
