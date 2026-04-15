---
name: Key Message word count rule
description: Cách đếm từ Key Message đúng — split by space AND em-dash, bỏ dấu gạch; phải <=8 từ thực
type: feedback
---

Key Message phải <=8 từ thực. Cách đếm đúng: split bằng regex `[\s\u2014\-]+` (bao gồm space, em-dash, hyphen), loại token rỗng.

**Why:** `str.split()` trong Python đếm em-dash `—` là một token riêng, khiến "8 từ" thực ra chỉ còn 7. Ngược lại nếu không split dấu gạch sẽ đếm thiếu.

**How to apply:** Luôn dùng regex split để kiểm tra word count trước khi ghi vào file. Limit = 8 từ thực (không đếm dấu gạch, không đếm khoảng trắng).

Ví dụ đã qua T5/2026: "Vườn Mây ngọt ngào — tháng Năm về rồi" = 8 từ thực, có nhịp cuối "ngào / rồi".
