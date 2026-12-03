---
status: draft
type: module
---
# Hardware

## Purpose
Connect the physical devices of the shop to the till.

## Devices
| Device | Required | Notes |
|---|---|---|
| Ticket printer | ✅ yes | Usually ESC/POS protocol, USB / network / Bluetooth; 58 or 80 mm paper |
| Barcode reader | ✅ yes | Most act like a keyboard (easy); EAN-13 barcodes |
| Electronic scale | ✅ yes | See "Scales" below: **network label scale** (Wi-Fi/Ethernet) and/or **checkout scale** (USB/serial) |
| Cash drawer | ❓ | Usually opened by the ticket printer |
| Customer display | ❓ | |
| Card payment terminal | ❓ | |
| Touch screen | ❓ | |

## Scales
Two kinds, and a grocery may have both:

| | Network label scale (Wi-Fi / Ethernet) | Checkout scale (USB / serial) |
|---|---|---|
| Where | Produce or deli counter | At the till |
| App → scale | **Product list (PLU: code, name, price/kg) pushed over the network**, re-sent on every price change | — |
| Scale → till | **Printed label** with a barcode (typically EAN-13 starting with `2`: product code + weight or price), scanned at the till | **Live weight** read by the till on request |
| Protocol | Brand-specific (CAS, DIGI, Dibal, Aclas, Rongta…): **one adapter per brand** | Brand-specific serial protocol, simpler |

Design rules:
- The scale is one more place the catalogue is pushed to: catalogue owned by the back office (ADR-005), pushed to tills **and** scales. Interface `IScaleCatalogSync` with one adapter per brand, plus a **simulator** for tests (no device in CI).
- The label barcode format is **configurable**: prefix, digit counts for product code and weight/price, check digit. Decoding it is brand-neutral.
- A label scale works on its own when the network is down: it keeps its last product list. The till shows when a scale's last sync failed.

*(Wi-Fi label scale requirement given by the product owner, 2026-12-03.)*
*(2026-12-03, Team review decision 5: pushing PLUs to the label scale comes **after the first pilot**. Reading scale labels at the till stays in the MVP.)*

## Open questions
- **Interview 01's printer "looks like a Zebra"**: Zebra-style desktop printers are usually **label printers** (ZPL/TSPL languages), not ESC/POS receipt printers. Get the model plate. If it's a label printer, either the shop also needs a receipt printer, or we add a label language. Possibly useful anyway for printing barcode labels for loose goods.
- **Which label scale brand/model for v1?** Look at the scales in the shops you interview: brand, model, Wi-Fi or cable, does someone retype prices on it today?
- Which brands/models are common in Tunisian shops? (decides which protocols to support first)
- Scale: which protocol? → test with a real scale early
