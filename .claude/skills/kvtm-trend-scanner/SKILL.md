---
name: kvtm:trend-scanner
description: Scan Vietnam social trends + seasonal context for a target month, score relevance to brand audience, and output structured insight ready for content planner. Use when user asks to prep monthly insight, scan trends, or research audience signals for KVTM fanpage.
---

# KVTM Trend Scanner

Skill này **không** tạo plan, **không** viết caption. Nó thu thập + chuẩn hóa tín hiệu thị trường để `kvtm-trend-researcher` agent dùng làm input cho content planner.

Does NOT handle: content planning, caption writing, performance analysis.

## Security
- Never scrape private or login-required content
- Respect robots.txt when using Playwright
- Never expose any scraped PII to output

---

## Step 0 — Load Brand Context

Load trước khi scan:
1. `_content/kvtm_game_context.md` — audience profile (văn phòng, mẹ bỉm, sinh viên, Gen Z–Millennial, game mobile casual)
2. `_content/kvtm_planning_framework.md` — holiday calendar + seasonal patterns VN
3. `_content/kvtm_lesson_learnt.md` — angle/tactic đã flag không work

Nếu file context missing → báo user + dừng.

---

## Step 1 — Collect Input

Required:
- **month** (YYYY-MM) — tháng target
- **game_status** — `event` / `feature` / `idle`

Optional:
- **event_name**, **event_dates**, **event_desc** (nếu có in-game event)
- **keyword_focus[]** — user có mảng cụ thể muốn khai thác?

Nếu thiếu required → hỏi gộp 1 lần.

---

## Step 2 — Build Seasonal Baseline

Từ `_content/kvtm_planning_framework.md` holiday calendar:
1. Liệt kê lễ / sự kiện chính tháng target
2. Mood chủ đạo của audience VN tháng đó (theo framework đã có)
3. Dịp transition giữa mùa (hè → thu, tựu trường, lễ cuối năm...)

Output:
```
### Seasonal Baseline — <month>
- Lễ chính: [list ngày + tên lễ]
- Mood audience: [đi làm / nghỉ lễ / mùa thi / shopping season...]
- Transition: [nếu có]
```

---

## Step 3 — Scan Trends (3 nguồn)

### 3.1 Google Trends VN
- Dùng `WebSearch`: `"google trends Vietnam <month> <year>"` + `"keyword hot Vietnam <month>"`
- Hoặc Playwright crawl `trends.google.com/trends/?geo=VN` nếu có access
- Target: 5–7 keyword/topic đang rising

### 3.2 TikTok Trending VN
- `WebSearch`: `"trend TikTok VN <month> <year>"`, `"viral TikTok Vietnam <month>"`
- Playwright crawl nếu có: top hashtag trending VN
- Target: 5–7 trend (sound, challenge, meme)

### 3.3 Facebook/Reels + bổ sung
- `WebSearch`: `"viral Facebook Vietnam <month>"`, `"meme VN <month>"`
- Community/Forum VN (tinhte, voz, ladies — chỉ tham khảo, không scrape sâu)
- Target: 3–5 signal bổ sung

### Fallback nếu Playwright unavailable
- Dùng `WebSearch` thuần — vẫn output được, chỉ giảm depth
- Note trong output: "Playwright unavailable — dùng WebSearch only"

---

## Step 4 — Filter & Score

Với mỗi trend/signal thu được, score 1–5 theo 3 tiêu chí:

| Tiêu chí | Diễn giải |
|---|---|
| **Relevance audience** | Match profile KVTM (văn phòng / mẹ bỉm / sinh viên / gamer mobile)? |
| **Brand voice fit** | Adapt được với tone "Cú / Chủ Vườn" không? Có phản cảm không? |
| **Content adaptability** | Dễ biến thành pillar content (Meme / Trend / Minigame / Khoe)? |

Tổng score = trung bình 3 tiêu chí.

**Filter:**
- Loại trend có score tổng <3 (không đủ fit)
- Loại trend thuộc topic `kvtm_lesson_learnt.md` đã flag
- Loại trend dính content nhạy cảm (chính trị, tôn giáo, drama cá nhân)

Giữ lại 8–12 trend top.

---

## Step 5 — Output Structured MD

Xuất ra markdown ready để `kvtm-trend-researcher` aggregate:

```markdown
# Trend Scan — <month>

## Scan Meta
- Ngày scan: <YYYY-MM-DD>
- Nguồn dùng: [Google Trends / TikTok / Facebook / WebSearch]
- Playwright: available | unavailable
- Filter áp dụng: [<số> trend thô → <số> trend giữ lại]

---

## Seasonal Baseline
[từ Step 2]

---

## Top Trends Filtered

### Trend #1: <tên trend>
- **Nguồn:** <link hoặc platform + ngày peak>
- **Mô tả 1 dòng:** [...]
- **Score:**
  - Relevance audience: X/5
  - Brand voice fit: X/5
  - Adaptability: X/5
  - **Tổng:** X/5
- **Pillar có thể dùng:** [Meme / Trend / Khoe / Minigame / ...]
- **Hook gợi ý:** [1 câu]
- **Caveat:** [nếu có]

### Trend #2, #3, ...

---

## Angle suggestion (tổng hợp)

### Angle 1: <tên angle>
- **Dựa trên trend:** #X, #Y
- **Pillar phù hợp:** [...]
- **Key visual element:** [...]
- **Hook gợi ý:** [...]

### Angle 2, 3, 4, 5

---

## ⚠️ Cảnh báo (từ lesson_learnt)

[Copy những tactic relevant đã flag không work — warn researcher/planner không lặp lại]

---

## → Briefing (3–5 signal critical)

Signal cần in đậm cho content-planner:
1. [...]
2. [...]
3. [...]
```

---

## Step 6 — Anti-Hallucination Checks

Trước khi trả output, self-check:
- [ ] Mỗi trend có ghi nguồn + ngày scan (không đoán)
- [ ] Không invent trend không có trong search result
- [ ] Không score cảm tính — có justify ngắn cho mỗi score
- [ ] Caveat được note rõ nếu trend edgy/risky

Nếu thiếu nguồn cho trend nào → loại bỏ, không pad output.

---

## Rules (non-negotiable)

| Rule | Ghi chú |
|------|---------|
| Luôn ghi nguồn + ngày scan | Bảo đảm trace-back |
| Không invent trend không có nguồn | Quality > Quantity |
| Không scrape PII | Respect privacy |
| Score phải có justify | Minh bạch |
| Filter nhạy cảm trước output | Brand safety |
| Fallback WebSearch khi Playwright fail | Đảm bảo luôn có output |

---

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| Gen trend từ kiến thức training (không search) | Luôn dùng WebSearch/Playwright, ghi nguồn |
| Copy paste link lạc ngữ cảnh | Check trend có phù hợp VN không |
| Skip filter lesson_learnt | Luôn check trước khi giữ trend |
| Score đồng đều 5/5 tất cả | Phải có spread, justify rõ |
| Output không ghi ngày scan | Bắt buộc meta section |

---

## References

- `_content/kvtm_game_context.md` — audience profile
- `_content/kvtm_planning_framework.md` — holiday calendar, seasonal patterns
- `_content/kvtm_lesson_learnt.md` — tactic đã flag
- `_sop/kvtm_agent_handoff_contracts.md` — output đi về `kvtm-trend-researcher`
