# KVTM Community Workspace 🦉🌿

> AI-assisted community operations workspace cho **Khu Vườn Trên Mây ZingPlay (KVTM)** — fanpage Facebook 1.2M followers.
> 8 agent + 7 skill + 4 slash command + 5 scheduled task tạo thành vòng task tự vận hành khép kín, mode **Assisted** (AI draft → người duyệt).

---

## 🚀 Quick Start (5 phút)

1. **Clone repo này**
   ```bash
   git clone <repo-url>
   cd Community
   ```
2. **Setup credentials** — xem [`SETUP.md`](./SETUP.md) (10–15 phút)
3. **Mở workspace trong Claude Code**
   ```bash
   claude
   ```
4. **Test nhanh:**
   ```
   /kvtm-status 2026-05
   ```
   → Orchestrator sẽ đọc state + report tiến độ.

---

## 🏗 Kiến trúc

```
User / Scheduled Task
         │
         ▼
 ┌─────────────────────┐
 │  kvtm-orchestrator  │ ← điều phối toàn vòng task
 └─────────┬───────────┘
           │
   Research → Plan → Caption → Creative → Publish → Moderate → Analyze
      ↓         ↓        ↓          ↓           ↓          ↓          ↓
   7 sub-agent, mỗi agent 1 vai trò, gọi skill phù hợp
```

### 8 Agent

| # | Agent | Vai trò | Skill chính |
|---|---|---|---|
| 0 | `kvtm-orchestrator` | Điều phối + quản state + checkpoint | — (dùng Agent tool) |
| 1 | `kvtm-trend-researcher` | Scan trend VN + seasonal → insight | `kvtm:trend-scanner` |
| 2 | `kvtm-content-planner` | Insight → monthly plan xlsx | `kvtm:planning-generator` |
| 3 | `kvtm-caption-writer` | Draft caption + banner brief theo pillar | `kvtm:caption-writer` |
| 4 | `kvtm-creative-director` | Gen banner/carousel + upload imgbb | `kvtm:social-creative-designer` |
| 5 | `kvtm-publisher` | Preview → confirm → post + log | `kvtm:fb-publisher` |
| 6 | `kvtm-community-moderator` | Reply drafts + pick winner minigame | `kvtm:community-replier` |
| 7 | `kvtm-performance-analyzer` | Phân tích post + update lesson learnt | `kvtm:performance-reporter` |

### 4 Slash Command

| Command | Mục đích |
|---------|----------|
| `/kvtm-month <YYYY-MM>` | Chạy full loop 1 tháng (dừng ở mỗi checkpoint) |
| `/kvtm-run <step> <YYYY-MM>` | Chạy 1 step lẻ |
| `/kvtm-status <YYYY-MM>` | Xem tiến độ tháng đó |
| `/kvtm-resume <YYYY-MM>` | Tiếp tục từ step dang dở |

### 5 Scheduled Task (xem [`_sop/kvtm_scheduled_triggers.md`](./_sop/kvtm_scheduled_triggers.md))

| Task | Lịch |
|------|------|
| Research tháng sau | Ngày 25 09:07 |
| Draft plan tháng sau | Ngày 28 09:13 |
| Daily post prep | 08:37 mỗi ngày |
| Daily moderate | 19:03 mỗi ngày |
| Analyze tháng trước | Ngày 1 09:17 |

---

## 📁 Cấu trúc folder

```
Community/
├── .claude/
│   ├── agents/              8 agent definitions
│   ├── skills/              7 KVTM-specific skills
│   ├── commands/            4 slash commands
│   ├── agent-memory/        Agent learnings (share được)
│   └── settings.json        Claude permissions
│
├── _content/                Brand foundation (game context, framework, lesson learnt)
├── _template/               Reusable templates (content pillars, caption examples, style guide)
├── _sop/                    Standard Operating Procedures
│   ├── kvtm_autonomous_workflow_plan_2026-04.md
│   ├── kvtm_agent_handoff_contracts.md
│   ├── kvtm_scheduled_triggers.md
│   └── kvtm_month_state_template.json
│
├── research/                Output từ trend-researcher (gitignored per month)
├── plan/                    Output từ content-planner (gitignored per month)
├── creative/                Caption + banner outputs (gitignored per month)
├── report/                  Output từ performance-analyzer (gitignored per month)
│
├── CLAUDE.md                Main workspace instructions
├── README.md                File này
├── SETUP.md                 Hướng dẫn cài đặt chi tiết
├── .gitignore               Bảo vệ secrets + runtime files
├── .mcp.json.example        Template MCP config
└── .env.example             Template environment variables
```

---

## 🛡 Mode vận hành: Assisted

- **Không tự publish** — mỗi post cần Chị confirm preview
- **Không auto-reply** — reply drafts chờ duyệt
- **Không auto-announce winner** minigame — list chờ duyệt
- **Không tự apply** update dynamic files (`lesson_learnt.md`, `content_performance.md`)
- **Mỗi step phải qua checkpoint** — orchestrator dừng, hỏi "Duyệt / Chỉnh sửa / Dừng"

---

## 📚 Tài liệu tham chiếu

| File | Nội dung |
|------|----------|
| [`CLAUDE.md`](./CLAUDE.md) | Main instructions cho Claude (rules, workflow, Do Not list) |
| [`SETUP.md`](./SETUP.md) | Hướng dẫn cài đặt MCP, credentials, test fanpage |
| [`_sop/kvtm_autonomous_workflow_plan_2026-04.md`](./_sop/kvtm_autonomous_workflow_plan_2026-04.md) | Roadmap 4 phase |
| [`_sop/kvtm_agent_handoff_contracts.md`](./_sop/kvtm_agent_handoff_contracts.md) | Input/output contracts giữa 8 agent |
| [`_sop/kvtm_scheduled_triggers.md`](./_sop/kvtm_scheduled_triggers.md) | 5 scheduled task spec |

---

## 🔒 Security

- ❌ **KHÔNG commit** `.mcp.json`, `.env`, any file chứa API key/token
- ✅ `.gitignore` đã strict — secrets được block sẵn
- ✅ Mỗi teammate có **test fanpage riêng** + token riêng
- 💡 Nếu vô tình commit secret → rotate ngay + `git filter-repo` để xóa khỏi history

Xem chi tiết trong [`SETUP.md`](./SETUP.md) § Security.

---

## 👩‍💻 Maintainer

Workspace vận hành bởi team Community KVTM ZingPlay. Liên hệ nội bộ team để được hỗ trợ onboard.

---

*Brand voice: xưng **Cú**, gọi fans **Chủ Vườn**, tone cute/lầy/thân thiện.* 🦉💚
