# Session Notes — Visual Style Reference

Last updated: 2026-03-25

File styled: `orchestrator-buckets.html`
Style inspiration: titan.com — premium financial minimalism, dark header + light content, serif headings, orange accent

---

## Color tokens (CSS variables)

```css
:root {
  --bg-dark: #111111;        /* page header background */
  --bg-light: #f5f5f0;       /* content area background (body) */
  --surface: #ffffff;         /* card background */
  --surface-2: #f8f8f5;      /* subgroup headers, hover states */
  --border: #e8e8e4;          /* card and row borders */
  --text-primary: #111111;   /* headings, strong text */
  --text-secondary: #666666; /* body text, descriptions */
  --text-muted: #aaaaaa;     /* numbers, labels, placeholders */
  --accent: #FF9900;          /* orange — all highlights */
  --accent-dim: rgba(255,153,0,0.07); /* drift row tint */
  --mono: "SF Mono", "Fira Code", "Courier New", monospace;
  --serif: Georgia, "Times New Roman", serif;
}
```

---

## Page layout

**Structure:**
1. `.page-header` — full-width dark strip (`background: #111111`), no max-width on the div itself
2. `.content-wrap` — wraps everything below the header (`padding: 36px 24px 80px; background: #f5f5f0`)
3. All inner content (`.legend`, `.section-label`, `.stack`) uses `max-width: 820px; margin: 0 auto`

**Page header inner elements:**
- `h1` and `p` each get `max-width: 820px; margin: 0 auto; display: block` to center content within the dark strip
- Header padding: `56px 24px 48px`

---

## Typography

| Element | Font | Size | Weight | Color |
|---------|------|------|--------|-------|
| Page `h1` | Georgia (serif) | 26px | normal (400) | #ffffff |
| Page subtitle `p` | sans-serif | 13px | normal | #777 |
| Plan card title | Georgia (serif) | 16px | normal (400) | --text-primary |
| Bucket title | sans-serif | 14px | 600 | --text-primary |
| Instruction text | sans-serif | 13px | normal | #333 |
| Subgroup label | sans-serif | 10px | 700 | --text-secondary |
| Section labels | sans-serif | 10px | 700 | --text-muted |
| Instruction numbers | monospace | 11px | 600 | --text-muted |
| Code inline | monospace | 11px | normal | #555 |
| Tags (drift, ux) | sans-serif | 10px | 700/600 | see tags below |

Section labels and subgroup labels: `text-transform: uppercase; letter-spacing: 0.12em`

---

## Cards

```css
.card, .plan-card {
  background: #ffffff;
  border: 1px solid #e8e8e4;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 1px 4px rgba(0,0,0,0.06);
}
```

**Bucket header left-border colors (inline styles on bucket headers):**
- Bucket 1 (engineering source): `border-left-color: #111` (default from CSS)
- Buckets 2 & 3 (pipeline-injected): `border-left-color: #888`
- Bucket 4 (registry-injected): `border-left-color: #ccc`

**Bucket number circle colors (inline styles):**
- Bucket 1: `background: #111` (default from CSS)
- Buckets 2 & 3: `background: #888`
- Bucket 4: `background: #bbb`

---

## Tags

**"may drift" tag:**
```css
background: #FF9900;
color: #000;
font-size: 10px;
font-weight: 700;
padding: 1px 6px;
border-radius: 4px;
letter-spacing: 0.03em;
```
- Also: drift rows get `border-left: 2px solid #FF9900` and `background: rgba(255,153,0,0.07)`
- In the legend, this tag is set as an inline style

**"UX concern" tag:**
```css
border: 1px solid #ccc;
color: #666666;
font-size: 10px;
font-weight: 600;
padding: 1px 6px;
border-radius: 4px;
```

---

## Accent usage (orange #FF9900)

Orange is used in exactly these places:
- "may drift" tag background
- Drift row left-border (`border-left: 2px solid var(--accent)`)
- Drift row background tint (`rgba(255,153,0,0.07)`)
- Notice bars: `background: rgba(255,153,0,0.06); border-bottom: rgba(255,153,0,0.18); color: #885500`
- Plan card header left-border (`border-left: 3px solid var(--accent)`)
- Plan card icon circle (background)
- Plan part "1" filled circle (current task)
- Order-of-operations step circles (active steps)

---

## Plan section specifics

Plan section is **not an accordion** — all content always visible.

- Plan card header: left-border orange, icon circle orange with `→` in black
- Plan title: Georgia serif, 16px, normal weight
- Part numbers: outlined circles (`border: 1.5px solid --text-muted`) except part 1 = filled orange
- Part body indented `58px` from left to align under the title text
- Plan intro: `color: #666; line-height: 1.7`
- Ops section has `background: #f8f8f5` (surface-2) to differentiate

---

## Subgroup / accordion behavior

4-bucket cards are still collapsible accordions (click to open/close).
Within each bucket, subgroups (Routing Contract, Identity Rules, etc.) are also collapsible.
Plan section parts are NOT collapsible — body always shown.

---

## Legend bar colors (inline styles)

```html
<div class="legend-bar" style="background:#111"></div>  Engineering source file
<div class="legend-bar" style="background:#999"></div>  Pipeline-injected
<div class="legend-bar" style="background:#ccc"></div>  Registry-injected
```

---

## Hover states

| Element | Hover background |
|---------|-----------------|
| Bucket header | `#f8f8f5` (surface-2) |
| Subgroup header | `#efefeb` |
| Instruction row | `#f8f8f5` (surface-2) |
| Drift row | `rgba(255,153,0,0.11)` |

---

## Files changed

- `orchestrator-buckets.html` — full style overhaul applied this session
- No other files changed

---

## What was NOT changed

- All HTML content (instruction text, bucket data, plan text) is identical to before
- Accordion JS logic is unchanged
- 4-bucket structure unchanged
- Plan section non-accordion state (set in previous session) preserved
