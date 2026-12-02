<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: zh-CN
  translation_of: Home.md
  source_sha256: f802da82c68e8fd97be607285cb653551238765385b278d103c614aa5faa19b9   # sha256 of the English page at translation time; mismatch = stale
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  publish_as: Home-zh-CN.md
  release_note: 2.1.0 事实已在 release/2.1.0 工作树上核验（typecheck 退出码 0，34 个文件共 604/604 测试通过，npm pack 165 个文件 / 335.3 kB 并捆绑 node_modules/siwc-core，以及独立 DSH_HOME 验证）。线上缓存命中率仍未测量。
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# dsh-chatgpt-siwc

[English](Home) | **简体中文**

一个 [DeepSeek Harness](https://github.com/deepseek-ai)（DSH）插件，通过官方 **Sign in with ChatGPT（SIWC）** 流程，用**你自己的 ChatGPT Plus/Pro 套餐**承载模型调用：先动态 OAuth 注册，再使用签发的 OAuth 访问令牌调用公共 Responses API。

不是 API key。不是 Codex 登录。不是共享令牌服务。你的订阅、你的账户、你的机器。

| | |
| --- | --- |
| 状态 | 2.1.0 已备好发布（2026-12-02），分支 `release/2.1.0` |
| npm | [`dsh-chatgpt-siwc`](https://www.npmjs.com/package/dsh-chatgpt-siwc) — 最新已发布版本为 2.0.2；2.1.0 是备好的后继版本 |
| 运行时 | TypeScript，Node `^22.19.0 \|\| >=24.0.0`，DSH 宿主 `>=0.2.2-rc.1 <0.3.0` |
| 许可证 | MIT |
| 仓库 | [calisweetleaf/dsh-siwc-native](https://github.com/calisweetleaf/dsh-siwc-native) |

## 页面

| 页面 | 解答 |
| --- | --- |
| [安装](Install) | 如何把它装进 DSH，又如何确认加载的是正确的构建？ |
| [登录](Sign-in) | OAuth 流程如何工作，什么授权了用量消耗，又如何退出登录？ |
| [模型与覆盖项](Models-and-Overrides) | 模型列表从哪里来，如何更改推理力度或上下文窗口？ |
| [缓存](Caching) | 为什么这个插件发送 `session-id` 请求头，是什么让缓存具有确定性？ |
| [故障排查](Troubleshooting) | 出了故障——错误码是什么意思，先运行什么？ |
| [更新日志](Changelog) | 2.1.0 有什么变化？ |

完整的工程参考——组件、API 面、证据表、路线图、术语表——在仓库的 [`docs/WIKI.md`](https://github.com/calisweetleaf/dsh-siwc-native/blob/main/docs/WIKI.md) 中。

## 它的不同之处

套餐路由被视为在代码中强制执行的契约，而不是一种感觉：

- **实时模型发现与 DSH `siwc_discover` 工具。** 按账户调用 `GET /v1/models`，本地缓存并带离线回退。推理力度来自目录条目，绝不凭空发明。`dsh-chatgpt-siwc discover` 与可选的 `siwc_discover` 工具（`ctx.inject(['tools'], ...)`）暴露不含令牌的就绪状态与模型，并由 `dsh` 清单元数据支撑（`icon`、`dsh.manifestVersion: 1`、`dsh.bundle.listedByDefault: true`、`locale/*.json`）。
- **确定性的提示词缓存。** `session-id` 请求头携带与 `prompt_cache_key` 相同的值，系统提示词不再在对话中途自我重写，加密推理被重放而非重新推理。见[缓存](Caching)。
- **登录不等于授权。** 被授予的 `chatgpt.tokens.use.direct` 作用域才是用量闸门。仅登录成功不会启用任何东西。
- **与主机无关的引擎。** 可移植的一半位于 `packages/siwc-core`，零宿主导入、零 `node:*` 导入，由导入边界测试强制保证。它通过 `bundleDependencies` 随插件 tarball 一起发布。

## 一次调用的流程

```text
DSH loop -> adapter.stream() -> serializeRequest() -> POST /v1/responses (store:false, stream:true)
  -> SSE stream -> translator -> harness chunks (text / reasoning / tool calls / usage)
  -> next turn replays history + encrypted reasoning, same session-id header
```

线上协议构建器**以省略的方式**强制执行套餐契约：请求只携带套餐路由允许的内容，路由禁止的任何东西从不发送——不是被清洗、不是被赋默认值，而是根本不存在。每个请求都带 `store: false` 和 `stream: true`；绝不发送 `max_output_tokens`、`temperature`、`top_p`、`prompt_cache_retention`、`truncation`、`metadata` 或 `user`。

## 边界

这些没有商量余地，并在代码和测试中强制执行：

- 仅使用 SIWC 公共 Responses API。绝不使用 `~/.codex/auth.json`、Codex 后端端点或 Codex 应用凭据。
- 不做账户池化，不做共享令牌服务。一个账户的 client id 只会与该账户自己的令牌一起传输。
- bearer 令牌只会发送到 `https://api.openai.com` 或精确的回环主机。形似主机、userinfo 花招、尾部点号、非默认端口，以及向公共源发送明文，都会被以 `INVALID_CONFIG` 拒绝。
- 令牌和机密绝不出现在日志、CLI 输出、测试、文档或公共产物中。`dsh-chatgpt-siwc doctor` 与 `dsh-chatgpt-siwc discover`（以及 `siwc_discover`）在构造上就不含令牌与 PII。
- 你的登录凭据只留在这台计算机上：Harness 主目录中一个仅属主可读的文件。

## 无关联声明

与 OpenAI 或 DeepSeek 无关联，也未获其背书。"ChatGPT" 是 OpenAI 的商标；包名以描述性方式携带它，在 2.1.0 中保持不变。

## 许可证

MIT。见 [LICENSE](https://github.com/calisweetleaf/dsh-siwc-native/blob/main/LICENSE)。

---

<sub>事实已于 2026-12-02（Node 24.22.1）对照 `main` 的 `883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53` 与 `release/2.1.0` 工作树核验。翻译：[简体中文](Home-zh-CN)。</sub>