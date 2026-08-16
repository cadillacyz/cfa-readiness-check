<p align="center">
  <img src="assets/banner.png" alt="CFA Level I Readiness Check" width="100%">
</p>

# CFA® Level I Readiness Check (Unofficial)

**中文版:** [README.zh-CN.md](README.zh-CN.md)

An agent-neutral skill that quizzes you on CFA Level I material, weights follow-up questions toward the topics where you show the most uncertainty, and gives you a prioritized study plan using CFA Institute's published topic weights.

The core is plain Markdown and local reference files rather than code tied to one model provider. It can be used directly by folder-based skill systems such as OpenAI Codex and Claude Skills-compatible clients, and adapted to other AI agents that support reusable instructions and local resources.

> Not affiliated with, endorsed by, or sponsored by CFA Institute. CFA® is a registered trademark owned exclusively by CFA Institute. This is an independent, unofficial practice tool.

## What it does

1. Asks a 20-question coverage scan across all ten CFA Level I topic areas (Ethics, Quant Methods, Economics, Financial Statement Analysis, Corporate Issuers, Equity, Fixed Income, Derivatives, Alternative Investments, Portfolio Management).
2. Follows up with 10 adaptive questions, prioritized toward whichever topics show the most evidence of a real gap — weighted by the topic's actual share of the official exam, not just raw accuracy.
3. Gives you a report that leads with what you're already solid on, then a clear, ranked list of what to focus on next, plus a concrete study-hour allocation plan.

It never predicts an official score, percentile, or pass probability — this is a directional signal, not a substitute for full mock exams and the official curriculum.

## Data handling

This repository has no backend, account system, analytics, or telemetry, and it does not independently collect or transmit your answers. The question bank and diagnostic logic live in local files and the check runs in your AI conversation.

Your chosen AI application or model provider may still process, retain, or transmit conversation content under its own settings and privacy policy. Review those terms before sharing personal or sensitive information.

## Compatibility and installation

Keep `SKILL.md`, `questions.md`, and `references/` together. The core diagnostic does not require a platform-specific API or external service.

### OpenAI Codex

1. Clone or download this repo.
2. Copy the whole folder to `$CODEX_HOME/skills/cfa-readiness-check/`. If `CODEX_HOME` is not set, use `~/.codex/skills/cfa-readiness-check/`.
3. In a fresh conversation, say something like *"quiz me on CFA Level I"* or *"how ready am I for the CFA exam."*

The optional `agents/openai.yaml` file supplies Codex-facing display metadata; it does not change the core diagnostic.

### Claude Skills-compatible clients

1. Clone or download this repo.
2. Copy the whole folder to `~/.claude/skills/cfa-readiness-check/` or the skill directory used by your client.
3. Start a fresh conversation and ask to check your CFA Level I readiness.

### Other AI agents

If your agent supports folder-based skills or reusable instruction packages, add this folder through its documented skill mechanism. Otherwise, load `SKILL.md` as the operating instructions and make `questions.md` and `references/` available as supporting context. Exact discovery, tool, and manifest formats vary by platform, so compatibility outside Codex and Claude-compatible clients is not automatic.

## What's in this repo

| Path | Role | Platform dependency |
|---|---|---|
| `SKILL.md` | Instructions for running the diagnostic and building the report | Agent-neutral core |
| `questions.md` | 60 original questions: 20 coverage-scan questions and a 40-question adaptive pool | Agent-neutral core |
| `references/exam-weights.md` | Sourced and dated CFA Institute Level I topic-weight ranges | Agent-neutral core |
| `agents/openai.yaml` | Optional display and invocation metadata for OpenAI Codex | Codex integration |
| `assets/`, `README*`, `LICENSE` | Repository presentation and project documentation | Not required by the diagnostic |

All questions were written specifically for this tool and are not CFA Institute exam content — they test standard, publicly documented finance concepts (duration, put-call parity, DuPont analysis, and so on), not any proprietary exam item.

## This is a preview

This free skill helps you check your CFA Level I readiness — it's a small taste of a bigger adaptive study platform I'm building that tracks your mastery topic by topic and always tells you what to study next. Follow along: [github.com/cadillacyz](https://github.com/cadillacyz).

## License

MIT — see [LICENSE](LICENSE). Question content is original; reuse it freely, just don't present it as official CFA Institute material.
