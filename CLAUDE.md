# EzPCR — working conventions

Single-file offline tool: `PCR Narrative Builder v1.html` assembles a PCR narrative from a
worksheet (keyboard on the Mac, touch on a phone or tablet) for paste into emsCharts. `index.html` only redirects to it.
Design context: `PRODUCT.md` (product truth) and `DESIGN.md` (short map of the incumbent visual
system) are read by `/impeccable`; the full design text is `.impeccable/design-full.md`. A
`<style>` change that moves a token or rule updates both design files in the same PR.

## Source of truth and data-first editing
- The newest `PCR Narrative Standard DRAFT v*.md` is authoritative. Any wording, option, or
  structure change lands in the MD first; the builder's DOC then mirrors it exactly.
- The DOC is the one-line JSON on the line beginning `window.__DOC__ =` in the HTML. Never
  hand-edit it: parse with Python (`json.loads` between `=` and the trailing `;`), mutate,
  `json.dumps(obj, ensure_ascii=False, separators=(",", ":"))`, write back on the same
  line, and confirm it still parses. `STUB_DOC` below it is a dev fixture — ignore it.
- Never change field ids, line ids, block ids, or `carry` keys; escalation `carry` maps and
  `DEFAULTS` reference them.
- Version markers move together: MD title + filename, `#version-tag` in the HTML key-hint strip,
  `DOC.meta.source`. Record every ruling in MD §28 REVISION HISTORY with a date.

## Hard runtime rules
- No `localStorage` (sessionStorage drafts only), no network calls, no PHI persistence,
  light mode only, Firefox + Chrome on Alex's own Mac (no rig laptop), and a phone or tablet. `grep -c localStorage` must stay 0.
- ES5-style JS matching the file; keep everything in the single HTML file.

- Phone and tablet (ruling 2026-12-26, built in v0.44): the rules are in `.impeccable/design-full.md`,
  "Touch: phone and tablet". Same file, DOC and narrative text; the Mac layout must not change. Detect it by touch
  (`pointer: coarse`), not by width alone: half a Mac window is 640px wide too.

## Engine map (names, not line numbers)
- Assembly: `assemble` (claim pass: `claimRows` → `twinSuppression`; a line claims only while it prints; a copy is hidden only when another that prints states every answer in it, `twinStates`, matched by cue, so twins that ask one question need the same `q`; copies that each hold more both print and `noteChecks` asks; `onFormEdit` holds the row of a blank being typed into until `focusFieldNode` moves the cursor) → `assembleOnce` → `renderSection`
  → `renderLine` (gates: `lineEligible`, `lineHidden`, twin `ctx.suppressed`,
  `lineAccepted`) → `renderParts` / `renderFill` / `renderChoice` / `renderSum` /
  `renderAox`. `paragraphs()` buckets rows by `paraLayout(ctx)` (tokens `p1..p4`,
  `owner:<id>`, and `sec:<id>` for a shell section moved off on its own). Open items: `noteMissing` / `noteLineLevel` → `buildOpenIndex` →
  `openCounts` → `paintCopyLabel` / `doCopy`. `askCopy` puts Copy's question over the counts and holds the button's width: nothing in the foot may move while Copy asks.
- Worksheet: `renderWorksheet` → `shellSection` / `ownerBox` / `dispositionSection` →
  `renderUnit` → `unitWrap` + `lineRow` (+ `twinChip`) → `lineFields` / `partFields`
  (each entry carries `depth`) → `fieldNode` / `sumFieldNode`. Edits: `setValue`,
  `onFormEdit` (value edit), `structuralEdit` (full rerender).
- Undo: every save runs `noteStep`, which files the chart as it was (`chartText`) if it changed; `takeStep` puts one back. Draft state that is not charting goes in `NOT_STEPS`. Memory only, and `forgetSteps` on New call: a chart must never outlive its call. A text edit sets `ui.typing` first, so a burst of typing is one step.
- Return: `acceptField` → `advanceFrom` goes to the next unanswered question (`ws-idle` too); ⌘Return passes `toOpen` and stops only at open items. After it wraps, `ui.lap` keeps it to open items.
- Add menus: `toggleAddPopup` → `insideOf` (every findable text of a box, walked in the live DOC lists so level and age already suit it) → `hitsIn` (matches a word's start, questions first) → `goToHit` (box, sub-block and optional line open in one undo step, cursor on the question or the nearest one above it).
- Letters at a row of choices: `typeLetter` (match → highlight, one-letter option → pick, no match → `typeOther`). `keysFor` words each control's key hint; `paintKeys` colors its "↵ accept" (`takesSuggestion`: green while Return takes the proposal); `placeHint` puts it on the row or in the status bar. `fitPage` measures the bars into `--bar-h`, `--hint-h`, `--foot-h`, `--strip-h`.
- Draft state: `values`, `forks`, `esc`, `attested`, `naSections`, `disposition`,
  `hidden`, `showAnyway`, `parked`, `reworded`, `doses`, `catOwner` (the box the category brought in), `topOrder`, `lineOrder`, `paraOverrides`, `folded` (display only), `copiedText` / `uncopied` (`noteCopyState`; decide the close-tab warning). Indexes: `LINE_INDEX`,
  `TWIN_OF` (from `DOC.meta.twins`), `FORK_PARENT`, `PART_INDEX`.
- Touch: the "touch" section of the script and of the `<style>`. `TOUCH` is the live `pointer: coarse` query; `paintTouch` writes the foot bar, `touchTake` is Return, `rowMore` / `sectionTools` hold delete, move and undo, `noteHint` puts a hint too long for its blank under it, `fitKeyboard` lifts the bars over the phone keyboard (`--kb`) and `settleKeyboard` puts the row back on show, never on a scroll event (it would answer itself). Measure the page with `#page-foot`: in iPhone Safari `innerHeight` and `clientHeight` are both wrong at times, and only the Simulator or a phone shows it, not Chrome. Each button calls what the key calls: a new key action needs a button there.
- Child doses (age under 15): DOC marks them `child:true` (options; `adult:true` hides one from a child), `childHint`, `childNote`, `cond:"pediatric"`. `cond:"minor"` is a line offered only under 18 (`isMinor`). `context()` → `syncAgeChoices` sets the live `parts` / `c` / `options` / `hint` / `note` for the age, so those lists differ from the DOC JSON at runtime.
- Under 2 (`isBaby`, or `draft().newborn` until an age is typed): `BABY_BLANK` fields and A&Ox propose nothing.
- Chart level: `draft().level` is `medic` or `emt`. DOC tags a line, option, sub-block or disposition `level:"medic"` / `level:"emt"`; `emt:{...}` on a line or box holds its EMT wording (same line id; what it omits is shared). `context()` → `syncLevel` swaps the live lists and wording, so like child doses they differ from the DOC JSON at runtime; `LINE_INDEX` still holds both levels (`lineAtLevel`). `setLevel` parks picks the new level lacks in `parked`. The standard's §25a mirrors all of it: a changed paramedic line needs its `emt` wording and §25a entry checked too.
- Part types: `{f}` fill, `{c, id}` choice (scored when options are `{label, v, emit?}`
  with `score:true`), `{sum:[ids], id, suffix}` computed read-only, `{aox}`, `{g}`.
- Every field carries `q`, its written worksheet cue (`CUE_INDEX`, `partCue`); a new field
  needs one. Cues never print. Choice extras: `run` (picks print in option order joined by a
  space), `cap` (capitalize the printed opening letter), option `solo` (prints only when alone).
- A line with no blanks is a `fixed` field in the worksheet: a proposal that prints once
  attested (`fixedControl`, `attestFixed` for older drafts).
- A deleted field: `renderParts` marks it and `cutFields` removes its own words; where no cut
  reads true it leaves an open `___`. A part's `cut` in the DOC settles a hard case (`"___"`,
  or `{pre, post}`, the exact words that go). A new or reworded sentence needs each of its
  fields deleted once to check. An esc line's `normalAlt:{when, parts}` is a second not-fired
  wording, used while line `when` is charted.
- Asked again: `pickLevel` → `levelChanges` tries the switch on a copy; accepted lines that change go in `reworded` and print as proposals until Return at `wordingField` (`takeWording`). `noteDoses` stamps each answer in `DOSE_IDS` with adult or child; `noteChecks` flags an adult one on a child, and Return restamps it. `defaultFor` gives nothing while `parked` holds that field's answer.
- Answers that disagree: `noteChecks` (after `assembleOnce`) → `noteCheck` adds a `kind:"check"` open item with `at` (the row) and `say` (the words); `paintFlags` writes it, `checkBits` words Copy. Clashing picks on one line are data: `DOC.meta.conflicts` (`baby:true` counts only under 2); so are a blank's scale (`range:[min,max]`) and what an escalation's not-fired sentence rests on (`needs`; `showText` puts that sentence in the row); an option's `not` lists the picks it takes off. `twinDiffers` compares repeated twins by cue (`q`) or `carry`. Flag, never change an answer.
- Screen reader: a button that repeats is named with `lineTool` / `nameFor`, a field with
  `fieldName`; `announce` is the one status region (copy results, open count).
- Directions to the medic ("see ___ block", "switch to ___") never print in the narrative.

## Verifying a change
- Preview: `.claude/launch.json` config `pcr-builder` serves the clone on :8791; agent
  worktrees are reachable at `/.claude/worktrees/<name>/PCR%20Narrative%20Builder%20v1.html`.
- Drive state from the console: mutate `state.drafts[state.activeDraft].values`, call
  `structuralEdit()`, read the preview and `lastAsm` (`.suppressed`, `.missing`).
- A touch change is checked with touch at 390px (phone), 820px and 1180px (tablet upright and sideways), and the Mac layouts at 1440, 1100 and 640px
  are checked for no change.
- Syntax: extract the last `<script>` block and `node --check` it. A vm + DOM-stub harness
  loading the script with `el()` stubbed is the pattern for byte-identity assertions.

## Workflow
- Every change: branch off `main` → PR → Alex merges. Direct pushes to `main` are blocked.
- Stacked PRs are fine; after a parent merges, rebase the child onto `main` and retarget.
  A DOC/MD data change must ship with (or before, but never long before) its engine PR.
