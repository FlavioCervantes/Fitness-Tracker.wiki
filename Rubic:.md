----------------------------------------
1) Rubric Checklist (items + acceptance criteria)

- [ ] 3+ form element types (15 pts)
  - Acceptance: At least one page provides text input, number input, select, checkbox, and radio controls in the same UX flow (e.g., Log Workout).
  - Verify: Inspect DOM or screenshot to confirm types.

- [ ] Uses Web Storage or Sessions (15 pts)
  - Acceptance: Server uses express-session (session user). Client uses localStorage for last-used weights and profileCache.
  - Verify: Inspect server config and client localStorage usage.

- [ ] Update existing records — update >= 3 fields (15 pts)
  - Acceptance: PUT endpoint updates at least three fields for a workout_log or user profile; UI allows editing and sends at least 3 fields.
  - Verify: Call PUT and check DB change; inspect UI edit flow.

- [ ] Add records to DB (15 pts)
  - Acceptance: POST /api/workouts that inserts workout + workout_logs in a transaction.
  - Verify: After POST, DB has new workout and logs.

- [ ] Client-side JS >= 50 lines (15 pts)
  - Acceptance: public/js/main.js contains >= 50 non-empty lines that handle DOM, validation, fetch, localStorage.
  - Verify: Count lines (exclude comments if desired).

- [ ] At least two Web APIs (15 pts)
  - Acceptance: App proxies/wraps at least two external APIs (e.g., Wger exercises + Quotable/Quotes API).
  - Verify: client calls /api/external/exercises and /api/quotes/random -> server proxies external APIs.

- [ ] Professional, consistent design (15 pts)
  - Acceptance: No typos, consistent spacing/font, responsive layout. CSS contained in /public/css/styles.css or inline minimal style removed in final.
  - Verify: Review screenshots / live app.