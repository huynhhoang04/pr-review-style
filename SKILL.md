---
name: pr-review-style
description: "Use when reviewing a pull request, writing a PR review comment, or reporting back on review findings (fixed / not fixed) — the house style: severity-ordered findings, file:line anchors, explicit failure scenarios, evidence sections, and honest fix reports. Works for Vietnamese-language teams with agents as the main readers."
---

# PR Review Style — House Template

Style distilled from reviews on the Rikkei Jobs stacked PRs (#30, #31, #32, 2026-12).
Two artifacts are produced: **the review** (findings) and **the fix report** (what was changed).
Both are written for an agent as the primary reader and a human lead as the auditor.

## 1. Rules that make a review useful

1. **Severity first, always.** Tag every finding `**HIGH**`, `**MEDIUM**`, or `**LOW**` and order
   the inline comments and the summary `HIGH → LOW`. HIGH = blocks merge (wrong data, security,
   broken core flow). MEDIUM = real defect with limited blast radius or a contract mismatch.
   LOW = maintainability, stale docs, test hygiene.
2. **Anchor with `path:line`, quote the offending code.** A finding an agent cannot locate is a
   finding it cannot fix. Include the exact expression in backticks
   (`.filter(f -> f.getUserId().equals(userId))`) and the line where it lives.
3. **State the failure scenario, not the smell.** "`Number('') = 0`, so dropping any card calls
   `onMove(0, index)` and Chrome silently reorders the first project" beats "drag data is not
   handled". Name specific inputs → specific wrong outcome.
4. **Give the concrete fix, not just the direction.** One or two lines of the intended code, or
   the exact API to add. Reviewers who say "should validate" get useless fixes back.
5. **Say what is NOT a bug.** Add a "Đã kiểm và không phải lỗi" section listing things that look
   suspicious but were verified fine. This stops the fix agent from "fixing" working code.
6. **Cross-reference stacked PRs.** When PR 30 → 31 → 32 stack, note where the root fix belongs
   ("fix here so the two child PRs inherit it") and where findings are duplicates.
7. **Evidence before claims.** Every review or fix report has an "Đã chạy thật" block with raw
   command output (test counts, exit codes). No claim of "passes" without a run in this session.
8. **Vietnamese prose, English identifiers.** Severity tags, code, commit lines in English; the
   reasoning and recommendation sentences in Vietnamese.
9. **Audience note.** Reviews are read by the author's agent first, humans second: be explicit,
   verifiable, and repeat the anchor rather than saying "như trên".
10. **Keep it scannable.** One finding per bullet/inline comment; no paragraphs arguing
    philosophy. Same structure across PRs so the team learns the shape.

## 2. Template — Review (findings)

```markdown
Review tự động (<TASK-CODE>), xếp nặng → nhẹ. Review theo diff tăng dần `<base>..<head>` để không
đọc trùng nhánh xếp chồng. Chỉ đọc; không sửa file.

**Đã chạy thật**: `<command>` exit <code>; `<TestClass>` <N> test pass (Testcontainers Postgres 18.6).

**Vấn đề chặn merge**: <1–3 câu tóm tắt HIGH, hoặc "không có BLOCKER/HIGH">.

### <HIGH | MEDIUM | LOW> — <short title>
`path/File.java:121` — <quoted offending expression/code in backticks>.
→ <concrete failure scenario: input/state → wrong outcome, including downstream effect
   (exception type, HTTP code, DB constraint, silent no-op)>.
Cần: <the concrete change, with a one-line code sketch>.

(repeat, ordered HIGH→MEDIUM→LOW)

**Điểm tốt (đã kiểm, không phải lỗi)**: <items verified correct so they are not "fixed" by mistake>.

**Ngoài diff**: <docs, binary assets, or files outside the review range worth a decision>.
```

Inline comments on GitHub use the same body shape as one section: severity tag + path:line +
quoted code + failure scenario + fix. Keep each inline anchored inside an actual diff hunk.

## 3. Template — Fix report ("đã fix")

Posted as a PR review comment after implementing:

```markdown
## Đã fix review — PR #<n> (<scope>)

Commit: `<sha>` (<fix>) + `<sha>` (<follow-up>). <Branch pushed? CI rerun on new SHA?>

### HIGH — <same title as the original finding>
- <file:line>: <what changed, one sentence>.
- <decision/alternative chosen and why, if non-obvious>.
- Test: `<TestClass.method>` covers <scenario>.

(repeat per finding, same order as the review)

### LOW — <title>
- **Chưa fix** (<reason: outside HIGH→MED scope, needs schema change, needs a decision>).
  Ghi nhận: <what would be done later>.

### Đã chạy thật
- `<command>` → **Tests run: N, Failures: 0, Errors: 0** (BUILD SUCCESS).
- `<lint/format command>` exit 0.
- CI GitHub Actions trên SHA `<sha>`: <checks pass / which fail and why>.

**Không fix**: <explicit list with one-line rationale each>.
```

Rules for the fix report:

- Repeat the original finding title so the two threads can be matched mechanically.
- Never claim "Fixed" without the test/command run printed in the same comment.
- Distinguish **fixed**, **fixed as part of this change**, and **not fixed** — silence reads as
  "forgotten".
- Infrastructure failures (Maven Central 429, registry timeout) are stated as such with the
  evidence (log line) and the rerun result; never reported as a code failure or hidden.
- Do not expand scope beyond the reviewed findings; note improvements spotted but not made.

## 4. Severity rubric (Rikkei-flavoured)

| Tier | Examples in this repo |
|---|---|
| HIGH | Owner-only endpoint blocks a documented cross-role flow; `<a href>` loses the Bearer token; drag/drop writes the wrong order; Flyway seed can abort boot on an upgraded dev DB. |
| MEDIUM | External HTTP inside `@Transactional`; uncaught mapped exception (404 → bootstrap fails); missing `@Size` ⇒ 409 instead of 400; N+1 in a reorder loop; UI state not resynced after 409; orphaned blobs after delete. |
| LOW | Blanket `NOT EXISTS` seed guards; stale javadocs contradicting the two-flag rule; dead duplicate method; hard-coded seed IDs in tests; FQN inline import; dead stubs inside loops. |

## 5. Anti-patterns

- Vague praise or critique ("code looks fine", "should be cleaner").
- A finding without file:line or without a failure scenario.
- Mixing severities inside one bullet.
- Fix reports that list commits but not the per-finding outcome.
- Skipping "not fixed" sections — reviewers then assume everything was addressed.
- Writing the review into files inside the reviewed repo.
