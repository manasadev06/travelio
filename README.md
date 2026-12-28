# Travelio

Travelio is a full-stack trip-sharing application. Users can register, browse and save trips, publish community posts, review and discuss itineraries, and generate AI-assisted travel plans.

## Services

| Service | Technology | Default address | Purpose |
| --- | --- | --- | --- |
| Frontend | React 18, React Router, React Flow, Leaflet | http://localhost:3000 | Browser UI for trips, profiles, posts, and AI planning |
| Backend | Node.js, Express 5, Mongoose | http://localhost:5000 | REST API, authentication, uploads, and MongoDB access |
| MongoDB | MongoDB 7 | mongodb://localhost:27017 | Persistent application data |
| n8n | n8n | http://localhost:5678 | Optional local automation and webhook workflows |

The AI planner UI also uses a hosted n8n webhook, OpenStreetMap Nominatim for geocoding, OpenStreetMap tiles for the map, and OSRM for route geometry.

## Project layout

```text
frontend/
  src/
    api/         Axios API client
    components/  Shared UI components
    context/     Authentication and trip state
    pages/       Application routes
backend/
  config/       MongoDB connection
  middleware/   JWT authentication
  models/       Mongoose schemas
  routes/       REST API route handlers
  scripts/      Database seed scripts
  uploads/      Uploaded cover images
docker-compose.yml
```

## Prerequisites

- Node.js 18 or newer
- npm
- Docker and Docker Compose for the MongoDB/n8n services

## Local setup

### 1. Start MongoDB and n8n

From the repository root:

```bash
docker compose up -d
```

This creates persistent Docker volumes for MongoDB and n8n.

### 2. Configure the backend

Create `backend/.env`:

```dotenv
MONGO_URI=mongodb://localhost:27017/Travelio
JWT_SECRET=replace-with-a-long-random-secret
FRONTEND_URL=http://localhost:3000
API_BASE_URL=http://localhost:5000
PORT=5000
NODE_ENV=development
```

`MONGO_URI` and `JWT_SECRET` are required for normal authenticated use. `API_BASE_URL` controls the public URL written into any returned upload URLs.

### 3. Install dependencies and start the backend

```bash
cd backend
npm install
npm run dev
```

The API health/root endpoint is available at http://localhost:5000/.

To load demo users and trips after MongoDB is running:

```bash
cd backend
node scripts/seedDemoData.js
```

The seed script creates demo users and trips. Its demo login password is `password123`.

### 4. Configure and start the frontend

Create `frontend/.env` if you need to override the API URL:

```dotenv
REACT_APP_API_URL=http://localhost:5000/api
```

Then start the React development server:

```bash
cd frontend
npm install
npm start
```

Open http://localhost:3000.

## Environment variables

The root `.env.example` is a reference for both backend and frontend deployment configuration.

| Variable | Used by | Default | Description |
| --- | --- | --- | --- |
| `MONGO_URI` | Backend | None | MongoDB connection string |
| `JWT_SECRET` | Backend | `SECRET_KEY` fallback | Secret used to sign and verify JWTs |
| `PORT` | Backend | `5000` | HTTP listen port |
| `FRONTEND_URL` | Backend | None | Allowed frontend origin metadata |
| `API_BASE_URL` | Backend | `http://localhost:<PORT>` | Base URL returned for uploaded assets |
| `REACT_APP_API_URL` | Frontend | `http://localhost:5000/api` | Backend API base URL |

Never commit real secrets or production database credentials.

## Docker services

| Service | Port | Persistent data |
| --- | --- | --- |
| MongoDB | 27017 | `mongo_data` volume |
| n8n | 5678 | `n8n_data` volume |

Stop the containers with:

```bash
docker compose down
```

Add `-v` only when you intentionally want to delete the MongoDB and n8n volumes.

## API overview

- `POST /api/auth/register` - Register a user
- `POST /api/auth/login` - Authenticate and receive a JWT
- `GET|POST /api/trips` - List or create trips
- `GET|PUT|DELETE /api/trips/:id` - Read or modify a trip
- `POST /api/trips/:id/like` - Like or unlike a trip
- `POST /api/trips/:id/comments` - Add a comment
- `POST /api/trips/:id/reviews` - Add a review
- `GET|PUT /api/user/profile` - Read or update the authenticated user's profile
- `GET /api/users/:id` - Read a public user profile
- `GET|POST /api/posts` - Browse or create community posts
- `GET /api/admin/posts/pending` - List pending posts for an admin
- `PUT /api/admin/posts/:id/approve` - Approve a pending post

The backend also serves uploaded files under `/uploads`.

## Build and test

Backend:

```bash
cd backend
node index.js
```

Frontend:

```bash
cd frontend
npm test
npm run build
```

## Deployment notes

- Set the frontend's `REACT_APP_API_URL` to the deployed backend `/api` URL at build time.
- Keep `JWT_SECRET` stable across backend instances and deployments.
- Configure MongoDB with authentication and a private network in hosted environments.
- The backend CORS configuration currently allows localhost and `https://travelio-tau.vercel.app`; add production origins explicitly in `backend/index.js`.
- Configure the n8n webhook URL used by `frontend/src/pages/AIFlowchart.js` for the AI planner.
