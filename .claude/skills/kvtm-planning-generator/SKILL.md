---
name: kvtm:planning-generator
description: Generate complete monthly Facebook fanpage content plans for a brand as a branded Excel file (.xlsx). Use when asked to create a monthly plan, content calendar, planning deck, or community plan document. Extends document-skills/xlsx with brand-aware planning intelligence and exact template reproduction.
extends: document-skills/xlsx
---

# KVTM Planning Generator

## Overview

This skill generates a complete monthly community planning deck as an Excel file matching the branded template exactly. It covers the full planning framework: Overview → Objective → Insight → Big Idea/Key Message → Content House → Content Calendar.

**Assets:**
- `assets/kvtm_deck_template.xlsx` — branded base template (reference for structure only; output is generated fresh via openpyxl, not modified from this file)
- `references/kvtm_template_analysis.md` — complete styling, color, font, and structural spec

---

## Trigger Conditions

Invoke this skill when the user asks to:
- Create / generate a monthly content plan or planning deck
- Build a content calendar for a specific month
- Produce the monthly Excel planning document

---

## Step 1 — Load Brand Context

Before building any content, read these project files:

```
_content/kvtm_game_context.md          ← brand voice, characters, tone, audience
_content/kvtm_planning_framework.md   ← decision tree, insight formula, phase structure, KPIs
_template/kvtm_content_pillars.md      ← pillar definitions, caption structures, performance data
_content/kvtm_lesson_learnt.md        ← historical learnings (check before recommending tactics)
_template/kvtm_content_performance.md  ← performance benchmarks per pillar
```

---

## Step 2 — Gather Planning Brief

Collect or infer from the user's message:

| Field | Required | Default if not given |
|-------|----------|---------------------|
| Month & year | Yes | Ask |
| Game status | Yes | Ask (has event? idle?) |
| Event name | If event | — |
| Event date range | If event | — |
| Event description | If event | — |
| Any special occasions / holidays that month | Infer from `kvtm_planning_framework.md` holiday calendar | |

If information is missing and cannot be inferred, ask **one** grouped question covering all gaps before proceeding.

---

## Step 3 — Build the Plan

Follow the decision tree from `kvtm_planning_framework.md`. Work through each sheet's content before writing any code.

### Sheet 0 — Overview (summary fields)
Derive all 12 fields from the brief + planning work done in Steps 3.2–3.5.

### Sheet 1 — Objective
- **Game Objective**: What does the game team want this month?
- **Community Objective** (Primary): 1 sentence. Usually one of: brand visibility / DAU / event awareness / retention.
- **Community Objective** (Secondary): Optional support goal.
- **Target Audience table**: Fill Current Users + Churn Users rows. Add New Users row only if there is a boost plan.

### Sheet 2 — Insight
Apply the insight formula from `kvtm_planning_framework.md`:
- **Seasonal Insight**: What is the user feeling/doing this time of year?
- **User Insight**: Optional game-specific user tension. Use "—" if none.
- **Product Role**: How does the game/fanpage serve the user's emotional state?
- **Insight Statement**: Combined 2–3 sentence human truth + game's role.

### Sheet 3 — Big Idea / Key Message
- **Big Idea**: `[Solution] + [Context]` format. ≤15 words.
- **Key Message**: ≤8 từ. Must have rhythm or rhyme where possible.
- **Concept / Mood**: 2–4 sentences expanding the big idea. Sets the creative tone.
- **Key Visual Direction**: Color palette, character poses, mood reference. Must reference `kvtm_game_context.md` color palette for the season.

### Sheet 4 — Content House
Define 4–5 pillars for the month. Each pillar must have:
- Name (e.g., "Minigame / Câu Đố")
- Tag: `[Minigame]`, `[Event]`, `[Khoe]`, `[Meme]`, `[Holiday]`, `[Teasing]`, or `[Release]`
- Target: which user segment
- Frequency: posts/month
- Objective: what this pillar achieves
- Tactic: specific execution approach (1–3 sentences, actionable)

**Mandatory rules from CLAUDE.md:**
- Minimum 2 Minigame posts per month — always include a Minigame pillar
- Occasion/Holiday pillar when any holiday exists that month
- Do not fabricate game features, events, or items not briefed

### Sheet 5 — Content Calendar
Build the weekly grid. Use the normal month rhythm from `kvtm_planning_framework.md`:
```
Tuần 1: Occasion/Holiday (if any) + Minigame #1 or Trend
Tuần 2: Feature remind (only if real feature exists) + Meme/Relatable
Tuần 3: Khoe vườn + Minigame #2
Tuần 4: Trend bắt trend (if any) + Occasion/Holiday end of month
```
For each scheduled post, include:
- Tag: e.g., `[Minigame]`
- Date: dd/mm
- Post type label in brackets
- Brief summary (title + mechanic/key visual + any timing notes)

---

## Step 4 — Generate the Excel File

Use openpyxl. **Do not modify the template file directly** — generate a fresh workbook following the spec in `references/kvtm_template_analysis.md`.

### Python Helper Library

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side

# ── Color constants ─────────────────────────────────────────────────────────
C = {
    # Sheet accent colors
    'green':    '2E7D32',   # Sheet 0 Overview, Sheet 5 Calendar
    'blue':     '1565C0',   # Sheet 1 Objective
    'teal':     '00695C',   # Sheet 2 Insight
    'purple':   '6A1B9A',   # Sheet 3 BigIdea_KeyMsg
    'orange':   'E65100',   # Sheet 4 Content House
    # Content cell backgrounds
    'label':    'ECEFF1',   # Key/label column
    'data':     'F9F9F9',   # Default data cells
    'yellow':   'FFF9C4',   # Seasonal insight, Big Idea
    'g_soft':   'E8F5E9',   # Primary objective, Current Users, Visual Direction
    'b_soft':   'E3F2FD',   # User Insight, Concept/Mood
    'lav':      'F3E5F5',   # Insight Statement, Key Message
    'pink':     'FCE4EC',   # Churn Users, [Minigame] calendar cells
    'org_soft': 'FFF3E0',   # [Khoe] calendar cells
    'gray':     'F5F5F5',   # [Meme] calendar cells, alternating
    'prp_soft': 'EDE7F6',   # [Holiday] calendar cells
    'cyan':     'E0F7FA',   # Special calendar cells
    'white':    'FFFFFF',   # Default calendar cells
    # Text
    'txt':      '212121',
    'txt_w':    'FFFFFF',
    'txt_org':  'E65100',   # Tag text in Content House col B
}

# Calendar tag → background color mapping
TAG_BG = {
    '[Event]':    'E8F5E9',
    '[Minigame]': 'FCE4EC',
    '[Khoe]':     'FFF3E0',
    '[Meme]':     'F5F5F5',
    '[Holiday]':  'EDE7F6',
    '[Teasing]':  'FFF9C4',
    '[Release]':  'E3F2FD',
}

# Tab colors per sheet name
TAB_COLORS = {
    '0. Overview':         '2E7D32',
    '1. Objective':        '1565C0',
    '2. Insight':          '00695C',
    '3. BigIdea_KeyMsg':   '6A1B9A',
    '4. Content House':    'E65100',
    '5. Content Calendar': '2E7D32',
}

# ── Style factories ─────────────────────────────────────────────────────────
def fill(hex_color):
    return PatternFill('solid', fgColor=hex_color)

def font(color='212121', size=11, bold=False):
    return Font(name='Calibri', size=size, bold=bold, color=color)

def align(wrap=True, h='left', v='top'):
    return Alignment(wrapText=wrap, horizontal=h, vertical=v)

def border():
    s = Side(style='thin')
    return Border(left=s, right=s, top=s, bottom=s)

def noborder():
    return Border()

# ── Cell helpers ─────────────────────────────────────────────────────────────
def title(ws, merge_range, text, accent, size=14):
    """Full-width title bar (Row 1)."""
    ws.merge_cells(merge_range)
    c = ws[merge_range.split(':')[0]]
    c.value = text
    c.fill = fill(accent)
    c.font = font(C['txt_w'], size, bold=True)
    c.alignment = align(wrap=True, h='left', v='center')
    c.border = border()
    ws.row_dimensions[1].height = 40 if size == 16 else 36

def sec_hdr(ws, row, col_start, col_end, text, accent, row_h=30):
    """Section sub-header row (dark accent background, white text)."""
    start = f'{col_start}{row}'
    end   = f'{col_end}{row}'
    ws.merge_cells(f'{start}:{end}')
    c = ws[start]
    c.value = text
    c.fill = fill(accent)
    c.font = font(C['txt_w'], 11, bold=True)
    c.alignment = align(wrap=True, h='left', v='center')
    c.border = border()
    ws.row_dimensions[row].height = row_h

def content(ws, row, col_start, col_end, text, bg,
            bold=False, size=11, row_h=None):
    """Content data cell (pastel background, dark text)."""
    start = f'{col_start}{row}'
    end   = f'{col_end}{row}'
    ws.merge_cells(f'{start}:{end}')
    c = ws[start]
    c.value = text
    c.fill = fill(bg)
    c.font = font(C['txt'], size, bold=bold)
    c.alignment = align(wrap=True, h='left', v='top')
    c.border = border()
    if row_h:
        ws.row_dimensions[row].height = row_h

def label(ws, row, col, text, row_h=28):
    """Key/label cell (Sheet 0 col A pattern)."""
    c = ws[f'{col}{row}']
    c.value = text
    c.fill = fill(C['label'])
    c.font = font(C['txt'], 11, bold=True)
    c.alignment = align(wrap=True, h='left', v='center')
    c.border = border()
    ws.row_dimensions[row].height = row_h

def value_cell(ws, row, col_start, col_end, text, row_h=28):
    """Value cell (Sheet 0 col B pattern)."""
    ws.merge_cells(f'{col_start}{row}:{col_end}{row}')
    c = ws[f'{col_start}{row}']
    c.value = text
    c.fill = fill(C['data'])
    c.font = font(C['txt'], 11, bold=False)
    c.alignment = align(wrap=True, h='left', v='top')
    c.border = border()
    ws.row_dimensions[row].height = row_h

def spacer(ws, row, n_cols=6):
    """Spacer row: transparent, no border."""
    ws.row_dimensions[row].height = 6
    for col in range(1, n_cols + 1):
        c = ws.cell(row=row, column=col)
        c.fill = PatternFill()
        c.border = noborder()

def phantom_borders(ws, row, cols, row_h=None):
    """Set thin borders on phantom 1pt columns so merged cell border extends."""
    for col in cols:
        c = ws[f'{col}{row}']
        c.border = border()
    if row_h:
        ws.row_dimensions[row].height = row_h

def set_tab_color(ws):
    ws.sheet_properties.tabColor = TAB_COLORS[ws.title]
```

---

### Sheet 0 — Overview

```python
def build_overview(wb, d):
    ws = wb.create_sheet('0. Overview')
    set_tab_color(ws)
    ws.column_dimensions['A'].width = 22
    ws.column_dimensions['B'].width = 60
    ws.column_dimensions['C'].width = 1
    ws.column_dimensions['D'].width = 1
    ws.column_dimensions['E'].width = 1

    title(ws, 'A1:E1', f"BRAND COMMUNITY PLAN — OVERVIEW", C['green'], size=16)
    spacer(ws, 2, n_cols=5)

    rows = [
        ('Period',              d['period'],             28),
        ('Ngày tạo',            d['creation_date'],      28),
        ('Game Status',         d['game_status'],        28),
        ('Event / Feature',     d['event_name'],         28),
        ('Mô tả',               d['event_desc'],         45),
        ('Primary Objective',   d['primary_objective'],  28),
        ('Secondary Objective', d['secondary_objective'],28),
        ('Key Message',         d['key_message'],        28),
        ('Big Idea',            d['big_idea'],           28),
        ('Insight',             d['insight_summary'],    45),
        ('Số bài dự kiến',      d['post_count'],         28),
        ('Boost Post',          d['boost'],              28),
    ]
    for i, (k, v, h) in enumerate(rows, start=3):
        label(ws, i, 'A', k, row_h=h)
        value_cell(ws, i, 'B', 'E', v, row_h=h)
        phantom_borders(ws, i, ['C', 'D', 'E'])
```

`d` dict keys for this sheet:
`period`, `creation_date`, `game_status`, `event_name`, `event_desc`,
`primary_objective`, `secondary_objective`, `key_message`, `big_idea`,
`insight_summary`, `post_count`, `boost`

---

### Sheet 1 — Objective

```python
def build_objective(wb, d):
    ws = wb.create_sheet('1. Objective')
    set_tab_color(ws)
    ws.column_dimensions['A'].width = 18
    ws.column_dimensions['B'].width = 28
    ws.column_dimensions['C'].width = 36
    ws.column_dimensions['D'].width = 36

    title(ws, 'A1:F1', 'GAME → COMMUNITY OBJECTIVE', C['blue'], size=14)
    spacer(ws, 2, n_cols=6)

    sec_hdr(ws, 3, 'A', 'F', 'GAME OBJECTIVE', C['blue'])
    content(ws, 4, 'A', 'F', d['game_objective'], C['data'], row_h=36)
    spacer(ws, 5, n_cols=6)

    sec_hdr(ws, 6, 'A', 'F', 'COMMUNITY OBJECTIVE', C['blue'])
    # Primary objective — green highlight, bold, size 12
    ws.merge_cells('A7:F7')
    c7 = ws['A7']
    c7.value = d['primary_objective']
    c7.fill = fill(C['g_soft'])
    c7.font = font(C['txt'], 12, bold=True)
    c7.alignment = align(wrap=True, h='left', v='top')
    c7.border = border()
    ws.row_dimensions[7].height = 36
    # Secondary objective
    content(ws, 8, 'A', 'F', f"Secondary: {d['secondary_objective']}",
            C['data'], size=10, row_h=28)
    spacer(ws, 9, n_cols=6)

    sec_hdr(ws, 10, 'A', 'F', 'TARGET AUDIENCE', C['blue'])

    # Table header
    hdr_cols = [('A', 'User Type'), ('B', 'Profile'), ('C', 'Objective'), ('D', 'Tactic')]
    for col, label_text in hdr_cols:
        c = ws[f'{col}11']
        c.value = label_text
        c.fill = fill(C['label'])
        c.font = font(C['txt'], 10, bold=True)
        c.alignment = align(wrap=True, h='left', v='center')
        c.border = border()
    ws.row_dimensions[11].height = 28

    # Current Users row — green
    for col, val in zip(['A','B','C','D'], d['current_users']):
        c = ws[f'{col}12']
        c.value = val
        c.fill = fill(C['g_soft'])
        c.font = font(C['txt'], 10)
        c.alignment = align(wrap=True, h='left', v='top')
        c.border = border()
    ws.row_dimensions[12].height = 36

    # Churn Users row — pink
    for col, val in zip(['A','B','C','D'], d['churn_users']):
        c = ws[f'{col}13']
        c.value = val
        c.fill = fill(C['pink'])
        c.font = font(C['txt'], 10)
        c.alignment = align(wrap=True, h='left', v='top')
        c.border = border()
    ws.row_dimensions[13].height = 36
```

`d` dict keys: `game_objective`, `primary_objective`, `secondary_objective`,
`current_users` (list of 4 strings: type/profile/objective/tactic),
`churn_users` (same structure)

---

### Sheet 2 — Insight

```python
def build_insight(wb, d):
    ws = wb.create_sheet('2. Insight')
    set_tab_color(ws)
    ws.column_dimensions['A'].width = 70
    ws.column_dimensions['B'].width = 1
    ws.column_dimensions['C'].width = 1
    ws.column_dimensions['D'].width = 1

    title(ws, 'A1:D1', 'INSIGHT', C['teal'], size=14)
    spacer(ws, 2, n_cols=4)

    sections = [
        (3, 4,  'SEASONAL INSIGHT',   d['seasonal_insight'],   C['yellow'], 60),
        (6, 7,  'USER INSIGHT (Optional)', d['user_insight'],  C['b_soft'], 60),
        (9, 10, 'PRODUCT ROLE',       d['product_role'],       C['g_soft'], 60),
        (12,13, 'INSIGHT STATEMENT',  d['insight_statement'],  C['lav'],    60),
    ]
    for hdr_row, cnt_row, hdr_text, cnt_text, cnt_bg, cnt_h in sections:
        sec_hdr(ws, hdr_row, 'A', 'D', hdr_text, C['teal'], row_h=30)
        phantom_borders(ws, hdr_row, ['B', 'C', 'D'])
        content(ws, cnt_row, 'A', 'D', cnt_text, cnt_bg, row_h=cnt_h)
        phantom_borders(ws, cnt_row, ['B', 'C', 'D'])
        if cnt_row < 13:
            spacer(ws, cnt_row + 1, n_cols=4)
```

`d` dict keys: `seasonal_insight`, `user_insight`, `product_role`, `insight_statement`

---

### Sheet 3 — Big Idea / Key Message

```python
def build_big_idea(wb, d):
    ws = wb.create_sheet('3. BigIdea_KeyMsg')
    set_tab_color(ws)
    ws.column_dimensions['A'].width = 80
    ws.column_dimensions['B'].width = 1
    ws.column_dimensions['C'].width = 1
    ws.column_dimensions['D'].width = 1

    title(ws, 'A1:D1', 'BIG IDEA + KEY MESSAGE', C['purple'], size=14)
    spacer(ws, 2, n_cols=4)

    # Big Idea — yellow, bold, 11pt
    sec_hdr(ws, 3, 'A', 'D', 'BIG IDEA', C['purple'], row_h=30)
    content(ws, 4, 'A', 'D', d['big_idea'], C['yellow'], bold=True, size=11, row_h=65)
    spacer(ws, 5, n_cols=4)

    # Key Message — lavender, BOLD 14pt (largest text in file)
    sec_hdr(ws, 6, 'A', 'D', 'KEY MESSAGE', C['purple'], row_h=30)
    ws.merge_cells('A7:D7')
    km = ws['A7']
    km.value = d['key_message']
    km.fill = fill(C['lav'])
    km.font = font(C['txt'], 14, bold=True)
    km.alignment = align(wrap=True, h='left', v='center')
    km.border = border()
    ws.row_dimensions[7].height = 55
    phantom_borders(ws, 7, ['B', 'C', 'D'])
    spacer(ws, 8, n_cols=4)

    # Concept / Mood — blue soft
    sec_hdr(ws, 9, 'A', 'D', 'CONCEPT / MOOD', C['purple'], row_h=30)
    content(ws, 10, 'A', 'D', d['concept_mood'], C['b_soft'], row_h=65)
    spacer(ws, 11, n_cols=4)

    # Key Visual Direction — green soft
    sec_hdr(ws, 12, 'A', 'D', 'KEY VISUAL DIRECTION', C['purple'], row_h=30)
    content(ws, 13, 'A', 'D', d['visual_direction'], C['g_soft'], row_h=65)

    for phantom_row in [3,4,6,7,9,10,12,13]:
        phantom_borders(ws, phantom_row, ['B', 'C', 'D'])
```

`d` dict keys: `big_idea`, `key_message`, `concept_mood`, `visual_direction`

---

### Sheet 4 — Content House

```python
def build_content_house(wb, pillars):
    ws = wb.create_sheet('4. Content House')
    set_tab_color(ws)
    widths = {'A':20, 'B':22, 'C':30, 'D':35, 'E':25, 'F':22}
    for col, w in widths.items():
        ws.column_dimensions[col].width = w

    title(ws, 'A1:G1', 'CONTENT HOUSE', C['orange'], size=14)
    spacer(ws, 2, n_cols=7)

    # Header row
    headers = [('A','Pillar'),('B','Tag'),('C','Target'),
               ('D','Frequency'),('E','Objective'),('F','Tactic')]
    for col, txt in headers:
        c = ws[f'{col}3']
        c.value = txt
        c.fill = fill(C['orange'])
        c.font = font(C['txt_w'], 10, bold=True)
        c.alignment = align(wrap=True, h='left', v='center')
        c.border = border()
    ws.row_dimensions[3].height = 28

    # Data rows
    for i, p in enumerate(pillars, start=4):
        cols = ['A','B','C','D','E','F']
        vals = [p['name'], p['tag'], p['target'],
                p['frequency'], p['objective'], p['tactic']]
        for col, val in zip(cols, vals):
            c = ws[f'{col}{i}']
            c.value = val
            c.fill = fill(C['data'])
            c.border = border()
            c.alignment = align(wrap=True, h='left', v='top')
            if col == 'A':
                c.font = font(C['txt'], 11, bold=True)
            elif col == 'B':
                # Tag label: orange bold text
                c.font = font(C['txt_org'], 10, bold=True)
            else:
                c.font = font(C['txt'], 10)
        ws.row_dimensions[i].height = 50
```

`pillars` — list of dicts, each with keys: `name`, `tag`, `target`, `frequency`, `objective`, `tactic`

---

### Sheet 5 — Content Calendar

```python
def build_calendar(wb, title_text, weeks):
    """
    weeks: list of dicts with keys:
        label     — e.g. "Tuần 1"
        mon/tue/wed/thu/fri/sat/sun — cell content string or None
    """
    ws = wb.create_sheet('5. Content Calendar')
    set_tab_color(ws)
    ws.column_dimensions['A'].width = 10
    for col in ['B','C','D','E','F','G','H']:
        ws.column_dimensions[col].width = 24

    title(ws, 'A1:H1', title_text, C['green'], size=14)

    # Legend row (Row 2)
    legend = [
        ('A2', 'LEGEND:', C['label'],    C['txt'],    9),
        ('B2', '[Event]',  'E8F5E9',    C['txt'],    8),
        ('C2', '[Minigame]','FCE4EC',   C['txt'],    8),
        ('D2', '[Khoe]',   'FFF3E0',    C['txt'],    8),
        ('E2', '[Meme]',   'F5F5F5',    C['txt'],    8),
        ('F2', '[Holiday]','EDE7F6',    C['txt'],    8),
        ('G2', '[Teasing]','FFF9C4',    C['txt'],    8),
        ('H2', '[Release]','E3F2FD',    C['txt'],    8),
    ]
    for ref, txt, bg, fc, sz in legend:
        c = ws[ref]
        c.value = txt
        c.fill = fill(bg)
        c.font = font(fc, sz, bold=True)
        c.alignment = align(wrap=True, h='left', v='center')
        c.border = border()
    ws.row_dimensions[2].height = 20

    # Day header row (Row 3)
    day_headers = [('A3','TUẦN'),('B3','MONDAY'),('C3','TUESDAY'),
                   ('D3','WEDNESDAY'),('E3','THURSDAY'),('F3','FRIDAY'),
                   ('G3','SATURDAY'),('H3','SUNDAY')]
    for ref, txt in day_headers:
        c = ws[ref]
        c.value = txt
        c.fill = fill(C['green'])
        c.font = font(C['txt_w'], 10, bold=True)
        c.alignment = align(wrap=True, h='center', v='center')
        c.border = border()
    ws.row_dimensions[3].height = 28

    # Week data rows (Rows 4–7)
    day_cols = ['B','C','D','E','F','G','H']
    day_keys = ['mon','tue','wed','thu','fri','sat','sun']
    for i, week in enumerate(weeks, start=4):
        # Week label
        lbl = ws[f'A{i}']
        lbl.value = week['label']
        lbl.fill = fill(C['label'])
        lbl.font = font(C['txt'], 10, bold=True)
        lbl.alignment = align(wrap=True, h='left', v='center')
        lbl.border = border()

        for col, key in zip(day_cols, day_keys):
            cell_text = week.get(key)
            c = ws[f'{col}{i}']
            c.value = cell_text
            # Determine background from first tag found in text
            bg = C['white']
            if cell_text:
                for tag, tag_bg in TAG_BG.items():
                    if tag in cell_text:
                        bg = tag_bg
                        break
            c.fill = fill(bg)
            c.font = font(C['txt'], 9)
            c.alignment = align(wrap=True, h='left', v='top')
            c.border = border()
        ws.row_dimensions[i].height = 80
```

---

### Main Generator Function

```python
def generate_plan(d, output_path):
    """
    d — complete plan data dict combining all sheet data (see keys above)
    output_path — full path including filename, e.g.:
        'c:/AI Agent Marketing Team/KVTM/Community/plan/kvtm_monthly_plan_2026-06.xlsx'
    """
    wb = Workbook()
    wb.remove(wb.active)  # remove default sheet

    build_overview(wb, d)
    build_objective(wb, d)
    build_insight(wb, d)
    build_big_idea(wb, d)
    build_content_house(wb, d['pillars'])
    build_calendar(wb, d['calendar_title'], d['weeks'])

    wb.save(output_path)
    print(f'Saved: {output_path}')
```

---

## Step 5 — Output Convention

Save to:
```
c:/AI Agent Marketing Team/KVTM/Community/plan/kvtm_monthly_plan_YYYY-MM.xlsx
```

Examples:
- `kvtm_monthly_plan_2026-06.xlsx`
- `kvtm_monthly_plan_2026-07.xlsx`

---

## Step 6 — Quality Checklist

Before confirming completion, verify:

- [ ] All 6 sheets present and in correct order
- [ ] Tab colors set on all sheets (6 distinct colors)
- [ ] Title bar Row 1: correct accent color per sheet, white bold text
- [ ] Row 2: spacer (transparent, no border) on all sheets
- [ ] Key Message (Sheet 3, A7): size 14pt bold, lavender background
- [ ] Minigame posts: at least 2 in the calendar + in Content House pillars
- [ ] Minigame calendar cells: pink background `#FCE4EC`
- [ ] Content House col B (Tag): orange text `#E65100`, bold
- [ ] Calendar cells colored to match their tag type
- [ ] No invented game features, items, or events not briefed
- [ ] Footer appended to captions in Content Calendar if full captions are written
- [ ] File saved to `plan/` folder with correct naming convention

---

## Styling Quick Reference

For full details, see `references/kvtm_template_analysis.md`.

| Need | Value |
|------|-------|
| Font everywhere | Calibri |
| Body text color | `#212121` |
| White text (headers) | `#FFFFFF` |
| Borders | thin, all 4 sides |
| wrapText | True on all content cells |
| Spacer rows | transparent fill, no border, height=6 |
| Phantom cols (1pt) | thin border only, no fill, no value |
