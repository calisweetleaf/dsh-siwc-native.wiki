<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: zh-CN
  translation_of: Changelog.md
  source_sha256: 723f9f89578092493968201b90f666fab8d0b4fd2a6d1afe8d99ddaf928a53e3   # sha256 of the English page at translation time; mismatch = stale
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  publish_as: Changelog-zh-CN.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# 更新日志

[English](Changelog) | **简体中文**

[首页](Home) · [安装](Install) · [缓存](Caching)

带文件级指引的完整条目在仓库的 [`CHANGELOG.md`](https://github.com/calisweetleaf/dsh-siwc-native/blob/main/CHANGELOG.md) 中。本页是面向读者的摘要。

## 2.1.0 — 2026-12-02

首个从 `0.2.1-rc.5` 引擎线构建的发布版本。npm 上的 `2.0.x` 版本以 2.0 标签发布了 rc.5 *源码*；下面的引擎工作从未发布过。2.1.0 把那棵完成的树移植到 `main`，把与主机无关的引擎提取为随包捆绑的 `siwc-core` 包，并补上 2.0.0 中那项被 2.0.2 回退的可靠性行为。

### 可靠性

- 提示词缓存亲和性通过 `session-id` **请求头**发送，而不仅是 body 键。
- 系统提示词不再在对话中途自我重写（`systemPromptUpdate: 'in-history'`）。
- 加密推理被重放而非重新推理，以账户 + 模型为键。
- 提供方上下文溢出失败映射到规范的 `CONTEXT_WINDOW_EXCEEDED`。
- 不受支持的配置默认力度被省略；显式的按请求力度保持严格。
- 流空闲看门狗，回退值 `300000` ms，遵循 `streamIdleTimeoutMs`。
- 重试策略与可重试码分类；被门控的刷新以 `SERVER` 呈现，带 `providerRetryAfterMs` 提示。
- 前缀缓存指纹记录器，让缓存未命中可观测。
- **响应头前准入期限**（从 2.0.0 移植，曾被 2.0.2 回退）：等待 HTTP 响应头有界；响应头前的失败是 `TIMEOUT` 或 `TRANSPORT`，绝不重试。2xx 但无 body 是 `MALFORMED_RESPONSE`；以 socket 拒绝形式到达的中止以 `ABORTED` 结束。

### 认证加固

- 回环登录路径上的回调 state 与 argv 加固。
- ID 令牌在刷新时重新验证。
- 终态刷新码结束重试循环并要求重新认证。
- `earliestRefreshAt` 门控防止刷新风暴。
- 轮换式 refresh token 跨进程恰好交换一次；交换失败时已存储的令牌集保持原样。
- 令牌源允许列表（仅 `https://api.openai.com` 或精确回环）。
- 套餐用量是一项授权：`chatgpt.tokens.use.direct` 作用域是用量闸门。
- Vault 平台注入让凭据存储留在宿主自己的机制上。

### 模型目录

- 按账户实时 `GET /v1/models` 发现，本地缓存并带离线回退。没有静态列表，没有发明的力度。
- 目录 TTL（5 分钟）、ETag 重新校验与新鲜度处理。
- 保留原始目录行用于容量与可见性决策。
- 按模型的 `modelOverrides`，覆盖上下文窗口与公示力度。
- 配额、空响应与 medium 分类进入宿主分类体系。

### 用户体验

- 用于推理展示的思考平滑器。
- 本地按账户花费计（绝不发送到任何地方）。
- 设置卡片与账户面板以当前语言环境渲染失败并提供重试，卸载前取消待处理的登录。
- 双语 CLI、`doctor` 与 `discover` 输出（`--lang zh|en`，否则语言环境变量）。
- 附件投影是宿主策略；拒绝保持显式。

### 发现与插件就绪

- `package.json` 中的包发现元数据（`icon: "./visual/icon.svg"`、`exports["./discover"]`、`dsh.manifestVersion: 1`、`dsh.bundle.listedByDefault: true`、`dsh.bundle.patch`、`dsh.client`）与 `locale/{en,zh}.json` 中的双语描述。
- 与宿主无关的 `src/discover.ts`（`discoverSiwc`、`createSiwcDiscoveryTool`、`SIWC_DISCOVERY_TOOL_NAME`），在 `src/index.ts` 中通过 `ctx.inject(['tools'], ...)` 可选注册不含令牌且不含 PII 的 `siwc_discover` DSH 工具（保持 `inject = ['llm']` 不变）。
- CLI `dsh-chatgpt-siwc discover [--refresh] [--json] [--store <path>] [--lang zh|en]`（`src/bin.ts`、`src/locales/cli.ts`），以及 `src/index.ts` 中过时注释的协调修复（`siwc-dsh-core`、`300000 ms (300 seconds)`）。

### 线上探针

- 需操作者授权的线上协议探针，捕获响应头与未知 SSE 事件，原始且脱敏。
- **从发布的 tarball 中排除**，并由测试强制保证。**没有执行过任何线上运行。**

### 核心提取（`siwc-core`）

- 引擎现在是 `packages/siwc-core`，**零宿主导入、零 `node:*` 导入**，由导入边界测试强制保证。
- 宿主**按引用**接入真实平台机制，而不是重新实现。
- 40 个 golden 固定装置钉住线上协议字节与流块；整个提取过程中全部字节一致。
- 语义请求 IR、Responses 线上协议构建器、稳定流事件模型、SSE 翻译器、引擎客户端、账户会话、错误/i18n 闭包与契约类型全部移入 core。宿主副本被删除，而非留 shim。
- 可移植的纯 TS SHA-256，与 `node:crypto` 字节一致，可经 `setHasher` 注入。
- 内联图像承载已存在于 core 中（`SiwcInlineImage` → `input_image`），拒绝守卫被收窄而非移除。**宿主映射器尚未注入它，因此 2.1.0 线上协议仍仅文本。**

### 打包与发布

- 版本 **2.1.0**（npm `latest` 是 2.0.2，更低的版本无法作为 `latest` 发布）。
- `bundleDependencies: ["siwc-core"]` 把 `node_modules/siwc-core` 装进 tarball 一起发布；core 不在 npm 上。
- core 现在标记为 `private: true`，因此只有插件本身可发布。产品仍是 `dsh-chatgpt-siwc`：一条 Cordis 行（`id`/`name` 为 `dsh-chatgpt-siwc`，provider 为 `siwc-dsh-core`）和一个 `bin`。
- `homepage` / `repository` / `bugs` 现在指向 `calisweetleaf/dsh-siwc-native`。包名与 `bin` 不变。
- 发布边界由测试强制保证：发布树中没有实验室路径、编辑日志、归档或补丁目录。
- `engines` 不变。

### 已验证

在 `release/2.1.0` 上本地运行，Node 24.22.1，2026-12-02：

| 门禁 | 结果 |
| --- | --- |
| `npm ci` | 退出码 0 |
| `npm run typecheck` | 退出码 0（core + 服务端 + 客户端） |
| `npm test` | 604 / 604 通过，34 个文件 |
| 发现与 schema 检查（R4） | `npm run build` 退出码 0；`discover --json` / `--lang zh` 退出码 0；DSH schema 检查通过；`tests/discovery.test.ts`（10）、`tests/package-metadata.test.ts`（6）、`tests/plugin.test.ts`（12）、`tests/i18n.test.ts`（123）通过 |
| `npm pack` | 165 个文件（68 个位于 `node_modules/siwc-core`，无探针）；打包后 `335.3 kB`，解包后 `1.3 MB` |
| 已安装 tarball 导入 | 插件入口（`apply` 是函数；根入口导出 48 个运行时符号）、`./discover`、浏览器 bundle 与六个 `siwc-core` 子路径全部可导入；独立 `DSH_HOME` 验证通过 |
| `npm publish --dry-run` | 退出码 0 |

### 已知限制与待办事项

- 图像和文件输入在线上协议上仍仅文本。
- 线上缓存探针尚未运行；本构建的提示词缓存命中率未测量。
- 实时 Ultra 推理尚未测试。
- 包名仍携带 ChatGPT 商标（`dsh-chatgpt-siwc`）；重命名是一项单独的需操作者授权的决策。
- `store: false` 每次请求重发完整历史。

## 2.0.2 — 2026-11-11

2.0.x 标签上的缓存亲和性与推理修复。回退了 2.0.0 的适配器新增项：双语 `providerMessage()`、`stream()` / `streamRequest()` 拆分、响应头前准入期限，以及 `SIWC_RESPONSE_HEADER_TIMEOUT` / `SIWC_RESPONSE_TRANSPORT` / `SIWC_RESPONSE_NO_BODY` 码及其六个语言环境键。

## 2.0.1 — 2026-11-10

发布到 npm。不包含 rc.5 引擎线。

## 2.0.0 — 2026-11-10

发布到 npm。新增响应头前准入期限与双语提供方消息（两者均在 2.0.2 回退；期限在 2.1.0 向前移植）。

## v0.2.1-rc.3 — 2026-11-09

详情面板打包修复（`meta.detail` 作为文件路径）。原生选择器为 GPT-6.1 Terra 显示了 Ultra；未测试线上 Ultra 推理。

## v1.0.0 — 2026-11-08

正式公开发布。

---

<sub>已在 `release/2.1.0` 工作树上验证，2026-12-02（Node 24.22.1）。翻译：[简体中文](Changelog-zh-CN)。</sub>