---
type: module-spec
version: 0.4
status: draft
validated: 
updated: 2026-12-07
---
# Users & Roles: functional spec

## Changelog
| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-03 | First draft (design block D1). Replaces the empty module note. The third "admin" role and "open drawer" as a given are dropped (Team review #45, #51). |
| 0.2 | 2026-12-03 | Product owner decisions of 2026-12-03 and reviewer fixes applied. Manual weight: Sprint 1 rule is the ADR-008 §3 override; the session allowance (old option b) is dropped for now; final choice by the Sprint 4 kickoff (USER-027, open question 2). Voids and abandoned tickets: no PIN, audited when they happen, counted per user on the Z (USER-055). Every audited checkout action is written when it happens, targeting the cart Id (USER-025, 050, 051, 052). `ProductPriceEdit` renamed `ProductEdit`. Sessions: one open session per till, a new one may open after a Z the same day (open question 5 closed). One till per shop (out of scope list). Audit-log viewer and the cashier's Z and X cells are open questions 9 and 10. Manager PIN check (USER-029) moved to Sprint 1; lockout and all PIN screens stay Sprint 8; login, logout, switch and lockout events split into USER-056 (Sprint 8). Lockout audit entry and count reset stated (USER-015, 056). Citations of Legal l.76 marked as our own design rule. |
| 0.3 | 2026-12-06 | Aligned with [[ADR-012 Users roles and permissions]], **accepted 2026-12-06**. Checked against the ADR: the `ProductEdit` rename, audit entries written when the action happens (USER-050–052), and manual weight option (a) for Sprint 1 (USER-027) were already in v0.2; no change to them. Changes: the Purpose no longer calls ADR-012 proposed; USER-016 states that logout is refused while a cart is open (ADR-012 §4); `ProductEdit` covers the **VAT code**, a required choice with no default (PROD-001, product owner 2026-12-06); `Settings` scope spelled out (ADR-013 follow-up 8); `Reprint` points to RCPT-061 and Q5a/Q5b; "Legal l.76" citations replaced by the section name, since that note has changed. |
| 0.3.1 | 2026-12-06 | Reviewer fix: new BR IDs for the Team review #21 rules take the next free ID in [[Business Rules]] (BR-012 to BR-014 are now reserved by ADR-013 and ADR-014), not BR-012. |
| 0.4 | 2026-12-07 | [[ADR-013 Shop fiscal settings]] and [[ADR-014 Cash rounding]] accepted 2026-12-07. `Sale` row covers **settling cash to 10 millimes (BR-014)**, with no audit entry and no new permission (ADR-014 §5, "Changes to accepted text" item 8): without it, the rule under the matrix would make cash settlement Manager-only. `Settings` row: ADR-013 no longer marked proposed. Remaining citations of other notes by line number (interview 01, [[Target Users]], [[MVP Scope]], ADR-008) replaced by section names. |

## Purpose
Say **who may do what** at the till, what the user sees when they may not, and what is recorded. The mechanism (storage, PIN hashing, the permission check, the override token, the recovery-code storage, the audit-log format) belongs to [[ADR-012 Users roles and permissions]] (accepted 2026-12-06). This note decides the behaviour; ADR-012 decides how.

Sprint 1 needs the **permission matrix**, the **override rules**, the **Manager PIN check** behind an override, and the **audit log** at domain level (sale, discounts, voids, refunds, manual weight). Login screens, PIN rules, lockout and the recovery code are built in Sprint 8 ([[Sprint Plan]]).

> *Note 2026-12-07 (Sprint 1 gate 1 passed, product owner "yes to all"; [[Sprint 1]]):* Sprint 1 keeps only ADR-012 §2's **`Authorization`**: the value, the re-check at finalisation, one use per Id, and `ApprovedById`. **`PermissionService`, the permission matrix, the Manager PIN check (USER-029) and the audit log move to Sprint 3.** This overrides the paragraph above, the 0.2 changelog's "Manager PIN check (USER-029) moved to Sprint 1", and the Sprint 1 row of "Delivery by sprint" until this spec's next version realigns them.

**What to validate now and what later:**
- **Validate now:** Roles, Permission matrix, Manager override at checkout, Audit log. Sprint 1 code depends on them.
- **Re-validate at the Sprint 8 kickoff:** Login and PIN, Recovery code, and the restore guard. They are built in Sprint 8, and interviews 02–03 and the pilot set-up may change them before then.
## Users and tills per shop: what we know
| Fact | Evidence | n |
|---|---|---|
| Number of tills | **Not recorded** ("Nombre de caisses et d'employés non relevés", [[2026-12-03 Entretien 01 - epicerie]], header, « Commerce ») | 0 |
| Number of employees | **Not recorded** (same field) | 0 |
| Role of the person interviewed | **Not recorded** ("propriétaire ou gérant ?", interview 01, header, « Personne ») | 0 |
| Customers per day | 20–50 (interview 01, header, « Volume ») | 1 |
| Day close done by hand | Interview 01, « Clôture, TVA, factures » | 1 |
| The scale link fails with the current software | Interview 01, « Problèmes cités », problem 3 ("Balance non reconnue") | 1 |

**Inferences, not facts** (n = 0, to check in interviews 02–03):
- "The owner is often the cashier" ([[Team review 2026-12-03]] #51) has **no interview source**.
- "Probably one till" ([[Target Users]], "v1 customer: grocery / supérette") is a guess from 20–50 customers a day.

**Scope decision, not a fact:** one till per shop in the MVP, a named compromise ([[MVP Scope]], In scope, "Compromise: one till per shop", decided 2026-12-03). Users live on that one till.

**Design consequence:** the matrix must work in both cases we can't yet tell apart:
- (a) the owner alone at the till, with one Manager account and no Cashier account;
- (b) the owner plus one or more employees, with the owner sometimes away.

Case (a) costs nothing: a logged-in Manager is never prompted (USER-020). Case (b) is where overrides and the audit log matter.

## Roles
| Role | Who | Notes |
|---|---|---|
| **Manager** | The owner (*propriétaire*, *gérant*), and any trusted person the owner chooses | Allowed every action. At least one active Manager always exists (USER-006). |
| **Cashier** | An employee at the till | Sells; sensitive checkout actions need a Manager's PIN on the spot (override); back-office actions are not offered. |

No third role in v1: see open question 1.

## Permission matrix
**Values:**
- **yes**: allowed, no prompt.
- **override**: allowed after a Manager approves on the spot with their PIN (USER-021, USER-029). Used only for actions inside the checkout flow.
- **no**: not offered to a Cashier (USER-026). A Manager logs in to do it.
- ⏸ marks a row or cell that is not decided yet; the note in the row says when it is.

**Audited:**
- **yes**: one audit-log entry per action, written **when the action happens** (USER-050, USER-052). At checkout, the entry targets the **cart Id** (USER-051).
- **record**: the fiscal record itself (ticket, session, Z, cash movement, stock movement) already stores who did it, so no separate entry. An approved override is always audited, whatever this column says (USER-025).

"Sensitive action" below refers to [[Legal & Fiscal Compliance]], Design consequences ("Full audit log of sensitive actions"). That line is **our own design rule**, an ungraded design consequence, **not a legal requirement**; no source in that note requires an audit log.

| Action | Covers | Cashier | Manager | Audited | Why (non-obvious cells) |
|---|---|---|---|---|---|
| `Sale` | Build a cart (scan, search, quick key, raise a quantity), take payment, **settle cash to 10 millimes (BR-014)**, print | yes | yes | record | *2026-12-07, ADR-014 §5:* settling cash (the « Compte juste » keys, the `CashRounding` row of −9 to +9 millimes) is part of `Sale`: no audit entry and no new permission. The `CashRounding` row on a ticket that carries `CashierId` is the record (ADR-012 §6). A gap of 10 millimes or more is not rounding but a ticket discount (`TicketDiscount` row). |
| `RemoveLine` | **Before payment:** remove a line, **or lower a quantity** | yes | yes | yes, when it happens; counted per user on the Z (USER-055) | Product owner decision 2026-12-03: no PIN. Mis-scans are routine at a till (inference, n = 0); a prompt each time blocks the queue and pushes managers to share their PIN. Lowering a quantity is a void in effect, so it's covered and audited the same way. Voids are audited when they happen ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1). |
| `AbandonTicket` | **Before payment:** drop the whole cart | yes | yes | yes, when it happens; counted per user on the Z (USER-055) | Product owner decision 2026-12-03: no PIN. A customer short of cash or walking away is routine; same reasoning as `RemoveLine`. |
| `LineDiscount` | Discount on one line (amount or %) | override | yes | yes, when applied | Lowers revenue and leaves no trace on the shelf; the MVP says "with a permission" ([[MVP Scope]], In scope, "Discount"). |
| `TicketDiscount` | Discount on the whole ticket | override | yes | yes, when applied | Same as `LineDiscount`. |
| `Refund` | Refund whole lines of a paid ticket by a new ticket (BR-001, ADR-011 §4). The refund ticket stores quantities and every amount **negated** (`Kind = Refund`); the Z and the perpetual totals show refunds as **positive** (product owner decision 2026-12-03). | override | yes | record | Cash leaves the drawer against an old ticket. Refunds are a sensitive action by our own design rule (see above), not by law. |
| `ManualWeight` | Type a weight instead of reading the checkout scale | override | yes | yes, when typed | Accepted rule: "Typing a weight by hand needs the manager role and is written to the audit log" ([[ADR-008 Hardware abstraction]] §3, the checkout-scale bullet). Sprint 1 rule; final choice by the Sprint 4 kickoff (open question 2). |
| `Reprint` | Print a ticket again (last ticket, or found by number) | yes | yes | yes | After a print failure the cashier must reprint at once (ADR-008 §3). A copy can't be refunded twice, because each line is refunded at most once (ADR-011 §4). Copy marking is a receipt-spec matter (RCPT-061; accountant Q5a, Q5b). |
| `OpenSession` | Open a session: opening float | yes | yes | record | The shop must be able to open without the owner. **At most one open session per till; a new session may open after a Z on the same day** (product owner decision 2026-12-03). The `SessionOpened` record stores the user and the float (ADR-011 §1). |
| `CashInOut` | Cash added to or taken from the drawer outside a sale | override | yes | record | Changes the expected cash on the Z; taking cash out is the risky half. See open question 6. |
| `XReport` | Read the current totals without closing | override ⏸ | yes | yes | **Open question 10, decide by Sprint 6.** Proposed: override, because the X shows the expected cash, and a cashier who sees it before a blind count (Team review #56) knows how much can go missing unnoticed. If the blind count is not adopted, this becomes **yes**. |
| `ZReport` | Count the cash and close the session (BR-002) | yes ⏸ | yes | record | **Open question 10, decide by Sprint 6.** Proposed: yes, with a blind count fixed before the difference is shown (#56), so that closing doesn't depend on the owner being present. A Z closed too early no longer stops sales: a new session can open (decision 2026-12-03). |
| `OpenDrawer` ⏸ | Open the drawer without a sale | override | yes | yes | A sensitive action by our own design rule (see above), not by law. **Only if the cash drawer stays in scope after interviews 02–03** ([[MVP Scope]], Out of scope, "Cash drawer and catalogue CSV import", and "Proposed change 2026-12-05"). A cash payment opening the drawer is part of `Sale`, not this action. |
| `StockView` | Stock levels and the "to reorder" list (no cost prices) | yes | yes | no | Whoever is at the till can tell the owner what's missing. Cost prices are never shown here. |
| `GoodsReceipt` | Enter received goods, optional cost price | no | yes | record | Can hide missing goods, and shows cost prices. Revisit if interviews show employees receiving deliveries (open question 7). |
| `StockAdjustment` | Opening stock and stock counts | no | yes | yes | "Manager, audited" ([[MVP Scope]], In scope, "Stock adjustment"). |
| `ProductEdit` | Create, edit and deactivate products: name, price, **barcodes**, **VAT code** (a required choice, no default: PROD-001), sold by **unit or weight**, **minimum stock**, **quick-key position** | no | yes | yes (old and new values) | Prices and VAT codes drive every ticket. Renamed from `ProductPriceEdit` (product owner decision 2026-12-03), so the name matches what it guards; scope as in ADR-012 §2. |
| `ZReportHistory` | Past Z reports, reprint of a past Z | no | yes | no | Shows the shop's turnover. |
| `AuditLogView` ⏸ | Read the audit log | no | yes | no | **Open question 9, decide by Sprint 6.** |
| `UserManagement` | Create, deactivate, change role, reset a PIN | no | yes, PIN asked again (USER-028) | yes | — |
| `BackupRestore` | Back up now, restore, second backup location | no | yes, PIN asked again (USER-028) | yes | Restore is a manager action ([[ADR-009 Local database and backup]] §4). |
| `Settings` | Store, VAT, receipt, device and backup settings: dated VAT rates, receipt details, tax regime ([[ADR-013 Shop fiscal settings]] §5, accepted 2026-12-07), printer profile and other till devices, backup locations | no | yes | yes (old and new values) | — |

Any action not in this table is **Manager only** until it is added here.

## Requirements
> Test names cite the ID, e.g. `USER007_Cashier_cannot_edit_product`. BR column: BR IDs where they exist; otherwise the ADR section. The manual-weight rule has no BR ID yet (Team review #21). When the rules of Team review #21 get IDs, they take the **next free BR ID in [[Business Rules]]**, the single owner of BR numbers (BR-011 to BR-014 are already taken or reserved there by ADR-011, ADR-013 and ADR-014).

### Accounts and roles
| ID | Requirement | Acceptance criteria | BR | Mockup | Status |
|---|---|---|---|---|---|
| USER-001 | Two roles, Cashier and Manager. Each user has exactly one. | Given a user being created, when no role is chosen, then saving is refused; the only roles offered are Cashier and Manager. | — | Login (PIN) and users (to do) | draft |
| USER-002 | On first run, the till creates the first Manager (name and PIN) and the recovery code (USER-040) before anything else. | Given a new install with no user, when the till starts, then the only screen offered is the first-manager setup; and a `Sale` attempted before setup ends is refused. | — | Login (PIN) and users (to do) | draft |
| USER-003 | The till works with a single Manager and no Cashier account. | Given one Manager and no other user, when they sell, discount, refund and close a Z, then no step asks for another user or another PIN. | — | — | draft |
| USER-004 | A Manager creates a user with a display name, a role and a first PIN. Display names are unique among active users. | Given an active user "Sami", when a Manager creates another active user "Sami", then saving is refused with a message naming the clash. | — | Login (PIN) and users (to do) | draft |
| USER-005 | Users are deactivated, never deleted. | Given a deactivated user, then they don't appear on the login screen and their PIN is refused; and their past tickets and audit entries still show their name. | BR-001 | Login (PIN) and users (to do) | draft |
| USER-006 | The last active Manager can't be deactivated or changed to Cashier. | Given exactly one active Manager, when anyone tries to deactivate them or change their role, then it is refused and nothing changes. | — | — | draft |
| USER-007 | Every matrix cell is enforced where the action is performed, not only by hiding a button. | Given a Cashier is the acting user and no approval is given, when an action marked **no** or **override** is called in the domain, then it is refused and nothing is written. One test per matrix row. | — | — | draft |

### Login and PIN *(re-validate at the Sprint 8 kickoff)*
| ID | Requirement | Acceptance criteria | BR | Mockup | Status |
|---|---|---|---|---|---|
| USER-010 | Login: the user taps their name in the list of active users, then types their PIN. PINs don't need to be unique, so choosing a PIN never reveals someone else's. | Given two active users with the same PIN, when each logs in with their name and that PIN, then each is logged in as themselves. Given a wrong PIN, then the till shows « Code PIN incorrect. » and stays on the login screen. | — | Login (PIN) and users (to do) | draft |
| USER-011 | A PIN is 4 to 6 digits. One digit repeated and straight sequences are refused. | Given a new PIN, when it is "0000", "1234", "987654" or "12a4", then it is refused; when it is "4071", then it is accepted. | — | Login (PIN) and users (to do) | draft |
| USER-012 | A PIN is masked while typed and is never shown, printed or exported afterwards, not even to a Manager. | Given any screen, receipt, report or export, then no PIN appears in it. | — | Login (PIN) and users (to do) | draft |
| USER-013 | A PIN set by someone else (user creation, reset) must be changed by its owner at first use. | Given a Manager reset Sami's PIN, when Sami logs in with it, then the till asks for a new PIN before any other screen; and the old one stops working once the new one is set. | — | Login (PIN) and users (to do) | draft |
| USER-014 | Any user can change their own PIN by typing the current one first. | Given a logged-in user, when they type a wrong current PIN, then the change is refused and counts toward USER-015. | — | Login (PIN) and users (to do) | draft |
| USER-015 | **Lockout:** after 5 wrong PINs in a row for one user, that user can't log in or approve for 5 minutes. The count covers the login screen and the override prompt. A correct PIN resets the count to 0, and so does the end of the lock. Other users are not affected. Each lockout is audited (USER-056). | Given 4 wrong PINs for Sami, when the 5th is wrong, then the till shows « Trop d'essais. Réessayez dans 5 minutes. », refuses Sami's correct PIN for 5 minutes, and accepts it after; and another user can log in meanwhile. Given Sami's lock has just ended, when Sami types one wrong PIN, then Sami is not locked again (the count restarted at 0). | — | Login (PIN) and users (to do) | draft |
| USER-016 | "Changer d'utilisateur" is one action from the checkout, at any time. An open cart stays. The ticket records the user logged in **at payment**. | Given Sami has an open cart, when the Manager switches in and takes payment, then the ticket's user is the Manager; and the lines Sami removed were audited with Sami when Sami removed them. Given an open cart, when the user tries to log out, then logout is refused and « Changer d'utilisateur » stays available (ADR-012 §4). | ADR-011 §1; ADR-012 §4 | Checkout (to do) | draft |
| USER-017 | A forgotten PIN: a Cashier's is reset by a Manager; a Manager's by another Manager, or with the recovery code (USER-042). | Given a Cashier taps « Code PIN oublié ? », then the till tells them to ask a Manager and offers no other path. | — | Login (PIN) and users (to do) | draft |

### Manager override at checkout
| ID | Requirement | Acceptance criteria | BR | Mockup | Status |
|---|---|---|---|---|---|
| USER-020 | **No prompt when the logged-in user's role allows the action.** A logged-in Manager is never asked for a PIN at checkout. | Given a Manager is logged in, when they apply a line discount, then it is applied with no PIN prompt; and the audit entry, written at once, names the Manager as the actor, with no approver, and targets the cart Id. | — | Checkout (to do) | draft |
| USER-021 | When a Cashier starts an **override** action, a prompt « Autorisation du responsable » shows the action and its effect (e.g. « Remise 0,500 DT sur Sucre 1 kg »), the list of active Managers (skipped when there is only one), and a PIN field. A correct PIN applies the action. | Given a Cashier and one active Manager, when the Cashier applies a 0,500 DT line discount and the Manager types the correct PIN, then the discount is applied; and no Manager list was shown. | — | Manager override prompt (not in the screen inventory yet, Team review #49) | draft |
| USER-022 | An approval covers **one action only**. The Cashier gains no lasting right. | Given an approved line discount, when the Cashier applies a second discount, then the prompt appears again. | — | Manager override prompt | draft |
| USER-023 | Cancelling the prompt changes nothing. | Given an override prompt for a refund, when it is cancelled, then no refund ticket exists, the cart is as before, no ticket number is used, and no audit entry is written. | BR-004 | Manager override prompt | draft |
| USER-024 | A wrong PIN in the prompt counts toward that Manager's lockout (USER-015), so the prompt can't be used to guess a Manager's PIN. | Given 5 wrong PINs for the Manager in override prompts, then the Manager is locked out for 5 minutes, at login too. | — | Manager override prompt | draft |
| USER-025 | Every approved override is audited **when it is applied**, with **both** the Cashier who asked and the Manager who approved, targeting the **cart Id**. For a refund, the cart is the refund being built, and the entry holds the original ticket number. | Given a Cashier's refund of one line of ticket 0412, when the Manager approves, then one audit entry is written before the refund can be confirmed, holding the Cashier as actor, the Manager as approver, `Refund`, the cart Id and 0412; and once the refund is paid, the refund ticket carries the same cart Id. | BR-001 | — | draft |
| USER-026 | Actions marked **no** are not offered to a Cashier: no button, no prompt. | Given a Cashier is logged in, then the entries for `ProductEdit`, `StockAdjustment`, `GoodsReceipt`, `UserManagement`, `BackupRestore`, `Settings` and `ZReportHistory` are not shown. | — | Checkout (to do) | draft |
| USER-027 | **Manual weight (Sprint 1 rule, [[ADR-008 Hardware abstraction]] §3):** a typed weight is accepted from a Manager, or from a Cashier with a Manager override. Each typed weight is audited when it is typed, targeting the cart Id, with the weight in grams. The final rule is chosen by the Sprint 4 kickoff (open question 2). | Given a Cashier types 750 g for "Tomates" and the Manager approves, then the line is added with 750 g, and one entry holds the Cashier as actor, the Manager as approver, `ManualWeight`, the cart Id and 750. Given the prompt is cancelled, then no line is added and no entry is written. Given a Manager types 750 g, then the line is added with no prompt and the entry has no approver. | BR-006; ADR-008 §3 | Checkout (to do); Manager override prompt | draft (final rule: open question 2) |
| USER-028 | Opening `UserManagement` or `BackupRestore` asks the Manager's PIN again, even when a Manager is logged in. | Given a Manager has been logged in all day, when anyone opens the users screen, then the Manager's PIN is asked first. | — | Login (PIN) and users; Backup and restore (to do) | draft |
| USER-029 | **Manager PIN check for an approval (domain).** An approval is created only when the named user is an active Manager and the typed PIN matches that Manager's stored PIN hash (PBKDF2, ADR-012 §4). | Given an active Manager with PIN 4071, when an approval is asked with 4071, then it is given; with 4072, then it is refused and nothing is applied; given a Cashier's correct PIN or a deactivated Manager's correct PIN, then it is refused. | — | — | draft |

### Recovery code (Team review R1) *(re-validate at the Sprint 8 kickoff)*
The database holds the PINs. If it is unreadable, or if the only Manager forgets their PIN, nobody can authenticate. The recovery code is kept **outside the database** (where: ADR-012 §8, open until Sprint 8) and on paper with the owner.

| ID | Requirement | Acceptance criteria | BR | Mockup | Status |
|---|---|---|---|---|---|
| USER-040 | At first run the till generates a recovery code, shows it once, prints it if a printer is set up, and asks the Manager to type it back before setup ends. | Given first-run setup, when the typed code doesn't match, then setup doesn't finish; and the code is never shown again after setup. | — | Login (PIN) and users (to do) | draft |
| USER-041 | When the database fails its startup check ([[ADR-009 Local database and backup]] §2), restoring from a backup asks for the recovery code instead of a user login. | Given a corrupt database file, when the till starts, then selling is refused and « Restaurer une sauvegarde » asks for the recovery code; with the right code the restore runs. | ADR-009 §2, §4 | Backup and restore (to do); Startup failure (not in the inventory yet, #49) | draft |
| USER-042 | « Code PIN oublié ? » for a Manager: the recovery code lets them set a new PIN. | Given the only Manager forgot their PIN, when they type the recovery code and a new PIN, then they log in with the new PIN. | — | Login (PIN) and users (to do) | draft |
| USER-043 | After each successful use, the code is replaced: the new one is shown once and printed, and the old one stops working. | Given a code was just used, when it is typed again, then it is refused. | — | — | draft |
| USER-044 | A Manager can issue a new code from the settings (PIN asked again); the old one stops working. | Given a new code was issued, when the old code is typed, then it is refused. | — | Settings (to do) | draft |
| USER-045 | The code does **only** two things: restore when the database is unreadable, and reset a Manager PIN. | Given the recovery code, when it is typed at the login screen as a PIN or in an override prompt, then it is refused. | — | — | draft |
| USER-046 | 5 wrong codes in a row → 5 minutes before the next try, as for PINs. | Given 5 wrong codes, then the 6th try is refused for 5 minutes, even if correct. | — | — | draft |
| USER-047 | Every use of the code, right or wrong, is recorded. When the database is unreadable, it's recorded outside it and appears in the audit log after the restore. | Given a restore done with the code on a corrupt database, then after the restore the audit log holds an entry with the time, "recovery code", "restore" and the backup file used. | ADR-009 §3 | — | draft |

**After a restore** *(re-validate at the Sprint 8 kickoff)*: the restore guard of Team review #2 (a Manager enters the last printed ticket and Z numbers before selling) is due before the pilot ([[ADR-011 Ticket lifecycle numbering refunds and data folder]], known gap). It is a Manager action; it will get its ID with the restore flow (Sprint 8).

### Audit log
| ID | Requirement | Acceptance criteria | BR | Mockup | Status |
|---|---|---|---|---|---|
| USER-050 | Audited actions: every matrix action marked **yes**; every approved override; user and settings changes. **Checkout actions** (line removed or lowered, ticket abandoned, discount, manual weight, approved override) are written **when they happen**, not at payment. Identity events are USER-056; recovery-code uses are USER-047. | Given each listed action, when it happens, then exactly one audit entry is written at that moment; given a cart with a removed line that is then abandoned, then both entries exist although no ticket does. Given a matrix action marked **record** done without override, then no separate entry is written. | Our design rule ([[Legal & Fiscal Compliance]], Design consequences; ungraded, not a legal requirement); ADR-011 §1 | — | draft |
| USER-051 | Each entry records: date and time, till, session (if one is open), the acting user, the approving Manager (if any), the action name from the matrix, its **target**, and the values (amount, quantity, weight, or old and new value). The target of a checkout action is the **cart Id** (plus the line where there is one); otherwise the ticket, product, user or setting. A paid ticket keeps the Id of the cart it came from, so its checkout entries can be found from the ticket. The acting user is empty only where nobody is logged in (a lockout at the login screen, USER-056; a recovery-code use, USER-047). | Given a line discount of 0,500 DT on "Sucre 1 kg" approved by the Manager, then the entry holds all these fields, with the amount in millimes (500) and the cart Id; and after payment, the ticket's cart Id finds that entry. | BR-003 | — | draft |
| USER-052 | **No entry, no action.** The entry is written before the action takes effect. If it can't be written, the action is refused and the user is told. | Given the audit write fails, when a Cashier removes a line, then the line stays in the cart and an error is shown; when a Cashier's approved discount is applied, then the discount is not applied. | — | — | draft |
| USER-053 | Audit entries are never changed or deleted. | Given an existing audit entry, when an `UPDATE` or `DELETE` is run on it, then the database rejects it. | ADR-009 §3 | — | draft |
| USER-054 | ⏸ *(Open question 9, decide by Sprint 6.)* A read-only audit-log list in the back office, filtered by date, user and action. | Given entries from two users, when the Manager filters by one user, then only that user's entries show, newest first. | — | Not in the screen inventory | draft (open question 9) |
| USER-055 | **Voids per user on the Z:** the Z report shows, for each user who worked in the session, the number of lines removed or lowered and the number of tickets abandoned. Counted from the session's audit entries. The Z layout itself belongs to [[Cash Register & Shifts]]. | Given in one session Sami removed 2 lines, lowered 1 quantity and abandoned 1 ticket, and the Manager removed 1 line, when the Z is closed, then it shows Sami: 3 lines removed or lowered, 1 ticket abandoned; Manager: 1 line removed or lowered, 0 tickets abandoned. | BR-002 | Close (to do) | draft |
| USER-056 | Identity events are audited: login, logout, user switch, and each lockout. A `LockedOut` entry has as actor the user logged in at the till (none when it happens at the login screen) and as target the locked user. | Given Sami is locked out at the login screen, then one `LockedOut` entry exists with no actor and Sami as target. Given a Cashier is logged in and the Manager is locked out in an override prompt, then the entry has the Cashier as actor and the Manager as target. | — | — | draft |

### Delivery by sprint
| Sprint | Requirements | Why then |
|---|---|---|
| 1 (domain) | Matrix rows `Sale`, `RemoveLine`, `AbandonTicket`, `LineDiscount`, `TicketDiscount`, `Refund`, `ManualWeight`; USER-001, 007, 020, 022, 023, 025, 027, 029; USER-050 for these rows; 051–053; the domain half of USER-016 (the ticket's user is the acting user at payment) | The domain must refuse an unapproved discount or refund from the first test, and every audited checkout action is written when it happens (ADR-011 §1). An approval needs a real Manager PIN check (USER-029); tests seed the Manager and the hash. The acting user and the approver are inputs; no login screen yet. |
| 5 (checkout screens) | USER-021, 026 | The prompt is a checkout component. It has no lockout until Sprint 8; no shop uses the till before then. |
| 6 (register) | Rows `OpenSession`, `CashInOut`, `XReport`, `ZReport`, `OpenDrawer` ⏸; USER-055; open questions 9 and 10 decided | The Z layout is designed in this sprint. |
| 7 (stock) | Rows `StockView`, `GoodsReceipt`, `StockAdjustment` | — |
| 8 (users, restore) | USER-002–006, 010–015, the switch of USER-016, 017, 024, 028, 040–047, 056; USER-054 only if open question 9 keeps it | Login, PIN rules, lockout, recovery code, and every user, PIN and restore screen. |

## Out of scope (v1)
- **A third role** (admin, supervisor, technician): open question 1. The old note's "admin" role is dropped.
- **Per-user custom permissions:** the matrix is per role, fixed.
- **Discount limits per role** (e.g. a cashier allowed up to 5 %): open question 3.
- **Approval from a distance** (phone, SMS): the Manager types their PIN at the till.
- **Badge, card, password or fingerprint login:** PIN only ([[MVP Scope]], In scope, "Users").
- **Users shared across tills or stores:** the MVP has **one till per shop** (named compromise, [[MVP Scope]], In scope, "Compromise: one till per shop"), so users live on that one till. Shared users come with the server and sync phase (ADR-002, ADR-005; ADR-012 compromise C5).
- **Training mode** and its audit entries ([[MVP Scope]], Out of scope, "Training mode"; Team review decision 11).
- **Price override at checkout:** not in the MVP checkout ([[MVP Scope]], In scope, "Checkout", which lists no price override); backlog (Team review #46). Our own design rule ([[Legal & Fiscal Compliance]], Design consequences; not a legal requirement) lists it as audited for when it comes.
- **Automatic lock after idle time:** open question 4.
- **Sales per cashier report, time clock:** not in the MVP.
- **Arabic UI** ([[MVP Scope]], Out of scope, "Arabic UI").

## Open questions
Each needs evidence from interviews 02–03 unless stated. Questions to add to the [[Interview guide]]: who works at the till; does the owner leave the shop during opening hours; who opens and who closes the day; who receives deliveries; do employees give discounts today; do staff share a password on the current software.

1. **A third role?** A trusted senior employee who approves overrides but can't manage users or settings ("responsable de caisse").
   - **Recommendation: no, not in v1.** n = 0 for any employee. The owner can make a trusted person a Manager. Revisit if an interview shows such a person.
   - **Install-time settings** (store and till codes) are set by the first-run setup, then Manager only. No hidden technician account: one shared support password across shops is a backdoor.
2. **Manual weight when the scale isn't read** (Team review #51; interview 01, « Problèmes cités », problem 3, "Balance non reconnue", n = 1). **Decide by the Sprint 4 kickoff, after the return visit to shop 01.**
   - **Until then (Sprint 1):** option (a), the accepted rule of [[ADR-008 Hardware abstraction]] §3: Manager override, audited (USER-027).
   - **Dropped for now:** option (b), a Manager's allowance for the session (product owner, 2026-12-03).
   - **Options for the final choice:**
     - (a) keep the Manager override for every typed weight;
     - (c) Cashiers may always type a weight by hand, without a Manager; each weight is audited when typed (option (c) of the first D1 pass, 2026-12-03);
     - a till setting **"no checkout scale"**: on such a till, typing a weight is the normal path, with no prompt, and the line records that the weight was typed.
   - **What the return visit must establish** (facts, quoted, not inferred): is there a scale at the checkout, and is it meant to be linked to the PC; what "non reconnue" means there (never worked, or fails sometimes); roughly how many weighed items a day; who weighs when the owner is away.
   - **Recommendation (conditional, n = 1):** if shop 01 weighs on a scale that isn't linked to the PC, the "no checkout scale" setting: there, a prompt on every loose item would block the queue and push the owner to share the PIN, while the line still shows the weight was typed. If the scale is linked and only fails sometimes, keep (a). Don't generalise from shop 01 alone; ask about scales in interviews 02–03.
3. **Discount limit for cashiers** (allowed up to a %): **recommendation: no in v1**, override for every cashier discount. n = 0 on how discounts are given; a limit is a setting plus a rule to test. Ask in interviews.
4. **Auto-lock after idle time:** a Manager left logged in gives anyone Manager rights. **Recommendation: not in v1.** "Changer d'utilisateur" is one tap (USER-016), and USER-028 guards users and restore. Backlog with trigger: the pilot shows managers left logged in.
5. **A Z closed too early.** **Decided** (product owner, 2026-12-03): at most one **open** session per till; a new session may open after a Z on the same day. A cashier's Z at 14:00 doesn't stop sales. "One session per till per business day" (ADR-011 §1) is the normal case, not a limit. The `ZReport` cell for a Cashier is now open question 10.
6. **Split `CashInOut` into `CashIn` and `CashOut`?** Adding change is harmless; taking cash out (e.g. paying a delivery) is the risk. **Recommendation: keep one action, override**, until interviews show cash paid out of the till while the owner is away (n = 0).
7. **`GoodsReceipt` by a cashier:** **recommendation: no in v1**; change to **yes** (with cost price hidden) if interviews show employees receiving deliveries.
8. **Counts per user on the Z.** **Decided for voids** (product owner, 2026-12-03): lines removed or lowered and tickets abandoned, per user (USER-055). Discounts and overrides per user: part of open question 9.
9. **Audit-log viewer (USER-054)?** Not decided; **decide by Sprint 6**, with the Z layout.
   - **Options:**
     - (a) a read-only viewer in the MVP back office (USER-054);
     - (b) no viewer in the MVP: voids, discounts and overrides are **counted per user on the Z** instead; the viewer goes to the [[Feature Backlog]] with the trigger "a pilot shop with employees".
   - **Recommendation: (b)**, as the reviewer proposed. Case (a) of the design consequence (owner alone) needs no viewer, and n = 0 for shops with employees. The owner reads the Z every day, so per-user counts there show a pattern without a new screen. Entries are never purged (ADR-012 §6), so a viewer added later still shows the full history.
10. **Cashier cells for `ZReport` and `XReport`.** Not decided; **decide by Sprint 6**, with the blind count (Team review #56).
    - **Proposed:** `ZReport` **yes** for a Cashier with a blind count, so closing doesn't depend on the owner; `XReport` **override**, so a cashier can't see the expected cash before counting. If the blind count is dropped, `XReport` becomes **yes**.
    - **Evidence:** interview 01 does the day close by hand (« Clôture, TVA, factures »); who closes is not recorded (n = 0). Ask "who closes the day" in interviews 02–03.
