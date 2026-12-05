---
type: mockup
screen: Checkout
version: V1
status: to validate
validated: 
---
# Mockup: Checkout

> Files next to this note: `Checkout V1.html` (V1.1, V2… are added side by side, **never overwritten**).
> Static HTML at the till size: designed for **1366×768 touch**, checked at **1024×768**. Built with the `impeccable` skill.
> Open it in a browser. The strip at the top (outside the till) picks the state and the screen size, with a one-line French caption for the shop owner; arrow keys step through the states. `#state=pret&w=1024&clean` opens one state without the strip, at its real pixel size.
> A **validated** mockup is the source of truth for Sprint 5.

## Purpose and user story
- **User / role:** Cashier (and the owner when he is at the till; a logged-in Manager is never prompted, USER-020).
- **Story:** As a cashier with a queue, I want to scan, weigh and tap items and take payment in a few touches on a screen that fits, so that customers don't wait and I don't make mistakes.
- **Requirements / BR:** MVP Scope l.12–15; USER-016, USER-020, USER-021, USER-026, USER-027, USER-050, USER-052; matrix rows `Sale`, `RemoveLine`, `AbandonTicket`, `LineDiscount`, `TicketDiscount`, `ManualWeight`, `Reprint`; BR-006, BR-008; ADR-008 §3; Sale finalisation (failure cases, open point 4 « last ticket »).

## Layout (one pattern for every state)
- **Status bar** (52 px): user and role, « Changer d'utilisateur » (one tap, USER-016), device problems only, time, « Menu » (Manager-only entries are not shown to a Cashier, USER-026).
- **Left, the ticket:** « Ticket en cours » with « Remise sur le ticket » and « Annuler le ticket » at the top, away from the pay button. Lines of 64 px: name, detail (« 2 × 1,350 DT », « 0,785 kg × 4,900 DT/kg », « Étiquette balance »), amount. Touching a line opens its actions in place: − / quantity / +, « Remise sur la ligne », « Supprimer la ligne ».
- **Right, the task column:** by default the search field and 12 **quick keys** (3 × 4, same neutral style for every key; a small scale icon marks items sold by weight). Weighing, search and the Manager approval open **in this column**, never as a modal, so the ticket stays visible.
- **Bottom:** the total (50 px figures, readable from the customer's side) and **« Encaisser »**, the only coloured control on the screen.

Colour: neutral warm greys; green only for « Encaisser »; red only for errors and destructive actions; amber only for warnings. No colour per category. Motion: a newly scanned line arrives with a short background fade and stays marked until the next scan; a spinner only while the printer is really printing; both are static under `prefers-reduced-motion`.

## Flows
1. **Main path, scan → pay in 3 interactions:** scan the items (1) → « Encaisser » (2) → one tender button on the Payment screen, e.g. « 20 DT » or « Carte » (3), which commits and prints. The third step belongs to the **Payment** mockup, which must keep it to one tap for a common tender. Scanner path: the wedge burst works whatever has focus (ADR-008 §4).
2. **Weighed item without a barcode:** quick key (1) → the scale reading appears; when stable, « Ajouter au ticket » (2).
3. **Scale label:** scanned like any barcode; the line shows « Étiquette balance ».
4. **Unknown barcode:** nothing added, red notice with the code; « Chercher par nom » opens the search; the next scan clears the notice.
5. **Remove a line:** touch the line → « Supprimer la ligne ». No PIN, no confirmation; a neutral notice says it is recorded, with « Remettre » to undo (undo is a normal `Sale` re-add; both entries stay in the audit log).
6. **Ticket discount by a Cashier:** « Remise sur le ticket » → amount (keypad, not drawn in V1) → « Autorisation du responsable » in the right column with the effect (« Remise de 0,500 DT sur le ticket », total before → after), the Manager's name (no list when there is one Manager, USER-021) and the PIN keypad. « Encaisser » is disabled while the approval is open.
7. **After payment:** the change due stays large (« Rendu 2,573 DT ») with the print status, until the next scan starts a new ticket.

## States (each one shown in the mockup)
| State in the page | Template state |
|---|---|
| Panier vide (with « Dernier ticket … Réimprimer ») | Empty |
| Scan en cours | — |
| Article pesé (balance stable) | — |
| Code-barres inconnu | Error (input) |
| Recherche par nom | — |
| Ligne touchée : quantité, remise, suppression | — |
| Ligne supprimée (sans PIN, notée au journal) | — |
| Remise sur le ticket : code du responsable | — |
| Prêt à encaisser | — |
| Vente enregistrée, impression en cours | Loading |
| Imprimante : plus de papier | Printer out of paper |
| Imprimante non connectée | Printer offline |
| Balance : poids instable / surcharge / non connectée | Scale unstable / overload / offline |
| Pas d'autorisation : code PIN incorrect | No permission |
| Erreur : suppression refusée (journal, USER-052) | Error (system) |

- [x] Empty · [x] Loading · [x] Error · [x] Printer out of paper / offline · [x] Scale unstable / overload / offline · [x] No permission
- [ ] **Offline (no server): not applicable.** The MVP has no server (ADR-001, MVP Scope l.26); the till never shows a network indicator. To revisit with the sync phase.
- Not drawn in V1 (same patterns, listed so nothing is forgotten): « Étiquette non reconnue » (same notice as an unknown barcode); confirmation of « Annuler le ticket »; the discount amount keypad; a Manager logged in (no prompt); line discount approval; Windows touch keyboard over the search.

## Assumptions
- **Device status only when something is wrong.** A keyboard-wedge scanner can't report that it is connected, and a USB printer behind the spooler often can't report status (Hardware note, consequence 3), so a permanent « prêt » would sometimes lie. The bar stays empty when all is well.
- **Stable weight needs one tap to add** (« Ajouter au ticket »). Interview 01 says the owner « attend que la pesée ajoute le produit au ticket »: automatic adding on a stable reading is decision 1 below.
- **Manual weight follows the Sprint 1 rule** (Manager override, USER-027, ADR-008 §3); final rule by the Sprint 4 kickoff (Users & Roles open question 2).
- **Quick keys:** 12 keys, set by the Manager (`ProductEdit` holds the quick-key position). The products and prices are plausible examples, not shop 01's list.
- **One Manager** (« Mounir »), so the approval shows no Manager list; cashier « Sami ». Synthetic names and data.
- The last-ticket line on the empty screen answers Sale finalisation open point 4 (after a restart, the cashier sees whether the last sale exists before rescanning).
- Arabic is out of the MVP; no right-to-left layout yet.

## Open questions and decisions for the product owner
1. **Add a stable weight automatically?** Options: (a) one tap « Ajouter au ticket » (V1); (b) add as soon as the reading is stable. Recommendation: (a) for V1 and ask the owner at the visit: a reading can be stable while the customer is still adding tomatoes, and removing a wrong line is an audited void; one tap costs less.
2. **« Remettre » after removing a line:** keep the undo? Recommendation: yes; a mis-tap on « Supprimer » otherwise means finding and rescanning the item.
3. **Confirm « Annuler le ticket »?** Recommendation: yes, an inline « Annuler les 7 lignes ? » with « Oui, annuler » / « Non »; it wipes the whole cart and is the only checkout action with no way back.
4. **Payment inline or on its own screen?** The 3-interaction budget holds either way if the Payment screen commits with one tender tap. Recommendation: design Payment next, in the right column (same pattern), so the ticket stays visible to the customer.
5. **Quick keys count and layout:** 12 keys in a 3 × 4 grid at both sizes. Ask the owner how many loose products he sells by weight or without a barcode; more than 12 needs pages or a second row of categories (but not colour-coded).

## Texts (resource files)
| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Checkout.Bar.SwitchUser | Changer d'utilisateur | Switch user | no (USER-016) |
| Checkout.Bar.Menu | Menu | Menu | yes |
| Checkout.Bar.RoleCashier | Caissier | Cashier | yes |
| Checkout.Device.PrinterOutOfPaper | Imprimante : plus de papier | Printer: out of paper | yes |
| Checkout.Device.PrinterOffline | Imprimante non connectée | Printer not connected | yes |
| Checkout.Device.ScaleOffline | Balance non connectée | Scale not connected | yes |
| Checkout.Cart.Title | Ticket en cours | Current ticket | yes |
| Checkout.Cart.TicketDiscount | Remise sur le ticket | Ticket discount | yes |
| Checkout.Cart.Abandon | Annuler le ticket | Cancel ticket | yes |
| Checkout.Cart.Empty.Title | Scannez un article | Scan an item | yes |
| Checkout.Cart.Empty.Hint | ou touchez une touche rapide. | or tap a quick key. | yes |
| Checkout.Cart.LastTicket | Dernier ticket {0} · {1} DT · {2} | Last ticket {0} · {1} DT · {2} | yes |
| Checkout.Cart.NotPrinted | Ticket {0} non imprimé · {1} DT | Ticket {0} not printed · {1} DT | yes |
| Checkout.Reprint | Réimprimer | Reprint | no (Sale finalisation l.142) |
| Checkout.Line.Decrease / Increase | Diminuer / Augmenter | Decrease / Increase | yes (accessible names) |
| Checkout.Line.Discount | Remise sur la ligne | Line discount | yes |
| Checkout.Line.Remove | Supprimer la ligne | Remove line | yes |
| Checkout.Line.ScaleLabel | Étiquette balance | Scale label | yes |
| Checkout.Line.Removed | {0} supprimé (−{1} DT) | {0} removed (−{1} DT) | yes |
| Checkout.Line.RemovedAudited | Suppression enregistrée au journal. | Removal recorded in the log. | yes |
| Checkout.Line.Restore | Remettre | Put back | yes |
| Checkout.Error.AuditWrite.Title | Suppression impossible | Can't remove the line | yes |
| Checkout.Error.AuditWrite.Body | Le journal n'a pas pu être enregistré. La ligne reste dans le ticket. Si cela continue, appelez le responsable. | The log couldn't be written. The line stays on the ticket. If this keeps happening, call the manager. | yes |
| Common.Retry | Réessayer | Try again | yes |
| Checkout.Scan.Unknown.Title | Code-barres inconnu : {0} | Unknown barcode: {0} | yes |
| Checkout.Scan.Unknown.Body | Rien n'a été ajouté. Cherchez l'article par son nom. | Nothing was added. Search for the item by name. | yes |
| Checkout.Scan.Unknown.Search | Chercher par nom | Search by name | yes |
| Checkout.Scan.LabelUnknown | Étiquette non reconnue | Label not recognised | no (Hardware note, consequence 5); not drawn |
| Common.Ok | OK | OK | yes |
| Checkout.Search.Placeholder | Chercher un article (nom ou code) | Search an item (name or code) | yes |
| Checkout.Search.Results | {0} articles. Touchez un article pour l'ajouter ; un article au poids ouvre la pesée. | {0} items. Tap one to add it; an item sold by weight opens the scale. | yes |
| Checkout.QuickKeys.Title | Touches rapides | Quick keys | yes |
| Checkout.Weigh.Prompt | {0} DT/kg · posez l'article sur la balance | {0} DT/kg · put the item on the scale | yes |
| Checkout.Weigh.Stable | Poids stable | Stable weight | yes |
| Checkout.Weigh.Unstable | Le poids bouge… | The weight is moving… | yes |
| Checkout.Weigh.UnstableHint | Laissez l'article immobile sur le plateau. L'ajout est possible dès que le poids est stable. | Keep the item still on the scale. You can add it once the weight is stable. | yes |
| Checkout.Weigh.Overload | Surcharge | Overload | yes |
| Checkout.Weigh.OverloadHint | Trop lourd pour la balance. Retirez une partie des articles et pesez en deux fois. | Too heavy for the scale. Remove some items and weigh in two goes. | yes |
| Checkout.Weigh.Offline | Balance non connectée | Scale not connected | yes |
| Checkout.Weigh.OfflineHint | Vérifiez le câble et l'alimentation de la balance. La pesée reprend dès qu'elle répond. | Check the scale's cable and power. Weighing resumes as soon as it answers. | yes |
| Checkout.Weigh.Add | Ajouter au ticket | Add to ticket | yes |
| Checkout.Weigh.Manual | Saisir le poids à la main | Enter the weight by hand | yes |
| Checkout.Weigh.ManualNeedsManager | Demande le code du responsable. | Needs the manager's PIN. | yes |
| Common.Cancel / Close | Annuler / Fermer | Cancel / Close | yes |
| Override.Title | Autorisation du responsable | Manager approval | no (USER-021) |
| Override.Effect.TicketDiscount | Remise de {0} DT sur le ticket | {0} DT discount on the ticket | yes (USER-021 gives « Remise 0,500 DT sur Sucre 1 kg » for a line) |
| Override.Effect.Totals | Total {0} DT → {1} DT · demandée par {2} | Total {0} DT → {1} DT · asked by {2} | yes |
| Override.Manager | Responsable : {0} | Manager: {0} | yes |
| Override.PinPlaceholder | Code PIN (4 à 6 chiffres) | PIN (4 to 6 digits) | yes |
| Override.WrongPin | Code PIN incorrect. | Wrong PIN. | no (USER-010) |
| Override.Confirm | Valider | Confirm | yes |
| Checkout.Total | Total | Total | yes |
| Checkout.Subtotal | Sous-total {0} DT · Remise sur le ticket −{1} DT | Subtotal {0} DT · Ticket discount −{1} DT | yes |
| Checkout.Lines | {0} lignes | {0} lines | yes |
| Checkout.NoItems | Aucun article | No items | yes |
| Checkout.Pay | Encaisser | Take payment | yes |
| Checkout.Done.Change | Rendu | Change | yes |
| Checkout.Done.Received | Espèces reçues {0} DT · Total {1} DT | Cash received {0} DT · Total {1} DT | yes |
| Checkout.Done.Printing | Impression du ticket… | Printing the receipt… | yes |
| Checkout.Done.Saved | Ticket {0} · vente enregistrée | Ticket {0} · sale saved | yes |
| Checkout.Done.PrintFailed | Impression impossible : plus de papier | Can't print: out of paper | **changed** from Sale finalisation l.142 (« Vente enregistrée. Impression impossible : (cause) »): split in a title and the line below |
| Checkout.Done.PrintFailedBody | La vente est bien enregistrée. Changez le rouleau, puis réimprimez. | The sale is saved. Change the roll, then reprint. | yes |
| Checkout.Done.Next | Scannez l'article suivant pour commencer un nouveau ticket. | Scan the next item to start a new ticket. | yes |

## Versions
| Version | Date | Change | Feedback (who) |
|---|---|---|---|
| V1 | 2026-12-05 | First version: 10 walkthrough states for the shop 01 visit + 7 device, error and permission states, at 1366×768 and 1024×768 | — |
