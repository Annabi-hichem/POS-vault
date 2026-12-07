---
type: mockup
screen: Login (PIN) and users
version: V1
status: draft
validated: 
---
# Mockup: Login (PIN) and users

> Files next to this note: `Login V1.html` (current), `png/V1-<state>.png` (1366×768, all 36 states; `png/V1-<state>-1024.png` for 9 states at 1024×768). **Never overwritten**: the next version is a new file.
> Static HTML at the till size: designed for **1366×768 touch**, checked at **1024×768**. Built with the `impeccable` skill, direction **G3** (reference: `Mockups/Checkout/Checkout V2.3.html`, validated 2026-12-06).
> **Open it:** the strip at the top (outside the till) picks the state, grouped Connexion / Code PIN / Code de secours / Installation / Utilisateurs / Autorisation, and the screen size, with a one-line French caption for the shop owner; arrow keys step through. `#state=pin&w=1024&clean` opens one state without the strip at its real pixel size. `#audit` opens a review-only page that renders every state at both sizes and measures them with Rubik loaded.
> Source: [[Users & Roles]] **v0.4** (requirement IDs below), [[ADR-012 Users roles and permissions]] (accepted 2026-12-06; §8 recovery code still open until Sprint 8). Per the spec, Login and PIN, Recovery code and the restore guard are **re-validated at the Sprint 8 kickoff**; this V1 may move with interviews 02–03.
> A **validated** mockup is the source of truth for Sprint 8 (login, PIN, lockout, recovery, users).

## Purpose and user story
- **User / role:** everyone at login; the Manager for the users screen and the recovery code; a Cashier and a Manager in the approval prompt.
- **Stories:**
  - As a cashier starting my shift, I want to tap my name and type my PIN, so that the till knows who sells, in two moves.
  - As the owner, I want to add, reset and deactivate staff accounts in a minute, so that nobody shares my PIN.
  - As the only Manager who forgot my PIN, I want a way back in that doesn't need the vendor, so that the shop can open.
- **Requirements covered:** USER-001, 002, 003, 004, 005, 006, 010, 011, 012, 013, 014, 015, 016 (the switch), 017, 021 (the Manager list), 024, 028, 040, 042, 043, 045 (text), 046, 052 (applied to login), with ADR-012 §4, §5, §8.
- **Not covered here** (and where they go):
  - USER-007, 020, 022, 023, 025, 027, 029, 050–055: domain rules or other screens (Checkout V2.3, Close/Z).
  - USER-016, logout refused with an open cart: a notice in the **Checkout** ticket slot (next Checkout version). On this screen the cart line says it is kept.
  - USER-026, Manager-only menu entries hidden from a Cashier: the **Checkout** menu (not drawn in Checkout V2.3 either).
  - USER-041, restore when the database fails its startup check: the **Backup and restore** and **Startup failure** screens (Sprint 8, not in the inventory yet, Team review #49). Here only the entry point « Restaurer une sauvegarde » on first run (ADR-012 §8, open point "restore onto a new PC").
  - USER-044, issue a new recovery code from the settings: **Settings** screen.
  - USER-047, USER-056: no UI. They are audit entries; the captions say when they are written.

## Layout (one pattern, the checkout's)
- **Status bar** (60 px), as in Checkout: logo, the logged-in user's pill (only once someone is logged in), device problems only, date and time. « Retour à la caisse » on the users screen. Nothing at login that the till can't know.
- **Left panel** (the ticket's place): who and why. At login, one **tile per active user** (3 columns at 1366, 2 at 1024; 112 / 100 px high). On the users screen, the list. On the recovery and first-run screens, the explanation and the code shown once.
- **Right column** (the checkout's task column, 500 / 380 px): the task. **One PIN component everywhere** (login, PIN change, re-check, provisional PIN, first run): title row of fixed height, a hint slot of fixed height, the masked field, a message slot of fixed height (68 px, 3 lines at 18 px), the 3 × 4 keypad, a fixed foot (« Code PIN oublié ? »). Result: **the keypad keeps one rectangle in all 13 PIN states** (audit: 867,369 466 × 302 at 1366; 645,393 346 × 278 at 1024).
- **Recovery code keypad:** only the **32 symbols that exist** (2–9 and A–Z without I and O, ADR-012 §8), 8 columns at 1366, 6 at 1024, keys 51 × 80 / 51 × 66 px. It keeps one rectangle in all 4 code states.
- **Approval states** use Checkout V2.3's grid and sheet unchanged.

**Colour, one rule per meaning (UI-UX Principles):**
- **Blue** stays on G3's surfaces: ground wash, logo tile, the logged-in user's avatar, the total card (approval states only). **User tiles and list initials are neutral**: they are controls, and blue never sits on a control.
- **Selected** = 2 px ink edge + check icon (tiles, list row, role choice), never a colour.
- **Green** = the one action that moves forward: « Valider », « Enregistrer », « Suivant : code provisoire », « J'ai gardé le code », « J'ai recopié le code ». One per screen. Absent, not greyed, when nothing can move forward (« Suivant » before a free name and a role; « Enregistrer » before a change). Exception kept from Checkout V2.3: the keypad's « Valider » is shown disabled under 4 digits, because the key must keep its cell.
- **Red** = what the user asked for did not happen: wrong PIN, too simple, codes differ, name taken, wrong recovery code, the moment of a lockout, login not recorded.
- **Amber** = a device: printer out of paper while printing the recovery code.
- **Neutral:** everything else, « Désactiver » included (protected by an inline confirmation, not by colour).

**Motion:** none on these screens. No shake on a wrong PIN, no ticking countdown: a lock shows its **end time** (« jusqu'à 10:47 »), which is static and true. The approval sheet keeps Checkout V2.3's rise; none under `prefers-reduced-motion`.

## Flows
1. **Login (main path):** tap your name (1) → type the PIN → « Valider » (2). Physical keyboard: digits, then Enter. With **one active user** (the owner alone, spec case (a)), the name is preselected: PIN, then « Valider » (USER-003).
2. **Wrong PIN:** the field clears, red edge, « Code PIN incorrect. » (USER-010). At the **4th** wrong PIN in a row, the message adds « Encore 1 essai avant 5 minutes de blocage. » (proposed, decision 1). At the **5th**, the keypad gives way to « Trop d'essais. Réessayez dans 5 minutes. » and the end time; the tile shows the lock and « jusqu'à 10:47 »; other users log in normally (USER-015). Tapping the locked user later shows the end time, without red.
3. **Provisional PIN (USER-013):** after a creation or a reset, the first login asks for a new PIN before any other screen: new PIN (rule stated up front) → same PIN again. « 1234 » or « 0000 » refused at the first step (USER-011); two different codes send you back to the first step, nothing saved.
4. **Change my PIN (USER-014):** users screen → own row → « Changer mon code PIN » → current PIN (counts toward lockout) → new PIN twice.
5. **Switch user (USER-016):** from Checkout, « Changer d'utilisateur » (one tap) → this screen with the cart line « Ticket en cours gardé : 7 lignes · 17,927 DT … » → name → PIN. **The user who switched must type their PIN too** (decision 4).
6. **Forgotten PIN (USER-017, 042):** a Cashier is told to ask a Manager, nothing else. A Manager: « Un autre responsable peut réinitialiser votre code » when another Manager exists (not drawn); otherwise the recovery code → new PIN twice → **a new recovery code shown once and sent to the printer** (USER-043) → « J'ai gardé le code ».
7. **First run (USER-002, 040):** the only screen: first Manager's name and PIN (twice) → the recovery code shown once → « J'ai recopié le code » (no printer is set up yet at install, the usual case) → type it back from paper; a mismatch keeps setup open and offers « Revoir le code ». No sale before the end. « Restaurer une sauvegarde » sits next to a fresh setup (ADR-012 §8).
8. **Users (Manager):** Menu → « Utilisateurs » → **PIN asked again** (USER-028) → list on the left, the selected user's sheet on the right:
   - role: two choices, the line under them says what the role allows; a change shows « Enregistrer »;
   - « Réinitialiser le code PIN » → provisional PIN (same screen as creation);
   - « Désactiver … » → inline confirmation → the user moves under « Désactivés » (USER-005);
   - the **last active Manager** sees neither role change nor deactivation, and a line saying why (USER-006);
   - « Nouvel utilisateur » → name (checked while typed, USER-004) and role (no default, USER-001) → « Suivant : code provisoire » → provisional PIN twice.
9. **Manager approval with two Managers (USER-021, 024):** the prompt lists the active Managers as two choices; a locked Manager shows the lock and its end time, and « Trop d'essais pour Mounir. »; the other Manager can still approve. With one Manager, Checkout V2.3's prompt (no list) stands.

## States (each one shown in the mockup)
| Group | State in the page | Template state | IDs |
|---|---|---|---|
| Connexion | Choisir son nom | Empty (nobody chosen) | USER-010 |
| | Code en cours (4 chiffres) | — | USER-010, 012 |
| | Code PIN incorrect | Error (input) | USER-010 |
| | 4e code faux : dernier essai | Warning (proposed) | USER-015 |
| | Blocage : 5e code faux | No permission (locked) | USER-015 |
| | Sami touché pendant le blocage | No permission (locked) | USER-015 |
| | Un seul utilisateur | — | USER-003 |
| | Erreur : connexion non enregistrée | Error (system) | USER-052, 056 |
| | Changer d'utilisateur, ticket gardé | — | USER-016 |
| Code PIN | Code provisoire : choisir le sien | — | USER-013 |
| | Code trop simple (1234) | Error (input) | USER-011 |
| | Confirmer le nouveau code | — | USER-013 |
| | Les deux codes diffèrent | Error (input) | USER-013 |
| | Code oublié : caissier | No permission | USER-017 |
| | Code oublié : seul responsable | — | USER-017, 042 |
| | Changer mon code (code actuel) | — | USER-014 |
| Code de secours | Saisie du code de secours | — | USER-042, 045 |
| | Code de secours incorrect | Error (input) | USER-046, 047 |
| | Code de secours : 5 essais faux | No permission (locked) | USER-046 |
| | Nouveau code de secours (imprimé) | Loading (no progress claimed: « envoyé à l'imprimante ») | USER-043 |
| | Imprimante : plus de papier | Printer out of paper | USER-043 |
| Installation | Premier démarrage : le responsable | Empty (no user) | USER-002 |
| | Code de secours (pas d'imprimante) | Printer offline (none set up) | USER-040 |
| | Retaper le code de secours | — | USER-040 |
| | Code retapé différent | Error (input) | USER-040 |
| Utilisateurs | Ouvrir Utilisateurs : code redemandé | No permission (re-check) | USER-028 |
| | Liste, Sami choisi | — | USER-004, 005 |
| | Passer Sami responsable | — | USER-001 |
| | Le seul responsable | No permission (rule) | USER-006, 014 |
| | Nouvel utilisateur : nom déjà pris | Error (input) | USER-004, 001 |
| | Nouvel utilisateur : prêt | — | USER-001, 004 |
| | Code provisoire | — | USER-004, 013 |
| | Désactiver Yassine : confirmation | — | USER-005 |
| | Yassine désactivé | — | USER-005 |
| Autorisation | Deux responsables : choisir | — | USER-021 |
| | Responsable bloqué dans la demande | No permission (locked) | USER-024 |

- [x] Empty · [x] Error (input and system) · [x] Printer out of paper · [x] Printer offline (none set up at install) · [x] No permission (lock, re-check, Cashier path, last Manager) · Loading: **none drawn on purpose**. A PIN check is one PBKDF2 hash, ~200 ms at most on the slowest PC (ADR-012 §4): a spinner would flash. The pressed « Valider » is the feedback; Sprint 8 measures it.
- [ ] **Offline (no server): not applicable.** The MVP has no server (ADR-001; users are till-owned, ADR-012 C5).
- [ ] **Scale: not applicable** on these screens.
- **Not drawn** (same patterns): reset of a PIN (the provisional-PIN screen with « Nouveau code provisoire de Sami »); the confirm step of a provisional PIN (same as `confirmer`); « Code PIN oublié ? » when another Manager exists; the recovery code typed as a PIN (refused as a wrong PIN, USER-045); the Windows touch keyboard over a name field.

## Measured (in-page audit, `#audit`, both sizes, all 36 states, Rubik loaded)
- Overflow, elements outside their panel or control, clipped text, **targets under 48 px: 0** at both sizes.
- PIN keypad keys **150 × 70** (1366) / **110 × 64** (1024); approval keypad 150 × 58 / **110 × 50** at 1024 (the tightest, still ≥ 48). Recovery keys 51 × 80 / 51 × 66.
- Smallest text **16 px** (date, list role and flags, as in Checkout). Safety and message texts 18 px.
- Contrast with the glare model (+0.05 luminance): ink on key 9.15:1, secondary on key 6.01:1, edge on the darkest ground 3.26:1, red on white 5.25:1, amber on white 4.91:1, white on green 4.07–5.06:1. Disabled « Valider » text 2.82:1 with glare: an inactive key, not text to read.
- The impeccable detector was **not run**: my brief allows Bash only to render screenshots.

## Decisions taken in this mockup (proposals, for the product owner's OK)
1. **Name first, then PIN; no preselection** when several users exist, preselected when only one (USER-003). Why: the name is what makes shared PINs safe (USER-010); preselecting the last user would make the next person log in as someone else when they type fast.
2. **Lock shown as an end time, not a countdown.** True, readable from a distance, and nothing moves.
3. **The PIN component is identical everywhere**, and its keypad never moves between states. Muscle memory on a touch keypad is the point.
4. **Every new PIN is typed twice**, provisional ones included. A mistyped provisional PIN would otherwise lock the user out until a second reset.
5. **The recovery code is typed on a 32-symbol keypad and shown in clear while typed.** The pad can't produce a 0/O or 1/I mix-up, and the code is replaced right after use (USER-043), so showing it costs nothing.
6. **Name clash checked while typing; « Suivant » appears only when the name is free and a role is chosen.** The domain still refuses (USER-001, 004); the screen just never offers the refusal.
7. **The last Manager's sheet doesn't offer** role change or deactivation, and says why. A button that only refuses teaches nothing.
8. **Login is refused if its audit entry can't be written** (USER-052 applied to USER-056, ADR-012 §6 "In every case: no entry, no action").
9. **Gender-neutral French where it costs nothing**: « Encore 1 essai avant 5 minutes de blocage », « Connexion de Sami bloquée », « Trop d'essais pour Mounir », « Dernier compte responsable actif ». The role labels themselves are decision 6 below.

## Decisions needed from the product owner
1. **Warn at the 4th wrong PIN?** (« Code PIN incorrect. Encore 1 essai avant 5 minutes de blocage. »)
   - Options: (a) warn; (b) spec as written, no warning.
   - **Recommendation: (a).** A cashier with a queue who hits a 5-minute lock by surprise blocks the till; the rule is no secret to an attacker, so the warning gives nothing away.
2. **Lock wording:** keep the spec's « Trop d'essais. Réessayez dans 5 minutes. » at the moment of the lock, and add the end time (« 10:47 ») plus « Connexion de Sami bloquée jusqu'à 10:47 » when the user is tapped later.
   - **Recommendation: yes.** Two minutes later, "in 5 minutes" is false; the end time stays true. Spec text kept; the additions need the analyst to add them to USER-015.
3. **Can a Manager lift a lockout early?**
   - Options: (a) no; (b) yes, from the users screen, audited.
   - **Recommendation: (a)** for v1. Five minutes is short, and another user can take the till meanwhile; (b) adds a path to test and a way to defeat the lock with a shared Manager PIN.
4. **« Changer d'utilisateur » screen without a way back:** the user who switched must type their PIN to come back.
   - **Recommendation: yes.** The screen is then safe to leave unattended; a mis-tap costs one PIN entry.
5. **Reactivate a deactivated user?** Not in v0.4 (USER-005 only says "deactivated, never deleted").
   - Options: (a) « Réactiver » on a deactivated user's sheet, Manager only, audited, with a provisional PIN; (b) no: create a new account.
   - **Recommendation: (a).** Seasonal staff come back; (b) splits one person's history across two accounts. Needs a USER requirement from the product-analyst.
6. **Role labels for women:** « Caissier » on a woman's tile reads wrong in French; « Responsable » is fine for both.
   - Options: (a) keep « Caissier » for everyone; (b) a neutral label, « Caisse »; (c) a per-user form (« Caissier » / « Caissière »), which needs a field when creating a user.
   - **Recommendation: (c)** if the product owner accepts one more choice at creation (two tiles, like the role); otherwise (a). (b) reads as a place, not a person. Check with shop 01 how staff are addressed.
7. **First-run step for the store and till codes** (spec open question 1: "set by the first-run setup"): not drawn. **Recommendation:** a step before « Premier responsable », designed with the Settings screen (ADR-013 store fiscal profile), so the store settings live in one place; the lead routes it.
8. **Name entry on a till without a keyboard:** the Windows touch keyboard covers the lower half of the screen (role choices, « Suivant »). Same question as Checkout's search. **Recommendation:** the Windows touch keyboard for v1 (names are typed rarely), checked on the target screen in Sprint 8; our own keyboard only if it hides « Suivant ».

## Texts (resource files)
"New?" = needs the product owner's OK. "spec" = wording fixed by [[Users & Roles]]; "Checkout" = already approved with Checkout V2.3.

| Resource key | FR | EN | New? (needs OK) |
|---|---|---|---|
| Login.Title | Qui est à la caisse ? | Who's at the till? | yes |
| Login.Idle | Touchez votre nom, puis tapez votre code PIN. | Tap your name, then type your PIN. | yes |
| Login.Hint | Tapez votre code PIN. | Type your PIN. | yes |
| Pin.Placeholder | Code PIN (4 à 6 chiffres) | PIN (4 to 6 digits) | no (Checkout `Override.PinPlaceholder`; one shared key recommended) |
| Pin.Confirm | Valider | Confirm | no (Checkout `Override.Confirm`) |
| Pin.Delete | Effacer | Delete | yes (accessible name) |
| Login.Forgot | Code PIN oublié ? | Forgot your PIN? | no (spec USER-017) |
| Login.WrongPin | Code PIN incorrect. | Wrong PIN. | no (spec USER-010) |
| Login.LastTry | Code PIN incorrect. Encore 1 essai avant {0} minutes de blocage. | Wrong PIN. 1 try left before a {0}-minute lock. | **yes** (decision 1) |
| Login.Locked | Trop d'essais. | Too many tries. | no (spec USER-015) |
| Login.Locked.Retry | Réessayez dans {0} minutes. | Try again in {0} minutes. | no (spec USER-015) |
| Login.Locked.Others | Les autres utilisateurs peuvent se connecter : touchez votre nom. | Other users can log in: tap your name. | yes |
| Login.LockedUntil | Connexion de {0} bloquée jusqu'à | {0}'s login locked until | **yes** (decision 2) |
| Login.LockedUntil.Why | Après 5 codes faux de suite, la connexion attend 5 minutes. Les autres utilisateurs peuvent se connecter. | After 5 wrong PINs in a row, login waits 5 minutes. Other users can log in. | yes |
| Login.Tile.LockedUntil | jusqu'à {0} | until {0} | yes (tile, with a lock icon; accessible name « {0}, connexion bloquée jusqu'à {1} ») |
| Login.AuditFailed | Connexion impossible : le journal n'a pas pu être écrit. Si cela continue, redémarrez la caisse. | Can't log in: the log couldn't be written. If this keeps happening, restart the till. | yes |
| Checkout.Bar.SwitchUser | Changer d'utilisateur | Switch user | no (spec USER-016) |
| Switch.CartKept | Ticket en cours gardé : {0} lignes · {1} DT. Il sera encaissé au nom de la personne qui se connecte. | Current ticket kept: {0} lines · {1} DT. It will be paid under the name of whoever logs in. | yes |
| Role.Cashier | Caissier | Cashier | no (Checkout); see decision 6 |
| Role.Manager | Responsable | Manager | yes |
| Pin.New.Title | Votre code PIN | Your PIN | yes |
| Pin.New.HintProvisional | Le responsable vous a donné un code provisoire : choisissez le vôtre. | The manager gave you a temporary PIN: choose your own. | yes |
| Pin.Rule | 4 à 6 chiffres, sans chiffres tous identiques (0000) ni suite (1234). | 4 to 6 digits, not all the same (0000) and not a sequence (1234). | yes |
| Pin.TooSimple | Code trop simple : ni chiffres tous identiques (0000), ni suite (1234). | PIN too simple: not all the same digit (0000), not a sequence (1234). | yes |
| Pin.Confirm.Title | Confirmez votre code | Confirm your PIN | yes |
| Pin.Confirm.Hint | Tapez le même code une deuxième fois. | Type the same PIN again. | yes |
| Pin.Mismatch | Les deux codes ne sont pas les mêmes. Choisissez votre code à nouveau. | The two PINs don't match. Choose your PIN again. | yes |
| Pin.Change.Title | Changer mon code PIN | Change my PIN | yes |
| Pin.Change.Hint | D'abord votre code actuel. | First, your current PIN. | yes |
| Common.Cancel | Annuler | Cancel | no (Checkout) |
| Common.Back | Retour | Back | no (Checkout V2.3, « Autre montant ») |
| Forgot.Title | Code PIN oublié | Forgotten PIN | yes |
| Forgot.Cashier | Demandez à un responsable de réinitialiser votre code dans « Utilisateurs ». Vous choisirez ensuite un nouveau code à la connexion. | Ask a manager to reset your PIN in "Users". You'll then choose a new PIN when you log in. | yes |
| Forgot.OnlyManager | Aucun autre responsable n'est enregistré. Le code de secours, imprimé ou recopié à l'installation, vous permet de choisir un nouveau code PIN. | No other manager is set up. The recovery code, printed or copied at installation, lets you choose a new PIN. | yes |
| Forgot.OtherManager | Un autre responsable peut réinitialiser votre code. Sinon, utilisez le code de secours. | Another manager can reset your PIN. Otherwise, use the recovery code. | yes (not drawn) |
| Forgot.UseRecovery | Saisir le code de secours | Enter the recovery code | yes |
| Recovery.Title | Code de secours | Recovery code | yes |
| Recovery.TypeHint | Tapez les 12 caractères du code imprimé ou recopié à l'installation de la caisse, groupés par 4. | Type the 12 characters of the code printed or copied when the till was installed, in groups of 4. | yes |
| Recovery.Purpose | Ce code sert à choisir un nouveau code PIN de responsable. Il ne remplace pas un code PIN à la connexion. | This code lets you choose a new manager PIN. It doesn't work as a PIN at login. | yes |
| Recovery.Replaced | Après usage, la caisse en donne un nouveau, et celui-ci ne marche plus. | Once used, the till gives you a new one, and this one stops working. | yes |
| Recovery.CheckPaper | Vérifiez les lettres sur votre papier : le clavier ne contient ni 0 ni O, ni 1 ni I. | Check the letters on your paper: the keypad has no 0 or O, no 1 or I. | yes |
| Recovery.Wrong | Code de secours incorrect. | Wrong recovery code. | yes |
| Recovery.TooMany.Retry | Réessayez à {0} | Try again at {0} | yes (title reuses `Login.Locked`) |
| Recovery.New.Title | Nouveau code de secours | New recovery code | yes |
| Recovery.New.OldDead | L'ancien code ne marche plus. | The old code no longer works. | yes |
| Recovery.New.Keep | Ce code ne s'affichera plus. Gardez-le sur papier, hors de la caisse : il remplace le code PIN d'un responsable et sert à restaurer une sauvegarde. | This code won't be shown again. Keep it on paper, away from the till: it replaces a manager's PIN and is used to restore a backup. | yes |
| Recovery.Keep.Title | Garder le code | Keep the code | yes |
| Recovery.Sent | Code envoyé à l'imprimante. Rien n'est sorti ? Réimprimez. | Code sent to the printer. Nothing came out? Reprint. | yes (pattern of Checkout `Checkout.Done.SentBody`) |
| Checkout.Reprint | Réimprimer | Reprint | no (Checkout) |
| Checkout.Device.PrinterOutOfPaper | Imprimante : plus de papier | Printer: out of paper | no (Checkout) |
| Checkout.Done.PrintFailed | Impression impossible : plus de papier | Can't print: out of paper | no (Checkout) |
| Recovery.PrintFailedBody | Changez le rouleau, puis réimprimez. Ou recopiez le code à la main. | Change the roll, then reprint. Or copy the code by hand. | yes |
| Recovery.Kept | J'ai gardé le code | I've kept the code | yes |
| Setup.Manager.Title | Premier responsable | First manager | yes |
| Setup.Manager.Step | Étape 1 sur 2. Ce compte a tous les droits ; vous ajouterez les caissiers ensuite. | Step 1 of 2. This account has every right; you'll add cashiers afterwards. | yes |
| Setup.Name | Votre nom | Your name | yes |
| Setup.NameHint | Le nom affiché sur l'écran de connexion. | The name shown on the login screen. | yes |
| Setup.Pin.Hint | Vous le taperez à chaque connexion. | You'll type it at every login. | yes |
| Setup.Restore.Question | Cette caisse a déjà servi et vous avez une sauvegarde ? | Has this till been used before, and do you have a backup? | yes |
| Setup.Restore | Restaurer une sauvegarde | Restore a backup | no (ADR-012 §8, spec USER-041) |
| Setup.Code.Step | Étape 2 sur 2. | Step 2 of 2. | yes |
| Setup.Code.Purpose | Si vous oubliez votre code PIN, ce code vous permet d'en choisir un nouveau. Il sert aussi à restaurer une sauvegarde si la caisse ne démarre plus. | If you forget your PIN, this code lets you choose a new one. It is also used to restore a backup if the till no longer starts. | yes |
| Setup.Code.Once | Il ne s'affichera plus après l'installation. Gardez-le sur papier, hors de la caisse. | It won't be shown again after installation. Keep it on paper, away from the till. | yes |
| Setup.NoPrinter | Aucune imprimante n'est encore réglée. Recopiez les 12 caractères sur papier. | No printer is set up yet. Copy the 12 characters onto paper. | yes |
| Setup.Copied | J'ai recopié le code | I've copied the code | yes |
| Setup.Check.Title | Vérification | Check | yes |
| Setup.Check.Hint | Tapez le code de secours depuis votre papier. Ainsi, vous savez qu'il est bien recopié. | Type the recovery code from your paper, so you know it's copied right. | yes |
| Setup.Check.Show | Revoir le code | See the code again | yes |
| Setup.Check.Mismatch | Pas le même code. Vérifiez votre papier. | Not the same code. Check your paper. | yes |
| Users.Title | Utilisateurs | Users | yes |
| Users.Count | {0} actifs · {1} responsable | {0} active · {1} manager | yes (plural forms: `{1} responsables` when > 1) |
| Users.New | Nouvel utilisateur | New user | yes |
| Users.You | Vous | You | yes |
| Users.Provisional | Code provisoire | Temporary PIN | yes |
| Users.Section.Deactivated | Désactivés | Deactivated | yes |
| Users.DeactivatedOn | Désactivé le {0} | Deactivated on {0} | yes (decision 6 applies) |
| Users.DeactivatedBy | Désactivé le {0} par {1} | Deactivated on {0} by {1} | yes |
| Users.Deactivated.Desc | N'apparaît plus à la connexion ; son code est refusé. Ses tickets et le journal gardent son nom. | No longer shown at login; their PIN is refused. Their tickets and the log keep their name. | yes |
| Users.Reauth.Body | Les comptes et les codes sont protégés : votre code est demandé à chaque ouverture, même si vous êtes déjà connecté. | Accounts and PINs are protected: your PIN is asked each time you open this page, even if you're already logged in. | yes |
| Users.Reauth.Title | Code PIN de {0} | {0}'s PIN | yes |
| Users.Reauth.Hint | Confirmez que c'est bien vous. | Confirm it's you. | yes |
| Users.Role | Rôle | Role | yes |
| Users.Role.Cashier.Desc | Vend et encaisse. Remise, remboursement, entrée ou sortie d'espèces, poids à la main : avec le code d'un responsable. | Sells and takes payment. Discount, refund, cash in or out, weight typed by hand: with a manager's PIN. | yes (must follow the matrix; see Risks) |
| Users.Role.Manager.Desc | Tous les droits : produits, stock, utilisateurs, sauvegardes, réglages. Aucun code demandé à la caisse. | Every right: products, stock, users, backups, settings. Never asked for a PIN at the till. | yes |
| Users.Role.ToManager | {0} aura tous les droits : produits, stock, utilisateurs, sauvegardes, réglages. | {0} will have every right: products, stock, users, backups, settings. | yes |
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
| Users.ChangeMyPin | Changer mon code PIN | Change my PIN | yes |
| Users.ChangeMyPin.Desc | Votre code actuel vous sera demandé. | You'll be asked for your current PIN. | yes |
| Users.Name | Nom affiché à la connexion | Name shown at login | yes |
| Users.NameTaken | « {0} » est déjà le nom d'un utilisateur actif. Ajoutez une lettre, par exemple « {0} B. ». | "{0}" is already an active user's name. Add a letter, for example "{0} B.". | yes (spec USER-004: "a message naming the clash") |
| Users.NeedNameRole | Choisissez un nom libre et un rôle. | Choose a free name and a role. | yes |
| Users.Next | Suivant : code provisoire | Next: temporary PIN | yes |
| Users.ProvisionalPin.Title | Code provisoire de {0} | Temporary PIN for {0} | yes |
| Users.ProvisionalPin.Hint | {0} le remplacera par le sien à sa première connexion. | {0} will replace it with their own at first login. | yes |
| Users.BackToTill | Retour à la caisse | Back to the till | yes |
| Override.Title | Autorisation du responsable | Manager approval | no (spec USER-021) |
| Override.TooMany | Trop d'essais pour {0}. | Too many tries for {0}. | yes |

## Assumptions
- Synthetic people: Mounir (only Manager), Sami and Yassine (Cashiers), Karim (deactivated 02/12/2026); Rania as a second Manager in the approval variant only; Hamza created in the « Nouvel utilisateur » states. Monday 7 December 2026, 10:42.
- The recovery code alphabet and format (12 symbols, 3 groups of 4, no 0/O/1/I) follow ADR-012 §8's **recommendation**; §8 is still open until Sprint 8. If storage changes, the screens don't; if the format changes, the keypad does.
- The printed recovery slip's layout belongs to [[Receipts & Printing]]; it is not designed here.
- Printer states only on connections that report status, as in Checkout V2.3 ("Printer status: what the till can know").
- Arabic is out of the MVP; no right-to-left layout yet.

## Costs and risks
- **A big empty left panel at login** with 2–4 users (most shops). It reads as calm in the renders, but it is unused space; test on the real screen. More users scroll inside the panel.
- **Role descriptions repeat the permission matrix in words** (`Users.Role.Cashier.Desc`). If a matrix cell changes (open questions 2, 6, 10 of the spec: manual weight, `CashInOut`, `XReport`), the text must change in the same PR. Recommendation for Sprint 8: a test that fails when the matrix changes without the text (cheap, the matrix is one static table).
- **Lockout covers the override prompt** (USER-024): a cashier who mistypes the Manager's PIN 5 times locks the Manager out of login too, during the shift. That is the spec's intent (no guessing through the prompt), but it will surprise the owner once; the captions say it.
- **The switch screen without a way back** (decision 4) costs a PIN entry after every mis-tap on « Changer d'utilisateur ».
- **Name entry needs a keyboard** (decision 8).

## Versions
| Version | Date | Change | Feedback (who) |
|---|---|---|---|
| V1 | 2026-12-07 | First version from [[Users & Roles]] v0.4 in direction G3: login by name and PIN, wrong PIN, last-try warning (proposed), lockout and later tap, one user, login not recorded, user switch with the cart kept; first PIN, too simple, confirm, mismatch, forgotten PIN (Cashier, only Manager), change my PIN; recovery code typed, wrong, locked, reissued and printed, out of paper; first run (Manager, code without printer, type back, mismatch); users (re-check, list, role change, last Manager, name clash, ready, provisional PIN, deactivate, deactivated); approval with two Managers and with a locked Manager. 36 states, in-page audit at both sizes. | Lead brief, 2026-12-07 |
