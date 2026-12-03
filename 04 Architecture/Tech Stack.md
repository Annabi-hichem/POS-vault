---
status: draft
---
# Tech Stack

> Each choice becomes an ADR once decided. Developer background: **.NET + Blazor**.

| Layer | Proposal | Status | ADR |
|---|---|---|---|
| Till app | Windows desktop, **Blazor Hybrid**: WPF + BlazorWebView (WebView2) | accepted | [[ADR-003 Till platform - Windows desktop with Blazor Hybrid]] |
| Shared UI | Razor class library (till + back office) | accepted | ADR-003 |
| Back office | Blazor web app | idea | — |
| API / sync server | ASP.NET Core | idea | — |
| Local DB (till) | SQLite + EF Core — money as integer millimes, GUID v7 keys; WAL + `synchronous=FULL`, append-only triggers, online backups | accepted | [[ADR-005 Data ownership and sync]], [[ADR-009 Local database and backup]] |
| Central DB | SQL Server or PostgreSQL | idea | — |
| Solution structure | 5 projects: Domain, Data, Hardware, Ui, Till (+ BackOffice, SyncApi later) | accepted | [[ADR-007 Solution structure]] |
| Printing | ESC/POS renderer + transport (Windows spooler RAW, TCP 9100, serial) behind `IReceiptPrinter` | accepted | [[ADR-008 Hardware abstraction]] |
| Scale | Checkout scale via `System.IO.Ports` behind `ICheckoutScale`; Wi-Fi label scale PLU push behind `IScaleCatalogSync` (**after the first pilot**, Team review decision 5); label barcodes parsed in Domain | accepted | [[ADR-008 Hardware abstraction]] |
| Languages | Resource files, FR + EN, RTL-ready | accepted | [[ADR-004 Languages French and English]] |
| Licensing | Offline-checkable signed license key | idea | [[Business Model - Licensing]] |
