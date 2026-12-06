---
status: draft
updated: 2026-12-07
sprint: 1 (domain and storage), 5 or later (screen)
---
# Flow: refund

> A refund is **its own ticket**, written once by the same `TicketFinalisation` service as a sale, with a number from the same series ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §2, §4).
> v1 refunds **whole lines only, each line at most once**. Each refund line **mirrors its original line, negated** (quantity and every amount). VAT is computed on the refund ticket itself with BR-007.
> *Change 2026-12-06:* refund lines copy the original's `VatCode` with its bp, and VAT is grouped **per VAT code** ([[Data Model]] v3, product owner decision).
> *Change 2026-12-07 ([[ADR-014 Cash rounding]] §7 accepted, its Changes item 7):* the cash part of a refund is given back rounded to the nearest 10 millimes, half away from zero, with a `CashRounding` row for the difference (BR-014); open point 2 closed. Refund lines still copy the original's bp and are never re-resolved ([[ADR-013 Shop fiscal settings]] §4, accepted the same day).
> The refund needs an `Authorization` for `Refund` from `PermissionService`; the matrix is in [[Users & Roles]] (`Refund`: Cashier = override, Manager = yes; audited "record", so an entry is written only for an override, USER-025).

## Diagram
```mermaid
sequenceDiagram
  autonumber
  actor C as Cashier
  actor M as Manager
  participant UI as Refund screen (Pos.Ui)
  participant Ru as Refund use case (Domain)
  participant Ref as RefundBuilder (Domain, pure)
  participant Perm as PermissionService (Domain)
  participant Fin as TicketFinalisation (Domain)
  participant DB as Store (Pos.Data, SQLite)
  participant Audit as IAuditLog (Pos.Data)
  participant Prn as IReceiptPrinter (Hardware)

  Note over C,UI: Precondition: cashier logged in
  UI->>Ru: start a refund
  Ru->>DB: open session for this till? (a SessionOpened with no Z)
  alt no open session
    Ru-->>UI: "Ouvrez la caisse pour rembourser" (open a session first, as for a sale)
  end
  C->>UI: scan or type the original ticket number
  UI->>Ru: Find(number)
  Ru->>DB: find ticket by Number
  alt not found, or it is itself a refund
    Ru-->>UI: "Ticket introuvable" / "Un remboursement ne se rembourse pas"
  else sale found
    DB-->>Ru: original ticket, its lines, and the lines already refunded (TicketLine.OriginalLineId)
    Ru->>Ref: new builder for this original (refund ticket Id = GUID v7, created now)
    Ru-->>UI: lines, already-refunded lines shown and not selectable
  end

  C->>UI: select whole lines
  UI->>Ru: Select(lines)
  Ru->>Ref: select (each line belongs to OriginalTicketId and has no refund yet)
  Ref-->>UI: preview (total to refund, VAT per VAT code)

  UI->>Perm: Authorize(cashier, Refund)
  alt logged-in user is a Manager
    Perm-->>UI: Authorization (no prompt, no approver)
  else needs approval
    Perm-->>UI: NeedsApproval
    UI-->>M: "Autorisation du responsable": action, total to refund
    M->>UI: name + PIN
    UI->>Perm: Approve(cashier, Refund, manager, PIN)
    alt correct PIN, manager active and not locked out
      Perm-->>UI: Authorization (actor cashier, approver manager)
    else wrong PIN or locked out
      Perm-->>UI: WrongPin / LockedOut (counts toward that manager's lockout)
      UI-->>C: nothing changes, no number used
    end
  end

  UI->>Ru: Approve(Authorization)
  Ru->>Ref: validate (action is Refund, Id not consumed)
  opt the Authorization has an approver (override)
    Ru->>Audit: Refund entry now (target = refund ticket Id, actor cashier, approver manager, original number, total)
  end
  Ru->>Ref: Build(Authorization)
  Ref->>Ref: each refund line mirrors its original, negated: Quantity, GrossAmount, LineDiscount, TicketDiscountShare, NetAmount
  Ref->>Ref: UnitPrice, VAT code, VAT bp and name copied unchanged, OriginalLineId set
  Ref->>Ref: VAT per VAT code on the refund ticket (BR-007, BR-008)
  Ref->>Ref: refund payment, cash by default: the cash part rounded to the nearest 10 millimes, half away from zero (BR-014), plus a CashRounding row for the difference when not 0 (e.g. -2,427 gives Cash -2,430 and CashRounding +3), a card refund is exact
  C->>UI: confirm, hand back the money
  UI->>Ru: Pay(payments, user logged in now)
  Ru->>Fin: Finalise(refund, payments, user)

  Fin->>Fin: validate (lines belong to OriginalTicketId, an Authorization for Refund is present, Σ payments = total, refund settlement re-check (BR-014, ADR-014 §5): Cash.Amount = the nearest payable amount, Tendered and Change null)
  Fin->>DB: BEGIN IMMEDIATE
  Fin->>DB: read this till's open session, if none: ROLLBACK, refuse
  Fin->>DB: re-check: none of the selected original lines has a refund line yet
  Fin->>DB: Seq = MAX(Seq) + 1 for this till, Number (same series as sales)
  Fin->>DB: insert Ticket (Id = refund ticket Id, kind Refund, OriginalTicketId, session, cashier, approver from the Authorization, negative totals)
  Fin->>DB: insert TicketLines (OriginalLineId unique, negative quantity and amounts)
  Fin->>DB: insert TicketVatLines (negative), Payments (Cash and Card negative, CashRounding of either sign when not 0)
  Fin->>DB: insert StockMovements (kind Refund, quantity = minus the line quantity, so positive: goods back on the shelf)
  alt commit succeeds
    Fin->>DB: COMMIT
    Fin-->>Ru: FinalisedTicket + ReceiptDocument (refund variant)
  else no open session, line already refunded (unique index), or any error
    Fin->>DB: ROLLBACK (nothing written, no number used)
    Fin-->>Ru: error, e.g. "Ligne déjà remboursée"
  end

  Ru->>Prn: Print(refund receipt)
  alt print fails
    Prn-->>Ru: failure, refund stays recorded, Réimprimer offered (as for a sale)
  end
```

## Rules this flow relies on
| Rule | Where it applies |
|---|---|
| BR-001 a paid ticket never changes | The original is only read; the refund is a new ticket |
| BR-004 / ADR-011 §2 one gap-free series per till, shared by sales and refunds | Number assigned inside the transaction |
| BR-007, BR-008 VAT per VAT code on the ticket total, symmetric rounding | VAT computed on the refund ticket, not copied (ADR-011 §4); symmetric rounding makes VAT on negated amounts the exact negation |
| BR-009 discount share stored per line | Refund amount = the line's net amount after its share of the ticket discount, negated |
| BR-014 cash settled to 10 millimes | The cash given back is the refund's cash due rounded to the nearest 10, half away from zero; the difference is a `CashRounding` row; no « Compte juste » keys on a refund |
| ADR-005 snapshot | Name, price, VAT code and bp come from the original line, never from today's catalogue |
| ADR-011 §1 | Needs an open session; the refund counts in the session where it is made, not the original's |
| ADR-011 §4 | Whole lines only, each at most once; lines mirror the original, negated; refunds positive on the Z and in the totals; a refund never mixes with a sale (an exchange = refund + new sale) |
| ADR-012 §2, §6 | `Authorization` for `Refund`; an override is audited at approval, targeting the refund ticket Id; approver on the ticket |

## Design points fixed here (draft)
- **Sign (product owner, 2026-12-03):** a refund line copies its original line with `Quantity`, `GrossAmount`, `LineDiscount`, `TicketDiscountShare` and `NetAmount` negated; `UnitPrice`, `VatCode` and `VatRateBp` unchanged. The refund ticket's totals, VAT lines and payments are negative, `Kind = Refund`; a `CashRounding` row takes either sign (ADR-014 §7, added 2026-12-07). The Z report and the two perpetual totals (ADR-011 §3) show refunds as positive numbers. A `SUM` over a session's tickets is then the net.
- **The refund ticket Id is created when the builder starts**, so an override can be audited at approval with its real target. If the cashier cancels after the approval, the entry stays and points to a refund ticket that was never written: an approval was given, which is the truth.
- **"Belongs to the original" is checked twice:** the builder only offers the original's lines, and `TicketFinalisation` refuses a refund line whose original line is not on `OriginalTicketId`. The database can't express this as a CHECK (it spans two rows), so a domain test covers it.
- **"At most once" is guarded twice:** the domain hides refunded lines, and a unique index on `TicketLine.OriginalLineId` makes a second refund of the same line fail inside the transaction, even with two screens open.
- **The open session is read inside the write transaction**, as for a sale ([[Sale finalisation]]).
- **Stock:** refunded goods go back into stock (movement kind `Refund`, as listed in ADR-005, Decision, Stock row). Damaged goods are then written off by a stock adjustment.
- **VAT difference:** a partial refund can differ from the VAT charged by up to 1 millime per VAT code (ADR-011 §4, assumption A7, accountant Q18).

## Failure cases
- **No open session:** refused before the search; the cashier opens one first.
- **Original not found:** typo, or a ticket lost by restoring an older backup. (Another till's ticket can't occur: one till per shop in the MVP.)
- **Original is a refund:** refused.
- **All lines already refunded:** nothing selectable; message.
- **Approval refused or cancelled:** nothing written, no number used (USER-023).
- **Concurrent refund of the same line:** unique index → rollback, message.
- **Power cut before COMMIT:** nothing fiscal written (an override's audit entry may exist); redo the refund. **After COMMIT:** the refund exists; reprint it (the screen won't let the same lines be refunded again).
- **Printer failure:** refund stays recorded; reprint.

## Open points
1. **How the money goes back** when the original was paid by card: recommendation: the refund defaults to cash; a "card" refund is recorded manually like a card sale (no terminal in the MVP). Payments spec (product-analyst).
2. ~~**Cash rounding on a refund** when the setting is on (ADR-010 §8): recommendation: same rule as a sale, a rounding payment line on the refund. Decide when A4 is answered.~~ **Closed 2026-12-07** by [[ADR-014 Cash rounding]] §7 (accepted): the cash part rounds to the nearest 10 millimes, half away from zero (−2,427 gives back 2,430, `CashRounding` +3; −2,425 gives back 2,430; −1 to −4 gives back 10); no two keys, the till says how much; the original's rounding is not copied; a card refund is exact. A4 stays open until Q16 (pilot gate); if Q16f forbids rounding up, ADR-014 §12 rounds refunds away from zero to 10. Test: `BR014_Refund_cash_rounds_to_nearest`.
3. **Time limit** on refunds (e.g. 30 days) and a **reason** field: spec decision; if a reason is kept, it goes in the audit entry details, not a new column.
4. **Refund lookup by scan:** printing the ticket number as a barcode on the receipt makes the lookup one scan. Receipt spec, Sprint 2.
5. **Original ticket before a VAT rate change:** handled by the snapshot (VAT code and bp on the line). No open point; listed so a test covers it. On the Z of the refund's session, it gives a second line for that code at the old rate ([[Data Model]], `ZReportVatLine`).
