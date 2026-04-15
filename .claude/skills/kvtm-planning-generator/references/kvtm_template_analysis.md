# KVTM Deck Template — Styling & Structure Reference

> Source file: `assets/kvtm_deck_template.xlsx`
> Last analyzed: 2026-04-13
> This file is the **joint source of truth** for all styling, structural, and formatting decisions
> when generating KVTM community planning decks.

---

## 1. Sheet Inventory

| # | Sheet name | Range | Purpose |
|---|-----------|-------|---------|
| 0 | `0. Overview` | A1:E14 | Monthly plan summary — key-value pairs |
| 1 | `1. Objective` | A1:F13 | Game & community objective + audience table |
| 2 | `2. Insight` | A1:D13 | Insight building — 4 sections |
| 3 | `3. BigIdea_KeyMsg` | A1:D13 | Big idea, key message, concept, visual direction |
| 4 | `4. Content House` | A1:G7 | Content pillars table |
| 5 | `5. Content Calendar` | A1:H7 | Weekly calendar grid |

---

## 2. Color System

### 2a. Sheet Accent Colors (used on title bar + section headers)

| Sheet | Color name | Hex | Tab color |
|-------|-----------|-----|-----------|
| 0. Overview | Dark Forest Green | `#2E7D32` | `#2E7D32` |
| 1. Objective | Dark Blue | `#1565C0` | `#1565C0` |
| 2. Insight | Dark Teal | `#00695C` | `#00695C` |
| 3. BigIdea_KeyMsg | Deep Purple | `#6A1B9A` | `#6A1B9A` |
| 4. Content House | Deep Orange | `#E65100` | `#E65100` |
| 5. Content Calendar | Dark Forest Green | `#2E7D32` | `#2E7D32` |

> Tab colors are set via `ws.sheet_properties.tabColor = "RRGGBB"` (6-char hex, no `#`).

### 2b. Content Cell Backgrounds

| Role | Hex | Used in |
|------|-----|---------|
| Label / key column | `#ECEFF1` | Sheet 0 col A, Sheet 5 col A (week labels), Sheet 1 table header row |
| Default data cell | `#F9F9F9` | Sheet 0 col B, Sheet 1 data rows, Sheet 4 data rows |
| Soft Yellow — seasonal/big idea | `#FFF9C4` | Sheet 2 Seasonal Insight, Sheet 3 Big Idea |
| Soft Green — positive/current | `#E8F5E9` | Sheet 1 Primary Objective, Current Users, Sheet 3 Visual Direction |
| Soft Blue — secondary/concept | `#E3F2FD` | Sheet 2 User Insight, Sheet 3 Concept/Mood |
| Soft Lavender — creative/insight | `#F3E5F5` | Sheet 2 Insight Statement, Sheet 3 Key Message |
| Soft Pink — churn/alert | `#FCE4EC` | Sheet 1 Churn Users |
| White | `#FFFFFF` | Sheet 5 calendar cells (default) |
| Light Gray | `#F5F5F5` | Sheet 5 calendar cells (alternating) |

### 2c. Calendar Legend Colors (Sheet 5, Row 2)

| Tag | Hex |
|-----|-----|
| `[Event]` | `#E8F5E9` |
| `[Minigame]` | `#FCE4EC` |
| `[Khoe]` | `#FFF3E0` |
| `[Meme]` | `#F5F5F5` |
| `[Holiday]` | `#EDE7F6` |
| `[Teasing]` | `#FFF9C4` |
| `[Release]` | `#E3F2FD` |

> Calendar cells must be colored to match their post tag (same hex as legend row).

### 2d. Text Colors

| Role | Hex |
|------|-----|
| Body text (all content cells) | `#212121` |
| Header / section label text | `#FFFFFF` |
| Tag label text in Content House col B | `#E65100` |

---

## 3. Typography

| Element | Font | Size | Bold | Color |
|---------|------|------|------|-------|
| Sheet title (Row 1) — default | Calibri | 14pt | Yes | `#FFFFFF` |
| Sheet title (Row 1) — Overview only | Calibri | 16pt | Yes | `#FFFFFF` |
| Section sub-header | Calibri | 11pt | Yes | `#FFFFFF` |
| Key Message highlight (Sheet 3, A7) | Calibri | 14pt | Yes | `#212121` |
| Community Objective text (Sheet 1, A7) | Calibri | 12pt | Yes | `#212121` |
| Standard body text | Calibri | 11pt | No | `#212121` |
| Table body text (Sheets 1, 4) | Calibri | 10pt | No | `#212121` |
| Tag label col B (Sheet 4) | Calibri | 10pt | Yes | `#E65100` |
| Calendar cell content | Calibri | 9pt | No | `#212121` |
| Legend row (Sheet 5, Row 2) | Calibri | 8pt | Yes | `#212121` |
| Secondary objective (Sheet 1, A8) | Calibri | 10pt | No | `#212121` |

**Font is Calibri throughout — no exceptions.**

---

## 4. Layout & Structure

### 4a. Universal Row Pattern (all sheets)

```
Row 1  → Full-width title bar (dark accent, white bold text)
Row 2  → Spacer row (transparent, NO border, no content)
Row 3+ → Content
```

### 4b. Section Pattern (Sheets 2, 3 — single-column)

```
[dark accent header row]   ← section name, white bold text
[pastel content row]       ← textarea, wrapText, top-aligned
[spacer row]               ← transparent, no border
[dark accent header row]
[pastel content row]
[spacer row]
... × 4 sections
```

### 4c. Column Widths

**Sheet 0 — Overview**
| Col | Width | Role |
|-----|-------|------|
| A | 22 | Label (key) |
| B | 60 | Value (merged B:E) |
| C, D, E | 1pt | Phantom cols (border extension only) |

**Sheet 1 — Objective**
| Col | Width |
|-----|-------|
| A | 18 |
| B | 28 |
| C | 36 |
| D | 36 |

**Sheet 2 — Insight**
| Col | Width |
|-----|-------|
| A | 70 (merged A:D for all rows) |
| B, C, D | 1pt (phantom) |

**Sheet 3 — BigIdea_KeyMsg**
| Col | Width |
|-----|-------|
| A | 80 (merged A:D for all rows) |
| B, C, D | 1pt (phantom) |

**Sheet 4 — Content House**
| Col | Width | Header |
|-----|-------|--------|
| A | 20 | Pillar |
| B | 22 | Tag |
| C | 30 | Target |
| D | 35 | Frequency |
| E | 25 | Objective |
| F | 22 | Tactic |

**Sheet 5 — Content Calendar**
| Col | Width | Role |
|-----|-------|------|
| A | 10 | Week label |
| B–H | 24 each | Mon–Sun |

### 4d. Row Heights

| Context | Height |
|---------|--------|
| Title row (Row 1) | 36pt (Overview: 40pt) |
| Section header rows | 28–30pt |
| Standard content rows | 28–45pt |
| Large textarea content | 45–65pt |
| Calendar data rows | 80pt |
| Spacer rows | 6pt (use `ws.row_dimensions[n].height = 6`) |

### 4e. Merged Cell Patterns

**Sheet 0:** `A1:E1` (title). Each value row: `B{n}:E{n}`.
**Sheet 1:** `A1:F1` (title). Section headers and full-span rows: `A{n}:F{n}`.
**Sheet 2:** `A1:D1` (title). Every row: `A{n}:D{n}`.
**Sheet 3:** `A1:D1` (title). Every row: `A{n}:D{n}`.
**Sheet 4:** `A1:G1` (title). No merges in data rows.
**Sheet 5:** `A1:H1` (title). No merges in data rows.

---

## 5. Borders

- **Content cells**: thin border on all 4 sides.
- **Spacer rows**: NO border (`Border()` with no sides set).
- **Phantom 1pt columns** (C, D, E on Sheet 0; B, C, D on Sheets 2, 3): set thin border to visually extend merged cell border.
- Apply borders to all 4 sides consistently — do not use partial borders.

---

## 6. Alignment

- `wrapText = True` on **all content cells**.
- `horizontal = 'left'`, `vertical = 'center'` for title and section headers.
- `horizontal = 'left'`, `vertical = 'top'` for body content cells.
- Spacer cells: no alignment settings needed.

---

## 7. Sheet-Specific Notes

### Sheet 1 — Objective: Audience Table Colors

| Row | User type | Background |
|-----|-----------|-----------|
| Header row | — | `#ECEFF1` |
| Current Users | Active players | `#E8F5E9` (soft green) |
| Churn Users | Lapsed players | `#FCE4EC` (soft pink) |

### Sheet 3 — BigIdea_KeyMsg: Key Message Emphasis

The Key Message cell (A7) uses **size 14pt bold** with `#F3E5F5` background — largest text in the file. This is intentional: the key message is the most important line in the deck.

### Sheet 4 — Content House: Tag Text Color

Column B (Tag column) uses `#E65100` text color with bold to visually distinguish tags from other body text. Header row (Row 3) uses full `#E65100` background with white text.

### Sheet 5 — Content Calendar: Cell Coloring Rules

1. Legend row (Row 2): each tag type cell has its own background color (see 2c above).
2. Day header row (Row 3): full `#2E7D32` background, white text.
3. Week label column (A): `#ECEFF1` background, bold, size 10.
4. Calendar data cells: **must be colored to match their post tag**. If a cell contains a `[Minigame]` post, its background = `#FCE4EC`. Default empty cells = `#FFFFFF`.

---

## 8. What Is Fully Reproducible

All elements are fully reproducible with openpyxl:
- ✅ All cell colors (exact hex codes documented above)
- ✅ All fonts (Calibri — system font, always available)
- ✅ All text sizes, bold, and color variants
- ✅ Borders (thin, all 4 sides)
- ✅ Merged cells (exact ranges documented above)
- ✅ Row heights and column widths
- ✅ wrapText and alignment
- ✅ Tab colors
- ✅ All content text

**No images, no formulas, no conditional formatting, no data validation** — file is plain-text content only.
