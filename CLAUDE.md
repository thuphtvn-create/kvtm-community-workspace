# CLAUDE.md — KVTM Community Workspace

> This file governs all AI-assisted work in the `c:/AI Agent Marketing Team/KVTM/Community` workspace.
> Instructions here override default Claude behavior.

---

## Workspace Overview

This is the **Community workspace** for **Khu Vườn Trên Mây ZingPlay (KVTM)** — a mobile farm/casual game by ZingPlay with 1.2M Facebook followers. Work here covers fanpage content strategy, caption writing, content planning, performance analysis, and community workflows.

```
_content/    ← Brand foundation & game context (load when relevant)
_sop/        ← Standard operating procedures for community workflows
_template/   ← Reusable templates and reference examples
creative/    ← Creative outputs (captions, visuals briefs, scripts)
plan/        ← Monthly content plans and campaign strategies
report/      ← Performance reports and analysis
research/    ← Insights, trends, and audience research
```

---

## Brand Context Rules

### When to load context files

Always load `_content/kvtm_game_context.md` when:
- Writing any caption or post copy
- Creating a content plan
- Describing characters, tone, or game mechanics
- Setting visual direction or color palette

Load additional `_template/` files when directly relevant:
- `kvtm_content_pillars.md` — pillar definitions, caption structures, performance benchmarks
- `kvtm_caption_examples.md` — real caption references for tone and format
- `kvtm_planning_framework.md` — insight building, phase structure, KPI framework
- `kvtm_lesson_learnt.md` — historical learnings (check before recommending tactics)
- `kvtm_content_performance.md` — performance data (check before recommending content types)

### Brand voice (non-negotiable)

- **Persona**: All posts are written as **Cú** (the owl mascot) — xưng là "Cú", gọi fans là "Chủ Vườn"
- **Tone**: Cute, friendly, playful, slightly teasing ("đáng bị ăn đấm"), warm
- **Audience**: Vietnamese, primarily mobile gamers — văn phòng, mẹ bỉm, sinh viên, Gen Z–Millennial
- **Language**: Vietnamese only for all content outputs
- **Footer**: All posts (except quick notices <3 sentences and short engagement baits) must end with the standard footer — copy exactly from `_template/kvtm_caption_examples.md`, never rewrite it

---

## Output Standards

### Caption writing
- Follow the pillar-specific caption structure from `_template/kvtm_content_pillars.md`
- Match tone and emoji density to real examples in `_template/kvtm_caption_examples.md`
- Minigame posts: always include all 3 ⏰ time anchors and 📌 note
- Never invent game features, items, or events that don't exist

### Content planning
- Follow the decision tree in `_content/kvtm_planning_framework.md`
- Key Message: ≤8 words, has rhythm or rhyme where possible
- Phase structure (Teasing → Release → Amplify) for event months
- Normal month rhythm: Occasion → Minigame → Feature/Meme → Trend/Khoe
- Mandatory: 2 minigame posts per month minimum
- Never fabricate game news or updates — only plan content around real game state

### Performance analysis
- Reference `_template/kvtm_content_performance.md` for benchmarks
- Reference `_content/kvtm_lesson_learnt.md` for historical learnings
- Dynamic files (`kvtm_lesson_learnt.md`, `kvtm_content_performance.md`) are updated by the `kvtm-performance-analyzer` agent after approval — do not overwrite manually

---

## Skills & Agents — Brand-Agnostic Requirement

### Skills
- Skills must define **workflow and process only** — never hardcode KVTM-specific content
- Skills pull brand context at runtime from `_content/` and `_template/`
- A skill written for KVTM community must work for any brand if given a different context folder

### Agents
- Agents must be **brand-agnostic** — no hardcoded game names, character names, or brand voice
- Each agent has a single, clearly scoped role — no overlapping responsibilities
- Agents pull brand context at runtime
- Document each agent's role and input/output contract clearly

### Agent roles in this workspace (non-overlapping)

The workspace runs 8 agents, each with a single scoped role. Full input/output contracts: `_sop/kvtm_agent_handoff_contracts.md`.

| # | Agent | Scope | Skill chính | Does NOT do |
|---|-------|-------|-------------|-------------|
| 0 | `kvtm-orchestrator` | Điều phối vòng task tháng, quản state, checkpoint duyệt | — (dùng Agent tool) | Không tự làm việc sub-agent |
| 1 | `kvtm-trend-researcher` | Scan trend VN + seasonal + tension → insight đầu tháng | `kvtm-trend-scanner` (P2) | Không gen plan |
| 2 | `kvtm-content-planner` | Biến insight → monthly plan xlsx 6-sheet | `kvtm:planning-generator` | Không viết caption |
| 3 | `kvtm-caption-writer` | Draft caption + banner brief theo pillar | `kvtm:caption-writer` | Không gen ảnh, không quyết strategy |
| 4 | `kvtm-creative-director` | Gen banner/carousel + upload imgbb → public URL | `kvtm:social-creative-designer` | Không đăng bài, không viết caption |
| 5 | `kvtm-publisher` | Preview → confirm → post lên Facebook + log | `kvtm-fb-publisher` (P2) | Không tự viết nội dung, không batch confirm |
| 6 | `kvtm-community-moderator` | Scan comment, draft reply, pick minigame winner | `kvtm-community-replier` (P2) | Không auto-reply, không auto-announce |
| 7 | `kvtm-performance-analyzer` | Phân tích post data + update dynamic files | `kvtm-performance-reporter` (P2) | Không tạo content |

> **(P2) = Skill được tạo ở Phase 2.** Trong thời gian chờ, agent fallback dùng MCP tools trực tiếp.

---

## Workflow vận hành — Assisted Mode

Workspace chạy ở **Assisted mode**: mỗi agent draft xong → Chị duyệt → mới chạy step kế.

### Vòng task tháng

```
Research → Plan → Caption → Creative → Publish → Moderate → Analyze → (feed back Research tháng sau)
```

### Gọi orchestrator

| Command | Mục đích |
|---------|----------|
| `/kvtm-month <YYYY-MM>` | Chạy full loop, dừng ở checkpoint mỗi step |
| `/kvtm-run <step> [args]` | Chạy 1 step lẻ (research / plan / caption / creative / publish / moderate / analyze) |
| `/kvtm-status <YYYY-MM>` | Xem state hiện tại của tháng |
| `/kvtm-resume <YYYY-MM>` | Tiếp tục từ step dang dở |

Natural language tương đương cũng được (VD "chạy vòng task tháng 5").

### Checkpoint rule (BẮT BUỘC)

Sau mỗi sub-agent hoàn tất:
1. Orchestrator show tóm tắt 3–5 dòng + file path
2. Hỏi Chị: **Duyệt / Chỉnh sửa / Dừng**
3. Chỉ chạy step kế khi có confirm rõ ràng

Publish step đặc biệt: preview + confirm **từng post một**, không batch.

### File tham chiếu

- `_sop/kvtm_agent_handoff_contracts.md` — nguồn chân lý input/output giữa agent
- `_sop/kvtm_autonomous_workflow_plan_2026-04.md` — roadmap implementation
- `_sop/kvtm_month_state_template.json` — template state file
- `_sop/kvtm_month_state_<YYYY-MM>.json` — state runtime (orchestrator ghi)
- `_sop/kvtm_publish_log_<YYYY-MM>.md` — log đăng bài (publisher ghi)

---

## File Naming Convention

```
[workspace]/[folder]/kvtm_[descriptor]_[YYYY-MM].<ext>
```

Examples:
- `plan/kvtm_monthly_plan_2026-05.xlsx`
- `creative/kvtm_captions_2026-06.md`
- `creative/banner_DD-MM_<pillar>_<desc>.png`
- `report/kvtm_report_2026-04.md`
- `research/kvtm_audience_insight_2026-05.md`
- `_sop/kvtm_publish_log_2026-05.md`
- `_sop/kvtm_month_state_2026-05.json`

---

## Do Not

- Do not push to git
- Do not invent game content (items, events, features) that are not briefed
- Do not write brand-specific details into skill or agent definition files
- Do not overwrite dynamic files (`kvtm_lesson_learnt.md`, `kvtm_content_performance.md`) manually — these are agent-managed (chỉ `kvtm-performance-analyzer` update, và phải có Chị confirm)
- Do not use the standard footer for posts <3 sentences or pure engagement baits
- Do not generate Facebook URLs beyond those already documented in `_content/kvtm_game_context.md`
- Do not publish to Facebook without preview + explicit confirmation per post (Assisted mode rule)
- Do not auto-reply to comments or auto-announce minigame winners — always draft → Chị duyệt → đăng tay hoặc qua publisher confirmed
- Do not let sub-agents write to `_sop/kvtm_month_state_*.json` — only `kvtm-orchestrator` owns the state file
- Do not skip checkpoint when running `/kvtm-month` full loop
- Do not overwrite `_sop/kvtm_publish_log_*.md` — append only
