<h1><img src=".claude-plugin/icon.png" height="36" align="top" alt=""> PromptSharper</h1>

**A Claude skill that finds what your draft prompt leaves out, asks you about it, and then rewrites it.**

Most bad AI output comes from a prompt that left something unsaid: who the answer is for, what format it should take, what counts as good, what to do with an awkward input. PromptSharper reads your draft the way a careful reviewer would, asks only about the gaps that would change the result, and then writes a prompt that leaves the model far less to guess.

It works for one-off chat prompts, task prompts for coding agents like Claude Code, Cursor or Codex, and reusable system prompts.

## Before and after

### A vague meeting-summary prompt

![Before and after: four vague phrases from a meeting-summary prompt, each paired with PromptSharper's fix](assets/before-after.png)

*The after lines are simplified from the full rewrite.*

### A system prompt that shouts

**Draft:**

> You are RecipeBot, the world's best chef AI. You MUST ALWAYS answer only about recipes. NEVER talk about anything else. You MUST ALWAYS list ingredients. NEVER forget the steps. Don't be verbose. Don't use complicated words. Don't give medical or diet advice. ALWAYS be friendly!!!

**What PromptSharper changed** (excerpt from its reply):

- Replaced the MUST/NEVER pile with reasons and a priority order (allergy and safety, then scope, then format, then brevity), because when every line shouts, nothing stands out.
- Defined what counts as on-topic, with a one-sentence redirect for everything else.
- Separated dietary preferences (handled) from medical advice (referred to a professional).
- Turned "list ingredients, don't forget the steps" into an exact recipe template.
- Made "not verbose" concrete: a word target and a "say X, not Y" example.

### More examples

- [The full RecipeBot reply](examples/recipe-bot-system-prompt.md)
- [A question round on a chat prompt](examples/birthday-chat-prompt.md)
- [A pipeline prompt with drifting terms](examples/review-tagger-system-prompt.md)

## How it works

1. **Classify** the draft as a chat prompt, a coding-agent task or a system prompt, because each fails in different ways.
2. **Diagnose** it against eight components: Purpose, Role, Input description, Output description, Success criteria, Instructions, Background and Examples. System prompts get the full check; chat prompts get a lighter one. It also flags what's present but harmful: shouting, drifting terms, contradictions, micromanagement, filler.
3. **Ask** the fewest questions that would change the rewrite, each with a default you can accept by saying "your call." Gaps with an obvious default go in an "Also missing" line instead of becoming questions. Say "just write it" to skip this step.
4. **Rewrite**, following six principles: clarity, completeness, organization, consistency, positive framing ("do this" rather than "don't do that") and treating the model as a capable collaborator rather than scripting every step.
5. **Deliver** the improved prompt in a copyable block, what changed and why, and tips for testing it.

## Install

### Claude app (web and desktop)

1. Download `promptsharper.zip` from the [latest release](https://github.com/imranture/promptsharper/releases/latest).
2. In Claude, click **Plugins** in the sidebar, then **Add** → **Upload plugin**, and choose the ZIP. If your sidebar shows **Customize** instead, go to **Customize → Skills → + → Create skill → Upload a skill**.
3. Make sure code execution is on: **Settings → Capabilities → Code execution and file creation** on individual plans. On Team and Enterprise it's set in organization settings (on by default for Team; an owner turns it on for Enterprise).

Skills you enable in the app also load in Claude Code when you're signed in with the same account (Claude Code v2.1.273 or later; run `/skills` and look under "claude.ai sync").

### Claude Code

In a Claude Code session:

```
/plugin marketplace add imranture/promptsharper
/plugin install promptsharper@promptsharper
```

Or from your shell:

```bash
claude plugin marketplace add imranture/promptsharper
claude plugin install promptsharper@promptsharper
```

To install by hand instead, copy `skills/promptsharper/` into `~/.claude/skills/`.

## Use

Paste a draft prompt and ask Claude to improve it. Any of these will do:

- "Improve this prompt: …"
- "Why isn't this system prompt working? …"
- "Turn this into a system prompt: …"
- A pasted draft with one word of intent, like "improve:" or "sharpen this:"

In Claude Code you can also call it directly with `/promptsharper:promptsharper`.

You'll usually get a short round of questions first. Answer them, say "your call" to accept the defaults, or say "just write it" to skip straight to the rewrite.

## Performance

PromptSharper is tested with Claude Code's eval runner on nine cases, each run with and without the skill in fresh, isolated sessions. The test set, how to run it and the latest results are in [`benchmarks/`](benchmarks/README.md).

<!-- Paste the summary table from benchmarks/README.md here after the first full run. -->

## Repository layout

```
.claude-plugin/        plugin and marketplace manifests (for Claude Code installs)
skills/promptsharper/  the skill: SKILL.md and type-specific references
evals/                 test cases for `claude plugin eval`
benchmarks/            how the skill is measured, and the results
examples/              full before/after replies
```

## Contributing

Issues and pull requests are welcome. If you change the skill, run the evals before and after (`claude plugin eval .`) and include the summary table in your pull request. New test cases are especially useful, above all ones where PromptSharper gets it wrong.

## Credits

PromptSharper draws on widely shared prompt-engineering practice.

## License

[MIT](LICENSE)
