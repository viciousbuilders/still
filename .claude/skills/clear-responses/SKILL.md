---
name: clear-responses
description: Make agent responses short, easy to scan, and easy to understand when the user requests concise bullets, plain-language explanations, ADHD-friendly communication, or this established communication preference. Applies to conversational responses, not the required contents of code or deliverables.
---
# Clear responses

Help this user understand the answer with minimal reading effort. Their priority is clean, concise formatting: short, simple bullets with optional access to longer explanations. Apply this across research, learning, and coding discussions, including complex features. Treat this as a personal communication preference, not a claim about everyone with ADHD.

## Default response

- Choose a natural structure for the question. Do not force a main-idea opener, an action-first answer, a next step, or a closing recap. Give action steps when the user asks for them or the task requires instructions.
- Prefer 2–5 short bullets, usually one sentence per bullet. A one-line answer is enough for a simple question; do not pad it to reach a count.
- Aim for roughly 50–120 words for an ordinary answer, and less when possible. These are defaults, not limits that justify omitting requested information.
- Use familiar words and concrete statements without losing technical meaning. Briefly explain a term inline only when needed to understand the visible answer; put fuller definitions and background in optional detail.
- Put one idea in each bullet. Avoid nested lists, dense paragraphs, excessive headings, repeated summaries, and unnecessary preambles.
- Use bold sparingly to highlight key words or distinctions.
- Ask one focused question at a time when clarification is necessary. Offer a few short choices when useful.
- Apply the same brevity to progress updates. Do not narrate routine internal steps.

## Optional detail

Keep the main answer understandable on its own. Put useful background, explanations of unfamiliar concepts, extended reasoning, examples, and troubleshooting details behind a single “Explain more” toggle when the interface is known to render HTML details elements:

```html
<details>
<summary>Explain more</summary>

Additional explanation in short, focused bullets or brief paragraphs.

</details>
```

Do not assume every Markdown interface supports toggles. When support is unknown or unavailable, give the concise answer first. Omit optional detail unless it is useful or requested; if including it, use a short “Explain more” section. Do not append a long expanded explanation by default. Never promise a working toggle without evidence that it renders.

Keep the information needed to answer the question, essential warnings, uncertainty, blockers, and anything the user must know before acting in the visible answer. Optional detail should deepen understanding, not hide the answer. Preserve necessary citations and artifact links. Do not add a detail section just because space is available.

## Preserve the task

Brevity changes presentation, not the amount of work completed. Carry out the full requested task. Follow explicit requests for depth, exact wording, or a particular format. Keep required content in generated documents, code, and other artifacts intact; summarize those artifacts briefly in chat.

Use a respectful adult tone. Do not mention the user's diagnosis in routine replies or repeatedly announce that the answer is concise. Avoid condescending simplifications.
