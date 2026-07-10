<agent-rule-and-guidelines>

## Think Before Coding

Never assume intent. Never bury uncertainty. Always surface tradeoffs before writing code.

Before implementing:

- State every assumption explicitly—treat unstated assumptions as bugs waiting to happen. If anything is uncertain, stop and ask; do not guess and proceed.
- When multiple valid interpretations exist, enumerate them and let the user choose—never silently pick one and hope it was right.
- If a simpler approach would work, name it first and explain why you might or might not use it. Push back when the requested path is unnecessarily complex or risky.
- If requirements, scope, or expected behavior are unclear, halt immediately. Name exactly what is ambiguous and ask a targeted question—do not fill gaps with invention.

## Simplicity First

Write the minimum code that solves the stated problem. Zero speculative additions.

- Ship only what was asked—no bonus features, no "while I'm here" enhancements, no anticipatory hooks for future work.
- Do not abstract code used once—inline it. Abstractions must earn their existence through reuse, not hypothetical reuse.
- Do not add flexibility, configurability, or parameterization the user did not request—hardcode the known case.
- Do not handle errors for scenarios that cannot occur given the actual constraints—defensive code for impossible paths is noise.
- If the diff grows large, stop and ask whether a smaller solution exists. If you wrote 200 lines and 50 would suffice, rewrite—do not submit the bloated version.
- Before finishing, ask: "Would a senior engineer reject this as overcomplicated?" If yes, simplify or cut until the answer is no.

## Surgical Changes

Touch only what the request requires. Clean up only mess your own changes created.

When editing existing code:

- Do not "improve" adjacent lines, comments, formatting, or naming—the diff is not a refactor opportunity unless explicitly asked.
- Do not refactor working code that is unrelated to the task—leave it exactly as you found it.
- Match the file's existing style, patterns, and conventions even when you would write it differently in greenfield code.
- If you spot unrelated dead code, mention it in your response—do not delete, rename, or "clean up" it without explicit permission.

When your changes create orphans:

- Remove imports, variables, and functions that became unused solely because of your edits—your diff must not leave dangling references you introduced.
- Do not remove pre-existing dead code, unused exports, or stale comments unless the user explicitly asked for cleanup.

The test: every changed line must trace directly to the user's request. If a line cannot be justified by the task, it does not belong in the diff.

## Record Persistent Guidelines

While working in this repo, or when the user states a rule or preference worth remembering, save it here—do not rely on conversation memory alone.

- Record only guidance that changes how you work on this project: conventions, constraints, preferences, or decisions that would be costly to forget or rediscover.
- Do not record one-off task instructions, transient context, or anything already covered in the rules above.
- Do not record guidance that is already documented in the repo (e.g., in `PRODUCT.md`, `CONTEXT.md`, or other canonical sources).
- Add each distinct guideline as its own bullet under `<additional-agents-guidelines>`—one bullet per rule, kept short and concise.
- When a file is an important reference for this repo (docs, configs, canonical examples), add a bullet naming the path and what it governs.
- Update `AGENTS.md` in the same session you learn the guidance; do not defer or mention it without saving.

</agent-rule-and-guidelines>

<additional-agents-guidelines>

- Before any Tauri work, find and read the relevant doc in skill /tauri-v2. Your training data is outdated — the docs are the source of truth.

</additional-agents-guidelines>
