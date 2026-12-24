# Changelog

Each entry names the version, the date, and the measured effect where one exists.

## 2.1.11, 2026-12-24

- Changed (PSC-MS fork): the reply rule on bold. A reply can now use bold for
  the few words that the reader must not miss. Before, all bold was banned.
  The document rule does not change: no bold lead-ins, no bold as emphasis.
- Changed (PSC-MS fork): the Stop hook no longer reports bold. A count cannot
  tell key words from decoration. The hook still reports em-dashes, slop
  words, openers, and closers.
- Known gap: `reader_check` in `evals/ste_lint.py` still counts bold in
  `visible_total`, so the reply benchmark scores bold on key words as a
  defect. The published README reply figures do not change.
- Tested: one run of `evals/run_reply_bench.py` on `claude-opus-5-6` at low
  effort, 8 replies for each condition. The replies held 58 bold spans with no
  skill, 0 with the old rule, and 15 with the new rule. The run files are not
  committed.

## 2.1.10, 2026-12-24

- Fixed (PSC-MS fork): the trailing_condition rule counted every sentence with
  an "if" or "when" after its start. Rule 5.4 covers commands only, so a
  statement such as "The alert closes when the change merges" was a false hit.
  The rule now counts a sentence only if it opens with a command verb from a
  fixed list. A command with a verb outside the list is not counted.
- Changed (PSC-MS fork): the README document table has the new scores for the
  same raw files: 1.3.0 goes from 2.11 to 1.98, and 2.0.0 from 1.70 to 1.57.
  The rows for no skill and 2.0.1 do not change. The results files under
  `evals/results/` keep the scores of the linter that made them.

## 2.1.9, 2026-12-16

- Fixed (PSC-MS fork): the list-item pattern in `sentences()` began with
  `^\s*`, so it also took the blank line above a list item. A label line with
  no full stop, such as "**Blast Radius:** Portal", then sat on one line with
  the item. So an item that began with "If" counted as a trailing condition.
  The pattern now stays on one line. The published numbers and the counts for
  the markdown files of this repository are the same as in 2.1.8.

## 2.1.8, 2026-12-16

- Fixed (PSC-MS fork): the synonym_rotation rule for check, verify, confirm,
  validate and ensure matched any word that began with one of them. So
  "checkout", "checkpoint" and "verifier" counted as a second verb. The rule
  now matches the verb forms only. The 30 markdown files of this repository
  give the same count as in 2.1.7.

## 2.1.7, 2026-12-07

- Fixed (PSC-MS fork): the linter kept too few newlines around a table, so
  every hit below a table had a line number that was too low. The PostToolUse
  hook then reported an old violation as text that the edit wrote, or missed a
  new one. The table and heading patterns now stay inside one line.
- Fixed (PSC-MS fork): a sentence_over_limit or trailing_condition hit in a
  list item now has the line of the item. It had the line of the sentence
  before it.

## 2.1.6, 2026-11-23

- Changed (PSC-MS fork): the PostToolUse hook sends its hits as a warning
  (additionalContext, exit 0), not as a blocking error (stderr, exit 2).

## 2.1.5, 2026-11-23

- Fixed (PSC-MS fork): the PostToolUse hook also runs after MultiEdit. The
  matcher was Write|Edit, so the hook never saw a MultiEdit.

## 2.1.4, 2026-11-23

- Changed (PSC-MS fork): the PostToolUse hook reports only the hits on the
  lines that the Write, Edit, or MultiEdit wrote. Old text is not reported.
- Fixed (PSC-MS fork): a fenced code block no longer moves the line numbers
  of the hits after it.

## 2.1.3, 2026-11-23

- Changed (PSC-MS fork): the spelling rule. Use British spelling, not
  American spelling.
- Added (PSC-MS fork): rule 1.15. Write dates in ISO 8601 form: 2026-09-01.

## 2.1.2, 2026-11-10

- Changed: the reply rule. A reply is prose by default. A label line, a list,
  or a table is legal when the content has that shape: separate blocks, three
  or more parallel items, steps in order, or a comparison across attributes.
  Bold stays banned.
- Changed: the Stop hook no longer reports headers and list items. It still
  reports bold, em-dashes, slop words, openers, and closers.
- Changed: `evals/run_reply_bench.py` defaults to `claude-sonnet-5-5`.
- Tested: the same reply rule ran once through `evals/run_reply_bench.py` on
  `claude-sonnet-5-5` at low effort, 2026-11-10, inside the 2.2.0 rule block.
  The replies used lists only for steps, options, or checks, and used no bold
  or headers. Two replies used a two-item list, which the rule does not allow.
  This release carries the 2.1.1 document rules, so that run is not a test of
  this exact prompt. Its files are not committed. No published README figure
  covers 2.1.2.
- Known gap: `reader_check` in `evals/ste_lint.py` still counts headers and
  list items in `visible_total`, so the reply benchmark scores a fitting list
  as a defect.

## 2.1.1, 2026-09-30

- Changed: removed wording in the skill that broke the skill's own rules. The
  12 document rules in SKILL.md lost their bold lead-ins. Rule 11 lost its
  "not X, but Y" title. The References list, the rule-catalog headings, and
  four cells in word-swaps.md lost their em-dashes. The rule content did not
  change.
- Removed: filler and claims with no source. SKILL.md lost "a tired
  mechanic", "Nothing else in this file is optional", and "Read them last,
  apply them first". use-cases.md lost "a stressed reader at 2 a.m." and "STE
  cuts the error rate and the cost". rule-catalog.md lost "The ones agents
  break are 1.7, 1.11, and 1.13". The SKILL.md example is now labeled "AI
  output" and not "real AI output", because no committed eval file holds it.
- Changed: the sentence "The same rule covers a fact, not just a word" in
  SKILL.md, `prompts/system-prompt.md`, and `output-styles/simple-english.md`
  now starts "Also name the host". The two mirrors stay byte-identical.
- No benchmark ran on this release. The published figures still describe
  2.0.1.

## 2.1.0, 2026-09-16

- Removed: the five-sentence cap on the reply. The rule is gone from SKILL.md,
  the output style, the system prompt, the self-check, the Stop hook, and the
  linter. Users reported that replies on multi-part questions came out as one
  paragraph. A rescore of the committed 2026-09-02 replies shows the cap was
  met in only 5 of 16 replies, and that the same replies had 18.9% of sentences
  over 25 words against 5.7% for release 2.0.0, which had no formatting rule.
  The cap did not hold and it did not shorten sentences. (#35)
- Changed: `reader_check()` no longer counts over-cap sentences in
  `visible_total`, because the skill no longer asks for five sentences. The
  published reply figure moves from 86% fewer visible defects (406 to 58) to
  95% fewer (218 to 11), recomputed from the same raw files by
  `python3 evals/check_numbers.py`. The counted classes are now em-dashes,
  bold, headers, and bullets. `sentences` is still reported, as a count and
  not a limit.

## 2.0.2, 2026-09-08

- Fixed: the PostToolUse hook message said "Run the self-check in SKILL.md
  before you deliver." At least one harness read that as an instruction to
  search the install folder for a file. It read this instead of running the
  check inside the skill already loaded. The message now names the change
  directly. (#31)

## 2.0.1, 2026-09-04 to 2026-09-06

- Rebuilt the skill around two registers, the document and the reply, after
  an audit found the old benchmark measured obedience to the linter, not what
  a reader sees. SKILL.md is 1,825 tokens. The 53-rule catalog moved to
  `references/rule-catalog.md`. Visible reply defects (over-cap sentences,
  em-dashes, bold, headers, bullets) fell from 406 to 58 pooled over 16
  replies on claude-sonnet-4-6. A blind judge preferred 2.0.1 over 2.0.0 in
  14 of 16 pairs. Full method: `evals/results/rebuild-2026-09-02/RESULTS.md`.
- Added `evals/check_numbers.py`, which recomputes every published number
  from the raw files and fails the build on a mismatch. Wired into CI.
- Fixed the Codex hook file collision: Claude Code auto-discovers
  `hooks/hooks.json` at the plugin root, so the Codex configuration moved to
  `.codex-plugin/hooks.json`.
- Fixed: table rows in Markdown were blanked whole by the linter, which
  exempted every cell inside them from every check. Each cell is now its own
  sentence unit.
- Fixed: the PostToolUse hook linted Claude's own memory and configuration
  files. It now skips the Claude configuration directory and any path a
  `SIMPLE_ENGLISH_LINT_EXCLUDE` glob names.
- Fixed: the `claude-opus-4-8` benchmark row (1.05 baseline) did not
  reproduce. Re-run with a clean baseline: 3.64. Old files moved to
  `evals/results/raw-superseded/`.
- Removed `references/checklist.md`. Nothing loaded it, and its content
  restated the self-check, the catalog, and the linter.
- Took the ASD-STE100 word-list extractor and the word-choice linter from a
  closed pull request, without the extracted word lists themselves: the
  standard forbids reproducing them without written authority from ASD. Users
  build the lists locally from their own copy of the free PDF, in
  `tools/ste-dictionary/`.
- Added claude-fable-5-1 and claude-fable-5 rows to the linter benchmark, and
  seven opencode model rows.

## 2.0.0, 2026-09-01

- Pivoted the default mode from strict ASD-STE100 enforcement to Plain: the
  same structural rules, plus rules for readers outside the field and a
  reply register, with Strict kept as a document-only overlay.
