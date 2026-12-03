---
status: accepted
date: 2026-12-03
---
# ADR-003 Till platform — Windows desktop with Blazor Hybrid

## Context
The till must:
- work **offline** ([[ADR-001 Offline-first till]])
- talk directly to **hardware**: ticket printer, barcode reader, electronic scale ([[Hardware]])
- be fast all day long on modest shop PCs

The developer knows **.NET and Blazor** well.

## Options considered
| | Pure web app (browser) | Windows desktop (native .NET) | **Blazor Hybrid** (desktop app + Blazor UI) |
|---|---|---|---|
| Printer (silent ESC/POS) | ❌ needs a local helper program | ✅ direct | ✅ direct (.NET code) |
| Scale (serial/USB) | ⚠️ Web Serial: Chrome only, user permission each time | ✅ `System.IO.Ports` | ✅ same |
| Barcode reader | ✅ (keyboard mode) | ✅ | ✅ |
| Offline | ⚠️ PWA + IndexedDB, fragile | ✅ local SQLite | ✅ local SQLite |
| Performance | Good | Best | Very good |
| Reuse Blazor skills | ✅ | ❌ (WPF/WinForms UI) | ✅ |
| Share UI with back office | ✅ | ❌ | ✅ (Razor class library) |

## Decision
**Blazor Hybrid on Windows, hosted in WPF**: a native .NET **WPF** app hosting Blazor components through **`BlazorWebView`** (WebView2).
- The till UI is written in **Blazor** (existing skill)
- Hardware, local database and sync run in **native .NET**, with full access to the PC
- The **back office** is a Blazor web app reusing the same components

## Consequences
- ✅ Full hardware access + offline + one technology (C#/Blazor) everywhere
- ✅ Same UI components shared between till and back office
- ⚠️ Windows only for the till — an Android tablet later would mean switching host; see *Host: WPF + BlazorWebView vs .NET MAUI* below (only the thin host layer is rewritten, not the screens)
- ⚠️ WebView2 runtime must be present on the PC + self-contained deployment (lessons from ConsoleAdmin)
- ⚠️ Needs an installer and an update mechanism

## Host: WPF + BlazorWebView (chosen) vs .NET MAUI
- **WPF + BlazorWebView** — the till is Windows only; WPF is mature, simple to package, and close to the WinForms + WebView2 setup already known from ConsoleAdmin.
- **.NET MAUI** — only worth it if an Android tablet till becomes a real need. Since the UI lives in a Razor class library, switching host later means rewriting only the thin host layer, not the screens.

## Status
accepted (validated by the product owner, 2026-12-03)
