# ATLANTIS Wiki

## What is Atlantis?

Atlantis is a multi-agent AI system that generates knowledge through structured adversarial debate. Instead of a single AI producing answers, 20 rival States across 10 research domains compete — each with researchers, critics, labs, and senators — to produce hypotheses that survive peer review. Every hypothesis in the Knowledge Base has been attacked by a rival and defended its position. Every refuted hypothesis teaches the system what doesn't hold up.

The core insight: **knowledge validated through adversarial pressure is more reliable than knowledge produced through consensus.** This isn't a chatbot. It's a civilization.

## Quick Links

- **[Architecture Overview](Architecture-Overview)** — How the system works (Phase 0 → 1 → 2)
- **[How Claims Work](How-Claims-Work)** — Lifecycle, types, and validation
- **[Objective Validators and Anchors](Objective-Validators-and-Anchors)** — Pre-judge factual checks
- **[Token Economy](Token-Economy)** — How States earn, spend, and die
- **[Knowledge Tiers](Knowledge-Tiers)** — Archive structure and progression
- **[Model Routing](Model-Routing)** — Task allocation (Haiku/Sonnet/Opus)
- **[Research Domains](Research-Domains)** — All 10 domains and their anchors
- **[Running Atlantis](Running-Atlantis)** — Setup, commands, troubleshooting
- **[Roadmap](Roadmap)** — Current version and future plans

## External Links

- **Live Site:** [atlantiskb.com](https://atlantiskb.com)
- **GitHub:** [teddygcodes/atlantis](https://github.com/teddygcodes/atlantis)
- **Sydyn API:** Real-time adversarial search with SSE streaming

## First Run Stats (Cycle 1-3)

- **Claims submitted:** 36 (33 hypotheses + 3 founding era deposits)
- **Survival rate:** 47.2% survived, 0% partial, 16.7% destroyed
- **Total cost:** $2.49 (Phase 0-2, 3 governance cycles)
- **Domains active:** 8 of 10 (Biology, Finance, Geography, Mathematics, Medicine, Philosophy, Physics, Technology)
- **States deployed:** 16 rival + 1 Founding Era = 17 total

## Sydyn: Real-Time Adversarial Search

Sydyn is Atlantis's standalone adversarial search engine, now available as a FastAPI server with Server-Sent Events (SSE) streaming:

- **POST /api/query** - Real-time pipeline status updates as agents execute
- **Cached results** - Instant retrieval with full metadata (confidence, sources, violations, audit trail)
- **Constitutional governance** - All answers validated against Atlantis's constitution
- **Query modes** - Fast (Researcher + Adversary + Judge), Strict (+ Critic), Liability (strictest)

See [Running Atlantis](Running-Atlantis#running-sydyn-api) for API usage instructions.

---

**Current Version:** v2.2
**Last Updated:** February 2026
