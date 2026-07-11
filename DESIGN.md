---
version: "1.0.0-strict"
status: "reference-locked"
name: "Pi Agent Native Dark — Strict Reference"
description: "A pixel-constrained native dark desktop design system for a Tauri + React coding-agent workspace. This specification is locked to the supplied macOS reference screenshots and is intentionally prescriptive."
reference:
  fidelity: "strict"
  baselineScreenshot: "2047x1324"
  baselineWindow:
    x: "60px"
    y: "41px"
    width: "1928px"
    height: "1204px"
  geometryTolerance: "±2px at the baseline window size"
  radiusTolerance: "±1px"
  colorTolerance: "Use the exact token; do not create near-match variants"
  typographyTolerance: "±1px size or line-height only when native font rendering requires it"
  scalingRule: "Keep controls at desktop density. Resize panes, not control chrome."
  visualRegressionStates:
    - "single-chat-with-environment"
    - "single-chat-with-terminal"
    - "chat-plus-review-file-tree"
    - "chat-plus-split-diff"
    - "review-file-list"
    - "markdown-document"
    - "local-commit-popover"
    - "pull-request-popover"
    - "pi-runtime-menu"
    - "settings-general"
    - "skills-management"
colors:
  outside: "#000000"
  window-border: "#696974"
  shell-deep: "#1A1A28"
  canvas: "#1E1E2E"
  canvas-hover: "#202030"
  canvas-pressed: "#212131"
  sidebar: "#43444E"
  sidebar-edge: "#42434D"
  sidebar-control: "#454953"
  sidebar-control-border: "#525460"
  sidebar-active: "#4C505A"
  card: "#262738"
  card-chat: "#262736"
  review-header: "#262637"
  tab-active: "#272738"
  input: "#292A3B"
  selected: "#2C2D3D"
  selected-border: "#2D2D3E"
  popover: "#2E2F40"
  popover-hover: "#3A3C4E"
  surface-border: "#343547"
  control-border: "#434559"
  divider: "#2D2D3E"
  text-primary: "#CDD6F5"
  text-normal: "rgba(205,214,245,0.88)"
  text-sidebar: "rgba(205,214,245,0.85)"
  text-muted: "#9399B2"
  text-dim: "#7F849C"
  text-disabled: "rgba(147,153,178,0.52)"
  text-inverse: "#1E1E2E"
  accent: "#CBA7F7"
  accent-hover: "#D8BCF9"
  accent-pressed: "#B894E7"
  accent-muted: "#8873AB"
  accent-soft: "rgba(203,167,247,0.15)"
  success: "#A6E4A1"
  danger: "#F38BA8"
  warning: "#F9E2AF"
  info: "#89B4FA"
  teal: "#95E2D5"
  traffic-red: "#FF5C60"
  traffic-yellow: "#FAC800"
  traffic-green: "#34C759"
  diff-add: "#374043"
  diff-add-gutter: "#1D231B"
  diff-add-line: "#A6E4A1"
  diff-delete: "#453244"
  diff-delete-gutter: "#25191C"
  diff-delete-line: "#F38BA8"
  diff-fold: "#3B3B49"
  diff-fold-inner: "#333342"
  diff-hatch-a: "#242434"
  diff-hatch-b: "#2D2D3C"
  syntax-keyword: "#CBA7F7"
  syntax-string: "#A6E4A1"
  syntax-number: "#FAB387"
  syntax-type: "#89B4FA"
  syntax-function: "#95E2D5"
  syntax-comment: "#7F849C"
  syntax-punctuation: "#BAC2DE"
typography:
  font-ui: "-apple-system, BlinkMacSystemFont, 'SF Pro Text', 'Inter', 'Segoe UI', sans-serif"
  font-display: "-apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Inter', 'Segoe UI', sans-serif"
  font-mono: "'SF Mono', 'JetBrains Mono', 'Menlo', 'Consolas', monospace"
  title-lg:
    fontFamily: "{typography.font-display}"
    fontSize: "20px"
    fontWeight: 600
    lineHeight: "26px"
    letterSpacing: "-0.01em"
  title-md:
    fontFamily: "{typography.font-ui}"
    fontSize: "16px"
    fontWeight: 600
    lineHeight: "22px"
    letterSpacing: "-0.006em"
  body:
    fontFamily: "{typography.font-ui}"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: "20px"
  body-compact:
    fontFamily: "{typography.font-ui}"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: "18px"
  label:
    fontFamily: "{typography.font-ui}"
    fontSize: "13px"
    fontWeight: 500
    lineHeight: "18px"
  label-small:
    fontFamily: "{typography.font-ui}"
    fontSize: "12px"
    fontWeight: 500
    lineHeight: "16px"
  caption:
    fontFamily: "{typography.font-ui}"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: "16px"
  mono:
    fontFamily: "{typography.font-mono}"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: "24px"
  mono-compact:
    fontFamily: "{typography.font-mono}"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: "18px"
radii:
  none: "0px"
  micro: "4px"
  small: "6px"
  control: "8px"
  card: "10px"
  popover: "16px"
  composer: "16px"
  window: "20px"
  pill: "9999px"
spacing:
  hairline: "1px"
  micro: "2px"
  xsmall: "4px"
  small: "8px"
  medium: "12px"
  large: "16px"
  xlarge: "20px"
  xxlarge: "24px"
  section: "32px"
  major: "48px"
dimensions:
  screenshot-width: "2047px"
  screenshot-height: "1324px"
  window-width: "1928px"
  window-height: "1204px"
  window-radius: "20px"
  window-border: "1px"
  traffic-light-size: "14px"
  traffic-light-gap: "11px"
  traffic-light-left: "18px"
  traffic-light-top: "18px"
  sidebar-width: "324px"
  sidebar-divider: "1px"
  sidebar-inset: "8px"
  sidebar-row-height: "34px"
  sidebar-icon-size: "16px"
  sidebar-footer-height: "66px"
  topbar-height: "50px"
  toolbar-control-height: "30px"
  toolbar-icon-button: "30px"
  single-chat-column: "800px"
  split-chat-gutter: "16px"
  composer-height: "112px"
  composer-bottom-inset: "16px"
  environment-width: "328px"
  environment-height: "304px"
  environment-right-inset: "16px"
  environment-top-inset: "63px"
  terminal-height: "302px"
  settings-content-width: "725px"
  settings-work-card-width: "355px"
  settings-work-card-height: "69px"
  settings-work-card-gap: "15px"
  settings-permission-row: "99px"
  settings-general-row: "70px"
  settings-control-width: "260px"
  skills-content-width: "780px"
  skill-row-pitch: "78px"
  skill-icon: "42px"
  search-height: "32px"
  search-width: "244px"
  toggle-width: "34px"
  toggle-height: "22px"
  toggle-knob: "18px"
  pi-runtime-menu-width: "304px"
  pi-runtime-menu-height: "392px"
  commit-popover-width: "456px"
  local-commit-popover-height: "312px"
  pr-popover-height: "346px"
  review-file-tree-width: "314px"
  review-file-row-height: "36px"
  review-file-header-height: "36px"
  review-summary-height: "42px"
  diff-line-height: "24px"
  diff-gutter-width: "58px"
layoutPresets:
  single-chat:
    sidebar: "324px"
    divider: "1px"
    workspace: "1603px"
    chatColumn: "800px"
  review-with-file-tree:
    sidebar: "324px"
    divider: "1px"
    chatPane: "754px"
    paneDivider: "2px"
    reviewPane: "845px"
    diffBody: "531px"
    fileTree: "314px"
  split-diff:
    sidebar: "324px"
    divider: "1px"
    chatPane: "652px"
    paneDivider: "1px"
    reviewPane: "950px"
    oldColumn: "475px"
    newColumn: "475px"
shadows:
  window: "0 24px 80px rgba(0,0,0,0.48)"
  composer: "0 10px 30px rgba(0,0,0,0.22)"
  popover: "0 14px 42px rgba(0,0,0,0.34), 0 2px 8px rgba(0,0,0,0.20)"
  pi-runtime-menu: "0 16px 44px rgba(0,0,0,0.36)"
zIndex:
  canvas: 0
  composer: 20
  terminal: 30
  floating-panel: 40
  popover: 50
  tooltip: 60
motion:
  hover: "90ms ease-out"
  press: "70ms ease-out"
  toggle: "140ms cubic-bezier(0.2,0,0,1)"
  popover-open: "120ms cubic-bezier(0.16,1,0.3,1)"
  popover-close: "90ms ease-in"
  expand: "140ms ease-out"
components:
  app-window:
    backgroundColor: "{colors.canvas}"
    border: "1px solid {colors.window-border}"
    borderRadius: "{radii.window}"
    shadow: "{shadows.window}"
  sidebar:
    width: "{dimensions.sidebar-width}"
    backgroundColor: "{colors.sidebar}"
    divider: "1px solid {colors.sidebar-edge}"
  sidebar-row:
    height: "{dimensions.sidebar-row-height}"
    horizontalInset: "{dimensions.sidebar-inset}"
    borderRadius: "{radii.control}"
    typography: "{typography.body-compact}"
  sidebar-row-active:
    backgroundColor: "{colors.sidebar-active}"
    textColor: "{colors.text-primary}"
  composer:
    widthSinglePane: "{dimensions.single-chat-column}"
    minHeight: "{dimensions.composer-height}"
    backgroundColor: "{colors.popover}"
    borderRadius: "{radii.composer}"
    shadow: "{shadows.composer}"
  environment-panel:
    width: "{dimensions.environment-width}"
    height: "{dimensions.environment-height}"
    backgroundColor: "{colors.popover}"
    borderRadius: "{radii.popover}"
  settings-card:
    width: "{dimensions.settings-content-width}"
    backgroundColor: "{colors.card}"
    border: "1px solid {colors.surface-border}"
    borderRadius: "{radii.card}"
  toggle:
    width: "{dimensions.toggle-width}"
    height: "{dimensions.toggle-height}"
    knob: "{dimensions.toggle-knob}"
    onColor: "{colors.accent}"
  commit-popover:
    width: "{dimensions.commit-popover-width}"
    backgroundColor: "{colors.popover}"
    borderRadius: "{radii.popover}"
  diff-added-line:
    backgroundColor: "{colors.diff-add}"
    gutterColor: "{colors.diff-add-gutter}"
    indicatorColor: "{colors.diff-add-line}"
  diff-deleted-line:
    backgroundColor: "{colors.diff-delete}"
    gutterColor: "{colors.diff-delete-gutter}"
    indicatorColor: "{colors.diff-delete-line}"
---

# DESIGN.md — Pi Agent Native Dark, Strict Reference Edition

## 1. Fidelity contract

This document is not a loose mood board. It is a reference-locked implementation specification. The supplied screenshots are the authority for geometry, density, color, hierarchy, and interaction styling.

At the baseline screenshot size of `2047 × 1324`, the app window must render at `1928 × 1204` with its upper-left corner at approximately `(60, 41)`. The app itself does not need to control desktop placement, but all internal measurements in this document assume that window size. Static visual-regression captures must use the same size.

The allowed implementation tolerance is deliberately small:

- Major pane edges, component bounds, and fixed insets: **±2px**.
- Corner radii: **±1px**.
- Control heights and row pitch: **±1px**.
- Colors: use the token exactly. Do not substitute a “similar” gray, purple, green, or red.
- Typography: use the specified family, size, weight, and pixel line-height. Native rasterization can vary, but layout must not.
- Icons: use one consistent 1.75px-to-2px outline set. Do not mix unrelated icon families.

A feature is not visually complete until it passes comparison in every relevant reference state listed in the YAML front matter.

## 2. Visual character

The product is a dense macOS coding workspace, not a website, dashboard, or conventional chat application. It combines navigation, an agent timeline, files, diffs, terminal output, review actions, and settings inside one continuous dark shell.

The style is defined by five non-negotiable traits:

1. **Deep violet-charcoal canvas.** The main background is exactly `#1E1E2E`.
2. **Brighter graphite sidebar.** The left rail is exactly `#43444E`, visibly lighter than the canvas.
3. **Lavender control accent.** Toggles, selected radio controls, and the compact Update pill use `#CBA7F7`. The accent is not replaced by blue-gray.
4. **Compact native density.** Rows are generally 30–36px high, text is 12–14px, and panes use narrow insets.
5. **Tonal containment.** Hierarchy comes from one-step surface changes and thin borders, not large shadows, gradients, or colorful cards.

The UI must remain calm even when showing large diffs or many tool events. Green and red are semantic only. Lavender indicates a selected or enabled control, not general decoration.

## 3. Color system

### 3.1 Core surfaces

Use this surface ladder exactly. Do not create extra gray-violet steps unless a new state is first added to the token set.

| Role | Token | Value | Required use |
|---|---|---:|---|
| Desktop outside window | `outside` | `#000000` | The backdrop visible around the rounded app window. |
| Deep shell detail | `shell-deep` | `#1A1A28` | Icon tiles, recessed details, and a few shadow-adjacent regions. |
| Main canvas | `canvas` | `#1E1E2E` | Chat, review body, document view, settings background, skills background, terminal body. |
| Sidebar | `sidebar` | `#43444E` | Full left navigation rail. |
| Sidebar control | `sidebar-control` | `#454953` | Sidebar search field. |
| Sidebar selected row | `sidebar-active` | `#4C505A` | Active global navigation or active nested task. |
| Standard card | `card` | `#262738` | Settings cards and grouped form rows. |
| Chat card | `card-chat` | `#262736` | File attachments and edited-files cards in chat. |
| Review header | `review-header` | `#262637` | File headers in review. |
| Active tab | `tab-active` | `#272738` | Review tab, active category tab, compact selected topbar controls. |
| Search/input | `input` | `#292A3B` | Skills search and quiet standalone fields. |
| Selected card | `selected` | `#2C2D3D` | Selected work-mode card. |
| Floating surface | `popover` | `#2E2F40` | Composer, environment panel, commit and PR popovers. |
| Popover active row | `popover-hover` | `#3A3C4E` | Hovered or keyboard-selected menu action. |

Do not use pure black inside the application. Do not use a generic `#2B2B2B` or neutral gray palette; the violet bias is part of the reference.

### 3.2 Text hierarchy

- Primary readable text is `#CDD6F5`.
- Ordinary UI text may use `rgba(205,214,245,0.88)`.
- Sidebar labels use `rgba(205,214,245,0.85)` over `#43444E`.
- Descriptions, timestamps, inactive tabs, and low-priority metadata use `#9399B2`.
- Placeholders, disabled labels, and secondary icons use `#7F849C` or the disabled token.

Do not use pure white for normal text. White is limited to switch knobs and tiny high-contrast details.

### 3.3 Accent and status

`#CBA7F7` is the exact lavender accent visible in the references. Reserve it for:

- Enabled toggle tracks.
- Selected radio dots.
- The compact sidebar Update pill.
- Small active indicators where the screenshots use lavender.

Do **not** fill normal navigation rows, commit buttons, PR buttons, or broad panels with lavender. Those controls remain tonal.

Semantic colors:

- Success and additions: `#A6E4A1`.
- Danger and deletions: `#F38BA8`.
- Warning: `#F9E2AF`.
- Informational/editor blue: `#89B4FA`.
- Secondary code teal: `#95E2D5`.

### 3.4 Borders

Use solid sampled borders for reference-critical controls:

- Standard card border: `#343547`.
- Search/control border: `#434559`.
- Pane and tab divider: `#2D2D3E`.
- Outer window border: `#696974`, 1px.

For low-priority internal separators, use `rgba(205,214,245,0.06)`. Separators should be visible only on inspection, not as a grid covering the interface.

## 4. Typography

Use the native system stack so macOS renders SF Pro. The reference relies on compact, high-quality system typography rather than a web-brand typeface.

### 4.1 Scale

| Token | Size / line-height | Weight | Use |
|---|---:|---:|---|
| `title-lg` | 20 / 26px | 600 | Settings title and large Markdown headings. |
| `title-md` | 16 / 22px | 600 | Secondary document headings and modal headings. |
| `body` | 14 / 20px | 400 | Agent prose, settings descriptions, Markdown body. |
| `body-compact` | 13 / 18px | 400 | Sidebar rows, file rows, compact explanatory copy. |
| `label` | 13 / 18px | 500 | Tabs, buttons, section labels, card titles. |
| `label-small` | 12 / 16px | 500 | Toolbar controls and small metadata labels. |
| `caption` | 12 / 16px | 400 | Timestamps, counts, placeholders, scope labels. |
| `mono` | 12 / 24px | 400 | Diffs and terminal output. |
| `mono-compact` | 12 / 18px | 400 | Inline commands, branch names, paths, keycaps. |

Use pixel line-heights, not unitless values, in reference-critical areas. The dense vertical rhythm depends on exact line boxes.

### 4.2 Text behavior

- Main chat prose uses primary text, not muted gray.
- Descriptions sit one hierarchy step lower in `text-muted`.
- Sidebar titles truncate to one line with ellipsis.
- File paths and commands remain exact and use the mono stack.
- Headings use sentence case. Buttons use sentence case.
- Avoid oversized headings, all-caps labels, and marketing-style typography.

## 5. Baseline shell geometry

### 5.1 Outer window

At the reference size:

- Window: `1928 × 1204px`.
- Radius: `20px`.
- Border: `1px #696974`.
- Main background: `#1E1E2E`.
- Outside backdrop: pure black.
- Window content must clip to the outer radius.

Traffic lights are 14px circles. Their first visual bound begins about 18px from the left and 18px from the top. Use an 11px gap between lights. Exact colors are `#FF5C60`, `#FAC800`, and `#34C759`.

### 5.2 Topbar

The topbar is exactly 50px high in normal chat, review, document, and skills states.

- Left-aligned page/chat title begins 18–20px after its pane edge.
- Right controls are 30px high or 30px square.
- Compact active tabs use `#272738` with an 8px radius.
- Empty topbar space may be a Tauri drag region; controls may not.
- Do not add a large title bar, breadcrumbs row, or secondary toolbar unless shown by the relevant state.

### 5.3 Sidebar

The left sidebar is fixed at 324px at the baseline size, followed by a 1px divider.

- Horizontal inset: 8px.
- Full row width: 308px.
- Row height and pitch: 34px.
- Row radius: 8px.
- Default icon: 16px.
- Icon-to-label gap: 8–9px.
- Active background: `#4C505A`.
- Footer height: 66px.

Do not use the previous 304px sidebar value. The screenshots consistently show a 324px rail.

## 6. Required layout presets

These presets describe the reference compositions. Implement them as explicit layout states rather than allowing arbitrary widths to produce visually different results.

### 6.1 Single chat

```text
1928px window
├─ 324px sidebar
├─ 1px divider
└─ 1603px workspace
   ├─ 800px chat content column
   └─ floating 328px environment panel when open
```

The 800px chat column includes the composer width. In the reference, the chat content shifts left when the environment panel is present rather than centering under the panel.

### 6.2 Chat + review + file tree

```text
1928px window
├─ 324px sidebar
├─ 1px divider
├─ 754px chat pane
├─ 2px pane divider
└─ 845px review area
   ├─ 531px review body
   └─ 314px file tree
```

The chat content uses 16px left and right insets and therefore fills approximately 720px.

### 6.3 Chat + split diff

```text
1928px window
├─ 324px sidebar
├─ 1px divider
├─ 652px chat pane
├─ 1px pane divider
└─ 950px review pane
   ├─ 475px old side
   └─ 475px new side
```

The chat content uses 16px side insets and fills approximately 620px. The diff columns are equal; do not bias one side.

### 6.4 Responsive rules

- At widths that can fit a reference preset, preserve its fixed chrome dimensions.
- Resize the workspace first. Do not enlarge row heights or controls.
- Below 1200px window width, close the file tree before compressing the diff below usability.
- Below 1040px, switch split diff to inline diff.
- Below 900px, collapse the sidebar to an explicit compact mode; do not gradually shrink it to an arbitrary width.
- The desktop reference has priority over responsive novelty.

## 7. Sidebar specification

### 7.1 Global navigation

The first group contains New session, Search, and Extensions. Archived is a separate global destination. Do not include Scheduled unless scheduling becomes an explicitly approved product capability.

- Rows are 34px high.
- Content begins after the traffic-light-safe top region.
- Icons are 16px and use muted sidebar text.
- Active row uses `#4C505A` and primary text.
- Hover uses a very small lightening of the sidebar, not lavender.
- No row separators.

### 7.2 Projects and nested sessions

- Section headings such as “Projects” use 12px caption text with low opacity.
- Project rows use the same 34px pitch as global navigation.
- Nested session titles align at approximately the global label x-position rather than adding a deep tree indent.
- Relative age aligns right with an 8px inset.
- Long session names truncate; row height never grows.
- “Show more” is text-only and muted.

### 7.3 Hover preview

The session preview shown beside the sidebar is approximately 242px wide and 94px high in the reference state.

- Anchor it 4–8px to the right of the sidebar edge.
- Background: `#2D2D3F`.
- Radius: 10–12px.
- Use compact rows with a title, project, and branch/status metadata.
- No arrow pointer.
- Open with 90–120ms opacity plus 4px translation.

### 7.4 Pi runtime footer

- Footer height: 66px.
- Pi/Noujiro mark: 28px visual size.
- Primary runtime label: 13px medium.
- Actual Pi version and compatibility status: 12px muted.
- Content may flex with real runtime state, but it must preserve the reference geometry and density.
- Update pill: approximately 60 × 24px, lavender fill, dark inverse text.
- Keep the footer pinned to the bottom; project scrolling ends above it.

### 7.5 Pi runtime menu

The Pi runtime menu is not a small 240px dropdown. It spans the usable sidebar width and adapts its rows to actual Pi/provider/session state without inventing account or billing data.

- Width: 304px.
- Height in the captured state: approximately 392px.
- Left inset: 8px.
- Bottom edge sits just above the footer.
- Radius: 12px.
- Use a dark translucent surface over the sidebar:
  `rgba(30,30,46,0.76)` plus `backdrop-filter: blur(24px) saturate(110%)`.
- Menu rows are approximately 32px high.
- Section separators are faint.
- Runtime values, versions, and usage figures align right.
- Do not open a full-screen modal or a generic browser menu.

## 8. Chat and agent timeline

### 8.1 Chat content column

In single-pane mode, the content and composer are 800px wide. The column is not stretched across the workspace. In split layouts, use a 16px pane inset and let the content fill the remaining chat width.

The chat timeline is plain prose on the canvas. Messages are not large bubbles.

### 8.2 Thread header

- Height: 50px.
- Leading document/chat icon: 16px.
- Title: 13px medium, primary text.
- Ellipsis follows the title with a small gap.
- Right-side controls are compact 30px buttons.
- Add a bottom divider only when content scrolls under the header.

### 8.3 Progress updates

Long runs appear as a sequence of short prose updates and tool-event rows.

- Main text: 14/20px.
- Paragraph gap: 14–18px.
- Tool-event label: 13/18px, muted.
- Tool icon: 14px.
- Expanded result content indents 20–22px.
- File names and commands use mono inline styling.
- Do not wrap each event in a card.

### 8.4 Final response structure

Use the reference hierarchy:

1. Completion sentence.
2. Concise scope paragraph.
3. “Verification:” label.
4. Bulleted command results.
5. “Notes:” label.
6. Bulleted caveats.
7. Goal usage line.
8. File attachment cards.
9. Edited-files summary.
10. Sources and message action row.
11. Composer.

Bullets use 20px line-height and 8px vertical separation. Inline code uses `#2D2E3E` or the nearest tokenized inline-code surface with a 4px radius and 2px × 6px padding.

### 8.5 File attachment card

Reference cards fill the chat content width.

- Height: about 70px for a single file card.
- Background: `#262736`.
- Border: 1px `#343547` or equivalent low-contrast edge.
- Radius: 10px.
- Horizontal padding: 14px.
- Leading icon tile: 36px square, `#1A1A28`, 8px radius.
- Title: 13px medium, primary.
- Subtitle: 12px muted.
- Right action uses a compact 30px dark control.

### 8.6 Edited-files card

- Background: `#262736`.
- Header height: approximately 70px.
- File rows: 36px.
- Positive and negative counts align right and use semantic colors.
- “Undo” and “Review” are compact neutral actions.
- Collapsed state shows three rows and a “Show N more files” row.
- The circular down control is centered on the card’s lower edge when shown.

### 8.7 Composer

The composer is one of the strongest reference anchors.

- Single-pane outer width: 800px.
- Baseline minimum height: 112px.
- Bottom inset: 16px.
- Split-pane width: pane width minus 32px.
- Background: `#2E2F40`.
- Radius: 16px.
- Border: one faint line; no bright focus glow.
- Shadow: the composer shadow token only.
- Padding: 14px top, 12px sides, 10px bottom.
- Placeholder: 13px, `#7F849C`.
- Bottom toolbar height: approximately 30px.
- Plus, approval mode, effort/model, microphone, and send controls remain on one row.
- Send button is 30px circular. Disabled state is gray-violet, not lavender.
- While the terminal is open, place the composer 16px above the terminal edge.

Do not reduce the single-pane composer to 760px. Do not stretch it into the review pane.

## 9. Floating environment panel

The environment panel in the top-right is a fixed reference surface.

- Outer width: approximately 328px.
- Height in the captured state: approximately 304px.
- Right inset: 16px.
- Top inset from the window: 63px.
- Background: `#2E2F40`.
- Radius: 16px.
- Padding: 16px.
- Row height: 30px.
- Header contains “Environment” and a plus button.
- Rows include Changes, Local, branch, Commit or push, and PR state.
- Disabled PR state uses disabled text and icon, not a lower-opacity whole panel.
- A faint divider separates Sources.
- No arrow pointer and no bright border.

## 10. Review workspace

### 10.1 Review topbar

The review top region is layered:

1. Main topbar: 50px.
2. Review summary/status row: 42px.
3. Current file header: 36px.

Active review tabs use `#272738`, 8px radius, and 30px height. Commit and PR controls remain dark neutral buttons with subtle borders.

### 10.2 Review file list

The changed-files list uses 36px rows.

- Row background: one low surface step above canvas.
- Thin bottom divider.
- File-type icon at left.
- Path in compact UI or mono text.
- `+` and `−` counts align right.
- No card radius per row.
- The list fills the pane; it is not centered in a narrow column.

### 10.3 Document view

Markdown/document view uses the full review pane with 16px horizontal padding.

- Breadcrumb/tool row remains compact.
- H1 uses 20/26px.
- H2 uses 16/22px.
- Body uses 14/20px.
- Lists use the same body rhythm as chat.
- Do not place the document in a white or elevated reading card.

### 10.4 File tree

- Fixed reference width: 314px.
- Background: canvas.
- Left divider: 1px.
- Search field: 30–32px high, 8px radius, dark input surface.
- Tree rows: 28–30px.
- Indentation step: 16px.
- Active file row uses a low surface fill, not lavender.
- Modified icons may use green, cyan, or purple according to file type/status, but remain small.

### 10.5 Diff geometry

- Diff line-height: 24px.
- Gutter width: 58px.
- Line number: 12px mono, right aligned.
- Split columns are equal.
- File and fold headers remain square-edged.
- Code areas never use card radius.

### 10.6 Diff colors

The previous muted diff colors are not accurate enough. Use the sampled colors:

| State | Main line | Gutter/recess | Indicator/text |
|---|---:|---:|---:|
| Added | `#374043` | `#1D231B` | `#A6E4A1` |
| Deleted | `#453244` | `#25191C` | `#F38BA8` |
| Folded unchanged | `#3B3B49` | `#333342` | `#9399B2` |
| Empty/hatched | `#1E1E2E` | stripes `#242434` / `#2D2D3C` | — |

Add/remove indicators are 3–4px vertical bars at the code edge. Do not flood the entire review pane with saturated green or red.

### 10.7 Syntax colors

Use the supplied syntax tokens consistently. The reference is a soft lavender/green/teal code palette. Do not use Tokyo Night orange/green defaults or an unrelated editor theme.

- Keywords and important type syntax: lavender.
- Strings: green.
- Numeric literals: peach.
- Types and file/editor symbols: blue.
- Functions and selected code accents: teal.
- Comments: dim gray-violet.

### 10.8 Large diff footer

- Height: 36px.
- Anchored to the lower edge of review.
- Message uses 12px muted text.
- “Revert all” and “Stage all” are compact dark pills.
- No shadow; use a top border or tonal separation.

## 11. Commit and pull-request popovers

The captured popovers are approximately 456px wide, materially wider than a normal dropdown.

### 11.1 Shared treatment

- Width: 456px.
- Background: `#2E2F40`.
- Radius: 16px.
- Border: faint.
- Shadow: popover shadow token.
- Horizontal padding: 16px.
- Action rows: 38px.
- Active row: `#3A3C4E`.
- Keyboard shortcut appears in a small low-contrast keycap.
- Open centered over the chat/review boundary as shown; do not pin to a screen corner.

### 11.2 Local commit

Approximate reference height: 312px.

- Header shows branch and total counts.
- Commit message area is visually open, not a bright boxed textarea.
- Checkbox row reads “Include unstaged changes”.
- Actions: Commit, Commit and push, Push.
- Disabled Push remains visible in disabled text.

### 11.3 Pull request

Approximate reference height: 346px.

- Header shows source branch → target and counts.
- Title and description areas are quiet, mostly borderless fields.
- Checkbox row reads “Commit and push local changes”.
- Actions: Create draft PR, Create PR, Open PR in browser.
- The current keyboard-selected action uses `#3A3C4E`.

## 12. Terminal

The bottom terminal height in the reference state is approximately 302px, not 260px.

- Background: `#1E1E2E`.
- Top divider: 1px.
- Tab strip: 36px.
- Left tab begins with a small terminal icon and workspace name.
- Plus button follows the tab.
- Close button is at the far right.
- Body padding: 16px.
- Mono text: 12px.
- Prompt semantic segments use green, yellow, and red sparingly.
- No card background inside the terminal body.
- Opening the terminal moves the composer upward; it does not cover the composer.

## 13. Settings

### 13.1 Settings shell

The settings view keeps the same 324px sidebar and 1px divider. The content column is centered in the remaining canvas and fixed at 725px in the baseline reference.

- Content width: 725px.
- Main title uses 20/26px.
- Top title position is approximately 70–80px below the window top.
- Sections are separated by 32–40px.
- Cards are not wider than the content column.

### 13.2 Settings sidebar

- Search field: 308 × 32px within the 8px sidebar inset.
- Active row: 308 × 34px, `#4C505A`.
- Section labels use 12px muted text.
- Update pill remains pinned at the bottom.
- No Pi runtime footer identity is shown in the settings reference.

### 13.3 Work mode cards

- Two cards, each 355 × 69px.
- Gap: 15px.
- Selected card background: `#2C2D3D`.
- Unselected card background: canvas with a `#2D2D3E` border.
- Radius: 10px.
- Icon left; title and description center; radio right.
- Selected radio uses lavender.
- Do not make the entire selected card lavender.

### 13.4 Permission card

- Width: 725px.
- Three rows of approximately 99px each.
- Background: `#262738`.
- Border: `#343547`.
- Radius: 10px.
- Padding: 14px.
- Toggle right aligned and vertically centered.
- Descriptions wrap naturally to two lines where needed.
- Dividers are faint.

### 13.5 General settings card

- Width: 725px.
- Typical row height: 70px.
- Right-side selects are 260px wide and 32px high.
- Select fill: `#2D3041` is acceptable for this specific settings control.
- Toggle dimensions: 34 × 22px with an 18px knob.
- Bottom/Right segmented control is compact and text-only.

### 13.6 Toggles

- Track: 34 × 22px.
- Knob: 18px, white.
- On: `#CBA7F7`.
- Disabled-on: `#8873AB` or equivalent tokenized muted accent.
- Off: dark neutral track with a subtle border.
- Transition: 140ms.
- No glow.

## 14. Extensions and resource management

### 14.1 Page layout

- Same 324px sidebar.
- 50px topbar with breadcrumb “Extensions › Manage”.
- Main management column: approximately 780px.
- Category row and list share the same left/right bounds.
- Search field: approximately 244 × 32px, aligned to the right.

### 14.2 Category tabs

- Height: 30px.
- Active tab fill: `#272738`.
- Radius: 8px.
- Label and count share a baseline.
- Inactive tabs are transparent with dim text.
- Use small horizontal gaps; do not turn this into a wide segmented control.

### 14.3 Skill rows

The list uses a 78px vertical pitch.

- Leading outlined icon circle: 42px.
- Title: 13px medium.
- Description: 12px muted, one line, ellipsis.
- Scope label: 12px muted, right aligned before the toggle.
- Toggle: 34 × 22px.
- No heavy row separator or card background.
- Hover may use an extremely subtle canvas step.
- Toggle center positions must remain aligned across all rows.

## 15. Controls

### 15.1 Buttons

Most actions are neutral, not lavender.

**Neutral toolbar button**

- Height: 30px.
- Radius: 8px.
- Background: transparent or `#292A3B`.
- Border: faint.
- Text: 12–13px.
- Hover: one surface step lighter.

**Compact accent button**

Use only where the reference uses lavender, such as Update.

- Height: 24px.
- Pill radius.
- Background: `#CBA7F7`.
- Hover: `#D8BCF9`.
- Text: dark inverse.

**Icon button**

- 30 × 30px.
- Icon 15–16px.
- Radius: 8px.
- Transparent default; `#272738` or `#292A3B` active.

Do not invent a large purple CTA style.

### 15.2 Inputs

- Default height: 32px.
- Radius: 8px.
- Background: `#292A3B` or the component-specific sampled surface.
- Border: `#434559`.
- Placeholder: `#7F849C`.
- Focus: slightly brighter border; no blue browser glow.
- Search icon: 14px.

### 15.3 Pills and keycaps

- Height: 20–24px.
- Radius: full.
- Background: a dark surface, never a saturated status fill.
- Use semantic color for text or a tiny dot.
- Inline command chips use 12px mono and a 4px radius rather than a large pill.

## 16. Icons and imagery

Use Lucide, SF Symbols, or a single equivalent outline family.

- Standard size: 16px.
- Dense file-tree size: 14px.
- Topbar size: 15–16px.
- Stroke: 1.75–2px.
- Default color inherits text-muted.
- File-type icons may be cyan, green, blue, or purple.
- Avatars and editor logos are the only regularly filled imagery.
- Do not use emoji as interface icons.

## 17. Elevation and glass

Normal cards are flat. Use no shadow on settings cards, file cards, review rows, or sidebar rows.

Shadows are limited to:

- The outer app window.
- The floating composer.
- Environment, commit, PR, hover-preview, and Pi runtime popovers.

The Pi runtime menu alone uses noticeable translucency and backdrop blur. The environment and commit/PR panels should read as mostly solid `#2E2F40` surfaces.

No gradients are allowed except unavoidable antialiasing or a deliberately specified translucent overlay. Do not add decorative glows.

## 18. Motion

Motion is fast and native.

- Hover: 90ms ease-out.
- Press: 70ms ease-out.
- Toggle: 140ms cubic-bezier(0.2, 0, 0, 1).
- Popover open: 120ms cubic-bezier(0.16, 1, 0.3, 1).
- Popover close: 90ms ease-in.
- Expand/collapse: 140ms ease-out.

Popover open transform:

```css
from { opacity: 0; transform: translateY(-4px) scale(0.985); }
to   { opacity: 1; transform: translateY(0) scale(1); }
```

Do not use spring bounce, large slide transitions, hover scaling, or animated gradients.

## 19. Accessibility

- Preserve visible keyboard focus with a 1–2px low-chroma lavender or bright border.
- Every icon-only control must have an accessible label.
- Success, failure, running, and disabled states must include text or icon meaning, not color alone.
- Maintain practical AA contrast for body text.
- Support reduced motion by removing transforms and shortening opacity transitions.
- Keep hit targets at least 30px for dense desktop controls; use invisible padding where the visual icon is smaller.

## 20. Implementation variables

Use these variables directly. Component code must not hardcode neighboring shades.

```css
:root {
  color-scheme: dark;

  --outside: #000000;
  --window-border: #696974;
  --shell-deep: #1a1a28;
  --canvas: #1e1e2e;
  --sidebar: #43444e;
  --sidebar-edge: #42434d;
  --sidebar-control: #454953;
  --sidebar-active: #4c505a;

  --card: #262738;
  --card-chat: #262736;
  --review-header: #262637;
  --tab-active: #272738;
  --input: #292a3b;
  --selected: #2c2d3d;
  --popover: #2e2f40;
  --popover-hover: #3a3c4e;

  --surface-border: #343547;
  --control-border: #434559;
  --divider: #2d2d3e;

  --text-primary: #cdd6f5;
  --text-normal: rgba(205, 214, 245, 0.88);
  --text-sidebar: rgba(205, 214, 245, 0.85);
  --text-muted: #9399b2;
  --text-dim: #7f849c;
  --text-disabled: rgba(147, 153, 178, 0.52);

  --accent: #cba7f7;
  --accent-hover: #d8bcf9;
  --accent-pressed: #b894e7;
  --accent-muted: #8873ab;

  --success: #a6e4a1;
  --danger: #f38ba8;
  --warning: #f9e2af;
  --info: #89b4fa;
  --teal: #95e2d5;

  --diff-add: #374043;
  --diff-add-gutter: #1d231b;
  --diff-delete: #453244;
  --diff-delete-gutter: #25191c;
  --diff-fold: #3b3b49;
  --diff-fold-inner: #333342;
  --diff-hatch-a: #242434;
  --diff-hatch-b: #2d2d3c;

  --font-ui: -apple-system, BlinkMacSystemFont, "SF Pro Text", Inter, "Segoe UI", sans-serif;
  --font-display: -apple-system, BlinkMacSystemFont, "SF Pro Display", Inter, "Segoe UI", sans-serif;
  --font-mono: "SF Mono", "JetBrains Mono", Menlo, Consolas, monospace;

  --radius-micro: 4px;
  --radius-small: 6px;
  --radius-control: 8px;
  --radius-card: 10px;
  --radius-popover: 16px;
  --radius-window: 20px;

  --sidebar-width: 324px;
  --topbar-height: 50px;
  --sidebar-row-height: 34px;
  --chat-column: 800px;
  --composer-height: 112px;
  --terminal-height: 302px;
  --file-tree-width: 314px;
  --settings-column: 725px;
  --skills-column: 780px;
  --commit-popover-width: 456px;

  --shadow-window: 0 24px 80px rgba(0, 0, 0, 0.48);
  --shadow-composer: 0 10px 30px rgba(0, 0, 0, 0.22);
  --shadow-popover: 0 14px 42px rgba(0, 0, 0, 0.34), 0 2px 8px rgba(0, 0, 0, 0.20);
}
```

### Reference shell grid

```css
.app-shell {
  display: grid;
  grid-template-columns: 324px 1px minmax(0, 1fr);
  width: 100%;
  height: 100%;
  overflow: hidden;
  border: 1px solid var(--window-border);
  border-radius: var(--radius-window);
  background: var(--canvas);
  box-shadow: var(--shadow-window);
}

.app-shell[data-layout="review-tree"] .workspace {
  display: grid;
  grid-template-columns: 754px 2px 845px;
}

.app-shell[data-layout="split-diff"] .workspace {
  display: grid;
  grid-template-columns: 652px 1px 950px;
}
```

At non-baseline widths, preserve these proportions only after preserving the fixed 324px sidebar and minimum usable pane widths. Do not scale the entire interface with CSS transforms.

## 21. Visual-regression acceptance checklist

A build is visually acceptable only when all applicable statements are true.

### Shell

- Window radius reads as 20px, not 12px or 28px.
- Sidebar is 324px at the baseline.
- Main canvas is exactly `#1E1E2E`.
- Sidebar is exactly `#43444E`.
- Topbar is 50px.
- Traffic lights are 14px.

### Sidebar

- Rows are 34px with 8px side inset.
- Active row is `#4C505A`.
- Pi runtime footer is pinned.
- Update pill is lavender.
- Pi runtime menu spans 304px and uses dark translucency.

### Chat

- Single-pane column and composer are 800px.
- Composer is approximately 112px high and 16px from the lower edge.
- Agent messages are plain timeline prose, not bubbles.
- File cards use `#262736`.
- Environment panel is approximately 328px wide and 16px from the right edge.

### Review

- Review rows and headers are square-edged.
- File list rows are 36px.
- File tree is 314px.
- Split columns are equal.
- Added background is `#374043`; deleted background is `#453244`.
- Diff line-height is 24px.

### Popovers

- Commit and PR popovers are approximately 456px wide.
- Background is `#2E2F40`.
- Selected menu row is `#3A3C4E`.
- No bright lavender panel fill.

### Settings and skills

- Settings content is 725px.
- Work-mode cards are 355 × 69px.
- Permission rows are about 99px.
- Toggle is 34 × 22px and lavender when on.
- Skills column is about 780px.
- Skill row pitch is 78px and icon circle is 42px.

### Prohibited drift

Reject the implementation when any of the following appear:

- A gray-blue accent replacing lavender.
- A 304px sidebar.
- A 760px single-chat composer.
- A 260px terminal.
- A 240px Pi runtime menu.
- A 380px commit popover.
- Large message bubbles.
- Bright blue focus rings.
- Generic neutral grays that remove the violet cast.
- Heavy shadows on ordinary cards.
- Rounded diff rows or code blocks.
- Large saturated primary buttons.

## 22. Do and do not

### Do

- Match the supplied compositions before adding new variants.
- Use exact tokens and explicit layout presets.
- Keep panes independently scrollable.
- Keep all high-frequency controls compact.
- Use lavender only for enabled/selected controls shown that way in the reference.
- Use semantic green/red only for statuses and diffs.
- Preserve exact paths, commands, branches, and counts in mono text.
- Run screenshot tests at the reference size for each major state.

### Do not

- Do not reinterpret this as a generic Catppuccin-themed dashboard.
- Do not replace the sidebar with a narrow 240px rail.
- Do not center all content across the entire window.
- Do not make chat messages into cards or bubbles.
- Do not improvise new surface colors.
- Do not use lavender as a broad brand fill.
- Do not add large gradients, glowing borders, or glass everywhere.
- Do not soften code and diff geometry with large radii.
- Do not let responsive behavior alter the desktop reference when sufficient space exists.
