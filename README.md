# SuperAgent v3 — OpenClaw Edition

> Production-grade AI agent brain with modular skill system, multi-LLM orchestration, and deep Web3 integration.

## Overview

SuperAgent is a **modular AI agent framework** designed to power autonomous agents with structured reasoning, memory persistence, and domain-specific skill routing. Built for real-world deployment on VPS and cloud infrastructure.

The framework orchestrates multiple LLM providers (OpenAI, Anthropic, Google Gemini, local models) through a unified routing layer, enabling agents to handle complex multi-step workflows — from content generation and deployment automation to on-chain operations.

## Architecture

```
┌─────────────────────────────────────────┐
│              AGENTS.md (Router)         │
│         Rules R1-R10 • Keyword Table    │
├─────────────────────────────────────────┤
│  IDENTITY.md  │  SOUL.md  │  TIME.md   │
│  Response     │  Behavior │  5-Layer   │
│  Speed Tiers  │  Rails    │  Time-Aware│
├─────────────────────────────────────────┤
│           Skill Modules (m0-m13)        │
│  ┌─────┬─────┬─────┬─────┬──────────┐  │
│  │ m0  │ m1  │ m4  │ m7  │ hermes   │  │
│  │Refl.│Biz  │Tele │Multi│Deep Web3 │  │
│  │Loop │Ops  │Bots │LLM  │DeFi/NFT  │  │
│  └─────┴─────┴─────┴─────┴──────────┘  │
├─────────────────────────────────────────┤
│    MEMORY.md • HEARTBEAT.md • TOOLS.md  │
│    Session continuity & token budget    │
└─────────────────────────────────────────┘
```

## Key Features

### Modular Skill System
- **17 skill modules** loaded on-demand to minimize token consumption
- Skills cover: monetization, VPS/infra, content, Telegram bots, data handling, payments, multi-LLM, documents, frontend, Web3, security, batch ops, NFT minting
- Always-on budget: ~3.5k tokens; heavy load: ~8-12k max

### Multi-LLM Orchestration (m7)
- Unified API layer across OpenAI, Anthropic Claude, Google Gemini, and self-hosted models
- Automatic fallback chains with streaming support
- Provider-aware token counting and cost optimization

### Deep Web3 Integration (Hermes)
- Multi-chain wallet management (EVM, Solana, TON, Aptos)
- DEX aggregation via 1inch and Jupiter
- NFT marketplace integration (OpenSea Seaport, Blur, Magic Eden)
- Cross-chain bridging via LI.FI
- DeFi protocols (Aave, Lido, GMX)
- Smart money tracking (Nansen, Arkham)

### 5-Layer Time Awareness
1. System injection (host-side)
2. Tool call fallback
3. Cache layer
4. LLM inference
5. Uncertainty disclosure

### Security & Audit (m11)
- Automated skill safety scanning
- Secret detection and rotation
- Permission boundary enforcement

## Quick Start

```bash
# 1. Clone to workspace
git clone https://github.com/YOUR_USERNAME/superagent-openclaw.git
cd superagent-openclaw

# 2. Configure operator profile
cp USER.md.example USER.md
nano USER.md  # Fill in your details

# 3. Point your agent runtime at the config
# Update your agent's system_prompt_path to AGENTS.md

# 4. Install Python dependencies (for Hermes skills)
pip install web3 eth-account solders solana httpx tonsdk aptos-sdk

# 5. Start the agent
pm2 start your-agent-wrapper.js
```

## Skill Reference

| Skill | Domain | Token Cost |
|-------|--------|------------|
| m0 | Skill registry & reflection | ~500 |
| m1 | Monetization & business ops | ~500 |
| m2 | VPS, infra, deployment | ~1k |
| m3 | Content & copywriting | ~800 |
| m4 | Telegram bots | ~1.2k |
| m5 | Data handling & snapshots | ~700 |
| m6 | Integrations & payments | ~1k |
| m7 | Multi-LLM orchestration | ~2k |
| m8 | Document generation | ~800 |
| m9 | Frontend & Web3 UI | ~1.2k |
| m10 | Web3 ops & mass farming | ~1.5k |
| m11 | Security audit | ~900 |
| m12 | Batch operations | ~800 |
| m13 | Universal NFT minter | ~2k |
| hermes | Deep crypto layer | ~2-4k |

## Token Budget

- **Always-on**: ~3.5k (router + identity + soul)
- **Light load** (1 skill): +0.5-1.5k
- **Heavy load** (2-3 skills): +3-5k
- **Hard ceiling**: 12k context on system prompts

## Use Cases

- **AI-powered trading bots** with multi-chain execution
- **Autonomous content agents** for social media and marketing
- **DevOps automation** with VPS deployment and monitoring
- **NFT minting agents** with auto-gas optimization
- **Multi-LLM chatbots** with intelligent provider routing

## Tech Stack

- **Runtime**: Node.js / Python
- **LLM Providers**: OpenAI, Anthropic, Google Gemini
- **Blockchain**: ethers.js, web3.py, solders, tonsdk, aptos-sdk
- **Infrastructure**: PM2, Docker, systemd

## License

MIT

## Contributing

See [CONTRIBUTORS.md](CONTRIBUTORS.md) for credits and contribution guidelines.
