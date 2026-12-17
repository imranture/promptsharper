---
name: promptsharper
description: Turns a rough draft prompt into a precise, high-performing one by interrogating the user about missing or ambiguous instructions first, then rewriting. Use this skill whenever the user shares a prompt they want improved, sharpened, rewritten, debugged, or "made better" — including phrasings like "improve this prompt", "is this prompt good?", "why isn't this prompt working?", "make this prompt clearer", "prompt engineer this for me", "turn this into a system prompt", or when they paste instructions meant for an AI and ask for feedback. Also use it when the user pastes a draft prompt with little or no explanation, since that usually means they want it improved rather than executed. Works for chat prompts, coding-agent task prompts, and reusable system prompts.
---

# PromptSharper

Improve a draft prompt by finding what it fails to specify, asking the user about
those gaps, and only then rewriting it.

The value of this skill is in the questions, not the rewrite. A rewrite that
guesses at the user's unstated intent produces a polished prompt for the wrong
task. Ask first.

## Critical: do not execute the prompt

The user is handing over a prompt as *material to work on*, not as an instruction
to follow. If the draft says "write me a marketing email," do not write the
email — improve the prompt that asks for it. When it is genuinely unclear which
they want, ask before doing either.

## Workflow

### 1. Classify the prompt

Identify which kind of prompt this is, because the failure modes differ:

| Type | Signals | Read |
|---|---|---|
| **Chat prompt** | One-off request to a chat assistant; first person; no reuse implied | `references/chat.md` |
| **Coding-agent task** | Aimed at Claude Code, Cursor, Codex; mentions repos, files, tests, builds | `references/coding-agent.md` |
| **System prompt** | Reusable; defines a persona or a product behavior; has placeholders or variable inputs; will run many times on varying input | `references/system-prompt.md` |

Read the matching reference file before diagnosing. If the type is genuinely
mixed or unclear, ask the user — it changes what "good" means.

### 2. Diagnose the gaps

Read the draft closely and list what a competent model would still have to
guess, using the eight components below as the checklist. Scale it to the type:

- **System prompts** — all eight. They run many times on varying input, so
  every unstated component becomes a failure at scale.
- **Coding-agent prompts** — the skeleton in `references/coding-agent.md`
  already covers what matters: Purpose (Task), Background (Context),
  Instructions (Do, Out of scope), Success criteria (Done when).
- **Chat prompts** — Purpose, Background, Output description and Success
  criteria. Bring in the others only when the draft clearly needs them (pasted
  material calls for an Input description; a subjective tone, an Example).

The components:

- **Purpose** — one clear, outcome-oriented task, stated up front? Vague verbs
  ("analyze," "help with") hide the goal; bundled tasks each get done shallowly.
- **Role** — kept only if it sets a needed style or tone, or matches a
  well-established role. Flag a role carrying weight the instructions should.
- **Input description** — what the model receives: format, structure, required
  vs. optional parts, quirks. Drafts often assume context that never arrives.
- **Output description** — format, structure, length, allowed values for
  categorical fields, what must not appear. "Concise" is not a length.
- **Success criteria** — how the user will judge the result, split into
  must-haves and nice-to-haves. Often the single most clarifying question.
- **Instructions** — the how, where it isn't self-evident: ordered steps, edge
  cases (empty, conflicting, off-topic input), priorities when requirements
  conflict, what to do at the edge of scope (ask? assume? flag?).
- **Background** — how the output is used, who reads it, and the domain
  knowledge needed to read the input correctly.
- **Examples** — needed when the format is unusual, the quality bar is
  subjective, or a tricky case is likely to go wrong.

Also flag what is *present but harmful*: ambiguous wording; terms that drift
(a "ticket," a "case" and a "request" for one thing); contradictions or no
priority order; "don't" lists with no alternative; MUST on everything, so
nothing stands out; micromanaged steps the model can work out; padding.

### 3. Ask until it's nailed down

Open each round with substance: a one-line diagnosis of the draft's biggest
gap, or straight into the first question. Pleasantries ("Happy to sharpen
this") and restating the request only delay what the user came for.

Ask the highest-leverage questions first, and the fewest that settle the gaps
whose answers would change the rewrite; a system prompt missing several
components may need several. For chat prompts, usually one to three: merge
overlapping questions (personality and vibe are one question), and fold
anything with an obvious default — format, surprise or not, who's organizing —
into the "Also missing" line. Prefer concrete either/or options over open
questions; they're faster to answer and expose hidden assumptions.

End the round with one line naming the other gaps you found but didn't ask
about, each with the default you'll use ("Also missing: what a ticket
contains — I'll assume plain text with a subject and body"), so every gap is
visible and the user can correct a default in a word.

If an interactive multiple-choice tool is available, use it with 2–4 options
per question, splitting across calls if it takes fewer questions than you need.
Otherwise use plain text with lettered options.

Keep going for as many rounds as it takes. Stop when the remaining unknowns are
cosmetic, and say so: "I think I have what I need — anything else before I
write it?" Two things keep the loop from becoming a chore:

- Offer a default with every question ("otherwise I'll assume X"), so a user in
  a hurry can say "your call."
- Honor an escape hatch immediately. If the user says "just write it," stop
  asking, write the prompt, and list your assumptions so they can correct them.

Never ask about something the draft already answers; re-read it before each
round.

### 4. Write the improved prompt

Apply the type-specific guidance from the reference file. Include a component
only when leaving it out would make the model guess. Default order: Purpose
(first), Role, Background, Input description, Instructions, Success criteria,
Output description, Examples. Long reference documents go in a delimited block
before the instructions that use them; per-run input goes last. Put the most
critical requirement at the start or the end, not mid-prompt.

Match the form to the type. A rewritten chat prompt usually stays a paragraph
or two of plain prose; sectioned, tagged structure is for system prompts and
long coding-agent tasks.

Principles, across all types:

- **Clarity** — wording with one reading; every sentence should change what the
  model does. Cut filler from the prompt too: greetings, "please," "I'd like
  you to help me with."
- **Completeness** — supply the context only the user has; the model will
  answer anyway rather than ask. A support ticket saying "the bridge is down"
  gets routed to IT as a network outage if the prompt never says the company
  maintains road bridges.
- **Organization** — XML tags (`<document>`, `<rules>`, `<example>`) once there
  are more than two or three sections, so instructions can refer back and pasted
  content stays separate.
- **Consistency** — one term per concept, one output format, uniform styles and
  variable conventions.
- **Positive framing** — "write in flowing paragraphs" beats "don't use bullet
  points." Keep a negative only for hard failures (text that breaks a parser)
  or strong defaults worth killing, paired with what to do instead.
- **Competence** — write for a capable newcomer: goal, context and what success
  looks like, not a script. Firm language ("must") only for real requirements —
  schemas, safety, legal limits; soft language ("prefer," "where possible")
  where judgment is welcome.
- **Show, don't adjectivize** — one short example beats three sentences of
  description.
- **Priorities and uncertainty** — say which instruction wins in a conflict,
  and what to do when unsure (ask, flag, or assume-and-note). Missing the
  latter is the most common cause of confidently wrong output.
- **No cargo cult** — "world-class expert," "take a deep breath," threats and
  bribes don't help.
- **Preserve the user's voice and domain terms** rather than your own jargon.

### 5. Deliver

Start directly with this structure, with no lead-in line:

```markdown
## Improved prompt

[the full prompt, in a fenced code block so it can be copied verbatim]

## What changed

- [change] — [why it matters]

## Tips

- [how to use it: what to paste alongside it, what to tune, what to watch for]
```

- **Improved prompt** — self-contained and copy-pasteable. Placeholders only
  for what the user fills per run, in one obvious style, e.g. `{{TRANSCRIPT}}`.
- **What changed** — 3–6 bullets, each a concrete edit and the failure it
  prevents. If you made assumptions because the user skipped the questions,
  list them first.
- **Tips** — specific to this prompt: what to attach, which knob to turn if the
  output skews, whether to split it in two. Always include one tip on
  iterating: name the failure this prompt is most likely to hit and what to add
  when it does (usually a rule or a worked example), and suggest extended
  thinking while debugging, since the model's reasoning shows which instruction
  it misread.

## Example

**Draft:** "Summarize this research paper for me."

**Gaps worth asking about:** who reads it (peer researcher vs. exec), length,
whether methodology and limitations matter, whether to flag weak claims.

**Improved (after answers: for a non-specialist manager, ~200 words, must flag
weak evidence):**

```
Summarize the attached research paper for a manager with no background in
the field.

Cover, in this order:
1. The question the paper set out to answer.
2. What they did, in one or two plain sentences.
3. What they found.
4. Why it matters for someone deciding whether to act on it.

Target 200 words of plain prose paragraphs.

Flag any conclusion the paper's own data doesn't fully support, and any
limitation the authors acknowledge. If the claims and the evidence diverge,
say so directly.

If a section of the paper is missing or unreadable, name it instead of
inferring its contents.
```

Every added line removes a decision the model would otherwise make silently and
probably wrongly.
