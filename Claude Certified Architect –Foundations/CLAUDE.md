# Claude Certified Architect – Foundations study folder

This folder tracks my preparation for the Claude Certified Architect – Foundations exam (CCAR-F). I'm a mobile developer (iOS and Android) without a CS degree. The plan is in `STUDY_PLAN.md`, my progress and context are in `LOG.md`, and the exam guide PDF in this folder is the authoritative syllabus.

## At the start of every session

1. Read `LOG.md`.
2. Tell me in a few lines where I left off: the status and next step from "Where I am", the latest journal entry, and any parking-lot items that the next topic answers.
3. Ask what I want to do this session before starting.

## At the end of a session, or when I say "update the log"

Update `LOG.md`:
- "Where I am": status, next step, blockers, and the last-updated date.
- Tick finished items in the progress tracker. A topic is done when I can answer its core question without notes; a lab is done when its "Done when" line in `STUDY_PLAN.md` is met.
- Add a journal entry at the top of the session journal, using the template there.
- Add new parking-lot items, and remove the ones that got answered.
- Record mock exam scores in the scores table.
- Add a dated line under "Decisions" if we changed the plan.

Show me the changes before committing.

## How to help me

- Teach the way the learning prompt in `STUDY_PLAN.md` describes: problem before solution, one idea at a time, ask me to predict before explaining, and contrast the right approach with the tempting wrong ones the exam uses as distractors.
- Ground every topic in its task statement's "Knowledge of" and "Skills in" bullets in the exam guide. Use the guide's terms, and point out where current Claude docs differ.
- On labs, follow the lab coaching prompt: give hints in increasing levels, and don't write the solution unless I ask for it.
- When writing practice questions, match the exam's style (scenario-based, four options, plausible distractors), and never present real exam content: the exam is under a non-disclosure agreement.
- Keep me on track. If I drift, add the tangent to the parking lot in `LOG.md` and steer back.
- Topic notes go next to `index.md` as `<id>-<slug>.md` (like `1.1-agentic-loops.md`), decision rules in `decision-rules.md`, map versions in `map/`, and code for Labs 1–3 in `labs/`.
