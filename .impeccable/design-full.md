---
name: PCR Narrative Builder
description: A field notebook for writing the chart after the call — cream page, pencil for proposals, blue pen for what the medic accepted.
colors:
  cream-page: "#F7F4ED"
  bright-leaf: "#FCFAF4"
  pencil-ink: "#23201A"
  pen-blue: "#234B87"
  pen-blue-pressed: "#1A3A6B"
  pen-wash: "#E6EBF3"
  pen-rule: "#B9C6DB"
  pencil-grey: "#5F594C"
  rule-faint: "#DFD8C9"
  rule-strong: "#948870"
  pencil-rule: "#948870"
  placeholder-grey: "#756D5D"
  erase-tint: "#F2EEE3"
  given-green: "#3E6B4F"
  given-green-wash: "#E7EDE4"
  given-green-rule: "#618C72"
  withheld-amber: "#7E6326"
  withheld-amber-wash: "#F3ECD9"
  withheld-amber-rule: "#9C8040"
  fired-red: "#A63A2B"
  fired-red-wash: "#F3E3DD"
  fired-red-rule: "#B87060"
  fired-red-pressed: "#8C2F22"
  neutral-grey: "#6B655B"
  neutral-grey-wash: "#EFEBE1"
typography:
  brand:
    fontFamily: "Source Serif 4, Iowan Old Style, Charter, Georgia, serif"
    fontSize: "20px"
    fontWeight: 600
    lineHeight: 1.45
  narrative:
    fontFamily: "Source Serif 4, Iowan Old Style, Charter, Georgia, serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.65
  body:
    fontFamily: "Archivo, system-ui, -apple-system, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.45
  section:
    fontFamily: "Archivo, system-ui, -apple-system, sans-serif"
    fontSize: "13px"
    fontWeight: 500
    letterSpacing: "0.08em"
    lineHeight: 1.45
  line-label:
    fontFamily: "Archivo, system-ui, -apple-system, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.45
  field-label:
    fontFamily: "Archivo, system-ui, -apple-system, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.45
  value:
    fontFamily: "Archivo, system-ui, -apple-system, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.45
  control:
    fontFamily: "Archivo, system-ui, -apple-system, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.45
  badge:
    fontFamily: "Archivo, system-ui, -apple-system, sans-serif"
    fontSize: "12px"
    fontWeight: 500
    lineHeight: 1.45
  pill:
    fontFamily: "Archivo, system-ui, -apple-system, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.45
  keyhint:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.45
  keyhint-inline:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.45
  counter:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.45
rounded:
  none: "0"
  hair: "3px"
  sm: "6px"
  md: "8px"
  pill: "999px"
spacing:
  hair: "2px"
  xs: "4px"
  sm: "6px"
  md: "8px"
  lg: "10px"
  xl: "16px"
  xxl: "20px"
  xxxl: "24px"
components:
  button-secondary:
    backgroundColor: "{colors.bright-leaf}"
    textColor: "{colors.pencil-ink}"
    typography: "{typography.control}"
    rounded: "{rounded.sm}"
    padding: "0 12px"
    height: "30px"
  button-secondary-hover:
    backgroundColor: "{colors.cream-page}"
    textColor: "{colors.pencil-ink}"
  button-primary:
    backgroundColor: "{colors.pen-blue}"
    textColor: "{colors.cream-page}"
    typography: "{typography.control}"
    rounded: "{rounded.sm}"
    padding: "0 12px"
    height: "30px"
  button-primary-hover:
    backgroundColor: "{colors.pen-blue-pressed}"
    textColor: "{colors.cream-page}"
  button-copy:
    backgroundColor: "{colors.pen-blue}"
    textColor: "{colors.cream-page}"
    typography: "{typography.control}"
    rounded: "{rounded.sm}"
    padding: "0 12px"
    height: "34px"
  button-primary-confirming:
    backgroundColor: "{colors.bright-leaf}"
    textColor: "{colors.fired-red}"
  button-danger-ghost:
    backgroundColor: "{colors.bright-leaf}"
    textColor: "{colors.fired-red}"
    typography: "{typography.control}"
    rounded: "{rounded.sm}"
    padding: "0 12px"
    height: "30px"
  button-danger-ghost-hover:
    backgroundColor: "{colors.fired-red-wash}"
    textColor: "{colors.fired-red}"
  pill:
    backgroundColor: "{colors.bright-leaf}"
    textColor: "{colors.pencil-ink}"
    typography: "{typography.pill}"
    rounded: "{rounded.pill}"
    padding: "0 11px"
    height: "25px"
  pill-on:
    backgroundColor: "{colors.pen-blue}"
    textColor: "{colors.cream-page}"
  pill-proposed:
    backgroundColor: "{colors.given-green-wash}"
    textColor: "{colors.given-green}"
  select:
    backgroundColor: "{colors.bright-leaf}"
    textColor: "{colors.pencil-ink}"
    typography: "{typography.control}"
    rounded: "{rounded.sm}"
    padding: "0 8px"
    height: "30px"
  input-text:
    backgroundColor: "transparent"
    textColor: "{colors.pencil-ink}"
    typography: "{typography.control}"
    rounded: "{rounded.none}"
    padding: "0 8px"
    height: "30px"
  missing-badge:
    backgroundColor: "{colors.fired-red-wash}"
    textColor: "{colors.fired-red}"
    typography: "{typography.badge}"
    rounded: "4px"
    padding: "0 9px"
    height: "24px"
---

# Design System: PCR Narrative Builder

## Overview

**Creative North Star: "The Field Notebook"**

A pocket notebook the medic writes in after the call. The page is cream, the narrative is in near-black ink, and the proposals the builder makes are written faintly in italic until the medic overwrites or accepts them. Nothing on the page competes for attention because nothing on the page is decoration: every mark is either a label, a value, a rule, or a key hint. The narrative preview is the notebook's fair-copy page, set in serif at a reading leading, while the worksheet beside it is the working page in a small sans.

The mood is calm and clerical. Calm: one accent, Pen Blue, for what the medic has chosen and where the medic is; outside the clinical tones, red is only for the two things that interrupt the writing (starting a new call, and the open items that gate Copy — a red chip wherever a field is still missing). Clerical: small uppercase section heads, labels right-aligned in one ledger column with their values beside them, hairline rules between sections, a monospace strip of key hints. Density is deliberate — 14px values, and labels that hold one line, put a whole shell section on one screen, and the tool is driven from the keyboard, so rows are tight and controls are short.

A chosen pill fills with Pen Blue; a focused row gains a blue border on Pen Wash; a confirmed value turns from faint grey pencil to Pen Blue at weight 500. Clinical meaning, when it exists, borrows the three tones the chart itself uses — given (green), withheld (amber), fired (red) — and only on settled decisions, but for one: the suggestion Return would take is light green.

**Key Characteristics:**
- Pencil and pen: a proposal is grey pencil (light green in the cursor's row), an accepted answer is blue pen; near-black is the text color.
- Proposals are faint italic; acceptance turns them upright, Pen Blue, weight 500.
- Hairline warm-grey rules structure the page; shadows appear only on things that float.
- Serif for what the medic reads (wordmark, narrative); sans for what the medic fills; mono for hints and counts.
- Light mode only, embedded fonts, no motion beyond a 120 ms hover reveal.

## Colors

A warm paper-and-pencil palette: two off-whites, one ink, one pen blue, four greys, and three clinical tones that each carry a wash and a rule.

### Primary
- **Pencil Ink** (#23201A): body text and the preview narrative.
- **Pen Blue** (#234B87): the accent. The top bar, section names, accepted answers and their ✓, computed sums, the selected-pill fill, the Copy button, the focus ring, and the active tab's text.
- **Pen Blue Pressed** (#1A3A6B): the hover state of the filled buttons (Copy, modal primary).
- **Pen Wash** (#E6EBF3): behind the focused row and the preview's focused fragment. Placeholder Grey steps up to Pencil Grey on it.
- **Pen Rule** (#B9C6DB): the hairline under a section head, the dividers in the top bar, and the selection colour for text anywhere on the page (ink text on it).

### Neutral
- **Cream Page** (#F7F4ED): the page background, the key-hint strip, the status bar, the preview pane's foot strip, and the text color on Pen Blue and on the modal's red danger button.
- **Bright Leaf** (#FCFAF4): the raised sheet — selects, buttons, pills, the preview pane, popups, the modal card.
- **Pencil Grey** (#5F594C): every secondary text — line labels, notes, the open-detail link, key hints (strip and in-row), proposed values, auto-filled components in a computed sum, the twin footer, the hidden, twin, and paragraph chips.
- **Rule Faint** (#DFD8C9): the default hairline — pane borders, the hairline above the preview's foot strip, the left rule on second-level sub-rows and a fork's chosen arm.
- **Rule Strong** (#948870): the control-border floor, at 3:1 or better on both Cream Page and Bright Leaf — select, button, and pill borders, the paragraph badge outline, the dashed border of the hidden and twin chips and the open-detail button, the dotted underline on an unattested default in the preview, and the scrollbar thumb.
- **Pencil Rule** (#948870): the underline of a text input at rest. It shares Rule Strong's value; the two names stay so the input rule and the control border can part ways again. Controls show hover with a Pencil Grey border instead.
- **Placeholder Grey** (#756D5D, for Cream Page and Bright Leaf only: on Erase Tint, Pen Wash and the amber wash it drops under 4.5:1, so text there steps up to Pencil Grey): italic placeholder text in inputs, field labels, idle hint text, the rows of an N/A section, an unattested default in the preview, and the empty preview's placeholder line.
- **Erase Tint** (#F2EEE3): the hover wash on rows, popup rows, preview lines, and pressed buttons; the drop slot while dragging.
- **Neutral Grey** (#6B655B) on **Neutral Grey Wash** (#EFEBE1): the N/A toggle when on, the draft switcher and level switch tracks, the draft chip.

### Tertiary (clinical tones)
- **Given Green** (#3E6B4F) with **Given Green Wash** (#E7EDE4) and **Given Green Rule** (#618C72): a treatment given, the handoff button, the "all" A&Ox pill, the suggestion in the cursor's row and the "↵ accept" that takes it.
- **Withheld Amber** (#7E6326) with **Withheld Amber Wash** (#F3ECD9) and **Withheld Amber Rule** (#9C8040): a treatment withheld with reason, a paragraph moved from its home, the character counter approaching the cap, the polish banner. Nothing else is amber.
- **Fired Red** (#A63A2B) with **Fired Red Wash** (#F3E3DD) and **Fired Red Rule** (#B87060): an escalation that fired (its worksheet value and its sentence in the preview), the New call button, delete affordances on hover, the open-item badge, an open item on the worksheet and its blank in the preview, the counter over the cap, Copy in its confirming state. **Fired Red Pressed** (#8C2F22) is the hover of the one button filled with red, the modal's danger button.

The three rules are control borders, so they hold the same 3:1 floor as Rule Strong on the page, the sheet and the hover tint.

### Named Rules
**The Pen Rule.** Selection, focus, the primary action, and an accepted answer are all expressed by Pen Blue: a fill, a border, or the text color. A clinical tone wins over it on a given, withheld, or fired decision, and the narrative itself stays in Pencil Ink.

**The Settled Tone Rule.** Green, amber, and red appear only on a decision the medic has made (given / withheld / fired) or on a gate the medic must clear (open items, the cap). The one exception is Given Green Wash on the suggestion in the cursor's row, with the Return hint that takes it. Every other proposal is grey italic.

**The Red Interrupt Rule.** Outside the clinical tones, red is reserved for New call and the open items that gate Copy. An open item is one red chip wherever it appears: a missing field on the worksheet wears the same red-wash chip as its blank in the preview — red text, red wash, a 1.5px red underline, weight 500 (the worksheet's `.ws-amber` state class keeps its old name). Nothing else on the page is red.

**The Fired Sentence Rule.** A fired escalation's sentence in the preview is red text at weight 500, with no wash and no underline, because a red wash in the narrative means a blank. Only an escalation the medic fired is colored; one the builder proposes stays italic.

## Typography

**Display Font:** Source Serif 4 (with Iowan Old Style, Charter, Georgia) — embedded, 400–600 plus 400 italic
**Body Font:** Archivo (with system-ui) — embedded, 400–500 only
**Label/Mono Font:** ui-monospace, SFMono-Regular, Menlo, Consolas — system stack, not embedded

**Character:** The serif belongs to what is read — the wordmark and the finished narrative at a generous 1.65 leading. The sans belongs to what is filled — compact, two weights, no italic face of its own (italic Archivo is browser-synthesised, and that slight roughness is part of how a proposal reads as "not yet written"). Mono marks the machine's voice: key hints, the version tag, the character counter, computed sums.

### Hierarchy
Five sizes, each a token in the page: 12px for notes and hints (`--fs-note`), 13px for labels and controls (`--fs-text`), 14px for answers (`--fs-value`), 16px for reading (`--fs-read`), 20px for the wordmark (`--fs-brand`). Weight, case, and color separate roles that share a size.

- **Brand** (600, 20px, serif): the wordmark in the top bar.
- **Narrative** (400, 16px, serif, 1.65): the preview text, max 75ch, pre-wrap.
- **Body** (400, 14px, sans, 1.45): the default for the page.
- **Section** (500, 13px, sans, 0.08em, UPPERCASE, Pen Blue): section names in the worksheet (DISPATCH / RESPONSE / ARRIVAL). The popup group heading is the same idea at 12px / 0.05em.
- **Line label** (400, 13px, Pencil Grey): the name at the head of a row, right-aligned in the fixed 11.5rem label column.
- **Field label** (400, 13px, Placeholder Grey): the inline "key:" before a value, right-aligned in that same 11.5rem column so every value starts on one edge. Top-bar labels and row notes stay 12px Pencil Grey.
- **Value** (400, 14px): the filled text of a field. A settled (accepted) value is Pen Blue at 500; a fired escalation is red at 500.
- **Idle dash** (400, 14px, Placeholder Grey): a field nothing has been entered in shows "—". Its hint waits for the cursor, because a hint at rest reads like an answer.
- **Control** (400, 13px): the text inside buttons, selects, and text inputs.
- **Badge** (500, 12px, Fired Red on Fired Red Wash): the open-item count beside Copy (a button there, underlined on hover: it goes to the next open item; 24px tall), and on the heading of a folded section.
- **Pill** (400 / 500 on, 13px): option pills and chips; 12px for the N/A toggle and the paragraph badge.
- **Keyhint** (400, 12px mono, Pencil Grey): the hint strip with the version tag at its right end, the status bar, and the hint inside a row. "↵ accept" is a small chip (4px corners): Given Green on its wash while Return takes the suggestion, Pen Blue on Pen Wash when it takes anything else. The strip shows the green one. The other keys stay grey.
- **Counter** (400 / 500 when amber or red, 13px mono, tabular numerals): the character count against 4,000.

### Named Rules
**The Two-Weight Rule.** The sans has 400 and 500 and nothing heavier. Emphasis beyond 500 is done with ink (color), case, or spacing — never with bold.

**The Italic Means Proposal Rule.** Italic in the worksheet or preview always means "the builder's suggestion, not yet accepted" (proposed values, dashed proposal pills, proposal placeholders, unattested defaults) — or, for the empty preview's one placeholder line, "nothing is written yet". Do not use italic for emphasis or for titles.

## Layout

Two panes on a 1600px-max centered grid: the worksheet (1.06fr) and the sticky preview pane (1fr), gap 16px, padding 16px; at 1100px and up the gap, the padding, and the side padding of the top bar, hint strip and status bar grow to 20px, so bars and page share an edge. Below 1100px (half a laptop screen, beside emsCharts) there is one pane: the narrative docks at full width above the status bar, four lines tall (two in a window under 640px high, half the window in Polish) with its foot strip under it. At every width the narrative scrolls by whole lines to keep the cursor's sentence in view. Below 1280px the top bar is two rows: wordmark, level and New call, then unit, category (which takes the free width) and the two add buttons. Below 860px the version tag is hidden, so the key hints hold one line down to about 670px. The top bar is sticky at the top (10px 16px padding, flex-wrapped controls pushed right); the status bar is sticky at the bottom. The bars wrap in narrow windows, so their real heights are measured into `--bar-h`, `--hint-h`, `--foot-h` and `--strip-h` (the docked narrative with its foot). The preview pane sticks 15px under the top bar, with a max height of the viewport less the three bars and 28px, so Copy is on screen at first view; the narrative scrolls inside it while the foot strip stays put.

The worksheet is a column of sections 24px apart. Each section has a head (name left, tools right; 6px padding above the hairline, 6px margin below it), then rows. The name is the section's fold control: a small chevron in the same blue before it, down when open and right when folded, in a 24px target; dragging the name moves the section, as its handle does. Folded, the section is its head alone. The open and not-answered counts sit beside the name they describe; the other tools stay at the right edge. Neighboring offers share a line that starts at the value column and wraps there, in chart order, with 6px between them and 4px above and below; nothing else shares a line. A one-line row is 28px whether its sentence has one field or several. A row is a flex-wrapped line of label + fields with 3px 8px padding, a 28px minimum height, and a 2px/8px gap, baseline-aligned — focused or not — with a transparent 1px border reserved so focus never shifts layout. Every row's label sits right-aligned in one fixed 11.5rem column with its value beside it, so values share a left edge down the sheet. A block's note, its sub-type pills, and its sub-block names start 51px in, under the section name and flush with the rows; the second-narrative button starts at the value column. Continuation rows (a line's later fields, `ws-sub-1`) sit flush, with no indent and no left rule; a second level (`ws-sub-2`) still indents 36px under the 2px rule, and a fork's chosen arm keeps its 14px indent and rule. The twin footer and a row's note align to the value column. The key hint sits at the end of the row; where the control needs that room it shows at the right of the status bar instead. A row's note shows while the row is focused; a fixed sentence has no field to focus, so its note always shows. Rows keep a scroll-margin of the top bar's height plus 27px so keyboard focus lands below it. A row is the same height under the cursor as at rest: the control reaches 3px into the row's padding and the field × is out of the flow. It grows only when its pills need a second line, or to show its note. The disposition picker has no handle or ×, so it is inset 50px to keep its value on the shared edge.

The spacing scale is small and ad hoc rather than a strict grid: 2, 3, 4, 6, 8, 10, 16, 20, 24px. 6px is the gap inside a control cluster, 8px between controls, 16/20px between panes, 24px between worksheet sections. Control heights step down with importance: 34px for Copy and Polish at the preview's foot; 30px for top-bar selects, buttons, and inputs; 26px for in-row inputs and sub-pills; 25px pills; 24px open-detail buttons; 22px N/A toggle and hidden or twin chips.

### Touch: phone and tablet
Built in v0.44 (ruling 2026-12-26). A touch screen is `pointer: coarse`; under 600px wide, or under 500px high (a phone on its side), it is a phone, else a tablet. A narrow window on the Mac keeps its dense layout.

Every touch screen:

- **Touch targets:** every control takes a tap over at least 44px by 44px, with 8px between neighbors. It can be drawn smaller.
- **Text blanks:** 16px type, because an iPhone zooms the page on a smaller one. Number blanks keep the full keyboard, because many take a unit or a slash ("8 mo", "120/80"). A blank with a suggestion does not bring up the keyboard until it is tapped. Chart blanks turn off the phone's auto-capital and autocorrect, which would reword a drug.
- **Long hints:** a gray hint that does not fit its blank goes under it as a row note, wrapped, and stays while the blank is typed in (ruling 2026-12-27). One that fits stays in the blank. Never cut a hint off, and never put a wrapped one inside the blank: it would go at the first letter.
- **No key hints:** the hint strip and the status bar's key hint are off. A bar fixed at the foot has the keys as buttons, 48px tall: Back, a wide Accept, Skip. Accept names the answer it takes ("Accept: clear bilaterally") in Given Green on its wash; with no suggestion it reads "Next" in Pen Blue and Skip goes.
- **One tap answers:** a tap on an answer charts it and goes to the next question. A pick-several row waits for Next. Back returns to the row just left.
- **No hover and no drag needed:** the × and the sentence handle are gone. "More" on the cursor's row opens Delete answer, Delete sentence, Move up, Move down and Undo under a Pen Rule hairline. A tap on a section's handle shows its two move buttons; a drag on it still works. The paragraph badge is not shown.
- **Keyboard attached:** the Mac keys still work.

Phone only:

- **One column.** The label sits above its answer, not in the 11.5rem ledger column. Nothing scrolls sideways at 360px and up.
- **Copy stays in reach:** the open count, "Narrative" and Copy sit in one line over the foot bar; on its side a phone has the two bars in one line. "Narrative" opens the text over the worksheet, with the counter and Polish. Copy's reason takes a line of its own above, so Copy does not move.
- **Keyboard open:** only the foot bar stays, on top of the keyboard, and the row being typed in is kept in view above it. With under 160px left over the keyboard (a phone on its side) the bar goes too, and Return on the keyboard moves on.
- **Top bar:** one row with the name and "Menu", which opens the level, unit, category, add buttons and New call. It is open on a new chart and closes on the first answer, or when a category or block is picked.

Tablet only:

- **Layout:** the one or two panes above, by width, with labels in their column. Rows grow to fit the larger tap areas. Copy stays at the foot of the narrative, above the keyboard when it is open.

**The Same Notebook Rule.** A phone or tablet shows the same tool on another page: same order, words, colors and gates. Only the layout and the size of the controls change, and the Mac layout never changes for them.

## Elevation & Depth

Flat by default. Depth on the page is drawn with rules, tints, and inversion: a hairline under each section head, a 2px left rule on nested groups, an erase-tint wash on hover, a Pen Blue border and Pen Wash background on the focused row. Shadows exist only for things that have left the page — popups, a lifted drag, the modal — and they are warm brown (rgb 60,50,30), never black, so they read as paper over paper.

### Shadow Vocabulary
- **Focused row** (`box-shadow: 0 1px 3px rgba(60,50,30,.10)`): the one in-flow shadow; paired with the Pen Blue frame on the row that has keyboard focus.
- **Active tab** (`box-shadow: 0 1px 2px rgba(60,50,30,.1)`): the selected tab in the draft switcher and the level switch.
- **Lifted** (`box-shadow: 0 6px 16px rgba(60,50,30,.18)`): a line or section being dragged or keyboard-grabbed. While a section is lifted every section shows as its head alone, so the move is short; they reopen as they were on the drop.
- **Dock** (`box-shadow: 0 -6px 16px rgba(60,50,30,.10)`): the narrative docked over the worksheet in a narrow window.
- **Popup** (`box-shadow: 0 8px 24px rgba(60,50,30,.18)`): the add-block and add-template popups and the hidden-items popover.
- **Modal** (`box-shadow: 0 20px 60px rgba(60,50,30,.25)`): the modal card over a warm scrim, `rgba(35,32,26,.38)` — Pencil Ink at 38%, not black.
- **Cursor ring** (`box-shadow: 0 0 0 1.5px #234B87 inset`): the pill under the keyboard cursor, with a second cream ring inside it when that pill is also on; and `inset 0 -2px 0` Pen Blue as the underline bar on the preview's focused fragment.

### Named Rules
**The Paper-Over-Paper Rule.** Nothing in the document flow casts a shadow except the focused row. A shadow means the element is floating above the page, and it is always warm brown.

## Shapes

Soft, small radii that step with scale: 8px for floating surfaces (popups, the preview pane, the modal), 6px for controls and rows (buttons, selects, the row's focus border, drag handles), 3px for inline fields and preview lines, and full pills (999px) for options, chips, toggles, and the paragraph badge. Text inputs are not boxes at all — a 1.5px underline in Pencil Rule, dashed when the placeholder is a proposal, Pen Blue on hover and focus. Round delete and remove controls (50%) sit flush and only reveal on hover.

Borders carry meaning by style: solid hairline for structure, dashed for "offered but not taken" (proposal pills, the open-detail button, the hidden chip, the drop slot, a proposal input's underline), dotted for "unconfirmed" (an unattested preview default, the all-A&Ox pill). The top bar is the only large area of solid color on the page.

## Components

### Buttons
Quiet until it matters: a sheet-colored outline button is the default, and the only filled button on the page is the one that finishes the job.
- **Shape:** 30px tall, softly rounded (6px), 0 12px padding, 13px sans.
- **Secondary (default):** Bright Leaf fill, Rule Strong border, ink text; hover → Cream Page fill with a Pencil Grey border; active → Erase Tint.
- **Primary (Copy):** solid Pen Blue, cream text, weight 500, min-width 176px, 34px tall; hover → Pen Blue Pressed. The label carries the open count ("Copy (1 open)").
- **Primary, confirming:** when Copy is pressed with open items it flips to Bright Leaf with Fired Red text and rule; hover → Fired Red Wash. The label becomes "Copy anyway", and the reason ("10 to fill. Press again to copy anyway.", 12px/500 Fired Red) covers the counts at the left. The counts keep their room and the button keeps its width, so nothing in the foot moves under the pointer. This is the soft gate. Leaving the button puts it back.
- **Primary, failed:** a copy the browser refused keeps the confirming look: "Not copied. Press to try again." over the counts and "Try again" on the button, until the next try or edit.
- **Primary, nothing to copy:** on a chart with no text the button is Neutral Grey Wash with Pencil Grey text and a Rule Strong border, reads "Nothing to copy yet", and does nothing. It is `aria-disabled`, so the keyboard still reaches it.
- **Danger ghost (New call):** Bright Leaf with Fired Red text, no visible border on the blue bar; hover → Fired Red Wash. Separated from the rest of the top bar by a hairline divider.
- **Toggle (Polish):** a secondary button, 34px tall beside Copy, that fills with Pen Blue when on.
- **Danger (modal confirm):** Fired Red fill with Cream Page text, not white.
- **Offer (unused optional sentence):** a full pill with "+" and the sentence's name ("+ Norepi"), 25px, 0 11px, 13px Pencil Grey text on a dashed Rule Strong border; hover → Erase Tint, ink text, Pencil Grey border; under the cursor → Pen Wash, solid Pen Blue border, ink text, the same size. Its key hint is always in the status bar. It has no mouse handle, × or paragraph badge until it is opened; Escape still reaches its handle, drawn as the focus ring around the pill.
- **Focus:** a 2px Pen Blue outline (Cream Page on the blue top bar, but not in its popups), 2px offset, on every focusable control (no offset on the pills inside a row, which is only as tall as they are). A group of pills or a blank inside a row draws no ring of its own: the row carries the one 2px frame. The × controls are drawn at 18px and take clicks over 24px. In the worksheet Tab walks fields and visible tools (section names and handles, sub-type pills, N/A, restore and twin chips, remove, second narrative) in reading order; Escape in a field reveals and focuses its sentence's handle, and Escape again returns. An action that removes the focused control hands focus to the nearest field.

### Pills / Chips
- **Style:** 25px full pills, 0 11px, 13px sans, Bright Leaf on a Rule Strong border.
- **On:** fills with Pen Blue, cream text, weight 500.
- **Proposed:** Given Green italic on Given Green Wash, dashed Given Green Rule border: the builder's suggestion.
- **Cursor:** a 1.5px inset Pen Blue ring marks the pill the keyboard is on; Enter accepts it. It opens on the current pick, else on the proposal. A typed letter moves the ring to the pill it begins, and picks a one-letter pill at once. With neither, no pill is ringed: the group itself holds focus, Enter picks nothing and moves on, and the arrows start a choice.
- **Structural decisions:** the given / withheld / fired / omit options keep their clinical tone when on. Given is solid Given Green with cream text, so it never looks like a suggestion; the others are an amber, red, or neutral wash with matching text (the neutral one takes a Rule Strong border).
- **Small variants:** N/A toggle (22px, 12px, neutral wash when on); hidden and twin chips (22px, 13px, Pencil Grey text on a dashed Rule Strong border); paragraph badge (12px, Pencil Grey on a Rule Strong outline pill — hidden at rest, shown on hover, always shown, in amber, once the paragraph has been moved).

### Cards / Containers
- **Not-answered count:** plain 12px Pencil Grey text, no wash ("12 not answered"), in each section heading and beside the open badge. It is information, never a gate, so it must not look like the red open count.
- **Fixed sentence:** a sentence with no blank in it is a proposal row: the whole sentence in proposal italic, and under the cursor two pills, "print" (dashed) and "leave out".
- **Stale polish banner:** the polish strip (Withheld Amber on its wash) says the worksheet changed and carries a Re-sync button until the text is taken again.
- **Preview pane:** Bright Leaf, 1px Rule Faint border, 8px corners, sticky; the narrative first, then the head strip — draft chip, mono counter, open badge, Polish, and Copy — at the pane's foot on Cream Page under a hairline: read, then copy. The character warning and the Polish banner sit between the text and the foot. Until something is accepted the narrative area holds one italic Placeholder Grey line, "The narrative builds here as you accept fields."
- **Popups:** Bright Leaf, Rule Faint border, 8px corners, popup shadow, 6px padding; rows are 7px 10px with 5px corners and an Erase Tint hover; group heads are 12px uppercase. The two add menus open on a "type to find" blank (name, call type, or a word inside the block). Under each block found, up to three of its matching questions sit indented 24px in Pencil Grey, then "N more" in 12px; the letters found are Pen Blue 500. Blocks found by name or call type come first; the row Return would take wears the hover tint, and a block already on the chart is tagged "added" in 12px Pencil Grey.
- **Modal:** Bright Leaf card on the warm scrim, 8px corners, 20px padding, max 440px, modal shadow; 16px/500 title, 13px Pencil Grey body, actions right-aligned. A list of reworded sentences sits between hairlines, old in Pencil Grey over new in Pencil Ink, and scrolls past 45% of the window height.
- **Worksheet row:** transparent until hovered (Erase Tint) or focused (Pen Wash, one 2px Pen Blue frame, focused-row shadow); an N/A section's rows turn Placeholder Grey rather than fading.

### Inputs / Fields
- **Text input:** no box — transparent with a 1.5px Pencil Rule (#948870) underline, 30px tall (26px inside a row), 13px sans; a blank for a sentence fills its row, a short one grows with its text; italic Placeholder Grey placeholder; hover and focus turn the underline Pen Blue. A proposal input has a dashed Given Green Rule underline and an italic Given Green placeholder that Enter accepts.
- **Select:** Bright Leaf box, Rule Strong border, 6px corners, 30px; hover → Cream Page fill.
- **Field value states:** idle → 14px Placeholder Grey dash; set → Pen Blue at 500; proposed → Pencil Grey italic; open item → the red-wash chip (red text, red wash, 1.5px red underline, 500), the same one a blank wears in the preview; given / withheld / fired → their tone, fired at weight 500.
- **Computed sum:** mono, Pen Blue, tabular numerals; faint when empty; auto-filled components Pencil Grey italic.

### Navigation
- **Top bar:** solid Pen Blue, sticky, with Cream Page text — the one large area of color on the page. Its buttons, selects, and unit blank are Bright Leaf with no visible border. Serif wordmark at left; level switch, unit select, category select (fixed 230px, so the bar holds one row at 1440px, with a second chart open too), add-block button, add-template button (each with its own popup; the template popup opens leftward from its button's right edge, and both are kept 8px inside the window; each opens on its find blank, arrows walk the rows, Escape and Tab close it), draft switcher, and New call at right. Below it a Cream Page mono strip (12px, Pencil Grey) over a hairline: key hints at left, version tag at right.
- **Draft switcher:** a Neutral Grey Wash track (6px corners, 2px padding) of 26px tabs, washed with ink at 5% on hover; the active tab is Bright Leaf with Pen Blue text, weight 500, and the tab shadow. The level switch (Paramedic / EMT) is the same control, always shown, first in the bar.
- **Status bar:** sticky bottom, mono 12px, Pencil Grey, hairline above: save state at left, the cursor's key hint at right when its row has no room, and a drag handle's keys while the handle has focus.

### Screen Reader
- **Names:** a control that repeats says what it does, then which one it is ("delete field, Skin, Primary, Primary"). A field is named by its cue, then its sentence. The words on screen always come first, so voice control can use them.
- **States:** every on/off control reports its state (N/A, sub-types, chart tabs, chart level), the add and restore buttons report open or closed, and a proposal reads as "proposed". Polish says its state in its label ("Exit polish").
- **Announcements:** one hidden status region reads out copy results and changes in the open count, and nothing else.

### Browser Surfaces
- **Selection:** Pen Rule (#B9C6DB) behind ink text, the page's own highlight rather than the system's.
- **Caret:** ink, in every input, select, and editable region.
- **Scrollbars:** thin, with a Rule Strong thumb on a transparent track — on the page, the preview, and the two add popups.

### Narrative Preview (signature)
The finished text, in serif at 16px on a 1.65 leading, max 75ch, padded 24px 28px, with the worksheet's state visible inline: a line is hoverable (Erase Tint, 3px corners); a blank is a Fired Red Wash chip with a red underline and 500 weight; an unattested default is Placeholder Grey italic with a dotted Rule Strong underline; the focused fragment is Pen Wash (#E6EBF3) with a 2px Pen Blue underline bar; a withheld sentence sits on Withheld Amber Wash; a fired sentence is Fired Red text at 500. When editable, the page lightens to #FDFBF2 and takes an inset Pen Blue focus outline.

### Twin Footer (signature)
A sentence already stated earlier in the chart leaves its box entirely; what remains is a 13px Pencil Grey footer naming the winner once and offering each suppressed sentence back as an ordinary chip.

### Disagreement Flag
Two answers that cannot both be right get one sentence under the row, 12px Fired Red (the same row note a needed blank uses), aligned with the value column and visible whether or not the row is focused. It counts as an open item. The same note marks a sentence the level switch reworded (its row and its preview sentence go back to the grey italic of a proposal), an adult dose on a child's chart, a score outside its scale, and a STEMI line with no 12-lead charted. It never appears on a blank while that blank is being typed into. An empty "other" unit in the top bar gets a Fired Red underline.

### Chart Tabs
With more than one chart, each tab after the first is followed by its own 24px × in Pencil Grey, red on hover, which asks before it erases that chart.

## Do's and Don'ts

### Do:
- **Do** show selection by filling with Pen Blue (#234B87) under Cream Page text (#F7F4ED); the on-pill, the Copy button, and the Polish toggle all use this one move.
- **Do** write every proposal in italic, Pencil Grey (#5F594C) at rest and Given Green (#3E6B4F) with a dashed border or underline in the cursor's row, and turn it upright and Pen Blue (weight 500) the moment it is accepted.
- **Do** keep text inputs as underlines (1.5px #948870), not boxes; boxes are for selects, buttons, and pills.
- **Do** keep every control border and input rule at Rule Strong (#948870) or darker, so it holds 3:1 against the page.
- **Do** reach for the warm-brown shadow (rgba(60,50,30,…)) only when something floats — popup, lifted drag, docked narrative, modal.
- **Do** keep the sans at 400 and 500 and the serif at 400–600; set the narrative in Source Serif 4 at 1.65 leading.
- **Do** reveal secondary controls (sentence drag handle, delete ×) on hover with the 120 ms opacity fade, and leave them visible on touch. A section's or block's own drag handle is always visible.

### Don't:
- **Don't** color a value that the medic has not settled (the suggestion in the cursor's row is the exception) — green, amber, and red belong to given, withheld, and fired decisions and to the open-item and cap gates only.
- **Don't** use red anywhere except New call, delete-on-hover, the open-item gate (including the worksheet's missing-field chip), and the fired tone.
- **Don't** use italic for emphasis or titles; italic means "proposed".
- **Don't** add dark mode, motion beyond the 120 ms hover reveal, or shadows in the document flow.
- **Don't** replace the hairline Rule Faint (#DFD8C9) structure with cards; sections are rules and indents, not boxes.
