The reports system lets citizens submit road-condition reports and lets admins moderate those reports.

## Backend Location

```text
Backend/src/modules/reports
```

Main files:

- `reports.module.ts`
- `controllers/reports.controller.ts`
- `controllers/report-interactions.controller.ts`
- `controllers/report-moderation.controller.ts`
- `services/reports.service.ts`
- `services/report-validation.service.ts`
- `services/report-credibility.service.ts`
- `services/report-moderation.service.ts`
- `entities/report.entity.ts`
- `entities/vote.entity.ts`
- `entities/report-confirmation.entity.ts`
- `entities/report-moderation-audit.entity.ts`

## Frontend Location

Citizen:

```text
Frontend/features/citizen/my-reports
Frontend/Services/reports.service.js
```

Admin:

```text
Frontend/features/admin/moderation-queue
Frontend/Services/moderation-queue.service.js
```

## Report Categories

```text
checkpoint_issue
road_closure
delay
accident
hazard
other
```

## Report Statuses

```text
pending
under_review
approved
rejected
resolved
```

Public/community report statuses include pending, under review, and approved.

## Citizen Report Flow

```text
Citizen submits report
  |
  v
ReportsController
  |
  v
ReportsService.create
  |
  | rate-limit check
  | spam check
  | duplicate detection
  v
Report row
```

The create service checks:

- Maximum 3 reports per 5 minutes per user.
- Similar report by same user/category/location in a recent time window.
- Duplicate reports of the same category within nearby distance and recent time.

Duplicate behavior:

- Duplicates are not rejected outright.
- The new report can be stored with `duplicateOf` pointing to another report.

## Own Report Management

Citizen endpoints:

```text
GET    /api/v1/reports/my
PATCH  /api/v1/reports/my/:id
DELETE /api/v1/reports/my/:id
```

Behavior:

- Users can view their own reports.
- Users can update or remove their own reports only while status rules allow it.
- Reports that are approved or resolved are protected from own-update/delete behavior.

## Community Reports

Endpoints:

```text
GET /api/v1/reports/community
GET /api/v1/reports/community/:id/history
```

Behavior:

- Groups public community reports by location.
- Shows only the latest report/update for each location group in the main feed.
- Treats nearby reports for the same location as one location-based thread for feed purposes.
- Preserves older public reports/updates for the same location in the history endpoint.
- Uses the latest report's category, status, description, confidence, and interaction state as the current feed state.
- Supports filtering and pagination through query DTO/service logic.

The backend grouping uses nearby-coordinate logic. The current grouping radius is implemented as 50 meters in `ReportsService`. The database still stores individual report rows; the grouping is feed/query behavior, not a separate thread table.

Frontend behavior:

- The citizen Community tab displays the latest location-thread entries.
- Each card can open a History modal for older states at the same location.
- History entries show the previous category/state, status, description, reporter context, timestamp, and confidence where available.
- The citizen UI disables owner voting when the current user submitted the feed item.

## Voting

Endpoint:

```text
POST /api/v1/reports/:id/vote
```

Vote types:

```text
UP
DOWN
```

Behavior:

- One vote per user/report is enforced by the `report_vote` unique constraint.
- Confidence score is recalculated based on up/down votes.
- The backend rejects voting on a user's own report.
- Serialized report responses expose interaction metadata such as `canVote` and `isOwnReport`, and the citizen UI disables the vote buttons when voting is not allowed.

## Confirmation

Endpoint:

```text
POST /api/v1/reports/:id/confirm
```

Behavior:

- Creates one confirmation per user/report.
- Uses a unique constraint on report/user.
- Recalculates or affects report credibility behavior through the credibility service.

Important caveat:

- Backend enforcement against confirming one's own report was not found during inspection.

## Admin Moderation

Moderation endpoints:

```text
GET   /api/v1/reports
GET   /api/v1/reports/:id/similar
PATCH /api/v1/reports/:id/review
PATCH /api/v1/reports/:id/approve
PATCH /api/v1/reports/:id/reject
PATCH /api/v1/reports/:id/resolve
```

Moderation actions:

```text
UNDER_REVIEW
APPROVED
REJECTED
RESOLVED
```

Moderation behavior:

- Validates allowed status transitions.
- Updates report status.
- Writes report moderation audit rows.
- Records global audit log entries for some moderation actions.
- The admin queue requests location-grouped report data with `groupByLocation=true`.
- Queue rows can expose `similarReportsCount` and `isLatestLocationReport`.
- A Similar Reports interaction lets admins inspect related reports submitted for the same location before deciding.

Observed limitation:

- Moderation does not create or promote a report into an incident record.

### Similar Reports Context

Similar reports are moderation context, not only a weak duplicate label.

Endpoint:

```text
GET /api/v1/reports/:id/similar
```

Behavior:

- Returns reports near the selected report location, currently using the same 50-meter location radius.
- Marks which related report is the latest location report.
- Returns count metadata so the moderation queue can show a Similar Reports flag/count.
- Lets admins inspect related reports, reporters, statuses, confidence, and timestamps for the same location before approving, rejecting, reviewing, or resolving.

This feature is implemented in backend service/controller code and surfaced by the admin moderation queue modal. It is context for moderation decisions; it does not automatically merge rows or promote a report into an incident.

## Admin Report Listing

Admin endpoints:

```text
GET   /api/v1/reports
GET   /api/v1/reports/category-summary
PATCH /api/v1/reports/:id
```

`GET /reports` supports filters such as:

- submitted user
- excluded submitted user
- category
- location
- status
- search
- confidence
- duplicates
- radius from coordinates
- sort
- pagination
- `groupByLocation` for location-grouped queue behavior

## Audit Relationships

Report moderation writes:

- `report_moderation_audit` rows.
- global `audit_log` rows for approved/rejected behavior where implemented.

## Frontend Behavior

Citizen report UI:

- Report submission modal/page.
- Own reports.
- Location-grouped community reports.
- Location history modal for older same-location updates.
- Voting and confirmation actions.
- Owner vote blocking is reflected by disabled vote buttons and explanatory tooltip text.
- Citizen preview local data behavior.

Admin moderation UI:

- Moderation queue.
- Review/approve/reject/resolve actions.
- Similar Reports flag/count and inspection modal for related same-location reports.
- Queue state and UI renderer scripts.

## Known Limitations

- Approved reports do not automatically create incidents.
- Own-report voting is enforced in backend service logic; own-report confirmation blocking was not found.
- Duplicate handling stores duplicates rather than rejecting them.
- Community feed grouping is coordinate-radius based, not semantic address matching.
- Report confidence appears vote-based and does not update a user-level credibility score.
- Some expected workflows in product docs may not match current code behavior.
