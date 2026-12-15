---
type: wiki
status: active
tags: [wiki, image-generation, blog-cover, banner, prompt-engineering, gemini-style]
origin: gemini-shared-chat-2026-12-15
created: 2026-11-18
updated: '2026-12-15'
source: https://share.gemini.google/MFDJq27fPxz1
---

# CẨM NANG HUẤN LUYỆN JAVIS: CÔNG THỨC TẠO ẢNH BÌA BLOG 2PRO CHUẨN GEMINI (TỶ LỆ 8:5)

Bộ quy chuẩn thiết kế ảnh bìa blog (Cover Banner `800×500 px` / `8:5`) được chuẩn hóa từ bộ 40+ mẫu thực chiến đạt chuẩn thẩm mỹ B2B của 2Pro.

---

## 1. CẤU TRÚC THỊ GIÁC CHUẨN (SPLIT-SCREEN 42/58 EDITORIAL BANNER)

Mỗi ảnh bìa blog `8:5` (`800×500 px`, `WebP < 60 KB`) bắt buộc chia 2 vùng rõ rệt nhưng hài hòa:

### A. Nửa Trái (42–46% chiều rộng) — Flat Graphic Editorial Panel
1. **Typography 3 Tầng Tiếng Việt Sắc Nét (Bắt buộc chia 3 tầng, không đổ 1 khối chữ đều nhau):**
   - **Tầng 1 (Hook / Hành động chính):** Chữ IN HOA đậm (`bold geometric sans-serif`), màu trắng (trên nền tối) hoặc xanh navy/đỏ đậm (trên nền sáng). Ví dụ: `CÁCH CHỌN XE ĐẨY`, `1 THÙNG VIM`, `CÁCH BỐ TRÍ`, `CÁCH CHỌN GIÁ TREO`.
   - **Tầng 2 (Từ khóa Sản phẩm / Chủ đề cốt lõi):** Chữ IN HOA đậm, dùng **màu nhấn nổi bật** (vàng hổ phách `#E8A838`, xanh cyan sáng, đỏ thẫm, hoặc chữ trắng nằm trên dải băng màu tương phản). Ví dụ: `TROLLEY PHÙ HỢP`, `BAO NHIÊU CHAI?`, `DỤNG CỤ VỆ SINH`, `CÂY TREO QUẦN ÁO`.
   - **Tầng 3 (Ngữ cảnh / Tiêu chuẩn bổ trợ):** Chữ thường in đậm/vừa (`sentence-case`), đặt gọn bên trong **dải ruy-băng ngang, thanh pill bo góc hoặc dải nền kem/than tương phản**. Ví dụ: `chuẩn 5S` (chữ đỏ trên nền kem), `500ml và 880ml`, `tải trọng và kích thước / lối đi khách sạn`, `gỗ tự nhiên trong phòng khách sạn & văn phòng`.
   - *An toàn lề:* Căn lề trái/trên/dưới tối thiểu `40–45px` để không bị cắt khi WordPress crop thumbnail.

2. **Xoay Vòng 4 Kiểu Bố Cục Hình Học (CHỐNG TRÙNG LẶP GIỮA CÁC BÀI):**
   *Javis BẮT BUỘC chọn **01 kiểu cụ thể** dưới đây (và luân phiên A → B → C → D qua các bài liên tiếp, tuyệt đối không viết chung chung "randomly choose" khiến AI sinh lặp 1 kiểu):*
   - **Kiểu A — Cắt Chéo Năng Động (Angled Diagonal Cut):** Đường ranh giới giữa panel trái và ảnh phải cắt chéo góc 10–18° (hoặc kèm ruy-băng gập 3D nhẹ), tạo cảm giác mạnh mẽ, kỹ thuật (hợp giá 5S, bảng nội quy, thang, thiết bị công nghiệp).
   - **Kiểu B — Đường Cong Hữu Cơ & Mảng Bo Góc (Organic Curved Wave):** Đường phân chia uốn lượn mềm mại kết hợp 1–2 mảng màu cong nhỏ ở góc trên/dưới (hợp nội thất gỗ, khách sạn, thảm, sáp thơm, vật tư mềm).
   - **Kiểu C — Dải Ruy-Băng Xếp Tầng & Chuyển Mềm (Layered Ribbon Strips + Soft Blend):** Các thanh ngang màu sắc xếp tầng cho từng dòng chữ Tầng 1–2–3, mép phải chuyển mờ nhẹ sang ảnh chụp (hợp xe đẩy trolley, quy trình nhiều bước, so sánh).
   - **Kiểu D — Chia Đứng Sạch + Thanh Nhấn Cạnh Trái & Đường Kẻ Mảnh (Clean Vertical Split + Edge Bar & Hairline Rules):** Mép ngoài cùng bên trái có 1 dải màu nhấn dọc hẹp, kết hợp các đường kẻ mảnh 1–2px ngang/dọc chia tầng chữ (hợp chai tẩy rửa, hóa chất, vật tư đóng thùng, bảng kiểm định).

3. **Chi Tiết Đồ Họa Tinh Tế (Micro-Details):**
   - **2–4 Icon Nét Mảnh Tối Giản (Minimalist Line-Art Icons):** Chỉ vẽ nét đơn (`stroke` mảnh, đồng bộ màu vàng/trắng/navy của panel), đặt thoáng ở các góc trống hoặc cạnh dòng Tầng 3 (ví dụ: xe đẩy + thước kẻ, thùng carton + chai xịt, bảng checklist 5S + cây chổi, móc treo + sơ đồ mặt bằng). Tuyệt đối KHÔNG dùng badge khuyến mãi rườm rà hay hình khối 3D rối mắt.
   - **Đường kẻ mảnh (Hairline Rules):** 1–2 đường kẻ ngang/dọc mảnh phân tách các tầng chữ.

4. **Bảng Màu Động Trích Xuất Từ Sản Phẩm (Product-Extracted Palette):**
   - Không bao giờ dùng cố định 1 màu xanh navy cho mọi bài. Phải trích xuất màu chủ đạo + màu nhấn từ chính ảnh sản phẩm đính kèm, phối cùng nền trung tính tương phản cao (than chì `#232B32`, xanh rừng `#134B32`, xanh biển sâu `#0F2A3D`, nâu gỗ `#5D2614`, hoặc nền kem `#F5EFE6`):
     * *Inox / Kỹ thuật / An toàn:* Xám than hoặc xanh rêu đậm + vàng hổ phách + kem + nhấn đỏ (cho chữ như `chuẩn 5S`).
     * *Khách sạn / Sảnh sang trọng:* Xanh teal/navy đậm + vàng đồng/gold + kem ấm.
     * *Hóa chất / Nhựa màu / Đóng gói:* Lấy đúng màu chai/nhãn (ví dụ Vim xanh dương + đỏ + vàng; xốp/nhựa lấy xanh slate + trắng sứ + cam).
     * *Gỗ / Thảm / Công viên:* Nâu đất / xanh rêu + vàng cát + kem sáng.

### B. Nửa Phải (54–58% chiều rộng) — Realistic Editorial Photography
- **Sản phẩm thật 2Pro tỷ lệ 1:1:** Giữ 100% kiểu dáng, màu sắc, cấu tạo, nhãn mác từ ảnh tham chiếu đính kèm. **Cân nhắc tỷ lệ kích thước chuẩn xác 1:1** so với bàn tay, nhân viên, bàn ghế, khung cửa trong ảnh (không phóng đại khổng lồ hay thu nhỏ phi lý).
- **Góc máy & Ánh sáng:** Góc nhìn ngang tầm mắt hoặc hơi chếch tự nhiên (KHÔNG chụp thẳng từ trên đỉnh đầu xuống nếu không cần thiết), ống kính `50mm f/1.8` xóa phông nhẹ, ánh sáng ban ngày tự nhiên `~5500K` chân thực, bối cảnh Việt Nam sạch sẽ chuẩn 5S.
- **Nhân vật & Giải phẫu:** Có thể có nhân viên/khách thao tác tự nhiên (đúng 2 tay, 2 chân, 5 ngón, 1 hành động đơn) HOẶC **không có người / chỉ thấy bàn tay** nếu sản phẩm có nhiều thanh kim loại phức tạp hoặc bài viết thiên về bố trí tĩnh.

---

## 2. CÔNG THỨC PROMPT CHUẨN CHO JAVIS (`javis_generate_image`)

Trước khi gọi `javis_generate_image(images=[local_ref_path], aspect_ratio="landscape", quality="high")`, Javis điền đầy đủ các biến sau (chọn **1 Layout Style** khác với bài trước đó và **bảng màu rút từ sản phẩm**):

```text
Create a modern, high-contrast 8:5 horizontal blog cover banner (800x500px aspect ratio) using a split-screen editorial layout:

1. COLOR PALETTE (EXTRACTED FROM ATTACHED PRODUCT):
Extract the dominant and accent colors directly from the attached product reference image, pairing [MÀU NỀN PANEL, ví dụ: deep forest teal / warm charcoal / dark navy / cream off-white] with high-contrast [MÀU NHẤN TỪ SẢN PHẨM, ví dụ: warm amber gold, crimson red, crisp white, warm cream]. Ensure vibrant, cohesive contrast—never a dull or generic template.

2. LEFT SIDE (44% width - Flat Graphic Editorial Panel):
Use the [CHỌN ĐÚNG 1 KIỂU: Angled Diagonal Cut (12-degree slant) / Organic Curved Wave with subtle corner blobs / Layered Horizontal Ribbon Strips softly blending into the photo / Clean Vertical Split with a narrow left-edge accent bar] divider between the graphic panel and the photograph.
Add subtle thin hairline divider rules and 2–3 minimalist stroke-only line-art icons related to [CHỦ ĐỀ, ví dụ: 5S checklist, broom, measuring ruler, shipping box] placed cleanly in the corners.
Render crisp, sharp, legible Vietnamese typography with 3-tier hierarchy and generous safe margins (>=45px):
- Tier 1 (Hook, bold ALL CAPS, high-contrast white/dark): "[TẦNG 1: VÍ DỤ 'CÁCH CHỌN GIÁ TREO']"
- Tier 2 (Core keyword, bold ALL CAPS, vibrant accent color): "[TẦNG 2: VÍ DỤ 'DỤNG CỤ VỆ SINH']"
- Tier 3 (Context, clean bold sentence-case inside a contrasting solid ribbon strip or rounded pill): "[TẦNG 3: VÍ DỤ 'inox công nghiệp chuẩn 5S']"

3. RIGHT SIDE (56% width - Realistic Commercial/Editorial Photography):
A realistic candid photograph shot on a 50mm lens at f/1.8 aperture with soft shallow background blur, natural daylight (~5500K white balance, zero yellow cast, soft natural shadows, authentic textures). Eye-level or slight 3/4 angle (NO top-down bird's-eye angle).
Set in [BỐI CẢNH THỰC TẾ VIỆT NAM, ví dụ: a clean modern B2B hotel lobby / bright warehouse / spotless 5S maintenance corridor]. Place the exact product from the attached reference image into the scene with 100% faithful shape, material, color, and packaging, maintaining accurate 1:1 real-life scale relative to [ĐỐI TƯỢNG ĐỐI CHIẾU TỈ LỆ, ví dụ: a Vietnamese staff member in neat uniform / marble floor tiles / standard doorway]. [TÙY CHỌN NGƯỜI: Show 1 Vietnamese staff member performing one simple natural action (strictly 2 hands, 2 feet, 5 fingers) / OR No people, clean uncluttered still-life composition]. Zero extra gibberish text, zero watermarks.
```

---

## 3. CỔNG KIỂM ĐỊNH THỊ GIÁC TRƯỚC KHI XUẤT BẢN (`javis_describe_image`)

Ảnh bìa chỉ đạt chuẩn khi qua đủ 5 tiêu chí:
1. **Đúng chữ tiếng Việt 3 tầng:** Đọc rõ ràng từng dấu thanh tiếng Việt, không sai chính tả, không chữ rác, không bị cắt lề.
2. **Đúng phong cách Split-Screen 42–46% / 54–58%:** Có phân tầng màu sắc nổi bật, có đường kẻ mảnh + 2–3 icon line-art tinh tế, không lặp lại đúng 1 kiểu bố cục với bài liền trước.
3. **Màu sắc hài hòa theo sản phẩm:** Bảng màu panel trái ăn khớp với màu thực tế của sản phẩm bên phải.
4. **Đúng sản phẩm & đúng tỉ lệ 1:1:** Sản phẩm bên phải giống 100% ảnh gốc 2Pro, không méo, không phóng đại/thu nhỏ sai thực tế.
5. **Chuẩn kỹ thuật Web:** Hậu kỳ ImageMagick đúng **`800×500 px` (`8:5`)**, định dạng **`WebP`**, dung lượng **`< 60 KB`**.

---

## 4. QUY TẮC TỐI ƯU RANK MATH SEO (BẮT BUỘC ĐẠT GREEN ZONE)

### 4.1. Cân nhắc độ dài từ khóa chính ngay từ khâu nghiên cứu:
- Cấu trúc URL của 2Pro là: `https://2pro.biz/review-san-pham/[slug-bai-viet]/`
- Phần cố định `https://2pro.biz/review-san-pham/` + dấu gạch chéo cuối đã chiếm **34 ký tự**.
- Rank Math khuyến nghị tổng độ dài URL **≤ 75 ký tự**.
- **QUY TẮC CỨNG**: Khi chọn Từ khóa chính (Focus Keyword), độ dài không dấu của từ khóa (khi chuyển thành slug) **KHÔNG ĐƯỢC VƯỢT QUÁ 40 KÝ TỰ** (để tổng URL luôn ≤ 75 ký tự).
- **QUY TẮC BẮT BUỘC VỀ SLUG**: Slug bài viết **BẮT BUỘC PHẢI CHỨA TRỌN VẸN TỪ KHÓA CHÍNH**. Tuyệt đối không cắt cụt từ khóa chính trong slug làm Rank Math báo lỗi đỏ "Từ khóa chính không xuất hiện trong URL".

### 4.2. Tiêu đề SEO & Thẻ mô tả:
- **Tiêu đề SEO (Title)**: Bắt buộc **< 60 ký tự** (giữ từ khóa chính ở đầu).
- **Thẻ mô tả (Meta Description)**: Bắt buộc **< 160 ký tự** VÀ **độ rộng pixel < 920px** (khuyến nghị 120-135 ký tự súc tích).
