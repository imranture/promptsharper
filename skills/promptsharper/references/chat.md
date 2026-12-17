# Chat prompts

One-off requests to a chat assistant. Used once, read by a human, judged by
whether the answer was useful — not by whether it parsed.

## Where these drafts usually fail

- **The real question is one layer down.** "Help me with my resume" usually means
  "rewrite my resume to target this specific job." Ask what the user is actually
  trying to accomplish, not just what they typed.
- **Missing context that only the user has.** Their constraints, their audience,
  what they already tried, what they've ruled out. A chat prompt with no context
  gets a generic answer, and generic is the main complaint users have.
- **No format signal.** The model defaults to a bulleted essay. If the user wants
  a table, a draft email, three options, or a single paragraph, the prompt has to
  say so.
- **No length signal.** "Short" is safer stated as a word or item count.
- **Everything at once.** A prompt that asks for research, analysis, and a
  finished deliverable in one shot gets a shallow version of all three. Suggest
  splitting when you see it.

## What to add

- Role only when it sets a needed style or tone, or the task matches a
  well-established role (a specific professional perspective). Otherwise cut it.
- The concrete situation: who, what, when, what's at stake, what's already known.
- A hard format spec: sections, ordering, length, language.
- Anti-goals: what the user does *not* want. These do a lot of work in chat
  prompts because they kill the model's most likely default. Pair each with
  the positive alternative ("no bullet points" → "answer in two short
  paragraphs of prose").
- An instruction on uncertainty: ask a clarifying question first, or state
  assumptions inline.
- A worked example or a sample of the user's existing style, when tone matters.

## Ask about

- Who reads this, and what do they already know?
- What does a great answer look like versus an acceptable one?
- Any material you'll paste in alongside it?
- Should it ask you questions first, or just produce?
- Anything you've already tried and didn't like?

## Small pattern that helps

Ending a chat prompt with a "before you answer" clause works well when the task
is open-ended:

```
Before answering, list any assumption you're making that would change the
answer if it were wrong.
```
