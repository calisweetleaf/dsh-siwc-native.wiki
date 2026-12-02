<!--
wiki:
  project: dsh-chatgpt-siwc
  repo: calisweetleaf/dsh-siwc-native
  lang: zh-CN
  translation_of: Install.md
  source_sha256: c983c581a26096f5fb000f70f50a38cad6f666c2469d90fd8d4e7603d92fb4f7   # sha256 of the English page at translation time; mismatch = stale
  source_commit: 883ad1c5403b1ff1b03eebc0b35a3c4d456d2b53
  updated: 2026-12-02
  publish_as: Install-zh-CN.md
Translate prose and table text. Keep code, commands, paths, keys, and numbers unchanged.
-->

# 安装

[English](Install) | **简体中文**

[首页](Home) · [登录](Sign-in) · [故障排查](Troubleshooting)

## 前置条件

- Node `^22.19.0 || >=24.0.0`
- DeepSeek Harness `>=0.2.2-rc.1 <0.3.0`
- 机器必须能通过 HTTPS 访问 `auth.openai.com`（发现、令牌、JWKS）和 `api.openai.com`（模型、Responses）。
- 用于登录的浏览器必须与 DSH 运行在**同一台机器**上——OAuth 回调是 `127.0.0.1` 上的回环监听器。

## 从 Web 客户端安装

插件 → 按包名、Git URL、tarball 或本地路径安装 → 在 DSH 提示时重启 → 打开插件卡片 → **Sign in with ChatGPT**。

## 从终端安装

profile 必须位于 pnpm 参数之前：

```bash
dsh plugin --profile web add dsh-chatgpt-siwc              # npm (2.0.2 until 2.1.0 is published)
dsh plugin --profile web add ./dsh-chatgpt-siwc-2.1.0.tgz  # a packed tarball (bundles siwc-core)
dsh plugin --profile web why dsh-chatgpt-siwc              # inspect linkage & resolved version
dsh web --dump-config                                      # confirm siwc-dsh-core route config
```

安装打包好的 tarball 或 npm 包，**而不是源码目录**：已发布的 `lib/` 在宿主上无需构建步骤。`dsh plugin` 底层会调用 `pnpm`，因此请确保 `PATH` 上可以找到 `pnpm`（若出现 `spawn pnpm ENOENT`，可运行 `corepack enable pnpm`）。

### 为什么 tarball 携带 `node_modules/siwc-core`

`siwc-core` 是一个私有 workspace 包，容纳与主机无关的引擎。它**不发布到 npm**。因此 `package.json` 声明：

```json
"dependencies": { "siwc-core": "0.0.0" },
"bundleDependencies": ["siwc-core"]
```

`bundleDependencies` 把该依赖已安装的目录树装进 tarball 一起发布，于是 `siwc-core/*` 可以从已安装插件内部解析，无需注册表条目。没有它，每次安装都会在导入时失败。这由 `tests/package-metadata.test.ts` 强制保证。

随包捆绑的 core 是插件私有的：使用方自己的根目录无法 `import 'siwc-core'`，这是预期行为。

## 检查是否安装成功

```bash
dsh-chatgpt-siwc doctor          # token-free JSON: loaded build + path, accounts file, registrations, lock, port
dsh-chatgpt-siwc discover --json # token-free & PII-free report: plugin, readiness, models, capabilities
npm pack --dry-run               # expected: includes node_modules/siwc-core, lib/discover.js, locale/*.json, visual/icon.svg
```

Node 模块路径上其他位置的陈旧包副本——例如祖先 `node_modules` 中的旧符号链接——可能遮蔽已安装的那份。插件启动时会记录 `dsh-chatgpt-siwc <version> loaded from <path>`，`doctor` / `discover` 也打印同样的信息。**每次安装后都要检查。**

## 开发安装

```bash
git clone https://github.com/calisweetleaf/dsh-siwc-native.git
cd dsh-siwc-native
npm ci
npm run typecheck
npm test
```

该仓库是一个含两个包的 npm workspace：插件根（`dsh-chatgpt-siwc`）和 `packages/siwc-core`。`npm run build` 先构建 core，再构建服务端，最后构建浏览器 bundle。

CI 在每个 pull request 和每次 `main` 推送时运行的门禁（Node 22 和 24）：

```bash
npm ci
npm run typecheck
npm test
npm pack --dry-run
```

## tarball 中不包含什么

- 线上协议探针（`src/probe.ts`、`lib/probe.*`）——由 `files` 取反排除，并由测试强制保证。
- 任何编辑日志、归档、补丁目录或私有实验室路径——由 `tests/release-artifact.test.ts` 强制保证。

## 下一步

[登录](Sign-in) → 然后选一个模型开始聊天。如果有任何异常，先看[故障排查](Troubleshooting)。

---

<sub>已在 `release/2.1.0` 工作树上验证，2026-12-02（Node 24.22.1）。翻译：[简体中文](Install-zh-CN)。</sub>