---
type: module-spec
version: 0.1
status: draft
validated: 
updated: 2026-12-03
---
# Users & Roles: functional spec

## Changelog
| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-03 | First draft (design block D1). Replaces the empty module note. The third "admin" role and "open drawer" as a given are dropped (Team review #45, #51). |

## Purpose
Say **who may do what** at the till, what the user sees when they may not, and what is recorded. The mechanism (storage, PIN hashing, the permission check, the override token, the recovery-code storage, the audit-log format) belongs to ADR-012 "Users, roles and permissions" (architect, in progress). This note decides the behaviour; ADR-012 decides how.

Sprint 1 needs the **permission matrix** and the **override rules** at domain level (sale, discounts, voids, refunds, manual weight). Login screens, PINs and the recovery code are built in Sprint 8 ([[Sprint Plan]]).

## Users and tills per shop: what we know
| Fact | Evidence | n |
|---|---|---|
| Number of tills | **Not recorded** ("Nombre de caisses et d'employés non relevés", [[2026-12-03 Entretien 01 - epicerie]] l.8) | 0 |
| Number of employees | **Not recorded** (same line) | 0 |
| Role of the person interviewed | **Not recorded** ("propriétaire ou gérant ?", l.9) | 0 |
| Customers per day | 20–50 (l.17) | 1 |
| Day close done by hand | l.27 | 1 |
| The scale link fails with the current software | Problem 3, l.22 ("Balance non reconnue") | 1 |

**Inferences, not facts** (n = 0, to check in interviews 02–03):
- "The owner is often the cashier" ([[Team review 2026-12-03]] #51) has **no interview source**.
- "Probably one till" ([[Target Users]] l.19) is a guess from 20–50 customers a day.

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
- **override**: allowed after a Manager approves on the spot with their PIN (USER-021). Used only for actions inside the checkout flow.
- **no**: not offered to a Cashier (USER-026). A Manager logs in to do it.

**Audited:**
- **yes**: one audit-log entry per action (USER-050).
- **record**: the fiscal record itself (ticket, session, Z, cash movement, stock movement) already stores who did it, so no separate entry. An override approval is always audited, whatever this column says (USER-025).

| Action | Covers | Cashier | Manager | Audited | Why (non-obvious cells) |
|---|---|---|---|---|---|
| `Sale` | Build a cart (scan, search, quick key, raise a quantity), take payment, print | yes | yes | record | — |
| `RemoveLine` | **Before payment:** remove a line, **or lower a quantity** | yes | yes | yes | Mis-scans are routine at a till (inference, n = 0). A prompt each time blocks the queue and pushes managers to share their PIN. Lowering a quantity is a void in effect, so it's covered and audited the same way. Voids are audited when they happen ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1). |
| `AbandonTicket` | **Before payment:** drop the whole cart | yes | yes | yes | A customer short of cash or walking away is routine; same reasoning as `RemoveLine`. |
| `LineDiscount` | Discount on one line (amount or %) | override | yes | yes | Lowers revenue and leaves no trace on the shelf; the MVP says "with a permission" ([[MVP Scope]] l.14). |
| `TicketDiscount` | Discount on the whole ticket | override | yes | yes | Same as `LineDiscount`. |
| `Refund` | Refund whole lines of a paid ticket by a new ticket (BR-001, ADR-011 §4) | override | yes | record | Cash leaves the drawer against an old ticket; refunds are a named sensitive action ([[Legal & Fiscal Compliance]] l.76). |
| `ManualWeight` | Type a weight instead of reading the checkout scale | override (or yes while a session allowance is on, USER-027) | yes | yes | Accepted rule: manager role + audit ([[ADR-008 Hardware abstraction]] §3). The allowance answers Team review #51; see decision 1. |
| `Reprint` | Print a ticket again (last ticket, or found by number) | yes | yes | yes | After a print failure the cashier must reprint at once (ADR-008 §3). A copy can't be refunded twice, because each line is refunded at most once (ADR-011 §4). Copy marking is a receipt-spec matter (accountant Q5). |
| `OpenSession` | Open the day: opening float | yes | yes | record | The shop must be able to open without the owner. The `SessionOpened` record stores the user and the float (ADR-011 §1). |
| `CashInOut` | Cash added to or taken from the drawer outside a sale | override | yes | record | Changes the expected cash on the Z; taking cash out is the risky half. See open question 6. |
| `XReport` | Read the current totals without closing | override | yes | yes | The X shows the expected cash. A cashier who sees it before a blind count (Team review #56) knows how much can go missing unnoticed. If the blind count is not adopted, this becomes **yes**. |
| `ZReport` | Count the cash and close the session (BR-002) | yes | yes | record | Closing must not depend on the owner being present. The count is blind and fixed before the difference is shown (#56). **Depends on finding:** what happens after a Z closed too early (open question 5). |
| `OpenDrawer` ⏸ | Open the drawer without a sale | override | yes | yes | Named sensitive action (Legal l.76). **Only if the cash drawer stays in scope after interviews 02–03** ([[MVP Scope]] l.35). A cash payment opening the drawer is part of `Sale`, not this action. |
| `StockView` | Stock levels and the "to reorder" list (no cost prices) | yes | yes | no | Whoever is at the till can tell the owner what's missing. Cost prices are never shown here. |
| `GoodsReceipt` | Enter received goods, optional cost price | no | yes | record | Can hide missing goods, and shows cost prices. Revisit if interviews show employees receiving deliveries (open question 7). |
| `StockAdjustment` | Opening stock and stock counts | no | yes | yes | "Manager, audited" ([[MVP Scope]] l.20). |
| `ProductPriceEdit` | Create or edit a product: name, barcode, price, VAT rate, sold by unit or weight, minimum stock | no | yes | yes (old and new values) | Prices and VAT rates drive every ticket. The name is narrower than what it guards; see finding for ADR-012. |
| `ZReportHistory` | Past Z reports, reprint of a past Z | no | yes | no | Shows the shop's turnover. |
| `AuditLogView` ⏸ | Read the audit log | no | yes | no | **Pending decision 2.** |
| `UserManagement` | Create, deactivate, change role, reset a PIN | no | yes, PIN asked again (USER-028) | yes | — |
| `BackupRestore` | Back up now, restore, second backup location | no | yes, PIN asked again (USER-028) | yes | Restore is a manager action ([[ADR-009 Local database and backup]] §4). |
| `Settings` | Store, VAT, receipt, device and backup settings | no | yes | yes (old and new values) | — |

Any action not in this table is **Manager only** until it is added here.

## Requirements
> Test names cite the ID, e.g. `USER007_Cashier_cannot_edit_product_price`. BR column: BR IDs where they exist; otherwise the ADR section (the manual-weight rule has no BR ID yet, Team review #21).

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

### Login and PIN
| ID | Requirement | Acceptance criteria | BR | Mockup | Status |
|---|---|---|---|---|---|
| USER-010 | Login: the user taps their name in the list of active users, then types their PIN. PINs don't need to be unique, so choosing a PIN never reveals someone else's. | Given two active users with the same PIN, when each logs in with their name and that PIN, then each is logged in as themselves. Given a wrong PIN, then the till shows « Code PIN incorrect. » and stays on the login screen. | — | Login (PIN) and users (to do) | draft |
| USER-011 | A PIN is 4 to 6 digits. One digit repeated and straight sequences are refused. | Given a new PIN, when it is "0000", "1234", "987654" or "12a4", then it is refused; when it is "4071", then it is accepted. | — | Login (PIN) and users (to do) | draft |
| USER-012 | A PIN is masked while typed and is never shown, printed or exported afterwards, not even to a Manager. | Given any screen, receipt, report or export, then no PIN appears in it. | — | Login (PIN) and users (to do) | draft |
| USER-013 | A PIN set by someone else (user creation, reset) must be changed by its owner at first use. | Given a Manager reset Sami's PIN, when Sami logs in with it, then the till asks for a new PIN before any other screen; and the old one stops working once the new one is set. | — | Login (PIN) and users (to do) | draft |
| USER-014 | Any user can change their own PIN by typing the current one first. | Given a logged-in user, when they type a wrong current PIN, then the change is refused and counts toward USER-015. | — | Login (PIN) and users (to do) | draft |
| USER-015 | **Lockout:** after 5 wrong PINs in a row for one user, that user can't log in or approve for 5 minutes. The count covers the login screen and the override prompt. A correct PIN resets it. Other users are not affected. | Given 4 wrong PINs for Sami, when the 5th is wrong, then the till shows « Trop d'essais. Réessayez dans 5 minutes. », refuses Sami's correct PIN for 5 minutes, and accepts it after; and another user can log in meanwhile. | — | Login (PIN) and users (to do) | draft |
| USER-016 | "Changer d'utilisateur" is one action from the checkout, at any time. An open cart stays. The ticket records the user logged in **at payment**. | Given Sami has an open cart, when the Manager switches in and takes payment, then the ticket's user is the Manager; and the lines Sami removed are audited with Sami. | ADR-011 §1 | Checkout (to do) | draft |
| USER-017 | A forgotten PIN: a Cashier's is reset by a Manager; a Manager's by another Manager, or with the recovery code (USER-042). | Given a Cashier taps « Code PIN oublié ? », then the till tells them to ask a Manager and offers no other path. | — | Login (PIN) and users (to do) | draft |

### Manager override at checkout
| ID | Requirement | Acceptance criteria | BR | Mockup | Status |
|---|---|---|---|---|---|
| USER-020 | **No prompt when the logged-in user's role allows the action.** A logged-in Manager is never asked for a PIN at checkout. | Given a Manager is logged in, when they apply a line discount, then it is applied with no PIN prompt; and the audit entry names the Manager as the actor, with no approver. | — | Checkout (to do) | draft |
| USER-021 | When a Cashier starts an **override** action, a prompt « Autorisation du responsable » shows the action and its effect (e.g. « Remise 0,500 DT sur Sucre 1 kg »), the list of active Managers (skipped when there is only one), and a PIN field. A correct PIN applies the action. | Given a Cashier and one active Manager, when the Cashier applies a 0,500 DT line discount and the Manager types the correct PIN, then the discount is applied; and no Manager list was shown. | — | Manager override prompt (not in the screen inventory yet, Team review #49) | draft |
| USER-022 | An approval covers **one action only**. The Cashier gains no lasting right. | Given an approved line discount, when the Cashier applies a second discount, then the prompt appears again. | — | Manager override prompt | draft |
| USER-023 | Cancelling the prompt changes nothing. | Given an override prompt for a refund, when it is cancelled, then no refund ticket exists, the cart is as before, and no ticket number is used. | BR-004 | Manager override prompt | draft |
| USER-024 | A wrong PIN in the prompt counts toward that Manager's lockout (USER-015), so the prompt can't be used to guess a Manager's PIN. | Given 5 wrong PINs for the Manager in override prompts, then the Manager is locked out for 5 minutes, at login too. | — | Manager override prompt | draft |
| USER-025 | Every approved override is audited with **both** the Cashier who asked and the Manager who approved. | Given an approved refund, then one audit entry holds the Cashier as actor, the Manager as approver, the action and the refund ticket number. | BR-001 | — | draft |
| USER-026 | Actions marked **no** are not offered to a Cashier: no button, no prompt. | Given a Cashier is logged in, then the entries for `ProductPriceEdit`, `StockAdjustment`, `GoodsReceipt`, `UserManagement`, `BackupRestore`, `Settings` and `ZReportHistory` are not shown. | — | Checkout (to do) | draft |
| USER-027 | *(Pending decision 1.)* A Manager can turn on « Saisie manuelle du poids autorisée jusqu'à la clôture ». While it's on, Cashiers type weights without a prompt. It ends at the session's Z or when a Manager turns it off. The checkout shows it is on. Every manual weight is still audited with the Cashier's name. | Given the allowance is on, when a Cashier types 750 g, then the line is added with no prompt and audited with the Cashier; given the session's Z is closed, then the next session starts with the allowance off. Turning it on and off is audited. | ADR-008 §3 | Checkout (to do) | draft (decision 1) |
| USER-028 | Opening `UserManagement` or `BackupRestore` asks the Manager's PIN again, even when a Manager is logged in. | Given a Manager has been logged in all day, when anyone opens the users screen, then the Manager's PIN is asked first. | — | Login (PIN) and users; Backup and restore (to do) | draft |

### Recovery code (Team review R1)
The database holds the PINs. If it is unreadable, or if the only Manager forgets their PIN, nobody can authenticate. The recovery code is kept **outside the database** (where, decided in ADR-012) and on paper with the owner.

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

**After a restore:** the restore guard of Team review #2 (a Manager enters the last printed ticket and Z numbers before selling) is due before the pilot ([[ADR-011 Ticket lifecycle numbering refunds and data folder]], known gap). It is a Manager action; it will get its ID with the restore flow (Sprint 8).

### Audit log
| ID | Requirement | Acceptance criteria | BR | Mockup | Status |
|---|---|---|---|---|---|
| USER-050 | Audited events: every matrix action marked **yes**; every approved override; login, logout and user switch; each lockout; each recovery-code use; the manual-weight allowance on and off; user and settings changes. | Given each listed event, when it happens, then exactly one audit entry is written. Given a matrix action marked **record** done without override, then no separate entry is written. | Legal l.76 | — | draft |
| USER-051 | Each entry records: date and time, till, session (if one is open), the acting user, the approving Manager (if any), the action name from the matrix, what it applied to (ticket line, ticket number, product, user, setting), and the values (amount, quantity, weight, or old and new value). | Given a line discount of 0,500 DT on "Sucre 1 kg" approved by the Manager, then the entry holds all these fields, with the amount in millimes (500). | BR-003 | — | draft |
| USER-052 | No action is applied without its entry. If the entry can't be written, the action is refused and the user is told. | Given the audit write fails, when a Cashier removes a line, then the line stays in the cart and an error is shown. | — | — | draft |
| USER-053 | Audit entries are never changed or deleted. | Given an existing audit entry, when an `UPDATE` or `DELETE` is run on it, then the database rejects it. | ADR-009 §3 | — | draft |
| USER-054 | *(Pending decision 2.)* A read-only audit-log list in the back office, filtered by date, user and action. | Given entries from two users, when the Manager filters by one user, then only that user's entries show, newest first. | — | Not in the screen inventory | draft (decision 2) |

### Delivery by sprint
| Sprint | Requirements | Why then |
|---|---|---|
| 1 (domain) | Matrix rows `Sale`, `RemoveLine`, `AbandonTicket`, `LineDiscount`, `TicketDiscount`, `Refund`, `ManualWeight`; USER-001, 007, 020, 022, 023, 025, 050–053 | The domain must refuse an unapproved discount or refund from the first test, and voids are audited when they happen (ADR-011 §1). The acting user and the approver are inputs; no login screen yet. |
| 5 (checkout screens) | USER-016, 021, 024, 026, 027 | The prompt is a checkout component. |
| 6 (register) | Rows `OpenSession`, `CashInOut`, `XReport`, `ZReport`, `OpenDrawer` | — |
| 7 (stock) | Rows `StockView`, `GoodsReceipt`, `StockAdjustment` | — |
| 8 (users, restore) | USER-002–006, 010–015, 017, 028, 040–047, 054 | Login, PINs, recovery code, backup and restore screens. |

## Out of scope (v1)
- **A third role** (admin, supervisor, technician): open question 1. The old note's "admin" role is dropped.
- **Per-user custom permissions:** the matrix is per role, fixed.
- **Discount limits per role** (e.g. a cashier allowed up to 5 %): open question 3.
- **Approval from a distance** (phone, SMS): the Manager types their PIN at the till.
- **Badge, card, password or fingerprint login:** PIN only ([[MVP Scope]] l.23).
- **Users shared across tills or stores:** no sync in the MVP ([[MVP Scope]] l.28). A shop with two tills creates its users on each.
- **Training mode** and its audit entries ([[MVP Scope]] l.36; Team review decision 11).
- **Price override at checkout:** not in the MVP checkout ([[MVP Scope]] l.12); backlog (Team review #46). Legal l.76 lists it as audited for when it comes.
- **Automatic lock after idle time:** open question 4.
- **Sales per cashier report, time clock:** not in the MVP.
- **Arabic UI** ([[MVP Scope]] l.37).

## Open questions
Each needs evidence from interviews 02–03 unless stated. Questions to add to the [[Interview guide]]: who works at the till; does the owner leave the shop during opening hours; who opens and who closes the day; who receives deliveries; do employees give discounts today; do staff share a password on the current software.

1. **A third role?** A trusted senior employee who approves overrides but can't manage users or settings ("responsable de caisse").
   - **Recommendation: no, not in v1.** n = 0 for any employee. The owner can make a trusted person a Manager. Revisit if an interview shows such a person.
   - **Install-time settings** (store and till codes) are set by the first-run setup, then Manager only. No hidden technician account: one shared support password across shops is a backdoor.
2. **Manual weight when the scale link fails** (#51): see decision 1.
3. **Discount limit for cashiers** (allowed up to a %): **recommendation: no in v1**, override for every cashier discount. n = 0 on how discounts are given; a limit is a setting plus a rule to test. Ask in interviews.
4. **Auto-lock after idle time:** a Manager left logged in gives anyone Manager rights. **Recommendation: not in v1.** "Changer d'utilisateur" is one tap (USER-016), and USER-028 guards users and restore. Backlog with trigger: the pilot shows managers left logged in.
5. **A Z closed too early.** ADR-011 §1 says "one session per till per business day". If that is a hard limit, a cashier's Z at 14:00 stops sales for the rest of the day. **Recommendation:** the architect states that a new session can open after a Z on the same day (one per day is the normal case, not a limit); then `ZReport` stays **yes** for cashiers. If it is a hard limit, `ZReport` becomes **override**.
6. **Split `CashInOut` into `CashIn` and `CashOut`?** Adding change is harmless; taking cash out (e.g. paying a delivery) is the risk. **Recommendation: keep one action, override**, until interviews show cash paid out of the till while the owner is away (n = 0).
7. **`GoodsReceipt` by a cashier:** **recommendation: no in v1**; change to **yes** (with cost price hidden) if interviews show employees receiving deliveries.
8. **Should the Z show counts of voids, discounts and overrides per user?** Team review #30 suggests voids on the Z. **Recommendation: yes**, decided in the Cash Register spec (Sprint 6); it is the cheapest way for the owner to see a pattern.
