<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: zh-CN
  translation_of: Troubleshooting.md
  source_sha256: 7eeee9910090746f3855ddd0c8e36c9fae6cee772d731f4bd4171b4a571ef9b1   # sha256 of the English page at translation time; mismatch = stale
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  publish_as: Troubleshooting-zh-CN.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# 故障排查

[English](Troubleshooting) | **简体中文**

[首页](Home) · [安装](Install) · [登录](Sign-in) · [缓存](Caching)

## 先运行这个

```bash
dsh-chatgpt-siwc doctor
dsh-chatgpt-siwc discover --json
```

`doctor` 打印**不含令牌的 JSON**：已加载的构建及其路径、账户文件、注册项、锁和端口。`discover` 打印不含令牌与 PII 的摘要（或 `--json` 报告），涵盖插件身份、套餐用量就绪状态、缓存或实时模型（`--refresh`）以及回调诊断。它们是任何安装后的首选检查，因为 Node 模块路径上其他位置的陈旧包副本可能遮蔽已安装的那份。插件启动时也会记录 `dsh-chatgpt-siwc <version> loaded from <path>`。

然后（外加 DSH 链接检查）：

```bash
dsh-chatgpt-siwc status                     # token-free public view of the account
dsh-chatgpt-siwc models                     # rebuild and print the account's model index
dsh plugin --profile web why dsh-chatgpt-siwc
dsh web --dump-config
```

人类输出语言：`--lang zh|en`，否则 `LC_ALL` → `LC_MESSAGES` → `LANG`。

## 错误码

| 码 | 含义 | 怎么办 |
| --- | --- | --- |
| `AUTH` | 登录缺失、过期，或套餐令牌被拒绝。也涵盖被拒绝的强制刷新 | `dsh-chatgpt-siwc login`，并在浏览器中批准 **ChatGPT 套餐**访问 |
| `INVALID_CONFIG` | `apiBaseUrl` 不是 `https://api.openai.com` 或精确的回环主机 | 修正配置。形似主机、userinfo、尾部点号、非默认端口，以及向公共源发送明文，按设计都会被拒绝 |
| `QUOTA` | 账户配额或余额耗尽，或触发了订阅共享限制 | 在 ChatGPT 设置中查看 **Manage usage** |
| `RATE_LIMIT` | 被提供方限流；提供方发送 `retry-after` 时携带 `providerRetryAfterMs` | 等待提示的时间，然后重试 |
| `SERVER` | 5xx / 408，或被门控的刷新 | 可重试；宿主重试策略按它路由 |
| `TIMEOUT` | 流空闲超过看门狗，**或**等待 HTTP 响应头超时 | 检查连通性。消息会指明是哪一种，响应头超时会以 ms 指明其预算 |
| `TRANSPORT` | socket 在 body 中途断开，或连接在任何响应头到达前失败 | 重试。响应头前的失败绝不自动重试，因为 POST 的下落未知 |
| `MALFORMED_RESPONSE` | 提供方接受了请求但没有返回流 body，或工具调用格式错误 | 不可重试；重试可能重复消耗套餐用量 |
| `CONTEXT_WINDOW_EXCEEDED` | 请求超出模型的上下文窗口 | 缩短历史，或修正 `modelOverrides.contextWindow` |
| `UNSUPPORTED_CONTENT` | 套餐路由无法承载的图像或文件输入 | 2.1.0 线上协议仅文本；见[模型与覆盖项](Models-and-Overrides) |
| `ABORTED` | 调用者中止 | 无需修复 |
| `STORE_LOCKED` | 账户文件锁被持有 | 见下文 |
| `INVALID_CATALOG` | 模型目录响应不可用 | `dsh-chatgpt-siwc models` 重建 |
| `INVALID_CREDENTIAL` / `MISSING_CREDENTIAL` | ID 令牌 / 身份 / client-id 不匹配，或没有账户 | 重新登录 |

响应头前的 `TIMEOUT` 或 `TRANSPORT` **绝不自动重试**。从未返回响应头的 POST 可能已经消耗了套餐用量，再发一次可能消耗两次。唯一的例外是明确的 **401**，它证明拒绝且未消耗：那会强制一次刷新和一次重试。

## 插件 CLI 报 `spawn pnpm ENOENT`

`dsh plugin --profile web ...` 会把包安装与检查委派给 `pnpm`。如果 `dsh plugin --profile web why dsh-chatgpt-siwc` 或 `add` 报 `spawn pnpm ENOENT`，说明 `PATH` 上缺少 `pnpm` 或其链接已损坏：

```bash
which pnpm && pnpm --version
corepack enable pnpm   # if Corepack is installed with Node but pnpm shims are missing
```

## 孤儿锁

进程在持有 `accounts.json.lock` 时被杀死，会留下孤儿锁，阻塞写入者直到它被移除（`dsh-atomic-write` 策略）。

插件**以两种语言安全地报告它，但不删除它**。消息会告诉你先停止所有 DSH 进程，再自行移除锁。这是刻意的：删除另一个存活进程持有的锁会损坏账户文件。

## 登录在流程中途中断

卡片会指出它停在哪个步骤——例如*正在用批准交换访问权限*——并附机器码。常见原因：

- 浏览器和 DSH 在**不同机器**上。回调是 `127.0.0.1` 上的回环监听器；它们必须是同一台机器。
- 套餐访问未被批准。仅登录不是授权：被授予的 `chatgpt.tokens.use.direct` 作用域才是用量闸门。
- 终态刷新码（`invalid_grant`、`refresh_token_expired`、`refresh_token_reused`、…）意味着已存储的凭据不再可用。重新登录，而不是重试。

见[登录](Sign-in)。

## 模型选择器为空或过期

```bash
dsh-chatgpt-siwc models
```

索引按账户保存，在 5 分钟 TTL 后以 ETag 条件请求重新校验。退出登录会清空它。如果目录无法访问，离线回退让选择器仍可用。

## 缓存似乎没有命中

读取按请求用量块中的 `cacheReadTokens`。然后阅读[缓存](Caching)——特别是关于宿主注入的按请求上下文位于缓存前缀中的已知限制。**本构建的线上命中率尚未测量**，所以在对同一轮中两个连续请求做字节级 diff 之前，不要把低数值当作回归。

## 报告问题

附上 `doctor` 输出（它不含令牌）、它指明的版本和加载路径、机器码和步骤。**绝不附上令牌、授权请求头或你的账户文件。**

---

<sub>已在 `release/2.1.0` 工作树上验证，2026-12-02（Node 24.22.1）：`tests/admission-deadline.test.ts`、`tests/reliability.test.ts`、`tests/security.test.ts`、`tests/release-boundaries.test.ts`。翻译：[简体中文](Troubleshooting-zh-CN)。</sub>