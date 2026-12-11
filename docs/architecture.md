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

- Presentation tier: Keep page rendering and user feedback in React, and route all API requests through the shared client using relative `/api` paths. Each capability should show loading, meaningful empty, and accessible error states.
- Logic tier: Keep request validation, domain rules, and response shaping in the Express routes/services. Return deliberate 4xx responses for invalid input or missing resources instead of exposing database cast errors as 500s.
- Data tier: Use Mongoose models for required fields, references, and defaults. Keep seed data repeatable and non-destructive: update or add the OctoFit fixtures without removing unrelated records.
- Activity tracking: Validate the activity type, minutes, and well-formed IDs for an existing user and team before writing. Compute points and `occurredAt` on the server, then persist the activity with its user and team references.
- Team management: Require a name and return `400` when it is missing. Preserve the submitted name and mascot, and maintain member references when creating and listing teams.
- Leaderboard: Sum activity points per team, sort totals from highest to lowest, and assign each result a 1-based rank.
- Workout suggestions: Find the user by email and use their fitness goal and recent activity to select and explain a relevant suggestion. Return a deliberate 4xx when no user matches.

## Test plan

Run checks in dependency order: data contracts, API contracts, then frontend contracts; build each tier after its tests pass.

- Data tier: `npm run test:data --prefix octofit-tracker/backend` — failures indicate model validation/defaults or seed behavior violates the data contract, including seed idempotency or preservation of unrelated records.
- API: `npm run test:api --prefix octofit-tracker/backend` — failures indicate incorrect HTTP status codes or response shapes, invalid activity/team handling, leaderboard totals/ranks, or workout matching/reasons.
- Frontend: `npm test --prefix octofit-tracker/frontend` — failures indicate API integration, rendered content, or accessible loading, empty, and error states do not meet the presentation contract.
- Backend build: `npm run build --prefix octofit-tracker/backend` — failures indicate backend TypeScript type-checking errors.
- Frontend build: `npm run build --prefix octofit-tracker/frontend` — failures indicate frontend TypeScript or Vite production-build errors.
