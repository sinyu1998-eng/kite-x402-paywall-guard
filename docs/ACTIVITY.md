# 项目活跃度与可核验记录 / Activity Snapshot

维护者更新于 2026-12-15（GMT+8）。本文件供 KiteAI 开发者计划 / OpenBuild 开源活动审批时核验，
所列链接均可公开打开；**未做任何贡献量造假**（无空提交、无虚假 star/fork/PR）。

## 仓库事实

- 仓库：`https://github.com/sinyu1998-eng/kite-x402-paywall-guard`（public，MIT）
- 创建：2026-11-18；首次公开发布：2026-11-19（KiteAI 第二期 · 任务二 · 原创生态项目）
- 最近一次功能提交：2026-11-24 `fb62ee7` feat(demo): 补齐可运行的演示后端与 CI (#1)，CHANGELOG 记为 0.2.0（2026-11-25）
- 社区协作：1 个 Pull Request（#1）、1 个 Issue，均已合并/处理
- 测试：22 个单元 / 边界 / 演示测试（17 + 5）；CI 工作流随 #1 合入（Node 20 / 22 双版本）
- 本次维护：CHANGELOG v0.2.1、README 维护状态、`package.json` 版本对齐、本文件；均为文档与元数据更新，不改运行时行为
- 演示链路：`demo/`（零依赖交互演示，`npm run demo`）、`test/demo.test.js`、`docs/DEMO.md`，CI 执行 `selfcheck` + `npm test`

## 可核验内容

- `src/networks.js`：Kite 主网 `eip155:2366` / 测试网 `eip155:2368` 的 CAIP-2 注册与 BigInt 金额换算
- `src/verify.js`：x402 v2 / exact scheme / EIP-3009 授权结构与时间窗的本地策略校验
- `src/facilitator.js`：`/v2/verify`、`/v2/settle` 调用（可注入 fetch）
- `src/guard.js`、`src/cli.js`、`src/server.js`：守卫编排、CLI 与 HTTP 服务
- `test/`：22 项单元、边界与演示测试；`docs/ARCHITECTURE.md`、`docs/API.md`、`docs/TESTING.md`

## 边界说明

- 默认走 Kite 测试网，仓库不含任何钱包私钥。
- 签名真实性由 x402 facilitator 验证，本地只做结构与策略校验。
- 单元测试使用伪造 fetch，不产生链上交易。
- 未承诺任何转化率、成交额或发行量；本项目为独立社区生态项目。

## 同系列仓库

- `https://github.com/sinyu1998-eng/kite-x402-hono` — Bun/Hono 版 x402 付费 API 包装（上游 BrKDDD/kite-x402-hono 的社区贡献镜像）

> 版本笔误说明：首个维护提交信息中的「v0.1.1」为笔误，已由后续提交修正为 **0.2.1** 并与 `package.json`、`CHANGELOG.md`、README 对齐。仓库未做任何贡献量造假（无空提交、无虚假 star/fork/PR）。
