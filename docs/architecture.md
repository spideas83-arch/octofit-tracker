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

- Keep React responsible for rendering pages and showing loading, empty, and error states. Use the Express API to access data.
- Keep Express responsible for validating requests, calculating activity points, sorting the leaderboard, and recommending workouts.
- Use MongoDB for persistence and Mongoose to enforce required fields and defaults, including an empty `members` array for teams.
- Implement the data models first, then the API, and finally the React pages. Preserve the existing seed behavior when it runs more than once.

Record your plan here before editing code.

- Presentation tier decision: React will render the OctoFit pages, fetch data through the Express API, and show loading, empty, and accessible error states.
- Logic tier decision: Express will validate requests and apply the business rules for activities, teams, rankings, and workout suggestions.
- Data tier decision: MongoDB will store records. Mongoose will enforce required fields and default team members to an empty array.
- Activity tracking approach: Validate activity submissions, calculate points, record the activity date, and list saved activities.
- Team management approach: Validate team submissions, create teams with an empty members list by default, and list saved teams.
- Leaderboard approach: Rank users by total activity points in descending order.
- Workout suggestions approach: Use the selected user's goal and recent activity to recommend relevant workouts.

## Test plan

- Baseline before implementation: backend 1 passed and 8 failed; frontend 0 passed and 15 failed.
- Data: verify required fields, the default empty `members` array, and that rerunning the seed preserves existing data.
- API: verify activity and team creation and listing, invalid-input responses, activity points and dates, leaderboard order, and workout suggestions.
- Frontend: verify API data rendering, workout suggestions for Mona, and loading, empty, and accessible error states.
- Rerun `npm test --prefix octofit-tracker/backend` and `npm test --prefix octofit-tracker/frontend` after implementation and compare against the baseline.

Record the commands you run and what each failure means.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
- API command: `npm run test:api --prefix octofit-tracker/backend`
- Frontend command: `npm test --prefix octofit-tracker/frontend`
- Backend build command: `npm run build --prefix octofit-tracker/backend`
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
