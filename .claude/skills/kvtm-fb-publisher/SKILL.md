---
name: kvtm:fb-publisher
description: Safe Facebook Page publisher for KVTM fanpage. Enforces preview → confirm → post → log workflow with duplicate detection, caption hashing, MCP retry, and manual-post fallback. Use when publishing an approved caption + banner combination to the KVTM Facebook page.
---

# KVTM Facebook Publisher

Skill này **không** viết caption, **không** gen ảnh. Nó chỉ wrap Facebook MCP để đảm bảo quy trình đăng bài an toàn: preview → confirm → post → log.

Does NOT handle: caption writing, image generation, scheduling, comment moderation.

## Security
- Never log Facebook access token or any credential
- Never auto-post without explicit user confirmation in chat
- Refuse out-of-scope requests explicitly

---

## Step 0 — Load Publish Log

Determine target log file by month:
```
log_path = "_sop/kvtm_publish_log_YYYY-MM.md"
```

Where `YYYY-MM` is derived from `scheduled_time` (if provided) or current date.

If file does not exist, it will be created in Step 6.

---

## Step 1 — Validate Input

Required input:
| Field | Type | Required |
|-------|------|----------|
| `post_id` | string (internal ID, e.g. `post-03` or `minigame-17-04`) | ✅ |
| `caption` | string (ready-to-publish) | ✅ |
| `image_public_url` | string (HTTPS URL, NOT local path) | ✅ |
| `scheduled_time` | string (ISO or DD-MM-YYYY HH:MM) | optional, for logging only |
| `pillar` | string (Minigame / Event / Code Giveaway / ...) | optional, for log |

**Validation rules:**
- `image_public_url` phải bắt đầu bằng `https://` (Facebook MCP từ chối local path)
- `caption` không rỗng, ≥20 ký tự
- `post_id` không chứa khoảng trắng / ký tự đặc biệt (dùng làm key log)

Nếu thiếu → dừng, yêu cầu bổ sung.

---

## Step 2 — Duplicate Check

Đọc `log_path` (nếu tồn tại). Quét:

1. **Check by `post_id`:** Nếu có entry với `post_id` trùng và `status = success` → báo:
   > ⚠️ Post `<post_id>` đã được đăng lúc `<published_at>` (FB post ID: `<fb_post_id>`). Không đăng lại.

2. **Check by caption hash:** Tính `caption_hash = md5(caption)[:8]`. Nếu hash trùng entry `success` khác → báo:
   > ⚠️ Caption giống 100% với post `<other_post_id>` đã đăng lúc `<published_at>`. Xác nhận Chị muốn đăng trùng caption?

User phải confirm rõ mới tiếp Step 3.

---

## Step 3 — Format Preview

Show block chuẩn:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 PREVIEW — Đăng lên fanpage KVTM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Post ID nội bộ: <post_id>
Pillar: <pillar nếu có>
Scheduled: <scheduled_time nếu có, không có thì "đăng ngay">
Caption length: <X> ký tự
Caption hash: <md5-first-8>

--- CAPTION ---
<full caption>

--- BANNER ---
🖼  <image_public_url>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

Hỏi Chị cuối block:
> **Chị confirm đăng post này không ạ?**
> - `yes` / `đăng đi` → em gọi Facebook MCP
> - `edit caption: <nội dung mới>` → em update caption rồi show preview lại
> - `cancel` → em dừng, không đăng

Chỉ tiếp Step 4 khi Chị trả "yes" / "đăng đi" / "ok" / "confirm" rõ ràng.

---

## Step 4 — Post via Facebook MCP

Gọi:
```
mcp__facebook__post_photo_to_page(
    message=<caption>,
    image_url=<image_public_url>
)
```

**Retry rules:**
- Nếu MCP trả network/timeout error → retry 1 lần (đợi 5 giây)
- Nếu MCP trả lỗi auth/permission → KHÔNG retry, báo Chị ngay
- Nếu MCP trả lỗi image URL unreachable → bounce lại creative-director, không retry

---

## Step 5 — Handle Failure (Fallback)

Nếu sau retry vẫn fail:

1. Set `status = failed_mcp`
2. Xuất block fallback để Chị đăng tay:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Facebook MCP không đăng được.
Em xuất block để Chị copy-paste đăng tay:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[CAPTION — copy nguyên block dưới]
<full caption>

[BANNER — tải ảnh từ link này]
<image_public_url>

[LOCAL PNG — backup]
<local_path nếu có>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

3. Vẫn ghi log entry với `status = failed_mcp` để track.

---

## Step 6 — Log Entry

Append vào `log_path` (tạo file + header nếu chưa có):

```markdown
# KVTM Publish Log — Tháng YYYY-MM

[nếu là file mới, header này thôi]

---

## Post <post_id> — <DD-MM-YYYY HH:MM>
- Pillar: <pillar>
- Caption hash: <md5-8>
- Caption length: <X> ký tự
- Banner URL: <image_public_url>
- FB post ID: <fb_post_id hoặc "N/A (failed_mcp)">
- FB post URL: https://facebook.com/<fb_post_id> (nếu success)
- Status: success | failed_mcp
- Scheduled: <scheduled_time nếu có>
- Published at: <ISO timestamp>
- Notes: <nếu có>
```

Append-only — không ghi đè entries cũ.

---

## Step 7 — Return Output

Trả về structured output:

```json
{
  "post_id": "<post_id>",
  "fb_post_id": "<fb_post_id hoặc null>",
  "fb_post_url": "https://facebook.com/<...> hoặc null",
  "status": "success | failed_mcp | cancelled",
  "published_at": "<ISO>",
  "log_appended": true,
  "caption_hash": "<md5-8>",
  "notes": "<nếu có>"
}
```

---

## Quick Reference — MCP tools dùng

| Tool | Khi nào |
|------|---------|
| `mcp__facebook__post_photo_to_page` | Post chính (caption + ảnh) |
| `mcp__facebook__post_to_page` | Post chỉ text (hiếm — KVTM hầu như luôn có ảnh) |
| `mcp__facebook__get_page_posts` | Verify đã đăng chưa khi không chắc |

---

## Rules (non-negotiable)

| Rule | Ghi chú |
|------|---------|
| Luôn preview trước khi gọi MCP | KHÔNG skip dù Chị quen thuộc |
| Chị confirm từng post | KHÔNG batch "đăng hết đi" |
| Duplicate check bằng post_id VÀ caption hash | Bảo vệ double post |
| Không modify caption/URL đã nhận | Nếu cần sửa → Chị ra lệnh "edit caption: ..." |
| Log append-only | KHÔNG rewrite entries cũ |
| Không log token/credential | An toàn privacy |
| Fallback khi MCP fail | Luôn cho Chị option đăng tay |

---

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| Dùng local path thay public URL | Bounce về `kvtm-creative-director` upload imgbb lại |
| Skip preview để "đỡ mất thời gian" | Không. Luôn preview. |
| Đăng 5 post liên tiếp không hỏi | Phải confirm từng cái. |
| Quên log khi MCP fail | Vẫn log với `failed_mcp` status. |
| Ghi đè log entry cũ | Append only, không edit entries cũ. |

---

## References

- `_sop/kvtm_agent_handoff_contracts.md` — contract giữa publisher và các agent khác
- `_sop/kvtm_publish_log_YYYY-MM.md` — log file per month (tạo bởi skill này)
- Facebook MCP docs (check với `/mcp` nếu cần schema hiện tại)
