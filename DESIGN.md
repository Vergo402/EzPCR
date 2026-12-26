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

<!-- impeccable:design-map -->
Name: PCR Narrative Builder
Colors: primary: pencil-ink #23201A; tertiary: given-green #3E6B4F; neutral: cream-page #F7F4ED; primary: pen-blue #234B87; primary: pen-blue-pressed #1A3A6B; primary: pen-wash #E6EBF3 (+17 more in the sidecar)
Fonts: Source Serif 4 (brand, narrative); Archivo (body, section, line-label, field-label, value, control, badge, pill); ui-monospace (keyhint, keyhint-inline, counter)
Type sizes: brand 20px, narrative 16px, body 14px, section 13px, line-label 13px, field-label 13px, value 14px, control 13px, badge 12px, pill 13px, keyhint 12px, keyhint-inline 12px, counter 13px
Spacing: hair 2px, xs 4px, sm 6px, md 8px, lg 10px, xl 16px, xxl 20px, xxxl 24px
Radius: none 0, hair 3px, sm 6px, md 8px, pill 999px
North Star: "The Field Notebook"
Rules:
- The Pen Rule. Selection, focus, the primary action, and an accepted answer are all expressed by Pen Blue: a fill, a border, or the text color.
- The Settled Tone Rule. Green, amber, and red appear only on a decision the medic has made (given / withheld / fired) or on a gate the medic must clear (open items, the cap). The one exception is Given Green Wash on the suggestion in the cursor's row, with the Return hint that takes it.
- The Red Interrupt Rule. Outside the clinical tones, red is reserved for New call and the open items that gate Copy.
- The Fired Sentence Rule. A fired escalation's sentence in the preview is red text at weight 500, with no wash and no underline, because a red wash in the narrative means a blank.
- The Same Notebook Rule. A phone or tablet shows the same tool on another page: only the layout and the size of the controls change, and the Mac layout never changes for them. The touch layout is not built yet; its rules are in the full file under "Touch: phone and tablet".
- The Two-Weight Rule. The sans has 400 and 500 and nothing heavier.
- (+2 more)
Elevation:
- Focused row: 0 1px 3px rgba(60,50,30,.10)
- Active tab: 0 1px 2px rgba(60,50,30,.1)
- Lifted: 0 6px 16px rgba(60,50,30,.18)
- Dock: 0 -6px 16px rgba(60,50,30,.10)
- Popup: 0 8px 24px rgba(60,50,30,.18)
- Modal: 0 20px 60px rgba(60,50,30,.25)
- Cursor ring: 0 0 0 1.5px #234B87 inset
Don't:
- Don't color a value that the medic has not settled (the suggestion in the cursor's row is the exception) — green, amber, and red belong to given, withheld, and fired decisions and to the open-item and cap gates only.
- Don't use red anywhere except New call, delete-on-hover, the open-item gate (including the worksheet's missing-field chip), and the fired tone.
- Don't use italic for emphasis or titles; italic means "proposed".
- Don't add dark mode, motion beyond the 120 ms hover reveal, or shadows in the document flow.
- Don't replace the hairline Rule Faint (#DFD8C9) structure with cards; sections are rules and indents, not boxes.
Components (15): Buttons, Navigation, Screen Reader, Browser Surfaces, Narrative Preview (signature), Twin Footer (signature), Disagreement Flag, Chart Tabs, Secondary Button, Primary Button (Copy), Option Pills, Text Input (underline), Select, Top Bar, Worksheet Row
Full: .impeccable/design-full.md (read a section when you need its detail)
