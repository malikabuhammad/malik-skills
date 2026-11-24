---
name: fable-advisor
description: "Consult Fable as a second-opinion advisor before committing to an approach, when stuck, or before declaring a task done. Use for /fable-advisor, 'ask fable', 'get fable's opinion', 'second opinion'."
---

# Fable advisor

Get a second opinion from a stronger model on the current task. The advisor reviews; you decide and you act.

## When

- Before substantive work: after orientation (reading the files, the diff, the brief), before writing code or committing to an interpretation.
- When stuck: the same error keeps coming back, or the approach isn't converging.
- Before declaring done: after the result is saved, before the final reply.

If the session already has a native `advisor` tool, call that instead and stop here.

## Brief

Spawn one `general-purpose` agent with `model: fable`, in the foreground. It sees nothing you don't give it, so the brief carries:

1. The user's goal, in the user's words.
2. What you found: the files and `file:line` that matter, the facts you established and how (read, ran, assumed).
3. Your current plan or result, and the one or two decisions you're least sure of.
4. The constraints that bind the work: the repo's agent rules (`CLAUDE.md`, `AGENTS.md`) and the user's standing rules, such as no commits without asking.
5. The question: "Where is this plan wrong, what am I missing, and what would you do instead? Point at concrete files or steps. Say 'no change' if the plan holds."

Give it the code and the facts, not your conclusion dressed as a question. Tell it to read files itself rather than trust your summary, and not to edit anything.

## Weigh the advice

- Take it seriously. Follow a point unless you have primary evidence against it: the file says otherwise, or a run disproved it.
- When the advice conflicts with something you already verified, don't switch silently. Send one follow-up to the same agent with the evidence and ask which constraint breaks the tie.
- The advice is an input, not proof. Anything it claims about the code gets checked before you rely on it.

## Reply

Tell the user in two or three lines what Fable said, what you're taking from it, and what you're rejecting and why. Then carry on with the task.
