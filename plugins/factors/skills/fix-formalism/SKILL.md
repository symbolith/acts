---
name: fix-formalism
description: Fold a lesson back into the Factors Machine Formalism (20260518150627.md) after the user explains something it got wrong or unclear: fix the imprecise text, or add a Remark if the point is correct but surprising. Use on "capture the lesson", "extract the lesson", "add a remark", after correcting a misreading of the math, on "finish the formalism", "improve the formalism", "fix the formalism", on any claim about a formalism concept, such as "a factor is", "an act is", "the formalism should", or before proposing any change to the formalism.
argument-hint: [--dry-run] (default proposes then applies on approval)
allowed-tools: Read, Edit, Bash, Grep, Glob, Agent, AskUserQuestion
---

# Capture a Factors Machine Formalism lesson

The lesson is the gap between what you read in `file:./exogram/20260518150627.md:1:1`
and what the user just corrected. A claim the user repeats is settled: stop arguing, but only an explicit go on the verbatim edit permits writing.
Operate on THIS conversation; do not fork it.
First read Premise Writing the formalism (`factors/exogram/01M3MDCW62YHXPX8TK4AB47QJY.md`);
its rule 1 binds: read the canon, grep nothing else. Read STYLE live, do not restate it.

## Decide

The formalism stays lean. Precision is free; commentary accretes. So default to
the fix; a Remark is the rare exception, only when the text is already exact.

> Reading ONLY the formalism, would a careful reader have made the same mistake?

- Yes -> **fix** the imprecise/wrong/ambiguous Definition, Formula, Gloss, or
  Rule. Reword in place; net length should not grow.
- No, the text was exact but the consequence is genuinely surprising -> a
  **Remark** (STYLE `>` element). First extend an existing nearby Remark; add a
  new one only if none fits. Never restate what the fixed text already implies.
- It belongs in another canon note (listed in Index Canon; Premise Writing the
  formalism (`factors/exogram/01M3MDCW62YHXPX8TK4AB47QJY.md`) names their roles)
  or to the oracle, the two questions authorize and admit -> do not
  touch the formalism; say where it goes and stop. A vocabulary lesson goes to
  the ontology type and property notes, never to the Ontology Factors body (it
  is derived from them); the state and step summaries only restate the
  formalism, so a summary divergence is fixed there, not here.

Both may apply, but add nothing the fix already settles.

## Do

1. State the lesson in one line: what you misread, the reading the user gave, and the rule that lacks it. A defect you found yourself is no lesson; not crisp, or a rule already covers it -> ask.
2. Draft the exact edit, swept over every site it touches, conforming to STYLE's
   All constraints and to NO USE BEFORE DEFINE.
3. Show the `file:./exogram/20260518150627.md:LINE:COL` site and the verbatim change;
   every moved line included, never an outline; get approval. `--dry-run` stops here.
4. Apply by the Edit rule of Premise Writing the formalism, never the dataview-serializer blocks.
   If the file changed since approval, re-read and show the edit again.
5. Set `vetting: unread` in the note's frontmatter and STOP. Do not validate
   the change yourself; the user validates and sets `vetting: read`.

Report: lesson, classification, site, edit, result (`captured` / `dry-run` /
`out of scope`).
