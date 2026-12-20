# API overview

Import:

```dart
import 'package:flutter_qjs_next/flutter_qjs.dart';
```

## Entry points

| Symbol | Role |
|--------|------|
| `getJavascriptRuntime(...)` | Create a configured `JavascriptRuntime` (QuickJS) + enable promise helpers |
| `kDefaultJsMemoryLimit` | Default per-runtime QuickJS heap cap: **64 MiB**; not a process RSS cap |
| `QuickJsRuntime2` | Concrete engine (cast when you need QuickJS-only APIs) |
| `JavascriptRuntime` | Abstract API shared with flutter_js-style call sites |
| `JsEvalResult` | Evaluate result wrapper |
| `JsEnginePool` / `JsEnginePoolConfig` | Bounded multi-engine pool |
| `FlutterQjsLogger` | Logging for native/bridge diagnostics and JS `console` |
| `HandlePromises` extension | `enableHandlePromises`, `handlePromise` |
| `JsWebApis` / `JsWebModule` / `JsFetchOptions` | Which Web APIs a context gets, and `fetch`'s network policy ([Web APIs](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis)) |
| `JsModuleBundle` | An ES module graph compiled once, loaded without the module loader ([Bytecode](https://github.com/NanCunChild/flutter_qjs_next/wiki/bytecode#module-bundles)) |
| `IsolateQjs` | QuickJS on a worker isolate (async API; `bundle:` / `moduleSources:` / per-evaluate sources; interrupt / terminate / live `readResourceUsage()` & out-of-band `memoryUsage()`) |
| `JsInterruptHandle` / `JsInterruptReason` | Shared thread-safe cancel / deadline / execution-budget control block, live resource metrics (`readResourceUsage()`), and structured interrupt reasons |
| `JsResourceUsage` / `JsMemoryUsage` | Per-container live memory + OS thread CPU snapshot (`getResourceUsage()` / `readResourceUsage()`) and full 26-field QuickJS heap breakdown (`getMemoryUsage()` / `memoryUsage()`) |
| `readNativeHeapUsage()` / `trimNativeHeap()` | Process-wide C heap accounting and page release ([Memory & lifecycle](https://github.com/NanCunChild/flutter_qjs_next/wiki/memory-and-lifecycle#native-c-heap)) |
| `readBridgeStats()` | Native bridge allocation / copy counters |

## `JsEvalResult`

```dart
class JsEvalResult {
  final String stringResult;
  final dynamic rawResult;
  final bool isPromise;
  final bool isError;
}
```

- Prefer **`rawResult`** for typed use (`int`, `Map`, `Uint8List`, `JSInvokable`, `Future`, …).  
- **`stringResult`** is a display/debug string (`toString()` of the value or error).  
- **`isError`**: JS threw or result is a `JSError`.  
- **`isPromise`**: result was detected as a Promise-like / Dart `Future` from marshalling.

## Compatibility shims

| Argument | Behavior in flutter_qjs_next |
|----------|------------------------------|
| `forceJavascriptCoreOnAndroid` | Ignored — always QuickJS |
| `xhr` | Ignored — there is no XHR. For `fetch`, pass `webApis: JsWebApis(fetch: JsFetchOptions(...))` ([Web APIs](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis)) |

## QuickJS-only features

Cast when needed:

```dart
final qjs = js as QuickJsRuntime2;
qjs.autoExecutePendingJobs = false;
qjs.hasPendingJobs;
qjs.dispatch();
// moduleHandler / hostPromiseRejectionHandler via QuickJsRuntime2 constructor
```

`getJavascriptRuntime` does not currently forward `moduleHandler`; construct `QuickJsRuntime2` yourself if you need modules, then call `enableHandlePromises()` if desired.

## Subpages

1. [Runtime](https://github.com/NanCunChild/flutter_qjs_next/wiki/runtime)  
2. [Bridge](https://github.com/NanCunChild/flutter_qjs_next/wiki/bridge)  
3. [Types & marshalling](https://github.com/NanCunChild/flutter_qjs_next/wiki/types-and-marshalling)  
4. [Promises & event loop](https://github.com/NanCunChild/flutter_qjs_next/wiki/promises-and-event-loop)  
5. [Bytecode](https://github.com/NanCunChild/flutter_qjs_next/wiki/bytecode)  
6. [Engine pool](https://github.com/NanCunChild/flutter_qjs_next/wiki/engine-pool)  
7. [Logging](https://github.com/NanCunChild/flutter_qjs_next/wiki/logging)  
8. [Web APIs](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis)  
