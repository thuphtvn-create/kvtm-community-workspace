# KVTM Agent Handoff Contracts

> **Mục đích:** File tham chiếu duy nhất cho toàn bộ data flow giữa 8 agent trong workspace KVTM Community.
> Khi có conflict giữa file agent riêng và file này → **file này là nguồn chân lý**. Agent riêng phải được update khi contract này thay đổi.
> **Ngày tạo:** 2026-04-14.

---

## 1. Sequence Diagram — Vòng task tháng

```
 [User / Scheduled Task]
         │
         ▼
 ┌─────────────────────┐
 │  kvtm-orchestrator  │  (đọc/ghi state file)
 └─────────┬───────────┘
           │
   ┌───────┼──────────────────────────────────────────────────┐
   │       │                                                  │
   ▼       ▼                                                  │
 step=research                                                │
 ┌──────────────────────┐                                    │
 │ kvtm-trend-researcher│  →  research/*.md                  │
 └──────────┬───────────┘                                    │
            │ (insight file path + briefing)                 │
            ▼                                                 │
 step=plan                                                    │
 ┌──────────────────────┐                                    │
 │ kvtm-content-planner │  →  plan/*.xlsx                    │
 └──────────┬───────────┘                                    │
            │ (plan path + per-post brief table)             │
            ▼                                                 │
 step=caption                                                 │
 ┌──────────────────────┐                                    │
 │ kvtm-caption-writer  │  →  creative/kvtm_captions_*.md    │
 └──────────┬───────────┘                                    │
            │ (caption + banner brief per post)              │
            ▼                                                 │
 step=creative                                                │
 ┌───────────────────────┐                                   │
 │ kvtm-creative-director│  →  creative/*.png + imgbb URL    │
 └──────────┬────────────┘                                   │
            │ (mapping {post_id: {png_path, public_url}})    │
            ▼                                                 │
 step=publish (per post, 1-by-1)                              │
 ┌──────────────────────┐                                    │
 │ kvtm-publisher       │  →  _sop/kvtm_publish_log_*.md     │
 └──────────┬───────────┘                                    │
            │ (fb_post_id + URL)                             │
            ▼                                                 │
 step=moderate                                                │
 ┌────────────────────────┐                                  │
 │ kvtm-community-moderator│  →  reply drafts + winner list │
 └──────────┬─────────────┘                                  │
            │ (metrics: comment valid, winner count)         │
            ▼                                                 │
 step=analyze                                                 │
 ┌──────────────────────────┐                                │
 │ kvtm-performance-analyzer│  →  report/*.md                │
 └──────────┬───────────────┘                                │
            │ (update dynamic files: lesson_learnt, perf)    │
            ▼                                                 │
 [Briefing cho researcher tháng sau] ─────────────────────────┘
```

---

## 2. Bảng Input / Output chuẩn hóa

### 2.1 kvtm-orchestrator
| | Contract |
|---|---|
| **Trigger** | `/kvtm-month <YYYY-MM>`, `/kvtm-run <step> [args]`, `/kvtm-status <YYYY-MM>`, `/kvtm-resume <YYYY-MM>`, natural language tương đương |
| **Input** | `{ command, month, step?, args? }` |
| **Output** | Tóm tắt step + file path + câu hỏi checkpoint cho user |
| **File ghi** | `_sop/kvtm_month_state_<YYYY-MM>.json` |
| **File đọc** | Tất cả output của sub-agents |
| **Phụ thuộc** | `Agent` tool để gọi sub-agent |

### 2.2 kvtm-trend-researcher
| | Contract |
|---|---|
| **Trigger** | Step `research` hoặc user "scan trend tháng X" |
| **Input** | `{ month: "YYYY-MM", game_status: "event|feature|idle", event_name?, event_dates?, keyword_focus?[] }` |
| **Output** | `research/kvtm_audience_insight_YYYY-MM.md` |
| **File đọc** | `_content/kvtm_game_context.md`, `_content/kvtm_planning_framework.md`, `_content/kvtm_lesson_learnt.md` |
| **Handoff to** | `kvtm-content-planner` (insight file path + briefing 3–5 signals) |
| **Tools** | `WebSearch`, `Playwright MCP`, `kvtm-trend-scanner` skill (P2) |

### 2.3 kvtm-content-planner
| | Contract |
|---|---|
| **Trigger** | Step `plan` hoặc user "gen plan tháng X" |
| **Input** | `{ month, insight_file_path?, game_brief: {event, kv, post_count, boost}, prev_month_recommendations? }` |
| **Output** | `plan/kvtm_monthly_plan_YYYY-MM.xlsx` (6 sheet đầy đủ) + per-post brief table (markdown string) |
| **File đọc** | `_content/kvtm_game_context.md`, `_content/kvtm_planning_framework.md`, `_template/kvtm_content_pillars.md`, `_content/kvtm_lesson_learnt.md`, `_template/kvtm_content_performance.md`, research file |
| **Handoff to** | `kvtm-caption-writer` (plan xlsx path + per-post brief table), `kvtm-creative-director` (Key Visual direction) |
| **Tools** | `kvtm:planning-generator` skill, `anthropic-skills:xlsx` |
| **Rules bắt buộc** | ≥2 Minigame, Occasion khi có lễ, Key Message ≤8 từ, không invent feature |

### 2.4 kvtm-caption-writer
| | Contract |
|---|---|
| **Trigger** | Step `caption` hoặc user "viết caption cho post X" |
| **Input** | `{ post_id, pillar, date, key_message, must_have_info: {...}, plan_context? }` |
| **Output** | Caption (string ready-to-publish) + banner brief (string) per post; file aggregate `creative/kvtm_captions_YYYY-MM.md` |
| **File đọc** | Auto-load bởi skill |
| **Handoff to** | `kvtm-creative-director` (caption + banner brief) |
| **Tools** | `kvtm:caption-writer` skill (LUÔN dùng), `kvtm:planning-generator` (tham khảo), `kvtm:social-creative-designer` (tham khảo brief format) |
| **Rules bắt buộc** | Minigame 50k + 3 mốc ⏰; Code Giveaway đủ 3 timeline; footer chuẩn; không invent |

### 2.5 kvtm-creative-director
| | Contract |
|---|---|
| **Trigger** | Step `creative` hoặc user "gen banner cho post X" |
| **Input** | `{ post_id, pillar, banner_brief, aspect_ratio?, variants_count=2 }` |
| **Output** | `{ post_id: { local_path: "creative/banner_*.png", thumb_path, public_url } }` |
| **File đọc** | `_template/social-creatives/STYLE-GUIDE.md`, `_content/kvtm_game_context.md` |
| **File ghi** | `creative/banner_DD-MM_<pillar>_<desc>.png`, thumbnail |
| **Handoff to** | `kvtm-publisher` (mapping với public_url) |
| **Tools** | `kvtm:social-creative-designer` skill, `mcp__nanobanana__generate_image`, imgbb API |
| **Rules bắt buộc** | Preview 2 variant để Chị chọn; không upload imgbb khi chưa chọn; không log API key |

### 2.6 kvtm-publisher
| | Contract |
|---|---|
| **Trigger** | Step `publish <post_id>` hoặc user "đăng post X" |
| **Input** | `{ post_id, caption, image_public_url, scheduled_time? }` |
| **Output** | `{ post_id, fb_post_id, fb_post_url, status: "success|failed_mcp", logged_at }` |
| **File đọc** | `_sop/kvtm_publish_log_YYYY-MM.md` (check duplicate) |
| **File ghi** | `_sop/kvtm_publish_log_YYYY-MM.md` (append entry mới) |
| **Handoff to** | `kvtm-community-moderator` (FB post ID để monitor), `kvtm-performance-analyzer` (FB post ID để fetch insight sau) |
| **Tools** | `mcp__facebook__post_photo_to_page`, `mcp__facebook__get_page_posts`, `kvtm-fb-publisher` skill (P2) |
| **Rules bắt buộc** | Preview + Chị confirm từng post; check duplicate; không batch confirm |

### 2.7 kvtm-community-moderator
| | Contract |
|---|---|
| **Trigger** | Step `moderate <post_id>` hoặc user "reply post X" / "pick winner minigame" |
| **Input** | `{ fb_post_id, pillar, rules?: {minigame_rules} }` |
| **Output** | `{ reply_drafts: [...], winner_list?: [...], metrics: {total_comments, valid_comments, ...} }` |
| **File đọc** | `_content/kvtm_game_context.md`, `_template/kvtm_caption_examples.md`, thể lệ gốc (caption post) |
| **Handoff to** | Chị (duyệt reply + winner), `kvtm-performance-analyzer` (metrics) |
| **Tools** | `mcp__facebook__get_post_insights`, `kvtm-community-replier` skill (P2) |
| **Rules bắt buộc** | KHÔNG auto-reply; KHÔNG auto-announce winner; pick theo thể lệ đã công bố |

### 2.8 kvtm-performance-analyzer
| | Contract |
|---|---|
| **Trigger** | Step `analyze` hoặc user "phân tích tháng X" |
| **Input** | `{ month, post_ids?[], data_source: "facebook_mcp|file_upload", file_path? }` |
| **Output** | `report/kvtm_report_YYYY-MM.md` + (có Chị confirm) update `_content/kvtm_lesson_learnt.md` + `_template/kvtm_content_performance.md` |
| **File đọc** | `_content/kvtm_game_context.md`, `_template/kvtm_content_pillars.md`, `_template/kvtm_content_performance.md`, `_content/kvtm_lesson_learnt.md`, publish log, moderator metrics |
| **File ghi (có confirm)** | `_content/kvtm_lesson_learnt.md`, `_template/kvtm_content_performance.md` |
| **Handoff to** | `kvtm-trend-researcher` (briefing tháng sau), `kvtm-content-planner` (recommendations) |
| **Tools** | `mcp__facebook__get_page_insights`, `mcp__facebook__get_post_insights`, `kvtm-performance-reporter` skill (P2), `anthropic-skills:xlsx` |
| **Rules bắt buộc** | Never invent data; preview diff trước khi update dynamic files |

---

## 3. File Ownership Matrix

| File / Folder | Owner (ghi) | Đọc | Ghi chú |
|---|---|---|---|
| `_content/**` | Chị (manual) | Tất cả agent | Không agent nào được ghi |
| `_template/kvtm_game_context.md` | Chị | Tất cả | Immutable for agents |
| `_template/kvtm_content_pillars.md` | Chị | Tất cả | Immutable |
| `_template/kvtm_caption_examples.md` | Chị | caption-writer | Immutable |
| `_content/kvtm_planning_framework.md` | Chị | researcher, planner | Immutable |
| `_template/kvtm_content_performance.md` | **performance-analyzer** (có confirm) | Tất cả | Dynamic file |
| `_content/kvtm_lesson_learnt.md` | **performance-analyzer** (có confirm) | Tất cả | Dynamic file — append only |
| `_template/social-creatives/*` | Chị | creative-director | Immutable |
| `research/*.md` | **trend-researcher** | planner, orchestrator | New per month |
| `plan/*.xlsx` | **content-planner** | caption-writer, creative-director, orchestrator | New per month |
| `creative/*.md` (captions) | **caption-writer** | creative-director, publisher, orchestrator | New per month |
| `creative/*.png` | **creative-director** | publisher | New per post |
| `report/*.md` | **performance-analyzer** | Chị, researcher, planner | New per month |
| `_sop/kvtm_publish_log_*.md` | **publisher** | analyzer, orchestrator | Append only |
| `_sop/kvtm_month_state_*.json` | **orchestrator** | Tất cả sub-agent (đọc) | State runtime |
| `_sop/kvtm_agent_handoff_contracts.md` | Chị (manual) | Tất cả | File này — immutable for agents |
| `.claude/agent-memory/<agent>/` | Agent tương ứng | Chính agent đó | Per-agent memory |

**Nguyên tắc:**
- 1 file = 1 owner ghi. Agent khác chỉ đọc.
- Dynamic files (`lesson_learnt`, `content_performance`) chỉ analyzer được update — và luôn phải xin Chị confirm trước khi ghi.
- Publish log append-only, không overwrite entries cũ.
- State file: orchestrator đọc → merge → ghi (không overwrite từ đầu).

---

## 4. State File Ownership

**Owner duy nhất:** `kvtm-orchestrator`.

Sub-agents **KHÔNG** được ghi trực tiếp vào `_sop/kvtm_month_state_*.json`. Thay vào đó, khi sub-agent hoàn tất task, trả lại output cho orchestrator, orchestrator mới update state.

Lý do: tránh race condition nếu 2 agent cùng ghi; giữ single source of truth.

---

## 5. Fallback Rules

| Tình huống | Hành xử |
|---|---|
| Sub-agent trả output thiếu field | Orchestrator log blocker, hỏi Chị hướng xử lý (retry / skip / abort) |
| Facebook MCP lỗi khi publish | Publisher log `failed_mcp`, show full caption + image URL để Chị đăng tay |
| Nano Banana gen fail | Creative-director retry 1 lần với prompt adjusted; fail tiếp → báo Chị, cung cấp prompt để Chị gen tay |
| imgbb upload fail | Creative-director báo Chị, giữ local PNG, đề xuất upload tay |
| Skill P2 chưa tồn tại | Agent fallback dùng MCP/WebSearch trực tiếp (mỗi agent có note fallback) |
| State file corrupt | Orchestrator báo Chị, backup file cũ, tạo state mới từ template |
| Prerequisite chưa done khi chạy single step | Orchestrator hỏi Chị: chạy prerequisite hay override skip |
| Agent thấy brief thiếu thông tin | Agent dừng lại, hỏi bổ sung — không đoán |

---

## 6. Ngôn ngữ Output

| File | Ngôn ngữ |
|---|---|
| Caption cho fanpage | Tiếng Việt 100% |
| Banner brief | Tiếng Việt (cho Chị) + English terms (cho AI image prompt) |
| Research insight | Tiếng Việt |
| Content plan xlsx | Tiếng Việt |
| Report | Tiếng Việt; giữ English cho metric labels (Reach, ER, CTR) |
| State file JSON | English keys, Vietnamese values chấp nhận |
| Publish log | Tiếng Việt |
| Agent-to-agent handoff note | Tiếng Việt, bullet ngắn |

---

## 7. Mode vận hành hiện tại: **Assisted**

- Mỗi step BẮT BUỘC có checkpoint Chị duyệt.
- Publish: Chị confirm từng post.
- Moderator: Chị duyệt reply + winner trước khi đăng.
- Analyzer: Chị confirm trước khi update dynamic files.
- Orchestrator không bao giờ skip checkpoint.

Nếu sau này đổi mode (Semi-auto / Full-auto), update file này và agent `kvtm-orchestrator`.

---

## 8. Sửa đổi contract

Khi thay đổi contract của agent bất kỳ:
1. Update file này trước (nguồn chân lý)
2. Update file agent tương ứng trong `.claude/agents/`
3. Update CLAUDE.md nếu thay đổi liên quan role
4. Note thay đổi trong changelog dưới đây

---

## Changelog

| Ngày | Thay đổi |
|---|---|
| 2026-04-14 | File được tạo. 8 agent contract khởi tạo (Phase 1). |
