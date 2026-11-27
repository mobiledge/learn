# Learning log: Claude Certified Architect – Foundations

This file is the single place to pick up where I left off. **Start of a session:** read "Where I am" and the latest journal entry. **End of a session:** update both, tick the tracker, and add any parking-lot items.

## Context

- **Goal:** pass the Claude Certified Architect – Foundations exam (CCAR-F), and come out able to make sound architecture calls when building with the Claude API, the Agent SDK, Claude Code and MCP. Judgment and first principles over memorizing terms.
- **Background:** mobile developer (iOS and Android) without a CS degree.
- **Plan:** [STUDY_PLAN.md](STUDY_PLAN.md). The exam's 30 task statements in five units (one agent end to end, reliable structured output, multi-agent systems, configuring Claude Code, Claude Code workflows), each unit closed by a lab, then an exam-readiness phase. About 70 hours, about 16 weeks at 4.5 hours a week (three 90-minute sittings).
- **How a topic session works:** review cards, read the task statement's bullets in the exam guide, run the learning prompt (in STUDY_PLAN.md) in a fresh Claude chat until I can answer the core question without notes, say "wrap up", save the output as `<id>-<slug>.md`, copy the decision rule into `decision-rules.md`, update my map in `map/`.
- **Exam:** 60 questions in 120 minutes, 4 scenarios drawn from 6, pass mark 720 of 1,000. The exam guide PDF in this folder is the authoritative syllabus.
- **Folder layout:** `STUDY_PLAN.md` (the plan), `LOG.md` (this file), `index.md` (the domain outline), `<id>-<slug>.md` (one note per topic: summary, cards, decision rule, parking lot), `decision-rules.md` (one rule per topic), `map/` (versions of my architect's map), `labs/` (code for Labs 1–3). Labs 4–5 live in a separate sandbox repo.

## Where I am

- **Status:** not started
- **Next step:** Setup. API key with a spend limit, Python with `anthropic`, `claude-agent-sdk` and `pydantic`, a sandbox GitHub repo for Labs 4–5. Then topic 1.1 (`1.1-agentic-loops.md` already holds a reference link).
- **Blockers or open questions:** none yet
- **Last updated:** 2026-11-27

## Progress tracker

Tick an item when its "done" bar is met: for a topic, I can answer the core question without notes; for a lab, its "Done when" line in STUDY_PLAN.md.

**Setup**
- [ ] API key working, monthly spend limit set
- [ ] Python environment with `anthropic`, `claude-agent-sdk` and `pydantic`
- [ ] Sandbox GitHub repo created for Labs 4–5
- [ ] Folders created: `map/`, `labs/`

**Unit 1: One agent, end to end**
- [ ] 1.1 Agentic loops
- [ ] 2.1 Tool interfaces
- [ ] 2.3 Tool distribution and `tool_choice`
- [ ] 2.2 Structured tool errors
- [ ] 1.4 Enforcement and handoff
- [ ] 1.5 Agent SDK hooks
- [ ] 5.2 Escalation and ambiguity
- [ ] Lab 1: support resolution agent

**Unit 2: Reliable structured output**
- [ ] 4.3 Structured output with tool use and JSON schemas
- [ ] 4.1 Explicit criteria
- [ ] 4.2 Few-shot prompting
- [ ] 4.4 Validation and retry loops
- [ ] 4.5 Batch processing
- [ ] 5.5 Human review and confidence calibration
- [ ] Lab 2: extraction pipeline

**Unit 3: Multi-agent systems**
- [ ] 5.1 Preserving context
- [ ] 1.2 Coordinator–subagent orchestration
- [ ] 1.3 Spawning subagents and passing context
- [ ] 1.6 Task decomposition
- [ ] 5.3 Error propagation
- [ ] 5.6 Provenance and uncertainty
- [ ] Lab 3: research pipeline

**Unit 4: Configuring Claude Code**
- [ ] 3.1 CLAUDE.md hierarchy
- [ ] 3.2 Custom commands and skills
- [ ] 3.3 Path-specific rules
- [ ] 2.4 MCP servers in Claude Code
- [ ] 2.5 Built-in tools
- [ ] Lab 4: a team setup for Claude Code

**Unit 5: Claude Code workflows and automation**
- [ ] 3.4 Plan mode or direct execution
- [ ] 3.5 Iterative refinement
- [ ] 5.4 Context in large codebases
- [ ] 1.7 Sessions: resume, fork or restart
- [ ] 3.6 Claude Code in CI/CD
- [ ] 4.6 Multi-pass review
- [ ] Lab 5: pull request review bot

**Exam readiness**
- [ ] 12 sample questions worked, every distractor explained
- [ ] Scenario drills: all six scenarios
- [ ] Weak spots re-studied
- [ ] Mock exam 1 (score: —)
- [ ] Mock exam 2 (score: —)
- [ ] Exam booked (date: —)

## Mock exam scores

| Date | Scenarios | Score | Weakest domain | Notes |
| --- | --- | --- | --- | --- |
| — | — | — | — | — |

## Parking lot

Questions and tangents to come back to. Move each one out when it's answered, or note which topic answers it.

- (empty)

## Decisions

Why the plan looks the way it does, so I don't relitigate it mid-course.

- **2026-11-27:** Modeled on my operating-systems study plan: topics learned with a reusable prompt in a fresh Claude chat, a mental-model map, and a lab per unit.
- **2026-11-27:** Topics keep the exam guide's task statement numbers but are ordered for learning, not by domain. One agent comes before many, and the API comes before Claude Code configuration.
- **2026-11-27:** Labs follow the exam's scenarios and preparation exercises, written in Python to match the guide's Pydantic and snake_case examples.
- **2026-11-27:** Labs 4–5 use a separate sandbox repo, because this repo ignores `.claude/` and Lab 5 needs pull requests and GitHub Actions.
- **2026-11-27:** Answer in the exam guide's terms (for example "Task tool", forced `tool_choice`) even where current products differ. Lab steps that force a tool use `claude-sonnet-5`, since Opus 5.5 and Sonnet 5.5 reject forced `tool_choice`.

## Session journal

Newest first. One short entry per sitting.

```markdown
### YYYY-MM-DD · <topic or lab> · <minutes>
- Did:
- Clicked:
- Still fuzzy:
- Decision rule:
- Next:
```

### 2026-11-27 · Planning · —
- Did: built the study plan (STUDY_PLAN.md), this log and CLAUDE.md from the exam guide.
- Next: setup, then topic 1.1.
