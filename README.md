# Junta de Agua Zoilabe

One app and one database for the Aldea Zoilabe water board (Tela, Atlántida):
census of households and owners, monthly fees and expenses, personal accounts
with roles, and a permanent history log. The plan gives the Municipality of
Tela read-only access through temporary guest invitations, which are set
aside for now (owner, 25 November 2026).

The full specification is [docs/app-plan.md](docs/app-plan.md). Read it before
changing how money, permissions or the history log work.
## Repository layout

```text
.
├── frontend/   Installable web app (PWA) for phones and computers — React + Vite
├── backend/    HTTP API, business rules and database migrations — Fastify + SQLite
└── docs/       The app plan, status and decisions, design rules, deployment
                notes and the runbook
```

## Status

The full, dated list of what is built and every decision is in
[docs/status.md](docs/status.md). In short (as of 30 November 2026):

- **Phase 0 (Foundation), Phase 1 (Census) and Phase 3 (Close, reports and
  guests): merged**, except what waits or is set aside: guest invitations and
  the shared print layout are set aside (owner, 25 November 2026), and the
  frozen yearly census snapshot waits for four answers from the board.
- **Phase 2 (Finances): built.** Its "done when" test waits for the board to say
  how to run it. Phase 1's (the secretary types 10 paper forms from a phone
  without help) has not been run yet.
- **Phase 4 (Handover): set aside for now** (owner, 25 November 2026).
- **Next: a first version for real use**, at a subdomain of basculacentral.com.
  The real app is not set up on a droplet yet. Before real expenses are entered,
  receipt photos must be backed up: today the nightly backup copies the
  database file only.
- **Test copy: running** at <https://prueba-agua.basculacentral.com> since
  1 November 2026, with made-up data only.

## Where things are

| I want to… | Read |
|---|---|
| Know what the app must do and what the board decided | [docs/app-plan.md](docs/app-plan.md) |
| See what is built and every dated decision | [docs/status.md](docs/status.md) |
| Understand accounts, passwords and the database file | [docs/operations.md](docs/operations.md) |
| Know the rules to follow when changing the code | [CLAUDE.md](CLAUDE.md), [docs/design-rules.md](docs/design-rules.md) |
| Test a change on a phone, or start the test copy over | [docs/test-copy.md](docs/test-copy.md) |
| Put the app on the droplet | [docs/deployment-shared-droplet.md](docs/deployment-shared-droplet.md) |
| Restore a backup | [docs/restore.md](docs/restore.md) |
| Move to PostgreSQL one day | [docs/postgres-readiness.md](docs/postgres-readiness.md) |

## Local development

Requirements: Node.js 22+ and npm. Nothing else: the database is a file
the app creates itself.

The first time:

```bash
npm install
cp backend/.env.example backend/.env
npm run db:migrate                 # creates backend/data/zoilabe.db
npm run db:seed
```

Every time:

```bash
npm run dev                        # leave this terminal open; Ctrl+C stops it
```

- Frontend: `http://localhost:5173`
- Backend health check: `http://localhost:3002/api/health`

### Signing in for the first time

Nobody can sign in until an administrator exists. In a second terminal:

```bash
npm run user:first-admin -- --name "Nombre Apellido" --phone 99998888
```

Digits alone are a Honduran number; another country's starts with its code,
as in `--phone +12025550123`.

It prints the administrator's password, once. Open the app and sign in with
that number and password. Every other account is created from Usuarios. The
command refuses to run once an administrator exists.


### Starting over

`npm run db:reset` empties the local database (it refuses to run in
production). Run `user:first-admin` again afterwards.

### Made-up data to try things with

After `npm run db:reset` and `user:first-admin`, `ALLOW_MADE_UP_DATA=yes npm run db:demo`
fills the database with made-up data from three months ago until today:
eleven families (on time, late, in part, ahead, never, moved away, one from last year's paper form), the fee and
the deadline, donations, expenses with and without a photo, and two entries
undone. Nothing is closed, so every month can still be changed. It acts as
the administrator, goes in through the same rules as the screens, and
refuses a database that already has any family or money, so it cannot spoil
real data. The test copy takes it too:
[docs/test-copy.md](docs/test-copy.md), "Made-up data on the test copy".

### The database

One SQLite file, `backend/data/zoilabe.db` (set `DATABASE_PATH` in
`backend/.env` to put it elsewhere). The API applies new migrations every time
it starts. The file refuses by itself to delete any row, and to change the
history log or the money entries. `npm run db:backup` makes an encrypted copy
and `npm run db:restore` checks one ([docs/restore.md](docs/restore.md)). Photos
of expense receipts are files beside the database, and **`npm run db:backup` does
not copy them yet**. All the detail is in [docs/operations.md](docs/operations.md).

### Testing on a phone

Every push to a pull request, and every merge to `main`, goes to the **test
copy**: a second copy of the app on the droplet, at its own address, with
made-up data only. On the pull request page, wait for the **Test copy** check
to turn green (three to five minutes), then open
<https://prueba-agua.basculacentral.com> on the phone. Never type real families
into it. How it works, and what the owner tries on it for each change:
[docs/test-copy.md](docs/test-copy.md).

On the same Wi-Fi as the computer, the local app can be opened from a phone
too: set `APP_URL=http://<the computer's address>:5173` in `backend/.env`
(`hostname -I`, the first number), restart `npm run dev`, and sign in on the
phone. Installing on the home screen, opening with no signal and the GPS button
need the https address only the test copy has. Tailscale was tried and dropped
(30 October 2026): it works only while the computer is on.

## Checks before pushing

```bash
npm run typecheck
npm test
```

The tests need no database server or settings: each one makes its own
database in memory and throws it away.

They pass on a Windows computer too, although GitHub runs them on Linux only.
Two things there differ, so a test that reads the repository's files allows
for both: Git for Windows checks files out with `\r\n` line endings, and a
`file:` URL's `.pathname` is `/C:/…`, a folder that does not exist
(`fileURLToPath` gives the real one).

On GitHub, every pull request runs two checks: **Tests** (the same two
commands, plus a build) and **Test copy** (the tests again, then the build
on the test copy). Do not merge while either is red.
