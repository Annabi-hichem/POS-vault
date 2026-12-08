---
type: mockup
screen: Login (PIN) and users
version: V1.3
status: draft
validated: 
---
# Mockup: Login (PIN) and users

> Files next to this note: `Login V1.3.html` (**current**, 52 states, 2026-12-08), `Login V1.2.html` (kept, 52 states), `Login V1.1.html` (kept, 50 states) and `Login V1.html` (kept, 36 states). **V1.3** = V1.2 plus the product owner's decisions of 2026-12-08 and the reviewer's final recheck (§ Changes in V1.3); its PNGs are `V1.3-install-magasin` and `V1.3-reauth-bloque` (each with `-1024`), the only two states it redraws; every other V1.3 state is as in V1.2. PNGs of V1.2: `V1.2-<state>.png` and `V1.2-<state>-1024.png` for the 12 states V1.2 changed or added (`erreur`, `erreur-ticket`, `menu`, `secours-faux`, `secours-nouveau`, `secours-papier`, `secours-retaper`, `secours-pin`, `install-magasin`, `auto-4`, `auto-4-court`, `auto-bloque`); every other state is unchanged from `V1.1-<state>.png`. V1.2 was edited in place on 2026-12-07 after the reviewer's recheck (§ Changes in V1.2, recheck), since it wasn't validated. `V1-…` are V1's. **Never overwritten**: the next version is a new file.
> Static HTML at the till size: designed for **1366×768 touch**, checked at **1024×768**. Built with the `impeccable` skill, direction **G3** (reference: `Mockups/Checkout/Checkout V2.3.html`, validated 2026-12-06).
> **Open it:** the strip at the top (outside the till) picks the state, grouped Connexion / Code PIN / Code de secours / Installation / Utilisateurs / Autorisation, and the screen size, with a one-line French caption for the shop owner; arrow keys step through. `#state=pin&w=1024&clean` opens one state without the strip at its real pixel size. `#audit` opens a review-only page that renders every state at both sizes and measures them with Rubik loaded.
> Source: [[Users & Roles]] **v0.4** (requirement IDs below), [[ADR-012 Users roles and permissions]] (accepted 2026-12-06; §8 recovery code still open until Sprint 8), [[ADR-013 Shop fiscal settings]] §2b and §5 (first run).
> **What is asked of the product owner: "direction and decisions OK"**, not `validated`. The spec re-validates Login and PIN, Recovery code and the restore guard at the **Sprint 8 kickoff**, after interviews 02–03; the mockup is validated then, as the source of truth for Sprint 8.

## Purpose and user story
- **User / role:** everyone at login and in the Checkout menu; the Manager for the users screen, the recovery code and first run; a Cashier and a Manager in the approval prompt.
- **Stories:**
  - As a cashier starting my shift, I want to tap my name and type my PIN, so that the till knows who sells, in two moves.
  - As the owner, I want to add, reset and deactivate staff accounts in a minute, so that nobody shares my PIN.
  - As the only Manager who forgot my PIN, I want a way back in that doesn't need the vendor, so that the shop can open.
- **Requirements covered:**
  - USER-001, 002, 003, 004, 005, 006, 010, 011, 012, 013, 015, 016 (the switch), 017, 021, 024, 028, 040, 042, 043, 045 (text), 046, 052 (applied to login and user changes), with ADR-012 §4, §5, §8 and ADR-013 §2b, §5.
  - **USER-014 (change my own PIN), for every role:** Checkout menu → « Changer mon code PIN » (`menu`, `mon-code`, `mon-code-2`). A second entry stays on the Manager's own sheet in « Utilisateurs » (`moi`). V1 only had the second one, so a Cashier could not change their PIN: V1's coverage claim was wrong.
  - **USER-026, in part:** the Checkout menu as a Cashier sees it (`menu`), with no Manager-only entry. The Manager's menu belongs to the next Checkout version.
- **Not covered here** (and where they go):
  - USER-007, 020, 022, 023, 025, 027, 029, 050, 051, 053–055: domain rules or other screens (Checkout, Close/Z).
  - USER-016, logout refused with an open cart: a notice in the **Checkout** ticket slot (next Checkout version). On this screen the cart line says the ticket is kept.
  - USER-041, restore when the database fails its startup check: the **Backup and restore** and **Startup failure** screens (Sprint 8, not in the inventory yet, Team review #49). Here only the entry point « Restaurer une sauvegarde » on first run (ADR-012 §8, open point "restore onto a new PC"), and the route from `erreur` to Startup failure through « Redémarrer Millime » and the startup probe (Q10, S13). Startup failure shows the cause; it offers a restore only when the database itself fails, not when the disk can't be written.
  - USER-044, issue a new recovery code from the settings: **Settings** screen.
  - USER-047, USER-056: no UI. They are audit entries; the captions and § Audit entries say when they are written.

## Layout (one pattern, the checkout's)
- **Status bar** (60 px), as in Checkout: logo, the logged-in user's pill (only once someone is logged in; **not a button**), device problems only, date and time. « Retour à la caisse » on the users and « Mon code PIN » screens. Nothing at login that the till can't know.
- **Left panel** (the ticket's place): who and why.
  - At login, one **tile per active user**, **name only** (no role), up to 2 lines, never cut by « … » (3 columns at 1366, 2 at 1024; 112 / 100 px high). The selected tile shows an ink disc with a check in place of the initial.
  - On the users screen, the list. On the recovery, first-run and « Mon code PIN » screens, the explanation.
- **Right column** (the checkout's task column, 500 / 380 px): the task. **One PIN component everywhere** (login, change my PIN, re-check, provisional PIN, first run, recovery → new PIN):
  - a title row of fixed height (64 px), then a hint slot of fixed height;
  - the masked field, then a message slot of fixed height (**72 px**, 3 lines at 18 px, line-height 1.3);
  - the 3 × 4 keypad (Effacer · 0 · Valider), then a fixed foot (« Code PIN oublié ? »).
  - Result: **the keypad keeps one rectangle in all 18 PIN states** (audit: 867,373 466 × 298 at 1366; 645,397 346 × 274 at 1024).
- **Lockbox:** a lock replaces the field, the message and the keypad in the same rectangle (login, recovery, in session, approval). It shows « Trop d'essais. / Réessayez dans 5 minutes. / … jusqu'à » and the end time.
- **Recovery code keypad:** only the **32 symbols that exist** (2–9 and A–Z without I and O, ADR-012 §8), 8 columns at 1366, 6 at 1024, keys 51 × 80 / 51 × 66 px. It keeps one rectangle in all 5 code states.
- **Approval prompt** (Q8a): Checkout V2.3's sheet, made **taller**: it covers the side column **and the pay slot** below it (`.side.tall`, grid rows 2–3). The pay slot is empty during any task (Checkout V2.3 rule, Checkout.md l.82), so nothing is hidden. It buys two things, measured at 1024:
  - room for **two Managers**: in V2.3's size the effect lines take 3 lines (73 px), and with the Manager list the keypad gets 195 px (`auto-liste`) or 177 px (`auto-bloque`) for the 216 px that four 48 px rows need, so the keys spill out of the sheet;
  - the 72 px message slot, so the 4th-try warning is the same sentence as at login.
  - Option (b), V2.3's size with a fixed 2-line slot and a short warning, is drawn as `auto-4-court`: it fits **one** Manager (keys 110 × 51 at 1024), not two.
- **Checkout menu** (Q8b): the menu is not a task, and V2.3 drew no menu sheet. It is drawn over a cart **with items**, covering the side column and the pay slot: **« Encaisser » is hidden while the menu is open**, and « Fermer » brings it back.
- **User sheet notice slot:** a fixed 72 px slot just above « Enregistrer ». A failed save shows there and nothing above it moves; empty, it takes no room.

**Colour, one rule per meaning (UI-UX Principles):**
- **Blue** stays on G3's surfaces: ground wash, logo tile, the logged-in user's avatar, the total card (Checkout states). **User tiles and list initials are neutral**: they are controls, and blue never sits on a control.
- **Selected** = 2 px ink edge + check (tiles: the check replaces the initial; list row; role and regime choices), never a colour.
- **Green** = the one action that moves forward: « Valider », « Enregistrer », « Suivant : code provisoire », « J'ai recopié le code ». One per screen. It is absent, not greyed, when nothing can move forward:
  - « Suivant » before a free name and a role;
  - « Enregistrer » before a change;
  - first-run step 3 before a VAT regime is chosen.
  - Exception kept from Checkout V2.3: the keypad's « Valider » is shown disabled under 4 digits, because the key must keep its cell.
- **Red** = what the user asked for did not happen: wrong PIN, too simple, codes differ, name taken, wrong recovery code, the moment of a lockout. A red **edge** only when the field's content is the cause. « Connexion impossible : la caisse n'arrive pas à enregistrer… » and « Modification non enregistrée… » are a red message with no red edge. « Redémarrer Millime » is a neutral button: it is a way out, not the action that moves the sale forward.
- **Amber** = a device: printer out of paper while printing the recovery code.
- **Neutral:** everything else: « Désactiver » (protected by an inline confirmation, not by colour), the scan notice, a lock seen later.

**Motion:** none on these screens. No shake on a wrong PIN, no ticking countdown: a lock shows its **end time** (« jusqu'à 10:47 »), which is static and true. The approval and menu sheets keep Checkout V2.3's rise; none under `prefers-reduced-motion`.

## Flows
1. **Login (main path):** tap your name (1) → type the PIN → « Valider » (2). Physical keyboard: digits, then Enter. With **one active user** (the owner alone, spec case (a)), the name is preselected: PIN, then « Valider » (USER-003).
   - **The till can't write** (`erreur`, `erreur-ticket`; full disk, read-only folder): the login is refused and the message is **the same for a right and a wrong PIN**, « Connexion impossible : la caisse n'arrive pas à enregistrer. Redémarrez Millime. », with a **« Redémarrer Millime »** button in the foot (in place of « Code PIN oublié ? », which would fail the same way). The app restarts itself; at start the probe checks it can write, and if it can't, **Startup failure shows the cause** (Q10).
   - On the switch screen, the cart line says the kept ticket **will be lost** on restart: the open cart lives only in memory (ADR-011 l.24), and it couldn't be paid anyway, since paying writes to the same disk.
   - A later try by the same user before a restart shows the same sentence with the end time (`Login.AuditFailed.Until`, not drawn; Q10 says why the end time is there).
   - **The same rule at all four PIN checks** (V1.3, reviewer finding 3; [[ADR-012 Users roles and permissions]] §6 note): login, the approval prompt, the « Utilisateurs » re-check and change-my-PIN. A PIN whose resulting write can't be stored ends **exactly like a wrong PIN whose count can't be stored**: the same text and the same in-memory lock. At login the text is `Login.AuditFailed`; in session (approval prompt, re-check, change-my-PIN) it is **one text, `Override.AuditFailed`**, in the PIN message slot. No new state: it takes the place of `Login.AuditFailed` in `erreur`'s pattern, without the restart button (in session a restart would drop the open cart; the sale's own write failure is Checkout's, [[Sale finalisation]] "Database write fails").
2. **Wrong PIN:** the field clears, red edge, « Code PIN incorrect. » (USER-010).
   - At the **4th** wrong PIN in a row: « Code PIN incorrect. Il vous reste 1 essai avant un blocage de 5 minutes. » (Q1).
   - At the **5th**, the lockbox: « Trop d'essais. Réessayez dans 5 minutes. Connexion bloquée jusqu'à 10:47 ». The tile shows a lock and « jusqu'à 10:47 »; other users log in normally (USER-015). Tapping the locked user later shows the end time, without red.
   - **Only one active user** (`bloque-seul`): no line about "the others".
   - **No button lifts a lock** (Q3). A lock ends at its end time, or earlier in two cases:
     - **the only Manager, with the recovery code** (« Code PIN oublié ? » stays visible during every login lock), **once the new PIN is stored** (Flow 8, step 5; not when the code is accepted). This **is** a way around the lock, and it is acceptable **because** the code has about 60 bits, so its own 5-try limit (USER-046) leaves no chance of guessing it. That figure is ADR-012 §8's recommendation, and §8 stays open until Sprint 8 (Q3);
     - **a PIN reset by a Manager** (USER-017): the lock protects the old PIN, and the reset kills that PIN.
     - Both **decided 2026-12-08** (Q3, S1) by the product owner's acceptance of the [[ADR-012 Users roles and permissions]] §5 note.
3. **Scanner at login** (proposed rule, S11): a keyboard-wedge burst on a login, PIN or prompt screen is **ignored**:
   - a burst counts as a scan only if it is **longer than 6 characters** and ends with Enter. A PIN is 6 digits at most, and EAN-8 is the shortest common barcode, so a PIN typed fast on a numpad then Enter stays a PIN;
   - its digits never enter the field and it never counts as a PIN attempt;
   - one neutral line: « Code-barres ignoré. Connectez-vous avant de scanner. » in the message slot **on login screens** (`scan`, `Login.ScanIgnored`);
   - **on in-session screens** (approval prompt, change-my-PIN, the « Utilisateurs » re-check) « Connectez-vous » is false, since someone is logged in: « Code-barres ignoré pendant la saisie du code. » (`Login.ScanIgnoredInSession`, not drawn). Where it shows follows Checkout's rule "a scan error in the ticket" (Checkout.md l.83): in the **ticket's notice slot** on the approval prompt, so it never replaces a 4th-try warning in the PIN slot; in the PIN component's message slot on change-my-PIN and the re-check, which show no ticket;
   - digits already typed stay.
   - **Limit:** a scanned code of **6 characters or fewer** reads as typed digits and **does count as a PIN attempt** (ADR-008 §4 note l.46). Serial mode avoids it.
   - Source: **ADR-008 §4 note of 2026-12-07** (proposed); §4 itself describes only the checkout page's listener.
4. **Provisional PIN (USER-013):** after a creation or a reset, the first login asks for a new PIN before any other screen: new PIN (rule stated up front) → same PIN again.
   - « 1234 » or « 0000 » is refused at the first step (USER-011).
   - Two different codes send you back to the first step, with nothing saved.
   - **« Annuler »** goes back to the login screen, **not logged in**; the other tiles stay usable throughout.
5. **Change my PIN (USER-014), any role:** Checkout « Menu » → « Mon compte » → « Changer mon code PIN » (or a Manager's own sheet in « Utilisateurs ») → current PIN (it counts toward the lockout) → « Choisissez votre nouveau code. » → same code again. The cart stays at the till.
6. **Lock while logged in** (`bloque-connecte`, `reauth-bloque`): 5 wrong PINs while changing your own PIN or re-opening « Utilisateurs » → the lockbox says « Votre code est refusé jusqu'à 10:47 », then « La vente continue : seules les actions qui demandent votre code attendent. » and « Retour à la caisse ». **Q7 decided 2026-12-08, option (c):**
   - **a Cashier, or the only active user,** stays logged in for sales; actions that need their PIN wait until the end time (`bloque-connecte`, Sami);
   - **a Manager while another active user exists** goes to the switch screen, ticket kept: « Code de Mounir refusé jusqu'à 10:47. Par sécurité, la caisse revient au changement d'utilisateur. » in red in the task column, Mounir's tile locked, the others free (`reauth-bloque`, redrawn in V1.3).
7. **Switch user (USER-016):** from Checkout, « Changer d'utilisateur » (one tap) → this screen with the cart line « Ticket en cours gardé : 7 lignes · 17,927 DT. Il sera encaissé au nom de la personne connectée au moment du paiement. » → name → PIN.
   - **The user who switched must type their PIN too** (Q4).
   - This is **not a logout**: see § Audit entries.
8. **Forgotten PIN (USER-017, 042):**
   - A Cashier is told to ask a Manager, nothing else.
   - A Manager when another Manager is active: « Un autre responsable peut réinitialiser votre code » (not drawn).
   - The only active Manager uses the recovery code. **Order (S17, recheck):**
     1. a wrong code **empties the field**, as a wrong PIN does; « Retour » empties it too (`secours-faux`). **Code accepted.** A login lock does **not** end here (V1.3, reviewer finding 1);
     2. **a new recovery code shown once and sent to the printer** (USER-043, `secours-nouveau`, `secours-papier`), with « Code accepté. L'ancien code marche encore : celui-ci le remplacera quand vous l'aurez retapé. » and « Le papier de caisse s'efface avec le temps : recopiez le code à la main. »;
     3. « J'ai recopié le code » → **type it back from paper** (`secours-retaper`, as at first run, spec gap S4);
     4. only then the till **swaps the hash in `till.json` in one step** (temp file, then rename): the new code works, the old one is dead;
     5. **new PIN twice** (`secours-pin`), then logged in. **This is the "successful recovery":** the new PIN is stored, and **the lock ends in that same transaction** ([[ADR-012 Users roles and permissions]] §5 note, S1).
   - **The old code stays valid until step 4**, so a power cut or « Annuler » before it leaves the Manager with the code on their paper: nobody is locked out for good. « Annuler » at step 5 leaves the new code valid, the PIN unchanged **and the lock in place** until its end time. Nobody is logged in before step 5 (no user pill on steps 2–4).
9. **First run (USER-002, 040; ADR-012 §1, ADR-013 §2b, §5), three steps « sur 3 »:**
   1. **Premier responsable:** name and PIN (twice). « Restaurer une sauvegarde » sits beside it (ADR-012 §8).
   2. **Code de secours:** shown once → « J'ai recopié le code » (no printer is set up yet at install, the usual case) → typed back from paper. A mismatch keeps setup open and offers « Revoir le code ». **The code's hash stays in memory until the end of setup:** `till.json` is written **once, last**, when step 3 ends (temp name, flush, rename; [[ADR-009 Local database and backup]] §1 note l.22). So a setup cut **anywhere before its end** (step 2 or step 3) leaves no `till.json` and **starts again from step 1, with a new code**; its partial database is set aside (same note). S6.
   3. **Le magasin:** done by the **just-created Manager, logged in** (the store profile's `CreatedById` is that Manager, ADR-013 §5).
      - Fields (V1.3): name, address, tax ID, phone (optional), store code, till code, in the receipt header's order (name, address, « MF : … », « Tél. : … »). **No trade-register field** (product owner decision 2026-12-08, RC/RNE option (b); [[Receipts & Printing]] v0.7 RCPT-010): the matricule fiscal identifies the shop.
      - **The VAT regime has no default**: first run doesn't end without it (ADR-013 §2b).
      - **Name, address and matricule fiscal block the opening of a sales session, not the end of first run** (ADR-013 §2a l.63). The step says so in one line (`Setup.Shop.Required`).
      - The store and till codes print **inside the ticket number**, not in the header (`Setup.Shop.Codes`).
      - **A cut during step 3** restarts setup from step 1 with a new recovery code (`till.json` is written only when step 3 ends; S6).
      - Example matricule fiscal: `1234567A/A/M/000`, 13 characters without the slashes: 7 digits, key, VAT code, category, 3-digit establishment ([[Legal & Fiscal Compliance]] l.151, structure 🟡; separators still ⚠️). V1.2 showed `1234567/A/M/000`, which has 12.
      - This step is a **placeholder**: its fields and checks belong to the **Shop settings** screen (Sprint 3), not drawn yet; step 3 will reuse that screen's form.
   - No sale before the end.
10. **Users (Manager):** Menu → « Utilisateurs » → **PIN asked again** (USER-028) → the list on the left, the selected user's sheet on the right:
    - **Role:** two choices, with a line under them saying what the role allows. A change shows « Enregistrer », and the line says what the user **gains** (« … aura tous les droits ») or **loses** (« … n'aura plus accès aux articles, au stock… », `retrograder`).
    - **« Réinitialiser le code PIN »** → provisional PIN (same screen as creation). The reset also clears the user's wrong-PIN count and any lock (Q3, S1; decided 2026-12-08, ADR-012 §5 note).
    - **« Désactiver … »** → inline confirmation → the user moves under « Désactivés » (USER-005). No reactivation in v1 (Q5).
    - **The last active Manager** sees neither role change nor deactivation, and a line saying why (USER-006).
    - **« Nouvel utilisateur »** → name, then role (no default, USER-001) → « Suivant : code provisoire » → provisional PIN twice.
      - The name is checked **after a short pause in typing or when the field loses focus**, never on a prefix: « Sam » is not flagged while typing « Samira ». The domain still refuses a clash (USER-004).
    - **A failed save** (audit entry can't be written, USER-052) shows in the sheet's fixed notice slot; « Enregistrer » stays to retry (`u-erreur`).
11. **Manager approval (USER-021, 024):**
    - **One Manager** (`auto-4`, `auto-5`; option (b) `auto-4-court`):
      - « Responsable : Mounir », PIN.
      - At the 4th wrong PIN, the same warning as at login (tall sheet), or the short one in V2.3's size (Q8a).
      - At the 5th, the lockbox: « Code de Mounir refusé jusqu'à 10:47. La remise n'est pas appliquée. Touchez « Annuler » pour revenir au ticket. »
      - The same lock applies at login (USER-024).
    - **Two Managers** (`auto-liste`, `auto-bloque`):
      - the prompt lists them as two choices;
      - a locked one shows the lock and its end time, with « Trop d'essais pour Abdelkarim Ben Salah. Mounir peut autoriser. » as a red message, **without a red edge** on the empty field (the field's content is not the cause);
      - **the only Manager who isn't locked is preselected** (`auto-bloque`, recheck), so it is clear whose PIN is typed. Same rule as one active user at login (decision 1, USER-003).
    - **The till can't write** (V1.3): a right or a wrong Manager PIN ends the same way, `Override.AuditFailed` in the message slot, and that Manager is locked in memory (Flow 1, finding 3).

## States (each one shown in the mockup)
**New** = new in V1.1. **V1.2** = changed or added in V1.2. **V1.3** = redrawn in V1.3.

| Group | State in the page | Template state | IDs |
|---|---|---|---|
| Connexion | Choisir son nom | Empty (nobody chosen) | USER-010 |
| | Code en cours (4 chiffres) | — | USER-010, 012 |
| | Code PIN incorrect | Error (input) | USER-010 |
| | 4e code faux : dernier essai | Warning (Q1, decided 2026-12-08) | USER-015 |
| | Blocage : 5e code faux | No permission (locked) | USER-015 |
| | Sami touché pendant le blocage | No permission (locked) | USER-015 |
| | **New** Blocage : un seul utilisateur | No permission (locked) | USER-015, 003, 042 |
| | Un seul utilisateur | — | USER-003 |
| | **New** Contrôle : noms longs (check state, not a screen) | Long content | USER-004 |
| | **New** Code-barres scanné à la connexion (**V1.2**: caption states the > 6 characters rule) | Device input ignored | S11; login listener: ADR-008 §4 note (architect) |
| | Erreur : connexion non enregistrée (**V1.2 recheck**: one text for a right or wrong PIN, « Redémarrer Millime » button) | Error (system: the till can't write) | USER-052, 056; Q10, S13 |
| | **V1.2 recheck** Erreur au changement d'utilisateur, ticket gardé (`erreur-ticket`: the ticket will be lost on restart) | Error (system), data at stake | USER-016, 052; Q10 |
| | Changer d'utilisateur, ticket gardé | — | USER-016, 056 |
| Code PIN | Code provisoire : choisir le sien | — | USER-013 |
| | Code trop simple (1234) | Error (input) | USER-011 |
| | Confirmer le nouveau code | — | USER-013 |
| | Les deux codes diffèrent | Error (input) | USER-013 |
| | Code oublié : caissier | No permission | USER-017 |
| | Code oublié : seul responsable | — | USER-017, 042 |
| | **New** Menu de la caisse (caissier), ticket en cours (**V1.2**: cart with items, « Encaisser » hidden, two undecided entries removed, own refund icon) | — | USER-014, 026; Q8b |
| | Changer mon code : code actuel (now from the menu, Sami) | — | USER-014 |
| | **New** Changer mon code : le nouveau | — | USER-014, 011 |
| | **New** Blocage pendant la session | No permission (locked, logged in) | USER-015 (gap S2) |
| Code de secours | Saisie du code de secours | — | USER-042, 045 |
| | Code de secours incorrect (**V1.2**: the field is emptied) | Error (input) | USER-046, 047 |
| | Code de secours : 5 essais faux | No permission (locked) | USER-046 |
| | Code accepté : nouveau code de secours (imprimé) (**V1.2 recheck**: now step 2, the old code still valid, nobody logged in, « Annuler ») | Loading (no progress claimed: « envoyé à l'imprimante ») | USER-042, 043 (S17) |
| | Imprimante : plus de papier (**V1.2 recheck**: same changes) | Printer out of paper | USER-043 |
| | **New** Retaper le nouveau code (**V1.2 recheck**: the swap happens when it matches) | — | USER-043 (gaps S4, S17) |
| | **New** Nouveau code gardé : nouveau code PIN (**V1.2 recheck**: now the last step) | — | USER-042 (gaps S1, S17) |
| Installation | Étape 1 : le premier responsable | Empty (no user) | USER-002 |
| | Étape 2 : code de secours (pas d'imprimante) | Printer offline (none set up) | USER-040 |
| | Étape 2 : retaper le code | — | USER-040 |
| | Étape 2 : code retapé différent | Error (input) | USER-040 |
| | **New** Étape 3 : le magasin et le régime de TVA (placeholder; **V1.2**: what blocks a session, where the codes print; **recheck**: matricule `1234567A/A/M/000`; **V1.3**: no register field, fields in the receipt header's order) | Empty (no choice) | ADR-013 §2a, §2b, §5; ADR-012 §1 |
| Utilisateurs | Ouvrir Utilisateurs : code redemandé | No permission (re-check) | USER-028 |
| | **V1.3** Code redemandé : blocage d'un responsable (now the switch screen, ticket kept: Q7 (c)) | No permission (locked, sent to switch) | USER-028, 015, 016 (gap S2) |
| | Liste, Sami choisi | — | USER-004, 005 |
| | Passer Sami responsable | — | USER-001 |
| | **New** Passer Rania caissière (demotion) | — | USER-001, 006 |
| | **New** Erreur : modification non enregistrée | Error (system) | USER-052 |
| | Le seul responsable | No permission (rule) | USER-006, 014 |
| | Nouvel utilisateur : nom déjà pris | Error (input) | USER-004, 001 |
| | Nouvel utilisateur : prêt | — | USER-001, 004 |
| | Code provisoire | — | USER-004, 013 |
| | Désactiver Yassine : confirmation | — | USER-005 |
| | Yassine désactivé | — | USER-005 |
| Autorisation | **New** Un responsable : 4e code faux (tall sheet, Q8a option a) | Warning | USER-021, 024 |
| | **V1.2** Comparaison : feuille de V2.3, texte court (check state, Q8a option b, **not chosen** 2026-12-08; kept for comparison) | Warning | USER-021, 024 |
| | **New** Un responsable : blocage | No permission (locked) | USER-024 |
| | Deux responsables : choisir | — | USER-021 |
| | Responsable bloqué dans la demande (**V1.2**: no red edge on the empty field; **recheck**: Mounir preselected) | No permission (locked) | USER-024, 003 |

- [x] Empty · [x] Error (input and system) · [x] Printer out of paper · [x] Printer offline (none set up at install) · [x] No permission (lock at login, lock in session, re-check, Cashier path, last Manager) · [x] Scanner input where it doesn't belong.
- Loading: **none drawn on purpose**. A PIN check is one PBKDF2 hash, about 200 ms at most on the slowest PC (ADR-012 §4): a spinner would flash. The pressed « Valider » is the feedback; Sprint 8 measures it.
- [ ] **Offline (no server): not applicable.** The MVP has no server (ADR-001; users are till-owned, ADR-012 C5).
- [ ] **Scale: not applicable** on these screens.
- **Not drawn** (same patterns):
  - the reset of a PIN (the provisional-PIN screen with « Nouveau code provisoire de Sami »);
  - the confirm step of a provisional PIN or of change-my-PIN (same as `confirmer`);
  - « Code PIN oublié ? » when another Manager exists;
  - the recovery code typed as a PIN (refused as a wrong PIN, USER-045);
  - the Windows touch keyboard over a name field;
  - the Manager's Checkout menu;
  - the type-back mismatch after a reissue (same as `install-faux`);
  - a PIN reset of a locked user (same as `ajout-pin`; the lock ends, Q3);
  - **a lock after one try the till couldn't store** (ADR-012 §6 note l.162; recheck N4): the user tries again before a restart. Same place and button as `erreur`, message `Login.AuditFailed.Until` « La caisse n'arrive pas à enregistrer : connexion de Sami bloquée jusqu'à 10:47. Redémarrez Millime. ». It never says « Trop d'essais » after one try, and it doesn't use the lockbox, whose title is « Trop d'essais. »;
  - the scan notice on in-session screens, `Login.ScanIgnoredInSession` (Flow 3);
  - **`Override.AuditFailed`** (V1.3, finding 3): the approval prompt, the re-check and change-my-PIN when the till can't write; same place as `Login.AuditFailed` in `erreur`, in the PIN message slot, without the restart button;
  - **`Setup.Code.Restarted`** (V1.3, proposed; reworded in the recheck): step 2 after an interrupted setup, one line saying that a code copied during an earlier, unfinished setup no longer works (S6). Shown only when the till reports a set-aside interrupted setup (ADR-009 §1, signal line added by the architect). Worded conditionally because a cut at step 1 leaves no code on paper.
  - *(V1.2 listed Q7 option (c) here; since its decision on 2026-12-08 it is drawn as `reauth-bloque`.)*
- **`install-faux` keeps the mistyped code on screen**, unlike `secours-faux`: at first run the code was shown at step 2 and « Revoir le code » shows it again, so nothing is protected by emptying it, and the person needs to see which character differs.

## Audit entries (USER-056; no UI, written as captions)
- **`Login`:** written when the PIN is accepted. If it can't be written, nobody is logged in (`erreur`, USER-052, ADR-012 §6 "no entry, no action"). The screen gives no verdict on the PIN (Q10).
- **`LockedOut` at login:** **no actor** (nobody is logged in), the locked user as target.
  - **[[ADR-012 Users roles and permissions]] §6 note of 2026-12-07 (proposed; S10):** the `PinLockout` row and the `LockedOut` entry are written **in one transaction**. If that transaction fails, the lock still applies **in memory** until its end time (or until the app restarts), and the entry is deferred. A failed write must never reopen PIN guessing. The same note covers an unstored wrong PIN and an unstored right one (Flow 1), with its compromise C6 (one guess per user per restart while the disk fills after startup).
  - This is the one exception to accepted ADR-012 §6 ("no entry, no action"); the note waits for the overnight wait and the reviewer, as a business note.
- **`UserSwitched`:** written when the **next user's PIN is accepted** on the switch screen, from the previous user to the new one.
  - The switch screen with an open cart is **not a `Logout`**: nothing is written when it opens, and the cart stays.
  - If nobody logs in, the previous user stays the one on record.
  - **Open (S14):** which entry is written when the **same** user comes back through the switch screen, and whether `Login` is also written on a switch.
- **Provisional PIN flow — open (S15):** when `Login` is written (at the provisional PIN, or once the new PIN is set), and what « Annuler » leaves in the log.
- **User changes** (role, reset, deactivation): refused with nothing changed if their entry can't be written (`u-erreur`).

## Measured (in-page audit `#audit`, both sizes, all 52 states, Rubik loaded; re-run on V1.2 and after the recheck)
- Overflow, elements outside their panel or control, clipped text (2-line clamp included), **targets under 48 px: 0** at both sizes.
- **PIN keypad:** one rectangle in 17 states (18 with `erreur-ticket`). Keys **150 × 69** (1366) / **110 × 63** (1024).
- **Recovery keypad:** one rectangle in 5 states, keys 51 × 80 / 51 × 66.
- **Approval keys, tall sheet** (message lines 1366 / 1024):
  - `auto-4`: 150 × 82 / 110 × 74 (2 / 3 lines);
  - `auto-liste`: 150 × 74 / 110 × 66;
  - `auto-bloque`: 150 × 74 / **110 × 61** (2 / 2 lines), the tightest, still ≥ 48.
- **Approval in V2.3's sheet size** (option b):
  - `auto-4-court`, one Manager, short warning: 150 × 59 / **110 × 51**, message 2 / 2 lines. Fits.
  - Two Managers (measured during this pass, not kept as a state): at 1024 the effect takes 3 lines (73 px) and the keypad gets **195 px** (`auto-liste`) and **177 px** (`auto-bloque`) for the 216 px that four 48 px rows need: the keys spill out of the sheet. **Does not fit.**
- **`erreur` and `erreur-ticket` message:** 2 / 3 lines in the 72 px slot (re-measured after the recheck). « Redémarrer Millime » sits in the fixed foot, so the keypad keeps its rectangle (now 18 PIN states).
- **Recheck re-run (2026-12-07):** in-page audit on all 52 states at both sizes (104 rows): overflow, out-of-frame, clipped and under-48 px targets all 0; `impeccable detect --json` on the source file: `[]`.
- **Long names** (S3), clamp removed while measuring, tile font 24 px at 1366 (3 columns) and 22 px at 1024 (2 columns):
  - **1366: 14** « M » or « W » fit two lines; « Mahmoud Ben Mabrouka » (20 characters) and « Mohamed Wassim Mrabet » (21) **need 3 lines**;
  - **1024: 20** « M » or « W » fit two lines; all test names fit.
  - So the binding size is **1366**, where tiles are narrower (3 columns), and 20 characters does not bound the width there.
- **Text:** the smallest is **16 px** (date, list role and flags, as in Checkout). Safety and message texts are 18 px, line-height 1.3.
- **Contrast** with the glare model (+0.05 luminance), unchanged tokens from V1:
  - ink on key 9.15:1, secondary on key 6.01:1, edge on the darkest ground 3.26:1;
  - red on white 5.25:1, amber on white 4.91:1, white on green 4.07–5.06:1;
  - disabled « Valider » text 2.82:1: an inactive key, not text to read.
- **Impeccable detector** (`impeccable detect --json`):
  - **On the V1.2 source file:** `[]`. V1.2 adds no new component, only `.eff.s2` (a fixed 48 px slot) and one `.sub` line in the shop form, so the V1.1 DOM-dump triage below still applies.
  - **On the V1.1 source file:** `[]`, because the page builds its states in script and the detector can't see them.
  - **On DOM dumps** of 7 states (`pin`, `liste`, `install-magasin`, `auto-4`, `menu`, `secours`, `bloque-connecte`): 11 warnings, triaged:
    - **`tight-leading` (line-height 1.2 on message lines):** real, found on the first run. **Fixed:** line-height 1.3, message slots 68 → 72 px. Gone on the re-run.
    - **`cramped-padding` on the user pill `.who`:** taken unchanged from validated Checkout V2.3 (its text is centred in a 40 px pill). Not changed here.
    - **`cramped-padding` on `.field`, `.tfield`:** false positive. These are single-line fields whose text is centred vertically with 16 px or more around it; the detector reads the flex box, not the text box.
    - **`cramped-padding` on `.grp`:** false positive. The group's top hairline is a section rule, with 16 px above the text.
    - **`gray-on-color` on the disabled « Valider »:** false positive. The detector reads the enabled green gradient; disabled, the key is transparent with ink-3 text.
- **Fixed during this round** (from the renders, not the detector):
  - the address on step 3 lost its spaces around a figure span (a flex container trims them; an address is not a figure);
  - a wrapped label (« Registre de commerce (facultatif) » at 1024) pushed its field out of line with its neighbour: fields now align to the bottom of their row.

## Changes in V1.2, recheck (reviewer's recheck of V1.2, 2026-12-07; V1.2 edited in place)
| Item | Change |
|---|---|
| Q10 (N1) | `erreur`: « Redémarrer Millime » button in the foot, so the text no longer depends on how the window closes. New `erreur-ticket`: on the switch screen, the cart line says the kept ticket will be lost. Q10 no longer promises a restore for every probe failure: Startup failure shows the cause. Q10 depends on the architect's ADR-009 §2 note (free-space check, "can't write to the disk" cause). |
| N2 (architecture) | `Login.AuditFailed` gives no verdict on the PIN: « Connexion impossible : la caisse n'arrive pas à enregistrer. Redémarrez Millime. », the same for a right or a wrong PIN, plus the rule that makes it hold on a second try (Q10, architect item). |
| S17 (N2) | New order: accepted → new code shown → typed back → hash swapped in `till.json` (temp, rename) → new PIN. The old code stays valid until the swap. `secours-nouveau`, `secours-papier`, `secours-retaper`, `secours-pin` redrawn in that order (no user pill before the PIN, « Annuler » on « Garder le code »). Same rule for S6. Decision 5 names the remaining limit. |
| N3 | `Login.ScanIgnoredInSession` for in-session screens, placed by Checkout's rule (Flow 3). |
| N4 | `Login.AuditFailed.Until` for a lock after one try the till couldn't store; under "Not drawn". |
| N5 | `auto-bloque`: Mounir, the only Manager not locked, is preselected. |
| N6 | Flow 3 and S11: a scanned code of 6 characters or fewer counts as a PIN attempt. |
| N7 | Q3 and Flow 2: "nothing to decide" rests on the ~60-bit code; ADR-012 §8 open until Sprint 8. S1 needs the ADR-012 §5 line. |
| N9 | Example matricule `1234567A/A/M/000` (13 characters) in the note and `install-magasin`. |
| Q7 | The reviewer's refinement added as option (c), and recommended. |
| N8 (step 3) | One line: the register field stays until the RC/RNE decision of 2026-12-08; the recommendation is to remove it. *(Done in V1.3: field removed.)* |

## Changes in V1.3 (product owner decisions and reviewer's final recheck, 2026-12-08)
| Item | Change |
|---|---|
| RC/RNE (owner, decided 2026-12-08) | Option (b): **no register field anywhere**. Step 3 loses « Registre de commerce » and `Setup.Shop.TradeRegister`; its fields follow the receipt header's order (name, address, MF, phone). `install-magasin` redrawn. Receipt V1.4 drops the « RC : » row in step. |
| Q1, Q2, Q4–Q9 (owner, decided 2026-12-08) | Decided as recommended; captions say « Décidé le 08/12/2026 ». Q10's direction decided. **Q3 and S1 decided the same day** by the owner's acceptance of the ADR-012 §5 note. Only S6 and S17 wait (2026-12-09 at the earliest). |
| Recheck, in place (2026-12-08) | `Setup.Code.Restarted` reworded: the V1.3 text was false after a cut at step 1, when no code had been shown. Q3 and S1 marked decided (captions of `bloque` and `ajout-pin` too). Open item for the next Checkout version added (§ Follow-ups). New proposed text `Backup.SecondCopyFailed` (ADR-009 §4 addition; not drawn). |
| Q7 (c) | `reauth-bloque` redrawn: a locked Manager with another active user goes to the switch screen, ticket kept, with `Session.Locked.Switch`. `bloque-connecte` (a Cashier) unchanged. |
| Finding 1 | The recovery code doesn't end a lock when accepted: the lock ends in the transaction that stores the new PIN (step 5); « Annuler » before that leaves it. Flow 2, Flow 8, S1, `secours-pin` caption. |
| Finding 2 | `till.json` is written once, last, at the end of first-run setup (ADR-009 §1 note l.22); the recovery hash stays in memory until then. A cut during step 2 **or step 3** restarts setup from step 1 with a new code. Flow 9, S6, S17, captions of `install-code` and `install-magasin`. New proposed text `Setup.Code.Restarted`. |
| Finding 3 | One rule at all four PIN checks: a PIN whose resulting write can't be stored ends like a wrong PIN whose count can't be stored (same text, same in-memory lock). New `Override.AuditFailed` for the approval prompt, the re-check and change-my-PIN; no new state. |
| Finding 11 | Stale "waits for the architect" lines replaced by citations of the proposed notes: ADR-009 §1–§4 notes, ADR-012 §5 and §6 notes (§ Audit entries, S1, S10, S13, Costs and risks). |
| N8 | The unnumbered "Step 3" row of the recheck table is labelled N8. |
| Q8a | `auto-4-court` captioned "not chosen"; `Override.LastTry` dropped. |

## Changes in V1.2 (reviewer's findings on V1.1, 2026-12-07)
| Item | Change |
|---|---|
| B1 | Q10 rewritten: ADR-009 §2's startup check is `quick_check` plus the trigger check, so it never sees a failing audit write, and « redémarrez la caisse » looped back to `erreur`. New proposal: an **audit-write probe** at startup, so the failure lands on Startup failure, where USER-041's restore exists. Text now names the app: « fermez et rouvrez Millime » (*superseded by the recheck: « Redémarrer Millime » button*). S13; architect item. |
| B2 | Q3 restated (no lift button; the recovery code is an accepted way around the lock; a Manager's reset clears the lock). Flow 2 fixed (it claimed the recovery code opened no way around the lock). S1 extended. |
| M1 | Q8 split into Q8a (approval) and Q8b (menu). **Q8a's premise did not hold:** two Managers at 1024 don't fit V2.3's sheet size whatever the warning (§ Measured). Option (b) drawn as `auto-4-court`. Menu redrawn over a cart with items, « Encaisser » hidden while open. |
| M2 | Recovery code: clear text while typing; the field empties on a wrong code and on « Retour » (`secours-faux`). Decision 5 names the remaining risks. New S17. |
| M3 | S11: a burst is a scan only if longer than 6 characters. ADR-008 §4 no longer cited as the login source; architect item. |
| M4 | Q7 reasoning rewritten (lone owner for; unattended Manager session against; spec open question 4). |
| M5 | S10 moved to the architect as a dated ADR-012 note: `PinLockout` and `LockedOut` in one transaction, in-memory lock as fallback. |
| M6 | RC vs RNE removed from Login; step 3 follows the receipt's term; compliance-researcher checking. |
| S-list | S3 measured (wide letters), S6 and S7 extended, S8 dropped, S9 covered, S12 moved to the lead, S13–S17 added. |
| m1 | `auto-bloque`: no red edge on the empty field. |
| m2 | `Override.Manager`: "no (Checkout)". |
| m3 | Cashier menu: « Clôturer la caisse » and « Entrée ou sortie d'espèces » removed (spec open questions 10 and 6); « Rembourser » has its own icon. |
| m4 | Step 3: one line on what blocks a session; `Setup.Shop.Step` fixed (codes print inside the ticket number, `Setup.Shop.Codes`). |
| m6 | Q5: the unsourced rehire claim dropped; (b) kept on cost. |
| Q9 | Touch keyboard tested in the Sprint 5 checkout-search work; whether it pops up on its own depends on Windows settings (unverified). |

## Changes in V1.1 (review "fix first", 2026-12-07)
| Item | Change |
|---|---|
| C1, USER-014 | « Changer mon code PIN » in the Checkout menu, under « Mon compte », for every role (`menu`). It opens the same PIN component: current PIN, then the new one twice (`mon-code`, `mon-code-2`). The user pill is **not** a button. Kept as a second entry on the Manager's own sheet (`moi`). Coverage claim fixed above. |
| C2, first run | V1 decision 7 is removed (it put a store step before the first Manager, against USER-002, ADR-012 §1 and ADR-013 §5). The store step is now **step 3 of 3**, after the recovery code, done by the logged-in Manager, with the **VAT regime forced and without a default** (ADR-013 §2b). Steps renumbered « sur 3 ». It is a placeholder of the Shop settings screen. |
| M1 | `Recovery.New.Keep` and `Setup.Code.Purpose` reworded (texts T2, T3), both marked **"depends on ADR-012 §8"**. |
| M2 | `bloque-seul`: the lock with one active user, without the "others" line. « Code PIN oublié ? » stays visible during every login lock. A successful recovery lifts the lockout (spec gap S1). |
| M3 | `bloque-connecte`, `reauth-bloque`: a lock while logged in shows the lockbox, then « Retour à la caisse ». The user stays logged in for sales (Q7, spec gap S2). |
| M4 | `scan`: a scanner burst is ignored, never counts as a try; one neutral line. |
| M5 | Tiles: names up to 2 lines, clamped, never « … »; `noms` check state with the three long names; the audit re-run is clean. Spec gap S3 (maximum name length). |
| M6 | After a reissue: the `PAPER` line, the button « J'ai recopié le code », then `secours-retaper` (type it back). Spec gap S4. |
| M7 | `auto-4`, `auto-5`: one Manager at the 4th and 5th wrong PIN, with the same 72 px slot as login. Keys stay ≥ 48 px at 1024 because the sheet covers the empty pay slot (Q8). |
| M8 | Q5 now recommends (b), a new account, with a backlog item. |
| M9 | Roles removed from login tiles. « Caissier » is kept in the users list and the status pill for v1 (Q6). |
| Minor 1 | `erreur`: no red edge, red message only, « Réessayez ; si cela continue, redémarrez la caisse. » Routing to the Startup failure screen (#49) is Q10. A lockout fails closed (§ Audit entries, S10). |
| Minor 2 | Name check after a pause or on blur (caption of `ajout`). Spec gap S5 (how names compare). |
| Minor 3 | `Switch.CartKept`: « … au nom de la personne connectée au moment du paiement ». |
| Minor 4 | `Users.Role.Manager.Desc`: « Jamais d'autorisation demandée à la caisse »; « produits » → « articles » everywhere. |
| Minor 5 | New texts: `Pin.New.Hint` (change-my-PIN and recovery), demotion `Users.Role.ToCashier`. « Annuler » on the provisional PIN goes back to login, not logged in. Other tiles stay usable (Flow 4). |
| Minor 6 | « jusqu'à 10:47 » everywhere. Login and recovery share one lock wording: « Trop d'essais. / Réessayez dans 5 minutes. / {what} jusqu'à {time} ». V1's « Réessayez à {0} » (`Recovery.TooMany.Retry`) is dropped. |
| Minor 7 | All French fixes applied (texts T4). |
| Minor 8 | One shared `Role.*` key pair (T1); Checkout follow-up noted. |
| Minor 9 | Captions on `changer` and `bloque`; § Audit entries. |
| Minor 10 | Analyst list S6–S8; the user sheet's fixed notice slot (`u-erreur`). |
| Minor 11 | Texts decisions prefixed T, owner decisions Q. |
| Minor 13 | « Effacer » placement: both are right; see below. |
| Minor 14 | The owner is asked for "direction and decisions OK", not `validated` (header). |

**« Effacer » placement (Minor 13): both are right, no Checkout change.**
- **When « Valider » lives inside the pad** (every PIN pad here), it takes the bottom-right key, the thumb's last move. « Effacer » goes bottom-left, the phone-PIN layout people already know.
- **Checkout's cash pad** keeps « Valider » below the pad, as the green action. Its bottom-left is the decimal comma, which belongs next to the digits, and « Effacer » goes bottom-right.
- The rule: **the confirming key owns bottom-right**. Moving either one would break a habit for no gain.

## Decisions taken in this mockup (proposals, for the product owner's OK)
1. **Name first, then PIN; no preselection** when several users exist, preselected when only one (USER-003). Why: the name is what makes shared PINs safe (USER-010). Preselecting the last user would make the next person log in as someone else when they type fast. **The same rule in the approval prompt:** when only one Manager can still approve (the others locked), that one is preselected (`auto-bloque`).
2. **Lock shown as an end time, not a countdown.** True, readable from a distance, and nothing moves.
3. **The PIN component is identical everywhere**, and its keypad never moves between states. Muscle memory on a touch keypad is the point.
4. **Every new PIN is typed twice**, provisional ones included. A mistyped provisional PIN would otherwise lock the user out until a second reset.
5. **The recovery code is typed on a 32-symbol keypad and shown in clear while typed; the field empties on a wrong code and on « Retour ».** Why:
   - The pad can't produce a 0/O or 1/I mix-up, and the person must compare 12 characters with their paper; masked, a typo can't be found.
   - Emptying the field after a wrong code leaves nothing on screen: V1.1 left 11 of 12 valid characters for the next person to read.
   - **Remaining risk: someone reading over the shoulder while the code is typed.** After a successful use the code is replaced (USER-043), so what they read is dead once the new code is typed back (S17, step 4).
   - **Named limit (S17):** the old code stays valid until that type-back, on purpose, so that a power cut or « Annuler » can't lock the only Manager out for good. So **a flow abandoned before the type-back leaves a code that may have been read and still works.** The Manager can close it by running the recovery again to the end. Accepted because the other order (replace at acceptance) trades a rare shoulder-read for a permanent lockout of the shop's only Manager.
6. **Name clash checked after a pause or on blur; « Suivant » appears only when the name is free and a role is chosen.** The domain still refuses (USER-001, 004); the screen just never offers the refusal.
7. **The last Manager's sheet doesn't offer** role change or deactivation, and says why. A button that only refuses teaches nothing.
8. **Login and user changes are refused if their audit entry can't be written** (USER-052, ADR-012 §6). **A lockout is the exception: it applies even if its entry fails**, in memory as a fallback (S10; ADR-012 §6 note of 2026-12-07, proposed).
9. **Gender-neutral French where it costs nothing:** « Il vous reste 1 essai… », « Connexion bloquée », « Trop d'essais pour Mounir », « Dernier compte responsable actif ». The role labels themselves are Q6.

## Decisions needed from the product owner (Q)
**Decided 2026-12-08 by the product owner** (relayed by the lead): **Q1, Q2, Q4, Q5, Q6, Q7, Q8a, Q8b and Q9 as recommended** (Q1 (a), Q2 yes, Q4 yes, Q5 (b), Q6 (a), Q7 (c), Q8a (a), Q8b (a), Q9 the Windows touch keyboard), and **the direction of Q10** (the restart button, one text for a right or a wrong PIN, the in-memory lock on any unrecorded try). **Q3 and S1 also decided 2026-12-08**, by the product owner's acceptance of the [[ADR-012 Users roles and permissions]] §5 note (a reset, and a successful recovery, i.e. the new PIN stored, end the lock). **Still open:** the S6 and S17 parts revised in V1.3 (decision 2026-12-09 at the earliest). The reasoning below is kept as the record of why.

1. **Q1. Warn at the 4th wrong PIN?** **Decided 2026-12-08: (a).** (« Code PIN incorrect. Il vous reste 1 essai avant un blocage de 5 minutes. ») Options: (a) warn; (b) spec as written, no warning.
   - **Recommendation: (a).** A cashier with a queue who hits a 5-minute lock by surprise blocks the till. The rule is no secret to an attacker, so the warning gives nothing away.
2. **Q2. Lock wording** (**decided 2026-12-08: yes**): keep the spec's « Trop d'essais. Réessayez dans 5 minutes. » and add « … jusqu'à 10:47 ».
   - **Recommendation: yes.** Two minutes later, "in 5 minutes" is false; the end time stays true. The analyst adds it to USER-015.
3. **Q3. How does a lock end?** **Decided 2026-12-08: (a)**, by the product owner's acceptance of the ADR-012 §5 note (a Manager's reset and a successful recovery, i.e. the new PIN stored, both end the lock). There is **no "lift" button** in this mockup. A lock ends at its end time, or earlier in two cases:
   - **The only Manager, after a successful recovery** (USER-042), which means **the new PIN stored** at step 5, in the same transaction; accepting the code alone ends nothing (V1.3, finding 1). This is a way around the lock, and it is acceptable **only because** the code has about 60 bits, so 5 tries (USER-046) give no real chance of guessing it. "Nothing to decide here" rests on that figure, which is ADR-012 §8's **recommendation**: §8 stays open until Sprint 8. If Sprint 8 picks a shorter code, this point comes back to the owner. The analyst writes it (S1, ready).
   - **A PIN reset by a Manager** (USER-017). To decide: (a) the reset clears the wrong-PIN count and the lock; (b) the lock stays until its end time, even with the new provisional PIN.
   - **Recommendation: (a).** The lock protects the old PIN against guessing; the reset kills that PIN, so there is nothing left to protect, and a Cashier who forgot their PIN gets back to the till at once. The reset is already audited and needs the Manager's PIN again (USER-028).
4. **Q4** (**decided 2026-12-08: yes**). **« Changer d'utilisateur » screen without a way back:** the user who switched types their PIN to come back.
   - **Recommendation: yes.** The screen is then safe to leave unattended; a mis-tap costs one PIN entry.
5. **Q5** (**decided 2026-12-08: (b)**; the lead adds the backlog item). **Reactivate a deactivated user?** Options: (a) « Réactiver », Manager only, audited, with a provisional PIN; (b) no: create a new account.
   - **Recommendation: (b) for v1**, on cost. Why:
     - (b) needs nothing new;
     - (a) adds a requirement, a state and tests to a flow that already has many;
     - the cost of (b) is one person's history split across two accounts, which the audit log still links by date.
     - If (b) is chosen, the lead adds a Feature Backlog item "Reactivate a user" with the trigger "a pilot shop rehires staff" (not a spec gap).
   - If (a) is chosen: **reactivation is refused while the name is taken** by an active user (USER-004).
6. **Q6** (**decided 2026-12-08: (a)**, ask shop 01 at interview 02). **Role labels and gender.** Roles are **dropped from login tiles** (you log in by name). « Caissier » stays in the users list and the status pill for v1. **« Désactivé le … » has the same agreement problem.** Options: (a) keep the masculine forms for v1; (b) a per-user form (« Caissier / Caissière », « Désactivé / Désactivée »), which needs one more choice at creation.
   - **Recommendation: (a) for v1, and ask shop 01** at interview 02 how staff are addressed. If women staff find it wrong, (b) is one field and a resource pair.
7. **Q7** (**decided 2026-12-08: (c)**; drawn in V1.3 as `reauth-bloque`). **Lock while logged in:** after 5 wrong PINs on change-my-PIN or the users re-check (USER-028), does the user stay logged in for sales?
   - Logging out would **not** stop the till or hand the session to the next person: the switch screen keeps the cart (Flow 7, USER-016), so that is not the reason.
   - **For staying logged in:** the lone owner (one active user). Logged out and locked, nobody can sell for 5 minutes.
   - **Against:** 5 wrong PINs on a **Manager's** re-check is exactly the sign that someone else is using an unattended Manager session (spec open question 4). Staying logged in leaves that person with Manager rights at the till; only `UserManagement` and `BackupRestore` stay closed.
   - Options:
     - (a) stay logged in, whatever the role (drawn: `bloque-connecte`, `reauth-bloque`);
     - (b) always go to the switch screen;
     - (c) **the reviewer's refinement:** if the locked user is a **Manager and another active user exists**, go to the switch screen (ticket kept, USER-016); otherwise stay logged in. A locked Cashier stays logged in (their rights are a Cashier's anyway).
   - **Recommendation: (c).** Why:
     - it keeps both reasons above: the lone owner keeps selling, and a Manager session that someone else is misusing closes;
     - it closes the session only where it costs least: another account exists, and the switch screen keeps the cart;
     - **its cost:** "another active user exists" doesn't mean that person is in the shop. An owner alone on a Sunday, with a Cashier account for the week, who mistypes 5 times, can't sell for 5 minutes. That cost is bounded (5 minutes, one rare event); the risk (a) leaves open is Manager rights for whoever is at the till until the Manager comes back, which is not bounded.
     - With (c), `reauth-bloque` becomes the switch screen with `Session.Locked.Switch` (drawn in V1.3); `bloque-connecte` (Sami, a Cashier) stays as drawn.
   - Either way, add this case to the backlog trigger of open question 4 (auto-lock after idle time). The lock is audited (`LockedOut` with the Manager as both actor and target), so the pilot can count it.
8. **Q8a and Q8b** (**both decided 2026-12-08: (a)**; applied in the next Checkout version). **Q8a. The approval prompt covers the pay slot** (`.side.tall`). This bends validated Checkout V2.3, where the sheet stops above the pay slot. Decided in the next Checkout version, since V2.3 is validated. Options:
   - (a) the tall sheet (`auto-4`, `auto-5`, `auto-liste`, `auto-bloque`): the full warning, as at login; keys ≥ 61 px at 1024 in every case;
   - (b) V2.3's size with a fixed 2-line slot and a short warning, « Code incorrect : encore 1 essai avant 5 min de blocage. » (`auto-4-court`).
   - The reviewer's premise was that the tall sheet exists only for Q1's warning. **Measured, it doesn't:** with two Managers at 1024, V2.3's size leaves the keypad 177–195 px for the 216 px it needs (§ Measured), whatever the warning. (b) works only for one Manager, or after Checkout also shortens the effect lines to 2 at 1024.
   - **Recommendation: (a).** The pay slot is empty during any task (V2.3's rule, Checkout.md l.82), so the tall sheet hides nothing; it gives one geometry for one or two Managers and one warning text for login and approval. Its only cost is that the approval sheet is taller than the payment and weighing sheets.
   - If (b) is chosen, Q1's short text needs the owner's OK (`Override.LastTry`), and the two-Manager layout needs a fix in the same Checkout version.
   - **Q8b. The Checkout menu covers the pay slot**, over a cart with items: **« Encaisser » is hidden while the menu is open** (`menu`). V2.3 drew no menu. Options: (a) cover the pay slot; (b) stop above it, « Encaisser » stays visible.
   - **Recommendation: (a).** An open menu is a choice to make or close: with « Encaisser » visible, one tap could start a payment with the menu still open, two tasks at once. « Fermer » brings it back in one tap. The Cashier's 4 entries would fit either way (the last ends 404 px down a 676 px sheet; V2.3's size is 560 px); the Manager's longer menu is designed with the menu mockup. Decided in the next Checkout version.
9. **Q9** (**decided 2026-12-08: the Windows touch keyboard for v1**, tested in Sprint 5). **Name entry on a till without a keyboard:** the Windows touch keyboard covers the lower half of the screen (role choices, « Suivant »). Same question as Checkout's search.
   - **Recommendation:** the Windows touch keyboard for v1 (names are typed rarely). It is tested in the **Sprint 5 checkout-search work**, on the target screen. Whether it pops up on its own when a field gets focus depends on Windows settings (tablet mode, "show the touch keyboard when no keyboard is attached"): **unverified**. Our own keyboard only if the test shows it hides « Suivant » or doesn't appear.
10. **Q10. A login refused because the till can't write.** **Direction decided 2026-12-08.** Rests on the proposed notes [[ADR-009 Local database and backup]] §2 (startup probe: free space, then the audit insert; Startup failure with two causes, "can't write to the disk" without a restore and "database fault" with it) and [[ADR-012 Users roles and permissions]] §6 (an unstored right or wrong PIN locks in memory; compromise C6). V1.3 extends the rule to all four PIN checks (`Override.AuditFailed`, Flow 1).
    - **Why a restart, and why it isn't a loop:** in V1.1, « redémarrez la caisse » led back to the same error, because the startup check didn't write. With the probe and the free-space check, a till that still can't write after a restart **stops at Startup failure**, before any login screen.
    - **What Startup failure offers depends on the cause, so Login promises none:** a database that fails its checks gets USER-041's restore; a disk the till can't write to (full disk, read-only folder) gets **no restore**, since a restore doesn't free space or fix a folder's rights; it says what is wrong. Login only says « Redémarrez Millime ».
    - **The button:** « Redémarrer Millime » (`Common.RestartApp`) in the PIN component's foot. The app restarts itself, so the text no longer depends on whether the till's window can be closed (V1.2's risk is gone). With a kept ticket, the cart line says it will be lost (`Switch.CartLost`); it couldn't be paid anyway.
    - **The message gives no verdict on the PIN** (architecture review N2). Before, a right PIN got « le journal n'a pas pu être écrit » and a wrong one « Code PIN incorrect » (or, by the ADR-012 §6 note, a lock): a guesser on a full disk learned which PIN was right. Now **both get** « Connexion impossible : la caisse n'arrive pas à enregistrer. Redémarrez Millime. » (`Login.AuditFailed`).
    - **What keeps it true on a second try** (ADR-012 §6 note, "And for a right PIN whose `Login` entry can't be written"): the §6 note locks a user **in memory** after a wrong PIN whose count can't be stored. If a right PIN weren't locked too, a second try would show the end time for one and not the other, and the difference would come back. So: **any login try the till can't record locks that user in memory until the end time, right PIN or wrong**; a later try shows `Login.AuditFailed.Until` without checking the PIN. The right user loses nothing: they couldn't log in without a write anyway, and a restart clears the memory lock.
    - **Decided (direction):** the three together: the button, the one text, and the in-memory lock on any unrecorded try. S13 is ready for the analyst; the two ADR notes it cites are proposed, accepted with their ADRs.

## Texts decisions (T)
1. **T1. Role keys:** one shared pair, `Role.Cashier` « Caissier » / `Role.Manager` « Responsable », used by Login, Users and Checkout. Checkout's `Checkout.Bar.RoleCashier` (Checkout.md texts table) becomes `Role.Cashier` in the next Checkout version: **Checkout follow-up**.
2. **T2. `Recovery.New.Keep`** → « … il permet de choisir un nouveau code PIN de responsable et de restaurer une sauvegarde. » **Depends on ADR-012 §8.**
3. **T3. `Setup.Code.Purpose`** → « … Il sert aussi à restaurer une sauvegarde si les données de la caisse sont abîmées. » **Depends on ADR-012 §8.**
4. **T4. French fixes** (reviewer): `Pin.TooSimple`, `Pin.Rule`, `Pin.Mismatch`, `Login.LastTry`, `Login.LockedUntil.Why`, « rangé ailleurs qu'à la caisse », `Setup.Manager.Step`, `Forgot.OnlyManager`. See the table.
5. **T5. Shared PIN keys:** `Pin.Placeholder` and `Pin.Confirm` replace Checkout's `Override.PinPlaceholder` and `Override.Confirm` (same FR), **Checkout follow-up**.

## Texts (resource files)
"New?" = needs the product owner's OK. "spec" = wording fixed by [[Users & Roles]]; "Checkout" = already approved with Checkout V2.3. **V1.1** / **V1.2** = new or changed in that version.

| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Login.Title | Qui est à la caisse ? | Who's at the till? | yes |
| Login.Idle | Touchez votre nom, puis tapez votre code PIN. | Tap your name, then type your PIN. | yes |
| Login.Hint | Tapez votre code PIN. | Type your PIN. | yes |
| Pin.Placeholder | Code PIN (4 à 6 chiffres) | PIN (4 to 6 digits) | no (Checkout `Override.PinPlaceholder`; T5) |
| Pin.Confirm | Valider | Confirm | no (Checkout `Override.Confirm`; T5) |
| Pin.Delete | Effacer | Delete | yes (accessible name) |
| Login.Forgot | Code PIN oublié ? | Forgot your PIN? | no (spec USER-017) |
| Login.WrongPin | Code PIN incorrect. | Wrong PIN. | no (spec USER-010) |
| Login.LastTry | Code PIN incorrect. Il vous reste 1 essai avant un blocage de {0} minutes. | Wrong PIN. 1 try left before a {0}-minute lock. | **yes, V1.1** (Q1, T4) |
| Login.Locked | Trop d'essais. | Too many tries. | no (spec USER-015) |
| Login.Locked.Retry | Réessayez dans {0} minutes. | Try again in {0} minutes. | no (spec USER-015) |
| Login.Locked.Until | Connexion bloquée jusqu'à {0} | Login locked until {0} | **yes, V1.1** (Q2) |
| Login.Locked.Others | Les autres utilisateurs peuvent se connecter : touchez votre nom. | Other users can log in: tap your name. | yes (hidden with one active user) |
| Login.LockedUntil | Connexion de {0} bloquée jusqu'à {1} | {0}'s login locked until {1} | yes (Q2) |
| Login.LockedUntil.Why | Après 5 codes faux de suite, la connexion est bloquée 5 minutes. Les autres utilisateurs peuvent se connecter. | After 5 wrong PINs in a row, login is locked for 5 minutes. Other users can log in. | **yes, V1.1** (T4) |
| Login.Tile.LockedUntil | jusqu'à {0} | until {0} | yes (tile, with a lock icon; accessible name « {0}, connexion bloquée jusqu'à {1} ») |
| Login.ScanIgnored | Code-barres ignoré. Connectez-vous avant de scanner. | Barcode ignored. Log in before scanning. | **yes, V1.1** (M4; login screens only) |
| Login.ScanIgnoredInSession | Code-barres ignoré pendant la saisie du code. | Barcode ignored while a PIN is being typed. | **yes, V1.2 recheck** (N3; approval prompt, change-my-PIN, re-check; not drawn) |
| Login.AuditFailed | Connexion impossible : la caisse n'arrive pas à enregistrer. Redémarrez Millime. | Can't log in: the till can't save. Restart Millime. | **yes, V1.2 recheck** (Q10, N2: the same for a right or a wrong PIN; direction decided 2026-12-08, wording still needs the OK) |
| Login.AuditFailed.Until | La caisse n'arrive pas à enregistrer : connexion de {0} bloquée jusqu'à {1}. Redémarrez Millime. | The till can't save: {0}'s login locked until {1}. Restart Millime. | **yes, V1.2 recheck** (N4; a later try before a restart; not drawn) |
| Common.RestartApp | Redémarrer Millime | Restart Millime | **yes, V1.2 recheck** (Q10; replaces « fermez et rouvrez Millime ») |
| Switch.CartLost | Ticket en cours : {0} lignes · {1} DT. Il sera perdu si vous redémarrez Millime. | Current ticket: {0} lines · {1} DT. It will be lost if you restart Millime. | **yes, V1.2 recheck** (Q10; replaces `Switch.CartKept` while `erreur` shows) |
| Checkout.Bar.SwitchUser | Changer d'utilisateur | Switch user | no (spec USER-016) |
| Switch.Title | Changer d'utilisateur | Switch user | yes (same FR as the bar button) |
| Switch.CartKept | Ticket en cours gardé : {0} lignes · {1} DT. Il sera encaissé au nom de la personne connectée au moment du paiement. | Current ticket kept: {0} lines · {1} DT. It will be paid under the name of whoever is logged in at payment. | **yes, V1.1** |
| Role.Cashier | Caissier | Cashier | no (Checkout `Checkout.Bar.RoleCashier`, renamed by T1); Q6 |
| Role.Manager | Responsable | Manager | yes (T1) |
| Menu.Title | Menu | Menu | no (Checkout bar button) |
| Menu.Close | Fermer | Close | yes |
| Menu.Section.Till | Caisse | Till | **yes, V1.1** (the entries under it, « Réimprimer un ticket » and « Rembourser », are placeholders for the menu mockup; no keys here) |
| Menu.Section.MyAccount | Mon compte | My account | **yes, V1.1** |
| Menu.ChangeMyPin | Changer mon code PIN | Change my PIN | **yes, V1.1** (same FR as `Users.ChangeMyPin`; one key recommended) |
| Menu.Logout | Se déconnecter | Log out | **yes, V1.1** |
| MyPin.Title | Mon code PIN | My PIN | **yes, V1.1** |
| MyPin.Body | {0}, vous changez votre propre code : d'abord le code actuel, puis le nouveau deux fois. | {0}, you're changing your own PIN: first the current one, then the new one twice. | **yes, V1.1** |
| MyPin.CartStays | Le ticket en cours reste à la caisse. | The current ticket stays at the till. | **yes, V1.1** |
| Pin.New.Title | Votre code PIN | Your PIN | yes |
| Pin.New.HintProvisional | Le responsable vous a donné un code provisoire : choisissez le vôtre. | The manager gave you a temporary PIN: choose your own. | yes |
| Pin.NewOwn.Title | Nouveau code PIN | New PIN | **yes, V1.1** |
| Pin.New.Hint | Choisissez votre nouveau code. | Choose your new PIN. | **yes, V1.1** (change my PIN, recovery; Minor 5) |
| Pin.Rule | 4 à 6 chiffres. Évitez un même chiffre répété (0000) ou une suite (1234). | 4 to 6 digits. Avoid one repeated digit (0000) or a sequence (1234). | **yes, V1.1** (T4) |
| Pin.TooSimple | Code trop simple : évitez un même chiffre répété (0000) ou une suite (1234). | PIN too simple: avoid one repeated digit (0000) or a sequence (1234). | **yes, V1.1** (T4) |
| Pin.Confirm.Title | Confirmez votre code | Confirm your PIN | yes |
| Pin.Confirm.Hint | Tapez le même code une deuxième fois. | Type the same PIN again. | yes |
| Pin.Mismatch | Les deux codes sont différents. Choisissez votre code à nouveau. | The two PINs are different. Choose your PIN again. | **yes, V1.1** (T4) |
| Pin.Change.Title | Changer mon code PIN | Change my PIN | yes |
| Pin.Change.Hint | D'abord votre code actuel. | First, your current PIN. | yes |
| Session.Locked | Votre code est refusé jusqu'à {0} | Your PIN is refused until {0} | **yes, V1.1** (Q7) |
| Session.Locked.Body | La vente continue : seules les actions qui demandent votre code attendent. | Selling goes on: only the actions that need your PIN wait. | **yes, V1.1** (Q7 (c): a Cashier, or the only active user) |
| Session.Locked.Switch | Code de {0} refusé jusqu'à {1}. Par sécurité, la caisse revient au changement d'utilisateur. | {0}'s PIN refused until {1}. For safety, the till goes back to switching user. | **yes, V1.3** (Q7 (c), drawn in `reauth-bloque`; « le ticket en cours est gardé » dropped: `Switch.CartKept` already says it, and there may be no ticket) |
| Users.BackToTill | Retour à la caisse | Back to the till | yes |
| Common.Cancel | Annuler | Cancel | no (Checkout) |
| Common.Back | Retour | Back | no (Checkout V2.3, « Autre montant ») |
| Forgot.Title | Code PIN oublié | Forgotten PIN | yes |
| Forgot.Cashier | Demandez à un responsable de réinitialiser votre code dans « Utilisateurs ». Vous choisirez ensuite un nouveau code à la connexion. | Ask a manager to reset your PIN in "Users". You'll then choose a new PIN when you log in. | yes |
| Forgot.OnlyManager | Aucun autre responsable n'est actif. Le code de secours, imprimé ou recopié à l'installation, vous permet de choisir un nouveau code PIN. | No other manager is active. The recovery code, printed or copied at installation, lets you choose a new PIN. | **yes, V1.1** (T4) |
| Forgot.OtherManager | Un autre responsable peut réinitialiser votre code. Sinon, utilisez le code de secours. | Another manager can reset your PIN. Otherwise, use the recovery code. | yes (not drawn) |
| Forgot.UseRecovery | Saisir le code de secours | Enter the recovery code | yes |
| Recovery.Title | Code de secours | Recovery code | yes |
| Recovery.TypeHint | Tapez les 12 caractères du code imprimé ou recopié à l'installation de la caisse, groupés par 4. | Type the 12 characters of the code printed or copied when the till was installed, in groups of 4. | yes |
| Recovery.Purpose | Ce code sert à choisir un nouveau code PIN de responsable. Il ne remplace pas un code PIN à la connexion. | This code lets you choose a new manager PIN. It doesn't work as a PIN at login. | yes |
| Recovery.Replaced | Après usage, la caisse en donne un nouveau, et celui-ci ne marche plus. | Once used, the till gives you a new one, and this one stops working. | yes |
| Recovery.CheckPaper | Vérifiez les lettres sur votre papier : le clavier ne contient ni 0 ni O, ni 1 ni I. | Check the letters on your paper: the keypad has no 0 or O, no 1 or I. | yes |
| Recovery.Wrong | Code de secours incorrect. | Wrong recovery code. | yes |
| Recovery.Locked.Until | Code de secours refusé jusqu'à {0} | Recovery code refused until {0} | **yes, V1.1** (replaces `Recovery.TooMany.Retry`; title and retry reuse `Login.Locked`, `Login.Locked.Retry`) |
| Recovery.Accepted | Code accepté. | Code accepted. | **yes, V1.1** (recheck: now on `secours-nouveau`) |
| Recovery.New.OldStillWorks | L'ancien code marche encore : celui-ci le remplacera quand vous l'aurez retapé. | The old code still works: this one will replace it once you've typed it back. | **yes, V1.2 recheck** (S17) |
| Recovery.Swapped | Nouveau code de secours enregistré : l'ancien ne marche plus. | New recovery code saved: the old one no longer works. | **yes, V1.2 recheck** (S17; replaces `Recovery.New.OldDead`, dropped) |
| Recovery.NewPin.Body | Choisissez maintenant un nouveau code PIN pour {0}. | Now choose a new PIN for {0}. | **yes, V1.2 recheck** (S17: the PIN is the last step) |
| Recovery.New.Title | Nouveau code de secours | New recovery code | yes |
| Recovery.New.Keep | Ce code ne s'affichera plus. Gardez-le sur papier, rangé ailleurs qu'à la caisse : il permet de choisir un nouveau code PIN de responsable et de restaurer une sauvegarde. | This code won't be shown again. Keep it on paper, stored away from the till: it lets you choose a new manager PIN and restore a backup. | **yes, V1.1** (T2; depends on ADR-012 §8) |
| Recovery.PaperFades | Le papier de caisse s'efface avec le temps : recopiez le code à la main. | Till paper fades over time: copy the code by hand. | **yes, V1.1** (M6) |
| Recovery.Keep.Title | Garder le code | Keep the code | yes |
| Recovery.Sent | Code envoyé à l'imprimante. Rien n'est sorti ? Réimprimez. | Code sent to the printer. Nothing came out? Reprint. | yes (pattern of Checkout `Checkout.Done.SentBody`) |
| Recovery.Check.Hint | Tapez le nouveau code de secours depuis votre papier. Ainsi, vous savez qu'il est bien recopié. | Type the new recovery code from your paper, so you know it's copied right. | **yes, V1.1** (M6) |
| Checkout.Reprint | Réimprimer | Reprint | no (Checkout) |
| Checkout.Device.PrinterOutOfPaper | Imprimante : plus de papier | Printer: out of paper | no (Checkout) |
| Checkout.Done.PrintFailed | Impression impossible : plus de papier | Can't print: out of paper | no (Checkout) |
| Recovery.PrintFailedBody | Changez le rouleau, puis réimprimez. Ou recopiez le code à la main. | Change the roll, then reprint. Or copy the code by hand. | yes |
| Setup.Copied | J'ai recopié le code | I've copied the code | yes (now also after a reissue; V1's `Recovery.Kept` « J'ai gardé le code » is dropped) |
| Setup.Manager.Title | Premier responsable | First manager | yes |
| Setup.Manager.Step | Étape 1 sur 3. Ce compte a tous les droits ; vous pourrez ajouter des caissiers ensuite. | Step 1 of 3. This account has every right; you can add cashiers afterwards. | **yes, V1.1** (C2, T4) |
| Setup.Name | Votre nom | Your name | yes |
| Setup.NameHint | Le nom affiché sur l'écran de connexion. | The name shown on the login screen. | yes |
| Setup.Pin.Hint | Vous le taperez à chaque connexion. | You'll type it at every login. | yes |
| Setup.Restore.Question | Cette caisse a déjà servi et vous avez une sauvegarde ? | Has this till been used before, and do you have a backup? | yes |
| Setup.Restore | Restaurer une sauvegarde | Restore a backup | no (ADR-012 §8, spec USER-041) |
| Setup.Code.Step | Étape 2 sur 3. | Step 2 of 3. | **yes, V1.1** (C2) |
| Setup.Code.Purpose | Si vous oubliez votre code PIN, ce code vous permet d'en choisir un nouveau. Il sert aussi à restaurer une sauvegarde si les données de la caisse sont abîmées. | If you forget your PIN, this code lets you choose a new one. It is also used to restore a backup if the till's data is damaged. | **yes, V1.1** (T3; depends on ADR-012 §8) |
| Setup.Code.Once | Il ne s'affichera plus après l'installation. Gardez-le sur papier, rangé ailleurs qu'à la caisse. | It won't be shown again after installation. Keep it on paper, stored away from the till. | **yes, V1.1** (T4) |
| Setup.NoPrinter | Aucune imprimante n'est encore réglée. Recopiez les 12 caractères sur papier. | No printer is set up yet. Copy the 12 characters onto paper. | yes |
| Setup.Check.Title | Vérification | Check | yes |
| Setup.Check.Hint | Tapez le code de secours depuis votre papier. Ainsi, vous savez qu'il est bien recopié. | Type the recovery code from your paper, so you know it's copied right. | yes |
| Setup.Check.Show | Revoir le code | See the code again | yes |
| Setup.Check.Mismatch | Pas le même code. Vérifiez votre papier. | Not the same code. Check your paper. | yes |
| Setup.Shop.Title | Le magasin | The shop | **yes, V1.1** (placeholder; final texts come with Shop settings) |
| Setup.Shop.Step | Étape 3 sur 3. Le nom, l'adresse et le matricule fiscal s'impriment en haut de chaque ticket. | Step 3 of 3. The name, address and tax ID are printed at the top of every receipt. | **yes, V1.2** (m4: the codes are not in the header) |
| Setup.Shop.Required | Sans eux, la caisse s'installe mais n'ouvre pas de session de vente. | Without them, the till installs but won't open a sales session. | **yes, V1.2** (ADR-013 §2a l.63) |
| Setup.Shop.Codes | Ces deux codes font partie du numéro de chaque ticket. | These two codes are part of every ticket number. | **yes, V1.2** (m4) |
| Setup.Shop.Name / TaxId / Address / Phone / StoreCode / TillCode | Nom du magasin / Matricule fiscal / Adresse / Téléphone / Code du magasin / Code de la caisse | Shop name / Tax ID / Address / Phone / Store code / Till code | **yes, V1.1** (owned by Shop settings) |
| ~~Setup.Shop.TradeRegister~~ | ~~Registre de commerce~~ | ~~Trade register~~ | **removed in V1.3** (product owner 2026-12-08, RC/RNE option (b): no register field anywhere) |
| Setup.Code.Restarted | Si vous aviez recopié un code lors d'une installation commencée avant, il ne marche plus : gardez celui-ci. | If you copied a code during an earlier setup that didn't finish, it no longer works: keep this one. | **yes, V1.3** (S6; reworded in the recheck, 2026-12-08: the first wording was false after a cut at step 1; step 2 after a set-aside interrupted setup, ADR-009 §1 signal; not drawn) |
| Common.Optional | (facultatif) | (optional) | **yes, V1.1** |
| Setup.Vat.Title | Régime de TVA | VAT regime | **yes, V1.1** (ADR-013 §2b) |
| Setup.Vat.Subject | Assujetti à la TVA | VAT-registered | **yes, V1.1** |
| Setup.Vat.NotSubject | Non assujetti à la TVA | Not VAT-registered | **yes, V1.1** |
| Setup.Vat.Explain | Ce choix change ce que le ticket et le Z montrent de la TVA. Le calcul ne change pas. En cas de doute, demandez à votre comptable. | This choice changes what the receipt and the Z show about VAT. The calculation doesn't change. If in doubt, ask your accountant. | **yes, V1.1** (check against ADR-013 §2 with the compliance-researcher) |
| Setup.Vat.Needed | Choisissez le régime de TVA pour terminer. | Choose the VAT regime to finish. | **yes, V1.1** |
| Users.Title | Utilisateurs | Users | yes |
| Users.Count | {0} actifs · {1} responsable | {0} active · {1} manager | yes (plural forms: « {1} responsables » when > 1; done in V1.1) |
| Users.New | Nouvel utilisateur | New user | yes |
| Users.You | Vous | You | yes |
| Users.Provisional | Code provisoire | Temporary PIN | yes |
| Users.Section.Deactivated | Désactivés | Deactivated | yes |
| Users.DeactivatedOn | Désactivé le {0} | Deactivated on {0} | yes (Q6 applies) |
| Users.DeactivatedBy | Désactivé le {0} par {1} | Deactivated on {0} by {1} | yes (Q6 applies) |
| Users.Deactivated.Desc | N'apparaît plus à la connexion ; son code est refusé. Ses tickets et le journal gardent son nom. | No longer shown at login; their PIN is refused. Their tickets and the log keep their name. | yes |
| Users.Reauth.Body | Les comptes et les codes sont protégés : votre code est demandé à chaque ouverture, même si vous êtes déjà connecté. | Accounts and PINs are protected: your PIN is asked each time you open this page, even if you're already logged in. | yes |
| Users.Reauth.Title | Code PIN de {0} | {0}'s PIN | yes |
| Users.Reauth.Hint | Confirmez que c'est bien vous. | Confirm it's you. | yes |
| Users.Role | Rôle | Role | yes |
| Users.Role.Cashier.Desc | Vend et encaisse. Remise, remboursement, entrée ou sortie d'espèces, poids à la main : avec le code d'un responsable. | Sells and takes payment. Discount, refund, cash in or out, weight typed by hand: with a manager's PIN. | yes (must follow the matrix; see Risks) |
| Users.Role.Manager.Desc | Tous les droits : articles, stock, utilisateurs, sauvegardes, réglages. Jamais d'autorisation demandée à la caisse. | Every right: items, stock, users, backups, settings. Never asked for approval at the till. | **yes, V1.1** (Minor 4) |
| Users.Role.ToManager | {0} aura tous les droits : articles, stock, utilisateurs, sauvegardes, réglages. | {0} will have every right: items, stock, users, backups, settings. | **yes, V1.1** (Minor 4) |
| Users.Role.ToCashier | {0} n'aura plus accès aux articles, au stock, aux utilisateurs, aux sauvegardes ni aux réglages. Remise et remboursement : avec l'autorisation d'un responsable. | {0} will no longer have access to items, stock, users, backups or settings. Discount and refund: with a manager's approval. | **yes, V1.1** (Minor 5) |
| Users.SaveFailed | Modification non enregistrée : le journal n'a pas pu être écrit. Rien n'a changé. | Change not saved: the log couldn't be written. Nothing changed. | **yes, V1.1** (USER-052) |
| Common.Save | Enregistrer | Save | yes |
| Users.Pin | Code PIN | PIN | yes |
| Users.ResetPin | Réinitialiser le code PIN | Reset PIN | yes |
| Users.ResetPin.Desc | Vous tapez un code provisoire ; {0} choisit le sien à sa prochaine connexion. | You type a temporary PIN; {0} chooses their own at next login. | yes |
| Users.Deactivate | Désactiver {0} | Deactivate {0} | yes |
| Users.Deactivate.Desc | {0} n'apparaît plus à la connexion. Ses tickets gardent son nom. | {0} is no longer shown at login. Their tickets keep their name. | yes |
| Users.Deactivate.Confirm | Désactiver {0} ? | Deactivate {0}? | yes |
| Users.Deactivate.ConfirmBody | {0} ne pourra plus se connecter. Ses tickets et le journal gardent son nom. | {0} won't be able to log in. Their tickets and the log keep their name. | yes |
| Users.Deactivate.Button | Désactiver | Deactivate | yes |
| Users.LastManager | Dernier compte responsable actif : il ne peut être ni désactivé ni passé caissier. Nommez d'abord un autre responsable. | Last active manager account: it can't be deactivated or made a cashier. Make someone else a manager first. | yes |
| Users.ChangeMyPin | Changer mon code PIN | Change my PIN | yes (same FR as `Menu.ChangeMyPin`) |
| Users.ChangeMyPin.Desc | Votre code actuel vous sera demandé. | You'll be asked for your current PIN. | yes |
| Users.Name | Nom affiché à la connexion | Name shown at login | yes |
| Users.NameTaken | « {0} » est déjà le nom d'un utilisateur actif. Ajoutez une lettre, par exemple « {0} B. ». | "{0}" is already an active user's name. Add a letter, for example "{0} B.". | yes (spec USER-004: "a message naming the clash") |
| Users.NeedNameRole | Choisissez un nom libre et un rôle. | Choose a free name and a role. | yes |
| Users.Next | Suivant : code provisoire | Next: temporary PIN | yes |
| Users.ProvisionalPin.Title | Code provisoire de {0} | Temporary PIN for {0} | yes |
| Users.ProvisionalPin.Hint | {0} le remplacera par le sien à sa première connexion. | {0} will replace it with their own at first login. | yes |
| Override.Title | Autorisation du responsable | Manager approval | no (spec USER-021) |
| Override.Manager | Responsable : {0} | Manager: {0} | no (Checkout) |
| ~~Override.LastTry~~ | ~~Code incorrect : encore 1 essai avant {0} min de blocage.~~ | ~~Wrong PIN: 1 more try before a {0}-min lock.~~ | **dropped in V1.3** (Q8a decided (a): the prompt uses `Login.LastTry`) |
| Override.AuditFailed | La caisse n'arrive pas à enregistrer : code de {0} refusé jusqu'à {1}. | The till can't save: {0}'s PIN refused until {1}. | **yes, V1.3** (finding 3; approval prompt, re-check, change-my-PIN; the same for a right or a wrong PIN; not drawn) |
| Override.Locked | Code de {0} refusé jusqu'à {1} | {0}'s PIN refused until {1} | **yes, V1.1** (title and retry reuse `Login.Locked`, `Login.Locked.Retry`) |
| Override.Locked.Body | La remise n'est pas appliquée. Touchez « Annuler » pour revenir au ticket. | The discount isn't applied. Tap "Cancel" to go back to the ticket. | **yes, V1.1** ({action} varies: remise, remboursement…) |
| Override.TooMany | Trop d'essais pour {0}. {1} peut autoriser. | Too many tries for {0}. {1} can approve. | **yes, V1.1** |
| Backup.SecondCopyFailed | La copie de sauvegarde vers {0} n'a pas pu être faite. Rebranchez la clé USB ou vérifiez le dossier réseau ; la caisse continue de fonctionner. | The backup copy to {0} couldn't be made. Plug the USB stick back in or check the network folder; the till keeps working. | **yes, proposed 2026-12-08, not drawn** ([[ADR-009 Local database and backup]] §4 addition: Manager-only warning after login, the copy runs in the background; stays until the next copy succeeds. {0} = the configured location as the Manager set it, e.g. « E:\ » or « \\BUREAU\Sauvegardes ». Kept here because no Backup note exists yet; it moves to the Backup and restore mockup note when that screen is drawn) |

## Spec gaps for the product-analyst (S)
Numbers stay stable across versions; dropped or moved items keep their number.
1. **S1. How a lock ends early** (Q3). Not written in USER-015, USER-017 or USER-042:
   - **a successful recovery** ends the login lock of that Manager. "Successful" = **the new PIN stored at step 5** (S17); the lock ends **in that transaction**. Accepting the code ends nothing, and « Annuler » before step 5 leaves the lock until its end time (V1.3, finding 1). A way around the lock, accepted because the code can't be guessed: about 60 bits, ADR-012 §8's recommendation, open until Sprint 8;
   - a Manager's PIN reset (USER-017) clears the user's wrong-PIN count and lock.
   - Source: [[ADR-012 Users roles and permissions]] §5 note of 2026-12-07: both events write `FailedCount` = 0 and clear `LockedUntilUtc` in the transaction that stores the new PIN, and clear any in-memory lock. **Decided 2026-12-08** (Q3 (a)), by the product owner's acceptance of that note. **Ready for the analyst**, citing that note.
2. **S2. A lock while logged in** (change-my-PIN, the USER-028 re-check), **Q7 decided (c) on 2026-12-08:** a Cashier, or the only active user, stays logged in for sales and PIN-gated actions wait until the end time; a Manager while another active user exists goes to the switch screen, cart kept (USER-016), with `Session.Locked.Switch`. Not covered by USER-015.
3. **S3. Maximum name length** (USER-004). A character count doesn't bound width: measured, a login tile holds **14 wide letters (« M », « W ») per two lines at 1366** (3 columns) and 20 at 1024 (2 columns); « Mahmoud Ben Mabrouka » (20 characters) needs 3 lines at 1366.
   - **What a hidden 3rd line does:** the tile clamps it, so two names that differ only after the second line look the same. Someone taps the wrong tile, types their own PIN, and each « Code PIN incorrect » counts toward **the other person's** lockout.
   - **Proposal:** a domain maximum of **20 characters** (simple to test), and the design guarantees 20 wide letters on two lines at both sizes: **2 columns at 1366 as at 1024** (tiles about 380 px wide instead of 270; 8 tiles before scrolling, enough for 2–6 users). The design change is drawn in the next Login version if the owner agrees; re-measured in Sprint 8 with the real font.
4. **S4. Type-back after a reissued recovery code** (USER-043), as at first run (USER-040).
5. **S5. How names compare** for the clash check (USER-004): case, accents, inner and outer spaces. Proposal: trim, collapse inner spaces, compare case- and accent-insensitive (« sami » = « Sami »; « Hédi » = « Hedi »).
6. **S6. First run interrupted** (V1.3, finding 2; [[ADR-009 Local database and backup]] §1 note l.22): first-run setup writes `till.json` **once, last**, when step 3 ends (temp name, flush, rename). The recovery code's hash **stays in memory** until then.
   - **A cut anywhere before the end** (step 1, 2 or 3) leaves no `till.json`, so the next start is a first run again: **setup starts from step 1, with a new recovery code**. The partial database (no `SessionOpened` row) is set aside, never deleted (same note).
   - A code that was shown but setup never finished never becomes valid; the paper copy is dead. When the till reports a set-aside interrupted setup (the signal line the architect adds to ADR-009 §1), step 2 says so (`Setup.Code.Restarted`, proposed, not drawn), so the Manager doesn't keep the old paper. The wording is conditional (« Si vous aviez recopié un code… ») because a cut at step 1 happens before any code is shown.
   - *(V1.2 said "resumes at step 3 after login" for a cut after step 2: withdrawn; nothing is stored before the end.)*
7. **S7. A non-last Manager deactivating or demoting themselves:**
   - Deactivating yourself: proposal: allowed. You leave through **the switch screen with the cart kept** (USER-016, ADR-012 §4), not a logout, since a logout is refused with an open cart. The confirmation says so.
   - Demoting yourself to Cashier: proposal: allowed; you stay logged in as a Cashier, and « Utilisateurs » closes since a Cashier can't see it. Both need the spec's word.
8. ~~S8~~ **Dropped**: USER-052 already covers a failed user change.
9. **S9. Covered**: ADR-013 §2a l.63 says the mandatory receipt fields block the opening of a sales session, not first run; the Shop sign-up checklist covers them. Step 3 now says it (`Setup.Shop.Required`).
10. **S10. Lockout write:** `PinLockout` and the `LockedOut` entry written in one transaction, with an in-memory lock as fallback. Source: [[ADR-012 Users roles and permissions]] §6 note of 2026-12-07 (proposed; a business note, accepted after the overnight wait and the reviewer). Ready for the analyst, citing that note.
11. **S11. Scanner bursts on login, PIN and prompt screens** are ignored and never count as an attempt. A burst counts as a scan only if it is **longer than 6 characters** and ends with Enter (a PIN is 6 digits at most; EAN-8 is the shortest common barcode). Source: ADR-008 §4 note of 2026-12-07 (proposed).
    - **Limit:** a scanned code of 6 characters or fewer reads as typed digits and **does count as a PIN attempt** (ADR-008 §4 note l.46).
    - Two notices: `Login.ScanIgnored` on login screens, `Login.ScanIgnoredInSession` on in-session screens (Flow 3).
12. ~~S12~~ **Moved to the lead**: "Reactivate a user" is a Feature Backlog item, only if Q5 goes (b).
13. **S13. Can't write, at login and at startup** (Q10): the startup probe (audit write, free space) sends a till that can't write to Startup failure, which shows the cause and offers a restore (USER-041) only for a failed database; at login, one text for a right or a wrong PIN, « Redémarrer Millime », and any unrecorded try locks that user in memory; **the same rule at the approval prompt, the re-check and change-my-PIN**, with `Override.AuditFailed` (V1.3, finding 3). Direction decided 2026-12-08 (Q10). Sources: [[ADR-009 Local database and backup]] §2 note (probe: free space, then the audit insert; two Startup failure causes) and [[ADR-012 Users roles and permissions]] §6 note (unstored right or wrong PIN; compromise C6), both proposed. Ready for the analyst.
14. **S14. The switch screen and the log:** which entry is written when the **same** user comes back through the switch screen (`UserSwitched` from Sami to Sami, `Login`, or nothing), and whether `Login` is written on a switch at all (USER-056 lists login, logout and switch as separate events).
15. **S15. The provisional-PIN flow and the log:** when `Login` is written (when the provisional PIN is accepted, or once the new PIN is set), and what « Annuler » leaves (a `Login` with no `Logout`, or nothing).
16. **S16. A new PIN equal to the current one:** allowed? For change-my-PIN (USER-014) and after a reset (USER-013, where the provisional PIN must be replaced). Proposal: refused in both, with « Choisissez un code différent de l'actuel. » (new text, not drawn).
17. **S17. When the recovery code is replaced** (USER-043, USER-042). V1.2's proposal ("at acceptance") could lock the only Manager out for good: a power cut or « Annuler » after the old code died and before the new one was kept left no working code. **New order (drawn, recheck):**
    1. code accepted (a login lock does **not** end here);
    2. new code shown (and sent to the printer);
    3. new code typed back from paper;
    4. the hash swapped **in one step** in `till.json` (temp file, then rename);
    5. new PIN (twice), then logged in. **The new PIN stored is the "successful recovery"; the lock ends in that transaction** (S1, ADR-012 §5 note).
    - **The old code stays valid until step 4.** « Annuler » or a power cut before it changes nothing; « Annuler » at step 5 leaves the new code valid, the PIN unchanged and any lock in place.
    - **Named limit:** the shoulder-reading risk remains for a flow abandoned before the type-back (decision 5).
    - **First run is different** (V1.3, finding 2): there `till.json` doesn't exist yet and is written once, at the end of setup; the code's hash waits in memory until then (S6).
    - **Still open** (with S6): decision 2026-12-09 at the earliest. Its step 5 lock rule is S1, decided 2026-12-08.

## Follow-ups (open items for other screens)
1. **Next Checkout version: the "Database write fails" state needs the restart route.** [[Sale finalisation]] l.324 now says "point to a restart"; Checkout's state still lacks it. Draw « Redémarrer Millime » there, the same button and wording as Login's `erreur` (Q10, `Login.AuditFailed`). Not edited now (lead, 2026-12-08).

## Assumptions
- **Synthetic people:**
  - Mounir is the only Manager; Sami and Yassine are Cashiers; Karim is deactivated (02/12/2026).
  - Rania is a second Manager in `retrograder`; Abdelkarim Ben Salah is a second Manager in the approval variants.
  - Mohamed Amine and Mohamed Ali appear in the `noms` check; Hamza is created in the « Nouvel utilisateur » states.
  - Monday 7 December 2026, 10:42.
- **Shop on step 3** (synthetic): « Supérette El Amen », 14, rue Ibn Khaldoun, 2036 Ariana, tax ID 1234567A/A/M/000 (13 characters, the structure of [[Legal & Fiscal Compliance]] l.151), store S01, till T01.
- **The recovery code** alphabet and format (12 symbols, 3 groups of 4, no 0/O/1/I) follow ADR-012 §8's **recommendation**; §8 is still open until Sprint 8. If storage changes, the screens don't; if the format changes, the keypad does.
- **The printed recovery slip's layout** belongs to [[Receipts & Printing]]; it is not designed here.
- **Printer states** only on connections that report status, as in Checkout V2.3 ("Printer status: what the till can know").
- **The Checkout menu's « Caisse » entries** are placeholders for the menu's own mockup; only « Mon compte » belongs here.
- Arabic is out of the MVP; no right-to-left layout yet.

## Costs and risks
- **The approval and menu sheets cover the pay slot (Q8a, Q8b).** This bends validated Checkout V2.3. If Q8a is refused, the short warning fits the one-Manager prompt, but the two-Manager prompt at 1024 needs another fix in the same Checkout version (effect on 2 lines, or the lock time on the name's line).
- **« Redémarrer Millime » needs the till host to restart itself** (start a new process, then exit). Small, but it is host work to plan with the WPF host; until then the button has nothing behind it.
- **Q10 rests on two proposed notes** ([[ADR-009 Local database and backup]] §2: probe and free-space check; [[ADR-012 Users roles and permissions]] §6: an unrecorded right or wrong try locks in memory). Both exist; until they are accepted the rule isn't binding. Their named compromise (C6): a disk that fills after startup gives one guess per user per restart.
- **A setup restarted after a cut** (S6) leaves a dead recovery code on the Manager's paper. `Setup.Code.Restarted` (proposed; needs the ADR-009 §1 signal of a set-aside setup) is the answer; without it the Manager may keep the wrong paper.
- **The in-memory lock on any unrecorded try** locks the right user too, for 5 minutes or until a restart. Accepted: they can't log in without a write anyway, and the restart is the action the screen asks for.
- **The recovery-code order (S17)** leaves a read code valid when the flow is abandoned before the type-back (decision 5). Chosen over a permanent lockout of the only Manager.
- **A big empty left panel at login** with 2–4 users (most shops). It reads as calm in the renders, but it is unused space; test on the real screen. More users scroll inside the panel.
- **Role descriptions repeat the permission matrix in words** (`Users.Role.Cashier.Desc`, `Users.Role.ToCashier`). If a matrix cell changes (open questions 2, 6, 10 of the spec: manual weight, `CashInOut`, `XReport`), the text must change in the same PR. Recommendation for Sprint 8: a test that fails when the matrix changes without the text (cheap, the matrix is one static table).
- **The lockout covers the override prompt** (USER-024): a cashier who mistypes the Manager's PIN 5 times locks the Manager out of login too, during the shift. That is the spec's intent (no guessing through the prompt), but it will surprise the owner once; the captions say it.
- **Step 3 is a placeholder.** If Shop settings (Sprint 3) changes the fields, step 3 follows it; the VAT regime text needs the compliance-researcher's check. No register field since V1.3 (decided 2026-12-08); if accountant Q5d says a ticket needs one, Shop settings and step 3 gain it back together with the receipt.
- **The switch screen without a way back** (Q4) costs a PIN entry after every mis-tap on « Changer d'utilisateur ».
- **Name entry needs a keyboard** (Q9).

## Versions
| Version | Date | Change | Feedback (who) |
|---|---|---|---|
| V1 | 2026-12-07 | First version from [[Users & Roles]] v0.4 in direction G3: login by name and PIN, wrong PIN, last-try warning (proposed), lockout and later tap, one user, login not recorded, user switch with the cart kept; first PIN, too simple, confirm, mismatch, forgotten PIN (Cashier, only Manager), change my PIN; recovery code typed, wrong, locked, reissued and printed, out of paper; first run (Manager, code without printer, type back, mismatch); users (re-check, list, role change, last Manager, name clash, ready, provisional PIN, deactivate, deactivated); approval with two Managers and with a locked Manager. 36 states, in-page audit at both sizes. | Lead brief, 2026-12-07 |
| V1.1 | 2026-12-07 | Reviewer's "fix first" pass, items C1, C2, M1–M9 and Minor 1–14 (§ Changes in V1.1). Highlights: <br>• change-my-PIN in the Checkout menu for every role; <br>• first run in 3 steps, with the store and the forced VAT regime done by the logged-in Manager; <br>• locks with one user and while logged in; <br>• scanner ignored at login; <br>• long names on 2 lines; <br>• type-back after a reissued code; <br>• one-Manager approval at the 4th and 5th wrong PIN; <br>• roles off the login tiles; <br>• the French fixes. <br>50 states; impeccable detector run and triaged; in-page audit clean at both sizes. | Reviewer via the lead, 2026-12-07 |
| V1.2 | 2026-12-07 | Correction pass on the reviewer's findings on V1.1 (§ Changes in V1.2): Q10 rebuilt on an audit-write probe at startup; Q3 restated (no lift button, reset clears the lock); Q8 split, with the measured finding that two Managers at 1024 need the tall sheet; menu over a cart with items, « Encaisser » hidden, two undecided entries removed; recovery field emptied on a wrong code; scanner rule > 6 characters; Q7 reasoning rewritten; S10, S11, S13 marked for the architect; RC vs RNE handed back; step 3 says what blocks a session; S-list renumbered stable (S3 measured, S13–S17 added). 51 states (`auto-4-court` added); in-page audit clean at both sizes. | Reviewer via the lead, 2026-12-07 |
| V1.2, 2026-12-07 recheck | 2026-12-07 | Edited in place after the reviewer's recheck (§ Changes in V1.2, recheck): `erreur` with « Redémarrer Millime » and one text for a right or a wrong PIN; new `erreur-ticket` (the kept ticket will be lost); recovery sequence redrawn in S17's order (old code valid until the type-back); `auto-bloque` preselects the Manager who can approve; matricule `1234567A/A/M/000`; Q3, Q7 (option (c), recommended), Q10 rewritten; S1, S6, S11, S13, S17 updated; three new texts not drawn (`Login.AuditFailed.Until`, `Login.ScanIgnoredInSession`, `Session.Locked.Switch`). 52 states; audit and detector clean. | Reviewer's recheck via the lead, 2026-12-07 |
| V1.3 | 2026-12-08 | New file (§ Changes in V1.3). Product owner decisions of 2026-12-08 recorded: **Q1, Q2, Q4–Q9 decided as recommended, Q10's direction decided**; RC/RNE option (b), so step 3 has **no register field** (`Setup.Shop.TradeRegister` removed; `install-magasin` redrawn). Q7 (c) drawn: `reauth-bloque` is the switch screen. Reviewer's final recheck: the recovery code ends a lock only when the new PIN is stored (finding 1); `till.json` written once at the end of first run, a cut restarts setup with a new code (finding 2); one write-failure rule at all four PIN checks, `Override.AuditFailed` (finding 3); stale "waits for the architect" lines now cite the proposed ADR-009 and ADR-012 notes (finding 11); N8 labelled. Then edited in place the same day (recheck): `Setup.Code.Restarted` reworded; **Q3 and S1 decided** by the owner's acceptance of the ADR-012 §5 note; Checkout follow-up recorded. **Still open:** the S6 and S17 parts (2026-12-09 at the earliest). 52 states; in-page audit 104 rows clean; detector `[]`. | Product owner decisions and reviewer's final recheck via the lead, 2026-12-08 |
