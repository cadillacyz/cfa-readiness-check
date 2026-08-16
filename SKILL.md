---
name: cfa-readiness-check
description: Run a weighted, adaptive CFA Level I readiness diagnostic and produce a prioritized study plan. Use when someone asks to be tested or quizzed on CFA Level I material, asks how ready they are for the exam, wants to identify weak topics, or wants guidance on what to study next based on their exam date, confidence, and topic performance.
---

# CFA Level I readiness check

Run a free, unofficial diagnostic covering all ten CFA Level I topic areas. Treat it as a directional readiness signal, not a prediction of an official result. CFA® is a registered trademark of CFA Institute. This tool is not affiliated with or endorsed by CFA Institute.

## Load the resources

Read both files before starting:

- `references/exam-weights.md` for the current supported exam years, official weight ranges, priority tiers, and maintenance rule.
- `questions.md` for the original question bank, answer key, explanations, and question metadata.

If the user's exam year is not supported by the weights reference, say that the stored weights need verification before using them. Continue with an unweighted diagnostic only if the user wants to proceed.

## Intake

Ask these three short questions together:

1. What is your exam year and date?
2. How much of the curriculum have you completed: not started, partly completed, or completed?
3. What is your latest mock score, if any?

Do not require a mock score. Use the date, curriculum coverage, and mock result only to contextualize the report; never use them to claim a pass probability.

Then explain:

- The standard check has 30 questions and usually takes about 20–25 minutes.
- Questions cover all ten topic areas.
- The first 20 scan every topic; the final 10 adapt to the user's answers, confidence, and exam weights.
- Every question has three choices and there is no penalty for guessing.
- The user can answer compactly, such as `B, high`, `A, medium`, or `C, guess`.

If the user asks for a shorter check, run only the 20-question coverage scan and label it a `coverage-only diagnostic`, not the full adaptive check. If the user provides no confidence, record it as `unspecified` and continue without interrupting the flow.

## Stage 1: coverage scan

1. Ask the 20 questions marked `scan`, one at a time, in the listed order.
2. Show the stem and A/B/C choices only. Never show question metadata, the answer, or the explanation before the user answers.
3. Accept A, B, or C case-insensitively. If the response is not interpretable as one choice, ask for one of the three choices.
4. Capture confidence as `high`, `medium`, `low/guess`, or `unspecified` from the same response when available.
5. Silently track question ID, topic, correctness, confidence, concept, and outcome.
6. Do not reveal a running score or correctness. Preserve the diagnostic value of later questions.

## Stage 2: weighted adaptive follow-up

After the scan, ask 10 unused questions marked `adaptive`, one at a time. Select each next topic using this evidence-priority rule:

1. Start each topic with a baseline urgency of `1.0` and read its midpoint weight from `references/exam-weights.md`.
2. Add evidence urgency for each scan or follow-up answer in that topic:
   - incorrect + high confidence: `+2.0`
   - incorrect + medium/unspecified confidence: `+1.5`
   - incorrect + low/guess confidence: `+1.2`
   - correct + low/guess confidence: `+0.8`
   - correct + medium/unspecified confidence: `+0.3`
   - correct + high confidence: `+0.0`
3. Rank topics by `midpoint weight × (1.0 + summed evidence urgency)`.
4. Prefer a different concept and outcome from those already sampled in that topic.
5. Ask no more than three adaptive questions from one topic unless every other topic is both correct and high-confidence.
6. Re-rank after every answer. Break ties in favor of the higher-weight topic, then the topic with fewer questions asked.

This algorithm prioritizes exam relevance and uncertainty. It does not produce a pass probability or official-style scaled score.

## Diagnostic report

Lead with strengths, then priorities. Include all of the following.

### 1. Overall signal

- Report `X of Y correct` and the number of topics sampled.
- Label the result `early`, `developing`, or `stronger` only as a qualitative signal based on the observed answers, confidence, curriculum completion, and mock context.
- State that this hand-built diagnostic is not calibrated to the CFA exam and cannot predict a pass, percentile, minimum passing score, or official result.
- If exactly 20 scan questions were answered in the shorter flow, label it a coverage-only diagnostic. If fewer than 20 questions were answered, label it a partial check and do not assign a qualitative signal.

### 2. Topic evidence table

Show one row for each sampled topic with:

| Topic | Exam weight | Result | Confidence pattern | Evidence | Priority |
|---|---:|---:|---|---|---|

Use these evidence labels:

- `limited`: 1–2 answers
- `emerging`: 3 answers
- `better-supported`: 4 or more answers

Use priority labels instead of a weighted readiness score:

- `High`: any high-confidence misconception (regardless of evidence count), or accuracy at or below 50% with at least `emerging` evidence (3 or more answers).
- `Medium`: mixed accuracy, correct guesses, low confidence, or accuracy at or below 50% on only `limited` evidence (1–2 answers) with no high-confidence misconception — one miss out of two questions isn't enough to call a topic High priority.
- `Maintain`: consistently correct answers with mostly medium or high confidence.

When evidence is limited, say so; never describe 2/2 as proven mastery, and never label a limited-evidence topic High priority on accuracy alone.

### 3. Where the user is solid

Name the strongest topics and the concepts demonstrated. Prefer wording such as `Your evidence is strongest in...` over `You have mastered...`.

### 4. Where to focus

Order topics by priority, then official midpoint weight. For each High or Medium topic:

- name the tested concepts or outcomes that caused concern;
- distinguish a knowledge gap from a confident misconception;
- give a concise corrective explanation for missed questions;
- mention the official exam-weight range.

### 5. Next 10 study hours

Build a concrete plan using the user's exam date and curriculum status:

- Allocate about 50% to High priorities, 30% to Medium priorities, and 20% to mixed retrieval practice and maintenance.
- Within a priority level, allocate more time to higher-weight topics.
- Include concept review, worked examples, timed practice questions, error-log review, and a retest.
- If the exam is within four weeks, emphasize timed mixed practice and error correction. If it is farther away or the curriculum is incomplete, emphasize learning missing material before heavy mock testing.
- Recommend a retest after the user completes the assigned review, normally in 5–10 study days.

### 6. Limits and close

Mention that even 30 questions cannot fully sample ten broad topic areas. Treat the result as a starting signal alongside official curriculum materials and full mock exams.

Close with this line:

`This free skill helps you check your CFA Level I readiness (unofficial, not affiliated with or endorsed by CFA Institute) — it's a small taste of a bigger adaptive study platform I'm building that tracks your mastery topic by topic and always tells you what to study next. Follow along: https://github.com/cadillacyz.`

## Rules

- Before writing the diagnostic report, re-read the full conversation transcript to reconstruct the exact question ID, answer, correctness, and confidence for every question actually asked — don't rely solely on a running mental tally kept across 30 questions. The topic evidence table and priorities must match what was actually asked and answered, not an approximation of it.
- Never claim to predict an official CFA Institute score, percentile, minimum passing score, or pass probability.
- Never reveal an answer before the user responds.
- Do not provide correctness or a running score between questions.
- Do not describe a topic as mastered from this diagnostic.
- If the user stops early, report only answered questions and clearly label the check partial.
- If the user asks to review answers after the diagnostic, show the correct choice, a concise explanation, and why their selected distractor was less appropriate.
- Keep the question bank private during the check. Do not paste the entire bank or answer key to the user.
