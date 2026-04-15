---
name: kvtm-social-creative-designer
description: Use when user needs to generate carousel slides or single social media graphics for KVTM ZingPlay's Facebook fanpage, given a topic, content brief, or approved post plan. Triggers on requests like "tạo ảnh carousel", "gen banner", "thiết kế slide", "tạo visual" for KVTM.
---

# KVTM Social Creative Designer

Skill này nhận **topic hoặc content brief** và output **carousel slides (PNG) hoặc single social graphic** được gen bằng Nano Banana MCP, đúng visual language của KVTM.

Does NOT handle: caption writing, content planning, performance analysis.

---

## Step 0 — Load Brand Context

Trước khi làm bất cứ điều gì, **bắt buộc** đọc file này:

1. `_template/social-creatives/STYLE-GUIDE.md` — visual language guide: layout, typography, color palette, characters, post-type recipes, AI prompt template

Nếu file không tồn tại, báo cho user và dừng.

---

## Step 1 — Collect Brief

Hỏi / xác nhận các thông số sau trước khi gen:

| Thông số | Default | Ghi chú |
|----------|---------|---------|
| **Topic / brief** | — | Bắt buộc. Loại bài, chủ đề, key message |
| **Số slide** | **3** | 1 = single image mode |
| **Aspect ratio** | **4:5** (Facebook portrait, 1080×1350px) | Hỗ trợ: 1:1 (1080×1080), 1.91:1 (1200×628) |
| **Platform** | **Facebook** | Feed post |
| **Post type** | Tự xác định từ brief | Xem Quick Reference bên dưới |
| **Ref images** | Tự xác định từ STYLE-GUIDE | User có thể upload ref |

Nếu thiếu topic → hỏi trước, không gen mù.

---

## Step 2 — Determine Visual Direction

Từ **post type** và **topic**, ánh xạ vào visual recipe từ STYLE-GUIDE section 9:

| Post Type | Background | Nhân vật | Text Style | CTA |
|-----------|-----------|---------|------------|-----|
| Event Launch | Gradient ấm, mây | Đỏ excited | Gradient headline + outline trắng | SỞ HỮU NGAY / CHƠI NGAY |
| Minigame | Outdoor nature | Đỏ ngồi với items | Trắng + outline màu + tag MINIGAME | ĐÁP ÁN + UID |
| Poll | Sky xanh, cầu vồng | Không bắt buộc | Trắng + outline xanh | CHỌN NGAY |
| Meme | Muted forest | Jack cường điệu | Speech bubble trắng | Không cần |
| Feature Update | Sky xanh nhạt | Đỏ hoặc Cú | Gradient xanh–trắng | KHÁM PHÁ NGAY |
| Teaser | Dark gradient | Nhân vật mờ/silhouette | Mysterious, tím/xanh | ĐÓN CHỜ NHÉ |
| Code Giveaway | Warm festive | Cú tặng quà | Gold–đỏ | THAM GIA NGAY |

**Không replicate ref ảnh y hệt** — adapt và combine elements phù hợp topic.

---

## Step 3 — Design Slide Structure

### Carousel (≥2 slides)

| Vị trí | Mục đích | Nguyên tắc |
|--------|---------|-----------|
| **Slide 1** | Hook headline | Bold, attention-stopping. Minimal text. Gây tò mò hoặc hype ngay lập tức. |
| **Slides giữa** | Value / Education / Insight | Mỗi slide 1 ý rõ ràng. Text nhiều hơn nhưng hierarchy rõ. |
| **Slide cuối** | CTA / Key takeaway | Always include KVTM mechanic hoặc reward hint nếu applicable (ví dụ: "Comment ĐÁP ÁN + UID nhận 50K"). |

### Single Image Mode (1 slide)

Dùng visual recipe của post type, kết hợp hook + value + CTA trong 1 frame. Ưu tiên visual impact > text density.

---

## Step 4 — Write AI Image Prompts

Dùng **prompt template từ STYLE-GUIDE section 8**, customize cho từng slide:

```
2.5D isometric casual chibi art style, bright saturated colors, cel-shaded, clean black outline,
[MÔ TẢ SCENE — background, lighting, mood],
[TÊN NHÂN VẬT] chibi character [ACTION/POSE], [EXPRESSION],
[ITEMS / VISUAL ELEMENTS] floating around / arranged in [LAYOUT],
sparkle effects and bokeh light dots scattered,
[ASPECT RATIO] composition,
bottom-left corner: KVTM app icon circle + white search bar strip "KHU VƯỜN TRÊN MÂY ZINGPLAY",
[CTA nếu cần] bottom-right corner: orange pill-shaped CTA button "[CTA TEXT]" white bold text,
[HEADLINE TEXT] large chunky rounded font [text style theo post type] [vị trí headline],
no watermark, game UI style, Vietnamese mobile game fanpage post
```

### Aspect ratio string cho prompt
- 4:5 → `portrait 4:5`
- 1:1 → `square 1:1`
- 1.91:1 → `landscape 16:9 wide`

### Lưu ý Slide 1 (hook)
- Headline chiếm 25–40% chiều cao
- Minimal additional text
- Nhân vật + visual element đủ mạnh để stop scroll

### Lưu ý Slide cuối (CTA)
- Nếu bài có minigame reward: ghi rõ "50K" hoặc prize vào prompt
- CTA button bắt buộc (trừ Meme)
- App icon + search bar bắt buộc (trừ Meme)

---

## Step 5 — Generate Images via Nano Banana MCP

Gọi `mcp__nanobanana__generate_image` cho từng slide theo prompt đã viết ở Step 4.

**Nếu Nano Banana không khả dụng:**
> Thông báo cho user: "Em không thể gen ảnh lúc này vì Nano Banana MCP chưa kết nối. Em sẽ output các AI prompt hoàn chỉnh để Chị dùng với tool khác nhé."
> → Output toàn bộ prompts theo format Step 4, kèm ghi chú rõ từng slide.

---

## Step 6 — Output Format

```
---
## [Tên bài / Topic] | [Post type] | [Ratio] | [Số slides] slides

### Slide [N] — [Mục đích: Hook / Value / CTA]
**Prompt:**
[prompt đầy đủ]

**Generated image:** [ảnh PNG từ Nano Banana]
---
```

Sau khi gen xong, hỏi: **"Chị muốn em điều chỉnh slide nào không? Em có thể thay màu, nhân vật, layout, hoặc viết lại headline."**

---

## Brand Rules (Quick Ref)

| Element | Rule |
|---------|------|
| Admin voice | Xưng là **Cú**, gọi users là **Chủ vườn** |
| Tone | Cute, lầy nhẹ, thân thiện |
| Art style | 2.5D isometric casual chibi, cel-shaded, clean outline |
| App icon | Góc dưới trái — bắt buộc (trừ Meme) |
| CTA button | Cam #FF7A00, pill shape, chữ trắng all-caps bold, góc dưới phải |
| Font | Rounded/chunky — không dùng serif mỏng hay sans-serif thẳng |
| Nhân vật chính | 1 per banner (trừ Poll so sánh) |

---

## Common Mistakes

| Lỗi | Fix |
|-----|-----|
| Slide 1 quá nhiều text | Chỉ headline + 1 visual element mạnh |
| Dùng 2 nhân vật cùng size | Chỉ 1 nhân vật chính, nhân vật phụ nhỏ hơn rõ rệt |
| Thiếu app icon + search bar | Bắt buộc mọi bài trừ Meme |
| Headline font phẳng không outline | Luôn có outline trắng hoặc gradient + outline |
| Nhân vật che góc dưới trái | Nhân vật đứng/ngồi ở trung tâm hoặc phải |
| Gen mà không đọc STYLE-GUIDE | Phải đọc Step 0 trước, không skip |

---

## References

- `_template/social-creatives/STYLE-GUIDE.md` — visual language guide (primary reference)
- `_template/social-creatives/*.jpg` — banner mẫu thực tế (directional reference)
- `_content/kvtm_game_context.md` — game context, character descriptions
- `_template/kvtm_content_pillars.md` — post type definitions
