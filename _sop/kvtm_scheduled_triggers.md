# KVTM Scheduled Triggers — Phase 4

> 5 scheduled task tự động "draft + notify" cho vòng vận hành fanpage KVTM.
> Tất cả đều tuân thủ **Assisted mode** — chỉ draft, không tự publish / auto-reply / auto-update dynamic files.
> **Ngày tạo:** 2026-04-15.

---

## Nguyên tắc vận hành

1. **Draft-only** — mọi scheduled task chỉ tạo bản nháp và thông báo cho Chị. Không task nào tự thực thi hành động sensitive (publish, reply, update lesson_learnt, apply benchmark diff).
2. **Checkpoint preserved** — scheduled task chạy qua orchestrator/sub-agent, vẫn tôn trọng rule "Chị duyệt trước khi step kế".
3. **Silent skip** khi không có data phù hợp (VD: không có post hôm nay → không notify thừa).
4. **Idempotent** — chạy lại không ghi đè. Nếu research/plan tháng đó đã có → hỏi trước khi re-scan.
5. **Fail-safe** — MCP lỗi → log + notify Chị, không block vòng task.

---

## 5 Scheduled Task

### 1. `kvtm-research-next-month` — Chuẩn bị research tháng sau

| Field | Value |
|-------|-------|
| **Lịch** | Ngày 25 hàng tháng, 09:07 sáng |
| **Cron** | `7 9 25 * *` |
| **Tác động** | Scan trend + insight cho tháng N+1 |
| **Gọi agent** | `kvtm-trend-researcher` |
| **Output** | `research/kvtm_audience_insight_<YYYY-MM>.md` |
| **Notify** | Đường dẫn file + 3–5 signal critical + nhắc Chị confirm game_status |
| **Không làm** | Tự chạy plan sau đó, tự update state file |

**Why 9:07:** Đầu giờ hành chính, Chị thường có thời gian review lúc đi làm đến.

---

### 2. `kvtm-draft-plan-next-month` — Chuẩn bị plan tháng sau

| Field | Value |
|-------|-------|
| **Lịch** | Ngày 28 hàng tháng, 09:13 sáng |
| **Cron** | `13 9 28 * *` |
| **Tác động** | Draft monthly plan xlsx cho tháng N+1 |
| **Điều kiện** | Research tháng N+1 đã có + Chị đã confirm game_status |
| **Gọi agent** | `kvtm-content-planner` |
| **Output** | `plan/kvtm_monthly_plan_<YYYY-MM>.xlsx` |
| **Notify** | Path plan + tóm tắt Key Message / Big Idea / Pillar mix |
| **Block nếu** | game_status chưa confirm → báo Chị, dừng |

**Why 9:13:** Sau research 3 ngày (đủ thời gian Chị review + confirm game_status).

---

### 3. `kvtm-daily-post-prep` — Chuẩn bị post hôm nay

| Field | Value |
|-------|-------|
| **Lịch** | Mỗi sáng 08:37 |
| **Cron** | `27 8 * * *` |
| **Tác động** | Draft caption + banner brief cho post hôm nay (nếu có trong calendar) |
| **Điều kiện** | Plan tháng hiện tại đã có + calendar có post ngày đó |
| **Gọi agent** | `kvtm-caption-writer` → brief → `kvtm-creative-director` (brief only, KHÔNG gen ảnh) |
| **Output** | Caption draft + banner brief trong `creative/` |
| **Notify** | "Có N post cần đăng hôm nay, draft đã sẵn, Chị duyệt để publish" |
| **Không làm** | Gen banner ảnh tự động (để Chị chọn variant + ref), publish |

**Why 8:37:** Trước khung giờ phổ biến đăng KVTM (9–10h sáng), đủ thời gian Chị duyệt 1–2 round.

---

### 4. `kvtm-daily-moderate` — Moderate community cuối ngày

| Field | Value |
|-------|-------|
| **Lịch** | Mỗi tối 19:03 |
| **Cron** | `3 19 * * *` |
| **Tác động** | Draft reply + list minigame entries cho post đã đăng trong ngày |
| **Điều kiện** | Có post publish thành công trong ngày (đọc publish_log) |
| **Gọi agent** | `kvtm-community-moderator` |
| **Output** | Reply drafts + minigame entry list (nếu post là Minigame) |
| **Notify** | "Post hôm nay có N comment cần reply, M entry minigame chờ pick winner" |
| **Không làm** | Auto-reply, auto-announce winner |

**Why 19:03:** Sau 9–12 tiếng post đã đăng — đủ data comment. Chị review buổi tối / sáng hôm sau.

---

### 5. `kvtm-analyze-prev-month` — Tổng kết tháng trước

| Field | Value |
|-------|-------|
| **Lịch** | Ngày 1 hàng tháng, 09:17 sáng |
| **Cron** | `17 9 1 * *` |
| **Tác động** | Phân tích performance tháng vừa kết thúc, đề xuất diff update dynamic files |
| **Điều kiện** | Tháng N-1 có plan + publish_log đủ |
| **Gọi agent** | `kvtm-performance-analyzer` |
| **Output** | `report/kvtm_report_<YYYY-MM>.md` + diff preview cho lesson_learnt + content_performance |
| **Notify** | "Báo cáo tháng N-1 đã sẵn + X đề xuất update dynamic files chờ Chị duyệt" |
| **Không làm** | Tự apply diff update dynamic files |

**Why 9:17:** Đầu tháng mới — Chị có thể review báo cáo trước khi plan tháng này hoặc tháng tới.

---

## Timeline vòng tháng với Scheduled Triggers

```
Ngày 1 (9:17)  ─── 📊 Analyze tháng trước (Task 5)
                    ↓ (update lesson_learnt có Chị duyệt)
Mỗi sáng (8:37) ── 📝 Draft post hôm nay (Task 3)
                    ↓ (nếu có post)
Mỗi tối (19:03) ── 💬 Moderate community (Task 4)
                    ↓ (cuối ngày đăng)
Ngày 25 (9:07) ─── 🔍 Research tháng sau (Task 1)
                    ↓
Ngày 28 (9:13) ─── 📋 Draft plan tháng sau (Task 2)
                    ↓ (chờ Chị duyệt)
[Ngày 1 tháng kế tiếp] → Analyze loop lại
```

---

## Quản lý tasks

### Xem danh sách
```
/scheduled   (trong Claude Code sidebar)
```
Hoặc gọi tool: `mcp__scheduled-tasks__list_scheduled_tasks`.

### Tạm pause 1 task
Gọi `mcp__scheduled-tasks__update_scheduled_task` với `enabled: false`.

### Đổi giờ
Update `cronExpression`.

### Xóa task
Chưa có tool delete — có thể disable (`enabled: false`) để pause.

### Run now (test thủ công)
Dùng sidebar "Scheduled" → "Run now". Làm việc này lần đầu để pre-approve tool permissions (Facebook MCP, WebSearch...) — tránh task bị pause ở permission prompt trong lần chạy tự động.

---

## Pre-approval khuyến nghị

Theo MCP note: "Tool approvals granted during a run are stored on the task and auto-applied to future runs".

**Em khuyến nghị Chị chạy "Run now" thủ công cho 5 task khi rảnh** — để pre-approve các tool:
- `kvtm-research-next-month` → pre-approve WebSearch + Agent
- `kvtm-draft-plan-next-month` → pre-approve Agent
- `kvtm-daily-post-prep` → pre-approve Agent (+ openpyxl)
- `kvtm-daily-moderate` → pre-approve Facebook MCP (`get_post_insights`)
- `kvtm-analyze-prev-month` → pre-approve Facebook MCP (`get_page_insights`)

Sau khi pre-approve, các run tự động sẽ không bị pause chờ permission.

---

## Fallback khi task fail

| Tình huống | Hành xử |
|---|---|
| Research scan lỗi WebSearch | Task notify Chị + retry thủ công |
| Plan skill fail | Task notify Chị + gợi ý check input brief |
| Daily post prep không tìm thấy calendar match | Silent skip — không notify thừa |
| Moderate: Facebook MCP lỗi | Task notify Chị + gợi ý check comment thủ công |
| Analyzer: dữ liệu thiếu | Task báo "cần Chị cung cấp publish_log đầy đủ trước khi chạy lại" |

---

## Changelog

| Ngày | Thay đổi |
|---|---|
| 2026-04-15 | 5 scheduled task khởi tạo (Phase 4 hoàn tất). |

---

## Reference

- `_sop/kvtm_agent_handoff_contracts.md` — nguồn chân lý input/output agent
- `_sop/kvtm_autonomous_workflow_plan_2026-04.md` — roadmap tổng thể
- MCP tool: `mcp__scheduled-tasks__*` — list / create / update
- Slash command tương đương (manual): `/kvtm-run research`, `/kvtm-run plan`, `/kvtm-run moderate`, `/kvtm-run analyze`
