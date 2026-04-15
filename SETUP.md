# SETUP — KVTM Community Workspace

> Hướng dẫn cài đặt từ A–Z cho teammate mới onboard. Dự kiến 15–30 phút nếu đã có sẵn Node/Python/Claude Code.

---

## 📋 Checklist tổng quan

- [ ] **§1** — Cài công cụ nền (Claude Code, Node, Python, uv)
- [ ] **§2** — Clone repo + cấu hình local
- [ ] **§3** — Tạo **test fanpage Facebook** riêng của bạn
- [ ] **§4** — Lấy các API key (Gemini, imgbb)
- [ ] **§5** — Điền credentials vào `.mcp.json` + `.env`
- [ ] **§6** — Cài Facebook MCP
- [ ] **§7** — Test smoke (5 lệnh kiểm tra)
- [ ] **§8** — Kích hoạt scheduled tasks (optional)

---

## §1 — Công cụ nền cần cài trước

| Tool | Link | Verify |
|------|------|--------|
| **Claude Code** | https://claude.com/claude-code | `claude --version` |
| **Node.js** ≥ 20 | https://nodejs.org | `node --version` |
| **Python** ≥ 3.11 | https://python.org | `python --version` |
| **uv / uvx** (cho nanobanana) | https://github.com/astral-sh/uv | `uvx --version` |
| **Git** | https://git-scm.com | `git --version` |
| **Github CLI** (optional) | https://cli.github.com | `gh --version` |

**Windows note:** chạy `powershell` với quyền user thường (không cần admin).

---

## §2 — Clone repo + cấu hình local

```bash
# Clone
git clone <repo-url> kvtm-community
cd kvtm-community

# Copy templates thành file config thực
cp .mcp.json.example .mcp.json
cp .env.example .env

# Lúc này 2 file .mcp.json và .env đang có placeholder — §3–§5 sẽ điền credentials
```

> 🔒 **Cả `.mcp.json` và `.env` đều đã trong `.gitignore` — sẽ KHÔNG bị commit.**

---

## §3 — Tạo test fanpage Facebook của riêng bạn

**Tại sao test fanpage riêng?** Để bạn thoải mái test workflow (gen caption, đăng thử, pick winner minigame giả...) mà không affect fanpage KVTM production 1.2M followers.

### 3.1 Tạo Page

1. Vào https://www.facebook.com/pages/create
2. Chọn **"Business or Brand"**
3. Đặt tên: `KVTM Test - <TênBạn>` (VD: `KVTM Test - Minh`)
4. Category: `Video Game` hoặc `App Page`
5. Bỏ qua bước thêm avatar/cover (optional cho test)

### 3.2 Lấy Page Access Token

Có 2 cách, chọn 1:

#### Cách A — Graph API Explorer (nhanh, token ngắn hạn ~2 tiếng, OK cho test)

1. Vào https://developers.facebook.com/tools/explorer/
2. Ở dropdown **"Facebook App"** → chọn app mặc định hoặc **Create New App** (type: Business)
3. Ở **"User or Page"** → chọn **"Get Page Access Token"**
4. Chọn fanpage test vừa tạo
5. Grant các permission:
   - `pages_manage_posts`
   - `pages_read_engagement`
   - `pages_read_user_content`
   - `pages_manage_engagement`
6. Click **Generate Access Token**
7. Copy token dài dạng `EAAxxxx...`

#### Cách B — System User Token (dài hạn, dùng cho production)

1. Vào https://business.facebook.com/settings/system-users
2. Tạo System User (admin quyền)
3. Assign fanpage test cho system user
4. Generate token với scope trên
5. Token không expire (trừ khi revoke)

### 3.3 Lấy Page ID

- Vào fanpage test → **About** → **Page Transparency** → Page ID
- Hoặc URL: nếu URL là `facebook.com/<tên>/` thì cần GraphAPI Explorer query `me/accounts` để lấy ID số

**Lưu lại:**
- `FB_PAGE_TOKEN=<token vừa lấy>`
- `FB_PAGE_ID=<số Page ID>`

---

## §4 — Lấy các API key khác

### 4.1 Gemini API Key (cho Nano Banana image gen)

1. Vào https://aistudio.google.com/apikey
2. Sign in Google account
3. **Create API Key** → copy key dạng `AIzaSy...`

Mặc định free tier có quota ~15 req/phút cho Gemini 2.5 Flash Image. Đủ cho test.

### 4.2 imgbb API Key (cho upload banner → public URL)

1. Vào https://api.imgbb.com/
2. **Get API Key** → sign up tài khoản miễn phí
3. Copy key

imgbb miễn phí, không giới hạn upload cho use case này.

### 4.3 Context7 (optional)

Chỉ cần nếu muốn dùng `context7` MCP tra doc library. Skip được.

---

## §5 — Điền credentials

### 5.1 Vào `.mcp.json`

Mở file `.mcp.json` (vừa copy từ `.example` ở §2):

```json
{
  "mcpServers": {
    "nanobanana": {
      "command": "uvx",
      "args": ["nanobanana-mcp-server@latest"],
      "env": {
        "GEMINI_API_KEY": "AIzaSy...PASTE_KEY_HERE",
        "IMAGE_OUTPUT_DIR": "./creative"
      }
    },
    "facebook": {
      "command": "node",
      "args": ["C:/absolute/path/to/facebook-mcp/index.js"],
      "env": {
        "FB_PAGE_TOKEN": "EAAxxx...PASTE_TOKEN_HERE",
        "FB_PAGE_ID": "123456789...PASTE_PAGE_ID_HERE"
      }
    }
  }
}
```

**Lưu ý path Facebook MCP** — §6 sẽ giúp bạn cài và lấy path đúng.

### 5.2 Vào `.env`

```
GEMINI_API_KEY=AIzaSy...
FB_PAGE_TOKEN=EAAxxx...
FB_PAGE_ID=123456789
IMGBB_API_KEY=xxx
```

File này mainly để reference và nếu bạn viết script Python tự động đọc env var. MCP đọc từ `.mcp.json`.

---

## §6 — Cài Facebook MCP

Facebook MCP không có trên package manager — cần clone repo riêng:

```bash
# Chọn thư mục workspace ngoài repo KVTM (VD: C:/Claude-MCP/)
mkdir -p "C:/Claude-MCP" && cd "C:/Claude-MCP"

# Clone Facebook MCP (link này ví dụ — thay bằng link team share)
git clone <facebook-mcp-repo-url> facebook-mcp
cd facebook-mcp

# Cài dependencies
npm install

# Lấy absolute path
pwd   # VD output: C:/Claude-MCP/facebook-mcp
```

**Copy absolute path** → dán vào `.mcp.json`:
```json
"args": ["C:/Claude-MCP/facebook-mcp/index.js"]
```

---

## §7 — Smoke Test

Mở Claude Code trong workspace:
```bash
cd kvtm-community
claude
```

Chạy 5 lệnh kiểm tra:

### Test 1 — Claude đọc được workspace
```
Liệt kê các agent trong workspace này
```
Kỳ vọng: thấy 8 agent `kvtm-*`.

### Test 2 — Slash command hoạt động
```
/kvtm-status 2026-05
```
Kỳ vọng: orchestrator báo "chưa có state tháng 5" (vì bạn là user mới).

### Test 3 — MCP Facebook kết nối
Trong Claude:
```
Gọi mcp__facebook__get_page_posts với limit=3
```
Kỳ vọng: trả về post gần nhất của fanpage test của bạn. Nếu lỗi → check `FB_PAGE_TOKEN` có đúng scope không.

### Test 4 — Nano Banana kết nối
Trong Claude:
```
Gen 1 ảnh test: "A cute owl in a floating sky garden, cartoon style"
```
Kỳ vọng: trả về ảnh. Nếu lỗi → check `GEMINI_API_KEY` + quota.

### Test 5 — Agent trend-researcher hoạt động
Trong Claude:
```
Dùng agent kvtm-trend-researcher scan trend tháng sau cho test
```
Kỳ vọng: agent load context + WebSearch + xuất file `research/`. (~5 phút)

---

## §8 — Kích hoạt scheduled tasks (optional)

Scheduled tasks đã được define trong `_sop/kvtm_scheduled_triggers.md` nhưng **không tự chạy** khi mới clone. Bạn phải tạo lại trên máy của bạn:

```
Trong Claude Code, gọi MCP:
mcp__scheduled-tasks__create_scheduled_task
```

Hoặc xem `_sop/kvtm_scheduled_triggers.md` để có spec 5 task + cron expression + prompt đầy đủ, paste từng cái.

**Lưu ý:** scheduled task chỉ fire khi Claude Code đang mở. Máy offline → task miss, fire lần kế tiếp.

**Pre-approve tool permission:** chạy "Run now" mỗi task 1 lần để pre-grant Facebook MCP + WebSearch permission — tránh task pause chờ permission sau này.

---

## 🔒 Security Checklist

Trước mỗi commit:

- [ ] `.mcp.json` KHÔNG trong `git status` (đã gitignored)
- [ ] `.env` KHÔNG trong `git status` (đã gitignored)
- [ ] `_sop/kvtm_month_state_*.json` runtime KHÔNG commit
- [ ] `_sop/kvtm_publish_log_*.md` KHÔNG commit
- [ ] Không có token/key literal trong bất kỳ file `.md` nào

**Kiểm tra nhanh trước push:**
```bash
git diff --cached | grep -iE "(AIza|EAA[A-Za-z0-9]{20,}|ghp_|sk-|api_key|access_token)" && echo "STOP — token leak detected!" || echo "OK clean"
```

Nếu vô tình commit secret rồi:
1. **Rotate token ngay** (Meta Business / Google AI Studio → revoke + tạo mới)
2. `git filter-repo --path <file> --invert-paths` để xóa khỏi history
3. Force push (cần coordinate với team)

---

## 🆘 Troubleshoot thường gặp

| Lỗi | Fix |
|-----|-----|
| `uvx: command not found` | Cài `uv` theo link §1 |
| Nano Banana không trả ảnh | Check Gemini quota + key có enable Nano Banana không |
| Facebook MCP crash | Check Node version ≥20 + token có scope đúng |
| `/kvtm-*` command không hiện | Restart Claude Code sau clone để re-scan `.claude/commands/` |
| Agent không tìm được | Verify file `.claude/agents/*.md` tồn tại + frontmatter đúng |
| Scheduled task không fire | Claude Code phải đang mở — task ở `~/.claude/scheduled-tasks/` local |

---

## 📞 Support

Onboard xong? Ping lead team nội bộ để được pair test lần đầu. Có vấn đề nào README + SETUP chưa cover → ghi lại issue để team update docs.

*Chúc Chủ Vườn mới onboard suôn sẻ! 🦉💚*
