# Status and decisions

What is built, what waits, and every decision the owner or the board made, with
its date. It was the "Status" section of the README until it grew past 480
lines; moved here unchanged. Add a new entry here in the pull request that
makes the change, newest decision with its date, as the board or owner made it.
The plan itself is in [app-plan.md](app-plan.md).

Where "below" points to a section, it has moved: "Accounts and passwords" and
"The database" are in [operations.md](operations.md). The step-by-step "Trying …"
sections were removed from the README (30 November 2026), because the owner
tries each change by hand on the test copy; the pull request says what to try.
They are still in the README's git history before that change.

- **Phase 0 (Foundation): merged.** Signing in, roles and permissions, the
  history log, and backup and restore scripts.
- **Signing in: phone number and password** (owner decision of 9 November
  2026). The invitation link and the 6-digit PIN were too much for the
  board's older members, so they are gone, along with the PIN asked again
  before sensitive actions and the lock after 5 wrong PINs. An administrator
  creates each account with a password; the person types their WhatsApp
  number and that password once, and the phone stays signed in until
  **Salir**, or for 90 days without use. See "Accounts and passwords" below.
- **Historial keeps changes, not visits** (owner decision of 9 November
  2026). Signing in and wrong passwords leave no entry there (Usuarios shows
  each account's "Último ingreso", replaced each time), and new entries no
  longer save the phone's description. Entries already saved stay as they
  are: the history log is never changed.
- **A way back on every screen** (owner, 19 November 2026). Every screen
  opens with a button at the top left named after where it goes: "‹ Inicio"
  on Censo, Registrar familia, Cobrar, Quién debe, Saldo de la junta,
  Usuarios, Historial and Configuración, as Vivienda, Gasto, Otro ingreso,
  Estado de cuenta and a payment already had ("‹ Censo", "‹ Cobrar"…). The
  phone's own back still works too; not everyone knows it is there.
  **It goes back to the screen the person was on, and is named after it**
  (owner, 20 November 2026): a house opened from Quién debe comes back to
  "‹ Quién debe", not to Censo, a page that person never visited. Each
  history entry remembers the screen it was opened from (`markFrom`,
  `previousOf` and `labelOf` in `frontend/src/home.ts`; `BackButton` reads
  it). Only a screen opened from outside the app, or a page reloaded on its
  first entry, has no previous screen, and keeps the button above ("‹ Inicio",
  "‹ Censo").
- **Live changes** (asked by the owner, 26 November 2026, since several
  people use the app at once). What one person saves shows on everyone else's
  open app without reloading: at once, or within about 2 seconds when saves
  arrive close together. That covers payments, families, a month close,
  Historial, Configuración, and accounts and permissions: a permission turned
  off takes its buttons away there and then, and a suspended account goes back
  to **Entrar**. It does not get in the way of what someone is doing:
  - While a finger is on the screen or a window is open over it, the screen
    stays still. It updates when the finger lifts or the window closes.
  - What is being typed is never cleared.
  - On weak signal an older answer can arrive after a newer one. It is
    ignored, so a screen does not go back to older information, and **Plazo
    de pago** or **Mora** cannot fill their boxes with the old rule and save
    it again.
  - **Permisos** with switches not yet saved waits, so the server still
    refuses a save that would undo someone else's.
  - **Cobrar** says so if someone else changes the months chosen, and "Sí,
    guardar" saves only after the new figures have been shown.
  - **Cierre del mes** says so if the cash expected changes after the count
    was typed, and prepares only on the next tap.

  It needs signal. After losing it, after the API restarts, or on coming back
  from another app, the screen catches up by itself. Only a number travels on
  the live line, never names or money: each phone then reads its screen as
  usual, with the same permissions.
- **Correcting a house or a person saves only what was changed** (asked by the
  owner, 27 November 2026). Two people can have the same form open: one
  changes the sector and the other the references, or one the name and the
  other the phone, and both changes stay. Until now each save sent the whole
  form, so the second one put the old sector or name back. If both change
  **the same thing**, the last save wins. The phone, or why there is none,
  counts as one thing, and so do the water connection and its date. A form
  still shows what it held when it was opened; the file shows both changes
  once it closes.
- **Every amount takes up to L 999,999,999.99** (owner, 19 November 2026),
  since nobody knows how much a payment, an expense or the board's money
  will one day be: Cobrar, Otro ingreso, Gasto, the fees in Configuración, a
  family's different amount in Registrar familia, and Saldo de la junta.
  Each field takes nine digits before the point and two after, on the phone
  and on the server (`MAX_AMOUNT_CENTAVOS` in `backend/src/lib/money.ts`,
  `AMOUNT_WHOLE_DIGITS` in `frontend/src/census.ts`; a test fails if the two
  differ). Until then most fields stopped at L 99,999.99, and a different
  amount at L 10,000.00. An amount longer than 9,999,999.99 is drawn a
  little smaller, so it still fits beside the field next to it.
- **Phase 1 (Census): merged.** Registrar familia (one question per screen,
  with the fee question), paper entry mode, duplicate check, search and
  list, household file, offline queue, inactive status, and Configuración →
  Sectores. Its "done when" test (the secretary types in 10 paper forms from
  a phone without help) has not been run yet. Owner decision of 4 November
  2026: phones carry a country code, chosen from a list of nine, with Honduras
  (+504) first. Owner decision of 19 November 2026: the **identity number and
  the references are optional**. A family may not want to give its ID, and
  whoever registers may not write easily; the president asks for them later
  where the board needs them. Both can be added from the household file
  (Corregir). With no ID there is nothing to check for a duplicate, so
  "Agregar otra vivienda" from a person's file adds the house to that person
  by who they are, not by their ID. An ID that is typed must still have 13
  numbers, and one ID still belongs to one person (the database refuses it
  twice). The App Plan's Census table now says both are optional.
  - **Name check: built.** Owner decision of 19 November 2026, because an ID
    is no longer always there to tell two families apart. In Registrar
    familia, once the name is typed, the app compares it with every person
    already registered, whether they have an ID or not. It ignores accents,
    capital letters, "de" and "la", and one wrong letter in a long word
    ("Maria Rodrigues" finds "María Rodríguez"); two names are alike when
    the first names match and the last word of the shorter name is in the
    longer one, so "Juan Pérez" finds "Juan Carlos Pérez López" but not
    "Juan Martínez", and brothers "Carlos Pérez Díaz" and "Luis Pérez Díaz"
    are not mixed up. It lists up to five (name, house code, sector and
    references) and the registrar either taps one ("Agregar otra vivienda" to
    that person) or taps **No, es otra familia**. It is a warning, never a
    block: the entry saves either way. Who the registrar said it is not is
    kept in Historial with the registration. It needs signal, like the
    check by ID: with none, the entry is saved on the phone without it.
    It does not know a name written surname first. The owner tried it on the
    test copy on 19 November 2026 and found it good.
- **Phase 2 (Finances): built**; its "done when" test waits for the board to
  say how to run it. Its pieces, in build order, are ticked off under "What
  comes next" in the [app plan](docs/app-plan.md).
  - **Fees in Configuración: built.** The base monthly fee, the late fee
    (mora), the reconnection fee and the connection fee (added by the owner
    on 14 November 2026), each from the month it starts. The
    census shows the base price's amount once one is set. See "Trying the
    fees" below. Owner decisions of 2 November 2026: a change may start in
    the current month (since 12 November 2026, also a past month: see below);
    an amount typed wrong may be corrected with a reason
    until a payment is made at it; an amount may be zero. Owner decision of
    6 November 2026: until a payment is made at
    it, an amount may also be removed ("Quitar"), with a reason; it stays in
    the database, marked removed, and its months go back to the amount
    before it.
  - **Monthly fee payments (Cobrar): built.** The treasurer picks the
    house, the months, the amount and date, how it was paid and the paper
    receipt's number, then "¿Está correcto?". See "Trying Cobrar" below.
    Owner decisions of 6 November 2026: the money fills the chosen months
    oldest first; a payment larger than those months owe is refused; a month
    keeps the price it had when its first money arrived. Owner decision of
    19 November 2026: Cobrar opens on every house in the census, by name, to
    scroll or search; tapping one asks **¿Qué está pagando?** (Cuota
    mensual, Mora, Reconexión, Conexión, Donación, Otro ingreso), and the
    monthly fee goes on to the months while the others go to Otro ingreso
    for that house, already answered. **Quién debe** stays on Cobrar, at the
    top; **Otro ingreso** left it for its own button on Inicio.
  - **Removing a fee amount (Quitar): built.** Until a payment covers its
    month, with a reason (owner decision of 6 November 2026).
  - **Every role holds every permission: built.** Owner decision of
    6 November 2026: the board does not always meet in full, and a task only
    one or two people could do would wait for them. Roles stay, so Historial
    shows who did what, and a permission can still be taken from a role
    on the Permisos screen (below). A database
    seeded before that day gets every permission once, the next time the
    seed runs (the test copy runs it on every update), with a history entry for each role that gained something. A
    month close still takes two different people: the database refuses an
    approval by whoever prepared it.
  - **Permisos: built.** The screen for what each cargo may do, from Inicio
    → **Administración**, or the bar at the bottom. Choose a cargo, tap a
    permission to turn it off or on, then **Revisar y guardar** and, on
    **¿Está correcto?**, **Sí, guardar**. Nothing changes until then.
    **A permission turns off with the one it needs** (owner decision of
    25 November 2026): without **Ver finanzas** a cargo cannot record,
    correct, close or print money; without **Ver el censo** it cannot see
    full identities, register, deactivate, set a different fee or print the
    census; the same for **Ver el historial** and printing it, and for
    **Ver los permisos** and editing them. The server applies it to every
    request (`REQUIRES` in `backend/src/lib/permissions.ts`) and refuses to
    save a set that breaks it. Until now the server would still print
    finances for a cargo without "Ver finanzas"; no cargo had lost it.
    **Nobody changes the permissions of their own cargo** (owner decision of
    25 November 2026), even with **Editar los permisos**: their own cargo is
    only read, and the server refuses a save of it. So a cargo cannot give
    itself back what was taken from it, and the Administrador's cargo is
    changed only by someone of another cargo that has "Editar los permisos".
    Every cargo starts with the same permissions, so until the administrator
    changes them here, the cargo beside a name changes nothing. The
    Administrador always keeps **Administrar usuarios**, **Ver los
    permisos** and **Editar los permisos**. Before saving, the app warns when
    a cargo that loses something keeps **Administrar usuarios**, since with
    it someone can make an account of another cargo. If someone else saved
    the same cargo meanwhile, the save is refused and the screen shows it as it is now. The
    Historial entry says in words what was taken away and given. A button
    whose screen would not open is not shown: **Cobrar** and **Otro ingreso**
    need "Ver el censo" too, and without it the houses on **Quién debe** and
    on a month's fee do not open. "Ver finanzas" still shows the names of
    those who owe. **Crear y revocar invitaciones** has no switch while
    guest invitations are set aside, and the two different-fee permissions
    share one, since a different fee is only set while registering. See
    "Trying los permisos" below.
  - **Every screen on everyone's Inicio: built.** Owner decision of
    14 November 2026: the whole board sees the same screens, whatever its
    role, the administrator too. Inicio shows first the large buttons for
    what the role usually does (App Plan), then every other built screen
    under **Otras tareas**, so a president can open Cobrar and an
    administrator can register a family without going through a household's
    file. Owner decision of 19 November 2026: **Usuarios**, **Permisos** and
    **Configuración** come last, under **Administración**, for every role,
    because they are seldom needed; an administrator, whose own buttons are
    all setup ones, sees the day's tasks first.
  - **Corrections (Anular pago): built.** A payment recorded by mistake is
    undone from the household's file with a reason: a reversal
    entry with the opposite amount that points to the original. See step 8
    of "Trying Cobrar" below. Owner decisions of 7 November 2026: only a
    whole payment is reversed (a wrong amount or month is reversed and
    recorded again); the reversal is dated the day it is made and counts in
    that month; it can be made at any time, even after the original's month
    is closed; and a reversal is final.
  - **Past fee changes: built.** Owner decision of 12 November 2026: a fee
    may also take a change that starts in a past month, so the fees of the
    years in the paper book can be entered before what houses already owe
    is counted. It is refused once a payment of that fee falls in the months
    it would cover (from its month up to the next amount). The same months
    decide whether an amount may still be corrected or removed, so an old
    amount stays correctable while its own months hold no payment. See steps
    3 and 4 of "Trying the fees" below.
  - **What each house owes: built.** Owner decision of 13 November 2026,
    replacing the start month of 7 November: there is no start month. Each
    family's history is typed in through Cobrar, each payment with its own
    date and months, from whatever date it begins. A family owes every month
    not paid in full from its first entered payment (or the month it was
    registered, if earlier, or while nothing is entered) once that month's
    payment deadline is over; a skipped month stays owed after a later one is
    paid. The deadline is set in Configuración → **Plazo de pago**: the day
    of each month by which it is paid, plus grace days (until set, the last
    day of the month, with no grace). The household's file shows it under
    **Lo que debe** ("Debe el mes de octubre de 2026", "Debe los meses de
    …"), and Cobrar lists owed months older than its usual list first, under
    **Debe de antes**. See "Trying Lo que debe" below. Owner decisions of the
    same day: late fees for months owed from before the app only where the
    paper book shows one (the late fee piece will do it); a different amount
    does not price months before it started, for now.
  - **Other income (Otro ingreso): built.** A late fee (mora) and the
    month it covers, a reconnection, a connection fee, a donation or other
    income, each with who paid, the amount, the date, how it was paid and
    the paper receipt's number, then "¿Está correcto?". A late fee is
    recorded under "Mora" with its month, a reconnection under "Reconexión"
    and a connection under "Conexión", so Configuración's checks see them: a
    fee amount with one paid in its months can no longer be corrected or
    removed. Their amount is Configuración's (the late fee of the month it
    covers, the reconnection or connection fee of the day it is paid);
    another amount needs a reason (App Plan, Module 2), and until
    Configuración has an amount for it the entry is refused. The app records
    a late fee only where the treasurer enters one, as the owner decided on
    13 November 2026 for months from the paper book. A house's late fee for a
    month is recorded once. A
    connection fee, a donation or other income may be from someone outside
    the census (entered from **Otro ingreso** on Inicio, under **Otras
    tareas**), and other income says what it is. An entry recorded by
    mistake is undone with **Anular**, as a payment is. A house's monthly fee
    and its late fee written on one receipt, the same day, do not count as a
    repeated receipt number. See "Trying Otro ingreso" below.
  - **Month-end late fees and Quién debe: built.** Owner decisions of
    14 November 2026: the app adds a late fee by itself only from a month
    set in Configuración → **Mora** (until it is set, none; earlier months
    have only the late fees typed in from the paper book); only active houses
    with water (connected or shared) build them up; and late fees are worked
    out each time from the payments, never written down, so an old payment
    typed in later corrects them by itself. As Module 2 says, a month counts
    as paid only when its full fee arrived by its deadline (Plazo de pago), so
    a month paid in full late still owes its late fee. A month's late fee is
    Configuración's late fee for that month, and it is paid by a "Mora" entry
    for that month in Otro ingreso. The household's file shows it under **Lo
    que debe** ("Debe la mora de octubre de 2026: L 50.00."), and **Quién
    debe** (the treasurer's home button, and Cobrar) lists every house that
    owes, the most owed first, each month with its fee left and its late fee.
    Owner decision of 19 November 2026: a house that is inactive or "Sin
    conexión" today is listed too, marked "Inactiva" or "Sin conexión", for
    the months it owes from when it had service (until then only active
    houses with water were listed). See "Trying Quién debe" below.
  - **Status history: built.** Owner decisions of 14 November 2026: each
    house keeps when it was active or inactive, and with or without water
    (**Estado y agua** on its file). **Desactivar**, **Reactivar** and a new
    water connection ask "¿Desde cuándo?", starting at today, so a family
    typed in from the paper book can say it was cut off since March 2025.
    The newest entry takes over from its date; nothing entered before it
    changes. A month is owed, and can owe a late fee, only if the house was
    active and with water ("Compartida" counts) on the day its deadline
    ended. So a house inactive since February owes nothing from then on, and
    still owes the months before. Houses registered before the history
    existed start active since they were registered, and those inactive now
    are inactive since their last "desactivó" in Historial. The owner tried
    it on the test copy on 19 November 2026 and found it good. See "Trying
    the status history" below.
  - **Expenses (Gasto): built.** The treasurer's **Gasto** button: what kind
    of expense (the categories of Module 2), who was paid, the amount and
    date, how it was paid, and a photo of the receipt or invoice, then "¿Está
    correcto?". Owner decisions of 15 November 2026, where the plan did not
    say: the photo is asked for every time, and an expense with no paper is
    saved only with **No hay recibo** and a written reason, marked "Sin
    foto"; it asks how it was paid, as Cobrar does; the number on the
    supplier's invoice is optional, and the same number from the same
    supplier is flagged, not blocked. "Otro gasto" says what it is. A wrong
    expense is undone with **Anular**, as a payment is. Photos stay on the
    computer, in a folder beside the database file, until the storage bucket
    is connected (see "The database" below). See "Trying Gasto" below.
  - **Household statements (Estado de cuenta): built.** From a household's
    file, **Estado de cuenta** shows what the house paid from a month the
    treasurer chooses (January of this year to start with) and what it owes
    today: the same months and late fees as **Lo que debe**. Payments that
    were undone are left out. **Hacer para enviar** gives it a document
    number (one counter for every document the app hands out) and draws it
    as a picture with the board's name, the date and time and who made it.
    It leaves nothing in Historial (owner decision of 24 November 2026:
    printing is not logged; until then it was). Owner decisions of 15 November
    2026: the statement is a picture, shared through the phone's own Share
    button, with a second button that opens the family's WhatsApp chat with
    the same statement as text; and the treasurer chooses the month its
    payments start from. See "Trying Estado de cuenta" below.
  - **Digital receipts (Recibo digital): built.** On a payment or other-income
    card in a household's file, **Recibo** opens the entry as a receipt and,
    with **Hacer y compartir**, draws it as a picture to send by WhatsApp,
    exactly like a statement and sharing its document number, and, like a
    statement, leaving nothing in Historial (owner decision of 24 November
    2026). Owner decision of 16 November 2026: receipts cover other income (late fees,
    reconnections, donations, other) as well as monthly fees, and one running
    count numbers every document. An expense has no resident receipt, and a
    payment that was undone has none. The paper receipt still stands; this is
    made only on request. See "Trying el recibo digital" below.
  - **Opening balance (Saldo de la junta): built.** A new **Saldo de la
    junta** button on Inicio. The treasurer enters, once, the cash in the box
    and the money in the bank on the first day of the month the app's money
    begins. The screen then shows **Dinero ahora**: the cash and the bank,
    plus everything that came in and went out from that month on, and a line
    "Pagado con «Otro»" only when something was paid that way. Owner
    decisions of 17 November 2026: two figures, cash and bank, with "Otro"
    on its own line so it is never mixed into the cash counted at month
    close; entries dated before the opening month (typed in from the paper
    book) are already inside the balance and count only for what each house
    owes; a wrong balance is fixed with **Corregir** and a written reason,
    which keeps the old one, until the first month's close is prepared; it
    needs no approval of its own, because the first month close shows it and
    already takes a second person. See "Trying Saldo de la junta" below.
  - **Month close (Cierre del mes): built.** Owner decisions of 19
    November 2026. Anyone on the board may prepare a close, approve it or
    send it back; the one rule is that whoever prepared a month cannot also
    approve it (the server and the database both refuse it). The same screen
    opens from the treasurer's **Preparar cierre**, the president's and
    vice-president's **Aprobar cierre**, and **Cierre del mes** under "Otras
    tareas" for everyone else. It shows the oldest month not yet closed,
    once it is over, starting with the opening balance's month; months
    close in order, and a month with no entries is closed too. Caja and
    Banco are side by side: at the start of the month, what came in, what
    went out, and what should be there ("Debe haber"), with what each
    category added up to under **Ver de qué es**. Only the cash is counted:
    whoever prepares it types **Efectivo contado en caja**; if it is not
    what the app expects, it asks **Por qué no cuadra**, and the month shows
    a **Faltante** or **Sobrante de caja**. From then on the cash counts
    from what was counted, in the next month's figures and in Saldo de la
    junta; the bank is checked against its statement by eye. Someone else
    then taps **Aprobar cierre**, or anyone, the preparer too, taps
    **Devolver** with a reason, and the month opens again with that reason
    shown. While a month is prepared or closed, an entry dated in it is
    refused ("Registre el pago con la fecha de hoy y escriba en la nota de
    qué fecha es"), and the opening balance cannot be corrected; a reversal
    is dated the day it is made, so an entry of a closed month can still be
    undone. Closed months are listed below, each with its figures. Each step
    is in Historial, under Finanzas. See "Trying Cierre del mes" below.
  - Next: Phase 2's "done when" test, once the board says how to run it.

  A different amount starts with the month after the house's last payment
  (board decision, 25 October 2026); a newly registered house has none yet,
  so its amount starts with the month it is registered in.
- **Phase 3 (Close, reports and guests): merged, except what waits or is set
  aside.** The month close above was its first piece; all of them are listed
  under "Phase 3 pieces" in the [app plan](docs/app-plan.md).
  - **Resumen del mes: built.** Asked for by the owner on 19 November 2026,
    so the board can check, month by month, who was charged, who paid, who
    still owes, what came in and what the money was spent on. It opens from
    **Resumen del mes** on Inicio (the treasurer's, the president's, the
    fiscal's and the vocales' own button; under "Otras tareas" for the
    rest) on the month in progress; tapping the month's name (**Cambiar**,
    always shown) lists every month from the opening balance's, or says
    why there is only this one while the opening balance is in this month. One phone screen shows
    the month's money (at the start, **Entró**, **Salió**, at the end, or
    "Hay ahora" for the month in progress), its close's status, and its fee
    ("Pagaron todo: 5 de 10 casas", "Falta cobrar: L 495.00 con mora").
    **Entró** and **Salió** open every entry of the month by category, each
    with who paid or who was paid, what for, the date, the receipt or
    invoice number and how it was paid; an expense shows **Ver la foto** or
    "Sin foto" with its reason, and an entry undone says when and why. The
    fee opens every house charged that month, by name: first those that
    still owe something of it (its fee or its late fee), then those that
    paid it all; tap one to open its file. Nothing is counted anew: the
    money is the month close's, the entries add up to its lines, and who
    owes is what "Lo que debe" and Quién debe say. Looking at it needs "Ver
    finanzas" and gives out no document number. See "Trying Resumen del
    mes" below.
  - **Estado financiero del mes: built.** The same month as a document
    (App Plan, Module 5: "Monthly financial statement"), asked for in the
    plan's Phase 3 list. **Hacer estado para enviar**, under the fee card on
    Resumen del mes (shown to whoever may export finances), opens it for
    the month on screen; **Hacer para enviar** gives it the next document
    number (the same count as statements and receipts) and draws it as a
    picture; nothing is written to Historial (owner decision of 24 November
    2026: printing is not logged). The picture has the board's
    name, the month and whether it is closed (a month not closed says its
    figures may still change), the money at the start, what came in and
    what was spent, what is left in the box and the bank, and the month's
    fee. **Compartir la imagen**, **Enviar como texto** (WhatsApp asks which
    chat) and **Guardar la imagen** work as on Estado de cuenta. What came
    in is by category, with how many entries; each expense is its own line
    with who was paid, the date and the invoice number. Under the fee it
    lists the houses that still owe something of the month (**Faltan de
    pagar**), each with the owner's name, what it owes and its code, as
    Resumen del mes does; owner decision of 24 November 2026, though the
    document is sent on by WhatsApp. It never carries an ID number or a
    phone. Nothing is counted anew. See "Trying Estado financiero del mes"
    below.
  - **Lista del censo: built.** The census list for the municipality and the
    board's papers (App Plan, "Reports": filtered by sector and status;
    screen, printout, CSV). On **Censo**, **Imprimir** opens it: choose the sector (or all) and active, inactive or all houses.
    **Imprimir** gives the list a document number and opens the phone's or
    computer's print window (on a phone, "Guardar como PDF" is there too).
    **Guardar para Excel** does the same and saves a CSV file instead.
    **Nothing is written to Historial** (owner decision of 24 November 2026:
    the board will not audit who printed what); the list itself says who
    made it and when. Both carry the same heading (board, number, filters, who made it and when)
    and the same columns: code, name, relation, identity, phone, sector,
    references, water, status (with why it is inactive), paper form number
    and last verified date (the board agreed on these columns on 24
    November 2026). A phone is written without its "+" ("504 9988-7766"), so
    Excel keeps it as text. Identity and phone are whole only for someone
    with "Ver identidad y teléfono completos"; otherwise the server masks
    them, and the list says so. It needs "Ver el censo" and "Imprimir y
    exportar el censo". See "Trying la lista del censo" below.
  - **Verificación del censo: built**, the first half of the yearly census
    snapshot (App Plan, Module 1, "Yearly verification": "In December the
    app lists houses not verified that year, then freezes a census snapshot
    for the municipality"). On a house's file, **Datos revisados** says
    someone went over its details with the family today and they are right:
    its "Verificada el" date becomes today, with one entry in Historial. A
    second tap the same day changes nothing. On **Censo**, **Verificar**
    lists the active houses not verified this year (Honduras's calendar
    year), under their sector, each with when it was last verified. A house
    gets its first date when it is registered (the paper form's date in
    paper entry mode), and an inactive house is not listed. It needs
    "Registrar y editar el censo" to mark a house, and "Ver el censo" to see
    the list. See "Trying la verificación del censo" below.
  - **Historial del año: built.** The history log extract for the fiscal, the
    president and the board's records (App Plan, Module 4, "Yearly
    extract"). On **Historial**, **Imprimir o guardar un año** opens it:
    choose the year (it starts on the last one that is over, or this one
    while there is no other), then **Imprimir** or **Guardar para Excel**, as
    on Lista del censo. It holds that calendar year in Honduras time, oldest
    entry first; the year in progress says it is not over. Each entry has its
    date and time, who made it and their role, what happened and the reason.
    **What "Ver detalle" shows is left out** (owner decision of 25 November
    2026): the values before and after include ID numbers and phones, and
    the file can be sent on to anyone. The server does not even read them
    for the extract. It takes the next document number and writes nothing to
    Historial. It needs "Ver el historial" and "Imprimir y exportar el
    historial". See "Trying el historial del año" below.
  - **Reportes: built.** One list of every report the app makes, each with a
    line saying what it is for: Lista del censo, Estado de cuenta de una
    familia, Estado financiero del mes, Quién debe and Historial del año. A
    tap opens the screen that makes it, whose way back reads "‹ Reportes".
    Nothing is made, numbered or logged on Reportes itself. Each report shows
    only to someone who holds every permission its screen needs, and the
    server checks them again; the **Reportes** button on Inicio shows when at
    least one does (owner, 26 November 2026). The frozen yearly census
    snapshot is not on it until it is built. See "Trying Reportes" below.
  - **Set aside for now** (owner, 25 November 2026): guest invitations and
    the print layout every printout shares. They may be taken up again later.
    Each printout already shows who made it and its document number, and all
    but the digital receipt also show when it was made.
  - **Not built: the frozen yearly census snapshot.** It waits for the board
    to answer four questions about it (see "Still open for the board" in the
    [app plan](docs/app-plan.md)).
- **Phase 4 (Handover): set aside for now** (owner, 25 November 2026), who is
  fully involved in the project. The restore tried before launch stays in
  the plan, under Backups and Phase 0.
- **Next: a first version for real use.** It records expenses and will be at
  a subdomain of basculacentral.com (owner, 25 November 2026). The real app is
  not set up on a droplet yet. Before real expenses are entered, receipt
  photos must be backed up: today the nightly backup copies the database file
  only.
- **Database: SQLite** (decided 29 October 2026), one file like Lindero's and
  Báscula Central's, so the droplet needs no database server. The rules that
  PostgreSQL's two logins enforced are now triggers in the file itself (see
  "The database" below). If the apps outgrow it,
  [docs/postgres-readiness.md](docs/postgres-readiness.md) maps the move
  back; a trial copy of the data into PostgreSQL passed every check.
- **Test copy: running** at <https://prueba-agua.basculacentral.com> since
  1 November 2026, with made-up data only. GitHub puts every pull request on
  it and shows the version on a "Copia de prueba" strip. The steps for testing
  each change and starting each phase are in
  [docs/test-copy.md](docs/test-copy.md).

See the phase table at the end of the app plan.

Phases 1 to 3 are built and tested on a computer before anything changes on
the droplet. The parts of Phase 0 that need the droplet (the subdomain, the
data-separation check, backups to the storage bucket, a restore on a test
server) wait for that one deployment. The test copy is the one exception
(App Plan, 29 October 2026): made-up data, kept apart from the real app.

