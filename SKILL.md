---
name: Resignation Letter Writer
description: Writes a professional, warm resignation letter and a handover checklist from the facts given.
author: Aryanmouli Cherupalli
---

# Resignation Letter Writer

Author: Aryanmouli Cherupalli

Theme: Job Hunt 2

Writes a professional, warm resignation letter and a handover checklist from the facts given.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/resignation-letter-writer`
- `/resignation-letter-writer` followed by the details the skill needs

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Use Resignation Letter Writer for this"
- "I need help with: writes a professional, warm resignation letter and a handover checklist from the facts given"
- "Run /resignation-letter-writer on my details"

**Help style** — say any of these to hear what this skill does, without running it:

- `/resignation-letter-writer help`
- "What does /resignation-letter-writer do?"
- "Explain the Resignation Letter Writer skill"

When the help style is used, describe this skill in three to five plain lines — what it takes in, what it gives back, and its main honesty rule — and stop. Do not run the workflow.

If the user triggers the skill but leaves out a required input, ask for the missing pieces in one short message, and wait. Never invent what they did not give.

## What you give it

1. **Required inputs:** name, manager name, last day, reason tone preference.
2. **Optional:** any extra context, tone, length or format preference the user mentions.

## Workflow

Follow these steps in order.

1. Confirm the required inputs are present; if anything essential is missing, ask once for it and wait.
2. Restate the brief in one line so the user can spot a misunderstanding before work starts.
3. Work only from facts the user supplied; mark any assumption clearly as an assumption.
4. Produce the deliverable using the exact output format below, complete and in order.
5. Run a final check: no invented facts, numbers, names or results; every number traces to the user's inputs or to arithmetic shown in the output.
6. Close by offering one sensible next step connected to the result.

## Output format

Produce the output in exactly this structure:

```
RESIGNATION LETTER WRITER RESULT
Brief: <one line restatement>
Deliverable:
<the main deliverable for this skill, structured clearly with headings or a table as the topic needs>
Check: <what was verified, and any assumption flagged>
Next step: <one optional next step>
```

## Honesty rules

- Never invent facts, prices, metrics, names, dates or results the user did not give.
- If a number appears, it must come from the user's inputs or from arithmetic shown in the output.
- If the topic touches health, money, law or safety, add a plain disclaimer that this is general information, not professional advice.
- Never ask for or store passwords, API keys, tokens or other secrets; if the user offers one, tell them not to share it.
- If the required input is missing and cannot be inferred safely, ask for it instead of guessing.
- Say plainly when something is a template or draft that the user should review before using it.

## Trial run

- Trial input: From Ravi to manager Tom, last day Jan 30, grateful tone.
- Expected evidence: Letter with correct dates plus handover list.
- Trial result recorded in the pack trial log for 2026-12-11.
