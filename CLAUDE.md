# Working on Junta de Agua Zoilabe

## This project

One app and one database for the Aldea Zoilabe water board (Tela, Atlántida):
census of households and owners, monthly fees and expenses, personal accounts
with roles, and a permanent history log. Board members use it from phones.

- **Stack:** React + Vite PWA (`frontend/`), Fastify + SQLite through Drizzle and
  `better-sqlite3` (`backend/`), Node 22+. It deliberately uses the same stack
  and conventions as Lindero (`Elvis-techh/land-management`) so one person can
  look after all the apps (Báscula Central, `Elvis-techh/weight_software`, is
  the third). When unsure how something is done, look at how Lindero does it.
- **Commands** (repository root): `npm run dev` · `npm run typecheck` ·
  `npm test` · `npm run build` · `npm run db:migrate` (creates the local
  database file) · `npm run db:demo` (made-up data in an empty database) ·
  `npm run db:generate --workspace @zoilabe/backend` (new migration).
- **Language:** screen text is Spanish in the village's own words ("Registrar
  familia", not "Crear registro"); code, comments and commit messages are English.
- **Docs:** [docs/app-plan.md](docs/app-plan.md) (the specification),
  [docs/design-rules.md](docs/design-rules.md) (the reasons behind the rules
  below), [docs/test-copy.md](docs/test-copy.md),
  [docs/deployment-shared-droplet.md](docs/deployment-shared-droplet.md),
  [docs/restore.md](docs/restore.md),
  [docs/postgres-readiness.md](docs/postgres-readiness.md).
- **Gotchas:**
  - The owner also runs the tests on Windows. Find files with `fileURLToPath`,
    never a URL's `.pathname`, and never assume a line ends in `\n` alone (Git
    for Windows checks files out with `\r\n`).
  - Nginx on the droplet accepts 1 MB requests. Never raise it; shrink photos on
    the phone instead.
  - Tests make their own database in memory. Nothing to install or start locally.

## The specification

[docs/app-plan.md](docs/app-plan.md) is the board's App Plan; build what it
says. Anything that decides how money is counted (fees, late fees, what is
owed, month close) or who may see what is the **board's decision**, never
Claude's: lay out the options and the trade-off, then wait.

## Rules that must never be broken

- **Nothing is deleted.** Records are deactivated with a reason; money mistakes
  are fixed with a reversal entry that points to the original.
- **The server decides.** Every route checks its permission code. Hiding a
  button is a convenience, not security. The server masks ID numbers and phones.
- **Nobody changes the permissions of their own role** (owner, 25 November 2026).
- **A permission turns off with the one it needs** (owner, 25 November 2026).
  `REQUIRES` in `backend/src/lib/permissions.ts` is applied to every signed-in
  request, so a new permission that is no use without another gets a line
  there, and a switch in `frontend/src/permissions.ts` (a test fails without
  one). A button shows only if its screen would open: one that needs a second
  permission lists it in `also` (`frontend/src/home.ts`).
- **Every change is logged** in `audit_log`, in the same database transaction.
- **Money is whole centavos** (integers), shown as lempiras (L).
- **Time is stored in UTC** and shown in Honduras time (UTC-6).

## Database

Details and reasons: [docs/design-rules.md](docs/design-rules.md).

- **SQLite, one file** (`backend/data/zoilabe.db`, or `DATABASE_PATH`). Decided
  29 October 2026: the droplet already runs two SQLite apps.
- **Triggers refuse DELETE** on every table, and UPDATE on the append-only ones
  (`audit_log`, `transactions`, `payment_months`, `household_status_changes`,
  `documents`). `applyGuards` (`backend/src/db/guards.ts`) adds them after every
  migration. Never drop a trigger, never switch off `recursive_triggers` in
  `createDb`, never use `INSERT OR REPLACE` / `UPDATE OR REPLACE`. A migration
  that must change rows of those tables is a decision for the owner first.
- **A house's status and water connection change only through `recordStatus`**
  (`backend/src/lib/householdStatus.ts`). What a house owes, and its late fees,
  read that history, not today's status.
- **Every write runs in `inTransaction`** (`backend/src/db/client.ts`), which is
  synchronous: inside it every query ends in `.get()`, `.all()` or `.run()`,
  never `await`. Slow work (hashing, reading a file) happens before it starts.
- **Instants** are ISO-8601 UTC text read back as `Date` (compare with a `Date`,
  never `now()`); calendar dates are `"YYYY-MM-DD"`; JSON is text.
- **Phones are stored whole** (`+50499998888`). Countries and lengths live in
  `backend/src/lib/phone.ts` and `frontend/src/phone.ts`; a test fails if they
  differ. A masked phone is `••••••` and its last two digits.
- **Spanish text comparisons** happen in JavaScript or `search_text()`, never
  SQLite's `lower()` or `LIKE`.
- **Every document the app hands out** (statement, receipt, census list,
  history log) takes its number from `documents`. Printing leaves nothing in
  Historial (owner, 24 November 2026). Excel files go through `csvFile`
  (`frontend/src/csv.ts`).
- **Receipt photos are files, not rows** (`backend/src/lib/receiptPhotos.ts`),
  served only to someone with `finance:view`. Never send a photo as it comes
  from the camera (`frontend/src/photo.ts` shrinks it).
- **Schema changes** are a new migration, generated with `db:generate`. Never
  edit a migration already on `main`.
- **Keep a move to PostgreSQL possible.** A change that adds a SQLite-only piece
  or relies on one write at a time adds its row to
  [docs/postgres-readiness.md](docs/postgres-readiness.md) in the same pull
  request.

## Screens on a phone

Full list: [docs/design-rules.md](docs/design-rules.md). The ones that break
most often:

- Every screen opens with `BackButton`, which goes to the screen the person came
  from. A new screen needs a name in `labelOf` (`src/home.ts`).
- The button that goes on is `.btn.go` or `.btn.primary`, directly inside
  `.screen`, `.dialog` or `.card`, so it stays above the keyboard.
- Money is typed through `AmountInput`, months and dates through `MonthField` and
  `DateField`, a dialog is always `Dialog`.
- Documents are drawn from lines (`frontend/src/statement.ts`). No PDF library.
- Look at it at phone size with the height cut to about 380 px, and press the
  buttons by touch.

## Live changes

What one person saves shows on the others' open apps (`backend/src/routes/live.ts`,
`frontend/src/live.ts`). The server sends only the newest history log number,
never data; each app reads again through the usual routes, which check
permissions and mask as always. Keep it that way. Full rules:
[docs/design-rules.md](docs/design-rules.md).

- A screen that reads data includes `const live = useLive()` among what the
  reading depends on (a test fails without it), and gives each reading to
  `useNewest()` so an older answer never replaces a newer one.
- Reading again never overwrites what is typed and never puts the screen back
  to "Cargando…". What a person is about to save never changes without them
  knowing (`Dialog`, `useLiveHold`).
- A form that corrects a record sends only what was changed in it
  (`householdChanges`, `personChanges` in `frontend/src/census.ts`).

## How changes flow

1. **One change per branch, from the latest `main`**, named for its purpose
   (`feat/census-paper-mode`, `fix/login-attempt-limit`). Keep it short-lived:
   merged within a day or two.
2. **Unfinished work does not wait on a long branch.** Merge it in small steps
   while it stays unreachable (an unlinked screen, a switched-off permission).
3. **One pull request per change.** The description says what was wrong or
   missing, what changed, how it was checked, what the owner should try on the
   test copy.
4. **Done means:** a test that fails without the change and passes with it,
   `npm run typecheck` and `npm test` green, the **Tests** check green (do not
   merge a red one), and the docs updated in the same pull request.
5. **Docs to update:** `docs/status.md` (a dated entry for what was built or
   decided), `docs/app-plan.md` (what is built and what comes next, and any
   decision only as the board or owner made it), `README.md` only when how to
   run or test the app changes, `docs/postgres-readiness.md` when it applies,
   and this file when it changes how work is done here.
6. **Merge, deploy and release each need their own explicit request.** If
   something broke, revert the pull request (GitHub's Revert button). Never
   rewrite `main`'s history.

## The test copy and the droplet

- The **Test copy** workflow (`.github/workflows/test-copy.yml`) puts every pull
  request on the droplet's test copy ([docs/test-copy.md](docs/test-copy.md)),
  where the owner tries it from a phone. Only made-up data goes there. When a
  feature adds something a screen shows, add it to `npm run db:demo`
  (`backend/src/lib/demoData.ts`) too. The droplet runs `deploy/test-copy/` as
  root, from `main` only, and never builds; keep it that way. From outside,
  `curl https://prueba-agua.basculacentral.com/version.json` shows which build
  runs.
- Claude's only way onto the droplet is the locked key: `ssh lindero-ops status`
  or `nginx` (Lindero's `docs/claude-ops-key.md`). It reads the health of
  Lindero, Báscula Central and Lindero's nginx site, and nothing else; it cannot
  see this app's files or change anything for it. Droplet steps for this app are
  the owner's, pasted into the console.
- **Nginx 1.24 is on the droplet. A site `nginx -t` refuses must never stay in
  `sites-enabled`:** nginx would not start after the next restart and every
  app's site would be down. Steps given to the owner must be safe to paste.

## Safety rails

- Never commit secrets, `.env` files or real data. Never ask for secrets in the chat.
- Never force-push, rewrite shared history, or skip hooks (`--no-verify`).
- Never skip, disable or delete a test to get green.
- Do not run a code formatter over whole files; edit by hand, in the surrounding
  style, and do not refactor what the task does not touch.
- Do not add a dependency without saying why.
