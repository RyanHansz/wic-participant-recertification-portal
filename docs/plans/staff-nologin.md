# Plan: Remove Cognito Auth from Staff Portal (Local Dev)

**Branch:** `rh/staff-nologin`
**Goal:** Run the staff portal locally with seeded dummy data, no Cognito/OIDC login required.

---

## How auth works today

Authentication touches four places:

| File | What it does |
|---|---|
| `staff/lowdefy.yaml` | Configures the OIDC provider and declares which pages are public. Currently only `404` and `login` are public — everything else requires a valid session. |
| `staff/pages/login.yml` | Renders a Login button that triggers the OIDC flow. Redirects to `recertifications` if already logged in. |
| `staff/pages/recert.yml` | Both SQL queries use `_user: sub` (the Cognito user ID) as a filter parameter — data is scoped to the logged-in staff user's agency. With no user, both queries return zero rows. |
| `staff/templates/page_template.yml` | Shows/hides the Logout button based on `_user: sub`. Minor cosmetic issue only. |
| `staff/docker-compose.yml` | `lowdefy_dev` uses `env_file: .env` which is expected to contain Cognito secrets (`LOWDEFY_SECRET_OPENID_CLIENT_ID`, etc.). Docker Compose fails at startup if this file is missing. |

---

## Changes required

### 1. `staff/lowdefy.yaml` — Remove OIDC config, change homepage

Remove the `auth.openId` block entirely. Removing it disables authentication in Lowdefy v3 — no provider means no auth challenge. Also change `homePageId` from `login` to `recertifications` so users land directly on the data table.

```yaml
# REMOVE this entire block:
auth:
  openId:
    logoutRedirectUri: /login
    scope: openid email
  pages:
    public: ["404", "login"]

# CHANGE this:
config:
  homePageId: login
# TO:
config:
  homePageId: recertifications
```

---

### 2. `staff/pages/recert.yml` — Remove staff_user_id filter from queries

Both queries scope results to a specific staff user's agency via `WHERE su.staff_user_id = :staff_user_id`. Without a logged-in user, `_user: sub` resolves to `null` and both queries return empty.

For local dev, replace the staff-scoped filter with a query that returns all submitted data across all agencies.

**`get_data` query — replace:**
```sql
-- REMOVE the join and where clause:
left join staff_users su on (s.local_agency_id = su.local_agency_id)
where su.staff_user_id = :staff_user_id
and s.submitted = true
-- REPLACE with:
where s.submitted = true
```

Also remove the `parameters` block under `get_data` since it no longer takes any parameters.

**`get_local_agency` query — replace with a static label:**

This query normally returns the logged-in staff member's agency name. Without auth, replace it with a static value (or a query that returns all agency names).

```yaml
# Replace the full get_local_agency request with a static one:
- id: get_local_agency
  type: KnexRaw
  connectionId: postgres
  properties:
    query: select string_agg(name, ', ') as name from local_agencies;
```

This will show "Gallatin, Missoula, Riverstone, Miles City" (or whatever is seeded) in the agency heading.

---

### 3. `staff/pages/login.yml` — Remove or simplify the login page

Since `homePageId` now points to `recertifications`, the login page won't be visited. No change strictly required, but optionally remove the `Login` action from the button and replace it with a `Link` to `recertifications` to keep things clean.

---

### 4. `staff/templates/page_template.yml` — Hide logout button unconditionally

The logout button already uses `visible: _ne: [_user: sub, null]` — without auth, `_user: sub` will always be null, so the button already hides itself. **No change required.**

---

### 5. `staff/docker-compose.yml` — Remove env_file requirement

Docker Compose fails at startup if `.env` doesn't exist. Remove the `env_file` line from `lowdefy_dev` since Cognito secrets are no longer needed.

```yaml
# REMOVE from lowdefy_dev service:
env_file:
  - .env
```

The only secret still needed (`LOWDEFY_SECRET_PG_CONNECTION_STRING`) is already set inline in the `environment` block, so this is safe to remove.

---

### 6. Seed data — already handled

The `docker-compose.yml` includes a `remix` service that runs `npm run dev:dbreset` on the participant portal's database. This seeds submissions from `participant/prisma/seed.ts` into the shared Postgres instance. The staff portal will read from the same database, so dummy submissions will be visible once the stack starts.

To start the full stack:
```bash
cd staff
docker compose up --build --detach
```

Staff portal will be available at **http://localhost:3033**.

---

## Summary of files changed

| File | Change |
|---|---|
| `staff/lowdefy.yaml` | Remove `auth.openId` block; change `homePageId` to `recertifications` |
| `staff/pages/recert.yml` | Remove `staff_user_id` filter from both SQL queries; remove `parameters` blocks |
| `staff/docker-compose.yml` | Remove `env_file: .env` from `lowdefy_dev` service |
| `staff/pages/login.yml` | Optional cleanup — replace Login action with a redirect link |

---

## What this does NOT do

- This does not affect the production Cognito setup — all changes are local dev only on this branch.
- This does not add multi-agency filtering UI. All seeded submissions across all agencies will be visible in one table.
- Document links (presigned S3 URLs) will point to the local Minio instance and will only work if the participant portal's S3 stack is also running.
