# flutter_qjs_next 文档

[English](https://github.com/NanCunChild/flutter_qjs_next/wiki/Home) · **简体中文**

通过 `dart:ffi` 为 [QuickJS](https://github.com/bellard/quickjs) 提供 Flutter / Dart 绑定。

| | |
|--|--|
| **引擎** | QuickJS **2026-06-04**（内嵌） |
| **平台** | Android、iOS、macOS、Linux、Windows |
| **不支持** | Web（仅原生 FFI） |
| **公共入口点** | `package:flutter_qjs_next/flutter_qjs_next.dart`（28 个符号，无 FFI）+ `package:flutter_qjs_next/diagnostics.dart`（12 个符号，互不重叠） |
| **从 1.x 升级** | 参见[迁移指南：1.x 到 2.0.0](https://github.com/NanCunChild/flutter_qjs_next/wiki/migration-1-x-to-2-0.zh-CN) |
| **包** | `flutter_qjs_next` |

`doc/wiki/` 下的这棵目录树是项目 wiki 的**事实来源**。  
推送到 `main`/`master`（`doc/wiki/**` 下的路径）时，CI 会运行 `scripts/sync-wiki.sh` 并将页面镜像到 [GitHub Wiki](https://github.com/NanCunChild/flutter_qjs_next/wiki)（`README.md` → `Home.md`，`README.zh-CN.md` → `Home-zh-CN.md`）。

**一次性设置：** 在仓库设置中启用 **Wikis**，在 Wiki UI 中创建任意第一个页面（会创建 `*.wiki.git`），并允许 Actions 对 contents 拥有**读/写**权限。本地试运行：`WIKI_DRY_RUN=1 bash scripts/sync-wiki.sh`。

## 从这里开始

1. **[入门](https://github.com/NanCunChild/flutter_qjs_next/wiki/getting-started.zh-CN)** — 安装、集成、Flutter 命令、最小测试  
2. **[概念](https://github.com/NanCunChild/flutter_qjs_next/wiki/concepts.zh-CN)** — 单个运行时、任务、桥接、隔离  
3. **[安全](https://github.com/NanCunChild/flutter_qjs_next/wiki/security.zh-CN)** — 不可信脚本的默认设置  
4. **[生产检查清单](https://github.com/NanCunChild/flutter_qjs_next/wiki/production-checklist.zh-CN)** — 多租户池、求值路径、RSS  

## 文档地图

### API

- [概览](https://github.com/NanCunChild/flutter_qjs_next/wiki/overview.zh-CN)
- [运行时](https://github.com/NanCunChild/flutter_qjs_next/wiki/runtime.zh-CN)
- [Dart ↔ JS 桥接](https://github.com/NanCunChild/flutter_qjs_next/wiki/bridge.zh-CN)
- [类型与封送](https://github.com/NanCunChild/flutter_qjs_next/wiki/types-and-marshalling.zh-CN)
- [Promise 与事件循环](https://github.com/NanCunChild/flutter_qjs_next/wiki/promises-and-event-loop.zh-CN)
- [字节码](https://github.com/NanCunChild/flutter_qjs_next/wiki/bytecode.zh-CN)
- [引擎池](https://github.com/NanCunChild/flutter_qjs_next/wiki/engine-pool.zh-CN)
- [日志](https://github.com/NanCunChild/flutter_qjs_next/wiki/logging.zh-CN)
- [Web API（WinterTC 子集）](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis.zh-CN)

### 指南

- [安全](https://github.com/NanCunChild/flutter_qjs_next/wiki/security.zh-CN)
- [性能](https://github.com/NanCunChild/flutter_qjs_next/wiki/performance.zh-CN)
- [**生产集成检查清单**](https://github.com/NanCunChild/flutter_qjs_next/wiki/production-checklist.zh-CN) — 池 / 软重置 / evalJson / TypedArray / RSS
- [内存与生命周期](https://github.com/NanCunChild/flutter_qjs_next/wiki/memory-and-lifecycle.zh-CN)
- [浸泡测试 RSS 分析](https://github.com/NanCunChild/flutter_qjs_next/wiki/soak-rss-analysis.zh-CN)
- [ES 模块](https://github.com/NanCunChild/flutter_qjs_next/wiki/modules.zh-CN)
- [**迁移指南：1.x 到 2.0.0**](https://github.com/NanCunChild/flutter_qjs_next/wiki/migration-1-x-to-2-0.zh-CN) — 移除的入口点、重命名的 API、破坏性变更、前后对比配方
- [从 `flutter_js` / 旧版 `flutter_qjs` 迁移](https://github.com/NanCunChild/flutter_qjs_next/wiki/migration-from-flutter-js.zh-CN)
- [平台](https://github.com/NanCunChild/flutter_qjs_next/wiki/platforms.zh-CN)

### 配方

- [Hello eval](https://github.com/NanCunChild/flutter_qjs_next/wiki/hello-evaluate.zh-CN)
- [异步桥接 + Promise](https://github.com/NanCunChild/flutter_qjs_next/wiki/async-bridge.zh-CN)
- [TypedArray](https://github.com/NanCunChild/flutter_qjs_next/wiki/typed-arrays.zh-CN)
- [evalJson](https://github.com/NanCunChild/flutter_qjs_next/wiki/evaluate-json.zh-CN)
- [多租户池](https://github.com/NanCunChild/flutter_qjs_next/wiki/multi-tenant-pool.zh-CN)
- [AJV 校验](https://github.com/NanCunChild/flutter_qjs_next/wiki/ajv-validation.zh-CN)
- [选择 Web API](https://github.com/NanCunChild/flutter_qjs_next/wiki/choosing-web-apis.zh-CN)

### 其他

- [架构](https://github.com/NanCunChild/flutter_qjs_next/wiki/overview.zh-CN)
- [测试与基准测试](https://github.com/NanCunChild/flutter_qjs_next/wiki/testing-and-benchmarks.zh-CN)
- [故障排查](https://github.com/NanCunChild/flutter_qjs_next/wiki/troubleshooting.zh-CN)
- [FAQ](https://github.com/NanCunChild/flutter_qjs_next/wiki/faq.zh-CN)
- [变更日志](https://github.com/NanCunChild/flutter_qjs_next/blob/main/CHANGELOG.md)（仓库根目录）

## 本包不是什么

- 不是浏览器，也不是完整的 Web API 表面（没有 DOM、没有 `WebAssembly`、没有 XHR）  
- 不是符合 WinterTC 的运行时——有关已安装的子集，参见 [Web API](https://github.com/NanCunChild/flutter_qjs_next/wiki/web-apis.zh-CN)  
- Android 上不是 JavaScriptCore（始终是 QuickJS）  
- 默认不联网：仅当你传入 `JsFetchOptions` 时才存在 `fetch`  
- 本身不是安全沙箱——你必须设置限制并控制桥接  

## 链接

- 仓库：https://github.com/NanCunChild/flutter_qjs_next  
- 问题：https://github.com/NanCunChild/flutter_qjs_next/issues  
- 示例应用：`example/`  
