---
description: Chạy 1 step lẻ trong vòng task KVTM (research | plan | caption | creative | publish | moderate | analyze)
argument-hint: <step> <YYYY-MM> [extra-args]
---

Bạn được yêu cầu chạy 1 step cụ thể trong vòng task tháng cho KVTM fanpage.

**Step:** $1
**Tháng:** $2
**Extra args:** $3 $4 $5

**Step hợp lệ:** `research` | `plan` | `caption` | `creative` | `publish` | `moderate` | `analyze`

**Hướng dẫn:**
1. Validate step có trong danh sách hợp lệ. Nếu sai → báo lỗi + gợi ý đúng.
2. Dùng `Agent` tool gọi `kvtm-orchestrator` với yêu cầu: chạy step **$1** cho tháng **$2** (extra args nếu có: $3 $4 $5).
3. Orchestrator sẽ:
   - Đọc state file `_sop/kvtm_month_state_$2.json` (tạo mới nếu chưa có)
   - Check prerequisite đã done chưa (VD: step `caption` cần `plan` done)
   - Nếu prerequisite chưa done → hỏi Chị: chạy prerequisite hay override skip?
   - Gọi sub-agent tương ứng:
     - `research` → `kvtm-trend-researcher`
     - `plan` → `kvtm-content-planner`
     - `caption` → `kvtm-caption-writer`
     - `creative` → `kvtm-creative-director`
     - `publish` → `kvtm-publisher` (extra args: post_id)
     - `moderate` → `kvtm-community-moderator` (extra args: post_id)
     - `analyze` → `kvtm-performance-analyzer`
   - Show output + hỏi Chị duyệt trước khi update state
4. KHÔNG chạy step kế tự động — chỉ làm step được yêu cầu.

**Ví dụ:**
- `/kvtm-run research 2026-05` → research tháng 5
- `/kvtm-run publish 2026-05 post-03` → publish post số 3 của tháng 5
- `/kvtm-run moderate 2026-05 fb_1234567890` → moderate comment post FB ID 1234567890

Bắt đầu: gọi `kvtm-orchestrator` với step + month + extra args ở trên.
