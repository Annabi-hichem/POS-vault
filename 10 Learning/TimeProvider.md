---
type: learning
adopted: 2026-12-07 (Sprint 1, task 5)
---
# TimeProvider

**What it is.** The .NET abstraction of "now" (`System.TimeProvider`, built in since .NET 8). Code asks `clock.GetUtcNow()` instead of `DateTime.Now`; production passes `TimeProvider.System`, tests pass a fake clock set to any instant.

**Why now.** The VAT rate in force depends on the shop's **local date** at finalisation (BR-007, ADR-013 §4). Tests must sell "the day before" and "the day of" a rate change, and around midnight in Tunis, without waiting for the date.

## In this repo
- `FiscalClock.LocalDate(clock)` (`Pos.Domain/Fiscal`): UTC now from the clock, converted to Africa/Tunis.
- Windows 10 1809 (the till's minimum) can't resolve the IANA id `Africa/Tunis` without ICU, so `FiscalClock` falls back to the Windows zone `W. Central Africa Standard Time` (UTC+1, no DST). Found by `/code-review` in Sprint 1.
- Stored dates are UTC only: `UtcDateTimeConverter` refuses a non-UTC `DateTime` on write.
- Tests: `FixedTimeProvider` in `Pos.Data.Tests` (a `TimeProvider` whose `GetUtcNow()` returns a set value).

## Rules I keep
- Never `DateTime.Now` or `DateTime.UtcNow` in domain or data code: take a `TimeProvider`.
- Convert to local time only to pick a date or to display it.
