# Claude Certified Architect – Foundations: A 16-Week Study Plan

Last updated Nov 27, 2026

## How this plan works

The plan has three parts that repeat in a cycle. You learn a topic with the learning prompt, move to the next topic, and at the end of each unit you build a lab that puts what you learned to use. A short exam-readiness phase at the end turns understanding into exam judgment.

1. **A sequence of topics, grouped into five units.** Each topic is one task statement from the exam guide (30 in all), and keeps the guide's number, so `2.2` here is Task Statement 2.2 there. The units put them in learning order rather than exam order: you build one agent first, then make its output reliable, then scale to many agents, then configure Claude Code, then automate it. Within a unit, each topic builds on the one before, and each fits in a single sitting.
2. **One prompt to learn any topic.** Paste it into Claude with the topic filled in. It teaches from first principles: it sets up a realistic failure first, then builds the fix one step at a time and asks you to predict before it explains. It ends every topic with exam-style questions.
3. **A lab at the end of each unit.** Each lab is a small working system based on one of the exam's scenarios and preparation exercises. If you get stuck, the lab coaching prompt gives hints, not code.

**For each topic (45–90 minutes; see the Minutes column)**

1. Review your cards from earlier topics (5 minutes). Quick recall at the start of a sitting is what makes ideas stick.
2. Read the topic's "Knowledge of" and "Skills in" bullets in the exam guide PDF (5 minutes). Exam items are written against these bullets, so they are the syllabus.
3. Run the learning prompt until you can answer the topic's core question without notes.
4. Type "wrap up" and save the output as a note in this folder, named like `1.1-agentic-loops.md`. Copy its decision rule into `decision-rules.md`.
5. Add the topic to your map. Before each lab, redraw the whole map from memory.

**Rhythm.** Plan on about 70 hours: roughly 30 for the 30 topics, 31 for the five labs, 7 for exam readiness and 2 for setup. At 4.5 hours a week (three 90-minute sittings), that's about 16 weeks. There are no fixed weeks, so a missed week just moves the finish line.

**Setup**

- **Claude API access.** An API key from the Claude Console, with a monthly spend limit set so a runaway loop can't surprise you.
- **Python 3.10+** with `anthropic`, `claude-agent-sdk` and `pydantic`. Python matches the exam guide, which uses Pydantic and snake_case names. TypeScript works too if you prefer it.
- **Claude Code**, installed and signed in.
- **Folders in this directory:** `map/` for versions of your map and `labs/` for Units 1–3. Topic notes sit next to `index.md`, like the existing `1.1-agentic-loops.md`.
- **A separate sandbox repo on GitHub for Labs 4 and 5.** Lab 4 commits a shared `.claude/` folder, which this `learn` repo now ignores, and Lab 5 needs pull requests and GitHub Actions.
- **Pick a lab model with care.** Claude Opus 5.5 and Claude Sonnet 5.5 reject forced `tool_choice` (`"any"` or a named tool) with an error, but the exam tests it. Use `claude-sonnet-5` for any lab step that forces a tool, and check the tool-use docs if you're unsure.

## Route map

This is the whole plan on one page. Work down the line. Every topic sits after the topics it needs, and a lab closes each unit.

```text
Setup
 │
 ├─ Unit 1  One agent, end to end ............ 1.1 → 2.1 → 2.3 → 2.2 → 1.4 → 1.5 → 5.2 → ◆ Lab 1
 │
 ├─ Unit 2  Reliable structured output ....... 4.3 → 4.1 → 4.2 → 4.4 → 4.5 → 5.5 → ◆ Lab 2
 │
 ├─ Unit 3  Multi-agent systems .............. 5.1 → 1.2 → 1.3 → 1.6 → 5.3 → 5.6 → ◆ Lab 3
 │
 ├─ Unit 4  Configuring Claude Code .......... 3.1 → 3.2 → 3.3 → 2.4 → 2.5 → ◆ Lab 4
 │
 ├─ Unit 5  Claude Code workflows ............ 3.4 → 3.5 → 5.4 → 1.7 → 3.6 → 4.6 → ◆ Lab 5
 │
 └─ Exam readiness ........................... sample questions → scenario drills → mock exam → book it
```

**Cross-unit links worth noticing.** Error propagation (5.3) builds on structured tool errors (2.2). Structured output (4.3) is what makes CI results usable (3.6). Large-codebase context (5.4) applies the context ideas from 5.1 to Claude Code. Iterative refinement (3.5) reuses few-shot prompting (4.2). The **Needs** column in each unit table lists every prerequisite, ready to paste into the learning prompt. If one feels shaky, spend five minutes on it with the "Check my explanation" follow-up prompt.

**How the units cover the exam.** Every domain is spread across several units, so you meet each one more than once.

| Domain | Weight | Topics and where they are |
| --- | --- | --- |
| 1. Agentic Architecture & Orchestration | 27% | 1.1, 1.4, 1.5 (Unit 1) · 1.2, 1.3, 1.6 (Unit 3) · 1.7 (Unit 5) |
| 2. Tool Design & MCP Integration | 18% | 2.1, 2.2, 2.3 (Unit 1) · 2.4, 2.5 (Unit 4) |
| 3. Claude Code Configuration & Workflows | 20% | 3.1, 3.2, 3.3 (Unit 4) · 3.4, 3.5, 3.6 (Unit 5) |
| 4. Prompt Engineering & Structured Output | 20% | 4.1–4.5 (Unit 2) · 4.6 (Unit 5) |
| 5. Context Management & Reliability | 15% | 5.2 (Unit 1) · 5.5 (Unit 2) · 5.1, 5.3, 5.6 (Unit 3) · 5.4 (Unit 5) |

## The architect's map

This is the mental model the whole plan builds. Every topic is one part of this picture seen up close. Draw your own version at the start of Unit 1, rough is fine, then redraw it from memory after every unit and save each version in `map/`.

```text
                       ┌─────────────────────────────────────────────┐
  THE WORKSHOP (D3)    │ Claude Code: CLAUDE.md · rules · skills ·   │
  where you configure  │ commands · .mcp.json · plan mode · CI (-p)  │
                       └─────────────────────────────────────────────┘
                                          │ runs
                                          ▼
  THE WORDS (D4)      prompt + schema ──► MODEL ──► stop_reason?
  what you ask and                          ▲          │
  the shape you get                         │          ├─ "end_turn" ──► answer
                                            │          │
  THE MEMORY (D5)     context window ───────┘          └─ "tool_use" ──► HOOKS / GATES ──► TOOLS (D2)
  what the model sees  (history, case facts,                             (deterministic)    built-in, MCP
  and what survives    summaries, scratchpads) ◄──────── tool result ◄──────────────────────┘

  THE LOOP (D1)       the cycle above, repeated until end_turn
  THE TEAM (D1)       a coordinator runs the loop and spawns subagents, each with its own fresh context
```

Read it from the middle out. A model receives a prompt and its context, and either answers or asks for a tool. Your code runs the tool, appends the result to the context, and goes around again: that's the loop. Tools are the model's hands, described well enough that it picks the right one. Hooks and gates sit between the model and the tools, and they are the only part that is guaranteed rather than likely. Everything the model knows lives in the context window, which is limited and degrades as it fills. Multi-agent systems are several loops, each with its own context, joined by a coordinator. Claude Code is the workshop where you configure all of this for a team.

Three questions let you place any new idea on the map:

- **Which part is it?** The loop, the tools, the words, the memory, the team or the workshop.
- **What fails without it?** Every pattern on the exam exists because something goes wrong in production.
- **Is it guaranteed or just likely?** Prompts and examples make behavior likely. Code (hooks, prerequisite gates, schemas) makes it guaranteed. The exam keeps asking which one a situation needs.

## Answer patterns

The exam's sample questions reward the same few judgments again and again. Learn these as you go and add your own to `decision-rules.md` after each topic.

1. **When a rule must hold every time (money, identity, compliance), enforce it in code**, with a hook or a prerequisite gate. A prompt instruction is never a guarantee.
2. **Fix the root cause with the smallest lever first.** Better tool descriptions or explicit criteria come before routing layers, classifiers, bigger models or more infrastructure.
3. **Give each agent only the tools its role needs**, plus a narrow cross-role tool for a frequent need. More tools means worse tool choice.
4. **Make failures informative.** Return the error type, whether to retry, what was tried and any partial results. Never report a failure as an empty success, and never let one failure kill the whole workflow.
5. **Make things explicit.** Subagents get their context in the prompt. Review criteria are categories, not "be conservative". Escalation rules come with examples.
6. **Don't trust self-reported confidence or sentiment** as a decision signal. Calibrate against labeled data instead.
7. **Match the API to the latency need.** Batch for overnight and weekly work, synchronous for anything someone waits on.
8. **Split attention.** Review per file, then do a separate cross-file pass, and use an independent instance rather than asking a model to review its own work.

## The learning prompt

Start a fresh chat for each topic and paste this prompt with the four bracketed parts filled in from the topic tables below and the exam guide.

```text
You are my tutor for the Claude Certified Architect – Foundations exam (CCAR-F). I'm a mobile developer (iOS and Android) who builds with Claude. Teach me this task statement from first principles. I care about understanding why each pattern exists and making the right call in a realistic scenario, not memorizing terms.

Task statement: [ID AND TITLE]
Core question: [CORE QUESTION]
Exam guide bullets: [PASTE THE "KNOWLEDGE OF" AND "SKILLS IN" BULLETS FOR THIS TASK STATEMENT]
What I already know: [the topics in the Needs column, plus anything else I've finished]

How to teach me:
1. Start by asking me one or two questions to find out what I already understand. Wait for my answers before teaching.
2. Set up the problem before any solution. Show me a realistic failure from one of the exam's scenarios (customer support agent, Claude Code for a team, multi-agent research, developer productivity tools, Claude Code in CI, structured data extraction), then let me propose a fix before you reveal the recommended one.
3. Build the idea one step per message. Keep each message short. After each step, ask me to predict something (what the model will do, what breaks, what it costs) before you explain.
4. Use concrete artifacts: a short Python snippet using the Anthropic SDK or the Claude Agent SDK, a tool definition, a JSON schema, or a CLAUDE.md or frontmatter snippet. Suggest one experiment I can run in under 15 minutes.
5. When I'm wrong, don't just correct me. Ask a question that helps me find the mistake myself.
6. Contrast the right approach with the tempting wrong ones: a prompt-only fix where a guarantee is needed, an over-engineered fix, or a fix aimed at the wrong component. These are the exam's distractors.
7. Use the exam guide's terms. If current Claude docs name or do something differently, tell me.
8. Don't move on until I've shown I understand the current step.
9. Keep me on track: tangents are tempting. If I drift to something outside this topic, add it to a "parking lot" list in one line and bring me back to the core question.
10. When the mechanism is clear, give me two exam-style scenario questions, one at a time, each with four options and plausible distractors.

When I say "wrap up", give me:
(a) a five-sentence summary in plain language
(b) where this fits on the architect's map (loop, tools, words, memory, team or workshop) and how it connects to topics I've already done
(c) three "why" flashcards, question and answer
(d) one decision rule in the form "When you see X, prefer Y over Z, because …"
(e) the one question I should be able to answer without notes
(f) the parking lot, with a note on which later topic answers each item
```

**Follow-up prompts.** Use these mid-session, whenever you need them.

| When you want to… | Say |
| --- | --- |
| Get unstuck | "I'm lost. Go back one step, explain it with a different analogy, and ask me an easier question." |
| Go deeper | "I've got this. Show me the actual request and response: the messages, the tool_use and tool_result blocks, the config file." |
| Test yourself | "Quiz me with five questions that test judgment, not definitions. One at a time, and wait for each answer." |
| Practise the exam | "Give me a scenario question in the exam's style. Wait for my answer, then explain why each wrong option is tempting and why it's wrong." |
| Check your explanation | "Here's my explanation: […]. Find any gaps, anything wrong, and anything I'm stating without understanding why." |
| Link topics | "How does this interact with [an earlier topic]? Walk me through a case where both matter." |

**Lab coaching prompt.** Use this one when working on a lab. It keeps Claude from writing the lab for you.

```text
I'm working on this lab while preparing for the Claude Certified Architect – Foundations exam: [PASTE THE LAB'S GOAL AND STEPS].
Don't write the solution for me. Instead:
- Review my plan or code when I share it, and ask questions that expose problems.
- When I'm stuck, give hints in increasing levels: first a question, then a concept or doc page to look up, then a sketch of the approach. Only go to the next level if I ask.
- When something works, ask me to predict how it will behave under a harder case (an ambiguous request, a tool timeout, a missing field, a much longer session), then help me test it.
- At the end, ask me to explain which task statements the lab exercised and which design decision I'd defend on the exam.
```

## Unit 1: One agent, end to end

This unit is about a single agent that does real work: the loop that drives it, the tools it calls, and the guardrails that keep it from doing the wrong thing. Everything later builds on it, so start your map here.

| # | Topic | Core question | Needs | Minutes | Read |
| --- | --- | --- | --- | --- | --- |
| 1.1 | Agentic loops | What keeps an agent going, and what should make it stop? | — | 90 | Tool use docs; "Building effective agents" |
| 2.1 | Tool interfaces | How does Claude choose between tools, and how do you make that choice reliable? | 1.1 | 60 | "Writing effective tools for agents" |
| 2.3 | Tool distribution and `tool_choice` | Why do fewer tools make an agent better, and when should you force a tool call? | 2.1 | 60 | Tool use docs (`tool_choice`) |
| 2.2 | Structured tool errors | What should a tool return when it fails, so the agent can recover? | 1.1 | 60 | MCP docs (tool results, `isError`) |
| 1.4 | Enforcement and handoff | When is a prompt instruction not enough, and what do you use instead? | 2.2 | 60 | Exam guide sample question 1 |
| 1.5 | Agent SDK hooks | How do you change or block a tool call without relying on the model to behave? | 1.4 | 75 | Agent SDK docs (hooks) |
| 5.2 | Escalation and ambiguity | When should an agent hand off to a human, and how do you teach it where the line is? | 1.4 | 60 | Exam guide sample question 3 |

### Lab 1: support resolution agent

Based on Scenario 1 and Preparation Exercise 1.

- [ ] Write the agentic loop yourself with the Anthropic SDK: send, check `stop_reason`, run the requested tools, append the results, repeat until `end_turn`. Back it with four mock tools: `get_customer`, `lookup_order`, `process_refund` and `escalate_to_human`.
- [ ] Give `get_customer` and `lookup_order` one-line descriptions. Run 20 test messages and count wrong first-tool choices. Rewrite both descriptions with input formats, example queries and boundaries, then measure again.
- [ ] Make `lookup_order` fail at random with a timeout, and make `process_refund` reject amounts over a limit. Return structured errors (`errorCategory`, `isRetryable`, a readable message) and check that the agent retries the first and explains the second.
- [ ] Rebuild the agent on the Claude Agent SDK. Add a hook that blocks `process_refund` until `get_customer` has returned a verified ID, a hook that redirects refunds over $500 to `escalate_to_human`, and a `PostToolUse` hook that normalizes timestamps to ISO 8601.
- [ ] Add escalation criteria with a few examples to the system prompt. Test an explicit request for a human, a policy gap (a competitor price match), a frustrated customer with a simple problem, and a message with three separate issues.

**Done when** the refund gate holds through 50 runs of prompts that try to skip verification, your tool-choice score improved after the description rewrite, and every escalation produces a handoff summary (customer ID, root cause, amount, recommended action) a human could act on without the transcript.

## Unit 2: Reliable structured output

This unit is about getting output a program can trust: always parseable, never invented, and checked where it matters. It's what turns an LLM call into a component in a larger system.

| # | Topic | Core question | Needs | Minutes | Read |
| --- | --- | --- | --- | --- | --- |
| 4.3 | Structured output with tool use and JSON schemas | How do you get output that always parses, and what can a schema still not catch? | 1.1, 2.3 | 90 | Tool use docs; structured outputs docs |
| 4.1 | Explicit criteria | Why does "be conservative" fail, and what do you write instead? | — | 45 | Prompt engineering docs |
| 4.2 | Few-shot prompting | What do examples teach that instructions can't? | 4.1 | 60 | Prompt engineering docs (examples) |
| 4.4 | Validation and retry loops | When does retrying with the error help, and when is it wasted? | 4.3 | 60 | Exam guide 4.4 bullets |
| 4.5 | Batch processing | When is half the price worth waiting up to a day? | 4.3 | 45 | Batch processing docs; sample question 11 |
| 5.5 | Human review and confidence calibration | How do you decide which outputs a human must check? | 4.4 | 60 | Exam guide 5.5 bullets |

### Lab 2: extraction pipeline

Based on Scenario 6 and Preparation Exercise 3. Collect or generate about 40 documents of one kind (invoices or job postings work well) in at least three formats, and label the correct values for 20 of them by hand.

- [ ] Define an extraction tool whose schema has required fields, nullable fields, and an enum with `"other"` plus a detail string. Include documents that lack some fields, and check that the model returns null instead of inventing a value.
- [ ] Force the extraction tool with `tool_choice`, then try `"any"` with two schemas for two document types. Note what each guarantees.
- [ ] Validate with Pydantic. Extract `calculated_total` alongside `stated_total` and flag mismatches. On failure, retry with the document, the failed output and the specific error. Log which errors a retry fixed and which it couldn't, because the information wasn't in the document.
- [ ] Add 2–3 few-shot examples for your hardest format and measure the change on the labeled set.
- [ ] Run 100 documents through the Message Batches API. Match results by `custom_id`, resubmit only the failures (split any that were too long), and work out how often you'd need to submit to meet a 30-hour turnaround.
- [ ] Have the model output a confidence score for each field. Route low-confidence fields to a review list, and report accuracy by document type and by field, not just overall.

**Done when** the pipeline returns no invented values on documents with missing fields, your accuracy table shows at least one weak segment that the overall number hid, and you can say which errors retries fix and which they never will.

## Unit 3: Multi-agent systems

This unit is about splitting work across agents: a coordinator that plans and delegates, subagents that each start with a clean context, and the information that has to survive the trip between them.

| # | Topic | Core question | Needs | Minutes | Read |
| --- | --- | --- | --- | --- | --- |
| 5.1 | Preserving context | What gets lost as a conversation grows, and how do you keep the facts that matter? | 1.1 | 60 | "Effective context engineering for AI agents" |
| 1.2 | Coordinator–subagent orchestration | Why route everything through one coordinator, and what goes wrong when it splits the work badly? | 1.1, 5.1 | 75 | "How we built our multi-agent research system" |
| 1.3 | Spawning subagents and passing context | What does a subagent know when it starts, and how do you give it what it needs? | 1.2 | 75 | Agent SDK docs (subagents) |
| 1.6 | Task decomposition | When should the plan be fixed in advance, and when should it adapt to what's found? | 1.2 | 60 | "Building effective agents" (workflows) |
| 5.3 | Error propagation | How should a failure deep in the system reach the coordinator? | 2.2, 1.2 | 60 | Exam guide sample question 8 |
| 5.6 | Provenance and uncertainty | How do you keep track of where each claim came from, through every summary? | 1.3 | 60 | Exam guide 5.6 bullets |

### Lab 3: research pipeline

Based on Scenario 3 and Preparation Exercise 4. Build it with the Claude Agent SDK.

- [ ] Build a coordinator with web-search and document-analysis subagents defined as `AgentDefinition`s, each with its own description, prompt and tools. Check that the coordinator's allowed tools include the subagent tool, and pass each subagent everything it needs in its prompt.
- [ ] Have the coordinator launch both subagents in one response, then the same work one after another. Compare the time taken.
- [ ] Make every finding structured: claim, evidence excerpt, source, and publication date. Add a synthesis subagent and check that sources survive into the final report.
- [ ] Simulate a search timeout. The subagent should retry locally, then report the failure type, the query, and any partial results. The coordinator should carry on and mark the gap in the report.
- [ ] Feed in two credible sources that disagree on a statistic. The report should show both, with sources, in a section for contested findings.
- [ ] Give the coordinator a broad topic, read its task breakdown, and fix the prompt until the breakdown covers the whole topic.

**Done when** a run with a forced timeout still produces a report that says what's missing and why, every claim in the report traces to a source and date, and you have the timing comparison between parallel and sequential subagents.

## Unit 4: Configuring Claude Code

This unit is about setting up Claude Code for a team: which instructions load where, how to package workflows, and how to connect tools without leaking secrets. Do it in your sandbox repo.

| # | Topic | Core question | Needs | Minutes | Read |
| --- | --- | --- | --- | --- | --- |
| 3.1 | CLAUDE.md hierarchy | Which instructions does Claude Code load, from where, and who else gets them? | — | 60 | Claude Code docs (memory) |
| 3.2 | Custom commands and skills | When should a workflow be a skill or command instead of a line in CLAUDE.md? | 3.1 | 60 | Claude Code docs (skills, slash commands) |
| 3.3 | Path-specific rules | How do you apply conventions to files spread across the codebase, only when they're relevant? | 3.1 | 45 | Claude Code docs (memory, rules); sample question 6 |
| 2.4 | MCP servers in Claude Code | How do you share tool servers with a team without sharing secrets? | 2.1, 3.1 | 60 | Claude Code docs (MCP); MCP introduction |
| 2.5 | Built-in tools | Which built-in tool fits which job, and how do you explore a codebase without reading all of it? | 1.1 | 45 | Claude Code docs (tools) |

### Lab 4: a team setup for Claude Code

Based on Scenarios 2 and 4 and Preparation Exercise 2.

- [ ] Write a project `CLAUDE.md` with coding and testing standards. Split one section into a separate file and pull it in with `@import`. Put a personal preference in `~/.claude/CLAUDE.md` and use `/memory` to confirm which files load.
- [ ] Add `.claude/rules/` files with `paths` frontmatter: one for an API folder, one for `**/*.test.*`. Check that each rule loads only when you edit a matching file.
- [ ] Create a project command in `.claude/commands/` and a skill in `.claude/skills/` with `context: fork`, `allowed-tools` and `argument-hint`. Confirm that the skill's output stays out of the main conversation.
- [ ] Configure an MCP server in `.mcp.json` with a token from `${ENV_VAR}`, and a personal one in `~/.claude.json`. Check that both are available at once and that no secret is in the repo.
- [ ] Ask Claude Code to trace a function's callers in an unfamiliar open-source repo, and watch which built-in tools it picks for each step.

**Done when** a fresh clone of the sandbox repo gets the team setup with no manual steps, `/memory` shows exactly the files you expect, and you can explain why each convention lives where it does: CLAUDE.md, a rule, a skill or a command.

## Unit 5: Claude Code workflows and automation

This unit is about using Claude Code well on real work: when to plan, how to iterate, how to survive long sessions, and how to run it unattended in CI.

| # | Topic | Core question | Needs | Minutes | Read |
| --- | --- | --- | --- | --- | --- |
| 3.4 | Plan mode or direct execution | When does planning first save time, and when is it overhead? | 3.1 | 45 | Claude Code docs (plan mode); sample question 5 |
| 3.5 | Iterative refinement | What's the fastest way to get from a near miss to exactly what you want? | 4.2 | 45 | Exam guide 3.5 bullets |
| 5.4 | Context in large codebases | How do you keep a long exploration session from forgetting what it found? | 5.1, 2.5 | 60 | Claude Code docs (subagents, `/compact`) |
| 1.7 | Sessions: resume, fork or restart | When should you resume a session, fork it, or start fresh with a summary? | 5.4 | 60 | Agent SDK docs (sessions) |
| 3.6 | Claude Code in CI/CD | How do you run Claude Code unattended and get results a pipeline can use? | 3.1, 4.3 | 60 | Claude Code docs (headless mode); sample question 10 |
| 4.6 | Multi-pass review | Why does a model miss its own mistakes, and how do you structure reviews that don't? | 3.6, 1.6 | 45 | Exam guide sample question 12 |

### Lab 5: pull request review bot

Based on Scenario 5.

- [ ] Try three tasks in the sandbox repo: a one-file bug fix, a library migration across many files, and a feature with several valid designs. Use plan mode or direct execution for each, and note when planning paid off.
- [ ] Run a long exploration with a scratchpad file of findings and one `/compact`. Then name the session, resume it with `--resume`, and fork it to compare two approaches.
- [ ] Add a GitHub Actions job that runs `claude -p` with `--output-format json` and `--json-schema` on each pull request, and posts the findings as inline comments.
- [ ] Write explicit review criteria with an example for each severity level. Keep a log of false positives, and turn off the noisiest category until its criteria improve.
- [ ] On a pull request that touches 10 or more files, compare one pass with per-file passes plus a cross-file integration pass. Push a new commit and check that the re-run reports only new or unresolved issues.

**Done when** the bot posts structured, non-duplicated comments on a real pull request, your false-positive log shows which criteria you tightened and why, and you can say when plan mode was worth it.

## Exam readiness

About 7 hours, after Unit 5. The exam is 60 multiple-choice and multiple-response questions in 120 minutes (2 minutes each), built on 4 scenarios drawn from the 6 in the guide. The pass mark is a scaled 720 out of 1,000.

1. **Sample questions (1 sitting).** Work the guide's 12 sample questions cold, then explain in writing why each wrong option is wrong. Map each one to an answer pattern above.
2. **Scenario drills (4 sittings).** Use the practice prompt below for each of the six scenarios, about 10 questions each. Note every miss by task statement.
3. **Weak spots (1–2 sittings).** Re-run the learning prompt on any task statement you missed twice, starting from its "Test yourself" follow-up.
4. **Mock exam (1 sitting).** Pick 4 scenarios at random and answer 60 questions in 120 minutes without notes.
5. **Book it** when you score 85% or more on two mock exams with fresh questions and no domain is below 75%. These thresholds are a suggestion, set comfortably above the pass mark because practice questions are easier than the real thing.

**Practice question prompt.**

```text
You are writing practice questions for the Claude Certified Architect – Foundations exam (CCAR-F).
Scenario: [PASTE THE SCENARIO'S NAME AND DESCRIPTION FROM THE EXAM GUIDE]
Task statements to cover: [IDs AND TITLES]

Write [N] questions in the exam's style:
- Each starts from a concrete production observation: a log line, a metric, a failure, a team request.
- Four options (A–D) with one correct answer, or say "Select TWO" for a multiple-response item.
- Every wrong option must be tempting: a real technique aimed at the wrong problem, an over-engineered fix, a prompt-only fix where a guarantee is needed, or a fix to a component that is working correctly.

Ask one question at a time and wait for my answer. Then explain why the correct option is right and why each other option is wrong, and name the task statement it tests. Keep score, and at the end list my misses by task statement.
```

Practice questions written by Claude can be wrong. When one disagrees with the exam guide, the guide wins.

**Exam terms and today's product.** The guide (v1.0, July 2026) is what the exam tests, so answer in its terms. Some details in current Claude products differ, and it helps to know both:

- The guide calls the subagent tool **Task**. Newer Claude Code and Agent SDK versions may call it **Agent**.
- The guide teaches forced `tool_choice`. Claude Opus 5.5 and Claude Sonnet 5.5 reject it and steer instead with `"auto"`, `strict: true` tools or structured outputs.
- The guide teaches structured output through tool use. The API also has a structured outputs feature (`output_config.format`) that does the same job without a tool.

## Resources

- **The exam guide** (the PDF in this folder): the task statements, six scenarios, four preparation exercises and 12 sample questions with explanations. Re-read section 6 for each topic.
- [Claude Developer Platform docs](https://platform.claude.com/docs): start with [tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview), [structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs), [batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) and the prompt engineering section.
- [Claude Code docs](https://code.claude.com/docs): memory and CLAUDE.md, skills, slash commands, subagents, hooks, MCP, plan mode and headless mode.
- [Claude Agent SDK docs](https://code.claude.com/docs/en/agent-sdk/overview): subagents, hooks and sessions.
- [Model Context Protocol](https://modelcontextprotocol.io): tools, resources and the `isError` result flag.
- Anthropic engineering posts that explain the reasoning behind several task statements: [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system), [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) and [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).
- [Claude Certification Guide](https://claudecertificationguide.com): the unofficial per-topic guide your first note links to. Useful as a second explanation, but check anything surprising against the exam guide.
