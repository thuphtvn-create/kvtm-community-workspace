---
name: lesson-learnt-file-status
description: Trạng thái file lesson_learnt.md — path đúng và số entries hiện có
type: project
---

File `_content/kvtm_lesson_learnt.md` tồn tại và có nội dung thực.

**Path đúng:** `_content/kvtm_lesson_learnt.md` (không phải `_template/`)

**Nội dung hiện tại:** 7 entries từ Jan–Apr 2026 (78 posts phân tích), bao gồm:
- Occasion/Holiday = pillar reach cao nhất
- Minigame = pillar comments cao nhất, bắt buộc 2 bài/tháng
- Photos > Videos về engagement
- Caption ngắn 1–2 câu + hook câu hỏi cho bài relatable
- Không bịa Bản Tin khi không có update thật

**Why:** Lần đầu agent load sai path (_template/ thay vì _content/). Fix trong lần chạy T5/2026.

**How to apply:** Luôn load từ `_content/kvtm_lesson_learnt.md`. File động — entries tăng sau mỗi tháng khi kvtm-performance-analyzer cập nhật.
