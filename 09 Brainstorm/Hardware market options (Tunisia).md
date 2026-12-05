---
type: brainstorm
status: idea
date: 2026-12-05
---
# Hardware market options (Tunisia)

## Question / topic
Which receipt printer, checkout scale, label scale and barcode scanner could we pick **now**, from what is really sold in Tunisia? The product owner asked to choose models without waiting for the return visit to shop 01. This is research for a choice, not a decision. Inputs: [[Hardware]], [[ADR-008 Hardware abstraction]], [[MVP Scope]], [[Sprint Plan]], [[Team review 2026-12-03]] (#41, #50), [[2026-12-03 Entretien 01 - epicerie]].

### How to read this note
- **Prices and technical facts come from search-engine extracts seen on 2026-12-05.** A source marked *read* was opened; all others are *extracts*. **No source was opened in this run**, so every source here is an extract. The claims the recommendations rest on are tagged *extract*. Check the live page or the device before relying on any of them.
- **Source grades:**
  - **A** = the publisher's own site (manufacturer, standards body, platform docs);
  - **B** = a reseller or comparison page (Mytek, Tunisianet, Spacenet, Primini…);
  - **C** = a copy hosted by someone else (manual mirrors, reseller CDNs), a forum or a blog.
  - Legal claims use the vault's scale: ✅ official text read, ⚠️ secondary or press.
- **Prices** are in TND, TTC as shown, with Primini's dated history where it was visible.
- "Not found" means **not found in this run**, not that it doesn't exist.

## Options worth keeping

### a. Receipt printers (thermal, ESC/POS)
| Tier | Model | Price (TND) | Where | Talks to the PC | Docs | Risk for us |
|---|---|---|---|---|---|---|
| Budget 80 mm | **Xprinter XP-T80A** | 225 (promo, was 299); another listing 249 | [Spacenet](https://spacenet.tn/imprimante-thermique/60199-imprimante-pointe-de-vente-thermique-t80a-noir.html) (B) | USB | Windows driver page named in a manual copy ([manuals.plus](https://manuals.plus/ae/1005006840650581), C). No programming manual found. | Cutter, drawer port and code pages **not confirmed**. |
| Budget 80 mm | **Xprinter XP-K200** | 259 (promo, was 399) | [Spacenet](https://spacenet.tn/imprimante-thermique/60204-imprimante-pointe-de-vente-thermique-k200-noir.html) (B) | USB (description also says LAN; spec table says Ethernet "Non") | As above | Same, plus contradictory interface data. |
| Budget 80 mm | **"RP80" USB** (Rongta model name; Spacenet ref. `NLS-RP80U`) | 249 (Spacenet); 259 (Tunisianet); Ethernet version 329 (Spacenet) | [Spacenet](https://spacenet.tn/imprimante-point-de-vente/56541-imprimante-point-de-vente-thermique-rp80-usb-noir.html), [Tunisianet](https://www.tunisianet.com.tn/imprimante-professionnelle/24987-imprimante-point-de-vente-thermique-rp80-usb.html), [Mytek](https://www.mytek.tn/imprimante-thermique-rp80-usb-noir.html) (B) | USB; RJ11 drawer port (Tunisianet, B) | Rongta RP80 manual copy ([manualmachine](https://manualmachine.com/rongtatechnology/rp80use/10805768-user-manual), C): ESC/POS, drawer RJ11 24 V 1 A, 10 code pages incl. WPC1252 and PC858, **no Arabic page** (*extract*) | `NLS-` suggests the Spacenet unit may not be a Rongta, so the manual may not apply. |
| **Recommended** | **Epson TM-T20III 012 (Ethernet)**, C31CH51012 | 449 (Primini); 459 (Spacenet) | Stocked at [Spacenet](https://spacenet.tn/impression/41119-imprimante-de-ticket-thermique-epson-tm-t20iii-ethernet-noir-c31ch51012.html), [Mytek](https://www.mytek.tn/imprimante-thermique-de-ticket-pos-epson-tm-t20iii-ethernet-noir.html), [Tunisianet](https://www.tunisianet.com.tn/imprimante-professionnelle/43877-imprimante-de-ticket-thermique-epson-tm-t20iii-reseau-noir.html) (B); [Primini](https://primini.tn/prix/15377/epson-tm-t20iii-012-ethernet-ps-blk-eu) (B) | **Ethernet only** per Epson's SKU page; drawer kick-out port ([epson.eu](https://www.epson.eu/viewcon/corporatesite/products/mainunits/overview/28150), A, *extract*). Some reseller PDFs also list USB; Epson's page doesn't. **USB on the 012: unverified, probably absent.** | [ESC/POS reference](https://download4.epson.biz/sec_pubs/pos/reference_en/escpos/index.html) (A); [character code tables](https://download4.epson.biz/sec_pubs/pos/reference_en/charcode/index.html) (A): page 16 WPC1252, 19 PC858, 37 PC864 Arabic (*extract*) | Code-page support **differs by model**; PC864 on the TM-T20III is unconfirmed (*extract*). It needs an Ethernet port on the PC or a small switch. |
| Alternative | **Epson TM-T20III 011 (USB + serial)**, C31CH51011 | 419 (Primini; 429 on 2026-06-20) | **Only on [Primini](https://primini.tn/prix/7826/epson-tm-t20iii-011-usb-serial-ps-blk-eu)**, a comparison site (B). No Tunisian shop page for the 011 found in this run. | USB + serial; drawer port ([datasheet copy](https://cdn.shopify.com/s/files/1/0297/4443/1163/files/Epson_TM-T20III_Specs.pdf), C) | As above, plus the [TM Virtual Port Driver 8.70d](https://download3.ebz.epson.net/dsc/f/03/00/17/24/35/51e10817c24c07e5f9703d6658b8ef4b272e85d8/ov_VPD870d.pdf) (A): USB printer as a virtual COM port, TM-T20III listed (*extract*) | Local stock unconfirmed. Status over USB needs Epson's driver. |
| Premium 80 mm | **Epson TM-T88V / TM-T88VII** | TM-T88V: 949 to 1 275 (Primini, varies by date). TM-T88VII: listed, price not seen | [Primini](https://primini.tn/prix/46675/epson-tm-t88v-serie-noire-usb), [Spacenet](https://spacenet.tn/imprimante-thermique/100716-imprimante-thermique-pour-tickets-epson-tm-t88vii-noir.html) (B) | USB / serial / Ethernet by version | [TM-T88V technical reference](https://files.support.epson.com/pdf/pos/bulk/tmt88v_trg_reve.pdf) (A) | Overkill for 20–50 customers a day (interview 01 l.17). |
| 58 mm | **SPRT SP-POS894** | 275 (Tunisianet); 289 best offer, 275–299 history (Primini) | [Tunisianet](https://www.tunisianet.com.tn/imprimante-professionnelle/87198-imprimante-de-ticket-sprt-sp-pos894ued-noir.html), [Mytek](https://www.mytek.tn/imprimante-de-ticket-sprt-sp-pos894ued-noir-sp-pos894ued.html) (B) | USB + Ethernet; RJ11 drawer 24 V 1 A ([manual copy](https://manualshive.com/en/manual/sprt/sp-pos894/1352049?page=14), C) | No code page table found | Cutter **not confirmed**. Code pages unknown. |

- **Drawer port:** confirmed (*extract*) on the TM-T20III, the RP80 and the SP-POS894; **not confirmed** on the Xprinters. The drawer is out of the MVP (MVP Scope l.39), so this only matters later.
- **Not found in this run:**
  - Bixolon SRP-330III / SRP-E300: EU prices only, 233.10 € and 182.70 € excl. VAT at [Jarltech](https://jarltech.com/fr/bixolon-srp-330iii) (B);
  - Star TSP143;
  - HPRT TP80 series, whose [manufacturer page](https://fr.hprt.com/Product/Thermal-Ticket-Printer-TP80R.html) (A) shows ESC/POS with USB, Ethernet and serial.

### b. Checkout scales (live weight to the PC)
| Tier | Model | Price (TND) | Where | Talks to the PC | Docs | Risk for us |
|---|---|---|---|---|---|---|
| Local, price-computing | **Omega Lite PL 30 kg** / **Omega CS 30 kg** | Lite PL: 3 559 (Primini). CS: 3 169 (Spacenet). | [Primini](https://primini.tn/prix/167533/balance-electrique-omega-lite-pl-30kg-blanc), [Spacenet CS](https://spacenet.tn/balance-electronique/56658-balance-electrique-omega-cs-30kg-blanc.html) (B) | RS-232 "for ECR, PC, scanner"; Ethernet; USB (Lite PL); Wi-Fi (CS) | **Not found.** Manufacturer not identified. | No public protocol. These are printing scales, not plain checkout scales. |
| Local, price-computing | **Suprema Light (no column) 30 kg** | 1 729 (Primini, Spacenet) | [Primini](https://primini.tn/prix/87241/balance-electrique-suprema-light-sans-colonne-30kg-blanc) (B) | Not stated | Not found | Interface and protocol unknown. |
| Imported | **CAS PD-II** (weight only, made for POS) | No local price found | — | RS-232 DB9 + 4-bit parallel; ECR protocol TYPE 0–6 | [PD-II protocol manual v3.00](https://cdn.shopify.com/s/files/1/0613/4205/6698/files/PDII_Protocol_manual_v3.00.pdf) (C): ECR sends `W`, scale answers `STX` + weight + `CR` (*extract*) | Imported only. Add customs, 19 % VAT and shipping. |
| Imported | **Mettler Toledo Ariva-S** / **Dibal DPOS-400** | No local price found | — | Ariva-S: RS-232, USB optional ([mt.com](https://www.mt.com/us/en/home/products/retail-weighing-scales/checkout-scales/ariva_family/Ariva_S.html), A). DPOS-400: RS-232 + USB, protocol chosen on the scale, up to 60 ([brochure copy](https://cdn.shopify.com/s/files/1/0077/0549/3574/files/DPOS-400.pdf), C) | MT: Dialog 06 for price-computing scales, 8217 for weight-only ([MT OPOS manual](https://mt.com/dam/000ret/2024/Mettler%20Toledo%20OPOS%20user%20and%20installation%20manual%201.pdf), A). The Ariva-S Mini can be set to NCI ([Oracle setup](https://docs.oracle.com/cd/E64360_01/docs/Ariva-S-Mini_Setup.pdf), A). NCI spec copy: [chipkin](https://cdn.chipkin.com/assets/uploads/imports/resources/Weigh-Tronix%20NCI%20Interface%20Specification.pdf) (C) | Imported only; same added costs. |

**What this means for us:**
- **No locally sold scale has a public protocol.**
- Shop 01's scale **prints a barcode** (interview 01 l.22). So it is a label or price-computing scale like the undocumented local ones, and its PC link may be undocumented or absent.
- **Scanning its labels, which is in the MVP (MVP Scope l.13), may already solve pain #3 (n = 1).** This is the main Sprint 4 risk: flag it at the Sprint 4 kickoff before building any live-weight adapter.

### c. Label scales (print EAN-13 labels with weight or price)
| Model | Price (TND) | Where | Talks to the PC | Barcode format | PLU network import | Risk for us |
|---|---|---|---|---|---|---|
| **DIGIPOS GD1100** / **GD1100W** (Wi-Fi) | 2 099 (Carthago Informatique, Best Buy Tunisie; Carthago updated 2026-08-29); 2 056 best offer, 1 949 in history (Primini) | [Primini](https://primini.tn/prix/191779/balance-avec-code-barres-digipos-reseau-gd1100), [Mytek GD1100](https://www.mytek.tn/balance-avec-code-barres-digipos-reseau-gd1100.html), [Mytek GD1100W](https://www.mytek.tn/balance-avec-code-barres-digipos-reseau-gd1100-wifi.html) (B) | Ethernet + RS-232; Wi-Fi on GD1100W | Not documented publicly | 10 000 PLU; Mytek's GD1100W page claims an SDK (*extract*, unverified) | OEM unknown; no manual found. |
| **Suprema Libra 30 kg** | 2 429 (Spacenet, Primini) | [Spacenet](https://spacenet.tn/balance-electronique/56657-balance-electrique-suprema-libra-30kg-blanc.html) (B) | Not stated | Barcodes and QR on a 58 mm roll; layout not found | 3 000 PLU; transport not stated | No manual found. |
| **Rongta RLS1000 / RLS1100** | No local price found | — | RS-232 / Ethernet per series | EAN-8 / EAN-13; "barcode format" is a per-PLU setting ([RLS user manual V1.3](https://www.rongtatech.com/uploadfile/downloads/RLS%20Series%20User%20manual_V1.3_EN.pdf), A, *extract*); layout section not seen | 10 000 PLU, free PC software ([manuals.plus](https://manuals.plus/asin/B0CKTT6WSJ), C) | Imported only. |
| **CAS CL3000 / CL5200** | No local price found. CL5200N 3/6 kg: 1 797 € excl. VAT ([hellopro.fr](https://hellopro.fr/cas-cl5200n-balance-etiqueteuse-poids-prix-homologuee-portee-6-15kg-echelon-2-5g-cl52n-15b-2003742-9884699-produit.html), B) | — | Ethernet / RS-232 | UPC, EAN-13, I2of5, Code 128; one global barcode format, menu 1520 ([brochure copy](https://www.centralcarolinascale.com/cas-cl3000-brochure.pdf), C) | Yes (CL-Works) | Imported only; priced for supermarkets. |

**For later (the PLU push is after the pilot):** the label-scale brand comes from the shops, not from us ([[ADR-008 Hardware abstraction]] l.24, [[Feature Backlog]] l.12). The facts to remember: DIGIPOS is the only local brand claiming an SDK; Rongta and CAS publish manuals but aren't sold here.

**Barcode layouts found** (none yet for a scale sold in Tunisia):
- `FF IIIII PPPPP C` and `FF IIIII WWWWW C`: a 2-digit flag starting with 2, a 5-digit item, a 5-digit price or weight, and a check digit. These are formats 13 and 14 in the [LE.3k label and barcode guide](https://cdn.shopify.com/s/files/1/0040/1332/6449/files/LE.3k_LABEL_AND_BARCODE_GUIDE_MAR07302021_rev_08032021.pdf) (C, *extract*).
- Scales have a **price decimals** setting, 0 to 3 ([AvaWeigh manual copy](https://www.webstaurantstore.com/documents/pdf/334pcs30-30t_60-60t_softwaremanual1.pdf), C, *extract*). *Inference, not checked on a Tunisian scale:* a price may therefore be encoded in millimes (3 decimals) or in 10-millime units (2 decimals).
- **One label can match several formats** ([Rice Lake bulletin](https://www.ricelake.com/media/xa0nhect/tb_determining_barcode_formats.pdf), A, *extract*).
- Prefixes 20–29 are restricted circulation numbers, defined by each national GS1 office ([GS1 summary](https://www.gs1.org/docs/barcodes/SummaryOfGS1MOPrefixes20-29.pdf), A, not opened). **Tunisia's rules: not found.**

### d. Barcode scanners (USB keyboard wedge)
| Tier | Model | Price (TND) | Where | Talks to the PC | Docs | Risk for us |
|---|---|---|---|---|---|---|
| Budget 1D | **RP13 laser** / **8200C** | 56 each (Spacenet) | [Spacenet](https://spacenet.tn/129-douchette) (B) | USB keyboard (8200C also RS-232) | None found | No documented keyboard-country setting. |
| Budget 1D/2D | **A9 1D/2D QR**, wired | 99 (Tunisianet) | [Tunisianet](https://www.tunisianet.com.tn/douchettes/87454-douchette-code-a-barre-a9-1d-2d-qr-wired-barcode-scan.html) (B) | USB keyboard | None found | Same. |
| Good 1D | **Honeywell Voyager 1250g** (laser) | 195 best offer, 169 in 2026-06 (Primini); 219 with 5-year warranty (Spacenet) | [Primini](https://primini.tn/prix/52458/honeywell-voyager-1250g-1d-multi-if-kit-usb-black-1250g-2usb-1), [Spacenet](https://spacenet.tn/douchette/42128-lecteur-code-barre-honeywell-voyager-1250g.html), [Mytek](https://www.mytek.tn/douchette-honeywell-voyageur-1250g-avec-support-tunsie.html) (B) | USB keyboard, or USB serial emulation (guide contents, *extract*) | [Honeywell 1250g page](https://automation.honeywell.com/us/en/products/productivity-solutions/barcode-scanners/general-purpose-handheld/voyager-1250g-general-duty-scanner) (A) | Laser: weaker on smudged labels (see below). |
| **Recommended** 1D/2D | **Honeywell Voyager 1470g** (2D imager) | 275 best offer (Primini); 279 (Carthago Informatique, Best Buy Tunisie) | [Primini](https://primini.tn/prix/49637/honeywell-voyager-extreme-performance-1470g-2d-multi-if-kit-usb-black-1470g2d-2usb-1-r) (B) | USB keyboard, or USB serial emulation (*extract*) | [Honeywell 1470g page, guide VG147X-UG Rev L](https://automation.honeywell.com/us/en/products/productivity-solutions/barcode-scanners/general-purpose-handheld/voyager-xp-1470g-general-duty-scanner) (A): keyboard country incl. **France** (*extract*) | None significant. |
| Premium | **Honeywell Genesis** (presentation) | 449 (Spacenet) | [Spacenet](https://spacenet.tn/129-douchette) (B) | USB | Honeywell (A) | Not needed at this volume. |
| Local brand | **DIGIPOS DP6670** 1D/2D | 289 (Primini) | [Primini](https://primini.tn/prix/191766/scanner-code-a-barres-digipos-rond-1d-2d-dp6670) (B) | RS-232 or USB | None found | Pricier than the 1470g, with no docs. |

Zebra DS2208: not found in this run (119.95 € at [LDLC](https://www.ldlc.com/en/product/PB00745975.html), B).

## Leaning towards
### Timing (the product owner decides)
- **Proposal (what the PO asked for):** choose and buy now. The bench printer plus the simulators would let Sprint 2 start without the visit. The [[Sprint Plan]] l.38 still says Sprints 2 and 4 need it; changing that is the PO's call.
- **Alternative:** choose the models now (this note), but **buy at the Sprint 2 kickoff, after the visit**. This costs no schedule, because Sprint 2 is weeks away. Buy earlier only if the visit slips past the end of Sprint 1.
- **Recommendation: the alternative.** One purchase after the visit can cover both the reference printer and the shop's own model or its closest clone (compromise below). The visit may also change the scanner or printer choice. Buying now gains nothing while the code is still in Sprints 0–1.

### Models
1. **Receipt printer: Epson TM-T20III 012 (Ethernet), about 449–459 DT.**
   - It is stocked by three Tunisian shops; the 011 shows only on a comparison site.
   - Over TCP 9100 it reads status back with plain ESC/POS, with no vendor driver.
   - Epson publishes the command and code-page references.
   - What the 012 doesn't cover (USB via the spooler) is exactly what the clone test must cover anyway.
   - **Named compromise:** Epson is the *reference device* for a correct renderer. It doesn't prove that the pilot's Chinese USB printer works. **Real fix:** after the visit, buy or borrow the shop's model or its closest clone, and run the Sprint 2 spike on it. The spike tests status paths that also work on clones: TCP 9100 and direct `usbprint` I/O.
2. **Checkout scale: buy none.** No locally sold scale has a public protocol, and shop 01's scale prints labels. Sprint 4 starts on the simulator; the Sprint 4 kickoff checks whether label scanning already solves pain #3.
3. **Label scale: buy none.** The MVP only reads labels; it needs shop 01's labels, not our own scale.
4. **Scanner: Honeywell Voyager 1470g, about 275–279 DT.**
   - Scale labels are thermal-printed and often smudged, and 2D imagers read damaged or poorly printed codes better than lasers. That claim comes from vendor-leaning sources ([SCDigest](https://www.scdigest.com/ontarget/12-02-22-1.php), [Dynamsoft](https://www.dynamsoft.com/blog/insights/laser-barcode-scanners-vs-2d-imagers/), C, *extract*).
   - It has a documented France keyboard layout and USB serial emulation, the mode ADR-008 §4 prefers.
   - The 1250g (195–219 DT) also has USB serial emulation (*extract*), but it is a laser.
   - Worth one line: one **A9 at 99 DT**, the kind of cheap scanner shops actually use, to test AZERTY handling on real hardware.

**Bench total** for printer 012 + 1470g + A9: about 449–459 + 275–279 + 99 ≈ **825–840 DT** at the indexed prices, plus cables and paper. The shop's clone printer (about 225–259 DT if bought) comes on top. No ADR is needed: the purchase is the product owner's call.

### Before buying
- **Warranty and after-sales per reseller:** Spacenet gives 1 year on the TM-T20III 012, Mytek 2 years (*extract*). Is there an Epson or Honeywell service partner in Tunisia? Not found in this run; ask the reseller.
- **Imported devices** (CAS, Dibal, Mettler, Rongta scales): add customs, 19 % VAT and shipping, or treat them as "no local price".
- **Power:** the printer goes on the UPS. In the spike, pull the printer's power mid-print.
- **Bench extras:** an Ethernet cable (and a small switch if the PC has no free port), a USB cable for the clone, 80 mm and 57/58 mm paper rolls (5 × 80 mm rolls: 19.5 DT at Mytek; 10 × 57 mm: 9 DT at Tunisianet, *extract*).

## Design consequences (whatever the choice)
1. **Characters per line is a printer setting, not something derived from the paper width.**
   - Epson TM-T20III: 80 mm gives 48 columns (font A) or 64 (font B); 58 mm gives 35 or 46 ([Epson datasheet copy](https://cdn.shopify.com/s/files/1/0297/4443/1163/files/Epson_TM-T20III_Specs.pdf), C; [Newegg](https://www.newegg.com/epson-c31ch51a9991-tm-t20iii/p/1B4-002V-000K7), B; *extract*).
   - Older TM-T20 in 42-column mode: 42 at 80 mm ([manual copy](https://www.manualslib.com/manual/820929/Epson-Tm-T20.html?page=23), C).
   - A generic 58 mm printer with 384 dots gives 32 ([TM-T58 manual copy](https://www.manualslib.com/manual/3239067/Epson-Tm-T58.html?page=11), C).
   - **Mockup test widths: 32, 35, 42, 48.**
   - On the TM-T20III, 58 mm paper needs the 58 mm roll guide plus a paper-width setting (unverified in this run).
2. **The code page is a printer setting.**
   - French accents need PC858 or WPC1252: pages 19 and 16 in Epson's tables (A, *extract*). Other brands number pages differently, so the renderer needs an encoding plus the `ESC t n` value per printer profile.
   - In .NET, code pages 858 and 1252 need the `System.Text.Encoding.CodePages` provider ([CodePagesEncodingProvider](https://learn.microsoft.com/dotnet/api/system.text.codepagesencodingprovider), A).
   - Arabic: Epson's tables list PC864 (page 37) and WPC1256 (page 50 in the tables seen; *extract*). Model support is unconfirmed, and shaping and right-to-left ordering would be our job.
   - **Named compromise:** v1 receipts are FR/EN text (MVP Scope l.16). **Real fix:** Arabic printed as a raster image (`GS v 0`), which works on most ESC/POS printers but prints more slowly. It goes on the Feature Backlog (Team review #46). Trigger: the Arabic UI (ADR-004) or a shop asking for Arabic names on the receipt.
3. **Printer status depends on the transport.**
   - `DLE EOT` needs a channel that can read back ([Epson](https://download4.epson.biz/sec_pubs/pos/reference_en/escpos/dle_eot.html), A): serial, TCP 9100, Epson's virtual COM port, or direct `usbprint` I/O ([escpos crate example](https://docs.rs/crate/escpos/latest/source/examples/usbprint.rs), C).
   - **Status through the spooler depends on the driver. With the generic text driver it is usually unavailable** (*extract*, C: [go-escpos](https://pkg.go.dev/github.com/DevLumuz/go-escpos) sends with `WritePrinter` and documents no read-back).
   - **Failure case:** a job queued while the printer is out of paper prints later. If the cashier has already reprinted, the customer gets **two receipts**, which touches accountant Q5 (duplicate marking).
   - The **Sprint 2 spike** decides whether a reprint cancels the pending job, and which transports report status.
4. **The checkout-scale protocol is a device setting.** Imported checkout scales are often multi-protocol (Dibal up to 60, CAS TYPE 0–6, Mettler Dialog 06 / 8217 / NCI), but no locally sold scale has a public protocol (section b). If a scale says "USB", it may be a virtual COM port, which fits the serial adapter, or a USB HID device, which doesn't. Check before relying on it.
5. **The scale label format is a store setting** ([[ADR-008 Hardware abstraction]] §2 and the §5 note).
   - Validate each store's format with **at least 2 labels of known weight and price**, because one label can match several formats.
   - A format the till doesn't know must fail clearly ("étiquette non reconnue"), never guess.
6. **Keyboard-wedge scanners on AZERTY.**
   - On French AZERTY the digit keys need Shift. A scanner set to a US layout types `&é"'(` instead of `12345` ([Hector](https://doc.hectorassetmanager.com/kb/articles/how-to-configure-your-barcode-scanner-with-a-azerty-keyboard/), C; [Odoo troubleshooting](https://www.odoo.com/documentation/18.0/applications/inventory_and_mrp/barcode/setup/device_troubleshooting.html), C).
   - **Digits only:** the burst listener decodes `Digit0–9` and `Numpad0–9` from `KeyboardEvent.code` (the physical key, independent of layout: [MDN](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/code), A). A burst containing any other key is rejected as unsupported. MVP codes are numeric (EAN-13 and scale labels).
   - This is a **Sprint 3 kickoff detail**, not ADR text.
   - *Hypothesis, not evidence:* this may be interview 01's pain #2 (l.21).
7. **Legal metrology.** Scales used for trade in Tunisia need technical approval from the Agence Nationale de Métrologie, whether imported or made locally (TAP via [Webmanagercenter, 2023-06-04](https://www.webmanagercenter.com/2023/06/04/508957/appel-a-la-vigilance-des-consommateurs-lors-de-lutilisation-de-balances-electroniques/), ⚠️). Open questions for the compliance-researcher are in the follow-up table.

### Contradiction with ADR-008?
**None found.** Nothing contradicts the decision (own interfaces, one adapter per protocol, simulators, failure rules).

### Gaps for sprint kickoffs (no ADR edit yet)
| Gap | Where it's decided |
|---|---|
| Printer status per transport, and reprint vs. pending job (consequence 3) | An [[Open Questions]] item for **Sprint 2 gate 1**. A dated ADR-008 note only after the spike. |
| Label value unit / 10-millime price encoding (inference) | **Sprint 4 kickoff**, with shop 01's labels |
| Printer profile fields: columns per line, code page and its `ESC t` value, cutter yes/no (no drawer fields: the drawer is out of the MVP) | The **Sprint 2 v0.1 spec** |
| Digits-only wedge decoding (consequence 6) | **Sprint 3 kickoff** |

## What the shop 01 visit has to confirm
- **Printer:** model plate. Is it a receipt (ESC/POS) or a label (ZPL/TSPL) printer? ([[Hardware]] open question.) How is it connected? What is the roll width (measure it)? Is there a cutter? **Print the self-test page** (hold FEED while switching on): it usually shows the emulation, code pages and column count.
- **Scale:** model plate and metrology approval sticker. The ports on the back (RS-232, Ethernet, USB, Wi-Fi). Does it print labels or tickets? **3 to 5 labels photographed next to the scale's display showing their weight and price**, plus the barcode-format and price-decimals settings if someone can show them.
- **Scanner:** model. **Scan a known EAN into Notepad** on the shop's PC (AZERTY test).
- **PC:** Windows version, keyboard layout, free USB ports, Ethernet port.
- **Where they bought it** (reseller), to ask for manuals.

## Outcome
- [ ] Decided: no ADR needed; the purchase and its timing are the product owner's call.
- [ ] Parked / rejected — why:

## Suggested follow-up edits (not made; other owners)
| Note | Edit | Owner |
|---|---|---|
| [[Open Questions]] | Sprint 2 gate 1: printer status per transport; does a reprint cancel the pending spooler job? | lead / architect |
| Sprint 2 v0.1 spec | Printer profile fields: columns, code page and `ESC t` value, cutter (no drawer fields) | product-analyst |
| [[Sprint Plan]] | Only if the PO chooses to buy now: Sprint 2 no longer depends on the visit | lead, after the PO decides |
| Sprint 4 kickoff | Main risk: label scanning may already solve pain #3; label value unit with shop 01's labels | lead |
| [[Feature Backlog]] | "Arabic receipt as raster image" with its trigger; "test on the pilot shop's printer model or closest clone" (real fix of the Epson compromise) | product-analyst |
| [[Hardware]] | Link this note; partly answer "Which brands are common?" | product-analyst |
| Receipt mockups (Team review #50) | Test widths 32, 35, 42, 48 | ux-designer |
| Device settings screen | A named preset per printer model (e.g. "Epson TM-T20III 80 mm"), with the raw fields (columns, code page, `ESC t`, cutter) behind "Avancé" | ux-designer |
| Interview guide | Add: printer self-test page, 3–5 labels with known values, Notepad scan test | product-analyst |
| Compliance (Open Questions, accountant) | ANM approval of trade scales. Does a till reading an approved scale have its own requirements? **Does selling by a hand-typed weight ([[Open Questions]] l.34, option c) conflict with legal metrology?** | compliance-researcher |
| [[Glossary]] | Add RCN (restricted circulation number, prefixes 20–29) and ANM | compliance-researcher |
