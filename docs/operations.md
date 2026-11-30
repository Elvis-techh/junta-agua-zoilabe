# Accounts, passwords and the database

How accounts and passwords work, and what the database file is and how it is
protected and backed up. Moved here unchanged from the README.

### Accounts and passwords

In **Usuarios**, **Nueva cuenta** asks for the name, the WhatsApp number, the
cargo and a password. The app offers an easy one to read aloud (two syllables
and four digits, such as `bamu4827`); keep it or type another of at least 6
letters or numbers, and give it to the person. The account can sign in at
once: there is no link to send.

- **Signing in.** "Su número de WhatsApp" and "Su contraseña", once on each
  phone. **Ver** shows what was typed. The phone then stays signed in until
  **Salir**, or for 90 days without use; using the app pushes the 90 days
  forward (`src/auth/session.ts`).
- **A forgotten password, or a lost phone.** Open the account in Usuarios and
  tap **Cambiar contraseña**. Every phone signed in to that account signs out;
  the person signs in again with the new one. Changing your own keeps you
  signed in on the phone you changed it on.
- **Wrong passwords.** Nothing locks. Sign-in tries are limited per minute
  for each address (`LOGIN_ATTEMPTS_PER_MINUTE`, 10 by default). A wrong
  password is noted in the server's own log, which the droplet clears over
  time, not in Historial, so nobody outside can fill Historial by guessing.
- **Accounts from before 9 November 2026** have no password and show "Sin
  contraseña": tap **Poner contraseña**. If nobody can sign in at all (the
  only administrator forgot theirs, or every account is from before), give
  one a password from the server's console:

  ```bash
  npm run user:password -- --phone 99998888
  ```

  It prints a new password once and signs that account out everywhere.

No action asks for a PIN or a password again: Quitar and Anular pago ask for
a written reason, and a month close still takes two different people.


### The database

One SQLite file, `backend/data/zoilabe.db` (set `DATABASE_PATH` in
`backend/.env` to put it elsewhere), with its `-wal` and `-shm` companions
beside it. Git ignores the folder. The API applies new migrations every time
it starts, so `npm run db:migrate` is only needed to update the file without
starting the API.

The file refuses, by itself, to delete any row of any table, and to change
any row of the history log (`audit_log`) or of the money entries
(`transactions`, and `payment_months`, how each payment was shared among
months) or of a house's status history (`household_status_changes`) or of
the documents handed out (`documents`, whose number is never given twice):
triggers that `src/db/guards.ts` puts back after every
migration. That includes the delete hidden inside SQLite's `INSERT OR
REPLACE`. Taking one away would take a deliberate `DROP TRIGGER` with
other tools, and the history log's hash chain (`npm run db:verify-log`)
catches any entry changed that way.

`npm run db:backup` copies the file while the API keeps running
(`VACUUM INTO`), checks the copy, and encrypts it with
`BACKUP_ENCRYPTION_KEY` (`openssl rand -base64 32`). `npm run db:restore`
puts a backup into a new file and checks it: see
[docs/restore.md](docs/restore.md).

Photos of expense receipts are not in the database file. Until the storage
bucket is connected (App Plan, Phase 2) they stay on the computer, one JPEG
each, in the folder `receipts` beside the database file (set `RECEIPTS_PATH`
in `backend/.env` to put it elsewhere); the `receipt_files` table says which
expense each belongs to. They are read only through the API, by someone who
may see finances. **`npm run db:backup` does not copy them yet**: on the
droplet they must go to the bucket, or into the backup, before real expenses
are entered.

Moving to PostgreSQL one day: [docs/postgres-readiness.md](docs/postgres-readiness.md)
says when it would be worth it, what changes, and how to move the data
with checks.

