---
name: verify
description: How to check a change to Week of Us end to end. Use after any code change and before reporting work as done.
---

# Verify Week of Us

Next.js web app (`src/`), PostgreSQL, and native iPhone and Mac apps with widgets (`ios/`). Read `AGENTS.md` first: this Next.js version differs from older ones, and web and native behavior must stay aligned.

## 1. Fast checks

```bash
npm ci
npm run lint
npm run typecheck
npm run test:run        # one-shot; do not use the watching `npm test` in an agent
npm run build
```
Use these when the change touches them: `npm run test:smoke` (Playwright), `npm run test:database`, `npm run test:family`, `npm run test:offline-recovery`. `npm run check` runs lint, typecheck, tests, build and smoke together.


## 2. Run it

```bash
npm run dev             # http://localhost:3000
```
With no database configured the app opens as an interactive demo, which is enough for most UI work. For real persistence set `DATABASE_URL` and run `npm run db:migrate` (see `docs/SETUP.md`).

Native: the `CommonWeek` scheme of `ios/CommonWeek.xcodeproj` (see `ios/README.md`).


## 3. Exercise the change

In a browser at phone and desktop widths:

- Choose List or Calendar, then Day or Week. Switching either keeps the selected range and day.
- Week List shows all seven days and shows whole-week plans and tasks once, under **This week**.
- In Calendar, click an empty time to open the event editor prefilled; drag an event and confirm it snaps to 15 minutes and keeps its duration.
- Add a task, complete it, fail a save (go offline) and confirm the text is kept for retry and the optimistic change rolls back.
- **Today** resets both the visible week and the selected day.
- Person and calendar filters apply to both views.


## 4. Before you report done

- Lint, typecheck, tests and build pass; the relevant journey tests pass.
- You used the changed view in the browser; native changes were run in the simulator.
- The Calendar and Save invariants in `AGENTS.md` still hold.
- Web and native ordering and behavior still match for anything you changed.

If the session has no Xcode or simulator (a Linux cloud session), run every check above that does not need one and say plainly in your report that the native check was not run.
