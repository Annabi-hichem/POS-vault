---
type: mockup
screen: Checkout
version: V2
status: to validate
validated: 
---
# Mockup: Checkout (and Payment)

> Files next to this note: `Checkout V1.html`, `Checkout V1.1.html`, `Checkout V2.html` (current, direction G3, Checkout **and** Payment), kept side by side, **never overwritten**. Renders of V2: `png/V2-<state>.png` (1366×768, every state) and `png/V2-<state>-1024.png` (six key states at 1024×768; every state was rendered and checked at 1024).
> Static HTML at the till size: designed for **1366×768 touch**, checked at **1024×768**. Built with the `impeccable` skill.
> Open it in a browser. The strip at the top (outside the till) picks the state and the screen size, with a one-line French caption for the shop owner; arrow keys step through the states. `#state=pret&w=1024&clean` opens one state without the strip, at its real pixel size.
> A **validated** mockup is the source of truth for Sprint 5.

## Purpose and user story
- **User / role:** Cashier (and the owner when he is at the till; a logged-in Manager is never prompted, USER-020).
- **Story:** As a cashier with a queue, I want to scan, weigh and tap items and take payment in a few touches on a screen that fits, so that customers don't wait and I don't make mistakes.
- **Requirements / BR:** MVP Scope l.12–15; USER-016, USER-020, USER-021, USER-026, USER-027, USER-050, USER-052; matrix rows `Sale`, `RemoveLine`, `AbandonTicket`, `LineDiscount`, `TicketDiscount`, `ManualWeight`, `Reprint`; BR-006, BR-008; ADR-005 (negative stock warns); ADR-008 §3; Sale finalisation (l.57–89 weighing, failure cases, open point 4 « last ticket »).

## Layout (one pattern for every state)
- **Status bar** (56 px): user and role, « Changer d'utilisateur » (one tap, USER-016), device problems only, day and time, « Menu » (Manager-only entries are not shown to a Cashier, USER-026).
- **Left, the ticket:** « Ticket en cours » with « Remise sur le ticket » and « Annuler le ticket » at the top, away from the pay button. Lines of 64 px: name, detail (« 2 × 1,350 DT », « 0,785 kg × 4,900 DT/kg », « Étiquette balance »), amount. Touching a line opens its actions in place: − / quantity / +, « Remise sur la ligne », « Supprimer la ligne ».
- **Right, the task column:** by default the search field and 12 **quick keys** (3 × 4, same neutral style for every key; a small scale icon marks items sold by weight). Weighing, search and the Manager approval open **in this column**, never as a modal, so the ticket stays visible.
- **Bottom:** the total (50 px figures, readable from the customer's side) and **« Encaisser »**.
- **Touch targets:** every control at least 48 px (V1.1: bar buttons 44 → 48, search clear button 40 → 48).

**Colour, one rule per meaning (V1.1):**
- **Green:** the main action, « Encaisser », only.
- **Red:** what the cashier asked for did not happen (unknown barcode, article refused, wrong PIN, removal refused).
- **Amber:** a device needs attention (printer out of paper, printer not connected, scale not connected, overload, no stable weight). The sale itself is safe. Both printer states stop printing, so they share amber.
- **Neutral:** everything else, **destructive actions included**. « Supprimer la ligne » (red in V1) and « Annuler le ticket » are both neutral; they are protected by placement, undo (« Remettre ») and a confirmation (abandon, not drawn), not by colour.

**Motion:** a newly scanned line arrives with a short background fade and stays marked until the next scan; static under `prefers-reduced-motion`. **No spinner for printing** (V1.1): the till usually can't know when a ticket is printed (below).

**Sound (to specify, not in a static mockup):** a short, distinct **error sound** for an unknown barcode, a refused article and a scale label not recognised; the cashier looks at the goods, not the screen. The beep on a good scan is the scanner's own. No sound for warnings (negative stock).

## Printer status: what the till can know
- Through the Windows spooler, a USB printer usually reports **nothing** (Hardware note, design consequence 3). The default after-sale state is therefore « **Ticket envoyé à l'imprimante** » + « Réimprimer », with no spinner and no "printed" claim.
- « Imprimante : plus de papier » and « Imprimante non connectée » are drawn **only for connections that report status** (network TCP 9100, serial, Epson virtual COM port, direct `usbprint` I/O). Which ones work is the Sprint 2 spike's answer.

## Flows
1. **Main path, scan → pay in ≤ 3 interactions, if Payment commits in one tap:** scan the items (1) → « Encaisser » (2) → one tender on the Payment screen (3). Sale finalisation (l.122–141) now has no separate confirm for a one-tap tender (decision 4), so the main path is 3. **Payment brief:** a one-tap tender (« Compte juste », « 20 DT », « Carte ») commits without a separate confirm; a typed amount keeps « Valider ». Scanner path: the wedge burst works whatever has focus (ADR-008 §4).
2. **Weighed item without a barcode:** quick key (1) → reading appears; when stable, « Ajouter au ticket » (2). **Decision 1 (2026-12-05): one tap**, no automatic add on a stable weight.
3. **No stable weight** (flow l.62–79): unstable reading (« Ajouter » disabled) → after a **timeout** (10 s, assumption) or when the scale is offline, « Saisir le poids à la main » appears, « Code du responsable requis. » (Sprint 1 rule, USER-027). The typed-weight keypad itself is not drawn.
4. **Scale label:** scanned like any barcode; the line shows « Étiquette balance ».
5. **Unknown barcode:** nothing added, red notice with the code, error sound; « Chercher par nom » opens the search; the next scan clears the notice.
6. **Remove a line:** touch the line → « Supprimer la ligne ». No PIN, no confirmation; a neutral notice « Ligne supprimée : … » says it is recorded. **« Remettre » only for a unit line without a discount** (a normal `Sale` re-add; both audit entries stay). A weighed line needs a new stable reading (ADR-008 §3) and a discounted line needed the Manager, so their notice has no « Remettre ».
7. **Ticket discount by a Cashier:** « Remise sur le ticket » → amount (keypad, not drawn) → « Autorisation du responsable » in the right column with the effect, the Manager's name (no list when there is one Manager, USER-021) and the PIN keypad. « Encaisser » is disabled while the approval is open.
8. **After payment:** the change due stays large (« Rendu 2,573 DT ») with « Ticket envoyé à l'imprimante » and « Réimprimer », until the next scan starts a new ticket.

## States (each one shown in the mockup)
| State in the page | Template state |
|---|---|
| Panier vide (with « Dernier ticket … Réimprimer ») | Empty |
| Scan en cours | — |
| Article pesé (decision 1: one tap « Ajouter au ticket ») | — |
| Code-barres inconnu | Error (input) |
| Recherche par nom | — |
| Ligne touchée : quantité, remise, suppression | — |
| Ligne supprimée (unit line, with « Remettre ») | — |
| Remise sur le ticket : code du responsable | — |
| Prêt à encaisser | — |
| Vente enregistrée, ticket envoyé à l'imprimante | Loading (no progress claimed) |
| Imprimante : plus de papier (status-reporting connection only) | Printer out of paper |
| Imprimante non connectée (status-reporting connection only) | Printer offline |
| Balance : en attente de l'article (zéro) | Scale zero (ADR-008 l.23) |
| Balance : poids instable | Scale unstable |
| Balance : pas de poids stable (délai dépassé) → saisie à la main | Scale timeout |
| Balance : surcharge | Scale overload |
| Balance non connectée | Scale offline |
| Ligne pesée supprimée (no « Remettre ») | — |
| Stock négatif (« stock : −1 » in the line detail, no colour, no sound, never blocks) | Warning |
| Article refusé : prix manquant (Sale finalisation l.244) | Error (catalogue) |
| Pas d'autorisation : code PIN incorrect | No permission |
| Erreur : suppression refusée (journal, USER-052) | Error (system) |

- [x] Empty · [x] Loading · [x] Error · [x] Printer out of paper / offline · [x] Scale zero / unstable / timeout / overload / offline · [x] No permission
- [ ] **Offline (no server): not applicable.** The MVP has no server (ADR-001, MVP Scope l.26); the till never shows a network indicator. To revisit with the sync phase.
- **Not drawn** (same patterns): missing VAT code at add (same notice as the missing price, text below); « Étiquette non reconnue » (same notice as an unknown barcode); confirmation of « Annuler le ticket »; the discount amount keypad; the typed-weight keypad; a Manager logged in (no prompt); line discount approval; Windows touch keyboard over the search.

## Assumptions
- **Device status only when something is wrong, and only when the till can know it** (see Printer status). A keyboard-wedge scanner can't report that it is connected either.
- **Negative stock warning:** quiet text on the line only. Without opening stock it would fire on almost every scan, so **recommendation: show it only for products whose stock has been counted** (opening stock or a stock count, MVP Scope l.20).
- **Manual-weight timeout: 10 seconds**, a guess to check at the visit.
- **Manual weight follows the Sprint 1 rule** (Manager override, USER-027, ADR-008 §3); final rule by the Sprint 4 kickoff (Users & Roles open question 2).
- **Quick keys:** 12 keys, set by the Manager (`ProductEdit` holds the quick-key position). Products and prices are plausible examples, not shop 01's list.
- **One Manager** (« Mounir »), so the approval shows no Manager list; cashier « Sami ». Synthetic names and data. Date: Saturday 5 December 2026.
- The last-ticket line on the empty screen answers Sale finalisation open point 4.
- Arabic is out of the MVP; no right-to-left layout yet.

## Open questions and decisions for the product owner
1. **Add a stable weight automatically?** **Décidé 2026-12-05 par le product owner : (a) un tap** « Ajouter au ticket », no automatic add. Reason kept: a reading can be stable while the customer is still adding tomatoes, and a wrong weighed line can't be put back without weighing again.
2. **« Remettre » after removing a unit line:** keep the undo? Recommendation: yes; a mis-tap on « Supprimer » otherwise means finding and rescanning the item.
3. **Confirm « Annuler le ticket »?** Recommendation: yes, an inline « Annuler les 7 lignes ? » with « Oui, annuler » / « Non »; it wipes the whole cart and is the only checkout action with no way back.
4. **Payment inline or on its own screen, and no confirm for one-tap tenders.** Confirm part **decided 2026-12-05 by the product owner: yes**, a one-tap tender (« Compte juste », a banknote, « Carte ») commits the sale with no separate confirm; a typed cash amount keeps its confirm (« Valider »). Placement (right column) still open: first draft of Payment in `05 Design/Directions/`.
5. **Quick keys count and layout:** 12 keys in a 3 × 4 grid at both sizes. Ask the owner how many loose or unbarcoded products he sells.
6. **Negative stock warning only for counted products?** Recommendation: yes (Assumptions).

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
| Checkout.Reprint | Réimprimer | Reprint | no (Sale finalisation l.166) |
| Checkout.Line.Decrease / Increase | Diminuer / Augmenter | Decrease / Increase | yes (accessible names) |
| Checkout.Line.Discount | Remise sur la ligne | Line discount | yes |
| Checkout.Line.Remove | Supprimer la ligne | Remove line | yes |
| Checkout.Line.ScaleLabel | Étiquette balance | Scale label | yes |
| Checkout.Line.Removed | Ligne supprimée : {0} (−{1} DT) | Line removed: {0} (−{1} DT) | yes (V1.1 wording) |
| Checkout.Line.RemovedAudited | Suppression enregistrée au journal. | Removal recorded in the log. | yes |
| Checkout.Line.RemovedWeighed | Suppression enregistrée au journal. Pour la remettre, pesez à nouveau. | Removal recorded in the log. To put it back, weigh it again. | yes (V1.1) |
| Checkout.Line.Restore | Remettre | Put back | yes |
| Checkout.Line.Stock | stock : {0} | stock: {0} | yes (V1.1) |
| Checkout.Error.AuditWrite.Title | Suppression impossible | Can't remove the line | yes |
| Checkout.Error.AuditWrite.Body | Le journal n'a pas pu être enregistré. La ligne reste dans le ticket. Si cela continue, appelez le responsable. | The log couldn't be written. The line stays on the ticket. If this keeps happening, call the manager. | yes |
| Common.Retry | Réessayer | Try again | yes |
| Checkout.Scan.Unknown.Title | Code-barres inconnu : {0} | Unknown barcode: {0} | yes |
| Checkout.Scan.Unknown.Body | Rien n'a été ajouté. Cherchez l'article par son nom. | Nothing was added. Search for the item by name. | yes |
| Checkout.Scan.Unknown.Search | Chercher par nom | Search by name | yes |
| Checkout.Scan.LabelUnknown | Étiquette non reconnue | Label not recognised | no (Hardware note, consequence 5); not drawn |
| Checkout.Item.NoPrice.Title | Article sans prix : {0} | Item has no price: {0} | yes (V1.1) |
| Checkout.Item.NoVat.Title | Article sans taux de TVA : {0} | Item has no VAT rate: {0} | yes (V1.1, not drawn) |
| Checkout.Item.Incomplete.Body | Rien n'a été ajouté. Le responsable doit compléter la fiche de l'article. | Nothing was added. The manager must complete the item's record. | yes (V1.1) |
| Common.Ok | OK | OK | yes |
| Checkout.Search.Placeholder | Chercher un article (nom ou code) | Search an item (name or code) | yes |
| Checkout.Search.Clear | Effacer la recherche | Clear search | yes (accessible name) |
| Checkout.Search.Results | {0} articles. Touchez un article pour l'ajouter ; un article au poids ouvre la pesée. | {0} items. Tap one to add it; an item sold by weight opens the scale. | yes |
| Checkout.QuickKeys.Title | Touches rapides | Quick keys | yes |
| Checkout.Weigh.Prompt | {0} DT/kg · posez l'article sur la balance | {0} DT/kg · put the item on the scale | yes |
| Checkout.Weigh.Zero | En attente de l'article | Waiting for the item | yes (V1.1) |
| Checkout.Weigh.ZeroHint | Posez l'article sur le plateau de la balance. | Put the item on the scale. | yes (V1.1) |
| Checkout.Weigh.Stable | Poids stable | Stable weight | yes |
| Checkout.Weigh.Unstable | Le poids bouge… | The weight is moving… | yes |
| Checkout.Weigh.UnstableHint | Laissez l'article immobile sur le plateau. L'ajout est possible dès que le poids est stable. | Keep the item still on the scale. You can add it once the weight is stable. | yes |
| Checkout.Weigh.Timeout | Pas de poids stable après {0} secondes | No stable weight after {0} seconds | yes (V1.1) |
| Checkout.Weigh.TimeoutHint | Vérifiez que rien ne touche le plateau, ou saisissez le poids lu sur l'afficheur de la balance. | Check nothing touches the scale, or type the weight shown on the scale's display. | yes (V1.1) |
| Checkout.Weigh.Overload | Surcharge | Overload | yes |
| Checkout.Weigh.OverloadHint | Trop lourd pour la balance. Retirez une partie des articles et pesez en deux fois. | Too heavy for the scale. Remove some items and weigh in two goes. | yes |
| Checkout.Weigh.Offline | Balance non connectée | Scale not connected | yes |
| Checkout.Weigh.OfflineHint | Vérifiez le câble et l'alimentation de la balance. La pesée reprend dès qu'elle répond. | Check the scale's cable and power. Weighing resumes as soon as it answers. | yes |
| Checkout.Weigh.Add | Ajouter au ticket | Add to ticket | yes |
| Checkout.Weigh.Manual | Saisir le poids à la main | Enter the weight by hand | yes |
| Checkout.ManagerRequired | Code du responsable requis. | Manager's PIN required. | yes (V1.1 wording) |
| Common.Cancel | Annuler | Cancel | yes |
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
| Checkout.Done.Sent | Ticket envoyé à l'imprimante | Receipt sent to the printer | yes (V1.1, replaces « Impression du ticket… ») |
| Checkout.Done.SentBody | Ticket {0} · vente enregistrée. Rien n'est sorti ? Réimprimez. | Ticket {0} · sale saved. Nothing came out? Reprint. | yes (V1.1) |
| Checkout.Done.PrintFailed | Impression impossible : plus de papier | Can't print: out of paper | **changed** from Sale finalisation l.166 (« Vente enregistrée. Impression impossible : (cause) »): split in a title and the line below |
| Checkout.Done.PrintFailedBody | La vente est bien enregistrée. Changez le rouleau, puis réimprimez. | The sale is saved. Change the roll, then reprint. | yes |
| Checkout.Done.Next | Scannez l'article suivant pour commencer un nouveau ticket. | Scan the next item to start a new ticket. | yes |

## Versions
| Version | Date | Change | Feedback (who) |
|---|---|---|---|
| V1 | 2026-12-05 | First version: 10 walkthrough states for the shop 01 visit + 7 device, error and permission states, at 1366×768 and 1024×768 | — |
| V1.1 | 2026-12-05 | Default after-sale « Ticket envoyé à l'imprimante » (no spinner); printer states only for status-reporting connections. « Remettre » only for unit lines without discount; weighed removal state. Scale zero and timeout → manual weight. Weighing state marked pending decision 1. « ≤ 3 » caption and Payment brief. Negative stock and missing-price states. Error sound. Copy: « Ligne supprimée : … », « Code du responsable requis. », « sam. 5 déc. ». Targets ≥ 48 px. One colour rule per meaning; destructive actions neutral; panel close « × » removed (« Annuler » kept). | Reviewer, via the lead |
