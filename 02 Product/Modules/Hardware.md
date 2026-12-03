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
| Electronic scale | ✅ yes | Two modes: connected scale (serial/USB protocol) **or** price-embedded barcodes printed by the scale |
| Cash drawer | ❓ | Usually opened by the ticket printer |
| Customer display | ❓ | |
| Card payment terminal | ❓ | |
| Touch screen | ❓ | |

## Open questions
- Which brands/models are common in Tunisian shops? (decides which protocols to support first)
- Scale: which protocol? → test with a real scale early
