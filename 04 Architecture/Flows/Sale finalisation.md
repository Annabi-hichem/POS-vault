---
status: draft
updated: 2026-12-05
sprint: 1 (domain and storage), 2 (printing), 4 (scale), 5 (screens)
---
# Flow: sale finalisation

> From the first scan to the printed receipt. The cart lives in memory; **everything fiscal is written once, in one transaction, at payment** ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1). Audited checkout actions are written **when they happen**, targeting the cart Id.
> Every protected change needs an `Authorization` from `PermissionService`; which role may do what comes from the [[Users & Roles]] spec, not from this note ([[ADR-012 Users roles and permissions]] §2).
> *Change 2026-12-05:* decisions 1 and 4 of the [[Checkout]] mockup V1.1, product owner. (1) A stable weight no longer adds the line by itself: the reading shows and the cashier taps « Ajouter au ticket ». (2) A one-tap tender (« Compte juste », a banknote key, « Carte ») commits the sale with no separate confirm; a typed cash amount keeps its confirm. Scan → pay in ≤ 3 interactions. Steps changed: weighing and payment in the diagram; new section "One-tap tenders and mis-taps"; design points, failure cases and open point 6 added.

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
      UI->>Co: StartWeighing(product)
      loop until the tap, « Annuler », or the manual-weight path
        Co->>Scale: Read()
        Scale-->>Co: stable grams, or a state (zero, unstable, overload, offline)
        Co-->>UI: reading and amount, « Ajouter au ticket » enabled only while stable and above zero
      end
      alt cashier taps « Ajouter au ticket » (decision 1, 2026-12-05: no auto-add)
        C->>UI: « Ajouter au ticket »
        UI->>Co: AddWeighed(product, grams shown)
        Co->>Scale: Read()
        alt still stable at the grams shown
          Co->>Cart: AddWeighed(product, grams) (amount per BR-006, BR-008)
        else changed or not stable any more
          Co-->>UI: nothing added, the new reading shows, the cashier taps again once stable
        end
      else no stable weight after the timeout, or scale offline
        Co-->>UI: no stable weight (last state), « Saisir le poids à la main » offered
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

  C->>UI: « Encaisser »
  UI->>Co: totals
  Co->>Cart: TTC per VAT rate (BR-007), discount shares (BR-009), amount due
  loop until the tenders cover the amount due
    alt one-tap tender: « Compte juste », a banknote key, « Carte » (decision 4, 2026-12-05: no separate confirm)
      C->>UI: one tap
      UI->>Co: AddTender(tender)
      Co->>Cart: add the tender, remaining due, change due
    else typed cash amount (keeps its confirm)
      C->>UI: typed amount, then « Valider »
      UI->>Co: AddTender(cash, amount)
      Co->>Cart: add the tender, remaining due, change due
    end
    opt still something due (e.g. « 20 DT » on 23 DT)
      Co-->>UI: remaining due shown, nothing committed
    end
  end
  Note over UI,Co: the tender that covers the amount due commits: no extra confirm screen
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

## One-tap tenders and mis-taps (decision 4)
**The rule.** The tender that makes the payments cover the amount due commits the sale at once. A tender that leaves something due is only added to the screen. « Annuler » on the payment panel drops the tenders not yet committed and returns to the cart; nothing is written.
- « Compte juste »: cash equal to what is still due (the cash-rounded amount if ADR-010 §8 is on).
- A banknote key (« 5 DT », « 10 DT », « 20 DT », « 50 DT »): cash tendered of that value; the change is the excess.
- « Carte »: card for what is still due, never more (no cashback; the card is recorded by hand, MVP Scope l.15).
- **A typed cash amount keeps « Valider »:** typed digits are where the large errors come from (« 50 » for « 5,000 »), and a confirm that shows the change catches them.
- Cash tenders of one ticket make **one** `Cash` payment row: `Amount` = cash applied to the ticket, `Tendered` = the sum handed over, `Change` = the excess ([[Data Model]], Payment).

**The cost, stated plainly.** Without a confirm, a wrong tap is committed, and committed sales are append-only (ADR-005 l.13, BR-001). What each mis-tap costs:

| Mis-tap | What is written | Fiscal effect | Recovery with today's flows |
|---|---|---|---|
| Wrong banknote key that still covers the total (« 20 DT » tapped, 50 DT handed over) | `Cash` row: `Amount` right; `Tendered` and `Change` wrong | **None.** Ticket total, VAT and per-method amounts are right. Only the receipt's « Espèces reçues / Rendu » line and the on-screen change are wrong. | The cashier counts the change by hand. Nothing to record. |
| Banknote key below the total | Nothing; the tender waits for the rest | None | Add the rest. |
| « Compte juste » when the customer handed over more | `Cash` row right, no change shown | None | Count the change by hand. |
| **Wrong method:** « Carte » for a cash customer, or a cash key for a card customer | The whole amount under the wrong method | Ticket total and VAT right. **The Z's per-method totals are wrong by the ticket amount**, and the expected cash in the drawer is off by the same amount, so the Z shows a cash difference ([[ADR-010 Money VAT rounding and Z report]] §9, l.68–69). The card total no longer matches the terminal's own daily total. | **Refund the whole ticket, then sell again with the right method** ([[Refund]]). |

**The wrong-method recovery is correct but heavy:**
- A Cashier needs a Manager PIN (`Refund` = override, [[Users & Roles]] l.75).
- The refund's payment must use the **wrong** method (a `Card` refund cancels a `Card` record), so it relies on the refund letting the method be chosen ([[Refund]] open point 1, which recommends exactly that).
- The cart is rescanned; weighed items are weighed again.
- Two more ticket numbers, three receipts for one customer.
- **The refunds total and the Z's refund count rise for goods that never came back** ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §3). The accountant reads refunds as returns; these aren't.
- Stock goes out, back, out again: net right.

**Is it acceptable?** For the MVP, yes, on one condition: mis-taps on the method must be rare. The recovery is fiscally sound (every record states what was done, nothing is updated) and needs no new design. No evidence yet on how often it happens (n = 0; no shop observed at a till). Two cheap guards make it rarer and make it visible while the customer is still there, both for the [[Checkout]] Payment design (ux-designer): « Carte » placed apart from the cash keys, and the after-sale screen naming the method in words (« Payé par carte » / « Espèces reçues … Rendu … »). The real fix, if the pilot shows it hurts, is open point 6.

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
| ADR-008 §3 commit before print; stable weight only; manual weight by a Manager or with a Manager's approval, audited | Print after COMMIT; the weight added is stable **at the tap**; `ManualWeight` is override for a Cashier |
| ADR-009 §2/§3 `synchronous=FULL`, append-only triggers, CHECK constraints | Durability of COMMIT; no UPDATE possible; kind/sign consistency |
| ADR-010 §3, §5, §6, §8 | Line amounts, VAT, ticket discount, cash rounding payment line |
| ADR-011 §1, §2 | One transaction at payment; audited actions written when they happen; at most one open session per till; one series per till |
| ADR-012 §2, §6, §7 | `Authorization` per protected change, audit entries when they happen, cashier and approver on rows |

## Design points fixed here (draft)
- **Ticket Id = cart Id**, set when the cart starts. If `Finalise` runs twice for the same cart (double tap, retry after a timeout), the second call hits the primary key and returns the existing ticket instead of writing a second sale. Costs nothing and makes finalisation idempotent. *(2026-12-05: this matters more now that one tap on a tender commits; a double tap on « 20 DT » is the common case.)*
- **Weighing: what is added is what was shown, and it is stable at the tap** (decision 1, 2026-12-05). `AddWeighed` carries the grams on screen; the use case reads the scale once more and adds the line only if the reading is still stable at those grams. Otherwise nothing is added and the new reading shows. **Why this answer:** "the last stable reading" alone could charge for tomatoes the customer has just taken off; "the weight at the tap" alone could charge a weight nobody saw on the till or on the scale's display. The re-read keeps both ADR-008 §3 (l.36, stable only) and "the price on screen is the price charged". The cost is a rare second tap when the goods move at the last moment. The scale port returns a reading (stable grams or a state), which is what ADR-008 §1 l.23 already says; the exact method name and polling interval are Sprint 4 details.
- **One-tap tenders** (decision 4, 2026-12-05): the tender that covers the amount due commits; a typed cash amount keeps « Valider ». Rule, cost and recovery in "One-tap tenders and mis-taps" above.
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
- **Payments don't cover the total:** `Finalise` refuses; nothing written. (With one-tap tenders the screen only calls `Pay` once they cover it; this is the guard behind it.)
- **Weight changed between the reading and the tap:** nothing added, the new reading shows; tap again once stable (design points).
- **Mis-tap on a one-tap tender:** the sale is committed. Wrong banknote: no fiscal effect. Wrong method: refund and sell again ("One-tap tenders and mis-taps", open point 6).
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
6. **Correcting the payment method after a mis-tap** (proposed, raised 2026-12-05 by decision 4). Today's recovery is refund + new sale ("One-tap tenders and mis-taps"): correct, but it needs a Manager PIN and counts a non-return as a refund on the Z and in the refunds total. Options:
   - (a) **Keep refund + new sale** for the MVP. Nothing new to build.
   - (b) **A `PaymentMethodCorrection` record:** append-only, same session only, references the ticket and moves an amount from one method to another; the Z's per-method totals include it. The ticket and its payments are not touched (BR-001 holds). Cost: one table, one matrix action (probably override for a Cashier), the Z query, a receipt that still shows the old method (accountant to confirm that's acceptable).
   - (c) **Leave the payment wrong** and let the Z's cash difference carry it. Rejected: the per-method totals stay false, and the card total can't be reconciled with the terminal.
   - **Recommendation: (a) now; (b) is the real fix**, as backlog item "Payment-method correction" (lead to add), **trigger:** the pilot shows wrong-method refunds about once a week or more at one shop (threshold is a guess, to revisit with the owner; a refund of a whole ticket followed by a sale of the same total within minutes is countable from the data), or the accountant objects to refunds that aren't returns. Accountant question for (b), if triggered: is a correction record acceptable, or must it be a credit note? Decide by the Payment spec (Sprint 5).
