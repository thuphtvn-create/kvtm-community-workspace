# KVTM Community — Autonomous Workflow Plan

> **Mục tiêu:** Chuẩn hóa flow tự vận hành fanpage Khu Vườn Trên Mây theo mô hình **1 tác vụ = 1 agent**, mỗi agent gắn skill phù hợp, tạo thành **vòng task khép kín tháng**.
> **Chế độ vận hành:** Assisted (Em draft → Chị duyệt → Em thực thi).
> **Scope:** Full loop 7 agent + 1 orchestrator + scheduled triggers.
> **Ngày tạo:** 2026-04-14.

---

## 1. Audit — Hiện trạng (tóm tắt)

| Thành phần | Hiện có | Gap |
|---|---|---|
| Brand foundation | `_content/`, `_template/` đầy đủ | OK |
| Skills | `kvtm-caption-writer`, `kvtm-planning-generator`, `kvtm-social-creative-designer` | Thiếu skill cho research, publisher, moderator, analyst-reporting |
| Agents | `kvtm-content-writer`, `kvtm-fanpage-analyst` | Thiếu 5 agent, 2 agent hiện có bị trùng vai trò với skill, không gọi skill |
| Orchestration | Không có | Chưa có agent chính điều phối, chưa có slash command, chưa có scheduled task |
| Handoff contracts | Chỉ `kvtm-fanpage-analyst` có | 2 agent còn lại không có input/output hợp đồng |
| SOP & Reports | `_sop/`, `research/`, `report/` trống | Chưa có tài liệu chuẩn cho flow tháng |
| MCP tools | Facebook, Nano Banana, Notion, Playwright, imgbb sẵn | Chưa tích hợp vào agent nào ngoài creative |

---

## 2. Target Architecture — 7 Agent + 1 Orchestrator

### 2.1 Sơ đồ vòng task tháng

```
                                  ┌──────────────────────┐
                                  │  kvtm-orchestrator   │
                                  │ (điều phối + handoff)│
                                  └─────────┬────────────┘
                                            │
   ┌────────────────────────────────────────┼──────────────────────────────────────┐
   │                                        │                                      │
   ▼                                        ▼                                      ▼
[Đầu tháng]                          [Trong tháng]                         [Cuối tháng]
   │                                        │                                      │
   ▼                                        │                                      ▼
1. Research ──► 2. Planner ──► 3. Caption ──► 4. Creative ──► 5. Publisher         7. Analyst
   (insight)      (xlsx plan)    (caption)     (banner)       (FB MCP)               │
                                                                  │                   │
                                                                  ▼                   │
                                                           6. Moderator ◄─────────────┘
                                                           (reply, pick winner)       │
                                                                                       │
                      ◄─────────── feed insight cho tháng sau ─────────────────────────┘
```

### 2.2 Bảng agent — vai trò, input, output, skill

| # | Agent | Vai trò 1-dòng | Input | Output | Skills gắn vào |
|---|---|---|---|---|---|
| 0 | `kvtm-orchestrator` | Điều phối vòng task, handoff giữa các agent, gọi agent theo step | User command + state file | Task routing + consolidated report | — (dùng Agent tool) |
| 1 | `kvtm-trend-researcher` | Thu thập trend VN, seasonal event, audience insight đầu tháng | Tháng/năm, game status | `research/kvtm_audience_insight_YYYY-MM.md` | `web-research` (new), Playwright MCP |
| 2 | `kvtm-content-planner` | Biến insight → monthly plan Excel | Research output + brief | `plan/kvtm_monthly_plan_YYYY-MM.xlsx` | `kvtm-planning-generator` |
| 3 | `kvtm-caption-writer` | Draft caption từng post theo pillar | Plan Excel + brief per post | `creative/kvtm_captions_YYYY-MM.md` | `kvtm-caption-writer` (skill) |
| 4 | `kvtm-creative-director` | Gen banner/carousel + upload public URL | Caption + banner brief | PNG file + imgbb URL | `kvtm-social-creative-designer`, Nano Banana, imgbb |
| 5 | `kvtm-publisher` | Đăng caption + banner lên fanpage theo lịch | Caption duyệt + banner URL + giờ đăng | Facebook post ID + confirmation | Facebook MCP |
| 6 | `kvtm-community-moderator` | Theo dõi comment, draft reply, pick minigame winner theo thể lệ | Post ID + thể lệ minigame | Reply drafts + winner list | Facebook MCP (comment, insight) |
| 7 | `kvtm-performance-analyzer` | Phân tích dữ liệu post, update lesson learnt & performance benchmark | Post insights + raw data | `report/kvtm_report_YYYY-MM.md` + update dynamic files | Facebook MCP (insight), xlsx |

> **Đổi tên:** `kvtm-fanpage-analyst` → `kvtm-performance-analyzer` (khớp với tên CLAUDE.md đã khai báo).
> **Refactor:** `kvtm-content-writer` agent sẽ bỏ phần tự định nghĩa brand rules, chỉ orchestrate + gọi skill `kvtm-caption-writer`.

---

## 3. Chi tiết từng agent

### 3.1 `kvtm-orchestrator` (mới)
- **Trigger:** slash command `/kvtm-run <step>` hoặc `/kvtm-month <YYYY-MM>`
- **Steps nó biết:**
  - `research` → gọi `kvtm-trend-researcher`
  - `plan` → gọi `kvtm-content-planner`
  - `caption` → gọi `kvtm-caption-writer` (per post)
  - `creative` → gọi `kvtm-creative-director`
  - `publish <post_id>` → gọi `kvtm-publisher` (yêu cầu Chị confirm)
  - `moderate` → gọi `kvtm-community-moderator`
  - `analyze` → gọi `kvtm-performance-analyzer`
  - `month <YYYY-MM>` → chạy toàn bộ Step 1→7 với checkpoint giữa các bước
- **Checkpoint:** Sau mỗi agent, show kết quả + hỏi "Chị duyệt chưa ạ?" trước khi next step.
- **State file:** `_sop/kvtm_month_state_<YYYY-MM>.json` — track step đang ở đâu, kết quả mỗi step.

### 3.2 `kvtm-trend-researcher` (mới)
- **Input:** tháng/năm, game status (có event? idle?), optional keyword list
- **Job:**
  - Scan Vietnam trend (TikTok, Facebook, Google Trends) qua Playwright MCP nếu có
  - Liệt kê dịp lễ/sự kiện tháng đó (ref `_content/kvtm_planning_framework.md` holiday calendar)
  - Seasonal insight + audience tension gợi ý
  - Suggest 2–3 angle content có thể khai thác
- **Output:** `research/kvtm_audience_insight_YYYY-MM.md` theo template:
  ```
  ## Tháng YYYY-MM Insight
  ### Seasonal
  ### Trends scanned (top 5)
  ### Audience tension (giả định)
  ### Angle đề xuất cho Content Planner
  ```
- **Handoff:** `→ kvtm-content-planner`

### 3.3 `kvtm-content-planner` (mới — wrap existing skill)
- **Input:** research output + game brief (event, KV, số post dự kiến)
- **Job:** Chạy skill `kvtm-planning-generator` với input đã structured
- **Output:** `plan/kvtm_monthly_plan_YYYY-MM.xlsx`
- **Handoff:** `→ kvtm-caption-writer` (kèm breakdown per-post)

### 3.4 `kvtm-caption-writer` (refactor agent hiện có)
- **Bỏ:** hardcoded brand rules (đã có trong skill)
- **Giữ:** trigger conditions, memory, handoff
- **Job:** Với mỗi post trong plan, gọi skill `kvtm-caption-writer` → xuất caption
- **Output:** `creative/kvtm_captions_YYYY-MM.md` (tất cả caption tháng)
- **Handoff:** `→ kvtm-creative-director` (kèm banner brief cho mỗi post)

### 3.5 `kvtm-creative-director` (mới — wrap existing skill)
- **Input:** caption + banner brief từ caption-writer
- **Job:**
  - Gọi skill `kvtm-social-creative-designer` → gen PNG qua Nano Banana
  - Upload PNG lên imgbb → nhận public URL (dùng API key đã lưu trong memory)
  - Lưu PNG local vào `creative/banner_DD-MM_<pillar>_<desc>.png`
  - Trả về cả local path + public URL
- **Output:** mapping `{post_id: {local_path, public_url, thumbnail}}`
- **Handoff:** `→ kvtm-publisher`

### 3.6 `kvtm-publisher` (mới)
- **Input:** caption duyệt + banner URL (public) + giờ đăng target
- **Job:**
  - Hiển thị preview caption + banner để Chị confirm
  - Nếu Chị OK → gọi `mcp__facebook__post_photo_to_page(message, image_url)`
  - Log post ID + URL vào `_sop/kvtm_publish_log_YYYY-MM.md`
- **Constraint:**
  - Không post nếu chưa có confirm từ Chị trong chat
  - Không đăng trùng: check log trước khi post
- **Output:** Facebook post ID + confirmation message
- **Handoff:** `→ kvtm-community-moderator` (sau 1–2 tiếng khi post đủ data)

### 3.7 `kvtm-community-moderator` (mới)
- **Input:** post ID + thể lệ minigame (nếu là minigame post)
- **Job:**
  - Fetch comment qua Facebook MCP
  - Phân loại: câu hỏi, góp ý, vi phạm, comment minigame (đúng format đáp án)
  - Draft reply tone Cú cho top 10 comment (dùng skill `kvtm-caption-writer` style tone)
  - Với minigame: lọc comment hợp lệ (đúng format + trong deadline) → random pick winner theo quy tắc
- **Output:**
  - Reply drafts → Chị duyệt → Chị tự reply (hoặc em reply nếu FB MCP hỗ trợ)
  - Winner list với UID + thời gian comment
- **Constraint:** Không auto-reply. Không pick winner không theo thể lệ đã post.
- **Handoff:** `→ kvtm-performance-analyzer` (sau khi đóng minigame)

### 3.8 `kvtm-performance-analyzer` (rename + refactor từ `kvtm-fanpage-analyst`)
- **Đổi tên file:** `.claude/agents/kvtm-fanpage-analyst.md` → `kvtm-performance-analyzer.md`
- **Giữ:** toàn bộ logic phân tích hiện có
- **Thêm:** tự động update dynamic files:
  - `_content/kvtm_lesson_learnt.md` (append insight mới)
  - `_template/kvtm_content_performance.md` (update benchmark)
- **Output:** `report/kvtm_report_YYYY-MM.md`
- **Handoff:** `→ kvtm-trend-researcher` (đầu tháng sau)

---

## 4. Skills cần bổ sung

| Skill mới | Mục đích | Priority |
|---|---|---|
| `kvtm-trend-scanner` | Scan trend VN qua web + Playwright | P1 |
| `kvtm-fb-publisher` | Wrapper chuẩn hóa Facebook MCP: preview → confirm → post → log | P1 |
| `kvtm-community-replier` | Template reply tone Cú cho các tình huống thường gặp | P2 |
| `kvtm-performance-reporter` | Template báo cáo tháng Markdown + charts | P2 |

Skills không cần tạo mới:
- `kvtm-caption-writer` (đã có)
- `kvtm-planning-generator` (đã có)
- `kvtm-social-creative-designer` (đã có)

---

## 5. Scheduled Triggers (via `scheduled-tasks` MCP)

| Lịch | Task | Agent gọi |
|---|---|---|
| Ngày 25 hàng tháng 09:00 | "Nhắc Chị: tháng sau sắp tới, em sẽ research trend + đề xuất plan" → chạy `kvtm-trend-researcher` tháng N+1 | researcher |
| Ngày 28 hàng tháng 09:00 | Gen draft plan tháng N+1 → notify Chị review | planner |
| Mỗi ngày 08:30 | Check calendar: có post hôm nay không? Nếu có, draft caption + gen banner → notify | caption + creative |
| Mỗi ngày 19:00 | Check post trong ngày: đã đủ data chưa? Chạy moderator draft reply | moderator |
| Ngày 1 hàng tháng 09:00 | Phân tích tháng trước + update dynamic files | analyzer |

> **Luôn nhớ:** Scheduled task chỉ **draft + notify**, không tự publish. Chị vẫn duyệt.

---

## 6. File/Folder changes cần làm

### 6.1 Tạo mới
```
.claude/agents/
  ├── kvtm-orchestrator.md           (mới)
  ├── kvtm-trend-researcher.md       (mới)
  ├── kvtm-content-planner.md        (mới)
  ├── kvtm-creative-director.md      (mới)
  ├── kvtm-publisher.md              (mới)
  ├── kvtm-community-moderator.md    (mới)
  └── kvtm-performance-analyzer.md   (rename từ kvtm-fanpage-analyst.md)

.claude/skills/
  ├── kvtm-trend-scanner/SKILL.md         (mới)
  ├── kvtm-fb-publisher/SKILL.md          (mới)
  ├── kvtm-community-replier/SKILL.md     (mới)
  └── kvtm-performance-reporter/SKILL.md  (mới)

.claude/commands/
  ├── kvtm-month.md                  (slash command điều phối cả tháng)
  ├── kvtm-run.md                    (slash command chạy từng step)
  └── kvtm-status.md                 (xem state hiện tại của tháng)

_sop/
  ├── kvtm_autonomous_workflow_plan_2026-04.md  (file này)
  ├── kvtm_agent_handoff_contracts.md           (quy ước input/output)
  ├── kvtm_publish_log_YYYY-MM.md               (template log đăng bài)
  └── kvtm_month_state_YYYY-MM.json             (state runtime, sinh ra khi chạy)

research/  — sinh output từ trend-researcher
report/    — sinh output từ performance-analyzer
```

### 6.2 Refactor
- `.claude/agents/kvtm-content-writer.md` → đổi tên thành `kvtm-caption-writer.md`, bỏ hardcoded brand rules, chỉ gọi skill.
- `CLAUDE.md` → update bảng Agent roles khớp 7 agent mới.

---

## 7. Roadmap — Phased Delivery

### 🔹 Phase 1 — Foundation (Tuần 1) — P0
**Goal:** Có đủ 7 agent + rename hoàn tất + handoff contracts chuẩn hóa.
- [ ] Refactor `kvtm-content-writer` → `kvtm-caption-writer` (agent gọi skill)
- [ ] Rename `kvtm-fanpage-analyst` → `kvtm-performance-analyzer`
- [ ] Tạo 5 agent mới (orchestrator, researcher, planner, creative-director, publisher, moderator)
- [ ] Viết `_sop/kvtm_agent_handoff_contracts.md` (input/output chuẩn hóa)
- [ ] Update `CLAUDE.md` để khớp 7 agent
- **Exit criteria:** Chị gọi `Agent kvtm-orchestrator "run step caption for tháng 5"` → orchestrator gọi đúng caption-writer và trả kết quả.

### 🔹 Phase 2 — Supporting Skills (Tuần 2) — P1
**Goal:** Các skill mới phục vụ agent được viết đầy đủ.
- [ ] Tạo skill `kvtm-fb-publisher` (wrapper Facebook MCP)
- [ ] Tạo skill `kvtm-trend-scanner`
- [ ] Tạo slash command `/kvtm-month`, `/kvtm-run`, `/kvtm-status`
- **Exit criteria:** Chạy `/kvtm-run research 2026-05` → sinh ra `research/kvtm_audience_insight_2026-05.md`.

### 🔹 Phase 3 — Full Loop Test (Tuần 3) — P1
**Goal:** Chạy thử full loop cho tháng 5/2026.
- [ ] Chạy `/kvtm-month 2026-05` từ Research → Analyze với Chị duyệt từng step
- [ ] Fix bug handoff, điều chỉnh output format
- [ ] Viết `kvtm-community-replier` và `kvtm-performance-reporter` skill
- **Exit criteria:** Tháng 5/2026 có đầy đủ: research, plan xlsx, captions, banners, publish log (nếu có đăng), report tháng.

### 🔹 Phase 4 — Automation & Polish (Tuần 4) — P2
**Goal:** Thêm scheduled triggers + state management + UI/UX tối ưu.
- [ ] Setup 5 scheduled tasks
- [ ] State file `kvtm_month_state_YYYY-MM.json` cho orchestrator
- [ ] Agent memory bootstrap với insight của các tháng trước (back-fill từ `_content/kvtm_lesson_learnt.md`)
- **Exit criteria:** Ngày 28/5 Chị nhận thông báo đã có draft plan tháng 6 sẵn chờ duyệt.

---

## 8. Success Metrics

| Metric | Target |
|---|---|
| Thời gian tạo plan tháng | Từ ~1 ngày → ≤2 giờ (Chị review + duyệt) |
| Thời gian soạn 20 caption tháng | Từ ~4 giờ → ≤30 phút |
| Tỉ lệ post đăng đúng giờ | ≥95% |
| Minigame winner picked đúng thể lệ | 100% |
| Lesson learnt được update sau mỗi tháng | 100% |
| Brand voice consistency (tự check qua examples) | Không drift |

---

## 9. Rủi ro & Mitigation

| Rủi ro | Mitigation |
|---|---|
| Facebook MCP gặp lỗi khi đăng | Publisher luôn log lại caption+banner trước khi gọi MCP → Chị có thể đăng thủ công |
| Nano Banana gen ảnh lệch style | Creative-director luôn present 2 option, Chị chọn trước khi upload imgbb |
| Agent bịa đặt game feature | Hard rule trong mọi agent: "không invent, chỉ dùng input brief + context files" (đã có trong CLAUDE.md) |
| Scheduled task fire lúc Chị không online | Task chỉ draft + notify, không publish — Chị duyệt khi online |
| Orchestrator mất state khi restart session | State file JSON lưu trong `_sop/` → resume được |
| Memory agent bloat | Mỗi agent có memory riêng trong `.claude/agent-memory/<name>/`, MEMORY.md index ≤200 dòng |

---

## 10. Next Action

Sau khi Chị duyệt plan này, em sẽ bắt đầu **Phase 1** theo thứ tự:
1. Refactor `kvtm-content-writer.md` → clean agent chỉ gọi skill
2. Rename `kvtm-fanpage-analyst.md` → `kvtm-performance-analyzer.md`
3. Viết `kvtm-orchestrator.md` (agent trung tâm)
4. Viết 4 agent còn lại (researcher, planner, creative-director, publisher, moderator)
5. Viết `_sop/kvtm_agent_handoff_contracts.md`
6. Update `CLAUDE.md`

> **Chị cho em biết:** (1) Duyệt plan này luôn để em bắt đầu Phase 1? (2) Có agent/task nào cần bỏ hoặc thêm không? (3) Ưu tiên build phase nào trước nếu không làm tuần tự?
