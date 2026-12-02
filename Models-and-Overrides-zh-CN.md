<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: zh-CN
  translation_of: Models-and-Overrides.md
  source_sha256: 8c4c5837d916fa39cac1be602574c4ec64c3c6dc705c18e987f0bce0a5fd7773   # sha256 of the English page at translation time; mismatch = stale
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  publish_as: Models-and-Overrides-zh-CN.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# 模型与覆盖项

[English](Models-and-Overrides) | **简体中文**

[首页](Home) · [安装](Install) · [缓存](Caching) · [故障排查](Troubleshooting)

## 没有静态模型列表

没有硬编码的模型数组，也没有硬编码的档位规则。索引来自账户：

```text
GET /v1/models   (per account, with the plan access token)
```

- 首次加载选择器时获取账户的目录；之后的加载读取本地索引。
- 保留原始目录行，因此容量与可见性决策使用提供方实际说过的内容。
- 离线回退让选择器在目录无法访问时仍可用。
- 目录标记为在 API 中不可用的模型会被过滤掉。

无需凭据即可重建并查看：

```bash
dsh-chatgpt-siwc models          # prints model IDs, names, advertised effort IDs
dsh-chatgpt-siwc discover --json # token-free readiness + cached models (add --refresh for live /v1/models)
```

## DSH 发现工具（`siwc_discover`）

当 DSH 挂载了可选的 `tools` 服务（`src/index.ts` 中通过 `ctx.inject(['tools'], ...)` 接入，保持 `inject = ['llm']` 不变）时，插件会注册来自宿主无关模块 `src/discover.ts` 的 `siwc_discover`（同时以 `discoverSiwc` / `createSiwcDiscoveryTool` 导出自 `dsh-chatgpt-siwc` 与 `dsh-chatgpt-siwc/discover`）：

- **参数：**`action`（`"all" | "status" | "models"`，默认 `"all"`）、`refresh`（`boolean`，默认 `false`——除非为 `true`，否则仅读缓存）、`lang`（`"en" | "zh"`，默认 `"en"`）。
- **并发与安全：**`isConcurrencySafe` 返回 `refresh !== true`；输出（`plugin`、`auth`、`models`、`capabilities`、`diagnostics`、`summary`）严格不含令牌与邮箱/PII。

## 新鲜度

本地索引会被重新校验，而不是永远信任：

| 机制 | 值 | 位置 |
| --- | --- | --- |
| 目录 TTL | `CATALOG_TTL_MS = 5 * 60 * 1000`（5 分钟） | `packages/siwc-core/src/constants.ts` |
| ETag 重新校验 | 索引过期时发起条件请求 | `src/oauth.ts` |
| 显式刷新 | `refreshModelCatalog()` | `src/adapter.ts` |

退出登录或清除令牌会清空索引——目录属于账户，不属于机器。

## 推理力度

推理力度来自模型的目录条目（`supported_reasoning_levels`），绝不凭空发明。在有公示的地方，选择器可以显示 `minimal`、`low`、`medium`、`high`、`xhigh`、`max`、`ultra`。

- 所选力度被**精确**保留。不受支持的模型/力度组合会在上游失败；绝不会被静默降级。
- 配置的**默认**力度若模型不支持，则被省略，让模型使用自己的默认值。显式的**按请求**力度保持严格。
- 除非力度为 `none`，否则请求 `reasoning.summary: 'auto'`。

在配置中设置默认值：

```yaml
reasoningEffort: high
```

## 按模型覆盖

`modelOverrides` 让你修正目录对特定模型的公示，而不触碰发现路径：

```yaml
modelOverrides:
  some-model-slug:
    contextWindow: 200000
    efforts: [low, medium, high]
```

| 键 | 类型 | 效果 |
| --- | --- | --- |
| `contextWindow` | number | 覆盖用于溢出分类的上下文窗口 |
| `efforts` | string[] | 覆盖该模型公示的力度列表 |

定义于 `src/index.ts`；由 `tests/plugin.test.ts` 覆盖。

## 配置参考

| 键 | 默认值 | 效果 |
| --- | --- | --- |
| `provider` | `siwc-dsh-core` | 插件注册的提供方路由 id；重命名会原子地重新注册路由 |
| `agentNameHint` | `DSH SIWC` | 动态注册时向 ChatGPT 展示的名称 |
| `apiBaseUrl` | `https://api.openai.com` | 只接受 `https://api.openai.com` 或精确的回环主机 |
| `reasoningEffort` | 未设置 | 设置后作为 Responses 的 `reasoning.effort` 发送 |
| `modelOverrides` | 未设置 | 按模型的上下文窗口与力度覆盖 |
| `storePath` | Harness 主目录 `chatgpt-siwc/accounts.json` | 账户文件覆盖 |
| `streamIdleTimeoutMs` | `300000` | Responses 流的字节空闲看门狗，等待 HTTP 响应头也使用同一预算 |

配置字段是易变的：提交的更改无需重启即可生效。

人类 CLI 输出的语言**不是**配置键：`--lang zh|en`，否则 `LC_ALL` → `LC_MESSAGES` → `LANG`（`zh_*` 选择中文）。

## 2.1.0 的输入模态

线上协议**仅支持文本**。图像和文件块由宿主映射器投影为文本，路由无法承载的任何内容会在本地以 `UNSUPPORTED_CONTENT` 拒绝，而不是被静默丢弃。

可移植 core 已经能把解析出的内联图像字节（`SiwcInlineImage`）渲染为 `input_image` 内容部分，保持其在文本与工具输出之间的精确位置。宿主映射器尚未注入这些字节，因此 2.1.0 不发送任何二进制内容。托管工具在套餐路由上不受支持。

---

<sub>已在 `release/2.1.0` 工作树上验证，2026-12-02（Node 24.22.1）：`tests/oauth.test.ts`、`tests/plugin.test.ts`、`tests/reliability.test.ts`、`tests/unsupported-content.test.ts`、`tests/core-image-carriage.test.ts`。翻译：[简体中文](Models-and-Overrides-zh-CN)。</sub>