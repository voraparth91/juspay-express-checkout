# Juspay Express Checkout — Claude Code / Codex Skill

An agent skill for integrating [Juspay Express Checkout (EC API)](https://juspay.io/in/docs/ec-api) into any application. Compatible with **Claude Code**, **OpenAI Codex CLI**, **OpenCode**, and any tool supporting the SKILL.md standard.

## What This Skill Does

When activated, this skill gives your AI coding assistant deep knowledge of Juspay's payment integration flow:

- **Step 1** — Customer creation and lookup
- **Step 2** — Payment methods discovery (cards, UPI, netbanking, wallets, BNPL)
- **Step 3** — Order creation with metadata, UDFs, and payment links
- **Step 4** — Transaction initiation for all payment types
- **Step 5** — Payment response handling via Order Status API + Webhooks
- **Refunds** — Full and partial refund processing
- **Security** — HMAC signature verification, webhook authentication, JWT payloads

Includes ready-to-use code examples in **Node.js** and **Python**.

## Installation

### Claude Code (Personal)

```bash
# Copy the skill to your personal skills directory
cp -r juspay-express-checkout ~/.claude/skills/
```

### Claude Code (Project)

```bash
# Copy to your project's skills directory
cp -r juspay-express-checkout .claude/skills/
```

### OpenAI Codex CLI

```bash
cp -r juspay-express-checkout ~/.codex/skills/
```

### Via Plugin Marketplace (if published)

```
/plugin marketplace add <your-github-username>/juspay-express-checkout
```

## Usage

Once installed, just ask naturally:

- *"Set up Juspay payment integration for my Express app"*
- *"Create the order creation endpoint for Juspay"*
- *"Add webhook handling for Juspay payments"*
- *"How do I process refunds with Juspay?"*
- *"Add UPI payment support using Juspay EC API"*

The skill activates automatically when Claude detects relevant context.

## Prerequisites

You'll need from your Juspay dashboard:

| Credential   | Description                       |
|--------------|-----------------------------------|
| Merchant ID  | Your identifier in Juspay systems |
| API Key      | For server-to-server auth         |

Get these from: **Juspay Dashboard → EC Operations → Settings → Security**

## File Structure

```
juspay-express-checkout/
├── SKILL.md            # Main skill instructions (required)
├── marketplace.json    # Plugin marketplace metadata
└── README.md           # This file
```

## References

- [Juspay EC API Documentation](https://juspay.io/in/docs/ec-api)
- [Juspay API Reference](https://docs.juspay.in/api-reference)
- [Juspay LLMs.txt](https://juspay.io/in/docs/llms.txt)

## License

MIT
