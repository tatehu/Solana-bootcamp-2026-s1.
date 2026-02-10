# Secure Token Vesting & Escrow DApp

> 基于 Solana 的去中心化 Token 锁仓与释放基础设施，支持 Cliff + 线性释放模型，提供 Anchor 与 Pinocchio 双合约实现。

## 💻 项目 Repo

https://github.com/davidweb3-ctrl/vesting-dapp

## 📌 项目简介

**Secure Token Vesting & Escrow DApp** 是一个构建在 Solana 主链上的 Token 锁仓与释放基础设施模块。通过链上 Program 托管 Token，按预设时间规则（Cliff + Linear）自动释放资产，解决当前 Solana 生态中 Token 分发安全性不足、标准缺失、工程重复的问题。

在 Solana 生态 TVL 达 $350 亿、年部署 Token 超 500 万个的市场背景下，98.7% 的 Pump.fun Token 呈现 Rug Pull 特征。本项目通过 **PDA 控制 Vault（无私钥）**、**参数创建后不可篡改**、**released_amount 单调递增** 等机制，从架构层面杜绝 Rug Pull 风险，让 Token 释放成为链上可验证、可审计的标准能力。

项目同时提供 **Anchor** 和 **Pinocchio（原生 Solana Program）** 两套实现，功能完全一致，用于交叉验证和 CU 性能对比。

## 🛠️ 技术栈

- 智能合约：Rust + Anchor Framework 0.32.1 + Pinocchio 0.10
- 前端：Next.js 16 + React 19 + TypeScript + Tailwind CSS
- 钱包适配：@solana/wallet-adapter（Phantom / Solflare）
- 链上交互：@solana/web3.js 1.x + @coral-xyz/anchor + @solana/spl-token
- 状态管理：TanStack React Query
- 测试：ts-mocha + Chai + solana-test-validator
- 工具链：Solana CLI 3.1.7, Anchor CLI 0.32.1, pnpm, Rust 1.92.0

## 🎬 Demo 演示

### 演示链接
- 🌐 在线 Demo：本地运行 `cd app && pnpm dev`，访问 http://localhost:3000，连接 Devnet 钱包即可体验
- 🔗 Devnet 合约：Anchor `BB1JtUxXtmDnb6L5qXUSfuvT18TggYuSLBzfmjoYFnb4` | Pinocchio `3XcZJ34qBmN2g9joSeVH2kBQkmh2ZVV3e6dRMb7TCq3h`（[Explorer](https://explorer.solana.com/address/BB1JtUxXtmDnb6L5qXUSfuvT18TggYuSLBzfmjoYFnb4?cluster=devnet)）

### 功能截图

![首页](https://github.com/user-attachments/assets/8aa45b1f-fcab-42cf-afb8-8c82983a9b26)
![创建锁仓计划](https://github.com/user-attachments/assets/bd29304f-3ddf-4d42-b441-1ee12a0a8d5e)
![创建成功](https://github.com/user-attachments/assets/29eaf60a-c085-43be-909f-15fc3d55bb71)
![Dashboard Admin 视图](https://github.com/user-attachments/assets/d6444419-7e08-4d35-90c8-9e86ae7cfbf0)
![Dashboard Beneficiary 视图](https://github.com/user-attachments/assets/0b736ede-47d9-4467-907e-662a6382b1c3)
![Claim 领取 Token](https://github.com/user-attachments/assets/ecd3a491-5d71-4e2d-9a01-21535b5d534c)
![Claim 成功](https://github.com/user-attachments/assets/670f941b-4a5f-4a10-83a7-78d52ac60205)

## 💡 核心功能

1. 创建锁仓计划 — Project Owner 为指定 Beneficiary 创建链上 Vesting，设定 Cliff 期与线性释放周期
2. 存入 Token（Escrow） — Admin 将 Token 存入 Program 控制的 Vault（PDA 为 owner，无私钥），实现单向托管
3. 自主领取 Token（Claim） — Beneficiary 在 Cliff 后按线性释放规则自主 Claim，无需项目方操作
4. 链上可审计 — 所有状态链上可查，Vault 余额 = total_amount - released_amount，任何人可独立验证
5. 双合约交叉验证 — Anchor + Pinocchio 双实现，相同 PDA、相同逻辑、相同数据格式，CU 对比可量化

## ✍️ 项目创作者：

1. 创作者昵称 david.xia
2. 创作者联系方式 prodavidweb3@gmail.com
3. 创作者 Solana USDC 钱包地址 EDFxPF6yAQNod3nFzwV7z1qwSjt42WDYzmdT6b6YHDh7
