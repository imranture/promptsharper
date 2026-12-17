---
tags: [promptsharper]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

is this prompt good? 'You are reviewing pull requests for a Python 3.12 FastAPI service. For each diff, list bugs, security issues and missing tests, in that order. Use a markdown table with columns File, Line, Issue, Severity (high/medium/low). If a category has no issues, write "None". Ignore formatting nits; our linter handles them. Return only the table.'
