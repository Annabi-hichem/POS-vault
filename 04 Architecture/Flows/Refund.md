---
status: draft
updated: 2026-12-03
sprint: 1 (domain and storage), 5 or later (screen)
---
# Flow: refund

> A refund is **its own ticket**, written once by the same `TicketFinalisation` service as a sale, with a number from the same series ([[ADR-011 Ticket lifecycle numbering refunds and data folder]] §2, §4).
> v1 refunds **whole lines only, each line at most once**. Amounts come from the original line's snapshot, net of its ticket-discount share. VAT is computed on the refund ticket itself with BR-007.
> The permission check is one call to `PermissionService`; the matrix is in [[Users & Roles]] (`Refund`: Cashier = override, Manager = yes).

## Diagram
```mermaid
sequenceDiagram
  autonumber
  actor C as Cashier
  actor M as Manager
  participant UI as Refund screen (Pos.Ui)
  participant Perm as PermissionService (Domain)
  participant Ref as RefundBuilder (Domain, in memory)
  participant Fin as TicketFinalisation (Domain)
  participant DB as Store (Pos.Data, SQLite)
  participant Prn as IReceiptPrinter (Hardware)

  Note over C,UI: Precondition: cashier logged in, session open for this till (as for a sale)
  C->>UI: Refund, then scan or type the original ticket number
  UI->>DB: find sale ticket by Number (this till's series)
  alt not found, or it is itself a refund
    DB-->>UI: none / refund ticket
    UI-->>C: "Ticket introuvable" / "Un remboursement ne se rembourse pas"
  else found
    DB-->>UI: original ticket, its lines, and the lines already refunded (TicketLine.OriginalLineId)
    UI-->>C: lines, already-refunded lines shown and not selectable
  end

  C->>UI: select whole lines
  UI->>Perm: Check(cashier, Refund)
  alt allowed (logged-in user is a Manager)
    Perm-->>UI: allowed, no prompt
  else needs approval
    Perm-->>UI: needs approval
    UI-->>M: "Autorisation du responsable": action, total to refund
    M->>UI: name + PIN
    UI->>Perm: Approve(Refund, manager, PIN)
    alt correct PIN, manager active and not locked out
      Perm-->>UI: Approval (one use)
    else wrong PIN or locked out
      Perm-->>UI: denied (counts toward that manager's lockout)
      UI-->>C: nothing changes, no number used
    end
  end

  UI->>Ref: Build(original, selected lines, Approval?)
  Ref->>Ref: each refund line = -(original net amount), snapshot copied (name, unit price, qty, VAT bp), OriginalLineId
  Ref->>Ref: VAT per rate on the refund ticket (BR-007, BR-008), refund payment = -(total), cash by default
  Ref-->>UI: refund preview (total, VAT per rate)
  C->>UI: confirm, hand back the money
  UI->>Fin: Finalise(refund, payments, user logged in now)

  Fin->>DB: BEGIN IMMEDIATE
  Fin->>DB: re-check: none of the selected original lines has a refund line yet
  Fin->>DB: Seq = MAX(Seq) + 1 for this till, Number (same series as sales)
  Fin->>DB: insert Ticket (kind Refund, OriginalTicketId, session, cashier, approver?)
  Fin->>DB: insert TicketLines (OriginalLineId unique, negative amounts)
  Fin->>DB: insert TicketVatLines (negative), Payments (negative)
  Fin->>DB: insert StockMovements (kind Refund, positive quantity: goods back on the shelf)
  opt approved by a Manager override
    Fin->>DB: insert AuditLog Refund entry (actor = cashier, approver = manager, refund and original numbers)
  end
  alt commit succeeds
    Fin->>DB: COMMIT
    Fin-->>UI: FinalisedTicket + ReceiptDocument (refund variant)
  else line already refunded (unique index) or any error
    Fin->>DB: ROLLBACK (nothing written, no number used)
    Fin-->>UI: error, e.g. "Ligne déjà remboursée"
  end

  UI->>Prn: Print(refund receipt)
  alt print fails
    Prn-->>UI: failure, refund stays recorded, Réimprimer offered (as for a sale)
  end
```

## Rules this flow relies on
| Rule | Where it applies |
|---|---|
| BR-001 a paid ticket never changes | The original is only read; the refund is a new ticket |
| BR-004 / ADR-011 §2 one gap-free series per till, shared by sales and refunds | Number assigned inside the transaction |
| BR-007, BR-008 VAT per rate on the ticket total, symmetric rounding | VAT computed on the refund ticket, not copied (ADR-011 §4) |
| BR-009 discount share stored per line | Refund amount = the line's net amount after its share of the ticket discount |
| ADR-005 snapshot | Name, price and VAT bp come from the original line, never from today's catalogue |
| ADR-011 §1 | The refund counts in the session where it is made, not the original's |
| ADR-011 §4 | Whole lines only, each at most once; a refund never mixes with a sale (an exchange = refund + new sale) |
| ADR-012 | `Refund` permission, one-use approval, approver on the ticket and in the audit log |

## Design points fixed here (draft)
- **"At most once" is guarded twice:** the domain hides refunded lines, and a unique index on `TicketLine.OriginalLineId` makes a second refund of the same line fail inside the transaction, even with two screens open.
- **Refund amounts are negative** (lines, VAT lines, payments, ticket total), with `Kind = Refund`. A sum over all tickets is then the net; the perpetual refunds total (ADR-011 §3) is the absolute value. Convention proposed in the [[Data Model]].
- **Stock:** refunded goods go back into stock (movement kind `Refund`, as listed in ADR-005 l.16). Damaged goods are then written off by a stock adjustment.
- **VAT difference:** a partial refund can differ from the VAT charged by up to 1 millime per rate (ADR-011 §4, assumption A7, accountant Q18).

## Failure cases
- **Original not found:** typo, ticket from another till (MVP: one till per shop), or a ticket lost by restoring an older backup.
- **Original is a refund:** refused.
- **All lines already refunded:** nothing selectable; message.
- **Approval refused or cancelled:** nothing written, no number used (USER-023).
- **Concurrent refund of the same line:** unique index → rollback, message.
- **Power cut before COMMIT:** nothing written; redo the refund. **After COMMIT:** the refund exists; reprint it (the screen won't let the same lines be refunded again).
- **Printer failure:** refund stays recorded; reprint.

## Open points
1. **How the money goes back** when the original was paid by card: recommendation: the refund defaults to cash; a "card" refund is recorded manually like a card sale (no terminal in the MVP). Payments spec (product-analyst).
2. **Cash rounding on a refund** when the setting is on (ADR-010 §8): recommendation: same rule as a sale, a rounding payment line on the refund. Decide when A4 is answered.
3. **Time limit** on refunds (e.g. 30 days) and a **reason** field: spec decision; if a reason is kept, it goes in the audit entry details, not a new column.
4. **Refund lookup by scan:** printing the ticket number as a barcode on the receipt makes the lookup one scan. Receipt spec, Sprint 2.
5. **Original ticket before a VAT rate change:** handled by the snapshot (VAT bp on the line). No open point; listed so a test covers it.
