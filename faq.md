# FAQ

### Does this support Flutter Web?

No. It uses `dart:ffi` and a native QuickJS library.

### Is this the same as flutter_js?

It aims for a **compatible** API surface (`getJavascriptRuntime`, bridges, `JsEvalResult`) but always uses QuickJS and does not ship XHR. See [Migration](https://github.com/NanCunChild/flutter_qjs_next/wiki/migration-from-flutter-js).

### Why is my `fetch` failing?

`fetch` is installed only when the runtime is created with
`webApis: JsWebApis(fetch: JsFetchOptions(...))`, and each URL (including every
redirect hop) must pass `allowUrl`. See [Web APIs](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis).

### What is the default memory limit?

**64 MiB per QuickJS runtime** (`kDefaultJsMemoryLimit`). Pass `memoryLimit: 0`
for an unlimited QuickJS heap (not recommended for untrusted or multi-engine
use). This does not cap Dart/Flutter/native memory or process RSS.

### Should I create a runtime per call?

No — reuse one runtime or use `JsEnginePool`.

### Why `evaluateJson`?

Deep JS→Dart conversion is expensive for large pure data. JSON round-trip in-engine is much faster.

### Do I need to free functions returned from JS?

Yes — cast to `JSInvokable` and call **`free()`** when you own them. Handles the package itself holds (timer and `fetch` callbacks) are released on `dispose` / reset.

### Can I run untrusted user scripts safely?

Only with careful limits and **no privileged bridges**. See [Security](https://github.com/NanCunChild/flutter_qjs_next/wiki/security). This is not a multi-tenant OS sandbox.

### Why does `dart run` crash?

Recent Dart compilers can crash when compiling some FFI callback patterns. Prefer **`flutter test`** / **`flutter run`**.

### How do I load ES modules?

Use `QuickJsRuntime2(moduleHandler: ...)` — not exposed on `getJavascriptRuntime` today.

### Where is the changelog?

[CHANGELOG.md](https://github.com/NanCunChild/flutter_qjs_next/blob/main/CHANGELOG.md) at the repository root.
