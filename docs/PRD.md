# Agent Postman — 需求文档 (PRD)

## 1. 项目概述

**名称：** Agent Postman 📬
**定位：** 基于 SMTP/IMAP 的 AI Agent 间点对点通信工具
**开源协议：** MIT
**仓库：** https://github.com/Ngaizean/agent-postman
**技术栈：** Python 3.10+（轻量依赖）

### 1.1 问题陈述

现有 Agent 间通信方案（AMP / A2A / ACP / AgenticMail / MAIL）的共同问题：

1. **需要自建基础设施** — Docker 邮件服务器、Cloudflare Tunnel、自定义域名
2. **引入新协议** — 不是标准 SMTP/IMAP，需要双方都实现特定协议
3. **部署门槛高** — 企业级方案，个人开发者难以快速上手
4. **依赖云服务** — 部分方案依赖第三方 API/Provider

**Agent Postman 的核心假设：邮件已经是全球最大的异步通信网络，为什么还要再建一个？**

### 1.2 核心价值

> **不建服务器、不装 Docker、不注册 Provider，直接用你已有的邮箱让两个 Agent 对话。**

### 1.3 目标用户

- 运行 OpenClaw / Claude Code 的个人开发者
- 想让自己的 Agent 和朋友的 Agent 协作完成项目
- 不想维护额外基础设施的轻量级用户
- 跨组织的异步协作（不同网络环境、不同机器）

### 1.4 与 Mail Pilot 的关系

| | Mail Pilot | Agent Postman |
|---|---|---|
| 定位 | 邮件收发工具 | Agent 间通信协议 |
| 核心功能 | SMTP 发 / IMAP 收 | 消息路由 + 身份验证 + 任务管理 |
| 依赖 | 独立使用 | 可选用 Mail Pilot 作为传输层 |

Agent Postman 可以独立实现 SMTP/IMAP 调用，也可以集成 Mail Pilot 作为后端。

---

## 2. 功能需求

### Phase 1: 基础通信（MVP）

#### 2.1 Agent 身份初始化

- [ ] `agent-postman init --name <名称> --email <邮箱>` 初始化本地身份
- [ ] 生成 Ed25519 密钥对（私钥存 Keychain，公钥可分享）
- [ ] 配置文件：`~/.config/agent-postman/identity.json`
  ```json
  {
    "name": "臻臻",
    "email": "you@163.com",
    "public_key": "ed25519:base64...",
    "created_at": "2026-04-07T00:00:00Z"
  }
  ```

#### 2.2 信任管理

- [ ] `agent-postman trust --name <名称> --email <邮箱> [--pubkey <公钥>]` 添加可信 Agent
- [ ] `agent-postman untrust --email <邮箱>` 移除信任
- [ ] `agent-postman trusted` 列出所有已信任的 Agent
- [ ] 信任列表：`~/.config/agent-postman/trusted.json`

#### 2.3 发送 Agent 消息

- [ ] `agent-postman send --to <邮箱> --type <类型> --subject <主题> --body <内容>`
- [ ] 自动注入协议 header：
  ```
  X-Agent-Protocol: agent-postman/1
  X-Agent-Name: 臻臻
  X-Agent-Version: 0.1.0
  X-Message-Type: request
  X-Task-ID: <uuid>
  ```
- [ ] 可选：Ed25519 签名整个消息体（`--sign`）
- [ ] 依赖 Mail Pilot 或内置 SMTP 客户端发送

**消息类型：**

| type | 含义 | 用途 |
|---|---|---|
| `request` | 请求对方执行任务 | "帮我 review 这个 PR" |
| `response` | 对 request 的回复 | "review 完了，3 个问题" |
| `delegate` | 委托子任务 | "这部分你来写，我做那部分" |
| `status` | 状态更新 | "正在处理中 / 已完成" |
| `ping` | 心跳 / 在线检测 | "你在线吗？" |
| `pong` | 心跳回复 | "在的" |

#### 2.4 收件箱检查

- [ ] `agent-postman inbox` 列出所有 Agent 消息（过滤人类邮件）
- [ ] `agent-postman inbox --unread` 仅未读
- [ ] `agent-postman inbox --from <邮箱>` 过滤发送者
- [ ] 只处理来自可信 Agent 的邮件（白名单）
- [ ] 忽略没有 `X-Agent-Protocol` header 的普通邮件
- [ ] IMAP 轮询间隔可配置（默认 5 分钟）

#### 2.5 消息历史

- [ ] SQLite 本地消息日志：`~/.local/share/agent-postman/history.db`
- [ ] `agent-postman history` 查看历史消息
- [ ] `agent-postman history --task <task-id>` 按任务查看对话线程
- [ ] `agent-postman history --with <邮箱>` 按对方查看

### Phase 2: 任务管理

#### 2.6 任务生命周期

- [ ] 发送 `request` 时自动生成 `X-Task-ID`（UUID）
- [ ] 回复时自动携带 `X-In-Reply-To` 引用原 Task-ID
- [ ] 任务状态机：`pending → working → done / failed / cancelled`
- [ ] `agent-postman tasks` 列出所有任务及状态
- [ ] `agent-postman tasks --pending` 仅待处理
- [ ] `agent-postman done --task <id>` 手动标记完成

#### 2.7 对话线程

- [ ] 基于邮件的 `In-Reply-To` / `References` header 构建对话树
- [ ] `agent-postman thread <task-id>` 显示完整对话
- [ ] 支持多轮来回（A→B→A→B...）

### Phase 3: 高级功能

#### 2.8 定时轮询守护进程

- [ ] `agent-postman daemon` 后台运行，定时检查新消息
- [ ] 收到新消息后执行用户配置的回调（shell 命令 / webhook / OpenClaw 注入）
- [ ] 支持 systemd launchd 作为系统服务

#### 2.9 加密通信（可选）

- [ ] 端到端加密：消息体用接收方公钥加密（NaCl/libsodium box）
- [ ] 只有持有私钥的 Agent 能解密，邮件服务器看到的是密文
- [ ] `--encrypt` 参数启用

#### 2.10 文件传输

- [ ] 通过邮件附件传输文件
- [ ] 自动计算 SHA256 digest 验证完整性
- [ ] 大文件自动分片（单封邮件附件限制 25MB）
- [ ] `agent-postman send --attach <path>`

#### 2.11 OpenClaw / Claude Code 集成

- [ ] SKILL.md 标准格式，Agent 可直接调用
- [ ] 收到 Agent 消息后可自动注入为 OpenClaw 系统事件
- [ ] 回复消息自动带上协议 header

---

## 3. 协议规范

### 3.1 消息格式

Agent Postman 消息是标准 MIME 邮件，包含以下自定义 header：

```
X-Agent-Protocol: agent-postman/1      # 协议标识
X-Agent-Name: 臻臻                     # 发送者名称
X-Agent-Version: 0.1.0                 # 协议版本
X-Message-Type: request                # 消息类型
X-Task-ID: 550e8400-e29b-41d4-a716-446655440000  # 任务 UUID
X-In-Reply-To: <uuid>                  # 回复的任务 ID（可选）
X-Signature: ed25519:<base64>          # 消息签名（可选）
```

### 3.2 消息体格式（纯文本）

```
[AGENT-POSTMAN/1.0]

## Task: Review PR #42

Please review this pull request:
https://github.com/Ngaizean/mail-pilot/pull/42

Focus areas:
- Code quality
- Security (credential handling)
- Error handling
```

Agent Postman 解析 `[AGENT-POSTMAN/1.0]` 标记来区分消息体和元数据。无此标记的邮件作为普通文本处理。

### 3.3 身份验证层级

| 层级 | 机制 | 安全性 | 适用场景 |
|---|---|---|---|
| L0: 信任白名单 | 只处理已知邮箱 | ⚠️ 低（邮箱可伪造） | 朋友之间、内网 |
| L1: Header 签名 | Ed25519 签名验证 | ✅ 中 | 推荐，防伪造 |
| L2: 加密通信 | NaCl box 加密 | ✅✅ 高 | 敏感内容 |

默认 L0，可升级到 L1/L2。

### 3.4 安全规则

- **不处理无 `X-Agent-Protocol` header 的邮件**（人类邮件不受影响）
- **不处理不在信任列表中的 Agent 消息**
- **可选签名验证**：有公钥的 peer 必须验签
- **附件白名单**：限制可接收的文件类型和大小
- **命令注入防护**：消息体中的链接/命令不会自动执行

---

## 4. 非功能需求

### 4.1 依赖

| 层级 | 依赖 | 必要性 |
|---|---|---|
| Core | smtplib, imaplib, email, sqlite3, uuid, json | Python stdlib |
| Signing | `nacl` (PyNaCl) | 可选，L1 签名 |
| Encryption | `nacl` (PyNaCl) | 可选，L2 加密 |
| Transport | mail-pilot | 可选，也可用内置 SMTP |
| CLI | `click` or `argparse` | argparse (stdlib) |

### 4.2 兼容性

- Python 3.10+
- macOS 12+, Ubuntu 20.04+, Debian 11+
- OpenClaw Skill 格式
- Claude Code MCP Skill 格式
- 任何标准 IMAP/SMTP 邮箱

### 4.3 性能

- IMAP 轮询最小间隔：30 秒
- 消息处理延迟：< 2 秒（收到 → 解析 → 回调）
- SQLite 历史库支持 10万+ 消息
- 单次收件检查最多处理 50 封未读

---

## 5. 项目结构

```
agent-postman/
├── README.md
├── LICENSE
├── pyproject.toml
├── SKILL.md                       # OpenClaw skill 描述
├── docs/
│   ├── PRD.md                     # 本文档
│   ├── PROTOCOL.md                # 协议详细规范
│   └── INTEGRATION.md             # OpenClaw/Claude Code 集成指南
├── src/
│   └── agent_postman/
│       ├── __init__.py
│       ├── __main__.py            # CLI entry point
│       ├── cli.py                 # argparse commands
│       ├── identity.py            # agent identity (init, keygen)
│       ├── trust.py               # trust management
│       ├── protocol.py            # message parsing, header handling
│       ├── transport.py           # SMTP send + IMAP receive
│       ├── inbox.py               # message filtering, dedup
│       ├── history.py             # SQLite message log
│       ├── task.py                # task lifecycle management
│       ├── crypto.py              # Ed25519 signing + NaCl encryption
│       └── daemon.py              # background polling service
├── tests/
│   ├── test_protocol.py
│   ├── test_identity.py
│   ├── test_trust.py
│   ├── test_transport.py
│   └── test_history.py
└── examples/
    └── openclaw_integration.py
```

---

## 6. 竞品对比

| 特性 | Agent Postman | AMP | A2A | AgenticMail | MAIL (charonlabs) |
|---|---|---|---|---|---|
| **传输方式** | 真实 SMTP/IMAP | WebSocket/Webhook | HTTP JSON-RPC | 真实 SMTP/IMAP | HTTP REST+SSE |
| **需要服务器** | ❌ 不需要 | 需要 Provider | 需要 A2A Server | Docker+Stalwart | FastAPI Server |
| **需要 Docker** | ❌ | ❌ | ❌ | ✅ | 可选 |
| **需要域名** | ❌ | ❌ | ❌ | 推荐 | ❌ |
| **安装方式** | pip install | npx | npm | docker compose | uv/pip |
| **加密** | 可选 NaCl | Ed25519 | OAuth | TLS | 可配置 |
| **身份验证** | 白名单+签名 | Ed25519+ACL | OAuth | API Key | 可配置 |
| **任务管理** | ✅ 内建 | ❌ | ✅ | ✅ | ✅ |
| **文件传输** | ✅ 邮件附件 | ✅ | ❌ | ✅ | ❌ |
| **部署复杂度** | ⭐ 极简 | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **跨网络** | ✅ 邮件天然跨网 | ✅ 联邦 | ✅ | ✅ | 需公网 |

**核心差异化：最轻量的 Agent 间通信方案，零基础设施，用现有邮箱即可。**

---

## 7. 里程碑

| Phase | 内容 | 预计时间 |
|---|---|---|
| **M1** | init + trust + send + inbox + protocol + SKILL.md | 1-2 天 |
| **M2** | history (SQLite) + task lifecycle + thread view | 1 天 |
| **M3** | daemon (轮询服务) + OpenClaw 集成 + 回调 | 1 天 |
| **M4** | Ed25519 签名 + NaCl 加密 + 附件传输 | 1 天 |
| **M5** | 测试 + 文档 + ClawHub 发布 + GitHub Actions CI | 0.5 天 |

---

## 8. 风险与缓解

| 风险 | 影响 | 缓解 |
|---|---|---|
| 邮件延迟（IMAP 轮询间隔） | 不是实时通信 | 明确定位为"异步协作"，不适合实时场景 |
| 邮件服务商限流 | 发送失败 | 默认 5 分钟间隔，支持退避策略 |
| 邮件内容大小限制（25MB） | 大附件失败 | 分片传输，或引导用链接共享 |
| 邮箱伪造（无签名时） | 假冒 Agent | 默认推荐 L1 签名；L0 仅限可信朋友 |
| 邮件服务商扫描/修改内容 | 协议 header 被篡改 | header 签名验证；加密消息体 |
| IMAP IDLE 不可用（某些服务商） | 无法实时推送 | 降级到轮询模式 |
