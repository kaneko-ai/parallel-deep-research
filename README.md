# Parallel Deep Research (`SKILL.md` — 10-Agent Swarm)

**Independent-context 10-agent parallel research skill (9 domain specialists + 1 Red-Team critic) for decision-grade investigation.**

Inspired by [@ryu15's 10-agent Gemini 4 Neon swarm post](https://www.google.com/search?q=https%3A%2F%2Fx.com%2F_ryu15_%2Fstatus%2F2128725141391876231) — rebuilt and generalized as an open [Agent Skills Specification](https://www.google.com/search?q=https%3A%2F%2Fagentskills.io%2Fspecification)-compliant `SKILL.md` so anyone can reproduce 10-agent parallel research for market analysis, technical due diligence, and strategic decision-making. Thank you to `@_ryu15_` for sharing the original idea!

---

## Before vs. After (Single-Context Chat vs. 10-Agent Swarm)

| Dimension | Single-Context Deep Dive | Parallel Deep Research (10-Agent Swarm) |
| :--- | :--- | :--- |
| **Context Window** | Shared single window — suffers from Context Rot ([13.9%–85% drop even with perfect retrieval](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2510.05381)) | 10 isolated windows — each agent starts clean on one narrow MECE domain |
| **Confirmation Bias** | Early claims anchor later turns ([58.19% sycophancy rate](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2502.08177), [67%–87% snowballing](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2305.13534)) | Blind parallel execution + dedicated **Track 10 Red-Team** forced to attack the hypothesis |
| **Citation Verification** | Single pass; commercial Deep Research still shows [3%–13% hallucinated URLs](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fhtml%2F2604.03173v1) | Mandatory primary-source URL per claim + cross-track contradiction audit |
| **Best Use Case** | Quick lookups & linear coding | High-stakes decisions, competitive teardowns, policy/risk audits, architecture design |

---

## Architecture (2 Clusters × 5 Agents + Cross-Check Synthesis)

```mermaid
flowchart TD
    Q[User Research Question] --> O[Orchestrator: MECE 10-Track Split]
    O --> A1[Track 1: Market & Pricing]
    O --> A2[Track 2: Competitor & Benchmarks]
    O --> A3[Track 3: Technical Architecture]
    O --> A4[Track 4: Policy & Risk Audit]
    O --> A5[Track 5: Commercial Alternatives]
    O --> B1[Track 6: Primary Papers & Data]
    O --> B2[Track 7: Structural Limits]
    O --> B3[Track 8: Top Real-World Cases]
    O --> B4[Track 9: Distribution & Economics]
    O --> B5[Track 10: Red-Team / Devil's Advocate]
    A1 & A2 & A3 & A4 & A5 & B1 & B2 & B3 & B4 & B5 --> S[Cross-Check & Contradiction Resolution]
    S --> R[Decision-Grade Report with 1-to-1 Primary URLs]
```

*(Insert screenshot here: `Running tasks in parallel — 10 subagents active`)*

---

## Quick Start (30 Seconds)

Copy `SKILL.md` into your agent runtime's standard skills directory:

| Runtime | Project Path | User Global Path |
| :--- | :--- | :--- |
| **Google Antigravity / Gemini Web** | `.agents/skills/parallel-deep-research/SKILL.md` | `~/.gemini/config/skills/parallel-deep-research/SKILL.md` |
| **Claude Code** | `.claude/skills/parallel-deep-research/SKILL.md` | `~/.claude/skills/parallel-deep-research/SKILL.md` |
| **Cursor / Grok Build** | `.agents/skills/parallel-deep-research/SKILL.md` | `~/.agents/skills/parallel-deep-research/SKILL.md` |
| **OpenAI Codex CLI** | `.agents/skills/parallel-deep-research/SKILL.md` | `$HOME/.agents/skills/parallel-deep-research/SKILL.md` |
| **Gemini CLI** | `.gemini/skills/parallel-deep-research/SKILL.md` | `~/.gemini/skills/parallel-deep-research/SKILL.md` |

Then trigger it naturally:

```text
「〇〇について、parallel-deep-research を使って10体スウォームで徹底調査して」
```

---

## Honest Limitations (Read Before Running 10 Agents)

Multi-agent parallelism is **not** a silver bullet. Primary research documents clear boundaries:

1. **Token Consumption (~15× normal chat)**: [Anthropic Engineering](https://www.google.com/search?q=https%3A%2F%2Fwww.anthropic.com%2Fresearch%2Fmulti-agent-research-system) reports that multi-agent research consumes roughly 15× the tokens of standard chat. On pay-as-you-go APIs, 10 agents can burn $5–$20 per run. Use flat-rate/separate-quota web surfaces (e.g., Gemini Web) or cap at 3–5 agents for routine queries.
2. **Sequential Tasks Degrade (-39% to -70%)**: [Google Research / DeepMind / MIT (arXiv:2512.08296)](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2512.08296) proved across 180 configurations (14,742 trials) that while parallelizable research gains up to **+80.9%**, tightly coupled sequential planning degrades by **-39% to -70%**. Do not use a 10-agent swarm for linear step-by-step coding or simple single-fact lookups.
3. **Unverified Parallelism Amplifies Errors (17.2×)**: Without a central verification step, independent parallel agents amplify errors by 17.2× (reduced to 4.4× with centralized orchestration per [arXiv:2512.08296](https://www.google.com/search?q=https%3A%2F%2Farxiv.org%2Fabs%2F2512.08296)). Never delete Track 10 (Red-Team) or the cross-check synthesis step.
4. **Straggler Bottleneck**: Wall-clock time is bounded by the slowest single agent. Keep each track's scope narrow and explicit (`担当範囲` + `除外範囲`).

---

## Related Resources (AutoTool Lab)

- **日本語の詳細解説・実測ログ（Zenn / Qiita / note）**: 記事公開後にリンクを追記
- **非エンジニア向け導入パック・業務別10トラック設計集（BOOTH）**: 公開後にリンクを追記
- **月次アップデート・実測ベンチマーク（noteメンバーシップ）**: 公開後にリンクを追記

## License

MIT License — free to use, modify, and redistribute.
