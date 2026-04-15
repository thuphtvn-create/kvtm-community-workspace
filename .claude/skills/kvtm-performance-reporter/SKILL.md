---
name: kvtm:performance-reporter
description: Transform raw Facebook fanpage metrics into a structured monthly/campaign performance report for KVTM, and propose diff updates to dynamic files (lesson_learnt, content_performance). Use when producing performance analysis output — formatting, pillar breakdown tables, top/bottom performer profiling, and update proposals.
---

# KVTM Performance Reporter

Skill này **không** fetch data từ Facebook (đó là việc của `kvtm-performance-analyzer` agent + Facebook MCP). Nó chuẩn hóa báo cáo + đề xuất diff update cho dynamic files.

Does NOT handle: data fetching, running analysis models, publishing, caption writing.

## Security
- Never include raw user UID in report output (aggregate metrics only)
- Never overwrite dynamic files without user confirmation
- Always preview diff before ghi dynamic files

---

## Step 0 — Load Context

Required:
1. `_content/kvtm_game_context.md`
2. `_template/kvtm_content_pillars.md` — pillar definitions + KPI
3. `_template/kvtm_content_performance.md` — benchmark hiện tại
4. `_content/kvtm_lesson_learnt.md` — tránh recommend tactic đã flag

Optional:
5. `_sop/kvtm_publish_log_<YYYY-MM>.md` — cross-reference post đã đăng

---

## Step 1 — Receive Structured Data

Input từ analyzer:
```json
{
  "report_period": "monthly | campaign | custom",
  "month_or_campaign": "2026-04 | Tet-2026 | ...",
  "date_range": { "from": "YYYY-MM-DD", "to": "YYYY-MM-DD" },
  "page_level_metrics": {
    "total_reach": N,
    "total_engagement": N,
    "follower_start": N,
    "follower_end": N,
    "follower_delta": N,
    ...
  },
  "posts": [
    {
      "post_id": "internal_id",
      "fb_post_id": "...",
      "pillar": "Minigame | Event | Meme | ...",
      "published_at": "...",
      "reach": N,
      "reactions": N,
      "comments": N,
      "shares": N,
      "engagement_rate": percent,
      "caption_snippet": "..."
    },
    ...
  ],
  "community_metrics"?: {
    "total_valid_minigame_entries": N,
    "total_winners": N,
    "notable_feedback_themes": [...]
  }
}
```

Nếu thiếu field quan trọng → note trong report là "N/A", không đoán.

---

## Step 2 — Compute Breakdowns

### 2.1 Pillar Aggregation
Với mỗi pillar:
- Số post
- Avg reach
- Avg engagement rate
- Min/max reach
- Tổng comment / share
- Top post của pillar (by ER hoặc reach)

So với benchmark trong `kvtm_content_performance.md`:
- ↑ nếu avg cao hơn benchmark ≥10%
- ↓ nếu thấp hơn benchmark ≥10%
- → nếu trong ±10%

### 2.2 Top Performers (top 3–5 toàn tháng)
- Sort by engagement rate (hoặc reach nếu pillar là awareness play)
- Với mỗi top post, phân tích 1–2 yếu tố có thể đã work:
  - Format (Minigame / Meme / UGC / Event launch...)
  - Timing (ngày trong tuần / giờ đăng)
  - Hook (câu mở đầu)
  - CTA

### 2.3 Underperformers (bottom 20%)
- Chẩn đoán nguyên nhân có thể:
  - Timing không tối ưu
  - Hook yếu
  - Pillar bị oversaturate trong tuần
  - Content format mismatch audience mood

Không đổ lỗi chung chung — luôn có hypothesis cụ thể dựa trên data.

### 2.4 Follower Growth Timeline
- Timeline delta follower theo tuần
- Correlate với content event (post viral, campaign push, dịp lễ)

### 2.5 Timing Analysis
- Nhóm post theo giờ đăng (morning 6–11, noon 11–14, afternoon 14–18, evening 18–22, night 22–6)
- Avg ER mỗi khung
- Flag khung có performance khác biệt đáng kể

---

## Step 3 — Render Report

Output file: `report/kvtm_report_<YYYY-MM>.md` (hoặc tên campaign)

Template:
```markdown
# 📊 KVTM Performance Report — <period>

**Scope:** <month | campaign | custom>
**Date range:** <from> – <to>
**Generated:** <YYYY-MM-DD>

---

## 🔍 Executive Summary

- **Biggest win:** [...]
- **Biggest gap:** [...]
- **Key trend:** [...]
- **Top recommendation:** [...]
- **Follower delta:** +/- N

---

## 📌 Pillar Breakdown

| Pillar | # Posts | Avg Reach | Avg ER | vs Benchmark | Top Post |
|--------|---------|-----------|--------|--------------|----------|
| 🎮 Minigame | ... | ... | ... | ↑/→/↓ | ... |
| 😂 Meme | ... | ... | ... | ... | ... |
| 🌟 UGC | ... | ... | ... | ... | ... |
| 🎉 Occasion | ... | ... | ... | ... | ... |
| 🔥 Trend | ... | ... | ... | ... | ... |

**Ghi chú:** [pillar over/under, pattern đáng chú ý]

---

## 🏆 Top Performers

### #1 — <post_id> — <pillar>
- **Reach:** N / **ER:** X%
- **Published:** <datetime>
- **Caption snippet:** "..."
- **What worked:** [hypothesis]

### #2, #3, #4, #5
...

---

## ⚠️ Underperformers & Diagnosis

### Bottom #1 — <post_id> — <pillar>
- **Reach:** N / **ER:** X%
- **Probable cause:** [timing / hook / oversaturation / format mismatch]
- **Suggestion:** [specific fix]

### Bottom #2, #3
...

---

## 📈 Follower Growth

| Tuần | Start | End | Delta | Event tương ứng |
|------|-------|-----|-------|-----------------|

**Correlation:** [content event nào kéo follow]

---

## ⏰ Timing Insight

| Khung giờ | # Posts | Avg ER |
|-----------|---------|--------|
| Morning | ... | ... |
| Noon | ... | ... |
| Afternoon | ... | ... |
| Evening | ... | ... |
| Night | ... | ... |

**Giờ vàng:** <khung>
**Giờ yếu:** <khung>

---

## 💬 Community Signals (nếu có)

- Minigame valid entries: N
- Winners picked: N
- Notable themes trong feedback: [...]

---

## 🎯 Recommendations for Next Cycle

### P0 (critical)
1. [specific, actionable]
2. [...]

### P1
1. [...]

### P2
1. [...]

**Reference:** đã check `kvtm_lesson_learnt.md` — không đề xuất tactic đã flag không work.

---

## 📎 Proposed Updates to Dynamic Files

### `_template/kvtm_content_performance.md`
```diff
[diff proposal — chỉ thay đổi nhỏ, targeted]
```

### `_content/kvtm_lesson_learnt.md`
```
Entry mới cần append:

## <YYYY-MM-DD> — <theme>
**Observation:** [...]
**Evidence:** [...]
**Implication:** [...]
```

**⚠️ Các thay đổi trên CHƯA áp dụng.** Chờ Chị duyệt trước khi skill apply.

---

## → Briefing cho `kvtm-trend-researcher` tháng sau

Signal critical cần research tháng sau:
1. [...]
2. [...]
3. [...]
```

---

## Step 4 — Propose Dynamic File Updates (Preview ONLY)

### 4.1 `kvtm_content_performance.md`
Update benchmark per pillar:
- Format: same structure như file hiện tại
- Chỉ update dòng benchmark tháng mới nhất, KHÔNG xóa history
- Show diff rõ ràng (dòng cũ → dòng mới)

### 4.2 `kvtm_lesson_learnt.md`
Append entry mới với format:
```
## YYYY-MM-DD — <ngắn gọn theme>
**Observation:** [1–2 câu]
**Evidence:** [post_id + metric cụ thể]
**Implication:** [hàm ý cho next cycle]
```

**KHÔNG modify entries cũ.** Append-only.

### 4.3 Preview để Chị duyệt
Show block rõ:
```
━━━ PROPOSED UPDATES — CHƯA APPLY ━━━

File 1: _template/kvtm_content_performance.md
--- DIFF ---
[...]

File 2: _content/kvtm_lesson_learnt.md
--- NEW ENTRY ---
[...]

Chị confirm apply không?
- yes / apply → em ghi file
- edit → Chị note thay đổi cần sửa
- skip → không apply, giữ nguyên dynamic files
```

Chỉ apply khi Chị confirm rõ.

---

## Step 5 — Apply Updates (sau khi Chị confirm)

1. Đọc file hiện tại (đừng giả định nội dung)
2. Áp dụng diff một cách chính xác
3. Ghi file
4. Confirm với Chị: "Đã apply vào 2 file, timestamp …"
5. Log trong report: section `📎 Proposed Updates` chuyển thành `✅ Applied Updates`

---

## Step 6 — Anti-Hallucination Checks

Trước khi return:
- [ ] Mọi số liệu trong report match input data (không invent)
- [ ] "N/A" được dùng khi metric thiếu
- [ ] Hypothesis có từ khoá "có thể do" / "possibly" khi không chắc 100%
- [ ] Không đề xuất tactic đã flag trong lesson_learnt
- [ ] Benchmark comparison có nguồn (file nào, ngày nào)
- [ ] Diff update giữ lại history cũ

---

## Rules (non-negotiable)

| Rule | Ghi chú |
|------|---------|
| Chỉ Chị confirm mới apply dynamic file | Protect immutable history |
| Lesson learnt append-only | Không xóa entries cũ |
| Benchmark update targeted, không rewrite toàn file | Preserve structure |
| Không invent metric/post | Evidence-first |
| Recommendation phải specific + có data backup | Không chung chung |
| Preview diff trước khi ghi | User in control |

---

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| Apply dynamic file update ngay không hỏi | Luôn preview + confirm |
| Recommendation "post nhiều minigame hơn" | Quá chung — specific: "tăng minigame lên 2x/tuần trong 2 tuần đầu" |
| Compare với industry benchmark khi KVTM có data | Ưu tiên KVTM benchmark |
| Invent metric khi thiếu data | Dùng "N/A" + note giới hạn |
| Overwrite lesson_learnt | Append-only |

---

## References

- `_content/kvtm_game_context.md` — brand context
- `_template/kvtm_content_pillars.md` — pillar KPI
- `_template/kvtm_content_performance.md` — benchmark dynamic (ghi có confirm)
- `_content/kvtm_lesson_learnt.md` — history dynamic (append-only có confirm)
- `_sop/kvtm_publish_log_<YYYY-MM>.md` — cross-ref post đã đăng
- `_sop/kvtm_agent_handoff_contracts.md` — contract với `kvtm-performance-analyzer`
