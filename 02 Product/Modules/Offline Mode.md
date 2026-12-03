---
status: validated
type: module
---
# Offline Mode

## Purpose
✅ **Required.** The till must keep selling with no internet connection. See [[ADR-001 Offline-first till]].

## Features
- [ ] Full checkout offline (sell, pay, print, refund)
- [ ] Local database on the till
- [ ] Automatic sync when the connection comes back
- [ ] Visible online/offline indicator
- [ ] Products/prices downloaded to the till in advance

## Business rules
- Each ticket gets a number generated **on the till** (unique even offline)
- see [[Business Rules]]

## Open questions
- How long can a till stay offline (hours? days?)
- Two tills offline at the same time selling the last item in stock → which wins?
- Price changed in the back office while a till is offline → when does it apply?
