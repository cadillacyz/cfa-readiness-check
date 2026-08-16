<p align="center">
  <img src="assets/banner.png" alt="CFA Level I Readiness Check" width="100%">
</p>

# CFA® Level I Readiness Check (Unofficial)

**中文版:** [README.zh-CN.md](README.zh-CN.md)

A free [Claude Skill](https://www.anthropic.com/news/skills) that quizzes you on CFA Level I material, weights follow-up questions toward the topics you're actually weak in (using CFA Institute's own published exam weights), and gives you a prioritized study plan — all inside your own AI agent, with nothing sent anywhere else.

> Not affiliated with, endorsed by, or sponsored by CFA Institute. CFA® is a registered trademark owned exclusively by CFA Institute. This is an independent, unofficial practice tool.

## What it does

1. Asks a 20-question coverage scan across all ten CFA Level I topic areas (Ethics, Quant Methods, Economics, Financial Statement Analysis, Corporate Issuers, Equity, Fixed Income, Derivatives, Alternative Investments, Portfolio Management).
2. Follows up with 10 adaptive questions, prioritized toward whichever topics show the most evidence of a real gap — weighted by the topic's actual share of the official exam, not just raw accuracy.
3. Gives you a report that leads with what you're already solid on, then a clear, ranked list of what to focus on next, plus a concrete study-hour allocation plan.

It never predicts an official score, percentile, or pass probability — this is a directional signal, not a substitute for full mock exams and the official curriculum.

## Why it's private

The whole thing runs inside your own conversation with your own AI agent. Nothing about your answers is collected, stored, or sent to any server. The question bank and scoring logic live entirely in this repo's files.

## How to use it

**Claude (Claude Code, Claude Desktop, or any Claude Skills-compatible client):**

1. Clone or download this repo.
2. Copy the whole folder into your skills directory, e.g. `~/.claude/skills/cfa-readiness-check/` (keep `SKILL.md`, `questions.md`, and `references/` together).
3. In a fresh conversation, say something like *"quiz me on CFA Level I"* or *"how ready am I for the CFA exam."*

**Other agent platforms:** see `agents/openai.yaml` for an example manifest; adapt the same `SKILL.md` instructions to your platform's skill/tool format.

## What's in this repo

| File | Purpose |
|---|---|
| `SKILL.md` | The full instructions the agent follows to run the diagnostic and build the report |
| `questions.md` | 60 original questions (20 coverage-scan + 40 adaptive pool), each with the correct answer and a short explanation |
| `references/exam-weights.md` | Official CFA Institute Level I topic weight ranges, sourced and dated, used to prioritize the adaptive stage |
| `agents/openai.yaml` | Example manifest for non-Claude agent platforms |

All questions were written specifically for this tool and are not CFA Institute exam content — they test standard, publicly documented finance concepts (duration, put-call parity, DuPont analysis, and so on), not any proprietary exam item.

## This is a preview

This free skill helps you check your CFA Level I readiness — it's a small taste of a bigger adaptive study platform I'm building that tracks your mastery topic by topic and always tells you what to study next. Follow along: [github.com/cadillacyz](https://github.com/cadillacyz).

## License

MIT — see [LICENSE](LICENSE). Question content is original; reuse it freely, just don't present it as official CFA Institute material.
