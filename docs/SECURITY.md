# Threat model: Week of Us

Draft from `README.md` and `AGENTS.md`. Jim owns the "accepted" list; correct it. See also `security_best_practices_report.md`, `docs/AUDIT-2026-10-03.md` and `docs/DEPLOYMENT.md`.

## What is worth protecting

1. A family's schedule and whereabouts: who is where on which day, including children.
2. Google Calendar access for each connected adult, and the ability to edit their events.
3. Session signing keys, Google OAuth secrets, the database credentials and push credentials.
4. Household membership and roles.

## Who can do what

- **Household adults** see and edit the household's week, within the Google permissions each has on each calendar.
- **Children** can be assigned tasks; they are people in the plan, not necessarily accounts.
- **Non-members** see nothing.
- **Demo mode** uses local sample data only.

## Threats we defend against

- Crossing households: persistence goes through `src/lib/server/`, scoped by household; drafts are scoped by household and week.
- Editing a calendar event the user may not edit: saves use the user's existing Google permissions and concurrency checks.
- Lost or duplicated writes: create retries reuse the same UUID; refreshes reconcile draft IDs with saved ones.
- Location and schedule leaking through notifications, email or widgets to someone outside the household.
- Demo mode in production (`ENABLE_DEMO`).
- Server-only code or secrets reaching the browser bundle (`server-only`).
- Vulnerable dependencies: `npm audit --omit=dev` is a required check.

## Accepted, by decision

- Adults in a household trust each other with the whole plan.
- The latitude and longitude of each day's location are sent from the server to Open-Meteo for forecasts and geocoding (`docs/WEATHER.md`).
- Event details are stored on the server so the week can be shown quickly.
- The repository is public.

## Rules for changes

- Reset local state and view choices at account and household boundaries.
- A new integration goes behind `src/lib/integrations/` with its own least-privilege scope.
- Anything that sends household data out (email, push, a third-party API) is listed here first.
