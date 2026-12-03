---
status: draft
updated: 2026-12-03
sprint: 1 (domain and storage), 2 (printing), 4 (scale), 5 (screens)
---
# Flow: sale finalisation

> From the first scan to the printed receipt. The cart lives in memory; **everything fiscal is written once, in one transaction, at payment** ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1).
> The permission check is one call to `PermissionService`; which role may do what comes from the Users & Roles spec, not from this note ([[ADR-012 Users roles and permissions]]).

## Participants
| Name | Project | Role in the flow |
|---|---|---|
| Checkout screen | Pos.Ui | Shows the cart, collects tenders, shows prompts |
| Cart | Pos.Domain | In-memory ticket being built: lines with snapshots, discounts, totals (BR-007, BR-009) |
| PermissionService | Pos.Domain | `Check(user, action)`; `Approve(action, approver, PIN)` returns an `Approval` |
| TicketFinalisation | Pos.Domain | **The only writer of ticket rows**; builds the `ReceiptDocument` from what it wrote |
| Store (SQLite) | Pos.Data | Implements the storage ports; one write transaction |
| Audit log | Pos.Data (port in Pos.Domain) | Append-only entries for voids and approvals |
| Scale, Printer | Pos.Hardware | `ICheckoutScale`, `IReceiptPrinter` (real or simulator) |

## Diagram
```mermaid
sequenceDiagram
  autonumber
  actor C as Cashier
  participant UI as Checkout screen (Pos.Ui)
  participant Cart as Cart (Domain, in memory)
  participant Perm as PermissionService (Domain)
  participant Fin as TicketFinalisation (Domain)
  participant Scale as ICheckoutScale (Hardware)
  participant DB as Store (Pos.Data, SQLite)
  participant Audit as Audit log (Pos.Data)
  participant Prn as IReceiptPrinter (Hardware)

  Note over C,UI: Precondition: cashier logged in (user + PIN)
  UI->>DB: open session for this till and business day?
  alt no open session
    UI->>Perm: Check(cashier, OpenSession)
    alt allowed (or a Manager approves)
      C->>UI: opening float
      UI->>DB: insert SessionOpened (till, business day, user, float, approver?)
      Note over UI,Audit: the record holds the user, an audit entry only if an override was used
    else refused or cancelled
      UI-->>C: "Ouvrez la caisse pour vendre" (no selling)
    end
  end

  UI->>Cart: start cart (CartId = GUID v7, becomes the Ticket Id)

  loop each item
    alt barcode or scale label scanned
      UI->>Cart: AddByCode(code)
      Cart->>DB: find product by barcode, or parse scale label (ScaleLabelFormat)
      Cart-->>UI: line added with snapshot (name, price, VAT bp, unit or weight)
    else loose item weighed at the till
      UI->>Scale: ReadStableWeight(timeout)
      alt stable weight
        Scale-->>UI: grams
        UI->>Cart: AddWeighed(product, grams) (amount per BR-006, BR-008)
      else unstable, timeout or offline
        Scale-->>UI: state
        UI->>Perm: Check(cashier, ManualWeight)
        Perm-->>UI: allowed (Manager, or session allowance on if USER-027 is adopted) / needs approval / denied
        Note over UI,Perm: approval = manager picks name + PIN, one Approval for one action
        UI->>Cart: AddWeighed(product, typed grams, Approval)
      end
    end
    opt stock at or below zero
      Cart-->>UI: warning only, never blocks (ADR-005)
    end
  end

  opt line or ticket discount
    UI->>Perm: Check(cashier, LineDiscount or TicketDiscount)
    Perm-->>UI: allowed / Approval / denied
    UI->>Cart: ApplyDiscount(..., Approval)
  end

  opt remove a line or lower a quantity (void before payment)
    UI->>Perm: Check(cashier, RemoveLine)
    UI->>Cart: RemoveLine(line, Approval)
    Cart->>Audit: RemoveLine entry now (product, qty, amount, actor, approver?)
  end

  opt abandon the whole cart
    UI->>Perm: Check(cashier, AbandonTicket)
    UI->>Audit: AbandonTicket entry now (lines, total, actor, approver?)
    UI->>Cart: discard
  end

  C->>UI: payment (cash tendered and/or card amount)
  UI->>Cart: totals: TTC per VAT rate (BR-007), discount shares (BR-009), change due
  C->>UI: confirm
  UI->>Fin: Finalise(cart, payments, user logged in now)

  Fin->>Fin: validate (session open, cart not empty, payments cover total, every protected change carries its Approval)
  Fin->>DB: BEGIN IMMEDIATE
  Fin->>DB: Seq = MAX(Seq) for this till + 1, Number = Store-Till-Seq(8 digits) (BR-004)
  Fin->>DB: insert Ticket (Id = CartId, kind Sale, session, cashier, approver?)
  Fin->>DB: insert TicketLines (snapshots, line discount, discount share, net amount, approver?)
  Fin->>DB: insert TicketVatLines (per rate: TTC, VAT, HT)
  Fin->>DB: insert Payments (cash, card, cash rounding if on)
  Fin->>DB: insert StockMovements (kind Sale, one per line, negative quantity)
  Fin->>DB: insert AuditLog entries for this ticket's discounts and manual weights (actor, approver?)
  alt commit succeeds
    Fin->>DB: COMMIT (synchronous=FULL: durable on return)
    Fin-->>UI: FinalisedTicket + ReceiptDocument
  else any error (constraint, disk, I/O)
    Fin->>DB: ROLLBACK (nothing written, no number used)
    Fin-->>UI: error, cart stays in memory, cashier retries
  end

  UI->>Prn: Print(ReceiptDocument)
  alt printed
    Prn-->>UI: ok
    UI-->>C: next customer (new empty cart)
  else out of paper, offline, timeout
    Prn-->>UI: failure state
    UI-->>C: "Vente enregistrée. Impression impossible : (cause)" + Réimprimer
    C->>UI: fix the printer, Réimprimer
    UI->>Audit: Reprint entry (ticket, actor)
    UI->>Prn: Print(same ReceiptDocument)
  end
```

## Power cut
| When | What is on disk after restart | What the cashier does |
|---|---|---|
| While scanning or at payment, **before COMMIT** | Nothing for this cart. Voids already logged stay in the audit log. No number used. | Rescan the cart. Named compromise in ADR-011 (backlog "Resume an open cart after a power cut"). |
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
| ADR-008 §3 commit before print; stable weight only; manual weight approved and audited | Print after COMMIT; ManualWeight permission |
| ADR-009 §2/§3 `synchronous=FULL`, append-only triggers | Durability of COMMIT; no UPDATE possible |
| ADR-010 §3, §5, §6, §8 | Line amounts, VAT, ticket discount, cash rounding payment line |
| ADR-011 §1, §2 | One transaction at payment; voids audited when they happen; one series per till |
| ADR-012 | Permission checks, approvals, audit entries, cashier and approver on records |

## Design points fixed here (draft)
- **Ticket Id = cart Id**, set when the cart starts. If `Finalise` runs twice for the same cart (double tap, retry after a timeout), the second call hits the primary key and returns the existing ticket instead of writing a second sale. Costs nothing and makes finalisation idempotent.
- **No mutable counter table.** The next number is `MAX(Seq) + 1` for the till, read inside the write transaction; a unique index on `(TillId, Seq)` is the guard. Nothing to `UPDATE`, so the triggers stay exception-free.
- **The receipt is built from what was written** (the `FinalisedTicket`), never from the cart, so the paper always matches the database.
- **Approvals travel with the cart.** A discount or manual weight approved before payment is written with the ticket (approver on the row + one audit entry), in the same transaction. A void has no ticket to attach to, so it's written at once.
- **Use cases re-check.** `TicketFinalisation` refuses a cart in which a protected change has no `Approval`; the screen hiding a button is not the guard (USER-007).
- **Voids:** removing a line **and lowering a quantity** before payment are both `RemoveLine`, audited when they happen ([[Users & Roles]] matrix). Raising a quantity is part of `Sale`.
- **The ticket's cashier is the user logged in at payment** (USER-016). Voids done earlier by another user stay audited with that user.
- **No audit write, no void** (USER-052): if the audit entry for a void can't be written, the line stays in the cart and an error is shown.

## Failure cases
- **Barcode not found / invalid scale label:** nothing added; message; the cashier searches by name.
- **Product price 0 or missing VAT rate:** refused at add time (catalogue error), message to call the manager.
- **Payments don't cover the total:** `Finalise` refuses; nothing written.
- **Database write fails** (disk full, I/O error): rollback, error shown, cart kept; the till stays usable for a retry. Repeated failures point to the startup check and a restore.
- **Printer fails after commit:** sale stays recorded; reprint offered (above). Never a rollback.
- **Two app instances:** prevented at startup (single-instance guard); the unique `(TillId, Seq)` index would reject a duplicate number anyway.

## Open points
1. **Session on a past business day** (yesterday's session has no Z): must the Z be closed before today's session opens? Also where the business day ends for shops open past midnight. Decided with the session/Z flow, Sprint 6.
2. **A new session after a Z on the same day** (a Z closed by mistake at 14:00): ADR-011 §1's "one session per till per business day" must not stop sales for the rest of the day. Recommendation in the D1 report: one per day is the normal case, not a limit. The [[Data Model]] allows it.
3. **Is a reprint marked "DUPLICATA"?** Accountant Q5. (Reprint itself: allowed to a Cashier, audited, per the [[Users & Roles]] matrix.)
4. **Cash drawer kick** after a cash payment: only if the drawer enters the MVP (after interviews 02–03).
5. **"Last ticket" on the checkout screen** after a restart (number + total) so the cashier knows whether to reprint or rescan: UX to place it (ux-designer).
6. **Manual weight:** the diagram shows the current rule (ADR-008 §3, manager role). If the product owner adopts USER-027 (a Manager's allowance until the Z), only `PermissionService.Check` changes, and ADR-008 §3 needs a dated note.
