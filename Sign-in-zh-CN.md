<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: zh-CN
  translation_of: Sign-in.md
  source_sha256: 8e19eee6784fe33ba7c99aeeb42ffe5c07a469997fb3bbed7a77c63839721f85   # sha256 of the English page at translation time; mismatch = stale
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  publish_as: Sign-in-zh-CN.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# 登录

[English](Sign-in) | **简体中文**

[首页](Home) · [安装](Install) · [故障排查](Troubleshooting)

## 流程

从插件卡片登录（**Sign in with ChatGPT**），或从终端：

```bash
dsh-chatgpt-siwc login [--no-browser] [--new]
```

| 标志 | 效果 |
| --- | --- |
| `--no-browser` | 打印授权 URL 而不是打开它 |
| `--new` | 强制全新的动态客户端注册，而不是复用本宿主的注册 |

步骤按顺序如下：

1. 针对固定 issuer（`auth.openai.com`）进行**发现**，带文档记载的回退端点。
2. **动态客户端注册**——向 ChatGPT 展示的应用名是 `agentNameHint`（默认 `DSH SIWC`）。
3. 在浏览器中进行 **PKCE 授权**，返回到 `127.0.0.1` 上的回环回调。
4. **令牌交换**，然后**对 ID 令牌做 JWKS 验证**。
5. 账户被持久化到 Harness 主目录中一个仅属主可读的文件。

在浏览器中同时批准应用**和 ChatGPT 套餐访问**。回到卡片后，它显示*已连接*，模型选择器列出 ChatGPT 模型。

## 登录不等于授权

登录成功是一个身份，不是消耗用量的许可。用量闸门是被授予的作用域：

```text
chatgpt.tokens.use.direct
```

没有它，即使账户已登录，模型调用也会被拒绝。套餐用量是一项授权，你可以随时在 ChatGPT 设置（**Manage usage**）中查看或撤销，那里也承载按应用的用量上限。

请求计入你的 ChatGPT 套餐限额。

## 令牌存放在哪里

- Harness 主目录中一个仅属主可读的账户文件（默认 `chatgpt-siwc/accounts.json`；用 `storePath` 覆盖）。
- 写入经过跨进程锁（`accounts.json.lock`）。
- bearer 令牌只会发送到 `https://api.openai.com` 或精确的回环主机。`src/api-origin.ts` 拒绝形似后缀、userinfo 花招、尾部点号、非默认端口、向公共源发送明文，以及 Codex 后端——全部以 `INVALID_CONFIG`。
- 任何命令或发现界面都不打印令牌、邮箱或机密。`doctor`、`status` 和 `discover`（以及 `siwc_discover` DSH 工具）在构造上就不含令牌与 PII。

## 刷新

刷新是协调式的，而非简单粗暴的：

- 轮换式 refresh token 在进程内调用者、不同 store 实例和不同操作系统进程之间**恰好交换一次**。交换失败时，已存储的令牌集保持原样。
- ID 令牌在**刷新时重新验证**，而不仅在首次登录时。
- `earliestRefreshAt` 门控防止对受限端点的刷新风暴；被门控的刷新以可重试的 `SERVER` 呈现，并带 `providerRetryAfterMs` 提示。
- 终态刷新码会结束循环并要求重新认证，而不是再交换一次：`invalid_grant`、`invalid_token`、`invalid_refresh_token`、`token_expired`、`refresh_token_expired`、`refresh_token_invalidated`、`refresh_token_reused`。
- **模型调用上的 401** 意味着套餐令牌在服务器侧被拒绝，尽管它在本地仍是新鲜的。适配器强制刷新一次并重试请求一次，然后才呈现 `AUTH`。401 是明确的拒绝，因此这次重试不会重复消耗用量。

从未返回响应头的失败 fetch 则不同：它的下落未知，因此**绝不重试**。见[缓存](Caching)和[故障排查](Troubleshooting)。

## 退出登录

```bash
dsh-chatgpt-siwc logout [--purge]
```

在发现得到的撤销端点执行撤销，然后清除本地令牌。`--purge` 还会移除账户记录。未确认的撤销会在重试后报告，本地退出登录仍会完成。

## 硬性边界

- 仅 SIWC 公共流程。绝不使用 `~/.codex/auth.json`、Codex 后端端点或 Codex 应用凭据。
- 不做池化，不做共享令牌服务。一个账户的 client id 只会与该账户自己的令牌一起传输。
- 真实的 OAuth 登录或撤销绝不作为自动化测试运行。测试套件使用隔离的 store 和注入的 fetch/回调接缝，外加回环监听器。

## 如果登录中断

卡片会指出它停在哪个步骤（例如*正在用批准交换访问权限*）并附机器码。运行：

```bash
dsh-chatgpt-siwc doctor
dsh-chatgpt-siwc discover --json
dsh-chatgpt-siwc status
```

然后见[故障排查](Troubleshooting)。

---

<sub>已在 `release/2.1.0` 工作树上验证，2026-12-02（Node 24.22.1）：`tests/oauth.test.ts`（47）、`tests/security.test.ts`（57）、`tests/jwt.test.ts`（12）、`tests/login-recovery.test.ts`（4）。翻译：[简体中文](Sign-in-zh-CN)。</sub>