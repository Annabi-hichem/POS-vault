---
status: draft
updated: 2026-12-03
sprint: 1 (domain and storage), 2 (printing), 4 (scale), 5 (screens)
---
# Flow: sale finalisation

> From the first scan to the printed receipt. The cart lives in memory; **everything fiscal is written once, in one transaction, at payment** ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1). Audited checkout actions are written **when they happen**, targeting the cart Id.
> Every protected change needs an `Authorization` from `PermissionService`; which role may do what comes from the [[Users & Roles]] spec, not from this note ([[ADR-012 Users roles and permissions]] §2).

## Participants
| Name | Project | Role in the flow |
|---|---|---|
| Checkout screen | Pos.Ui | Shows the cart, collects tenders, shows prompts; gets each `Authorization` from `PermissionService` |
| Checkout use case | Pos.Domain | **Holds the cart and calls the ports** (catalogue lookup, scale, audit log, finalisation, printer). Opening a session goes through the register use case, drawn on the same lifeline |
| Cart | Pos.Domain | **Pure, in memory:** lines with snapshots, discounts, totals (BR-007, BR-009), and the `Authorization` stored with each protected change. No port, no IO |
| PermissionService | Pos.Domain | `Authorize(actor, action)`; `Approve(actor, action, approver, PIN)`; both return an `Authorization` |
| TicketFinalisation | Pos.Domain | **The only writer of ticket rows**; builds the `ReceiptDocument` from what it wrote; writes no audit entries |
| Store (SQLite) | Pos.Data | Implements the storage ports; one write transaction |
| Audit log | Pos.Data (`IAuditLog` port in Pos.Domain) | Append-only entries, each in its own short transaction |
| Scale, Printer | Pos.Hardware | `ICheckoutScale`, `IReceiptPrinter` (real or simulator) |

## Diagram
```mermaid
sequenceDiagram
  autonumber
  actor C as Cashier
  actor M as Manager
  participant UI as Checkout screen (Pos.Ui)
  participant Co as Checkout use case (Domain)
  participant Cart as Cart (Domain, pure)
  participant Perm as PermissionService (Domain)
  participant Fin as TicketFinalisation (Domain)
  participant Scale as ICheckoutScale (Hardware)
  participant DB as Store (Pos.Data, SQLite)
  participant Audit as IAuditLog (Pos.Data)
  participant Prn as IReceiptPrinter (Hardware)

  Note over C,UI: Precondition: cashier logged in (user + PIN)
  UI->>Co: start
  Co->>DB: open session for this till? (a SessionOpened with no Z)
  alt no open session
    UI->>Perm: Authorize(cashier, OpenSession)
    Perm-->>UI: Authorization (OpenSession is yes for every role, no prompt)
    C->>UI: opening float
    UI->>Co: OpenSession(float, Authorization)
    Co->>DB: one transaction: still no open session? then insert SessionOpened (till, business date, user, float)
  end
  Co->>Cart: new cart (CartId = GUID v7, becomes the Ticket Id)

  loop each item
    alt barcode or scale label scanned
      UI->>Co: AddByCode(code)
      Co->>DB: find product by barcode, or parse the scale label (ScaleLabelFormat)
      Co->>Cart: add line with snapshot (name, price, VAT bp, unit or weight)
    else loose item weighed at the till
      UI->>Co: Weigh(product)
      Co->>Scale: ReadStableWeight(timeout)
      alt stable weight
        Scale-->>Co: grams
        Co->>Cart: AddWeighed(product, grams) (amount per BR-006, BR-008)
      else unstable, timeout or offline
        Scale-->>Co: state
        Co-->>UI: no stable weight (state)
        UI->>Perm: Authorize(cashier, ManualWeight)
        alt logged-in user is a Manager
          Perm-->>UI: Authorization (no prompt)
        else Cashier (ADR-008 §3: override)
          Perm-->>UI: NeedsApproval
          M->>UI: name + PIN
          UI->>Perm: Approve(cashier, ManualWeight, manager, PIN)
          Perm-->>UI: Authorization (actor cashier, approver manager), or WrongPin / LockedOut
        end
        C->>UI: typed grams
        UI->>Co: AddManualWeight(product, grams, Authorization)
        Co->>Cart: validate (action matches, Authorization Id not consumed)
        Co->>Audit: ManualWeight entry now (target = cart Id, grams, actor, approver)
        Co->>Cart: AddWeighed(product, grams, Authorization)
      end
    end
    opt stock at or below zero
      Co-->>UI: warning only, never blocks (ADR-005)
    end
  end

  opt line or ticket discount
    UI->>Perm: Authorize(cashier, LineDiscount or TicketDiscount), prompt as above if needed
    Perm-->>UI: Authorization, or refused
    UI->>Co: ApplyDiscount(..., Authorization)
    Co->>Cart: validate
    Co->>Audit: LineDiscount or TicketDiscount entry now (target = cart Id, amount, actor, approver?)
    Co->>Cart: apply, store the Authorization with the change
  end

  opt remove a line or lower a quantity (void before payment, no PIN)
    UI->>Perm: Authorize(cashier, RemoveLine)
    Perm-->>UI: Authorization (yes for every role)
    UI->>Co: RemoveLine(line, new quantity, Authorization)
    Co->>Cart: validate
    Co->>Audit: RemoveLine entry now (target = cart Id, product, qty, amount, actor)
    Co->>Cart: apply
  end

  opt abandon the whole cart (no PIN)
    UI->>Perm: Authorize(cashier, AbandonTicket)
    Perm-->>UI: Authorization (yes for every role)
    UI->>Co: Abandon(Authorization)
    Co->>Audit: AbandonTicket entry now (target = cart Id, lines, total, actor)
    Co->>Cart: discard, start a new empty cart
  end

  C->>UI: payment (cash tendered and/or card amount)
  UI->>Co: totals
  Co->>Cart: TTC per VAT rate (BR-007), discount shares (BR-009), change due
  C->>UI: confirm
  UI->>Co: Pay(payments, user logged in now)
  Co->>Fin: Finalise(cart, payments, user)

  Fin->>Fin: validate (cart not empty, payments cover total, every protected change carries an Authorization for its action)
  Fin->>DB: BEGIN IMMEDIATE
  Fin->>DB: read this till's open session (SessionOpened with no Z), if none: ROLLBACK, refuse
  Fin->>DB: Seq = MAX(Seq) for this till + 1, Number = Store-Till-Seq(8 digits) (BR-004)
  Fin->>DB: insert Ticket (Id = CartId, kind Sale, session, cashier, approver from the ticket discount Authorization)
  Fin->>DB: insert TicketLines (snapshots, line discount, discount share, net amount, approver from the line's Authorization)
  Fin->>DB: insert TicketVatLines (per rate: TTC, VAT, HT)
  Fin->>DB: insert Payments (cash, card, cash rounding if on)
  Fin->>DB: insert StockMovements (kind Sale, one per line, quantity = minus the line quantity)
  alt commit succeeds
    Fin->>DB: COMMIT (synchronous=FULL: durable on return)
    Fin-->>Co: FinalisedTicket + ReceiptDocument
  else any error (no open session, constraint, disk, I/O)
    Fin->>DB: ROLLBACK (nothing written, no number used)
    Fin-->>Co: error, cart stays in memory, cashier retries
  end

  Co->>Prn: Print(ReceiptDocument)
  alt printed
    Prn-->>Co: ok
    Co-->>UI: next customer (new empty cart)
  else out of paper, offline, timeout
    Prn-->>Co: failure state
    Co-->>UI: "Vente enregistrée. Impression impossible : (cause)" + Réimprimer
    C->>UI: fix the printer, Réimprimer
    UI->>Perm: Authorize(cashier, Reprint)
    UI->>Co: Reprint(ticket, Authorization)
    Co->>Audit: Reprint entry (target = ticket Id, actor)
    Co->>Prn: Print(same ReceiptDocument)
  end
```

## Power cut
| When | What is on disk after restart | What the cashier does |
|---|---|---|
| While scanning or at payment, **before COMMIT** (or the app is closed) | Nothing fiscal for this cart. Audit entries already written for it (voids, discounts, manual weights) stay, pointing to a ticket Id that was never written. No number used. | Rescan the cart. Named compromise in ADR-011 (backlog "Resume an open cart after a power cut"). |
| **During COMMIT** | SQLite's atomic commit: either the whole ticket or nothing. Never half a ticket. | Look at "last ticket" (number and total): if it's there, reprint; if not, rescan. |
| **After COMMIT**, before or during printing | The whole ticket. | Reprint the last ticket. |
| Any | Startup runs `PRAGMA quick_check`; failure blocks selling and offers a restore (ADR-009 §2). | Restore flow: Sprint 8. |

## Rules this flow relies on
| Rule | Where it applies |
|---|---|
| BR-001 paid ticket never changes | Fiscal rows only inserted, once; corrections are refunds |
| BR-003 money in millimes; BR-006 weight in grams | Every amount and quantity in the cart and the rows |
| BR-004 ticket number | Assigned inside the transaction; format from ADR-011 §2 |
| BR-005 GUID v7 | All Ids; the ticket Id is the cart Id |
| BR-007 VAT per rate on the ticket total | Cart totals; stored as TicketVatLines |
| BR-008 rounding half away from zero | Weighed amounts, VAT, discount shares |
| BR-009 ticket discount spread by largest remainder | Discount share stored per line (needed by refunds) |
| ADR-005 snapshot; negative stock warns | Lines copy name, price, VAT bp; stock warning never blocks |
| ADR-008 §3 commit before print; stable weight only; manual weight by a Manager or with a Manager's approval, audited | Print after COMMIT; `ManualWeight` is override for a Cashier |
| ADR-009 §2/§3 `synchronous=FULL`, append-only triggers, CHECK constraints | Durability of COMMIT; no UPDATE possible; kind/sign consistency |
| ADR-010 §3, §5, §6, §8 | Line amounts, VAT, ticket discount, cash rounding payment line |
| ADR-011 §1, §2 | One transaction at payment; audited actions written when they happen; at most one open session per till; one series per till |
| ADR-012 §2, §6, §7 | `Authorization` per protected change, audit entries when they happen, cashier and approver on rows |

## Design points fixed here (draft)
- **Ticket Id = cart Id**, set when the cart starts. If `Finalise` runs twice for the same cart (double tap, retry after a timeout), the second call hits the primary key and returns the existing ticket instead of writing a second sale. Costs nothing and makes finalisation idempotent.
- **No mutable counter table.** The next number is `MAX(Seq) + 1` for the till, read inside the write transaction; a unique index on `(TillId, Seq)` is the guard. Nothing to `UPDATE`, so the triggers stay exception-free.
- **The open session is read inside the write transaction.** `BEGIN IMMEDIATE` takes the write lock first, so a Z can't close the session between the check and the insert. The ticket gets the session open at payment.
- **The receipt is built from what was written** (the `FinalisedTicket`), never from the cart, so the paper always matches the database.
- **The cart is pure.** The checkout use case holds it and does all IO: lookups, scale, audit log, finalisation, printer. Cart rules are tested with plain unit tests; the use case is tested with fake ports.
- **Audit entries are written when the change happens, never at payment** (ADR-012 §6). Each targets the cart Id. The use case validates the change against the cart, commits the entry, then applies the change. **No audit write, no change** (USER-052): if the entry can't be written, the cart is as before and an error is shown.
- **`Authorization`s travel with the cart.** The cart stores each one with the change it allowed and refuses an Id already consumed. At payment, `TicketFinalisation` copies the approvers onto the ticket and line rows (`ApprovedById`) and writes no audit entry.
- **Use cases re-check, from the stored `Authorization`s only.** `TicketFinalisation` refuses a cart in which a protected change has no `Authorization` for its action. It never re-derives permissions from the user logged in at payment. The screen hiding a button is not the guard (USER-007).
- **Voids:** removing a line **and lowering a quantity** before payment are both `RemoveLine`: no PIN, audited when they happen ([[Users & Roles]] matrix). Raising a quantity is part of `Sale`. `AbandonTicket` likewise.
- **The ticket's cashier is the user logged in at payment** (USER-016). Changes made earlier by another user stay audited with that user.
- **An open cart blocks logout and Z close.** « Changer d'utilisateur » keeps the cart. Closing the app with an open cart counts as a power cut (ADR-011 compromise).

## Failure cases
- **Barcode not found / invalid scale label:** nothing added; message; the cashier searches by name.
- **Product price 0 or missing VAT rate:** refused at add time (catalogue error), message to call the manager.
- **Payments don't cover the total:** `Finalise` refuses; nothing written.
- **No open session at payment:** shouldn't happen, because Z close is refused while a cart is open; the check inside the transaction is the guard if a bug lets it through. Rollback, message, cart kept; the cashier opens a session and pays again.
- **Database write fails** (disk full, I/O error): rollback, error shown, cart kept; the till stays usable for a retry. Repeated failures point to the startup check and a restore.
- **Printer fails after commit:** sale stays recorded; reprint offered (above). Never a rollback.
- **Two app instances:** prevented at startup (single-instance guard); the unique `(TillId, Seq)` index would reject a duplicate number anyway.

## Open points
1. **Session on a past business day** (yesterday's session has no Z): must the Z be closed before today's session opens? Also where the business day ends for shops open past midnight. Open, decide at Sprint 6 (session and Z flow).
2. **Is a reprint marked "DUPLICATA"?** Accountant Q5. (Reprint itself: allowed to a Cashier, audited, per the [[Users & Roles]] matrix.)
3. **Cash drawer kick** after a cash payment: only if the drawer enters the MVP (after interviews 02–03).
4. **"Last ticket" on the checkout screen** after a restart (number + total) so the cashier knows whether to reprint or rescan: UX to place it (ux-designer).
5. **Manual weight:** the diagram shows the Sprint 1 rule (ADR-008 §3). Open, decide by the Sprint 4 kickoff: keep it, option (c) (Cashiers always type a weight, audited), or a "no checkout scale" till setting (ADR-012 §3).
