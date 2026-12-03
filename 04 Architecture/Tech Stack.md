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
| Local DB (till) | SQLite + EF Core — money as integer millimes, GUID v7 keys | idea | [[ADR-005 Data ownership and sync]] |
| Central DB | SQL Server or PostgreSQL | idea | — |
| Printing | Raw ESC/POS from .NET | idea | — |
| Scale | `System.IO.Ports` (serial) / price-embedded barcodes | idea | — |
| Languages | Resource files, FR + EN, RTL-ready | accepted | [[ADR-004 Languages French and English]] |
| Licensing | Offline-checkable signed license key | idea | [[Business Model - Licensing]] |
