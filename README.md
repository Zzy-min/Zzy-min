<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <img src="./assets/banner.svg" alt="张子阳 · 把想法做成能运行、能验证的项目" width="100%" />
  </picture>

  <p>
    <a href="https://qling.it.com/">个人主页 qling.it.com</a> &nbsp;·&nbsp;
    <a href="https://qling.it.com/projects">全部项目</a> &nbsp;·&nbsp;
    <a href="https://qling.it.com/resume">在线简历</a> &nbsp;·&nbsp;
    <a href="https://qling.it.com/resume.pdf">下载 PDF</a> &nbsp;·&nbsp;
    <a href="https://blog.csdn.net/Zzydzyg0618">CSDN 博客</a> &nbsp;·&nbsp;
    <a href="mailto:zzy19812007@gmail.com">zzy19812007@gmail.com</a>
  </p>
</div>

<br />

郑州轻工业大学软件工程本科（大二，第 17 届蓝桥杯 Java 省赛二等奖）。专注 **本地优先（Local-First）AI Agent 工具链**、**多模型路由网关** 与 **全栈应用交付**，用 Java、Python 与 TypeScript 把产品想法推进为可运行、可测试、可持续维护的真实工程。

正在寻找 **AI Agent 开发 / 全栈工程实习**（可随时沟通 · 支持远程或线下）。

---

### 01 · 精选作品

#### 核心代表作

- **`01` [Voling 日记](https://github.com/Zzy-min/voonie)** — `微信原生小程序` · `React 19` · `FastAPI` · `SQLAlchemy` · `Redis`  
  AI 语音日记与情绪陪伴产品，打通语音转写、语义配图、绘本、回忆日历与 Vonnie 角色陪伴；落地微信登录/会话刷新、草稿持久化、会话并发锁、幂等写入及真机弱网恢复。  
  [案例长页](https://qling.it.com/projects/voling/) · [源码仓库](https://github.com/Zzy-min/voonie)

- **`02` [轻灵 Qling](https://github.com/Zzy-min/qling)** — `TypeScript` · `Node.js` · `SQLite` · `MCP` · `Electron`  
  本地优先 AI Agent 工作台（CLI / 流式 TUI / Desktop），内置 SQLite Checkpoint/Resume、失败上下文保留、MCP 白名单治理与 Computer Use v3；`v1.5.0` 已通过 GitHub Releases、npm（`@qlingzzy/qling`）、微软 WinGet（[#494170](https://github.com/microsoft/winget-pkgs/pull/494170)）与 Scoop 四渠道分发，并推进 `v2.0.0` 不变量加固与容器化 SWE-bench 评测。  
  [案例长页](https://qling.it.com/projects/qling/) · [源码仓库](https://github.com/Zzy-min/qling) · [npm](https://www.npmjs.com/package/@qlingzzy/qling)

#### 开源维护

- **`03` [codex-router](https://github.com/duolahypercho/codex-router)** — `Python` · `Responses SSE` · `OAuth 2.0 PKCE` · `Windows ACL`  
  面向 `3.9k+ Stars` 开源路由网关累计合入 **8 个核心 PR**（[#178](https://github.com/duolahypercho/codex-router/pull/178) · [#264](https://github.com/duolahypercho/codex-router/pull/264) · [#295](https://github.com/duolahypercho/codex-router/pull/295) · [#308](https://github.com/duolahypercho/codex-router/pull/308) · [#372](https://github.com/duolahypercho/codex-router/pull/372) · [#374](https://github.com/duolahypercho/codex-router/pull/374) · [#375](https://github.com/duolahypercho/codex-router/pull/375) · [#376](https://github.com/duolahypercho/codex-router/pull/376)），覆盖 Grok 参数强转、Responses SSE 流式保真、30s / 1 MiB 有界重试、Windows 最小 ACL 与计划任务托盘运维，并独立抽离 [antigravity-oauth-integration](https://github.com/Zzy-min/antigravity-oauth-integration)。  
  [案例与架构](https://qling.it.com/projects/codex-router/) · [全部 8 个已合并 PR](https://github.com/duolahypercho/codex-router/pulls?q=is%3Apr+author%3AZzy-min+is%3Amerged)

#### 线上生产与多端实践

| # | 项目 | 核心栈与工程结果 | 入口 |
| :--- | :--- | :--- | :--- |
| `04` | **轻·棋局 XiangqiArena** | `Java 11` · `Undertow` · `PostgreSQL` — 三棋实时对战与 AI 引擎池（Pikafish / Rapfi / KataGo），完成 BUG-001–010 审计收敛 | [线上](https://www.xiangqiarena.com/) · [案例](https://qling.it.com/projects/xiangqi-arena/) · [源码](https://github.com/Zzy-min/Chinese-chess) |
| `05` | **Qling 出海智察** | `React 19` · `Node.js` · `Electron` — 证据优先决策工作台，引用契约 0 幻觉（306 单测 0 失败 / 200 黄金评测 / 12/12 合同评测） | [案例](https://qling.it.com/projects/qling-crossborder-insight/) · [源码](https://github.com/Zzy-min/qling-crossborder-insight) |
| `06` | **StudyLoop** | `Flutter` · `Dart` · `SQLite` · `RevenueCat` — 离线优先学习伴侣，Shipaton Next Gen 参赛作品 | [演示](https://www.youtube.com/watch?v=wFz6Qis-V9M) · [案例](https://qling.it.com/projects/studyloop/) · [源码](https://github.com/Zzy-min/studyloop) |

延伸仓库：[qling-trade](https://github.com/Zzy-min/qling-trade)（TypeScript 本地优先 A 股/ETF 交易规划与确定性风控）· [scoop-qling](https://github.com/Zzy-min/scoop-qling)（Windows Scoop Bucket）· [personal-website](https://github.com/Zzy-min/personal-website)（Next.js 15 + Caddy 自托管站点 `qling.it.com`）

---

### 02 · 工程方向

- **AI Agent 运行时**：SQLite 状态机与 Checkpoint/Resume、MCP 工具白名单治理、失败上下文保留、容器化 SWE-bench 评测
- **后端与多模型网关**：Java（Undertow / PostgreSQL）、Python（FastAPI / SQLAlchemy / Redis）、Responses SSE 协议转换、OAuth 2.0 PKCE 与有界重试
- **跨端产品交付**：微信原生小程序、React 19 / Next.js 15、Electron Desktop、Flutter
- **验证与发布门禁**：Vitest / Playwright E2E / 黄金评测集回归、npm / WinGet / Scoop 四渠道标准化分发

<sub><i>注：部分项目开发中有 AI 辅助协作；我负责需求边界、架构设计、并发与安全策略、真机联调及最终验收。</i></sub>

---

### 03 · 贡献轨迹

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Zzy-min/Zzy-min/output/github-snake-dark.svg" />
    <img alt="github contribution snake" src="https://raw.githubusercontent.com/Zzy-min/Zzy-min/output/github-snake.svg" width="100%" />
  </picture>
</div>

---

### 04 · 联系

[qling.it.com](https://qling.it.com/) · [zzy19812007@gmail.com](mailto:zzy19812007@gmail.com) · [2293822701@qq.com](mailto:2293822701@qq.com) · [CSDN @Zzydzyg0618](https://blog.csdn.net/Zzydzyg0618)
