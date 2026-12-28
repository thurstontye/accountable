# Spec: the Accountable MVP

This document turns `docs/intent.md` into concrete product requirements and a usable design. If this document and the intent disagree, the intent wins.

## Concerns

The following concerns were decided during the specification interview:

1. **Organization deletion.** Deleting an organization keeps linked contacts unlinked. Only after separate confirmation, it deletes linked deals and their activities. This is recorded in the intent and is not a silent cascade.
2. **Probability editing.** Probability is a whole-number input from 0 to 100. Stage changes replace a manual probability with the stage default.
3. **Dashboard reporting period.** The dashboard includes a period picker. Year to date is the default; a quarter-to-date view and the previous 12 months are also available.
4. **Table search.** Organization search matches name, industry and website; contact search matches name, email, phone, job title and organization name; deal search matches name, organization name and main contact name.
5. **Browser verification.** Automated browser coverage uses Chrome, Edge and Safari where those browsers are available in the test environment. The final manual desktop pass checks normal journeys in Chrome, Edge and Safari.
6. **Offline fonts.** Instrument Sans, Instrument Serif and JetBrains Mono are bundled locally with the frontend.

---

## 1. Product shape

**APP-1.** Accountable is a single-user, local desktop application. It has no sign-in, user accounts or sharing in the MVP.

**APP-2.** The app uses the local React frontend, FastAPI backend and SQLite database in `docs/TECH_STACK.md`.

**APP-3.** The backend owns the data rules and returns JSON under `/api`. The frontend never changes its own copy of a server-calculated value without also saving it.

**APP-4.** `npm run dev` starts the frontend and backend together. The app is usable at the printed local address, and all data, fonts and assets are served locally.

**APP-5.** `npm run seed` replaces the database with the sample data. `npm test` runs unit and end-to-end tests against isolated test data and must not change the user's data.

**APP-6.** Every saved change survives refresh and restart. Saves have loading, success and failure states. A failed save leaves the existing record unchanged and explains what happened.

**APP-7.** The MVP is light mode and is designed for laptop and desktop screens. It targets 1280 x 800 or larger and Chrome, Edge and Safari.

**APP-8.** The dashboard is the landing page at `/`. The main navigation is Dashboard, Organizations, Contacts, Deals and Pipeline.

**APP-9.** Dates use the computer's local date. Display dates use `14 Nov 2026`; date-and-time fields use `14 Nov 2026, 15:30`.

**APP-10.** Money is always shown in US dollars, for example `$48,000`.

## 1A. Intended repository structure

The implementation keeps feature code together instead of splitting the app by generic technical layers.

```text
accountable/
├── package.json                 # root npm scripts and frontend workspace
├── pyproject.toml               # Python/uv dependencies and pytest config
├── uv.lock
├── README.md                    # course guide; leave unchanged
├── AGENTS.md
├── backend/
│   ├── pyproject.toml           # backend-only package metadata, if needed
│   ├── accountable/
│   │   ├── main.py              # FastAPI app and /api router registration
│   │   ├── database.py          # SQLite engine, connections and schema setup
│   │   └── crm/                 # CRM domain; other business domains can be added beside it
│   │       ├── organizations/
│   │       │   ├── routes.py
│   │       │   ├── schemas.py
│   │       │   └── rules.py
│   │       ├── contacts/
│   │       │   ├── routes.py
│   │       │   ├── schemas.py
│   │       │   └── rules.py
│   │       ├── deals/
│   │       │   ├── routes.py
│   │       │   ├── schemas.py
│   │       │   └── rules.py
│   │       ├── activities/
│   │       │   ├── routes.py
│   │       │   ├── schemas.py
│   │       │   └── rules.py
│   │       ├── pipeline/
│   │       │   ├── routes.py
│   │       │   └── rules.py
│   │       └── dashboard/
│   │           ├── routes.py
│   │           └── rules.py
│   ├── devtools/                # development-only tools; excluded from the runtime package
│   │   ├── seed.py              # initialize an empty dev DB or explicitly reset it
│   │   └── sample_data.py       # demo records, not application/domain data
│   └── tests/                   # pytest tests; use isolated databases
├── frontend/
│   ├── package.json
│   ├── vite.config.ts
│   ├── index.html
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── api/                 # API client and typed response helpers
│       ├── components/          # shared layout, dialogs, form and table controls
│       ├── dashboard/
│       ├── organizations/
│       ├── contacts/
│       ├── deals/
│       ├── pipeline/
│       ├── activities/
│       └── styles/
├── e2e/
│   └── tests/
├── scripts/
│   └── test-plan.mjs
└── docs/
    ├── intent.md
    ├── spec.md
    ├── BRAND.md
    ├── TECH_STACK.md
    └── STATUS.md
```

**STRUCT-1.** The root package owns the cross-platform commands and npm workspace configuration. It starts both applications and runs the complete test suite.

**STRUCT-2.** The frontend is a React/Vite npm workspace. Feature folders own their routes, screens, queries and mutations; `src/components/` contains only genuinely shared UI controls.

**STRUCT-3.** CRM code lives under `backend/accountable/crm/`; each feature folder owns its API schemas, routes and business rules. The runtime package contains app startup and database setup, not demo records or seed logic.

**STRUCT-4.** Development seed tooling and sample records live under `backend/devtools/`, outside the `accountable` runtime package, and are not imported by the running API. The development launcher invokes the seed tool only to initialize a new or empty local database; `npm run seed` explicitly replaces the runtime database with sample data.

**STRUCT-5.** SQLite stores runtime data outside source control, such as `data/accountable.db`. Test runs use separate databases and ports.

**STRUCT-6.** Backend tests live under `backend/tests/` and use isolated databases. No generic CRUD base classes or generic repository abstraction are required; transactions and validation are implemented in the feature that owns the rule.

## 2. Data model

Every record has an integer ID plus `created_at` and `updated_at` timestamps. Linked records use foreign keys.

### Organizations

**DATA-1. Organizations**

| Field | Rules |
|---|---|
| Name | Required, 1 to 200 characters |
| Website | Optional; saved as a web URL |
| Industry | Optional text |
| Notes | Optional, up to 5,000 characters |

Deleting an organization never reassigns or silently removes linked contacts. It keeps linked contacts unlinked. It requires a separate confirmation before deleting linked deals and their activities.

### Contacts

**DATA-2. Contacts**

| Field | Rules |
|---|---|
| Name | Required, 1 to 200 characters |
| Email | Optional and valid if entered |
| Phone | Optional free text |
| Job title | Optional |
| Organization | Optional |
| Status | Required: Lead, Qualified or Customer; new contacts are Lead |

### Deals

**DATA-3. Deals**

| Field | Rules |
|---|---|
| Name | Required, 1 to 200 characters |
| Organization | Required |
| Main contact | Optional |
| Stage | Required: New, Qualified, Proposal, Negotiation, Won or Lost |
| Value | Required, whole US dollars, 0 or greater |
| Probability | Required, whole percent from 0 to 100 |
| Expected close date | Optional while open |
| Actual close date | Required when stage is Won or Lost; optional on open stages |
| Position | Internal integer or fractional position in its pipeline column |

When a deal is open, `close_date` means the expected close date. When it is Won or Lost, `close_date` means the actual close date.

**DATA-4. Stage rules**

| Stage | Usual probability |
|---|---|
| New | 10% |
| Qualified | 30% |
| Proposal | 50% |
| Negotiation | 70% |
| Won | 100% |
| Lost | 0% |

### Activities

**DATA-5. Activities**

| Field | Rules |
|---|---|
| Type | Required: Note, Call or Email |
| Description | Required, up to 5,000 characters |
| Happened at | Required date and time; defaults to now |
| Contact | Optional |
| Deal | Optional |
| Follow-up date | Optional |
| Follow-up done | Boolean; only meaningful with a follow-up date |
| Completion timestamp | Set when marked done; cleared when marked not done |

An activity may have a contact, a deal, both or neither. If neither is selected, it is still a valid global activity.

**DATA-6. Stage-change records are system-created activities.** They are type `Stage change`, are linked to the moved deal and cannot be manually edited or deleted.

## 3. Business rules

**RULE-1. Stage changes.** Moving a deal to a different stage saves one transaction containing:

1. the new stage;
2. a probability set to the stage default, unless the save explicitly supplies a manual probability;
3. an expected/actual close-date update as required;
4. a "Moved from X to Y" stage-change activity.

**RULE-2. Manual probability.** Editing a deal's probability separately is kept until the deal changes stage. The next stage change replaces it with the new stage default.

**RULE-3. Actual close date.** Moving to Won or Lost requires an actual close date. Adding a deal directly to Won or Lost requires the actual date too. Moving from Won or Lost to an open stage keeps the prior close date as the expected close date until edited.

**RULE-4. Late deals.** An open deal is late when its expected close date is before today's local date. It is not late on the close date itself.

**RULE-5. Expected revenue.** One deal's expected revenue is `value * probability / 100`, rounded only for display. Column and board totals add exact underlying values, then round the result.

**RULE-6. Follow-ups.** An activity with a follow-up date and `follow_up_done = false` is open. It is overdue before today, due today on today, and upcoming after today.

**RULE-7. Completing follow-ups.** Marking done sets `follow_up_done = true` and records the completion timestamp. Marking not done clears the timestamp and restores the open follow-up state.

**RULE-8. Won/Lost contacts.** Moving a deal to Won or Lost does not change contact status automatically. Moving a deal out of Won or Lost does not change contact status.

**RULE-9. Moving pipeline cards within a column.** Moving a card within the same column changes only its position. Moving it to another column applies the stage-change rules.

**RULE-10. Deletion reassignment.**

- Organization deletion keeps linked contacts unlinked. It requires a separate confirmation before deleting linked deals and their activities.
- Contact deletion requires linked deals to be reassigned or the deals deleted, and linked activities to be reassigned to another contact or deal or detached. Deals may keep no main contact.
- Deal deletion requires linked activities to be reassigned to another deal or contact or detached.
- Activity deletion removes only that activity.

No delete action cascades silently. Organization cascade deletion occurs only after the separate confirmation names every affected organization, deal and activity count.

**RULE-11. Deleted-record impact.** Before deletion, the backend supplies exact counts and names of records that will be removed or require reassignment. The organization dialog identifies both contacts that will remain unlinked and deals/activities that require separate cascade confirmation.

## 4. Shared layout

**LAY-1.** The interface uses the brand fonts and colors. Instrument Sans is used for body copy and headings; Instrument Serif is reserved for page or feature titles and accents; JetBrains Mono is used for numeric identifiers and code-like values.

**LAY-2.** The page background is `#F0F4F5`, panels and cards are white, and text uses Midnight `#073B4C`. Panels have rounded corners and no outline.

**LAY-3.** The top navigation is a fixed-height white bar on desktop. It identifies Accountable and contains the five section tabs. The active section has a Midnight background and white text.

**LAY-4.** Below navigation, each page has a title, a short summary and relevant primary actions. Long text does not crowd the side margins.

**LAY-5.** Brand status colors are used consistently:

- open stages use Sea Green, Marigold and Coral where three stages sit together;
- Cerulean represents information;
- Raspberry represents overdue or destructive alerts;
- no gradient fills are used;
- small text uses accessible darker or lighter variants of brand colors.

**LAY-6.** Destructive actions use Raspberry. Confirmations use plain language and the record name.

**LAY-7.** Loading, empty, error and no-results states are visible and distinct. Search and filter values remain in view during changes.

## 5. Screens

### 5.1 Dashboard

**DASH-1.** The dashboard contains open pipeline value and deal count, expected revenue, won revenue and deal count for the selected period, overdue and upcoming follow-ups, recent activity, a revenue line chart, a won/lost bar chart and an open-pipeline visual.

**DASH-1A.** A period picker offers Year to date, Quarter to date and Previous 12 months. Year to date is the default. The picker changes won revenue, won/lost chart totals and chart ranges. Open pipeline is always the current open state and is not filtered to the period.

**DASH-2.** Open pipeline includes only New, Qualified, Proposal and Negotiation deals. Won and Lost deals are excluded.

**DASH-3.** The line chart shows monthly revenue won over the selected period. A Won or Lost deal contributes at its actual close date only when Won.

**DASH-4.** The bar chart shows won and lost deal counts per month over the selected period. The data series use the brand palette.

**DASH-5.** The pipeline visual shows stage values and deal counts for New through Negotiation and makes late deals identifiable. It may be a funnel or a grouped pipeline view; both must match Pipeline totals.

**DASH-6.** Recent activity shows the newest stage changes and user activities, newest first. Stage-change entries appear once.

**DASH-7.** Follow-ups show overdue first, then due today and upcoming. Each row links to the related contact or deal and has a Done control.

**DASH-8.** Dashboard figures are recalculated on page load and after every relevant data mutation. There is no stale cached dashboard.

### 5.2 Organizations table

**TBL-1.** The organizations table has search, sortable headings and a New organization action.

**TBL-2.** Columns are Name, Industry, Website, Contact count and Open deal count/value. The default sort is name ascending.

**TBL-3.** Search matches name, industry and website case-insensitively.

**TBL-4.** Name opens the organization detail page. Each row has Edit and Delete actions.

### 5.3 Organization detail

**ORG-1.** The organization page shows name, website, industry and notes. It lists linked contacts and deals.

**ORG-2.** It contains New contact and New deal actions with the organization preselected.

**ORG-3.** Editing organization data does not alter linked contacts or deals.

### 5.4 Contacts table

**TBL-5.** The contacts table has search, sortable headings, Add contact and row Edit/Delete actions.

**TBL-6.** Columns are Name, Status, Organization, Job title, Email and Phone. The default sort is name ascending.

**TBL-7.** Search matches name, email, phone, job title and organization name case-insensitively.

**TBL-8.** Status filters are All, Lead, Qualified and Customer. Filters combine with search.

### 5.5 Contact detail

**CON-1.** The contact page shows organization, status, job title, email and phone, plus linked deals and a timeline.

**CON-2.** The timeline is newest first and combines activities and deal-related stage changes.

**CON-3.** The page has a Log activity form and may add a follow-up date.

### 5.6 Deals table

**TBL-9.** The deals table has search, sortable headings, Add deal and row Edit/Delete actions.

**TBL-10.** Columns are Name, Organization, Main contact, Stage, Value, Probability, Expected revenue and Close date. The default sort is close date soonest first, with undated deals last.

**TBL-11.** Search matches name, organization name and main contact name case-insensitively.

**TBL-12.** Open deals with past expected close dates show a Late badge and the number of days late.

### 5.7 Deal detail

**DEAL-1.** The deal page shows the deal's organization, main contact, stage, value, probability, expected/actual close date and late state.

**DEAL-2.** The page supports editing stage directly or through the edit form. Direct stage changes use the same rules as the pipeline and form.

**DEAL-3.** The deal page has a timeline with stage-change entries and activities, newest first.

**DEAL-4.** It contains a Log activity form for notes, calls or emails and an optional follow-up date.

### 5.8 Pipeline

**PIPE-1.** The board has six columns in stage order: New, Qualified, Proposal, Negotiation, Won and Lost.

**PIPE-2.** Each open column shows its deal count, total value and expected revenue. The board summary shows open-deal count, value and expected revenue.

**PIPE-3.** Cards show name, organization, value, probability, close date and late state. Clicking the name opens the deal.

**PIPE-4.** Dragging to another column changes stage and saves the move. Dropping within a column changes only position.

**PIPE-5.** A dropped card remains visually in its final position and the board totals update immediately. A failed save restores the card and shows an error.

**PIPE-6.** Adding a deal from a column preselects that stage and places it at the top of the column.

**PIPE-7.** New and existing cards keep their position after refresh and restart.

**PIPE-8.** The Won and Lost columns include all deals in those stages in the MVP.

### 5.9 Activities

**ACT-1.** An activity form offers Note, Call or Email, a required description, happened-at date/time, optional contact and deal relations, and an optional follow-up date.

**ACT-2.** Logging from a contact or deal preselects that relation, but the user may independently change or clear both relation fields.

**ACT-3.** Activities are editable and deletable. System-created stage changes are neither.

**ACT-4.** Deleting an activity requires confirmation and removes only that activity.

**ACT-5.** Completed follow-ups remain visible in timelines and are excluded from dashboard open follow-up lists.

### 5.10 Forms

**FORM-1.** Add and edit forms use the data rules in section 2 and explain required fields.

**FORM-2.** Inline validation appears after submit or when leaving an invalid field. The first invalid field receives focus.

**FORM-3.** On stage changes in a deal form, the probability field updates to the stage default. A manual edit remains in the save unless the stage also changes.

**FORM-4.** Moving to Won or Lost requires an actual close date in the form. The date may be entered manually and is not silently replaced.

**FORM-5.** Organization pickers for deals list all organizations. Main-contact pickers list contacts, preferably those in the selected organization.

**FORM-6.** Cancel closes without saving. Save remains disabled or reports a validation error until required fields are valid.

### 5.11 Delete dialog

**DEL-1.** Every delete asks for confirmation and shows the record name, delete impact and required reassignment or detachment steps.

**DEL-2.** Cancel is the initially focused action. Delete is unavailable until all dependencies are resolved.

**DEL-3.** Organization deletion keeps linked contacts unlinked. A separate confirmation is required before linked deals and their activities are deleted.

**DEL-4.** Contact deletion requires linked deals and activities to be reassigned or detached. It does not cascade.

**DEL-5.** Deal deletion requires linked activities to be reassigned or detached. It does not cascade silently.

**DEL-6.** Successful deletion stays persistent and returns the user to the relevant table or detail page.

### 5.12 Screen wireframes

These wireframes are structural and are not final visual mockups. They define hierarchy, control placement and responsive behavior.

**WIREFRAME-1. Shared frame**

```text
+----------------------------------------------------------------------------+
| [A] Accountable | Dashboard | Organizations | Contacts | Deals | Pipeline  |
|                                    [Global search...] [ + Add deal ]       |
+----------------------------------------------------------------------------+
|                                                                            |
|  PAGE TITLE                                               [Primary action] |
|  One-line summary                                                          |
|                                                                            |
|  [ table / detail / chart / board content ]                                |
|                                                                            |
+----------------------------------------------------------------------------+
```

**WIREFRAME-2. Dashboard**

```text
+----------------------------------------------------------------------------+
| Dashboard                                  [Year to date v] [+ New deal]   |
+----------------------------------------------------------------------------+
| [Open pipeline] [Expected revenue] [Won in period] [Open follow-ups]       |
+----------------------------------------------------------------------------+
|  Revenue won over time                         |  Won / lost deals         |
|  [line chart]                                  |  [stacked/bar chart]      |
|                                                |                            |
+----------------------------------------------------------------------------+
|  Open pipeline                                 |  Recent activity           |
|  New [value]  Qualified [value]                |  Latest entry              |
|  Proposal     Negotiation                      |  Latest entry              |
|                                                |  Latest entry              |
+----------------------------------------------------------------------------+
|  Follow-ups                                                                |
|  [Overdue] [Due today] [Upcoming]                                     |
|  [checkbox] Description  [contact/deal link]  date  [Open]                 |
+----------------------------------------------------------------------------+
```

**WIREFRAME-3. Table page**

```text
+----------------------------------------------------------------------------+
| [Organizations / Contacts / Deals]                     [Search] [+ New]     |
+----------------------------------------------------------------------------+
| [Status filter: All | Lead | Qualified | Customer]             count       |
+----------------------------------------------------------------------------+
| [Name sorted v] [Column 2] [Column 3] [Column 4] [Edit] [Delete]          |
| -------------------------------------------------------------------------- |
| linked record       value        status          date       [Edit] [Delete]|
| linked record       value        status          date       [Edit] [Delete]|
+----------------------------------------------------------------------------+
| [Empty or no-results state]                                                |
+----------------------------------------------------------------------------+
```

**WIREFRAME-4. Organization page**

```text
+----------------------------------------------------------------------------+
| [Organization name]                           [Edit] [Delete]              |
| Website | Industry                                                         |
| Notes                                                                      |
+----------------------------------------------------------------------------+
| Contacts                                      [+ New contact]              |
| [Name] [Status] [Job title] [Email]                                        |
+----------------------------------------------------------------------------+
| Deals                                         [+ New deal]                  |
| [Name] [Stage] [Value] [Close date] [Late]                                 |
+----------------------------------------------------------------------------+
```

**WIREFRAME-5. Contact page**

```text
+----------------------------------------------------------------------------+
| [Contact name]                                [Edit] [Delete]              |
| Organization | Status | Job title | Email | Phone                          |
+----------------------------------------------------------------------------+
| Related deals                                                              |
| [Deal name] [Stage] [Value] [Close date]                                   |
+----------------------------------------------------------------------------+
| Log activity                                                               |
| [Note | Call | Email] [Description] [When] [Follow-up] [Save]              |
+----------------------------------------------------------------------------+
| Timeline - newest first                                                    |
| [call/email/note card]                                                     |
| [deal stage-change card]                                                   |
+----------------------------------------------------------------------------+
```

**WIREFRAME-6. Deal page**

```text
+----------------------------------------------------------------------------+
| [Deal name]                                   [Edit] [Delete]              |
| Organization | Main contact | Stage [move v]                               |
| Value | Probability | Expected/actual close date | [Late badge]             |
+----------------------------------------------------------------------------+
| Log activity                                                               |
| [Note | Call | Email] [Description] [When] [Follow-up] [Save]              |
+----------------------------------------------------------------------------+
| Timeline - newest first                                                    |
| [stage change]                                                             |
| [activity with optional follow-up and Done/Edit/Delete]                    |
+----------------------------------------------------------------------------+
```

**WIREFRAME-7. Pipeline board**

```text
+----------------------------------------------------------------------------+
| Pipeline  [6 open: $value | expected $value]               [+ New deal]    |
+----------------------------------------------------------------------------+
| New      | Qualified | Proposal | Negotiation | Won | Lost                 |
| 3 / $    | 2 / $     | 2 / $     | 1 / $      | 2  | 1                  |
| + Deal   | + Deal    | + Deal    | + Deal     | +  | +                   |
| [Card]   | [Card]    | [Card]    | [Card]     |    |                     |
| [Card]   | [Card]    | [Card]    | [Card]     |    |                     |
+----------------------------------------------------------------------------+
```

Each card shows name, organization, value, probability, close date and a Late badge when applicable.

**WIREFRAME-8. Delete dialog**

```text
+--------------------------------------+
| Delete [record name]?                |
|                                      |
| This will remove:                    |
| - [exact linked-record count]        |
| - [unlinked or detachment impact]    |
|                                      |
| [Resolve dependencies / confirm...] |
|                                      |
| [Cancel]                 [Delete]    |
+--------------------------------------+
```

**WIREFRAME-9. Responsive behavior**

- At 1280 x 800 or wider, the navigation and six pipeline columns fit or permit only a bounded board scroll.
- Below the target desktop width, tables scroll within their content area rather than expanding the page sideways.
- Pipeline columns may scroll sideways below 1280px, with the page itself never sideways-scrolling.
- The dashboard stacks panels vertically on narrower laptop widths and keeps chart labels readable.

### 5.13 Chosen MVP mockups

The implementation follows the selected Accountable MVP mockup set in `docs/mockups/`:

- `accountable-mvp.html` and `accountable-mvp-pipeline.html` are the chosen desktop dashboard and pipeline views.
- `accountable-mvp-dark.html` and `accountable-mvp-dark-pipeline.html` are the dark-mode references.
- `accountable-mvp-mobile.html` and `accountable-mvp-mobile-pipeline.html` are the mobile/narrow responsive references.
- Each HTML view has a matching Playwright screenshot with the same basename and a `.png` extension.

The dashboard mockup emphasizes revenue won and presents open pipeline stages as a funnel. The pipeline mockup shows the same data in six draggable stage columns. The wireframes in 5.12 remain the structural source of truth, while the linked chosen mockups define the final layout and visual hierarchy.

## 5A. API endpoints

All endpoints are JSON under `/api`. Mutations return the affected record or an explicit success object. Validation and not-found responses use FastAPI JSON error bodies with a stable `detail` field.

**API-1. Response conventions**

- `GET` collection endpoints accept `search`, `sort`, `direction`, `page` and `per_page` parameters where specified.
- `POST` creates a record and returns `201` with the created record.
- `PATCH` updates supplied fields and returns `200` with the complete updated record.
- `DELETE` removes only the record permitted by its delete-impact check and returns `204`.
- `409 Conflict` indicates a rule or dependency that prevents a mutation.
- `422 Unprocessable Entity` indicates validation or field errors.
- `404 Not Found` indicates an unknown ID.

**API-2. Organizations**

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/organizations` | List organizations; supports search and sorting |
| POST | `/api/organizations` | Create an organization |
| GET | `/api/organizations/{organization_id}` | Get an organization and its linked contacts/deals |
| PATCH | `/api/organizations/{organization_id}` | Edit an organization |
| GET | `/api/organizations/{organization_id}/delete-impact` | Return contacts to keep unlinked and deals/activities to cascade |
| DELETE | `/api/organizations/{organization_id}?confirm_cascade=true` | Delete with separate organization-cascade confirmation |

Deleting an organization without `confirm_cascade=true` must return `409` and the delete-impact object.

**API-3. Contacts**

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/contacts` | List contacts; supports search, sorting and `status` |
| POST | `/api/contacts` | Create a contact |
| GET | `/api/contacts/{contact_id}` | Get a contact, linked deals and timeline |
| PATCH | `/api/contacts/{contact_id}` | Edit a contact |
| GET | `/api/contacts/{contact_id}/delete-impact` | Return linked deals and activities affected by deletion |
| DELETE | `/api/contacts/{contact_id}` | Delete after reassignment/detachment dependencies are resolved |

**API-4. Deals**

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/deals` | List deals; supports search and sorting |
| POST | `/api/deals` | Create a deal |
| GET | `/api/deals/{deal_id}` | Get a deal and its timeline |
| PATCH | `/api/deals/{deal_id}` | Edit a deal and apply field/stage rules |
| PATCH | `/api/deals/{deal_id}/stage` | Move a deal to another stage; accepts stage, optional probability and close date |
| PATCH | `/api/deals/{deal_id}/position` | Move or reorder a card within or across pipeline columns |
| GET | `/api/deals/{deal_id}/delete-impact` | Return linked activities requiring reassignment/detachment |
| DELETE | `/api/deals/{deal_id}` | Delete after activity dependencies are resolved |

**API-5. Activities**

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/activities` | List activities, optionally filtered by contact or deal |
| POST | `/api/activities` | Create a note, call or email activity |
| GET | `/api/activities/{activity_id}` | Get one activity |
| PATCH | `/api/activities/{activity_id}` | Edit activity fields or follow-up state |
| PATCH | `/api/activities/{activity_id}/follow-up/done` | Mark a follow-up done and set completion timestamp |
| PATCH | `/api/activities/{activity_id}/follow-up/not-done` | Reopen a follow-up and clear completion timestamp |
| DELETE | `/api/activities/{activity_id}` | Delete one activity |

**API-6. Pipeline and dashboard**

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/pipeline` | Return six ordered columns, cards and board/column totals |
| GET | `/api/dashboard?period=ytd` | Return headline figures, charts, pipeline visual, recent activity and follow-ups |
| GET | `/api/meta/stages` | Return the fixed stage labels, probabilities and open/closed state |

Dashboard `period` values are `ytd`, `qtd` and `last-12-months`.

**API-7. Seed operations**

Seed and reset operations are npm/CLI operations rather than public browser mutations:

- `npm run seed` replaces the database with fresh sample data;
- startup creates and seeds the database only when it is absent or empty;
- test setup uses an isolated database and never targets the user's runtime database.

**API-8. Delete impact shape**

Delete-impact responses identify exact records and counts. They contain, as applicable:

```json
{
  "record_type": "organization",
  "record_id": 42,
  "remove": {
    "organizations": 1,
    "contacts": 0,
    "deals": 3,
    "activities": 8
  },
  "keep_unlinked": {
    "contacts": [
      {"id": 11, "name": "Example Contact"}
    ]
  },
  "requires_confirmation": true
}
```

Contact and deal delete-impact responses use the same remove/keep-unlinked structure and omit organization cascade fields.

## 6. Brand and interaction design

**LOOK-1.** Fonts are bundled locally:

- Instrument Sans for body and headings;
- Instrument Serif for page titles and accents;
- JetBrains Mono for numbers and identifiers.

**LOOK-2.** The light palette is:

- page `#F0F4F5`;
- panels white;
- Midnight text `#073B4C`;
- Sea Green `#06D6A0`;
- Marigold `#FFC145`;
- Coral `#F78C6B`;
- Cerulean `#118AB2`;
- Raspberry `#EF476F`.

**LOOK-3.** Panels are rounded and have no outlines. Avoid a border along one edge and avoid gradient fills.

**LOOK-4.** Sea Green and Marigold are not used for small body copy without a darkened brand variant.

**LOOK-5.** Buttons and labels use plain business English. Buttons say what they do, such as "Save", "Delete", "Log activity" or "Mark done".

**LOOK-6.** The dashboard is visually polished: clear hierarchy, readable chart labels, restrained color, and no decorative clutter.

## 7. Sample data

**SEED-1.** A fresh database contains a small realistic dataset: about 10 organizations, 20 contacts and 20 deals.

**SEED-2.** It includes contacts at Lead, Qualified and Customer status and deals in every stage.

**SEED-3.** It includes won and lost deals in the previous months, deals expected to close in upcoming months, and open deals whose expected close date is past.

**SEED-4.** It includes notes, calls and emails, plus follow-ups overdue, due today and upcoming.

**SEED-5.** All stage transitions and linked records are internally consistent. A fresh seed is deterministic enough for screenshots and tests, while date-relative sample values remain realistic on the day it is created.

**SEED-6.** Seeding a new database happens only when the database is empty or new; normal startup never replaces existing user data.

## 8. Acceptance

**ACC-1.** A non-technical person can install prerequisites, run the documented command once, open the dashboard and see populated sample data.

**ACC-2.** Organizations, contacts and deals support add, search, sort, edit and delete. Saved changes survive refresh and restart.

**ACC-3.** Contacts filter by status and their detail pages show linked organizations, deals and timelines.

**ACC-4.** Pipeline dragging changes stage and probability, updates totals immediately, preserves card position, and supports adding a deal directly in a column.

**ACC-5.** Activities and follow-ups appear in timelines and dashboard follow-up lists; completion records a timestamp.

**ACC-6.** Stage changes create one visible timeline entry and dashboard recent-activity entry.

**ACC-7.** Deletion dialogs show linked-record impact and prevent silent data loss.

**ACC-8.** Normal end-to-end browser journeys show no errors in the browser console. Automated tests run in Chrome, Edge and Safari where those browsers are available in the test environment; the final manual pass checks normal desktop use in Chrome, Edge and Safari.

**ACC-9.** Someone uses every section in a real browser before the MVP is called done. Passing tests is required but is not sufficient; workflow reliability, visual polish and durable persistence are judged together.
