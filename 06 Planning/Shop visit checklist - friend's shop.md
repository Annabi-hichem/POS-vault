---
type: checklist
status: proposed
created: 2026-12-20
visit: 2027-01-10
---
# Shop visit checklist: the friend's shop (demo + discovery)

*Lead, 2026-12-20, from the [[Interview guide]] (« Vérifications sur place », shop 01 questions). Purpose: install the demo on the PC the shop will use, and collect every fact the beta is planned from ([[Sprint 3]]). Questions to ask are in French, word for word; note answers as said. Copy the results into `08 Meetings/` as an interview note.*

## Before leaving
- [ ] **By phone, a few days before:** « Sur le PC de la caisse : Paramètres → Système → Informations. Que disent « Édition » (Windows 10 ou 11) et « Type du système » (32 ou 64 bits) ? Et dans Paramètres → Système → Écran : la « Résolution d'affichage » et la « Mise à l'échelle » (100 %, 125 %, 150 %) ? » *Why: the demo zip runs only on 64-bit Windows; a 32-bit PC must be known before the trip. On Windows 10 the WebView2 component may be missing: bring its installer on the key.*
- [ ] The demo zip on a USB key, and the « Comment tester » sheet printed. *A zip copied from a USB key carries no "downloaded from the internet" mark, so SmartScreen stays quiet; a zip downloaded from a link does not, and the sheet covers that case.*
- [ ] On the key too: the WebView2 Evergreen **x64 standalone** installer (Microsoft; not the small bootstrapper, which needs internet), in case the till says « WebView2 manquant ».
- [ ] Phone charged (photos); a tape measure (paper width).

## 1. The shop (required)
- [ ] Type of shop, number of tills, who works at the till.
- [ ] **On-site consumption, what is seen:** chairs or tables, a standing counter, a coffee corner, a coffee machine for customers. *Why: it decides whether the shop falls under NACEF ([[Shop sign-up checklist]]).*

## 2. How sales are recorded today (required: the beta runs alongside it)
- [ ] « Comment enregistrez-vous vos ventes aujourd'hui : cahier, caisse, logiciel ? Lequel ? » Tool name, plus a photo of its « À propos » screen.
- [ ] « Comment se passe la clôture de la journée ? Que donnez-vous à votre comptable ? »
- [ ] **Product export:** can the tool export its products (Excel, CSV)? Try it on site and take the file home, with their OK.
- [ ] Number of products; how many are sold by weight; names in French, Arabic or both (photo of the product list); how often prices change.
- [ ] Photo of a receipt the current tool prints (hide any customer data).

## 3. Printer (required)
- [ ] Plate photo (brand, model).
- [ ] **Self-test page:** hold FEED while switching on, then photograph the page (emulation, code pages, columns).
- [ ] Paper width (measure: 58 or 80 mm); cutter yes/no.
- [ ] **Photo of its back:** USB / network / serial ports, and **is a cash drawer plugged into the RJ11 port**?
- [ ] On the PC: Settings > Printers. Screenshot: is the printer listed, under what driver name?

## 4. Cash drawer
- [ ] Brand and model (photo). Plugged into the printer (RJ11), USB, or not plugged in?
- [ ] « S'ouvre-t-il tout seul à l'encaissement, ou avec une clé ? »

## 5. Scale (required)
- [ ] Plate photo (brand, model) and the metrology sticker; ports on the back; Wi-Fi confirmed.
- [ ] **3 to 5 labels photographed next to the scale's display** (weight and price visible), and **take 3 printed labels home**.
- [ ] « Quand un prix change, qui le modifie sur la balance, et comment ? » Note the scale software, and on which PC it runs.

## 6. Scanner
- [ ] Brand and model.
- [ ] **Notepad test:** scan a known EAN barcode and a scale label into Notepad on the shop PC, then photograph the result. A correct number means keyboard mode works; garbled or missing digits mean the scanner's mode needs changing.

## 7. Till PC and power
- [ ] Windows version and edition, keyboard layout, free USB ports, Ethernet port.
- [ ] **Screen:** size, resolution and scale (Paramètres → Système → Écran), touch or not. *Why: the till's layout is checked at given window sizes (rehearsal 2026-12-21).*
- [ ] « Le PC de la caisse a-t-il Internet ? Comment : box, partage du téléphone ? » *Why: a future installer downloads WebView2 at setup, and updates need a source ([[Sprint 3]] B5, B6).*
- [ ] « Les coupures d'électricité : à quelle fréquence ? Que faites-vous à la caisse ? » Is there a UPS?
- [ ] **Install the demo** (sheet steps): unzip, SmartScreen « Exécuter quand même », start `Millime démo.cmd`. Do one sale: scan, pay in cash, check that the receipt shows in the « Imprimante simulée » window. Note anything that fails, and where the crash log is.

## 8. Agree with the friend
- [ ] The one-page beta note: beta with no warranty, their data stays theirs, **their current method stays the legal record**, and the Z total is copied into it each day.
- [ ] Who they call when the till fails, and the written fallback beside the till.
- [ ] When to come back to install the beta.
