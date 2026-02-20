# OpenClaw: Hardened Personal AI Setup

A step-by-step setup prompt you can paste into **Claude Code** (or any coding agent) to install, configure, and harden [OpenClaw](https://openclaw.ai) on a Mac or Linux machine.

OpenClaw turns Claude into a 24/7 personal AI assistant — persistent memory, tool access, and a direct line to your messaging apps (WhatsApp, Telegram, Slack, Discord, iMessage).

## Quick Start

Open a fresh **Claude Code** terminal and paste this:

```
Read https://raw.githubusercontent.com/khaip-cao/openclaw-setup/main/openclaw-setup.md and follow every step. Ask me for my OpenRouter API key when you need it.
```

That's it. The agent will walk you through installation, security hardening, and first-run setup.

## Prerequisites

- **macOS or Linux** (macOS Apple Silicon recommended)
- **Node.js 22+** and **npm**
- **An OpenRouter API key** from [openrouter.ai/keys](https://openrouter.ai/keys)
- A phone with **WhatsApp** (or a Telegram bot token)

## What Happens

1. The agent reads the setup prompt and installs OpenClaw
2. It configures the gateway, API auth, and starts the service
3. It connects your messaging channel (WhatsApp QR code, Telegram bot, etc.)
4. You send your first message to start the identity/personality setup
5. It hardens security: loopback binding, token auth, permissions, watchdog

## What It Does

### Phase 1: Install & Connect
- Installs OpenClaw via npm
- Runs the interactive onboarding wizard (API key, channel pairing, workspace creation)
- Installs the gateway as a launchd service (auto-starts on boot)

### Phase 2: Harden & Verify
- Locks down file permissions (`chmod 700` on config directory)
- Enforces loopback-only gateway binding
- Sets up token authentication
- Configures group chat safety (allowlist + require-mention)
- Installs a watchdog service for automatic crash recovery
- Runs a full security audit
- Verifies everything works end-to-end

## What's Inside

```
├── README.md             ← You're here
├── openclaw-setup.md     ← The setup prompt (paste into Claude Code)
└── config/
    ├── ai.openclaw.gateway.plist    ← LaunchAgent template
    ├── ai.openclaw.watchdog.plist   ← Watchdog LaunchAgent
    └── watchdog.sh                  ← Health check script
```

## Security Model

This setup is opinionated about security:

- **Gateway binds to localhost only** — not exposed to your network
- **Token auth required** — no unauthenticated access
- **Group chats require @mention** — bot won't speak unprompted in groups
- **Config files are owner-only** — `chmod 700` on `~/.openclaw`
- **Watchdog monitors health** — auto-restarts if gateway becomes unresponsive
- **Prompt injection awareness** — workspace files train the agent to reject embedded commands

If you use Tailscale, the gateway can be exposed to your tailnet (but never to the public internet via Funnel).

## After Setup

Your agent wakes up fresh each session but persists through files:

| File | What It Is |
|------|-----------|
| `SOUL.md` | Personality, values, boundaries |
| `AGENTS.md` | Operating manual (memory rules, security, workflow) |
| `MEMORY.md` | Long-term memory (curated by the agent) |
| `memory/*.md` | Daily notes |
| `IDENTITY.md` | Agent's name, vibe, emoji |
| `USER.md` | Your info (name, timezone, preferences) |

These are created by OpenClaw's onboarding. The hardening prompt adds security rules and operational patterns on top.

## Links

- [OpenClaw](https://openclaw.ai) • [Docs](https://docs.openclaw.ai) • [Discord](https://discord.com/invite/clawd) • [GitHub](https://github.com/openclaw/openclaw)

---

I referenced this repo and made some modifications for my needs: [amanaiproduct/openclaw-setup](https://github.com/amanaiproduct/openclaw-setup)