---
status: draft
updated: 2026-12-06
sprint: 1 (domain and storage), 2 (printing), 4 (scale), 5 (screens)
---
# Flow: sale finalisation

> From the first scan to the printed receipt. The cart lives in memory; **everything fiscal is written once, in one transaction, at payment** ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §1). Audited checkout actions are written **when they happen**, targeting the cart Id.
> Every protected change needs an `Authorization` from `PermissionService`; which role may do what comes from the [[Users & Roles]] spec, not from this note ([[ADR-012 Users roles and permissions]] §2).
> *Change 2026-12-05:* decisions 1 and 4 of the [[Checkout]] mockup V1.1, product owner. (1) A stable weight no longer adds the line by itself: the reading shows and the cashier taps « Ajouter au ticket ». (2) A one-tap tender (« Compte juste », a banknote key, « Carte ») commits the sale with no separate confirm; a typed cash amount keeps its confirm. Scan → pay in ≤ 3 interactions. Same day, after the review: the already-finalised branch, printing and reprint aligned with [[Receipts & Printing]] (RCPT-060, RCPT-061, RCPT-071, RCPT-072), the mis-taps that cost money, the card-decline case, the limits of the recovery, open points 6 and 7.
> *Change 2026-12-06:* VAT is grouped **per VAT code**, not per rate alone; each line snapshots its `VatCode` with the bp, and `TicketVatLine` has one row per code ([[Data Model]] v3, product owner decision). Two codes never merge, even at the same rate (exempt is its own category; two codes can share a bp after a dated change). *(Reworded 2026-12-06: the VAT Code has no 0 % rate.)*
> **Line numbers in this note moved; cite a section name or a step instead.** *(Updated 2026-12-06 after the second review.)* [[Receipts & Printing]], [[ADR-013 Shop fiscal settings]] and [[MVP Scope]] now cite sections. Stale references by line number remain in the ux-designer's notes, theirs to fix:
> - [[Checkout]]: "Purpose and user story" (l.57–89, weighing); "Flows" items 1 (l.122–141) and 3 (l.62–79); "States", missing-price row (l.244); "Texts", `Checkout.Reprint` and `Checkout.Done.PrintFailed` (l.166).
> - [[Directions]]: "Payment, first draft" (l.122–141, l.183–208; l.198 in the « Carte » bullet); "Texts (resource files, new for Payment)", `Payment.Done.Cash` and `Payment.Done.Card` (l.208).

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
      Co->>Cart: add line with snapshot (name, price, VAT code and bp, unit or weight)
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
        alt stable, and exactly the grams shown
          Co->>Cart: AddWeighed(product, grams) (amount per BR-006, BR-008)
        else other grams, unstable, offline or no answer
          Co-->>UI: nothing added, the new reading or state shows, the cashier taps again once stable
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
  Co->>Cart: TTC per VAT code (BR-007), discount shares (BR-009), amount due
  loop until the tenders cover the amount due, or « Annuler »
    alt one-tap tender: « Compte juste », a banknote key, « Carte » (decision 4, 2026-12-05: no separate confirm)
      Note over C,UI: « Carte » only after the card terminal has approved (flow rule)
      C->>UI: one tap
      UI->>Co: AddTender(tender)
      Co->>Cart: add the tender, remaining due, change due
    else typed cash amount (keeps its confirm)
      C->>UI: typed amount, then « Valider »
      UI->>Co: AddTender(cash, amount)
      Co->>Cart: add the tender, remaining due, change due
    else « Annuler » on the payment panel
      C->>UI: « Annuler »
      UI->>Co: CancelPayment()
      Co->>Cart: drop the tenders, back to the cart, nothing written
    end
    opt still something due (e.g. « 20 DT » on 23 DT)
      Co-->>UI: remaining due shown, nothing committed
    end
  end
  Note over UI,Co: the tender that covers the amount due commits, with no extra confirm screen. From that tap every tender key is disabled: this is the real double-tap guard
  UI->>Co: Pay(payments, user logged in now)
  Co->>Fin: Finalise(cart, payments, user)

  Fin->>Fin: validate (cart not empty, payments cover total, every protected change carries an Authorization for its action)
  Fin->>DB: BEGIN IMMEDIATE
  Fin->>DB: a Ticket with Id = CartId already stored? (primary key)
  alt already finalised (a second Pay got past the UI guard, or a retry after a timeout)
    Fin->>DB: ROLLBACK (nothing written, no number used)
    Fin-->>Co: the stored ticket, marked AlreadyFinalised
    Co-->>UI: after-sale state of that ticket, no original printed (a copy only through « Réimprimer », as a DUPLICATA)
  else new ticket
    Fin->>DB: read this till's open session (SessionOpened with no Z), if none: ROLLBACK, refuse
    Fin->>DB: Seq = MAX(Seq) for this till + 1, Number = Store-Till-Seq(8 digits) (BR-004)
    Fin->>DB: insert Ticket (Id = CartId, kind Sale, session, cashier, approver from the ticket discount Authorization)
    Fin->>DB: insert TicketLines (snapshots, line discount, discount share, net amount, approver from the line's Authorization)
    Fin->>DB: insert TicketVatLines (one per VAT code: code, bp, TTC, VAT, HT)
    Fin->>DB: insert Payments (cash, card, cash rounding if on)
    Fin->>DB: insert StockMovements (kind Sale, one per line, quantity = minus the line quantity)
    alt commit succeeds
      Fin->>DB: COMMIT (synchronous=FULL: durable on return)
      Fin-->>Co: FinalisedTicket + ReceiptDocument (original, unmarked)
    else any other error (no open session, constraint, disk, I/O)
      Fin->>DB: ROLLBACK (nothing written, no number used)
      Fin-->>Co: error, cart stays in memory, cashier retries
    end
  end

  Co->>Prn: Send(original ReceiptDocument), asynchronous with a timeout (RCPT-072)
  Co-->>UI: change due, next scan starts a new ticket (printing never blocks it)
  alt sent (transport without read-back, or read-back reports ready)
    Prn-->>Co: sent
    Co-->>UI: « Ticket envoyé à l'imprimante » + « Réimprimer », never a "printed" claim (RCPT-071)
  else failure state (only on a transport that reports status), or no answer before the timeout
    Prn-->>Co: failure state (out of paper, not connected, timeout)
    Co-->>UI: « Impression impossible : (cause) » + « La vente est bien enregistrée. … » + « Réimprimer » (Checkout texts PrintFailed, PrintFailedBody)
  end
  opt cashier taps « Réimprimer » (now, or later from « Dernier ticket »)
    UI->>Perm: Authorize(cashier, Reprint)
    Perm-->>UI: Authorization (yes for every role)
    UI->>Co: Reprint(ticket Id, Authorization)
    Co->>Audit: Reprint entry (target = ticket Id, actor)
    alt entry written
      Co->>DB: read the stored ticket and its session's profile
      Co->>Co: build a DUPLICATA ReceiptDocument, layout from the current printer profile (RCPT-060, RCPT-061)
      Co->>Prn: Send(duplicate), same outcomes as the original
    else audit write fails
      Co-->>UI: error, nothing printed (USER-052, RCPT-060)
    end
  end
```

## Power cut
| When | What is on disk after restart | What the cashier does |
|---|---|---|
| While scanning or at payment, **before COMMIT** (or the app is closed) | Nothing fiscal for this cart. Audit entries already written for it (voids, discounts, manual weights) stay, pointing to a ticket Id that was never written. No number used. | Rescan the cart. Named compromise in ADR-011 (backlog "Resume an open cart after a power cut"). |
| **During COMMIT** | SQLite's atomic commit: either the whole ticket or nothing. Never half a ticket. | Look at "last ticket" (number and total): if it's there, reprint (a DUPLICATA, RCPT-061); if not, rescan. |
| **After COMMIT**, before or during printing | The whole ticket. | Reprint the last ticket (a DUPLICATA). |
| Any | Startup runs `PRAGMA quick_check`; failure blocks selling and offers a restore (ADR-009 §2). | Restore flow: Sprint 8. |

## One-tap tenders and mis-taps (decision 4)
**The rule.** The tender that makes the payments cover the amount due commits the sale at once. A tender that leaves something due is only added to the screen. « Annuler » on the payment panel drops the tenders not yet committed and returns to the cart; nothing is written.
- « Compte juste »: cash equal to what is still due (the cash-rounded amount if ADR-010 §8 is on).
- A banknote key (« 5 DT », « 10 DT », « 20 DT », « 50 DT », values to set in the Payment spec): cash tendered of that value; the change is the excess.
- « Carte »: card for what is still due, never more (no cashback; the card is recorded by hand, [[MVP Scope]] "In scope", Payment).
  - **Flow rule: « Carte » is tapped only after the card terminal has approved.** The payment panel says so next to the key (proposed text below).
- **A typed cash amount keeps « Valider »:** typed digits are where the large errors come from (« 50 » for « 5,000 »), and a confirm that shows the change catches them.
- Cash tenders of one ticket make **one** `Cash` payment row: `Amount` = cash applied to the ticket, `Tendered` = the sum handed over, `Change` = the excess ([[Data Model]], Payment).

**What the removed confirm traded away.** With tender + confirm, the cashier chose « Carte », ran the terminal, and confirmed once it approved: the confirm was where the cashier naturally waited for the terminal. It was also where the change due showed before money left the drawer. Without it, "terminal first, then « Carte »" is a habit the flow asks for, not a step it enforces, and the change shown after a banknote key is already committed.

**The cost, stated plainly.** Without a confirm, a wrong tap is committed, and committed sales are append-only ([[ADR-005 Data ownership and sync]], Decision, Tickets row; BR-001). What each mis-tap costs:

| Mis-tap | What is written | Effect | Recovery with today's flows |
|---|---|---|---|
| Banknote key **above** what was handed over (« 50 DT » tapped, 20 DT handed over), or « Compte juste » when the customer handed over **less** | `Cash` row: `Amount` right; `Tendered` and `Change` wrong | Ticket, VAT and per-method totals right. **The shop loses money:** the screen shows too much change (or never asks for the gap). Paid out as shown, the drawer is short by the difference and the Z shows an unexplained shortfall. | Only before the money changes hands: the cashier gives the right change, or asks for the rest. Nothing to record. Once paid out, the loss can't be recovered from the data. |
| Banknote key **below** what was handed over but covering the total (« 20 DT » tapped, 50 DT handed over), or « Compte juste » when the customer handed over more | Same | Records right. **The customer is short-changed** if paid as shown; the drawer is over at the Z. The receipt's « Espèces » and « Rendu » rows (RCPT-031) stay wrong. | Give the right change by hand. Nothing to record, but "no effect" would be false: a customer short-changed by the till's own screen is a trust cost. |
| Banknote key below the total | Nothing; the tender waits for the rest | None | Add the rest. |
| **Wrong method:** « Carte » for a cash customer, or a cash key for a card customer | The whole amount under the wrong method | Ticket total and VAT right. **The Z's per-method totals are wrong by the ticket amount**, and the expected cash is off by the same amount, so the Z shows a cash difference ([[ADR-010 Money VAT rounding and Z report]] §9). The card total no longer matches the terminal's own daily total. | **Refund the whole ticket with the wrong method, then sell again with the right one** ([[Refund]]). |
| **« Carte » tapped, then the terminal declines** | A card payment for the full amount | **A paid sale is recorded for money never received.** The Z's card total exceeds the terminal's. If the customer then pays cash and nothing records it, the drawer is over by the same amount. | **Refund by card, then sell again** with what the customer actually pays, or no new sale if the goods stay. |

**The refund recovery is correct but heavy:**
- A Cashier needs a Manager PIN (`Refund` = override, [[Users & Roles]] permission matrix, `Refund` row).
- The refund's payment must use the **recorded** method (a `Card` refund cancels a `Card` record), so it relies on the refund letting the method be chosen ([[Refund]] open point 1, which recommends exactly that). A cash refund against a wrong card record doubles the error.
- The cart is rescanned; weighed items are weighed again.
- Two more ticket numbers, three receipts for one customer.
- **The refunds total and the Z's refund count rise for goods that never came back** ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §3). The accountant reads refunds as returns; these aren't.
- Stock goes out, back, out again: net right.

**Is it acceptable?** For the MVP, yes, on two conditions.
- **Wrong-method and decline mis-taps must be rare.** No evidence yet on how often they happen (n = 0; no shop observed at a till). Shop 01 serves 20 to 50 customers a day ([[2026-12-03 Entretien 01 - epicerie]], header), and its hardware list names no card terminal.
- **The mistake must be found while the customer and the goods are still at the counter.** Refund + new sale only works then. A decline is always seen at the counter (the terminal says so). A wrong method found later, at the Z count, can't be redone without a made-up sale: it falls into rejected option (c) of open point 6, a Z difference and false per-method totals. That is the real gap.

Two cheap guards make mis-taps rarer and visible while the customer is still there, both for the [[Checkout]] Payment design (ux-designer):
- « Carte » placed apart from the cash keys, with the hint below;
- the after-sale screen naming the method in words: « Espèces reçues … » (existing `Checkout.Done.Received`) or « Payé par carte » (proposed below).

The real fix, if the pilot shows it hurts, is open point 6; the card-only fallback is open point 7.

**Proposed texts (resource files, need OK; the ux-designer places them):**
| Resource key | FR | EN |
|---|---|---|
| Payment.Card.Hint | Touchez « Carte » une fois le paiement accepté par le terminal. | Tap "Card" once the terminal has approved the payment. |
| Checkout.Done.PaidByCard | Payé par carte · Total {0} DT | Paid by card · Total {0} DT |

## Rules this flow relies on
| Rule | Where it applies |
|---|---|
| BR-001 paid ticket never changes | Fiscal rows only inserted, once; corrections are refunds |
| BR-003 money in millimes; BR-006 weight in grams | Every amount and quantity in the cart and the rows |
| BR-004 ticket number | Assigned inside the transaction; format from ADR-011 §2 |
| BR-005 GUID v7 | All Ids; the ticket Id is the cart Id |
| BR-007 VAT per VAT code on the ticket total | Cart totals; stored as TicketVatLines, one per code |
| BR-008 rounding half away from zero | Weighed amounts, VAT, discount shares |
| BR-009 ticket discount spread by largest remainder | Discount share stored per line (needed by refunds) |
| ADR-005 snapshot; negative stock warns | Lines copy name, price, VAT code and bp; stock warning never blocks |
| ADR-008 §3 commit before print; stable weight only; manual weight by a Manager or with a Manager's approval, audited | Print after COMMIT; the weight added is stable **at the tap**; `ManualWeight` is override for a Cashier |
| ADR-009 §2/§3 `synchronous=FULL`, append-only triggers, CHECK constraints | Durability of COMMIT; no UPDATE possible; kind/sign consistency |
| ADR-010 §3, §5, §6, §8 | Line amounts, VAT, ticket discount, cash rounding payment line |
| ADR-011 §1, §2 | One transaction at payment; audited actions written when they happen; at most one open session per till; one series per till |
| ADR-012 §2, §6, §7 | `Authorization` per protected change, audit entries when they happen, cashier and approver on rows |
| [[Receipts & Printing]] RCPT-060, RCPT-061, RCPT-070 to RCPT-072; USER-052 | Original printed once, unmarked; every reprint a DUPLICATA built from the stored ticket, audited first, no entry no print; "sent", never "printed"; failure states only on a transport that reports them |

## Design points fixed here (draft)
- **Ticket Id = cart Id**, set when the cart starts. **The real double-tap guard is the screen:** every tender key is disabled from the tap that covers the total. The database is the backstop: `Finalise` looks for a ticket with that Id inside its write transaction; if one exists, it rolls back and returns the stored ticket marked `AlreadyFinalised`. The screen then shows that ticket's after-sale state and **prints no original**; a copy goes through « Réimprimer » as a DUPLICATA (RCPT-061). The primary key on `Ticket.Id` is the last guard behind that check. *(2026-12-05: this matters more now that one tap on a tender commits.)*
- **Weighing: what is added is what was shown, and it is stable at the tap** (decision 1, 2026-12-05). `AddWeighed` carries the grams on screen; the use case reads the scale once more and adds the line only if the reading is stable **and equal to the grams shown, exactly**. Otherwise nothing is added and the new reading or state shows: other grams, unstable, offline, or no answer before the read timeout (then the usual paths apply: wait for a stable reading, or manual weight after the timeout). **Confirmed by the product owner 2026-12-06.**
  - **Why this answer:** "the last stable reading" alone could charge for goods the customer has just taken off; "the weight at the tap" alone could charge a weight nobody saw on the till or on the scale's display. The re-read keeps ADR-008 §3 (stable only) and "the price on screen is the price charged".
  - **Why exact, not one scale step:** a one-step tolerance would charge grams the scale no longer reports, and it adds a per-scale parameter to justify. The scale's own stability detection already holds a settled value. Revisit only if the Sprint 4 measurement shows a scale flagging "stable" while flickering between two adjacent steps.
  - **Assumption, to measure at Sprint 4:** the re-read costs one scale round trip and a second tap is rare. If the scale streams readings, the re-read is the latest reading, not a new request.
  - **Evidence:** the only evidence on weighing is interview 01 ([[2026-12-03 Entretien 01 - epicerie]], Problèmes cités, item 3): « Il attend que la pesée ajoute le produit au ticket du client ». It can mean the weight should reach the ticket without retyping (one tap satisfies it) or that the line should appear by itself (auto-add, which decision 1 removed). Ask at the visit.
  - The scale port returns a reading (stable grams or a state), which is what ADR-008 §1 (`ICheckoutScale` row) already says; the exact method name and polling interval are Sprint 4 details.
- **One-tap tenders** (decision 4, 2026-12-05): the tender that covers the amount due commits; a typed cash amount keeps « Valider »; « Carte » only after the terminal approves. Rule, cost and recovery in "One-tap tenders and mis-taps" above.
- **No mutable counter table.** The next number is `MAX(Seq) + 1` for the till, read inside the write transaction; a unique index on `(TillId, Seq)` is the guard. Nothing to `UPDATE`, so the triggers stay exception-free.
- **The open session is read inside the write transaction.** `BEGIN IMMEDIATE` takes the write lock first, so a Z can't close the session between the check and the insert. The ticket gets the session open at payment.
- **The receipt is built from what was written** (the `FinalisedTicket`), never from the cart, so the paper always matches the database. **A reprint is built again from the stored rows** and its session's profile, laid out with the current printer profile, and marked DUPLICATA (RCPT-060, RCPT-061); the original document is never simply resent.
- **The till never claims "printed".** The result of a send is "sent", or a failure state only on a transport that reports status (RCPT-071); printing is asynchronous with a timeout and never blocks the next sale (RCPT-072).
- **The cart is pure.** The checkout use case holds it and does all IO: lookups, scale, audit log, finalisation, printer. Cart rules are tested with plain unit tests; the use case is tested with fake ports.
- **Audit entries are written when the change happens, never at payment** (ADR-012 §6). Each targets the cart Id. The use case validates the change against the cart, commits the entry, then applies the change. **No audit write, no change** (USER-052): if the entry can't be written, the cart is as before and an error is shown. The same holds for a reprint: no entry, no print.
- **`Authorization`s travel with the cart.** The cart stores each one with the change it allowed and refuses an Id already consumed. At payment, `TicketFinalisation` copies the approvers onto the ticket and line rows (`ApprovedById`) and writes no audit entry.
- **Use cases re-check, from the stored `Authorization`s only.** `TicketFinalisation` refuses a cart in which a protected change has no `Authorization` for its action. It never re-derives permissions from the user logged in at payment. The screen hiding a button is not the guard (USER-007).
- **Voids:** removing a line **and lowering a quantity** before payment are both `RemoveLine`: no PIN, audited when they happen ([[Users & Roles]] matrix). Raising a quantity is part of `Sale`. `AbandonTicket` likewise.
- **The ticket's cashier is the user logged in at payment** (USER-016). Changes made earlier by another user stay audited with that user.
- **An open cart blocks logout and Z close.** « Changer d'utilisateur » keeps the cart. Closing the app with an open cart counts as a power cut (ADR-011 compromise).

## Failure cases
- **Barcode not found / invalid scale label:** nothing added; message; the cashier searches by name.
- **Product price 0, or a VAT code with no rate in force at the local date:** refused at add time (catalogue error), message to call the manager. This covers a code with only a future-dated rate: rates are never removed and the date only moves forward, so a rate in force at add time is still in force at commit ([[ADR-013 Shop fiscal settings]] §4, proposed). *(Reworded 2026-12-06.)*
- **Weight changed, unstable, or scale offline at the tap:** nothing added, the new reading or state shows; tap again once stable (design points, weighing).
- **Payments don't cover the total:** `Finalise` refuses; nothing written. (With one-tap tenders the screen only calls `Pay` once they cover it; this is the guard behind it.)
- **Second `Pay` for the same cart:** the stored ticket comes back as `AlreadyFinalised`; nothing written, no original printed (design points).
- **Mis-tap on a one-tap tender:** the sale is committed. Wrong banknote: records right, change wrong (shop or customer loses money if paid as shown). Wrong method or declined card: refund and sell again while the customer is there ("One-tap tenders and mis-taps", open points 6 and 7).
- **No open session at payment:** shouldn't happen, because Z close is refused while a cart is open; the check inside the transaction is the guard if a bug lets it through. Rollback, message, cart kept; the cashier opens a session and pays again.
- **Database write fails** (disk full, I/O error): rollback, error shown, cart kept; the till stays usable for a retry. Repeated failures point to the startup check and a restore.
- **Printer fails after commit:** sale stays recorded; reprint offered (above). Never a rollback.
- **Reprint audit entry can't be written:** nothing printed, error shown (USER-052).
- **Two app instances:** prevented at startup (single-instance guard); the unique `(TillId, Seq)` index would reject a duplicate number anyway.

## Open points
1. **Session on a past business day** (yesterday's session has no Z): must the Z be closed before today's session opens? Also where the business day ends for shops open past midnight. Open, decide at Sprint 6 (session and Z flow).
2. **Reprint marking:** every reprint is marked « DUPLICATA » (RCPT-061, product rule, draft). The accountant hasn't been asked yet: Q5 covers receipt mentions, not duplicates ([[Receipts & Printing]], Open questions). (Reprint itself: allowed to a Cashier, audited, per the [[Users & Roles]] matrix.)
3. **Cash drawer kick** after a cash payment: only if the drawer enters the MVP (after interviews 02–03).
4. **"Last ticket" on the checkout screen** after a restart (number + total) so the cashier knows whether to reprint or rescan: UX to place it (ux-designer).
5. **Manual weight:** the diagram shows the Sprint 1 rule (ADR-008 §3). Open, decide by the Sprint 4 kickoff: keep it, option (c) (Cashiers always type a weight, audited), or a "no checkout scale" till setting (ADR-012 §3).
6. **Correcting the payment method after a mis-tap** (proposed, raised 2026-12-05 by decision 4). Today's recovery is refund + new sale ("One-tap tenders and mis-taps"): correct, but it needs a Manager PIN, counts a non-return as a refund on the Z and in the refunds total, and **works only while the customer is at the counter**. Options:
   - (a) **Keep refund + new sale** for the MVP. Nothing new to build.
   - (b) **A `PaymentMethodCorrection` record:** append-only, same session only, references the ticket and moves an amount from one method to another; the Z's per-method totals include it. The ticket and its payments are not touched (BR-001 holds). Cost: one table, one matrix action (probably override for a Cashier), the Z query, a receipt that still shows the old method. It is a **new fiscal record type, so it needs its own fiscal ADR**, accepted only after the overnight wait and a review (CLAUDE.md, Decisions), with the accountant's view on whether a correction record is acceptable or a credit note is required.
   - (c) **Leave the payment wrong** and let the Z's cash difference carry it. Rejected: the per-method totals stay false, and the card total can't be reconciled with the terminal. Today, a wrong method found after the customer left ends up here anyway.
   - **Recommendation: (a) now; (b) is the real fix**, as backlog item "Payment-method correction" (lead to add). **Triggers**, any one of:
     - the pilot shows wrong-method refunds about once a week or more at one shop (the threshold is a guess, to revisit with the owner; a whole-ticket refund followed within minutes by a sale of the same total is countable from the data);
     - a wrong method is found after the customer has left (at the Z count, or from the terminal's daily total);
     - the accountant objects to refunds that aren't returns.
   - Decide (a) by the Payment spec (Sprint 5). **Decided 2026-12-06 by the product owner: (a)** for the MVP; (b) on the backlog with the triggers above.
7. **« Carte » before the terminal approves** (proposed, raised 2026-12-05 by decision 4). Options:
   - (a) **One tap, with the flow rule and the hint « Touchez « Carte » une fois le paiement accepté par le terminal. »** A decline recorded as paid is recovered by a card refund and a new sale, always possible because a decline is seen at the counter.
   - (b) **A card-only two-step:** « Carte » opens « En attente du terminal » with « Paiement accepté » / « Paiement refusé ». Card sales take 4 interactions; cash stays at 3. It puts back, for card only, the wait point the removed confirm gave.
   - **Recommendation: (a)**, as decided, because the decline is always caught while the customer is present and shop 01 shows no card terminal yet. Named compromise: the order "terminal, then « Carte »" rests on habit. **Real fix:** (b), backlog item "Card two-step confirmation" (lead to add). **Trigger:** one declined card recorded as paid at the pilot, or a pilot shop where card sales are common. **Decided 2026-12-06 by the product owner: (a)**, with the hint as drawn in Checkout V2.3 (« Après l'accord du terminal »).
