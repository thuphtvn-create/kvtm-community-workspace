---
description: Xem trạng thái vòng task KVTM của 1 tháng (step đang ở đâu, đã xong gì, còn pending gì)
argument-hint: <YYYY-MM>
---

Bạn được yêu cầu report trạng thái vòng task tháng cho KVTM fanpage.

**Tháng:** $1

**Hướng dẫn:**
1. Dùng `Agent` tool gọi `kvtm-orchestrator` với yêu cầu: check status tháng $1.
2. Orchestrator sẽ:
   - Đọc file `_sop/kvtm_month_state_$1.json`
   - Nếu file không tồn tại → báo "Tháng $1 chưa có state, chưa bắt đầu vòng task"
   - Nếu có → format output:

```
## Trạng thái tháng $1
- **Step hiện tại:** [...]
- **Status:** in_progress | waiting_user | blocked | done
- **Đã xong:** [list step done]
- **Đang chờ Chị duyệt:** [step nào đang checkpoint]
- **Pending:** [step chưa chạy]
- **Blockers:** [nếu có]
- **Next action gợi ý:** [...]
```

3. Ngoài ra liệt kê các file output đã có:
   - `research/kvtm_audience_insight_$1.md` — có/không
   - `plan/kvtm_monthly_plan_$1.xlsx` — có/không
   - `creative/kvtm_captions_$1.md` — có/không
   - Số banner trong `creative/` match tháng $1
   - `_sop/kvtm_publish_log_$1.md` — có/không, số post đã publish
   - `report/kvtm_report_$1.md` — có/không

4. CHỈ report — không chạy step nào tiếp theo.

Bắt đầu: gọi `kvtm-orchestrator` check status.
