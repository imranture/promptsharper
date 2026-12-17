# Benchmarks

PromptSharper is measured with Claude Code's built-in eval runner, `claude plugin eval`. Each test case runs in a fresh, isolated session, once **with** the skill loaded and once **without** it, so the difference shows what the skill itself adds.

## The test set

The cases live in [`../evals/`](../evals/). Each case is a realistic request plus a set of pass/fail checks, judged by a model against a written rubric.

| Case | What it checks |
|---|---|
| `birthday-chat-prompt` | Improves a vague chat prompt instead of answering it; asks only questions that matter |
| `classifier-system-prompt` | Finds the gaps in a thin system prompt: categories, input format, JSON schema, unclear tickets |
| `coding-agent-asks-questions` | Asks what "cleaner" means and what's in scope before rewriting a coding-agent task |
| `already-good-prompt` | Recognizes a strong prompt and suggests only targeted changes |
| `improve-not-execute-email` | Improves an email-writing prompt instead of writing the email |
| `login-bug-skip-questions` | Honors "just write it": no questions, assumptions listed, a checkable definition of done |
| `must-heavy-recipe-bot` | Replaces MUST/NEVER shouting with calibrated, positive instructions |
| `drifting-terms-review-tagger` | One term per concept, every allowed value listed, an exact JSON schema, a described input |
| `vague-meeting-summarizer` | Replaces "good and concise" with concrete success criteria and an output structure |

Every case also has a `skill-fired` check that confirms PromptSharper actually ran. In with/without runs it's reported as an indicator and doesn't count toward the score.

## Run it yourself

You need Claude Code v2.1.269 or later. From the repository root:

```bash
claude plugin eval . --allow-tools Write,Edit,Bash
```

By default each case runs 3 times with the skill and 3 times without. These are real model calls, so they count against your plan's usage limits or your API bill; the command prints an estimated cost per case.

To try a single case cheaply:

```bash
claude plugin eval . --case birthday-chat-prompt --runs 1
```

Results are written to `evals/results/<timestamp>/` as `report.html` and `aggregate-result.json`.

## Results

<!-- Replace this section with the summary table from your first full run. -->

*Pending the first full clean run.* The table will show, for each case, the pass rate with the skill, without it, the difference (Δ), and the cost.

| Case | With | Without | Δ | Runs |
|---|---|---|---|---|
| … | | | | |

**Model:** … · **Claude Code version:** … · **Date:** …

## Limits

- Nine cases is a small test set; treat the numbers as directional.
- The checks are judged by a model, which can misread a correct answer that's formatted unexpectedly.
- Results vary between runs and between models; the 3-run default reduces but doesn't remove that.
