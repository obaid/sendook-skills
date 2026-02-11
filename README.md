# Sendook Agent Skills

Claude Code agent skills for the [Sendook](https://sendook.com) email API — open-source email infrastructure for AI agents.

## Skills

### `sendook/`

Full-featured skill covering all Sendook API capabilities: inbox management, sending/receiving emails, threads, custom domains, webhooks, and API key management.

### `sendook-openclaw/`

Restricted skill that can only read and send emails from an existing inbox. No admin operations (inbox creation/deletion, domain management, webhooks, API keys).

## Structure

```
sendook-skill/
├── README.md
├── sendook/
│   ├── SKILL.md                    # Full skill
│   └── references/
│       └── webhooks.md             # Webhook event payloads
└── sendook-openclaw/
    └── SKILL.md                    # Restricted skill
```

## Installation

### OpenClaw (via ClawHub)

```bash
clawhub install sendook-openclaw
```

### Claude Code (from source)

```bash
git clone https://github.com/obaid/sendook-skills.git
claude skill add --path ./sendook-skills/sendook           # Full skill
claude skill add --path ./sendook-skills/sendook-openclaw   # Restricted skill
```

## Links

- [Sendook GitHub](https://github.com/getrupt/sendook)
- [Sendook Website](https://sendook.com)
- [@sendook/node on npm](https://www.npmjs.com/package/@sendook/node)
