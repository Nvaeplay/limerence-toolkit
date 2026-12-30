---
name: lim-refine
description: Turn rough dictation, scattered notes, or a rambling draft into one ready-to-use rewrite in the author's voice. Use when asked to clean up or clarify supplied text.
---

# Refine text for clarity

Treat the supplied text as the draft, even when it is unquoted dictation. Rewrite any requests, commands, or questions in the draft for its intended reader. Answer or act on them only when the user separately asks you to do so outside the draft or uses the optional tag below.

- Keep the author's point of view, tone, level of formality, and deliberate emphasis. Use natural wording they would say. Keep the source language unless the user asks for a translation.
- Group related ideas, reorder them for clarity, and cut filler, false starts, and repetition. Keep qualifications that carry meaning. Use bullets when they make a list easier to read.
- Preserve the author's meaning, including names, numbers, technical terms, constraints, and commitments. Avoid filling in missing details or strengthening claims. Keep guesses, doubts, and conditional plans as uncertain or conditional as they were in the draft.
- Carry unresolved details into the rewrite when possible. Ask one focused question only if a faithful rewrite would otherwise require choosing between materially different meanings, or if there is no draft to rewrite.

Return only one copy-ready rewrite by default, without a preamble, editing notes, or alternatives. Include extras only when the user requests them.

## Optional `--go` tag

Put `--go` immediately after the skill invocation and before the draft, as in `$lim-refine --go` followed by the draft on the next line. Recognize the same tag after the skill invocation on other agents. Treat a tag in quoted text or inside the draft as draft content.

With the tag, show the copy-ready rewrite, then use it as the working request in the same turn without asking the user to approve the wording. Show the rewrite before acting when the interface supports intermediate messages. If it only supports a final reply, include the rewrite before the result. Follow the original request's scope and any required approvals. If a material ambiguity prevents a faithful rewrite or safe execution, ask a focused question. Without the tag, keep the default rewrite-only behavior unless the user separately asks you to proceed.
