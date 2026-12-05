---
type: brainstorm
status: idea
date: 2026-12-05
---
# Hardware market options (Tunisia)

## Question / topic
Which receipt printer, checkout scale, label scale and barcode scanner should we pick **now**, from what is really sold in Tunisia, so the mockups and Sprint 2 don't wait for the return visit to shop 01? This is research for a choice, not a decision. Inputs: [[Hardware]], [[ADR-008 Hardware abstraction]], [[MVP Scope]], [[Team review 2026-12-03]] (#41, #50), [[2026-12-03 Entretien 01 - epicerie]].

### How to read this note
- **Source grades:** **A** = manufacturer document; **B** = reseller or comparison page (Mytek, Tunisianet, Spacenet, Primini…); **C** = third-party mirror, forum or blog.
- **Prices** are in TND, TTC as shown. I saw them on **2026-12-05**, in search-engine extracts of the reseller pages. I could not open the pages themselves in this run, so every price is "as indexed": **check the live page before buying.** Where Primini shows a dated price history, the date is given.
- "Not found" means not found in this run. It doesn't mean it doesn't exist.

## Options worth keeping

### a. Receipt printers (thermal, ESC/POS)
| Tier | Model | Price (TND) | Where (Tunisia) | Talks to the PC | Docs | Risk for us |
|---|---|---|---|---|---|---|
| Budget 80 mm | **Xprinter XP-T80A** | 225 (promo, was 299); another listing 249 | [Spacenet](https://spacenet.tn/imprimante-thermique/60199-imprimante-pointe-de-vente-thermique-t80a-noir.html) (B) | USB | Windows driver page named in the XP-80T manual, [xprinter.net](https://www.xprinter.net/Download_Details/3.html) (C, via [manuals.plus](https://manuals.plus/ae/1005006840650581)). No official programming manual found. | Cutter, drawer port and code pages **not confirmed** on the listing. No official ESC/POS reference found. |
| Budget 80 mm | **Xprinter XP-K200** | 259 (promo, was 399) | [Spacenet](https://spacenet.tn/imprimante-thermique/60204-imprimante-pointe-de-vente-thermique-k200-noir.html) (B) | USB (description also says LAN; spec table says Ethernet "Non") | As above | Same, plus contradictory interface data on the page. |
| Budget 80 mm | **"RP80" USB** (Rongta model name; Spacenet ref. `NLS-RP80U`) | 249 (Spacenet); 259 (Tunisianet); Ethernet version 329 (Spacenet) | [Spacenet](https://spacenet.tn/imprimante-point-de-vente/56541-imprimante-point-de-vente-thermique-rp80-usb-noir.html), [Tunisianet](https://www.tunisianet.com.tn/imprimante-professionnelle/24987-imprimante-point-de-vente-thermique-rp80-usb.html), [Mytek](https://www.mytek.tn/imprimante-thermique-rp80-usb-noir.html) (B) | USB; RJ11 drawer port (Tunisianet) | Rongta RP80 user manual: ESC/POS, drawer RJ11 24 V 1 A, **10 code pages: PC437, Katakana, PC850, PC860, PC863, PC865, WPC1252, PC866, PC852, PC858** ([manualmachine](https://manualmachine.com/rongtatechnology/rp80use/10805768-user-manual), C) | **No Arabic code page** in that list. The `NLS-` reference suggests the Spacenet unit may not be a Rongta at all, so the manual may not apply. |
| **Recommended** 80/58 mm | **Epson TM-T20III** (011 = USB + serial; 012 = Ethernet) | 011: **419** (Primini; 429 on 2026-06-20). 012: 449 (Primini), 459 (Spacenet) | [Primini 011](https://primini.tn/prix/7826/epson-tm-t20iii-011-usb-serial-ps-blk-eu), [Primini 012](https://primini.tn/prix/15377/epson-tm-t20iii-012-ethernet-ps-blk-eu), [Spacenet](https://spacenet.tn/impression/41119-imprimante-de-ticket-thermique-epson-tm-t20iii-ethernet-noir-c31ch51012.html), [Mytek](https://www.mytek.tn/imprimante-thermique-de-ticket-pos-epson-tm-t20iii-ethernet-noir.html), [Tunisianet](https://www.tunisianet.com.tn/imprimante-professionnelle/43877-imprimante-de-ticket-thermique-epson-tm-t20iii-reseau-noir.html) (B) | USB + serial, or Ethernet; one drawer port; cutter "partial cut" ([datasheet](https://cdn.shopify.com/s/files/1/0297/4443/1163/files/Epson_TM-T20III_Specs.pdf), B) | [ESC/POS command reference](https://download4.epson.biz/sec_pubs/pos/reference_en/escpos/index.html) (A); [character code tables](https://download4.epson.biz/sec_pubs/pos/reference_en/charcode/index.html) (A): page 16 WPC1252, 19 PC858, 37 PC864 Arabic; [TM Virtual Port Driver 8.70d](https://download3.ebz.epson.net/dsc/f/03/00/17/24/35/51e10817c24c07e5f9703d6658b8ef4b272e85d8/ov_VPD870d.pdf) (A): USB printer as a virtual COM port, TM-T20III supported, 8.70d is the EMEA build | Epson says code-page support **differs by model**; PC864 on the TM-T20III is **not confirmed** (the per-model page wasn't readable). Costs ~170 DT more than the clones. |
| Premium 80 mm | **Epson TM-T88V / TM-T88VII** | TM-T88V: 949 to 1 275 (Primini, varies by date). TM-T88VII: listed, price not seen | [Primini](https://primini.tn/prix/46675/epson-tm-t88v-serie-noire-usb), [Spacenet](https://spacenet.tn/imprimante-thermique/100716-imprimante-thermique-pour-tickets-epson-tm-t88vii-noir.html) (B) | USB / serial / Ethernet by version | [TM-T88V technical reference](https://files.support.epson.com/pdf/pos/bulk/tmt88v_trg_reve.pdf) (A) | None technical. Overkill for 20–50 customers a day (interview 01 l.17). |
| 58 mm | **SPRT SP-POS894** | **275** (Tunisianet); 289 best offer, 275–299 history (Primini) | [Tunisianet](https://www.tunisianet.com.tn/imprimante-professionnelle/87198-imprimante-de-ticket-sprt-sp-pos894ued-noir.html), [Mytek](https://www.mytek.tn/imprimante-de-ticket-sprt-sp-pos894ued-noir-sp-pos894ued.html) (B) | USB + Ethernet; RJ11 drawer 24 V 1 A ([manual extract](https://manualshive.com/en/manual/sprt/sp-pos894/1352049?page=14), C) | No code page table found | Cutter **not confirmed**. Code pages unknown. |

Checked and **not found in Tunisian shops**: Bixolon SRP-330III / SRP-E300 (EU prices only: 233.10 € and 182.70 € excl. VAT at [Jarltech](https://jarltech.com/fr/bixolon-srp-330iii)), Star TSP143 (EU only, 169.95–279.95 € at [LDLC](https://www.ldlc.com/fiche/PB00748229.html)), HPRT TP80 series ([manufacturer page](https://fr.hprt.com/Product/Thermal-Ticket-Printer-TP80R.html): ESC/POS, USB + Ethernet + serial; no local reseller found). **Star TSP100 is a risk anyway:** its native mode is "Star graphic mode"; ESC/POS only works through an emulation setting in Star's Windows utility ([Star help center](https://starmicronics.com/help-center/knowledge-base/how-to-change-the-emulation-on-star-tsp100-series-printers/), A). Cash drawers with RJ11 are sold locally (e.g. [Primini](https://primini.tn/prix/89274/tiroir-caisse-electronique-8-pieces-4-billets-rj11-noir), price not seen).

### b. Checkout scales (live weight to the PC)
| Tier | Model | Price (TND) | Where (Tunisia) | Talks to the PC | Docs | Risk for us |
|---|---|---|---|---|---|---|
| Local, price-computing | **Omega Lite PL 30 kg** / **Omega CS 30 kg** | Lite PL: 3 559 (Primini). CS: 3 169 (Spacenet). | [Primini](https://primini.tn/prix/167533/balance-electrique-omega-lite-pl-30kg-blanc), [Spacenet CS](https://spacenet.tn/balance-electronique/56658-balance-electrique-omega-cs-30kg-blanc.html) (B) | RS-232 "for ECR, PC, scanner"; Ethernet; USB (Lite PL); Wi-Fi (CS) | **Not found.** Manufacturer not identified. | Undocumented protocol. Expensive: these are printing scales, not plain checkout scales. |
| Local, price-computing | **Suprema Light (no column) 30 kg** | 1 729 (Primini, Spacenet) | [Primini](https://primini.tn/prix/87241/balance-electrique-suprema-light-sans-colonne-30kg-blanc) (B) | Not stated in the extract | Not found | Interface and protocol unknown. |
| Reference (imported) | **CAS PD-II** (weight only, made for POS) | **Not found** in Tunisia | — | RS-232 DB9 (cable supplied) + 4-bit parallel; selectable ECR protocol TYPE 0–6 | [PD-II protocol manual v3.00](https://cdn.shopify.com/s/files/1/0613/4205/6698/files/PDII_Protocol_manual_v3.00.pdf) (B, reseller-hosted copy of the CAS manual): ECR sends `W`, scale answers `STX` + weight + `CR`; [owner's manual](https://www.storetenderonline.com/wp-content/uploads/PDII_Owners_Manual.pdf) (B) | Imported only; no pilot shop is known to use it. |
| Premium (imported) | **Mettler Toledo Ariva-S** / **Dibal DPOS-400** | **Not found** in Tunisia | — | Ariva-S: RS-232, USB optional ([MT page](https://www.mt.com/us/en/home/products/retail-weighing-scales/checkout-scales/ariva_family/Ariva_S.html), A). DPOS-400: RS-232 + USB, protocol chosen on the scale, up to 60 ([brochure](https://cdn.shopify.com/s/files/1/0077/0549/3574/files/DPOS-400.pdf), B) | MT: Dialog 06 for price-computing, 8217 for weight-only ([MT OPOS manual](https://mt.com/dam/000ret/2024/Mettler%20Toledo%20OPOS%20user%20and%20installation%20manual%201.pdf), A); Ariva-S Mini can be set to NCI/Weigh-Tronix ([Oracle setup](https://docs.oracle.com/cd/E64360_01/docs/Ariva-S-Mini_Setup.pdf), B). NCI `W` protocol: [Weigh-Tronix NCI spec](https://cdn.chipkin.com/assets/uploads/imports/resources/Weigh-Tronix%20NCI%20Interface%20Specification.pdf) (C copy) | Imported only. Dialog 06 has a price-check handshake: more work than a weight request. |

### c. Label scales (print EAN-13 labels with weight or price)
| Tier | Model | Price (TND) | Where (Tunisia) | Talks to the PC | Barcode format | PLU network import | Risk for us |
|---|---|---|---|---|---|---|---|
| Budget (local) | **DIGIPOS GD1100** / **GD1100W** (Wi-Fi) | **2 099** (Carthago Informatique, Best Buy Tunisie; Carthago updated 2026-08-29); 2 056 best offer, 1 949 in history (Primini) | [Primini](https://primini.tn/prix/191779/balance-avec-code-barres-digipos-reseau-gd1100), [Mytek GD1100](https://www.mytek.tn/balance-avec-code-barres-digipos-reseau-gd1100.html), [Mytek GD1100W](https://www.mytek.tn/balance-avec-code-barres-digipos-reseau-gd1100-wifi.html) (B) | Ethernet + RS-232; Wi-Fi on GD1100W | **Not documented publicly.** | Yes per listing: 10 000 PLU; Mytek's GD1100W page claims an **SDK** | Brand origin and OEM unknown; no manual found. The SDK claim is unverified. |
| Local | **Suprema Libra 30 kg** | 2 429 (Spacenet, Primini) | [Spacenet](https://spacenet.tn/balance-electronique/56657-balance-electrique-suprema-libra-30kg-blanc.html) (B) | Not stated | Prints barcodes and QR on a 58 mm roll; layout not found | 3 000 PLU; transport not stated | Same: no manual found. |
| Recommended for docs (imported) | **Rongta RLS1000 / RLS1100** | **Not found** in Tunisia (Rongta printers are sold locally) | — | RS-232 / Ethernet per series | EAN-8 / EAN-13; "barcode format" is a per-PLU setting ([RLS user manual V1.3](https://www.rongtatech.com/uploadfile/downloads/RLS%20Series%20User%20manual_V1.3_EN.pdf), A). Exact layout section **not read**. | 10 000 PLU, free PC software ([manuals.plus](https://manuals.plus/asin/B0CKTT6WSJ), C); SDK page on rongtatech.com, contents not seen | Imported only. |
| Premium (imported) | **CAS CL3000 / CL5200** | Not found in Tunisia. CL5200N 3/6 kg: 1 797 € excl. VAT ([hellopro.fr](https://hellopro.fr/cas-cl5200n-balance-etiqueteuse-poids-prix-homologuee-portee-6-15kg-echelon-2-5g-cl52n-15b-2003742-9884699-produit.html), B) | — | Ethernet / RS-232 | UPC, EAN-13, I2of5, Code 128; one **global barcode format** for all PLUs, menu 1520 ([CL3000 brochure](https://www.centralcarolinascale.com/cas-cl3000-brochure.pdf), B; [CL3000 manual](https://www.manualslib.com/manual/3918379/Cas-Cl3000-B.html), C) | Yes (CL-Works software) | Imported only; priced for supermarkets. |

**Barcode layouts found** (none yet for a scale sold in Tunisia):
- `FF IIIII PPPPP C` (2-digit flag starting with 2, 5-digit item, 5-digit **price**, check digit) and `FF IIIII WWWWW C` (same, **weight**): formats 13 and 14 in the [LE.3k label and barcode guide](https://cdn.shopify.com/s/files/1/0040/1332/6449/files/LE.3k_LABEL_AND_BARCODE_GUIDE_MAR07302021_rev_08032021.pdf) (A, a scale maker's guide).
- Some markets add a **price verifier digit** in the middle (GS1 UK, [gs1uk.org](https://gs1uk.org/support-training/help-to-use-and-implement-gs1-standards/barcode-variable-measure-items), A).
- Scales have a **price decimals** setting (0 to 3 decimals) ([AvaWeigh software manual](https://www.webstaurantstore.com/documents/pdf/334pcs30-30t_60-60t_softwaremanual1.pdf), B). So a Tunisian price can be encoded in millimes (3 decimals) or in 10-millime units (2 decimals).
- **One label can match several formats**, so a single sample doesn't settle the format ([Rice Lake bulletin](https://www.ricelake.com/media/xa0nhect/tb_determining_barcode_formats.pdf), A).
- Prefixes 20–29 are **Restricted Circulation Numbers**: each national GS1 office defines them ([GS1 summary of prefixes 20–29](https://www.gs1.org/docs/barcodes/SummaryOfGS1MOPrefixes20-29.pdf), A, not opened). **Tunisia's rules: not found.**

### d. Barcode scanners (USB keyboard wedge)
| Tier | Model | Price (TND) | Where (Tunisia) | Talks to the PC | Docs | Risk for us |
|---|---|---|---|---|---|---|
| Budget 1D | **RP13 laser** / **8200C** (USB or RS-232) | 56 each (Spacenet) | [Spacenet scanners](https://spacenet.tn/129-douchette) (B) | USB keyboard | None found | No documented keyboard-country setting (see AZERTY below). |
| Budget 1D/2D | **A9 1D/2D QR**, wired | 99 (Tunisianet) | [Tunisianet](https://www.tunisianet.com.tn/douchettes/87454-douchette-code-a-barre-a9-1d-2d-qr-wired-barcode-scan.html) (B) | USB keyboard | None found | Same. |
| Good 1D | **Honeywell Voyager 1250g** (laser) | 195 best offer, 169 in 2026-06 (Primini); 219 with 5-year warranty (Spacenet) | [Primini](https://primini.tn/prix/52458/honeywell-voyager-1250g-1d-multi-if-kit-usb-black-1250g-2usb-1), [Spacenet](https://spacenet.tn/douchette/42128-lecteur-code-barre-honeywell-voyager-1250g.html), [Mytek](https://www.mytek.tn/douchette-honeywell-voyageur-1250g-avec-support-tunsie.html) (B) | USB keyboard; multi-interface | Honeywell user guide (A) | 1D only: no QR. |
| **Recommended** 1D/2D | **Honeywell Voyager 1470g** (2D imager) | 275 best offer (Primini); 279 (Carthago Informatique, Best Buy Tunisie) | [Primini](https://primini.tn/prix/49637/honeywell-voyager-extreme-performance-1470g-2d-multi-if-kit-usb-black-1470g2d-2usb-1-r) (B) | USB keyboard, or **USB serial emulation** (COM) | [Honeywell 1470g page and user guide VG147X-UG Rev L](https://automation.honeywell.com/us/en/products/productivity-solutions/barcode-scanners/general-purpose-handheld/voyager-xp-1470g-general-duty-scanner) (A): "Keyboard Country Layout" incl. **France**; USB serial emulation section | None significant. |
| Premium | **Honeywell Genesis** (presentation, 1D/2D) | 449 (Spacenet) | [Spacenet](https://spacenet.tn/129-douchette) (B) | USB | Honeywell (A) | Not needed for 20–50 customers a day. |
| Local brand | **DIGIPOS DP6670** 1D/2D | 289 (Primini) | [Primini](https://primini.tn/prix/191766/scanner-code-a-barres-digipos-rond-1d-2d-dp6670) (B) | RS-232 or USB | None found | Pricier than the Honeywell 1470g, with no docs. |

Zebra DS2208: not found in Tunisia (119.95 € at [LDLC](https://www.ldlc.com/en/product/PB00745975.html)).

## Leaning towards (one per category)
1. **Receipt printer: Epson TM-T20III USB + serial (C31CH51011), about 419 DT.** It has the best public documentation of anything sold here: the ESC/POS reference, per-model code tables, and the **TM Virtual Port Driver**, which makes the USB printer a COM port so we can read its status (see consequence 3). The paper guide takes 80 or 58 mm, so one device tests both receipt widths. Four Tunisian resellers carry it. The clones save about 170 DT but have no official command or code-page reference. The pilot shop keeps its own printer if it speaks ESC/POS.
2. **Checkout scale: buy none now.** Sprint 4 starts on the simulator, and the first `ICheckoutScale` protocol is chosen from shop 01's scale. No plain checkout scale with a documented protocol showed up in Tunisian shops. The local scales (Omega, Suprema, DIGIPOS) print their own labels or tickets, and their RS-232 protocol is undocumented. An imported CAS PD-II would test a protocol no pilot shop is known to use. If you want a bench device anyway: **CAS PD-II**, because its protocol manual is public and its `W` request is the simplest.
3. **Label scale: buy none for the MVP.** The till only *reads* labels (MVP Scope l.13); that needs real label samples, not a scale of ours. For the post-pilot PLU push, **shortlist DIGIPOS GD1100W** (local, about 2 099 DT, Wi-Fi as you asked on 2026-12-03, SDK claimed), on one condition: Mytek or the importer sends the barcode-format settings and the SDK or protocol document **before** purchase. If they can't, fall back to **Rongta RLS1100**, whose manual is public.
4. **Scanner: Honeywell Voyager 1470g, about 275–279 DT.** It is documented, has a France keyboard layout, and offers USB serial emulation, the mode [[ADR-008 Hardware abstraction]] §4 prefers. It also reads QR codes. Worth one line: also buy one **A9 at 99 DT**. It is the kind of cheap scanner shops actually use, and it lets us test the AZERTY handling (consequence 7) on real hardware.

Bench total if you follow 1 and 4 (plus the A9): about 419 + 279 + 99 ≈ **800 DT**, at the indexed prices.

## Design consequences (whatever the choice)
1. **Characters per line is a printer setting, not something we derive from the paper width.**
   - Epson TM-T20III: 80 mm gives **48** columns (font A) or 64 (font B); 58 mm gives **35** or 46 ([Newegg listing of Epson spec](https://www.newegg.com/epson-c31ch51a9991-tm-t20iii/p/1B4-002V-000K7), B).
   - Older TM-T20 in 42-column mode: **42** or 60 at 80 mm ([TM-T20 manual](https://www.manualslib.com/manual/820929/Epson-Tm-T20.html?page=23), C).
   - A generic 58 mm printer with 384 dots gives **32** (TM-T58 manual, [manualslib](https://www.manualslib.com/manual/3239067/Epson-Tm-T58.html?page=11), C).
   - So the receipt must lay out for 32–35 and 42–48 columns, not exactly 32 and 48 as in Team review #50. The `ReceiptDocument` stays device-neutral ([[ADR-008 Hardware abstraction]] §1); the ESC/POS renderer wraps to the configured column count.
2. **The code page is a printer setting.**
   - French accents need PC858 or WPC1252. On Epson these are pages 19 and 16 (A). Other brands number pages differently, so the renderer needs an encoding plus the `ESC t n` value per printer profile.
   - Arabic: PC864 exists in Epson's tables (page 37), but support on the TM-T20III is unconfirmed, and the Rongta RP80 manual lists no Arabic page. Even with PC864, shaping and right-to-left ordering would be our job.
   - **Named compromise:** v1 receipts are FR/EN only (MVP Scope l.16), printed as text. **Real fix:** print Arabic receipts as a raster image (`GS v 0`), which works on any ESC/POS printer. Put it on the Feature Backlog (Team review #46 already proposes it). Trigger: the Arabic UI (ADR-004) or a shop asking for Arabic product names on the receipt.
3. **Printer status depends on the transport.** [[ADR-008 Hardware abstraction]] §1 says `IReceiptPrinter` "reports status (ready, out of paper, offline)", and also that USB printing goes through the Windows spooler (RAW).
   - The spooler path is write-only (`WritePrinter`; [go-escpos](https://pkg.go.dev/github.com/DevLumuz/go-escpos), C).
   - The ESC/POS status command `DLE EOT` needs a channel that can read back ([Epson](https://download4.epson.biz/sec_pubs/pos/reference_en/escpos/dle_eot.html), A). That means serial, TCP 9100, Epson's virtual COM port, or opening the `usbprint.sys` device directly ([escpos crate example](https://docs.rs/crate/escpos/latest/source/examples/usbprint.rs), C).
   - Through the spooler alone, a printer that is out of paper fails silently. The cashier would think the receipt printed.
   - Proposed rule: status is **best effort per transport**. When it can't be read, the till reports "sent, status unknown" and keeps the reprint button visible. This fits §3: the sale is already committed.
   - Spike this in the receipt sprint on the TM-T20III, through both its virtual COM port and the spooler.
4. **Cash drawer:** every printer candidate has an RJ11 24 V drawer port. The drawer kick is one ESC/POS command (`ESC p`), as ADR-008 assumes. Which pin it uses and the pulse length belong in the printer settings.
5. **The checkout-scale protocol is a device setting, and one adapter can cover several brands.**
   - Many checkout scales are multi-protocol: Dibal ships up to 60, CAS PD-II has TYPE 0–6, and Mettler offers Dialog 06, 8217 or NCI.
   - So ADR-008's "one serial protocol" (l.23, l.61) is realistic if we pick a widely emulated one (CAS ECR or NCI `W`).
   - **Risk:** "USB" on a scale datasheet may mean a virtual COM port, which fits the serial adapter, or a USB HID device, which doesn't. Check before buying.
6. **The scale label format is a store setting** ([[ADR-008 Hardware abstraction]] §2 and the §5 note). What we found adds two fields that §2 doesn't list:
   - a **value unit**: price in 1 or 10 millimes (the scale's decimals setting), weight in g or 10 g;
   - an optional **price verifier digit** position (UK-style). It is unlikely in Tunisia, but it costs one optional field.
   - Validate each store's format with **at least 2 labels of known weight and price**, because one label can match several formats.
7. **Keyboard-wedge scanners on AZERTY.**
   - On French AZERTY the digit keys need Shift. A scanner set to a US layout types `&é"'(` instead of `12345` ([Hector asset manager](https://doc.hectorassetmanager.com/kb/articles/how-to-configure-your-barcode-scanner-with-a-azerty-keyboard/), C; [Odoo troubleshooting](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/barcode/setup/device_troubleshooting.html), B).
   - The ADR-008 §4 burst listener should read the **physical key** (`KeyboardEvent.code`, e.g. `Digit1`), not the produced character (`key`). Then EAN digits decode correctly whatever the scanner's or Windows' layout ([MDN KeyboardEvent.code](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code), A).
   - Setting the scanner's keyboard country stays the documented fix where the scanner supports it.
   - *Hypothesis, not evidence:* this may be interview 01's pain #2 ("lecteur qui ne fonctionne pas correctement", l.21).
8. **Legal metrology.** Scales used for trade in Tunisia need technical approval from the Agence Nationale de Métrologie, whether imported or made locally (TAP via [Webmanagercenter, 2023-06-04](https://www.webmanagercenter.com/2023/06/04/508957/appel-a-la-vigilance-des-consommateurs-lors-de-lutilisation-de-balances-electroniques/), B). The till should never suggest a household scale.
   - **Unknown:** whether a till that shows or prices a weight read from an approved scale has its own requirements. In Europe, OIML R76 addresses scales connected to POS systems; I believe this but did not verify it in this run.
   - This is a question for the compliance-researcher.

### Contradiction with ADR-008?
**None.** Nothing found contradicts the decision (own interfaces, one adapter per protocol, simulators, failure rules). There are three **gaps** worth a dated note on ADR-008 (proposed, not applied):
- §1: printer status is best effort per transport (consequence 3);
- §2: `ScaleLabelFormat` needs a value unit, plus an optional verifier digit (consequence 6);
- §5: the device settings list should name the printer profile: columns per line, code page and its `ESC t` value, cutter yes/no, drawer pin and pulse (consequences 1, 2 and 4).

The market evidence supports ADR-008's rejection of OPOS for v1 (l.54). Only the imported Mettler Toledo ships OPOS; none of the locally sold devices showed it.

## What the shop 01 visit still has to confirm
It no longer blocks the mockups or Sprint 2: the TM-T20III and the simulators unblock both. It decides **compatibility for the pilot**:
- **Printer:** model plate. Is it a receipt (ESC/POS) or a label (ZPL/TSPL) printer? ([[Hardware]] open question.) How is it connected? What is the roll width (measure it)? Is there a cutter, and is a drawer cable plugged in? **Print the self-test page** (hold FEED while switching on): it usually shows the emulation, code pages and column count.
- **Scale:** model plate and metrology approval sticker. The ports on the back (RS-232, Ethernet, USB, Wi-Fi). Does it print labels or tickets? **3 to 5 labels photographed next to the scale's display showing their weight and price**, and the barcode-format and price-decimals settings if the owner or their technician can show them.
- **Scanner:** model. **Scan a known EAN into Notepad** on the shop's PC to test the AZERTY hypothesis.
- **PC:** Windows version, keyboard layout, free USB ports, is there a COM port?
- **Where they bought it** (reseller name), to ask for manuals and the SDK.

## Outcome
- [ ] Decided → write ADR: none needed for the purchase. Accepting the ADR-008 gap notes (above) would be a dated note on ADR-008, proposed for the product owner's review.
- [ ] Parked / rejected — why:

## Suggested follow-up edits (not made; other owners)
| Note | Edit | Owner |
|---|---|---|
| [[ADR-008 Hardware abstraction]] | Dated note with the three gaps above | architect, after PO review |
| [[Hardware]] | Link this note; partly answer "Which brands are common?" (printers: Epson, Xprinter, RP80-type, SPRT; scales: DIGIPOS, Suprema, Omega; scanners: Honeywell plus no-name) | product-analyst |
| [[Feature Backlog]] | Add "Arabic receipt as raster image" with its trigger; add "brand SDK document in hand" to the label-scale PLU push trigger | product-analyst |
| Data Model (StoreSettings, till device settings) | `ScaleLabelFormat` value unit and verifier digit; printer profile fields | architect, once ADR-008's note is accepted |
| Receipt mockups (Team review #50) | Lay out at 32–35 and 42–48 columns | ux-designer |
| Interview guide | Add: printer self-test page, 3–5 labels with known values, Notepad scan test | product-analyst |
| Open Questions / compliance | ANM approval of trade scales; any requirement on a till that reads an approved scale | compliance-researcher |
| [[Glossary]] | Add RCN (restricted circulation number, prefixes 20–29) and ANM | compliance-researcher |
