---
status: accepted
date: 2026-12-03
accepted: 2026-12-06
---
# ADR-012 Users, roles and permissions

## Context
The MVP has two roles, Cashier and Manager, with PIN login ([[MVP Scope]] l.23). Several accepted rules already depend on "who may do what" and "who did it":
- discounts "with a permission" ([[MVP Scope]] l.14);
- manual weight "needs the manager role and is written to the audit log" ([[ADR-008 Hardware abstraction]] §3);
- restore "is a manager action" ([[ADR-009 Local database and backup]] §4);
- voids "audited when they happen" ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1);
- a "full audit log of sensitive actions". This is **our own design rule**, listed in [[Legal & Fiscal Compliance]] l.76 as an ungraded design consequence, not a legal requirement.

The **behaviour** (roles, the role × action matrix, override rules, lockout numbers, recovery-code requirements) is decided in the [[Users & Roles]] spec (USER-001 to USER-054). This ADR decides the **mechanism**: where users live, how a permission is checked, how PINs are stored, how an override is recorded, and the audit-log format.

Two review findings land here:
- **Team review #51:** frequent manager prompts are friction when the owner is the cashier.
- **Team review R1:** a restore can't authenticate anyone if the Manager PIN lives only in the corrupt database.

## Options considered

### Where permissions are enforced
1. **In the screens only** (hide buttons, show the prompt): a UI bug or a second screen bypasses the rule. Rejected (USER-007).
2. **Ad-hoc checks in each use case:** works, but the rules end up scattered, and nothing proves every protected path checks. Rejected.
3. **One `PermissionService` in Pos.Domain, which issues an `Authorization` value that the protected use cases require.** *(chosen)* A protected call without an `Authorization` doesn't compile, and code outside Pos.Domain can't create one. One table of rules is tested row by row.

### Where the role × action matrix lives
1. **In the database** (Role and RolePermission tables, editable per shop): flexible, but it needs an editing screen, migrations of the defaults, and tests per configuration. No shop has asked for it (n = 0).
2. **In code, as one static table in Pos.Domain**, copied from the spec and tested row by row. *(chosen)* Two fixed roles are what the MVP needs. See compromise C1.

### PIN storage
1. **Plain text or reversible encryption:** anyone opening the DB or a backup on a USB stick reads every PIN. Rejected.
2. **ASP.NET Core Identity's `PasswordHasher`:** a proven format, but it pulls `Microsoft.Extensions.Identity.Core` into Pos.Domain, which references nothing ([[ADR-007 Solution structure]]). Rejected.
3. **PBKDF2 from the base class library** (`Rfc2898DeriveBytes.Pbkdf2`), with the parameters stored next to the hash. *(chosen)* One call, no package.

### Lockout state
1. **In memory:** restarting the app clears it, so it doesn't stop guessing. Rejected.
2. **Columns on `User`:** `User` rows will sync in the multi-store phase ([[ADR-005 Data ownership and sync]] l.14), but a lockout is about guessing at **this** till and must never sync.
3. **A small till-owned table `PinLockout`** (one row per user). *(chosen)* Lockout is per-till state, never synced, so it gets its own table. It also survives a restart.

## Decision

### 1. Users and roles
- **`User` table** in the till database: display name, role, PIN hash, `MustChangePin`, active flag. Users are **deactivated, never deleted**, because tickets and audit entries reference them (USER-005).
- **Role is a column with two values, `Cashier` and `Manager`.** There is no role table.
- **Owner of the data:** the till in the single-shop MVP; the server in the multi-store phase ([[ADR-005 Data ownership and sync]] l.14 and l.22).
- **First run** creates the first Manager before anything else (USER-002). At least one active Manager always exists (USER-006).

### 2. Permissions: named actions, one service, one `Authorization`
- **`PermissionAction`** is an enum in Pos.Domain. It has the 22 actions of the spec:
  - checkout: `Sale`, `RemoveLine`, `AbandonTicket`, `LineDiscount`, `TicketDiscount`, `Refund`, `ManualWeight`, `Reprint`;
  - register: `OpenSession`, `CashInOut`, `XReport`, `ZReport`, `OpenDrawer`;
  - stock: `StockView`, `GoodsReceipt`, `StockAdjustment`;
  - back office: `ProductEdit`, `ZReportHistory`, `AuditLogView`, `UserManagement`, `BackupRestore`, `Settings`.
- **The matrix** is one static table in Pos.Domain, `RolePermissions`. It maps a role and an action to `Yes`, `Override` or `No`, copied from [[Users & Roles]].
  - **An action missing from the table is `No` for a Cashier** (Manager only), as the spec says.
  - Each row has a test named after its USER requirement.
- **Two scopes stated here so the names don't mislead:**
  - **`RemoveLine`** covers removing a line **and lowering a line's quantity** before payment. Lowering a quantity is a void in effect, so it's audited the same way. Raising a quantity is part of `Sale`. `RemoveLine` and `AbandonTicket` are `Yes` for a Cashier: **no PIN**, audited when they happen (product owner, 2026-12-03).
  - **`ProductEdit`** (renamed from `ProductPriceEdit`, product owner, 2026-12-03) covers **everything in the catalogue**:
    - creating, editing and deactivating a product;
    - its barcodes, price, VAT code and unit/weight mode;
    - its minimum stock and quick-key position.
  - *Note 2026-12-07 ([[ADR-013 Shop fiscal settings]] accepted, its follow-up 8; §5):* **`Settings`** (Manager only) covers the store settings, **dated VAT rate entries**, the **receipt details** and the **tax regime** (each a new `StoreFiscalProfile` or `VatRate` row, audited in the same transaction), the till device settings including the printer profile, and the backup settings. It matches the [[Users & Roles]] Permission matrix, `Settings` row ("Store, VAT, receipt, device and backup settings"). No new action.
- **`PermissionService`** (Pos.Domain) is the only place that reads the matrix and the only issuer of an `Authorization`:
  ```csharp
  AuthorizeResult Authorize(UserRef actor, PermissionAction action);
      // Authorized(Authorization) | NeedsApproval | NotOffered
  AuthorizeResult Approve(UserRef actor, PermissionAction action, Guid approverId, string pin);
      // Authorized(Authorization) | WrongPin | LockedOut | NotAllowed
  bool Reauthenticate(Guid userId, string pin);   // USER-028, same PIN check and lockout
  ```
- **`Authorization`** is a non-nullable value with an `internal` constructor, so code outside Pos.Domain can't create one. It holds:
  - `Id` (GUID v7);
  - `Action`;
  - `ActorId`: the user who does the action;
  - `ApproverId?`: the Manager who approved an override, null when the actor's role allows the action;
  - `AtUtc`.

  `PermissionService` issues it in both cases: **allowed** (no prompt, USER-020, Team review #51) and **approved** (override prompt).
- **Every use case for a matrix action other than `Sale` requires an `Authorization`** for that action, e.g. `Cart.ApplyLineDiscount(lineId, amount, Authorization)`, `Cart.RemoveLine(lineId, newQuantity, Authorization)`, `RefundBuilder.Build(selectedLines, Authorization)`, `RecordCashMovement(..., Authorization)`.
  - It refuses an `Authorization` for another action.
  - **The cart stores each `Authorization` with the change it allowed, and refuses an `Id` it has already consumed: one authorization, one change** (USER-022).
  - Requiring one even when the role allows the action without a prompt (voids today) keeps the matrix the only place that decides: changing a cell later changes no use case.
  - `Sale` is `Yes` for every role and needs none; the paying user is passed as a `UserRef`.
- **`TicketFinalisation` checks, never re-derives.** It verifies that every protected change in the cart carries an `Authorization` for the matching action, and takes the approvers from them. It never asks `PermissionService` again about those changes, and never judges them by the user logged in at payment (a Manager who switched out after approving doesn't invalidate the approval).
- **Within Pos.Domain**, `internal` doesn't stop other domain code from constructing an `Authorization`; `PermissionService` is the only constructor call by convention, checked in code review. The guard that matters is against the screens (USER-007), and that one is the compiler's.
- **The acting user is an explicit input** to every use case (in the `Authorization`, or as `UserRef` for `Sale`). There is no ambient "current user" in Pos.Domain. The logged-in user lives in the host or UI layer, which passes it in.

### 3. Manager override at checkout
- When `Authorize` returns `NeedsApproval`, the screen shows the override prompt. A Manager picks their name (skipped if there is only one) and types their PIN (USER-021). `Approve` returns the `Authorization`, with the Cashier as actor and the Manager as approver.
- **A wrong PIN in the prompt counts toward that Manager's lockout** (USER-024).
- **Recording an override:**
  - **one audit entry when it happens**, with the actor and the approver (USER-025), targeting the cart Id (§6);
  - **and the approver on the fiscal row** when the row is written: `ApprovedById` on the ticket or ticket line, taken by `TicketFinalisation` from the stored `Authorization` (§7).
- **Manual weight: Sprint 1 implements the accepted rule** ([[ADR-008 Hardware abstraction]] §3): `ManualWeight` is `Override` for a Cashier, `Yes` for a Manager (product owner, 2026-12-03).
  - The session allowance (option (b) of the D1 review, USER-027) is **not chosen**.
  - **Open, decide by the Sprint 4 kickoff:** keep (a), take option (c) (Cashiers always type a weight without a Manager, each weight audited), or add a "no checkout scale" till setting. Each would change `RolePermissions` or one branch of `Authorize`, not the cart or finalisation.

### 4. PIN hashing and login
- **Login = choose your name, then type your PIN** (USER-010). PINs need not be unique, so setting a PIN never reveals someone else's.
- **Hash:** PBKDF2-HMAC-SHA512 via `Rfc2898DeriveBytes.Pbkdf2`.
  - Salt: 16 random bytes per user. Output: 32 bytes.
  - Comparison: `CryptographicOperations.FixedTimeEquals`.
  - Stored as one string: `pbkdf2-sha512$<iterations>$<salt b64>$<hash b64>`.
- **Iterations: start at 100 000**, the default of ASP.NET Core Identity's `PasswordHasher` for the same algorithm ([PasswordHasherOptions](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.identity.passwordhasheroptions)).
  - Sprint 8 measures one hash on the slowest target PC. The override prompt sits in the checkout queue, so the count is lowered if one check takes more than about 200 ms.
  - Because the count is stored with each hash, it can be raised later: the PIN is rehashed at the next successful login.
- **What the hash does and does not do:**
  - It keeps PINs out of plain sight in the DB and in backups.
  - It **does not** resist offline guessing. A 4–6 digit PIN has at most 10⁶ values (USER-011), and no iteration count changes that order of magnitude. OWASP's figures for passwords (210 000 for PBKDF2-HMAC-SHA512, [Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)) assume a far larger search space.
  - Against guessing at the till, the guard is the **lockout** (§5). Against someone holding the file, see compromise C2.
- `MustChangePin` is set when a Manager creates or resets a PIN, and cleared when the user sets their own (USER-013).
- **Logout is refused while a cart is open.** « Changer d'utilisateur » keeps the cart (USER-016, [[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1).

### 5. Lockout
- **`PinLockout` table** (till-owned, mutable, not fiscal, never synced), one row per user:
  - `FailedCount`;
  - `LockedUntilUtc`.
- **Every PIN check goes through `PermissionService`:** login, override prompt, re-authentication, changing your own PIN.
  - A wrong PIN increments the count.
  - The **5th wrong PIN in a row** locks that user for **5 minutes** (USER-015). The same write sets the count back to 0, so **when the lock ends the count starts again at 0**.
  - A correct PIN resets the count.
  - *Note 2026-12-07 (~~proposed~~ **accepted 2026-12-08 by the product owner**, relayed by the lead, with the C2 wording below; Login review, [[Login]] Q3 and spec gap S1):* **two more events end a lock and reset the count: a Manager's PIN reset of that user (USER-017), and a successful recovery ~~code~~ (USER-042).** Both write `FailedCount` = 0 and clear `LockedUntilUtc` in the transaction that stores the new PIN, and clear any in-memory lock (§6 note). Why: the lock protects the old PIN, and both events replace it.
    - *2026-12-08 (final recheck finding 1; the lead's contract C2):* **"a successful recovery" means the new PIN is stored.** The lock ends in that transaction, not when the code is accepted. A recovery abandoned before it (« Annuler », a power cut, at any step of the [[Login]] S17 order, the new code's steps included) leaves the lock as it was. Why: until the new PIN is stored, the old PIN is still the one the lock protects.
- **Each lockout writes an audit entry** (`LockedOut`):
  - actor = the user logged in at the time (null at the login screen, where nobody is);
  - target = the locked user (`TargetType = User`).
  - Other users are not affected.
- Time comes from `TimeProvider`, so tests control it.

### 6. Audit log
- **One append-only `AuditLog` table**, protected by the [[ADR-009 Local database and backup]] §3 triggers.
- **Format:**
  - `Id`, `TillId`;
  - `Seq`: gap-free per till, assigned in the write transaction; used for ordering and to reveal a missing row;
  - `AtUtc`, `SessionId?`, `Action`;
  - `ActorUserId?`, `ApprovedById?`;
  - `TargetType?`, `TargetId?`;
  - `Details`: JSON. Amounts in millimes and quantities in grams or units. Edits record the old and new values. Details are never read to compute totals.
  - Field list in the [[Data Model]].
- **`ActorUserId` is null** only when nobody is logged in: a lockout at the login screen, or a restore authorised by the recovery code.
- **`Action`** is a `PermissionAction` name or a system event:
  - `Login`, `Logout`, `UserSwitched`, `LockedOut`;
  - `RecoveryCodeUsed`, `BackupRestored`.
- **What is written** follows USER-050:
  - every matrix action marked "audited: yes";
  - every approved override;
  - login, logout and user switch, each lockout, each recovery-code use;
  - user and settings changes.
  - Actions marked "record" (e.g. `Sale`, `OpenSession`) get no separate entry unless an override was used. The record already holds the user.
- **When it is written: when the action happens, never later.**
  - **Checkout actions on the cart** (`RemoveLine`, `AbandonTicket`, `LineDiscount`, `TicketDiscount`, `ManualWeight`, and any override approval at checkout): written at once, in their own short transaction, with **`TargetType = Ticket`, `TargetId` = the cart Id** (= the future Ticket Id). If the cart is never paid, the entries still stand and point to a ticket that doesn't exist, which is the truth.
  - **A refund approved by override:** written at approval, targeting the refund ticket Id, which the `RefundBuilder` creates up front ([[Refund]]).
  - **Actions that write their own record outside the cart** (a cash movement by override, a stock adjustment, a product, user or settings change): in the same transaction as the record.
  - **Actions with no record** (`Reprint`, `XReport`, `OpenDrawer`, `Login`…): on their own.
  - **`TicketFinalisation` writes no audit entries.** The ticket rows carry `ApprovedById`; the entries were written earlier.
  - In every case: **no entry, no action** (USER-052). The use case validates the change, commits the entry, then applies the change in memory. If the write fails, the change is refused and the cart is as before.
  - *Note 2026-12-07 (proposed; Login V1.1 review, [[Login]] "Audit entries" and spec gap S10. It changes accepted audit text, so treat it like a business note: overnight wait and the reviewer before acceptance):* **the lockout write, and the one exception to "no entry, no action".**
    - **One transaction:** the 5th wrong PIN writes the `PinLockout` row (`LockedUntilUtc`, `FailedCount` = 0, §5) and its `LockedOut` entry together. So there is never a stored lock without its entry, or an entry without its lock.
    - **If that transaction fails, the lock still applies, in memory:** `PermissionService` keeps the locked user and the end time and refuses that user's PIN until then (5 minutes, USER-015). The entry goes to the log file and to the deferred audit entries ([[ADR-009 Local database and backup]] §3, note 2026-12-07), so it reaches the audit log at the next start that can write.
    - **The same for a wrong PIN whose count can't be written:** that user is locked in memory at once, and that lock also defers a `LockedOut` entry (log file and deferred entries, as above). Why: a till that can't store the count can't count; treating the failed write as "one more wrong try, not stored" would let guessing go on without end.
    - **And for a right PIN whose `Login` entry can't be written** (round 3, Login review N1): no login, and the user is locked in memory the same way. Why: otherwise a right PIN would end on `Login.AuditFailed` and a wrong one on a lock, so the screen would tell a guesser which PIN was right. While writes fail, both end the same way; `Login.AuditFailed` must not reveal that the PIN was right (designer, through the lead).
    - *2026-12-08 (final recheck finding 3; the lead's contract C1):* **the same at all four PIN checks of §5** (login, override prompt, re-authentication, change my PIN). A right PIN whose resulting write can't be stored (the `Login` entry, the override's audit entry, the re-authenticated action's entry or the count reset, the new PIN with its entry) ends **exactly like a wrong PIN whose count can't be stored**: the same screen text and the same in-memory lock of that user. Why: each of the four is a place to type a guess, so a difference at any one of them tells a guesser which PIN was right.
      - *2026-12-08 (reviewer's recheck, major 1):* **every PIN check writes `PinLockout` before its result shows: `FailedCount` = 0 on a right PIN, even when it is already 0** (and the incremented count, or the lock, on a wrong one). Why: at re-authentication (opening « Utilisateurs » writes no audit entry) and at change my PIN (the current PIN is checked before anything is saved), the count reset is the only write a right PIN makes. Skipped when the count is already 0, a right PIN would write nothing and pass while a wrong one fails to store its count and locks, which is the difference C1 removes. So this write is never skipped, and its failure ends like a wrong PIN whose count can't be stored.
    - **Why an exception, and why it can't be shown not to arise.** The rule above refuses an action whose entry can't be written. Here the action protects: refusing the lock because its entry failed reopens PIN guessing, which is what the lockout exists to stop. And the case does arise: the startup probe ([[ADR-009 Local database and backup]] §2, note 2026-12-07) proves the till can write at start (the audit insert, and free space of ~~one database size~~ two database sizes *(2026-12-08, ADR-009 §2 note)* plus a margin), not for the rest of the day (a disk that fills, an I/O error).
    - **Why memory is enough, with one compromise.** The in-memory lock holds for the life of the process. A restart clears it, and the next start runs the probe: a till that still can't write (a full disk, a read-only folder, a database fault) stops at Startup failure, before any login screen; a till that can write again stores the next wrong tries normally. **Compromise (C6):** a disk that fills, or an I/O fault, **after** startup, while the probe still passes at each restart (free space just above the threshold, filled again by the day's writes; an intermittent fault), gives **one guess per user per restart**. A restart takes seconds and a PIN has up to 10⁶ values (USER-011), so it is slow guessing, not none. Real fix in the Compromises table.
      - *2026-12-08 (final recheck finding 8):* **the restart is a single tap:** « Redémarrer Millime » on `Login.AuditFailed` restarts the app in place (host restart, proposed for Sprint 2), so each guess costs one tap and the start time, not a trip to the PC.
      - **Residual risk 1: the audit log fails but `PinLockout` doesn't.** A wrong PIN then stores its count and shows the normal wrong-PIN text, while a right PIN, whose entry fails, ends on the lock. The right/wrong difference this note removes comes back. It needs a fault that hits `AuditLog` writes and not `PinLockout` writes after a probe that passed (a trigger or schema fault appearing mid-day is the plausible one; a full disk hits both).
      - **Residual risk 2: on a truly full disk, the deferred `LockedOut` entry has nowhere to go.** The log file and `pending-audit.json` need disk space too, so the lock event is recorded nowhere; it lives only in memory and is lost at the restart.
      - Both real fixes are in C6.
    - **So the rule reads:** no entry, no action, **except a lockout**, which applies even if its entry can't be written. The deferred entries of ADR-009 (an automatic restore, written once the database is migrated) are not a second exception: like §8's restore records (§8, "Records"), they record, as soon as the database can take it, an event that happened while it couldn't; the log file has it at once.
    - Tests: `USER015_Lockout_and_its_entry_commit_together`, `USER015_Lockout_applies_in_memory_when_its_write_fails`, `USER015_Unstored_wrong_pin_locks_in_memory` (and its `LockedOut` entry is deferred), `USER015_Unstored_right_pin_ends_like_a_wrong_one`, `USER024_Unstored_right_override_pin_ends_like_a_wrong_one` (2026-12-08, C1), `USER028_Unstored_right_reauth_pin_ends_like_a_wrong_one`, `USER014_Unstored_right_current_pin_ends_like_a_wrong_one` (2026-12-08, recheck major 1: the count already 0, the `PinLockout` write fails, the screen and the lock are those of a wrong PIN); for the §5 note, `USER017_Pin_reset_ends_lock_and_resets_count`, `USER042_Recovery_code_ends_lock_and_resets_count`, `USER042_Abandoned_recovery_keeps_lock` (2026-12-08, C2: the code accepted, the new PIN not stored; the lock and the count are unchanged).
    - **In step with ADR-009's proposed notes:** the system events also include `AppendOnlyRepaired` and `IntegrityNoticeAcknowledged`, and `ActorUserId` is also null for an automatic restore or trigger repair at startup (l.142–145 above; the [[Data Model]] already lists them). Applied to that text when both notes are accepted.
- **Who writes it:** use-case classes in Pos.Domain (e.g. the checkout use case, which holds the cart) call the `IAuditLog` port. The `Cart` itself stays pure: no port, no IO ([[Sale finalisation]]).
- **Retention:** never purged. Fiscal retention is believed to be 10 years (Team review #29).

### 7. The user on every fiscal record
- Every fiscal record stores **the user who did it**, and **the approving Manager where an override can apply**:

  | Record | User | Approver |
  |---|---|---|
  | Ticket | `CashierId`: the user logged in **at payment** (USER-016) | `ApprovedById` (ticket discount or refund) |
  | TicketLine | from its ticket | `ApprovedById` (line discount or manual weight) |
  | SessionOpened | `OpenedById` | none: `OpenSession` is `Yes` for every role |
  | ZReport | `ClosedById` | none: `ZReport` is `Yes` for every role. Added only if the Sprint 6 decision on a cashier closing the Z makes it `Override` |
  | CashMovement | `UserId` | `ApprovedById` (`CashInOut` is `Override` for a Cashier) |
  | StockMovement | `UserId` | none: adjustments and receipts are Manager only; sale and refund movements follow their ticket |
  | GoodsReceipt | `UserId` | none |
  | AuditLog | `ActorUserId?` | `ApprovedById?` |

- **Child rows** (VAT lines, payments, Z lines) inherit the user from their parent.
- A line with two overrides by two different Managers (a discount and a manual weight) keeps one `ApprovedById`. Both approvals are in the audit log, which is the full record.

### 8. Recovery code: **open question**, settled with the restore flow in Sprint 8
**The question:** the database holds the PINs. When it fails its startup check, or when the only Manager forgets their PIN, nobody can authenticate. The spec requires a recovery code (USER-040 to USER-047). **Where it is stored and how it is checked is not decided here.** It is decided with the restore design (Sprint 8, [[Sprint Plan]] l.34).

**Constraint decided now:**
- The recovery secret must live, or be checkable, **outside the database**.
- Nothing in §1–§7 may prevent that. It doesn't: PINs stay in the DB, and the restore path won't depend on them.

**Recommendation:** a recovery code checked against a hash in `till.json`.
- **The code:** about **12 characters** from a 32-symbol alphabet without look-alikes (no 0/O, 1/I), shown as 3 groups of 4. That's about 60 bits.
  - A longer code buys nothing: anyone who can read `till.json` can also replace the hash with one of their own (C3). The code only has to resist guessing at the screen and casual offline guessing, and 60 bits behind PBKDF2 does both.
- **Storage:** hashed like a PIN (§4), in `till.json`, next to the TillId (Team review #8).
  - The plain code is shown once, printed if a printer exists, and typed back before setup ends (USER-040).
- **It does only two things** (USER-045):
  - authorise a restore when the DB fails its check (USER-041);
  - reset a Manager PIN (USER-042). This is the case no backup can cover: the **only Manager forgets their PIN**, and the DB is healthy.
- ~~**After each use,** a new code replaces it and is printed (USER-043).~~ *2026-12-08 (final recheck finding 10; was inexact when the flow is abandoned):* **after each use, a new code is shown and printed (USER-043), and replaces the old one only once it is typed back** (the hash swapped in `till.json` in one write: temp file, then rename). A flow abandoned before that leaves the old code valid; abandoned after it, the new code is valid and nothing else changed (the PIN and any lock stay as they were, §5 note).
- *2026-12-08 (finding 10):* **input for Sprint 8: the S17 order** ([[Login]] l.98–104), which fixes the steps of a recovery-code use: code accepted, new code shown and printed, typed back, hash swapped, new PIN stored.
- **Wrong tries:** the 5-try delay of USER-046 is kept in memory. At about 60 bits, guessing at the screen is hopeless, so a restart clearing the delay costs nothing.
- **Records:** each use goes to the rolling log file, which works without the DB. After a restore, the restore routine also writes `RecoveryCodeUsed` and `BackupRestored` entries into the restored database (USER-047).

**Open point, designed with restore in Sprint 8: restore onto a new PC** (disk failure, stolen PC). `till.json` is gone with the old disk, and so is the recovery-code hash.
- First-run setup should offer « Restaurer une sauvegarde » next to a fresh setup.
- The TillId and the store and till codes come **from the backup** (its `Store` and `Till` rows), and a new `till.json` is written from them. The startup check that refuses a DB whose TillId differs from `till.json` ([[Data Model]], Till) doesn't apply here, because `till.json` is created from the DB.
- To decide: how that restore authenticates (likely a Manager PIN from the backup, which passed its integrity check), and that a new recovery code is issued at the end.
- The restore guard against reissued ticket numbers ([[ADR-011 Ticket lifecycle numbering refunds and data folder]], known gap) applies here too.

**Alternatives for the same decision:**
- **Authenticate against a Manager PIN read from the newest backup that passes its check:** no new secret, but it doesn't cover a forgotten PIN (USER-042), and a PIN changed after that backup won't work.
- **Allow a restore without authentication when the DB is unreadable:** rejected, but the reason is narrower than it looks. Nothing is lost: ADR-009 §4 (l.42) sets the current file aside before restoring, so a restore hides nothing. The real costs are that anyone at the till could switch the live database to an older one, which reissues printed ticket numbers (ADR-011, known gap), and that a code is needed anyway for the forgotten-PIN case, so requiring it for a restore adds nothing to build.
- **A vendor-issued unlock code signed with the license key:** strong, but the licensing design doesn't exist yet, and a shop in trouble at night can't reach the vendor.

## Consequences
- ✅ One table of rules, tested row by row. A protected use case can't be called without an `Authorization`, and only Pos.Domain can create one, so a screen bug can't skip a check.
- ✅ A Manager at the till is never prompted (#51). Case (a) of the spec, the owner alone, costs nothing.
- ✅ Who did what, and who approved it, is on the fiscal record and in an append-only, gap-checked audit log written when the action happens.
- ✅ The restore path is not locked out by its own design: the recovery secret has to live outside the DB (§8).
- ⚠️ The matrix is code. Changing a cell is a release, not a setting (C1).
- ⚠️ Every protected operation takes an `Authorization`, even when the role allows it without a prompt. That costs one `Authorize` call per action; it's the price of the compile-time guard.
- ⚠️ Audit entries for a cart that is never paid point to a ticket Id that doesn't exist. Reports that join audit entries to tickets must use a left join.

## Compromises (each with its real fix)
| # | Compromise | Why accepted now | Real fix → Feature Backlog (lead to add) | Trigger |
|---|---|---|---|---|
| C1 | **Fixed role matrix in code:** no per-shop permissions, no third role, no discount limit | n = 0 for any shop needing it; spec open questions 1 and 3 recommend no | **"Per-shop permission settings"**: a RolePermission table seeded from today's matrix, and a Manager screen to edit it | A pilot or interview shop needs a different cell, a third role, or a cashier discount limit |
| C2 | **PIN hashes can be guessed offline** by anyone holding the DB file or a backup on a USB stick (10⁶ values at most) | Short PINs are what a till needs; the hash still hides them from casual reading | Extend the existing backlog item **"Encryption at rest"** ([[ADR-009 Local database and backup]]) to **backup copies** as well as the live DB | Unchanged (customer data), **or** backups are carried out of the shop on USB sticks (pilot setup) |
| C3 | **`till.json` and the DB can be edited by anyone with the Windows account** (e.g. replacing the recovery-code hash) | Same boundary as ADR-009's "no tamper evidence"; the till protects against misuse through its screens, not against file access | Extend the existing backlog item **"Tamper evidence"** to cover `till.json` (signed or chained with the fiscal records) | Unchanged (accountant confirms an inalterability requirement, or the NACEF phase) |
| C4 | **An `Authorization` is bound to an action, not to its exact parameters** (amount, line) or to its cart; the cart only refuses an Id it has already consumed | Prompt and call follow each other in one screen of our own code | **"Bind authorizations to their parameters"**: the `Authorization` carries a digest of the action's arguments and the cart Id, checked by the use case | A second client calls the domain (central back office web app), or a review finds a screen reusing an `Authorization` |
| C5 | **Users are till-owned in the MVP.** In the multi-store phase they become server-owned (ADR-005), so a PIN change at the till would write a server-owned row | No server in the MVP | **"PIN changes in multi-store"**: the till sends PIN changes and resets to the server as till-originated records | The sync phase starts |
| C6 | *2026-12-07, proposed (§6 note).* **While the database can't take writes after startup, the lockout lives in memory**, so each restart gives one guess per user, as long as the startup probe still passes; « Redémarrer Millime » makes each restart one tap. *2026-12-08, residual risks (§6 note):* (1) an `AuditLog` write failure without a `PinLockout` one brings back the right/wrong difference; (2) on a truly full disk the deferred `LockedOut` entry reaches neither the log file nor `pending-audit.json` | The probe stops a till that can't write at start (ADR-009 §2 note); the remaining window needs a disk that fills or faults after startup, and a restart per guess | **"Lockout state that survives a full disk"**: a small file next to `till.json`, created at setup at its full size and overwritten in place (no new disk blocks needed), holding the in-memory locks; read at startup. *2026-12-08:* the same file also holds the deferred `LockedOut` entries, so a full disk loses neither the lock nor its record (residual risk 2). **And "One answer to every PIN while the audit log fails"** (residual risk 1): after any failed audit write, every PIN check at that till ends on the in-memory lock text until the next restart, whatever `PinLockout` can store | A pilot or support report of a full disk or write fault at the till, or a security review that asks for it |

## Conflicts and notes on other notes
- **[[ADR-008 Hardware abstraction]] §3** (accepted): "manager role" for manual weight is what Sprint 1 implements (§3). No note needed unless the Sprint 4 choice moves away from (a).
- **[[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1** (accepted 2026-12-06): reworded on 2026-12-03 to "at most one open session per till". No conflict left.
- **[[Legal & Fiscal Compliance]] l.77** still proposes a no-op `IFiscalRecorder`. [[ADR-007 Solution structure]] now carries a dated note replacing it: `TicketFinalisation` is the only writer of ticket rows, and Z close is the second fiscal seam (Team review #13). Updating l.77 is the compliance-researcher's job.
- **[[Users & Roles]]:** the product-analyst aligns the spec with this ADR (the `ProductEdit` rename, audit when the action happens, manual weight (a) for Sprint 1).

## Status
**accepted 2026-12-06** by the product owner, after the overnight re-read and the D1 review. §8 (recovery code) stays open until Sprint 8; its constraint (checkable outside the database) is accepted.

History: proposed 2026-12-03; revised the same day after the D1 review.

*Pending, 2026-12-07:* the §5 note (what ends a lock early), the §6 note (lockout write, revised in round 3) and compromise C6, all of 2026-12-07, are **proposed**. The accepted text above them is unchanged.

*2026-12-08:* **the §5 note is accepted by the product owner** (relayed by the lead), with C2: the lock ends when the new PIN is stored. **Still proposed:** the §6 note and compromise C6, revised today after the reviewer's final recheck (C1: all four PIN checks end alike; the single-tap restart and two residual risks in C6), decision 2026-12-09 at the earliest. §8 stays open until Sprint 8; its 2026-12-08 lines correct "after each use" (finding 10) and name the S17 order as input.
