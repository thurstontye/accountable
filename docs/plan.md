# Files that change

The implementation should add or change the following areas:

- Root project setup:
  - `package.json`
  - `pyproject.toml`
  - `uv.lock`
  - `.gitignore`
- Backend foundation and seed data:
  - `backend/accountable/main.py`
  - `backend/accountable/database.py`
  - `backend/accountable/seed.py`
- Backend feature modules:
  - `backend/accountable/organizations/routes.py`
  - `backend/accountable/organizations/schemas.py`
  - `backend/accountable/organizations/rules.py`
  - `backend/accountable/contacts/routes.py`
  - `backend/accountable/contacts/schemas.py`
  - `backend/accountable/contacts/rules.py`
  - `backend/accountable/deals/routes.py`
  - `backend/accountable/deals/schemas.py`
  - `backend/accountable/deals/rules.py`
  - `backend/accountable/activities/routes.py`
  - `backend/accountable/activities/schemas.py`
  - `backend/accountable/activities/rules.py`
  - `backend/accountable/pipeline/routes.py`
  - `backend/accountable/pipeline/rules.py`
  - `backend/accountable/dashboard/routes.py`
  - `backend/accountable/dashboard/rules.py`
- Frontend foundation and shared controls:
  - `frontend/package.json`
  - `frontend/vite.config.ts`
  - `frontend/index.html`
  - `frontend/src/main.tsx`
  - `frontend/src/App.tsx`
  - `frontend/src/api/`
  - `frontend/src/components/`
  - `frontend/src/styles/`
- Frontend feature areas:
  - `frontend/src/dashboard/`
  - `frontend/src/organizations/`
  - `frontend/src/contacts/`
  - `frontend/src/deals/`
  - `frontend/src/pipeline/`
  - `frontend/src/activities/`
- Local assets:
  - Bundled Instrument Sans, Instrument Serif and JetBrains Mono font files
- Test and run tooling:
  - `scripts/test-plan.mjs`
  - `e2e/tests/`
  - Backend pytest test modules alongside or near each feature
  - Frontend Vitest test modules alongside or near each feature
- Documentation:
  - `docs/plan.md`
  - `docs/STATUS.md`

# Order of work

## Phase 1: Foundation and isolated test setup

1. Create the root npm scripts and frontend workspace.
2. Create the FastAPI, uv, SQLAlchemy Core, SQLite and seed-data foundations.
3. Add startup migrations/seeding, the runtime database location, isolated test databases and separate test ports.
4. Add the shared API client, frontend layout, navigation, route shell, brand styles and locally bundled fonts.
5. Add an initial deterministic sample dataset covering all organizations, contacts, deals, stages, activities and follow-up states.
6. Verify that `npm run dev` starts both applications and `npm run seed` replaces only the runtime database.

## Phase 2: Organizations and contacts

1. Implement organization schemas, routes, search, sorting and deletion-impact rules.
2. Implement organization table and detail screens, including add/edit/delete flows.
3. Implement contact schemas, routes, status filtering, search, sorting and deletion-impact rules.
4. Implement contact table and detail screens, including linked deals and timelines.
5. Implement organization and contact deletion dialogs with exact impact counts and reassignment/detachment choices.
6. Verify persisted add, search, sort, edit and delete behavior across refresh and restart.

## Phase 3: Deals and activities

1. Implement deal schemas and stage, probability, close-date and delete-impact rules.
2. Implement deal routes, including stage and position mutations.
3. Implement deal table and detail screens, including late-deal badges and direct stage changes.
4. Implement shared activity schemas and routes for notes, calls, emails and follow-ups.
5. Implement activity forms and timelines with independent contact and deal relations.
6. Implement stage-change system activities, completion timestamps and activity edit/delete flows.
7. Verify transaction behavior for stage moves, manual probabilities, Won/Lost dates and linked-record deletion.

## Phase 4: Pipeline

1. Implement pipeline ordering and exact board/column value calculations.
2. Build the six-column drag-and-drop board using a mature drag-and-drop library.
3. Add within-column and cross-column card moves, position persistence, optimistic totals and rollback on save failure.
4. Support adding a deal directly into a selected column.
5. Verify card position persistence and late-deal presentation after refresh and restart.

## Phase 5: Dashboard

1. Implement dashboard period rules for YTD, quarter to date and previous 12 months.
2. Implement open-pipeline figures, won revenue, follow-ups and newest recent activity.
3. Build the monthly revenue line chart, won/lost bar chart and open-pipeline visual.
4. Ensure every dashboard mutation refreshes or recalculates its affected figures.
5. Match the selected desktop mockups while keeping the 1280 x 800 layout readable.

## Phase 6: Shared forms, deletion safeguards and visual polish

1. Complete inline validation, focus behavior, loading, success and failure states.
2. Apply consistent empty, no-results, error and confirmation states.
3. Finish organization, contact, deal and activity delete safeguards.
4. Verify the brand palette, fonts, panel treatment, status colors, tables and dialogs across laptop widths.
5. Use the chosen mockups and screenshots as visual references for the dashboard and pipeline.

## Phase 7: End-to-end verification and completion

1. Run backend pytest coverage and frontend Vitest coverage.
2. Run the complete Playwright suite through `npm test`.
3. Complete a manual desktop pass in Chrome, Edge and Safari where available.
4. Inspect browser console output and normal workflows in every section.
5. Verify `npm run dev`, `npm run seed`, refresh, restart and sample-data reset in a real browser.
6. Update `docs/STATUS.md` only after the implementation and proof checks are complete.

# Risks

- SQLite migrations or seed initialization could accidentally replace existing user data. Startup must seed only an absent or empty database, and tests must use isolated databases.
- Stage moves combine probability, close dates, position and a system activity. Backend transactions must prevent partial updates.
- Manual probability must remain in force until stage changes, while stage changes must replace it with the stage default.
- Cross-column dragging and within-column reordering can become inconsistent with refreshes if positions are not normalized and saved transactionally.
- Won/Lost close-date requirements and moving back to an open stage need strict validation to avoid invalid or misleading dates.
- Organization deletion, contact deletion and deal deletion must never silently cascade or leave broken foreign-key relationships.
- Dashboard totals and charts can drift if won revenue, actual close dates, expected revenue or open-stage membership are calculated inconsistently.
- Browser drag-and-drop behavior and local-font loading can vary across Chrome, Edge and Safari.
- Desktop-only mockups need bounded table and pipeline scrolling at the target width without sideways page overflow.
- Playwright tests that reuse the runtime database or conflict on ports could make `npm test` destructive or flaky.
- Currency, date, late-state and follow-up calculations are timezone-sensitive and should use the computer's local date consistently.

# Proof

## Unit tests

### Backend unit tests

- Database startup and seed tests prove first-run seeding, normal restart preservation and isolated test database use.
- Organization tests prove required fields, web URL handling, search/sort rules and exact unlinked/cascade delete impact.
- Contact tests prove all status values, search, organization links, status filtering and deletion reassignment/detachment rules.
- Deal tests prove stage defaults, manual probability precedence, Won/Lost actual close dates, late-state calculation and exact deletion impact.
- Pipeline tests prove stage ordering, board and column totals, within-column positions and cross-column stage moves.
- Activity tests prove independent optional relations, follow-up lifecycle, completion timestamps and stage-change activities.
- Dashboard tests prove YTD, QTD and previous-12-month ranges, won/lost chart totals and open-pipeline calculations.

### Frontend unit tests

- API parsing and validation tests cover typed responses and Zod field rules.
- Form tests cover required fields, inline errors, first-invalid-field focus, cancel behavior and Won/Lost close dates.
- Table tests cover search, sort, status filtering, no-results states and edit/delete actions.
- Deal tests cover manual probability editing and stage-default replacement.
- Pipeline tests cover position changes, card rollback on failed saves and top-of-column creation.
- Dashboard tests cover period selection, headline figures, chart values and follow-up grouping.
- Shared layout tests cover loading, empty, error, confirmation and destructive states.

## End-to-end tests

- Start the app through the test plan, create isolated data, open `/` and prove the dashboard is populated and visible.
- Run organization journeys: add, search, sort, edit, open detail, and delete with linked-record impact and cascade confirmation.
- Run contact journeys: add all statuses, filter and search, edit, open detail, add linked deals and log activities.
- Run deal journeys: add, search, sort, edit, move stages, set a manual probability and prove close-date and late-state rules.
- Run pipeline journeys: drag across columns and within columns, add at the top of a column, refresh, restart and prove totals and positions persist.
- Run activity journeys: log notes, calls and emails with contact/deal relations, add follow-ups, mark done, reopen, edit and delete.
- Run dashboard journeys: switch YTD, QTD and previous 12 months, and prove chart and headline figures react to data changes.
- Run deletion journeys for organizations, contacts, deals and activities and prove no silent cascade or broken references.
- Run persistence journeys: refresh and restart after CRUD changes, then run `npm run seed` and prove the sample database is restored.
- Run a complete manual browser pass in Chrome, Edge and Safari where available, covering every section at 1280 x 800 or larger and checking console errors and visual polish.
