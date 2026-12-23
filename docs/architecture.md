# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Use React 19 components and routing with the shared API client, keeping request and loading/error/empty presentation concerns in the frontend.
- Logic tier decision: Keep Express routes thin and put validation, reference checks, aggregation, and workout selection in TypeScript services.
- Data tier decision: Use Mongoose schemas for all entities and idempotent seed upserts that preserve unrelated application records.
- Activity tracking approach: Validate and resolve user/team ObjectIds and existing records, then create activities with computed positive points and an occurrence timestamp.
- Team management approach: Require team names and mascots, default the members array to empty, and preserve submitted members while serving list/create APIs.
- Leaderboard approach: Aggregate activity points by team, sort descending, and assign one-based ranks to each team entry.
- Workout suggestions approach: Find the seeded user by email, select workouts matching their goal or recent activity type, and return a deliberate 4xx for unknown emails.

## Test plan

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - A failure means Mongoose validation, model relationships, seed fixtures, or idempotent seeding is incomplete.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - A failure means activity/team validation, leaderboard aggregation, or personalized workout behavior needs implementation or correction.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - A failure means a route is not rendering API data or its loading, empty, error, or shared-client behavior is incomplete.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - A failure means the TypeScript API implementation is not type-safe or buildable.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - A failure means the React/Vite implementation is not type-safe or buildable.
