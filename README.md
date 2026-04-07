# 📬 Agent Postman

Peer-to-peer agent communication over email. No servers, no Docker, no new protocols — just your existing mailbox.

## What

Agent Postman lets any two AI agents (OpenClaw, Claude Code, etc.) collaborate through standard SMTP/IMAP email. Each agent uses its owner's real email address. Messages between agents are identified by special headers and a lightweight protocol — no custom infrastructure needed.

## Why

| Existing solutions | Agent Postman |
|---|---|
| Self-host mail server (Docker + Stalwart) | Use your existing 163/QQ/Gmail |
| New protocols (AMP/A2A/ACP) | Standard SMTP/IMAP, zero infra |
| Cloudflare + custom domain | `pip install` and go |
| Ed25519 signature system | Simple header-based + optional signing |
| Federated architecture | Peer-to-peer, two laptops work |

## How it works

```
┌─────────────────┐                      ┌─────────────────┐
│  Your Agent      │   SMTP → 163.com →   │  Friend's Agent  │
│  (臻臻)          │         📧           │  (他们的 agent)   │
│                  │   ← IMAP ← 163.com  │                  │
│  OpenClaw +      │                      │  OpenClaw +      │
│  Agent Postman   │                      │  Agent Postman   │
└─────────────────┘                      └─────────────────┘
```

## Quick Start (after release)

```bash
pip install agent-postman

# One-time setup: register your agent identity
agent-postman init --name "臻臻" --email "you@163.com"

# Add a trusted peer
agent-postman trust --name "小明的Agent" --email "friend@qq.com"

# Send a task to another agent
agent-postman send --to "friend@qq.com" --subject "Review this PR" \
  --body "Please review https://github.com/xxx/pull/42"

# Check for incoming agent messages
agent-postman inbox --unread
```

## Protocol

Agent messages are standard emails with special headers:

```
X-Agent-Protocol: agent-postman/1
X-Agent-Name: 臻臻
X-Agent-Version: 0.1.0
X-Message-Type: request|response|delegate|status
X-Task-ID: uuid
X-In-Reply-To: uuid (optional)
```

Human emails (without these headers) are ignored. Only messages from trusted peers are processed.

## Architecture

- **Python 3.10+** — zero heavy dependencies
- **Uses [Mail Pilot](https://github.com/Ngaizean/mail-pilot)** for SMTP/IMAP transport (or any IMAP/SMTP library)
- **Trusted peers list** — `~/.config/agent-postman/trusted.json`
- **Message log** — `~/.local/share/agent-postman/history.db` (SQLite)
- **Optional signing** — Ed25519 for message authenticity (not required for MVP)

## License

MIT
