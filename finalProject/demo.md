# 项目名称

> **Inbox as Capital（一个可组合的 Anti-Spam Inbox Primitive）**

## 💻 项目 Repo

[https://github.com/tianzeshi-study/inbox-capita](https://github.com/tianzeshi-study/inbox-capita)



## 📌 项目简介

**Inbox as Capital** 是一个 **Solana 原生的协议级基础设施组件（Primitive）**，用于解决 Web3 中长期存在的“状态写入与注意力滥用（Spam）”问题。
在原有模型下，任何人都可以低成本甚至零成本向他人或合约写入状态，却缺乏对“写入权”和“注意力”的定价机制。

本项目通过 **显式的 SOL 押金机制**，将“向某个主体写入状态”的行为资本化：
写入者必须承担经济成本，而接收方（Inbox Authority）对是否接受写入拥有完全裁决权。
该系统不止是聊天工具或社交产品，而且是一个 **可裁决、可组合、可审计** 的协议级构件，可被任意程序、DAO 或前端复用。

## 🛠️ 技术栈

* 智能合约：Rust + anchor
* 链上交互：CPI（Cross-Program Invocation）
* 前端 Demo：Web 前端 type script + react （可无服务器部署至 Cloudflare Pages）
* 网络环境：Solana Devnet
* 工具：Solana CLI

## 🎬 Demo 演示

### 演示链接

* 🌐 在线 Demo（Devnet）：[https://inbox.aiursoft.tech/](https://inbox.aiursoft.tech/)

### 功能截图

![Inbox Demo](./images/screenshot1.png)
![Message Flow](./images/screenshot2.png)

## 💡 核心功能

1. 创建 Inbox 并配置最小写入押金规则
2. 任意主体（个人 / DAO / 程序）提交 Message 并质押 SOL
3. Inbox Authority 对 Message 进行 Accept / Reject 裁决
4. 押金按裁决结果自动返还或销毁，链上可审计
5. 支持程序间调用（CPI），作为跨应用共享的基础能力

## ✍️ 项目创作者

1. 创作者昵称：tianzeshi-study(@EncryptDecoder)
2. 联系方式：gsiueojxrisnmod@gmail.com
3. Solana USDC 钱包地址：7bgdyWNx7vkdneDdDPn83X4LE32mM1FM79y5EqEphJX7  (暂无余额)

