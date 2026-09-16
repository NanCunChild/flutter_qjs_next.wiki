# Concepts

Mental model for **flutter_qjs_next**. Read this after [Getting Started](https://github.com/NanCunChild/flutter_qjs_next/wiki/getting-started).

## One runtime = one QuickJS engine

`getJavascriptRuntime()` (or `QuickJsRuntime2(...)`) creates:

- A native `JSRuntime` + `JSContext` (QuickJS heap)
- Dart channel maps keyed by a **unique engine instance id**
- A `ReceivePort` used for the JS job / event loop side

Engines do **not** share `globalThis`. Create many only when you need isolation; otherwise reuse one runtime or use [`JsEnginePool`](https://github.com/NanCunChild/flutter_qjs_next/wiki/engine-pool).

Engine ids look like:

```text
qjs-<isolateHash>-<serial>-<microseconds>
```

so parallel isolates do not collide in the static channel registry.

## Layering

```text
Your Flutter / Dart app
        │
        ▼
lib/  (JavascriptRuntime, QuickJsRuntime2, pool, marshalling)
        │  dart:ffi
        ▼
cxx/ffi.cpp   stable C ABI (heap-allocated JSValue*)
        │
        ▼
cxx/quickjs/  embedded QuickJS 2026-06-04
```

You almost always stay on the Dart API. Freeing raw `JSValue*` yourself is undefined; use package wrappers (`JSInvokable.free()`, `dispose()`, etc.).

## Built-ins on `init()`

When a runtime is constructed, `JavascriptRuntime.init()` installs:

| Feature | Role |
|---------|------|
| [Web APIs](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis) `core` | `console`, timers, `queueMicrotask`, `performance`, `structuredClone`, `atob`/`btoa`, `DOMException`, `crypto` random values |
| [Web APIs](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis) other modules | Off by default: `URL`, encoding, events, streams, `Blob`, `Headers`/`Request`/`Response`, `crypto.subtle`, `navigator`, and `fetch` |
| `sendMessage(channel, payload)` | Call Dart handlers registered with `onMessage` / `setupBridge` |

These are reinstalled after [`reinitialize()`](https://github.com/NanCunChild/flutter_qjs_next/wiki/runtime) and `softReset()` (pool reset).
Web APIs are selected per module and installed with their dependency closure:
`JsWebApis()` installs `core` only, `JsWebApis(modules: {JsWebModule.url})` adds
URL parsing, `JsWebApis.standard()` installs everything that is pure computation,
and `JsWebApis.none()` gives an engine with no Web APIs at all.

## Evaluating code

| API | Use when |
|-----|----------|
| `evaluate` | Normal path; full JS→Dart conversion of the result |
| `evaluateAsync` | Same work, returned as `Future` (implementation is still sync evaluate) |
| `evaluateJson` | Result is a JSON-serializable tree; **much faster** for large arrays/objects |
| `compile` + `evaluateBytecode` | Precompile once, run bytecode many times |

Results are wrapped in [`JsEvalResult`](https://github.com/NanCunChild/flutter_qjs_next/wiki/overview): `stringResult`, `rawResult`, `isError`, `isPromise`.

## Jobs, Promises, and the host loop

QuickJS Promise reactions and other microtasks sit on a **job queue**.

- By default **`autoExecutePendingJobs` is `true`**: after `evaluate` / `evaluateJson` / `evaluateBytecode` / `callFunction`, the runtime drains pending jobs.
- You can also call `executePendingJob()` / `executePendingJobs()` yourself.
- Timer and `fetch` callbacks run a microtask checkpoint themselves; host Futures resolved back into JS may still need `dispatch()` and/or [`handlePromise`](https://github.com/NanCunChild/flutter_qjs_next/wiki/promises-and-event-loop).

Disabling auto-drain is useful when you want explicit control or minimal post-call work.

## Dart ↔ JS values

Marshalling converts:

- Primitives, lists, maps  
- Errors → `JSError`  
- Functions → `JSInvokable` (call with `invoke`, then **`free()`** when done)  
- `TypedData` ↔ TypedArray (bulk copy fast path)  
- `ByteBuffer` ↔ `ArrayBuffer`  

Deep object graphs via full `jsToDart` are convenient but slower; prefer `evaluateJson` when you only need data.

Details: [Types & marshalling](https://github.com/NanCunChild/flutter_qjs_next/wiki/types-and-marshalling).

## Bridges (host functions)

JS calls Dart:

```js
sendMessage('myChannel', JSON.stringify({ a: 1 }));
```

Dart registers:

```dart
js.onMessage('myChannel', (args) { /* args often a List/Map from JSON */ });
```

Treat channel names and payloads as **untrusted** if scripts are untrusted. Prefer bridges over string-building eval for host entry points.

## Isolation strategies

| Approach | When |
|----------|------|
| Single long-lived runtime | One app feature, trusted or carefully gated scripts |
| Multiple runtimes | Hard isolation between features/tenants |
| [`JsEnginePool`](https://github.com/NanCunChild/flutter_qjs_next/wiki/engine-pool) | Bounded concurrency; default warm reuse (`resetMode: none`); multi-tenant prefer **`soft`** (not `hard` as RSS fix) |

Ship multi-tenant / high-churn code with the [Production checklist](https://github.com/NanCunChild/flutter_qjs_next/wiki/production-checklist).

## Compatibility knobs

`getJavascriptRuntime(forceJavascriptCoreOnAndroid: …, xhr: …)` accepts flutter_js-style arguments but:

- Always uses QuickJS  
- Installs `fetch` only when you pass `JsFetchOptions` ([Web APIs](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis)); never XHR  

See [Migration](https://github.com/NanCunChild/flutter_qjs_next/wiki/migration-from-flutter-js).

## Next

- [API overview](https://github.com/NanCunChild/flutter_qjs_next/wiki/overview)  
- [Security](https://github.com/NanCunChild/flutter_qjs_next/wiki/security)  
- [Recipes](https://github.com/NanCunChild/flutter_qjs_next/wiki/hello-evaluate)  
