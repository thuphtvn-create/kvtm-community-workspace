---
description: Tiếp tục vòng task KVTM từ step dang dở theo state file
argument-hint: <YYYY-MM>
---

Bạn được yêu cầu tiếp tục vòng task tháng cho KVTM fanpage từ điểm dừng.

**Tháng:** $1

**Hướng dẫn:**
1. Dùng `Agent` tool gọi `kvtm-orchestrator` với yêu cầu: resume tháng $1.
2. Orchestrator sẽ:
   - Đọc file `_sop/kvtm_month_state_$1.json`
   - Nếu không có state → báo lỗi, gợi ý dùng `/kvtm-month $1` để bắt đầu mới.
   - Nếu status = `done` → báo đã hoàn tất, không cần resume.
   - Nếu status = `waiting_user` → show lại output checkpoint trước đó, hỏi Chị: duyệt để qua step kế hay chỉnh sửa?
   - Nếu status = `in_progress` → tìm step đang dở, tiếp tục từ đó.
   - Nếu status = `blocked` → show blocker, hỏi Chị hướng xử lý.

3. Từ đây flow tiếp tục như full loop: dừng ở mỗi checkpoint, chờ Chị duyệt.

4. Mode: Assisted — không skip checkpoint.

Bắt đầu: gọi `kvtm-orchestrator` resume tháng $1.
