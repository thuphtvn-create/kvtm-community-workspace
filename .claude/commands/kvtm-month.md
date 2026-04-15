---
description: Chạy full loop vòng task tháng cho KVTM fanpage (research → plan → caption → creative → publish → moderate → analyze)
argument-hint: <YYYY-MM>
---

Bạn được yêu cầu vận hành full loop vòng task tháng cho fanpage KVTM ZingPlay.

**Tháng mục tiêu:** $1

**Hướng dẫn:**
1. Dùng `Agent` tool gọi sub-agent `kvtm-orchestrator` với yêu cầu: chạy full loop cho tháng $1.
2. Orchestrator sẽ:
   - Đọc hoặc tạo file state `_sop/kvtm_month_state_$1.json`
   - Chạy tuần tự các step: research → plan → caption → creative → publish → moderate → analyze
   - Dừng lại ở CHECKPOINT sau mỗi step
   - Chờ Chị duyệt (yes / chỉnh sửa / dừng) trước khi step kế
3. Với step publish: orchestrator PHẢI show preview từng post + xin Chị confirm từng post, KHÔNG batch confirm.
4. Mode vận hành: **Assisted** — không skip checkpoint dù step nào.

**Nếu thiếu thông tin bắt buộc** (VD: game event status cho planner), orchestrator hỏi Chị trước khi chạy.

Bắt đầu: gọi `kvtm-orchestrator` và để orchestrator dẫn dắt flow từ đây.
