<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: zh-CN
  translation_of: Caching.md
  source_sha256: 694c629b11ea351f8e2738df424be6a3594fdcba157d86d2aa848c2d473beafe   # sha256 of the English page at translation time; mismatch = stale
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  publish_as: Caching-zh-CN.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# 缓存

[English](Caching) | **简体中文**

[首页](Home) · [模型与覆盖项](Models-and-Overrides) · [故障排查](Troubleshooting)

`store: false` 意味着每次请求都重发完整对话历史。缓存正是让这件事变得可负担的关键——所以这个插件让缓存**具有确定性，而不是靠运气**。

## 四个机制

```text
prompt_cache_key = sessionId                     (sha256 when longer than 64 chars)
session-id header  = prompt_cache_key            (same value; the backend routes affinity on the header)
replay key         = sha256(client_id, subject, model)[:32]
instructions       = leading system messages only (later ones become in-place developer items)
```

### 1. 亲和性在请求头上，而非 body 键

在 body 中发送 `prompt_cache_key` 并假设后端按它路由，是通常的做法，而它不起作用。后端把缓存亲和性固定在 **`session-id` 请求头**上。这个插件在两处发送相同的值：

```ts
...(body.prompt_cache_key !== undefined ? { 'session-id': body.prompt_cache_key } : {}),
```

一个会话，一条缓存路由。没有会话 id 就不发送请求头——不发明任何东西。

### 2. 系统提示词不再自我重写

把每条系统消息都折叠进 `instructions` 会在每轮重写消息 0，使整个缓存前缀失效。适配器改为声明：

```ts
systemPromptUpdate: 'in-history'
```

只有**开头的**系统消息成为 `instructions`；之后的原地保留为 developer 项。

### 3. 加密推理被重放，而非重新推理

在 `store: false` 且没有重放的情况下，模型每次工具往返都从头重新推理。请求改为要求：

```ts
include: ['reasoning.encrypted_content']
```

并且已完成的推理项被重新插入到**其工具调用之前**，仅在重放键匹配时。键是 `sha256(client_id, subject, model).slice(0, 32)`——账户加模型，绝不是令牌或邮箱。

### 4. 前缀可观测

前缀缓存指纹记录器把缓存前缀的稳定指纹与提供方报告的 `cached_tokens` 一起记录，于是未命中是可观测的，而不是推断出来的（`src/prefix-fingerprint.ts`）。

缓存令牌按请求在用量块（`cacheReadTokens`）中报告，并保存在本地的按账户花费计中，绝不发送到任何地方。

## 证据

只列测量过的结果。任何未测量的都如实标注。

| 指标 | 值 | 设置 |
| --- | --- | --- |
| 提示词缓存亲和性，独立基准 | 仅 body `prompt_cache_key`：**6/6 次运行缓存 0.00**。带 `session_id` 请求头：**6/6 次运行 0.91–0.98**，两个模型。请求头存在后，body 键没有产生可测量的差异 | [Kogen Bench 轮次 `chatgpt-session-cache-1`](https://bench.kogen.dev/rounds/chatgpt-session-cache-1/)，在 ChatGPT 订阅 Responses 路由（`api.openai.com/v1/responses`）上的合成 8 轮对话——与本插件使用的路由相同 |
| 提示词缓存命中率，**本插件线上** | **尚未测量** | 2.1.0 树上没有运行过任何线上轮次。线上探针需操作者授权 |
| 套餐令牌接受 `include` + `prompt_cache_key` 的缓存 | **未验证** | 如果首个线上轮次回答 400，先去掉 `include` |
| 代码契约 | 33 个文件共 591 / 591 测试，包括经由宿主自己的 `AssistantStreamAccumulator` 和 `BlockAssembler` 的往返，外加 40 个 golden 固定装置钉住线上协议字节 | 在 `release/2.1.0` 上 `npm ci && npm test`，Node 24.22.1，2026-12-02 |

Kogen 基准**不是**对本构建的测量。它是本插件所实现的请求头机制的独立证据。

## 已知限制

- 完整工具 schema 每次请求都重发，且宿主循环注入按请求的上下文（time-context、runtime-context、技能目录）。如果其中任何内容位于缓存前缀中，无论适配器做什么，命中率都会下降。决定性的测试是对同一轮中两个连续请求做字节级 diff——**尚未在线上运行**。
- 推理项发送时不带 `id`。
- 线上缓存探针尚未运行；在一个真实会话上测量 `cached_tokens` 是下一个需操作者授权的步骤。

## 相关

- 以省略方式强制这一切的线上协议构建器：`packages/siwc-core/src/core/wire/request.ts`。
- 请求头在 `packages/siwc-core/src/core/engine/client.ts`（`buildRequestInit`）中构建。
- 测试：`tests/prompt-cache.test.ts`、`tests/prefix-fingerprint.test.ts`、`tests/golden-capture.test.ts`。

---

<sub>已在 `release/2.1.0` 工作树上验证，2026-12-02（Node 24.22.1）。翻译：[简体中文](Caching-zh-CN)。</sub>