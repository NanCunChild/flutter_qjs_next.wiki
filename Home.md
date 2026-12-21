# flutter_qjs_next documentation

**English** · [简体中文](https://github.com/NanCunChild/flutter_qjs_next/wiki/Home-zh-CN)

Flutter / Dart bindings for [QuickJS](https://github.com/bellard/quickjs) via `dart:ffi`.

| | |
|--|--|
| **Engine** | QuickJS **2026-06-04** (embedded) |
| **Platforms** | Android, iOS, macOS, Linux, Windows |
| **Not supported** | Web (native FFI only) |
| **Public entrypoints** | `package:flutter_qjs_next/flutter_qjs_next.dart` (28 symbols, FFI-free) + `package:flutter_qjs_next/diagnostics.dart` (12 symbols, disjoint) |
| **Upgrading from 1.x** | See [Migration Guide: 1.x to 2.0.0](https://github.com/NanCunChild/flutter_qjs_next/wiki/migration-1-x-to-2-0) |
| **Package** | `flutter_qjs_next` |

This tree under `doc/wiki/` is the **source of truth** for the project wiki.  
On push to `main`/`master` (paths under `doc/wiki/**`), CI runs `scripts/sync-wiki.sh` and mirrors pages to the [GitHub Wiki](https://github.com/NanCunChild/flutter_qjs_next/wiki) (`README.md` → `Home.md`, `README.zh-CN.md` → `Home-zh-CN.md`).

**One-time setup:** enable **Wikis** in repo settings, create any first page in the Wiki UI (creates `*.wiki.git`), and allow Actions **read/write** contents. Local dry-run: `WIKI_DRY_RUN=1 bash scripts/sync-wiki.sh`.

## Start here

1. **[Getting Started](https://github.com/NanCunChild/flutter_qjs_next/wiki/getting-started)** — install, integrate, Flutter commands, minimal test  
2. **[Concepts](https://github.com/NanCunChild/flutter_qjs_next/wiki/concepts)** — one runtime, jobs, bridges, isolation  
3. **[Security](https://github.com/NanCunChild/flutter_qjs_next/wiki/security)** — defaults for untrusted scripts  
4. **[Production checklist](https://github.com/NanCunChild/flutter_qjs_next/wiki/production-checklist)** — multi-tenant pool, eval paths, RSS  

## Documentation map

### API

- [Overview](https://github.com/NanCunChild/flutter_qjs_next/wiki/overview)
- [Runtime](https://github.com/NanCunChild/flutter_qjs_next/wiki/runtime)
- [Dart ↔ JS bridge](https://github.com/NanCunChild/flutter_qjs_next/wiki/bridge)
- [Types & marshalling](https://github.com/NanCunChild/flutter_qjs_next/wiki/types-and-marshalling)
- [Promises & event loop](https://github.com/NanCunChild/flutter_qjs_next/wiki/promises-and-event-loop)
- [Bytecode](https://github.com/NanCunChild/flutter_qjs_next/wiki/bytecode)
- [Engine pool](https://github.com/NanCunChild/flutter_qjs_next/wiki/engine-pool)
- [Logging](https://github.com/NanCunChild/flutter_qjs_next/wiki/logging)
- [Web APIs (WinterTC subset)](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis)

### Guides

- [Security](https://github.com/NanCunChild/flutter_qjs_next/wiki/security)
- [Performance](https://github.com/NanCunChild/flutter_qjs_next/wiki/performance)
- [**Production integration checklist**](https://github.com/NanCunChild/flutter_qjs_next/wiki/production-checklist) — pool / soft / evalJson / TypedArray / RSS
- [Memory & lifecycle](https://github.com/NanCunChild/flutter_qjs_next/wiki/memory-and-lifecycle)
- [Soak RSS analysis](https://github.com/NanCunChild/flutter_qjs_next/wiki/soak-rss-analysis)
- [ES modules](https://github.com/NanCunChild/flutter_qjs_next/wiki/modules)
- [**Migration Guide: 1.x to 2.0.0**](https://github.com/NanCunChild/flutter_qjs_next/wiki/migration-1-x-to-2-0) — removed entrypoints, renamed APIs, breaking changes, before/after recipes
- [Migration from `flutter_js` / older `flutter_qjs`](https://github.com/NanCunChild/flutter_qjs_next/wiki/migration-from-flutter-js)
- [Platforms](https://github.com/NanCunChild/flutter_qjs_next/wiki/platforms)

### Recipes

- [Hello eval](https://github.com/NanCunChild/flutter_qjs_next/wiki/hello-evaluate)
- [Async bridge + Promise](https://github.com/NanCunChild/flutter_qjs_next/wiki/async-bridge)
- [TypedArrays](https://github.com/NanCunChild/flutter_qjs_next/wiki/typed-arrays)
- [evalJson](https://github.com/NanCunChild/flutter_qjs_next/wiki/evaluate-json)
- [Multi-tenant pool](https://github.com/NanCunChild/flutter_qjs_next/wiki/multi-tenant-pool)
- [AJV validation](https://github.com/NanCunChild/flutter_qjs_next/wiki/ajv-validation)
- [Choosing Web APIs](https://github.com/NanCunChild/flutter_qjs_next/wiki/choosing-web-apis)

### Other

- [Architecture](https://github.com/NanCunChild/flutter_qjs_next/wiki/overview)
- [Testing & benchmarks](https://github.com/NanCunChild/flutter_qjs_next/wiki/testing-and-benchmarks)
- [Troubleshooting](https://github.com/NanCunChild/flutter_qjs_next/wiki/troubleshooting)
- [FAQ](https://github.com/NanCunChild/flutter_qjs_next/wiki/faq)
- [Changelog](https://github.com/NanCunChild/flutter_qjs_next/blob/main/CHANGELOG.md) (repo root)

## What this package is not

- A browser or a complete Web API surface (no DOM, no `WebAssembly`, no XHR)  
- A WinterTC-conformant runtime — see [Web APIs](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis) for the subset that is installed  
- JavaScriptCore on Android (always QuickJS)  
- Networked by default: `fetch` exists only when you pass `JsFetchOptions`  
- A security sandbox by itself — you must set limits and control bridges  

## Links

- Repository: https://github.com/NanCunChild/flutter_qjs_next  
- Issues: https://github.com/NanCunChild/flutter_qjs_next/issues  
- Example app: `example/`  
