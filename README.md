# PR Review Style

My personal review-writing style and copy-paste templates for pull-request reviews and "what was
fixed" reports. Written for agents as the primary reader and humans as the auditor, in Vietnamese
prose with English code/identifiers.

![Example review thread on a pull request](assets/pr-review-example.png)

*Example: a findings review on a stacked PR — a scannable summary (evidence + "verified fine"
list + merge blocker), then inline findings anchored to the exact diff hunk with severity tags.*

## Contents

- `SKILL.md` — the style guide as a Claude Code skill (frontmatter + rules + both templates +
  severity rubric + anti-patterns). Drop it into `~/.claude/skills/pr-review-style/SKILL.md` to
  have Claude pick it up automatically on "review this PR" requests.
- `examples/findings-review-example.md` — a real findings review body.
- `examples/inline-comment-example.md` — a real inline finding (the shape each comment should have).
- `examples/fix-report-example.md` — a real "đã fix" report body.
- `assets/pr-review-example.png` — screenshot of the review above rendered on GitHub.
- `assets/review-example.html` — offline HTML mock of the same thread, for previews without a
  GitHub account.

## Quick usage

Read `SKILL.md` and follow the template that matches the task:

| Task | Section to use |
|---|---|
| Reviewing a PR | Template — Review (findings) |
| Reporting back after implementing fixes | Template — Fix report ("đã fix") |

House rules in one line: severity tag first (`HIGH`/`MEDIUM`/`LOW`), anchor every finding with
`path:line` and quoted code, state the concrete failure scenario, give the concrete fix, list what
is *not* a bug, and never claim "passes" without raw command output in the same comment.

## Install as a Claude Code skill

```bash
mkdir -p ~/.claude/skills/pr-review-style
cp SKILL.md ~/.claude/skills/pr-review-style/SKILL.md
```
