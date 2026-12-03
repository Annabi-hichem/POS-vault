---
status: proposed
date: 2026-12-03
---
# ADR-012 Users, roles and permissions

## Context
The MVP has two roles, Cashier and Manager, with PIN login ([[MVP Scope]] l.23). Several accepted rules already depend on "who may do what" and "who did it":
- discounts "with a permission" ([[MVP Scope]] l.14);
- manual weight "needs the manager role and is written to the audit log" ([[ADR-008 Hardware abstraction]] §3);
- restore "is a manager action" ([[ADR-009 Local database and backup]] §4);
- voids "audited when they happen" ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1);
- a "full audit log of sensitive actions" ([[Legal & Fiscal Compliance]] l.76).

The **behaviour** (roles, the role × action matrix, override rules, lockout numbers, recovery-code requirements) is decided in the [[Users & Roles]] spec v0.1 (USER-001 to USER-054). This ADR decides the **mechanism**: where users live, how a permission is checked, how PINs are stored, how an override is recorded, and the audit-log format.

Two review findings land here:
- **Team review #51:** frequent manager prompts are friction when the owner is the cashier.
- **Team review R1:** a restore can't authenticate anyone if the Manager PIN lives only in the corrupt database.

## Options considered

### Where permissions are enforced
1. **In the screens only** (hide buttons, show the prompt): a UI bug or a second screen bypasses the rule. Rejected (USER-007).
2. **Ad-hoc checks in each use case:** works, but the rules end up scattered, and nothing proves every protected path checks. Rejected.
3. **One `PermissionService` in Pos.Domain, plus an `Approval` value that only it can create, required by the protected use cases.** *(chosen)* The compiler makes a protected call without an approval impossible; one table of rules is tested row by row.

### Where the role × action matrix lives
1. **In the database** (Role and RolePermission tables, editable per shop): flexible, but it needs an editing screen, migrations of the defaults, and tests per configuration. No shop has asked for it (n = 0).
2. **In code, as one static table in Pos.Domain**, copied from the spec and tested row by row. *(chosen)* Two fixed roles are what the MVP needs. See compromise C1.

### PIN storage
1. **Plain text or reversible encryption:** anyone opening the DB or a backup on a USB stick reads every PIN. Rejected.
2. **ASP.NET Core Identity's `PasswordHasher`:** a proven format, but it pulls `Microsoft.Extensions.Identity.Core` into Pos.Domain, which references nothing ([[ADR-007 Solution structure]]). Rejected.
3. **PBKDF2 from the base class library** (`Rfc2898DeriveBytes.Pbkdf2`), with the parameters stored next to the hash. *(chosen)* One call, no package.

### Lockout state
1. **In memory:** restarting the app clears it, so it doesn't stop guessing. Rejected.
2. **Columns on `User`:** works today, but `User` becomes server-owned in the multi-store phase ([[ADR-005 Data ownership and sync]] l.14), and a till couldn't write a server-owned row.
3. **A small till-owned table `PinLockout`** (one row per user). *(chosen)* Survives a restart, and stays the till's data when users come from a server.

## Decision

### 1. Users and roles
- **`User` table** in the till database: display name, role, PIN hash, `MustChangePin`, active flag. Users are **deactivated, never deleted**, because tickets and audit entries reference them (USER-005).
- **Role is a column with two values, `Cashier` and `Manager`.** There is no role table.
- **Owner of the data:** the till in the single-shop MVP; the server in the multi-store phase ([[ADR-005 Data ownership and sync]] l.14 and l.22).
- **First run** creates the first Manager before anything else (USER-002). At least one active Manager always exists (USER-006).

### 2. Permissions: named actions, one service
- **`PermissionAction`** is an enum in Pos.Domain. It has the 22 actions of the spec:
  - checkout: `Sale`, `RemoveLine`, `AbandonTicket`, `LineDiscount`, `TicketDiscount`, `Refund`, `ManualWeight`, `Reprint`;
  - register: `OpenSession`, `CashInOut`, `XReport`, `ZReport`, `OpenDrawer`;
  - stock: `StockView`, `GoodsReceipt`, `StockAdjustment`;
  - back office: `ProductPriceEdit`, `ZReportHistory`, `AuditLogView`, `UserManagement`, `BackupRestore`, `Settings`.
- **The matrix** is one static table in Pos.Domain, `RolePermissions`. It maps a role and an action to `Yes`, `Override` or `No`, copied from [[Users & Roles]].
  - **An action missing from the table is `No` for a Cashier** (Manager only), as the spec says.
  - Each row has a test named after its USER requirement.
- **Two scopes stated here so the names don't mislead:**
  - **`RemoveLine`** covers removing a line **and lowering a line's quantity** before payment. Lowering a quantity is a void in effect, so it's audited the same way. Raising a quantity is part of `Sale`.
  - **`ProductPriceEdit`** covers **everything in the catalogue**:
    - creating, editing and deactivating a product;
    - its barcodes, price, VAT code and unit/weight mode;
    - its minimum stock and quick-key position.
    - The name is narrower than the scope. See the decision request in the D1 report to rename it `ProductEdit` before any code exists.
- **`PermissionService`** (Pos.Domain) is the only place that reads the matrix:
  ```csharp
  PermissionCheck Check(UserRef actor, PermissionAction action);                    // Allowed | NeedsApproval | NotOffered
  ApprovalResult  Approve(PermissionAction action, Guid approverId, string pin);    // Approval | WrongPin | LockedOut | NotAllowed
  bool            Reauthenticate(Guid userId, string pin);                          // USER-028, same PIN check and lockout
  ```
- **`Approval`** is a value that **only `PermissionService` can create** (internal constructor). It holds:
  - the action;
  - the approver;
  - the time.

  Protected domain operations require one, for example `Cart.ApplyLineDiscount(line, amount, Approval?)` and `TicketFinalisation`.
  - The operation refuses an approval for another action, or one already used: **one approval, one action** (USER-022).
  - When the actor's role already allows the action, nothing is needed and nothing is prompted (USER-020, Team review #51).
- **The acting user is an explicit input** to every use case (`UserRef actor`). There is no ambient "current user" in Pos.Domain. The logged-in user lives in the host or UI layer, which passes it in.

### 3. Manager override at checkout
- When `Check` returns `NeedsApproval`, the screen shows the override prompt. A Manager picks their name (skipped if there is only one) and types their PIN (USER-021). `Approve` returns the `Approval`.
- **A wrong PIN in the prompt counts toward that Manager's lockout** (USER-024).
- **Recording an override:**
  - the **record** gets `ApprovedById` (ticket, ticket line, session, cash movement, stock movement; see §7);
  - **and one audit entry** is written with the actor and the approver (USER-025), in the same transaction as the record.
- **Cart-level approvals travel with the cart:** line or ticket discounts, and manual weight. They are written by `TicketFinalisation` in the payment transaction ([[Sale finalisation]]).
- **Manual weight**, compatible with both options of spec decision 1 (USER-027):
  - **(a) Current rule** ([[ADR-008 Hardware abstraction]] §3): `ManualWeight` is `Override` for a Cashier.
  - **(b) Session allowance:** a Manager turns on « saisie manuelle du poids » until the Z. Turning it on and off writes an audit entry (`ManualWeightAllowanceOn` / `Off`, with the session). `Check(cashier, ManualWeight)` returns `Allowed` while the latest of those entries in the **current session** is `On`. The allowance ends by itself at the Z, because the next session has no entry yet. Each typed weight is still audited with the cashier.
  - (b) adds **no table and no change to the cart or to finalisation**, only one branch in `Check`.
  - **If (b) is decided, ADR-008 §3 needs a dated note:** "manager role" becomes "manager role, or a manager's allowance for the session".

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

### 5. Lockout
- **`PinLockout` table** (till-owned, mutable, not fiscal), one row per user:
  - `FailedCount`;
  - `LockedUntilUtc`.
- **Every PIN check goes through `PermissionService`:** login, override prompt, re-authentication, changing your own PIN.
  - A wrong PIN increments the count.
  - The **5th wrong PIN in a row** locks that user for **5 minutes** (USER-015).
  - A correct PIN resets the count.
- **Each lockout writes an audit entry** (`LockedOut`). Other users are not affected.
- Time comes from `TimeProvider`, so tests control it.

### 6. Audit log
- **One append-only `AuditLog` table**, protected by the [[ADR-009 Local database and backup]] §3 triggers.
- **Format:**
  - `Id`, `TillId`;
  - `Seq`: gap-free per till, assigned in the write transaction; used for ordering and to reveal a missing row;
  - `AtUtc`, `SessionId?`, `Action`;
  - `ActorUserId`, `ApprovedById?`;
  - `TargetType?`, `TargetId?`;
  - `Details`: JSON. Amounts in millimes and quantities in grams or units. Edits record the old and new values. Details are never read to compute totals.
  - Field list in the [[Data Model]].
- **`Action`** is a `PermissionAction` name or a system event:
  - `Login`, `Logout`, `UserSwitched`, `LockedOut`;
  - `RecoveryCodeUsed`, `BackupRestored`;
  - `ManualWeightAllowanceOn` / `Off`.
- **What is written** follows USER-050:
  - every matrix action marked "audited: yes";
  - every approved override;
  - login, logout and user switch, each lockout, each recovery-code use;
  - user and settings changes.
  - Actions marked "record" (e.g. `Sale`, `OpenSession`) get no separate entry unless an override was used. The record already holds the user.
- **When it is written:**
  - **with the records it explains**, in the same transaction (discounts and manual weights with the ticket, an approved refund with the refund ticket, a stock adjustment with its movement);
  - **on its own** for actions that leave no other record (`RemoveLine`, `AbandonTicket`, `Reprint`, `XReport`, `OpenDrawer`, `Login`…).
  - In both cases: **no entry, no action** (USER-052). The entry is committed before the in-memory effect is applied; if the write fails, the action is refused.
- **Retention:** never purged. Fiscal retention is believed to be 10 years (Team review #29).

### 7. The user on every fiscal record
- Every fiscal record stores **the user who did it**, and **the approving Manager where an override applies**:

  | Record | User | Approver |
  |---|---|---|
  | Ticket | `CashierId`: the user logged in **at payment** (USER-016) | `ApprovedById` (ticket discount or refund) |
  | TicketLine | from its ticket | `ApprovedById` (line discount or manual weight) |
  | SessionOpened | `OpenedById` | `ApprovedById` |
  | ZReport | `ClosedById` | `ApprovedById` |
  | CashMovement | `UserId` | `ApprovedById` |
  | StockMovement | `UserId` | `ApprovedById` |
  | GoodsReceipt | `UserId` | none |
  | AuditLog | `ActorUserId` | `ApprovedById` |

- **Child rows** (VAT lines, payments, Z lines) inherit the user from their parent.
- A line with two overrides by two different Managers (a discount and a manual weight) keeps one `ApprovedById`. Both approvals are in the audit log, which is the full record.

### 8. Recovery code: **open question**, settled with the restore flow in Sprint 8
**The question:** the database holds the PINs. When it fails its startup check, or when the only Manager forgets their PIN, nobody can authenticate. The spec requires a recovery code (USER-040 to USER-047). **Where it is stored and how it is checked is not decided here.** It is decided with the restore design (Sprint 8, [[Sprint Plan]] l.34).

**Constraint decided now:**
- The recovery secret must live, or be checkable, **outside the database**.
- Nothing in §1–§7 may prevent that. It doesn't: PINs stay in the DB, and the restore path won't depend on them.

**Recommendation:** a recovery code checked against a hash in `till.json`.
- **The code:** 20 characters from a 32-symbol alphabet without look-alikes (no 0/O, 1/I), shown as 5 groups of 4. That's about 100 bits.
  - It must be that strong because the hash sits in a plain file anyone with the Windows account can read. A short code could be guessed offline.
- **Storage:** hashed like a PIN (§4), in `till.json`, next to the TillId (Team review #8).
  - The plain code is shown once, printed if a printer exists, and typed back before setup ends (USER-040).
- **It does only two things** (USER-045):
  - authorise a restore when the DB fails its check (USER-041);
  - reset a Manager PIN (USER-042).
- **After each use,** a new code replaces it and is printed (USER-043).
- **Wrong tries:** the 5-try delay of USER-046 is kept in memory. With about 100 bits, guessing at the screen is hopeless, so a restart clearing the delay costs nothing.
- **Records:** each use goes to the rolling log file, which works without the DB. After a restore, the restore routine also writes `RecoveryCodeUsed` and `BackupRestored` entries into the restored database (USER-047).

**Alternatives for the same decision:**
- **Authenticate against a Manager PIN read from the newest backup that passes its check:** no new secret, but it doesn't cover a forgotten PIN (USER-042), and a PIN changed after that backup won't work.
- **Allow a restore without authentication when the DB is unreadable:** rejected. Restoring an older backup hides recent sales and can reissue printed numbers (ADR-011, known gap).
- **A vendor-issued unlock code signed with the license key:** strong, but the licensing design doesn't exist yet, and a shop in trouble at night can't reach the vendor.

## Consequences
- ✅ One table of rules, tested row by row. A protected use case can't be called without an `Approval`, so a screen bug can't skip a check.
- ✅ A Manager at the till is never prompted (#51). Case (a) of the spec, the owner alone, costs nothing.
- ✅ Who did what, and who approved it, is on the fiscal record and in an append-only, gap-checked audit log.
- ✅ The spec's manual-weight options (a) and (b) both fit without a schema change.
- ✅ The restore path is not locked out by its own design: the recovery secret has to live outside the DB (§8).
- ⚠️ The matrix is code. Changing a cell is a release, not a setting (C1).
- ⚠️ Every protected domain operation takes an extra `Approval?` parameter. That's the price of the compile-time guard.

## Compromises (each with its real fix)
| # | Compromise | Why accepted now | Real fix → Feature Backlog (lead to add) | Trigger |
|---|---|---|---|---|
| C1 | **Fixed role matrix in code:** no per-shop permissions, no third role, no discount limit | n = 0 for any shop needing it; spec open questions 1 and 3 recommend no | **"Per-shop permission settings"**: a RolePermission table seeded from today's matrix, and a Manager screen to edit it | A pilot or interview shop needs a different cell, a third role, or a cashier discount limit |
| C2 | **PIN hashes can be guessed offline** by anyone holding the DB file or a backup on a USB stick (10⁶ values at most) | Short PINs are what a till needs; the hash still hides them from casual reading | Extend the existing backlog item **"Encryption at rest"** ([[ADR-009 Local database and backup]]) to **backup copies** as well as the live DB | Unchanged (customer data), **or** backups are carried out of the shop on USB sticks (pilot setup) |
| C3 | **`till.json` and the DB can be edited by anyone with the Windows account** (e.g. replacing the recovery-code hash) | Same boundary as ADR-009's "no tamper evidence"; the till protects against misuse through its screens, not against file access | Extend the existing backlog item **"Tamper evidence"** to cover `till.json` (signed or chained with the fiscal records) | Unchanged (accountant confirms an inalterability requirement, or the NACEF phase) |
| C4 | **An `Approval` is bound to an action, not to its exact parameters** (amount, line) | Prompt and call follow each other in one screen of our own code | **"Bind approvals to their parameters"**: the approval carries a digest of the action's arguments, checked by the use case | A second client calls the domain (central back office web app), or a review finds a screen reusing an approval |
| C5 | **Users are till-owned in the MVP.** In the multi-store phase they become server-owned (ADR-005), so a PIN change at the till would write a server-owned row | No server in the MVP | **"PIN changes in multi-store"**: the till sends PIN changes and resets to the server as till-originated records | The sync phase starts |

## Conflicts and notes on other notes
- **[[ADR-008 Hardware abstraction]] §3** (accepted): it says "manager role" for manual weight. That stays true under option (a). It needs a dated note only if the product owner picks (b) (USER-027).
- **[[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1** (proposed): "one session per till per business day" would stop sales after a Z closed too early (spec open question 5). This ADR doesn't depend on the answer; the [[Data Model]] allows several sessions a day. The decision is raised in the D1 report.
- **[[Legal & Fiscal Compliance]] l.77** still proposes a no-op `IFiscalRecorder`. The reviewer replaced it with "one finalisation service as the only writer of fiscal rows" (Team review #13). That's the compliance-researcher's note to update.

## Status
proposed (2026-12-03). Accept after the overnight re-read and a review (Team review decision 3). §8 stays open until Sprint 8.
