---
name: 2Pro Tạo Ảnh Chuyên Nghiệp
description: Tra cứu và lưu cache ảnh sản phẩm nền trắng 2Pro, trích xuất đúng sản phẩm theo nội dung/caption và tạo ảnh thương mại WebP <60KB.
group: Marketing
---

# 2Pro Tạo Ảnh Chuyên Nghiệp (Cache Ảnh Nền Trắng + Prompt 6 Lớp + Kiểm Định Vision)

## Khi nào dùng

Kích hoạt khi cần tìm, lưu trữ hoặc tạo mới hình ảnh minh họa khớp với đoạn nội dung, mô tả ảnh và caption cho website `2pro.biz` (riêng Fanpage chỉ tra cứu lấy ảnh thật, không sinh ảnh AI). **Mọi ảnh tạo ra bắt buộc chuẩn tỷ lệ `8:5` (`800x500 px`), đổi sang `WebP` dung lượng `< 60 KB` rồi mới được upload lên WordPress Media:**
- Ảnh bìa bài blog chuẩn `8:5` (`800x500 px`, Khuôn 1).
- Ảnh thân bài blog, ảnh bối cảnh sản phẩm, ảnh tư liệu kho bãi B2B (Khuôn 4), ảnh đời thường (Khuôn 2A/2B/2C), bếp trắng pastel (Khuôn 3), POV người mua tại cửa hàng (Khuôn 6) và banner infographic 3 lợi ích + 3 cách dùng (Khuôn 5) -> tất cả đều xuất chuẩn **`800x500 px` (`8:5`), `WebP`, `< 60 KB`**.

## Chuẩn bị & Kho Lưu Trữ Ảnh Nền Trắng (Cache-First)

Hệ thống duy trì sẵn kho chỉ mục **882+ sản phẩm 2Pro** tại `knowledge/media-catalog/product-images-index.json` và thư mục cache ảnh gốc `attachments/product-refs/`, vận hành qua công cụ:
`python skills/2pro-tao-anh-chuyen-nghiep/scripts/catalog_lookup.py`

- `search "<từ khóa>"` - Tìm nhanh sản phẩm phù hợp với nội dung bài / caption (trả về ID, tên, URL ảnh đại diện và trạng thái cache).
- `fetch --id <id> [--url <url>]` - Tải ảnh sản phẩm về `attachments/product-refs/product-<id>.<ext>` để đưa vào Vision và tái sử dụng lâu dài.
- `save --id <id> --local-path "..." --white-bg true|false --specs "..."` - Lưu lại kết quả đã xem qua Vision (`visual_specs`) và xác nhận nền trắng để **các lần gọi sau dùng thẳng mà không phải xem lại từ đầu**.
- `stats` - Kiểm tra số lượng ảnh nền trắng đã được lưu cache.

**Công cụ hậu kỳ:** `C:\Program Files\ImageMagick-7.1.2-Q8\magick.exe` (nén WebP < 60KB).

## Quy trình 5 Bước (Xem & Lưu -> Trích xuất -> Tạo ảnh theo Mô tả & Caption)

### Bước 1: Phân tích Nội dung, Mô tả ảnh & Caption
- Đọc đoạn nội dung bài viết đang nói tới, yêu cầu mô tả ảnh (`image_plan`) và **Caption** dự kiến.
- Liệt kê chính xác tên sản phẩm 2Pro, bối cảnh (khách sạn, bệnh viện, nhà xưởng, văn phòng, cửa hàng), hành động và mọi phụ kiện phải xuất hiện trong khung hình.

### Bước 2: Ưu Tiên Tìm & Nhìn Ảnh Đã Có Trên Media Library, Chỉ Tạo Mới Khi Cần
1. **Tìm & nhìn trực quan ảnh có sẵn trên WordPress Media Library (`aafm-get-media` + `javis_describe_image`):**
   - Khi minh họa bài blog, ưu tiên tìm các ảnh đã tải lên Media Library từ trước.
   - **BẮT BUỘC gọi `javis_describe_image` để nhìn trực tiếp ảnh** (không chỉ dựa vào tên file, alt text hay mô tả) nhằm xác nhận đúng sản phẩm, đúng chất liệu, đúng bối cảnh nội dung đang nói, không dính watermark đối thủ hay chữ bìa đè lên ảnh. Nếu phù hợp -> **tái sử dụng ngay**.
   - **Chỉ tạo ảnh mới khi thật sự không tìm được ảnh nào phù hợp trên Media.**
2. **Tra cứu Cache Ảnh Sản phẩm Nền Trắng (`catalog_lookup.py search`) khi cần tạo ảnh mới:**
   - **Nếu Cache Hit (`white_bg_verified: true` và file `local_ref_path` đã tồn tại):** Dùng NGAY ảnh nền trắng đó và đọc `visual_specs` đã lưu, **BỎ QUA hoàn toàn bước xem lại ảnh nền trắng gốc**.
   - **Nếu Cache Miss (chưa xác minh hoặc sản phẩm mới sau 10/11/2026):**
     + Nếu có sẵn `featured_image_url` trong catalog -> chạy `catalog_lookup.py fetch --id <id>` để tải ảnh đại diện về `attachments/product-refs/`.
     + Nếu sản phẩm chưa có trong catalog -> gọi `wordpress-2pro-bai-nhap__aafm-get-posts(post_type="product", search="...")` hoặc `aafm-get-media(search="...")` lấy URL ảnh sản phẩm nền trắng, rồi chạy `catalog_lookup.py fetch --id <id> --url "<url>"`.
     + Gọi `javis_describe_image` **MỘT LẦN DUY NHẤT** kiểm tra xem đó có phải **ảnh sản phẩm nền trắng sạch (`#FFFFFF`), không chữ đè, không logo đối thủ** hay không (vì ảnh nền trắng giúp AI tách khối và ghép bối cảnh chuẩn xác nhất). Nếu ảnh đại diện có nền phức tạp, kiểm tra tiếp `gallery_urls` hoặc media khác để chọn tấm nền trắng tốt nhất.
     + Ghi nhận ngay vào kho bằng `catalog_lookup.py save --id <id> --local-path "attachments/product-refs/..." --white-bg true --specs "<mô tả chi tiết màu sắc, chất liệu, bộ phận>"` để dùng vĩnh viễn cho mọi phiên sau.

### Bước 3: Thiết kế Prompt 6 Lớp (Không Trùng Lặp) & Tạo ảnh từ Sản phẩm Nền Trắng
Truyền ảnh nền trắng đã trích xuất vào `images` của `javis_generate_image` (tối đa 4 ảnh nếu phối nhiều sản phẩm; luôn dùng `aspect_ratio: "landscape"` cho toàn bộ 6 khuôn để xuất chuẩn **`8:5` - `800x500 px`**) và dựng Prompt 6 lớp bám sát **Mô tả ảnh + Caption**:
1. **Product Fidelity & Materials (Chung mọi khuôn):** Giữ 100% kiểu dáng, hình dáng, màu sắc, cấu tạo, nắp, bao bì, chi tiết, nhãn, quy cách đóng gói, độ dày, kết cấu bề mặt thật (*brushed matte stainless steel*, *matte ABS plastic*, sợi microfiber, carton...) và tỷ lệ kích thước thực tế theo `visual_specs`; **không tự thêm bộ phận**.
2. **Caption & Scene Alignment:** Đảm bảo 100% đối tượng, số lượng, `[chi tiết cần làm nổi bật]`, công năng thao tác, hoặc bộ text Khuôn 5 (`[tiêu đề chính xác]`, `[lợi ích 1..3]`, `[cách dùng 1..3]`) và bối cảnh nêu trong **Mô tả ảnh & Caption** đều xuất hiện rõ ràng.
3. **Subject & Anatomy:**
   - **Khuôn 1:** Nhân viên người Việt đồng phục gọn gàng, biểu cảm tập trung tự nhiên, tối đa 1 hành động duy nhất, đúng 2 chân, 2 tay, 5 ngón/tay (khuyến khích đeo găng tay bảo hộ).
   - **Khuôn 2A, 2B & Khuôn 4:** Tuyệt đối **không có người**.
   - **Khuôn 2C:** Chỉ **một người xuất hiện bán phần** (tay/cánh tay dùng tay chỉ vào hoặc thao tác với `[chi tiết cần làm nổi bật]` minh họa cách sử dụng), **không lấy người làm chủ thể**; bàn tay đúng 5 ngón tự nhiên.
   - **Khuôn 3:** **Một đôi tay đang sử dụng sản phẩm đúng công năng**; **chỉ lấy tay và vật dụng cần thiết, không hiện khuôn mặt**; 2 bàn tay đủ ngón tự nhiên.
   - **Khuôn 5 (Infographic 8:5):** Sản phẩm làm chủ thể lớn ở trung tâm; 3 khung nhỏ `[cách dùng 1..3]` phía dưới chỉ hiện tay/thao tác tối giản (nếu cần), không bịa thêm người làm chủ thể.
   - **Khuôn 6 (POV Người mua cầm tay tại cửa hàng):** Chỉ thấy **một bàn tay mặc áo dài tay màu trung tính** đang **cầm `[sản phẩm]` ở giữa khung hình, đưa gần máy ảnh** để thấy rõ toàn bộ **mặt trước, nắp, hình dáng và màu sắc** (tay đúng 5 ngón tự nhiên, không che khuất nhãn chính).
4. **Macro Context & Foreground Props:**
   - **Khuôn 1:** Không gian Việt Nam sạch sẽ chuẩn 5S; biển tường trơn phẳng không chữ.
   - **Khuôn 2A & 2B:** Không gian trong nhà tối giản, sạch sẽ, không đồ vật gây xao nhãng.
   - **Khuôn 2C:** Góc sinh hoạt gọn gàng cạnh tủ và kệ đồ màu sáng, **có đồ dùng thật nhưng ngăn nắp**, không cảm giác dàn dựng studio.
   - **Khuôn 3:** **Căn bếp trắng sáng, sạch sẽ**, thao tác bên cạnh **bồn rửa inox**; phía sau là **vòi nước inox, tường gạch trắng và rèm cửa sáng màu** (có thể thêm **một chậu cây nhỏ ở rìa khung hình**); **đặt thêm vài sản phẩm cùng loại xếp gọn ở tiền cảnh** để thấy rõ màu sắc, độ dày và kết cấu bề mặt.
   - **Khuôn 4 (Kho bãi B2B):** Nhiều `[sản phẩm]` được **xếp gọn thành các hàng trong khu vực kho hoặc nơi tập kết hàng**; đặt **một vài sản phẩm ở tiền cảnh**, những sản phẩm còn lại **lặp lại về phía sau để thể hiện số lượng lớn**; có thể đặt **thùng carton đóng gói bên cạnh nếu phù hợp** với sản phẩm. Bối cảnh **sàn bê tông và tường kho thật, sạch ở mức thực tế, không trang trí**.
   - **Khuôn 5 (Banner Infographic 8:5):** Đặt sản phẩm lớn ở trung tâm trên **mặt bếp sáng** với **hậu cảnh căn bếp hiện đại được làm mờ nhẹ**. Phía trên chừa vị trí cho `[logo thương hiệu]` và tiêu đề lớn, rõ ràng: `"[tiêu đề chính xác]"`; bên trái bố trí **3 lợi ích theo chiều dọc** (mỗi lợi ích có **biểu tượng nét đơn giản trong vòng tròn trắng** + dòng chữ: `"[lợi ích 1]"`, `"[lợi ích 2]"`, `"[lợi ích 3]"`); phía dưới tạo **3 khung ảnh nhỏ có viền bo góc** minh họa `[cách dùng 1]`, `[cách dùng 2]` và `[cách dùng 3]` kèm chú thích ngắn.
   - **Khuôn 6 (Kệ hàng siêu thị / cửa hàng):** Phía sau bàn tay cầm sản phẩm là **kệ hàng có nhiều sản phẩm cùng loại được xếp thành các hàng**; **hậu cảnh hơi mờ** để sản phẩm đang cầm nổi bật nhưng vẫn nhận ra bối cảnh cửa hàng; **một phần sàn cửa hàng xuất hiện ở cuối ảnh**. *(Chỉ áp dụng cho sản phẩm cầm vừa 1 tay như chai tẩy rửa, bình xịt, cuộn túi rác, găng tay, khăn đóng gói; KHÔNG áp dụng cho xe đẩy hoặc thùng rác cỡ lớn).*
5. **Lighting, Camera & Bố cục (Chọn ĐÚNG 1 Khuôn - CẤM trộn chéo ánh sáng, góc máy & tông màu giữa 6 khuôn; tất cả xuất chuẩn ngang `8:5` - `800x500 px`):**
   - **Khuôn 1 - Thương mại `50mm F1.8, 5500K` (`landscape 8:5` - Ảnh Bìa Blog 8:5, Action Shot toàn thân, Storage 5S rộng):**
     `Phong cách ảnh chụp thật, ống kính 50mm, khẩu độ F1.8, nền mờ nhẹ. Ánh sáng tự nhiên ban ngày, cân bằng trắng khoảng 5500K, không ám vàng, không lệch màu. Xoá hết chi tiết thừa, bóng đổ mềm, tự nhiên, màu điềm đạm, không quá rực.` *(Riêng Ảnh Bìa Blog 8:5: áp dụng Split-Screen 42-46% / 54-58% theo `blog-cover-image` và `wiki/cong-thuc-tao-anh-bia-blog-gemini-style.md` — dùng typography 3 tầng tiếng Việt + xoay vòng 4 kiểu hình học A/B/C/D + icon line-art + bảng màu trích từ sản phẩm, KHÔNG áp dụng quy tắc "không chữ" của ảnh thân bài).*
   - **Khuôn 2 - Đời thường Chụp Điện Thoại `8:5` (`landscape` - Sàn gạch xám, Ánh sáng hơi ấm):**
     + *Lõi phong cách chung Khuôn 2 (luôn ghép với Lớp 1 & 6, không lặp lại giữa 2A, 2B và 2C):* `Ảnh chụp chân thực [tên sản phẩm + visual_specs] trên sàn gạch xám / xám nhạt trong không gian trong nhà gọn gàng, đáng tin cậy. Khung hình ngang tỷ lệ 8:5. Ánh sáng tự nhiên dịu / ánh sáng trong nhà dịu mềm, màu sắc trung tính hơi ấm (ít bão hòa), bóng đổ nhẹ/mềm tự nhiên. Phong cách ảnh sản phẩm đời thường chụp bằng điện thoại, chi tiết rõ thực tế nhưng không chỉnh sửa quá bóng bẩy hay dàn dựng studio.`
     + *Chọn 1 trong 3 Biến thể Cảnh & Góc máy:*
       * **Biến thể 2A (Tựa tường phẳng thoáng trên - Tổng thể / Bộ sản phẩm - Không người):** Sắp xếp `[sản phẩm hoặc bộ sản phẩm]` trên sàn gạch xám nhạt tựa sát **bức tường màu kem trơn có chân tường xám**; sản phẩm chiếm **phần dưới và giữa khung hình, chừa khoảng trống thoáng phía trên**; góc chụp **thẳng hơi chếch**.
       * **Biến thể 2B (Góc nhà có chiều sâu & Cận ngang tầm - 1 Sản phẩm đơn lẻ - Không người):** Đặt trên sàn gạch xám trong góc nhà gọn gàng; phía sau là **tường màu kem, có một phần khung cửa gỗ và mảng tường lát gạch xanh đậm để tạo chiều sâu**; sản phẩm ở **giữa khung hình, chụp gần, chiếm phần lớn khung hình**, góc nhìn **ngang tầm sản phẩm và hơi chếch nhẹ** thấy rõ hình dáng, bề mặt, chất liệu và các bộ phận thực tế.
       * **Biến thể 2C (Góc sinh hoạt có tủ/kệ & Tay thao tác bán phần - Hướng dẫn chi tiết):** Đặt trên sàn gạch xám nhạt **cạnh tủ và kệ đồ màu sáng** trong góc sinh hoạt có đồ dùng thật ngăn nắp; **một người chỉ xuất hiện một phần (tay/cánh tay) dùng tay chỉ vào hoặc thao tác với `[chi tiết cần làm nổi bật]` để minh họa cách sử dụng**; chụp gần ở **góc hơi từ trên xuống**, sản phẩm nằm ở **trung tâm và chiếm phần lớn ảnh** thấy rõ hình dáng, chất liệu và các bộ phận.
   - **Khuôn 3 - Bếp Trắng Sáng Pastel & Đôi Tay Thao Tác `8:5` (`landscape` - Đồ gia dụng, khăn lau, găng tay, cọ rửa, chai xịt/tẩy rửa):**
     `Ảnh chụp chân thực [sản phẩm gia dụng / vật tư 2Pro + visual_specs] theo bố cục ảnh ngang tỷ lệ 8:5. Chụp gần ở góc ngang hơi chếch. Ánh sáng ban ngày khuếch tán qua cửa sổ, tông trắng sáng, màu pastel nhẹ, bóng đổ mềm. Ưu tiên thể hiện rõ chất liệu và thao tác sử dụng; hình ảnh tự nhiên, sạch và sắc nét.` *(Ghép với Lớp 3 & 4 Khuôn 3 + Lớp 1 & 6 chung).*
   - **Khuôn 4 - Tư Liệu Hàng Hóa Kho Bãi Số Lượng Lớn `8:5` (`landscape` - Chứng minh hàng sẵn kho B2B, bán sỉ, tập kết lô hàng & đóng gói carton):**
     `Ảnh chụp chân thực nhiều [sản phẩm + visual_specs] xếp thành hàng. Chụp từ góc hơi cao và chếch 45 độ, nhìn rõ mặt trước, hình dáng, màu sắc và cách sắp xếp hàng. Khung hình ngang tỷ lệ 8:5, ánh sáng ban ngày tự nhiên, màu sắc trung thực, bóng đổ nhẹ. Phong cách ảnh tư liệu hàng hóa chụp bằng điện thoại, sắc nét nhưng không chỉnh sửa quá mức.` *(Ghép với Lớp 3 & 4 Khuôn 4 + Lớp 1 & 6 chung).*
   - **Khuôn 5 - Banner Infographic Sản Phẩm `8:5` (`landscape`, xuất `800x500` - Tổng hợp 3 lợi ích & 3 cách dùng trên điện thoại / website):**
     `Thiết kế banner infographic sản phẩm gia dụng dạng ảnh ngang tỷ lệ 8:5. Thiết kế sạch, cân đối, dễ đọc trên điện thoại; nền trắng kem, chữ và đường viền xanh lá đậm, ánh sáng mềm, ảnh sản phẩm chân thực. Chỉ sử dụng các thông tin và tính năng được cung cấp, không tự thêm công dụng, thông số hoặc logo.` *(Nếu chưa truyền file `[logo thương hiệu]` thật qua `images`, chừa khoảng trống trên cùng để chèn sau chứ không tự vẽ logo).*
   - **Khuôn 6 - Góc Nhìn Người Mua Tại Siêu Thị / Cửa Hàng `8:5` (`landscape` - Kiểm tra cận mặt trước, nắp, bao bì sản phẩm cầm vừa tay tại điểm bán):**
     `Ảnh chụp chân thực theo góc nhìn của người mua hàng trong siêu thị hoặc cửa hàng. Chụp bằng điện thoại ở góc hơi từ trên xuống, ảnh ngang tỷ lệ 8:5, ánh sáng đèn cửa hàng tự nhiên, màu sắc trung thực, không tạo dáng quá hoàn hảo như ảnh studio.` *(Ghép với Lớp 3 & 4 Khuôn 6 + Lớp 1 & 6 chung).*
   - *(Chuẩn hóa tỷ lệ đầu ra: Mọi khuôn sinh `"landscape"` và hậu kỳ ImageMagick crop/resize chuẩn **`800x500 px` (`8:5`)** sao cho không cắt phạm sản phẩm, bàn tay hay tiền cảnh).*
6. **Negative Guardrails:**
   - **Chung mọi khuôn:** Không giữ khung nền trắng hay viền cắt dán 2D, không màu rực giả 3D/không dựng 3D, không quảng cáo studio hay chỉnh sửa quá mức/bóng bẩy (trừ ánh sáng mềm thiết kế sạch ở Khuôn 5), **không tự thêm bộ phận, công dụng, thông số mới hay logo lạ ngoài dữ liệu cung cấp, không watermark**.
   - **Riêng Khuôn 1-4 & Khuôn 6 (dành cho ảnh thân bài chụp thuần không chữ tự tạo; riêng Ảnh Bìa Blog 8:5 thì dùng typography 3 tầng theo `cong-thuc-tao-anh-bia-blog-gemini-style.md`):** Không tự thêm nhãn, chữ rác, logo hay công dụng mới; không chi tiết thừa gây xao nhãng (2C giữ đồ dùng thật ngăn nắp; Khuôn 3 giữ sản phẩm tiền cảnh xếp gọn; Khuôn 4 giữ kho thật không trang trí; Khuôn 6 giữ kệ hàng & sàn cửa hàng tự nhiên); riêng Khuôn 1 không ám vàng/lệch màu, không 3 chân/3 giày, không dụng cụ mọc 2 đầu.

### Bước 4: Cổng Kiểm Định Thị Giác (`javis_describe_image`) & Hậu Kỳ WebP
- Gọi `javis_describe_image` soi ảnh vừa tạo:
  + *Chung:* Khớp 100% sản phẩm 2Pro từ ảnh nền trắng gốc (kiểu dáng, hình dáng, chất liệu, cấu tạo, nắp, bao bì, nhãn, quy cách đóng gói, tỷ lệ thật, không tự thêm bộ phận); đủ chi tiết trong **Mô tả ảnh & Caption**; không dựng 3D, không bịa nhãn/chữ/logo/thông số/công dụng mới, không watermark.
  + *Khuôn 1:* Đúng chuẩn 5500K tự nhiên không ám vàng, màu điềm đạm, nền mờ nhẹ F1.8, đạt giải phẫu người (=2 chân, =2 tay), không dị tật dụng cụ, không chữ rác.
  + *Khuôn 2:* Ánh sáng dịu tự nhiên hơi ấm, màu trung tính chuẩn ảnh điện thoại không giống studio, không chữ/logo; đúng biến thể (**2A:** không người/vật thừa, sàn gạch xám nhạt + tường kem trơn chân tường xám, còn khoảng trống thoáng phía trên; **2B:** không người/vật thừa, sàn gạch xám + tường kem có khung cửa gỗ & gạch xanh đậm, chụp gần ngang tầm chiếm phần lớn khung hình; **2C:** góc sinh hoạt có đồ dùng thật ngăn nắp cạnh tủ/kệ màu sáng, chỉ xuất hiện bán phần tay chỉ/thao tác vào `[chi tiết cần làm nổi bật]` không lấn làm chủ thể, bàn tay 5 ngón tự nhiên, góc hơi từ trên xuống chiếm phần lớn ảnh).
  + *Khuôn 3:* Không hiện khuôn mặt; chỉ thấy đôi tay sử dụng đúng công năng cạnh bồn rửa inox trong căn bếp trắng sáng (vòi inox, tường gạch trắng, rèm sáng màu, có thể có chậu cây nhỏ ở rìa); có vài sản phẩm cùng loại xếp gọn ở tiền cảnh thấy rõ màu sắc, độ dày, kết cấu bề mặt; chụp gần góc ngang hơi chếch, ánh sáng ban ngày khuếch tán qua cửa sổ tông trắng sáng pastel nhẹ, sắc nét, không chữ/logo.
  + *Khuôn 4:* Tuyệt đối không có người; nhiều sản phẩm xếp gọn thành hàng từ tiền cảnh lặp lại về phía sau thể hiện số lượng lớn (có thùng carton đóng gói phù hợp nếu cần); sàn bê tông + tường kho thật không trang trí; góc hơi cao chếch 45 độ nhìn rõ mặt trước/màu sắc/cách xếp; ảnh tư liệu điện thoại ánh sáng ban ngày tự nhiên, giữ nguyên nhãn/quy cách gốc, không tự tạo chữ/logo/thông số mới.
  + *Khuôn 5:* Nền trắng kem, chữ & viền xanh lá đậm sạch cân đối dễ đọc trên điện thoại; sản phẩm trung tâm trên mặt bếp sáng + hậu cảnh bếp hiện đại làm mờ nhẹ; chừa vị trí `[logo thương hiệu]` phía trên (không tự vẽ logo lạ); tiêu đề `[tiêu đề chính xác]`, đúng 3 icon nét đơn vòng tròn trắng + 3 lợi ích bên trái, đúng 3 khung bo góc + chú thích `[cách dùng 1..3]` phía dưới đúng chính tả tiếng Việt và **không tự bịa công dụng hay thông số ngoài dữ liệu cung cấp**.
  + *Khuôn 6:* Một bàn tay mặc áo dài tay màu trung tính (5 ngón tự nhiên) cầm sản phẩm vừa tay đưa gần máy ảnh ở giữa khung hình, thấy rõ toàn bộ mặt trước, nắp, hình dáng, màu sắc và bao bì gốc (tay không che mất mặt nhãn); phía sau là kệ hàng nhiều sản phẩm cùng loại xếp hàng hơi mờ và có một phần sàn cửa hàng ở cuối ảnh; ánh sáng đèn cửa hàng tự nhiên, màu trung thực, không tạo dáng quá hoàn hảo như studio.
- Nếu lỗi -> tự sửa prompt nhắm thẳng lỗi đó và sinh lại (tối đa 3 lần).
- Chạy `C:\Program Files\ImageMagick-7.1.2-Q8\magick.exe` xuất **WebP `< 60 KB`** đúng kích thước chuẩn **`800x500 px` (tỷ lệ `8:5`)** cho mọi khuôn.
- **Cổng chặn trước khi Upload Media:** CHỈ được upload lên WordPress Media khi tệp thành phẩm đã đạt đủ cả **`800x500 px` (`8:5`)**, định dạng **`WebP`** và dung lượng **`< 60 KB`**.

### Bước 5: Xuất Mã Chèn & Báo Cáo Đồng Bộ
- Trả ảnh thành phẩm, shortcode WordPress `[caption id="attachment_ID" align="aligncenter" width="800"]` khớp đúng kích thước chuẩn (`800x500 px`) và vật thể thật trong ảnh; báo cáo nếu vừa lưu thêm sản phẩm vào `knowledge/media-catalog/product-images-index.json`.

## Bẫy

- Quét lại Media Library và gọi `javis_describe_image` xem lại sản phẩm cũ đã có trong `knowledge/media-catalog/` làm tốn thời gian và token.
- Lấy ảnh đã có sẵn bối cảnh rối rắm làm ảnh tham chiếu thay vì tìm **ảnh sản phẩm nền trắng**, khiến AI bị nhiễu nền khi ghép sang cảnh mới.
- Dùng ảnh từ Google/Shopee/Sóng Vàng khiến sai mẫu mã 2Pro.
- Tạo ảnh thiếu món đồ đã ghi trong Caption, trộn chéo thông số giữa 6 khuôn, dùng Khuôn 6 cho sản phẩm cồng kềnh không cầm tay được (xe đẩy, thùng rác lớn), tự bịa công dụng/nhãn/thông số/logo trên Khuôn 5 hoặc Khuôn 6, quên kiểm định `javis_describe_image`, hoặc **upload ảnh chưa đổi sang `8:5` (`800x500`) WebP `< 60 KB`**.

## Kiểm chứng

1. Đã tra cứu/cập nhật vào `knowledge/media-catalog/product-images-index.json` và lưu file gốc tại `attachments/product-refs/`.
2. Ảnh đầu ra đạt đúng chuẩn kích thước **`800x500 px` (`8:5`)**, `WebP`, **`< 60 KB`** trước khi upload lên Media.
3. `javis_describe_image` xác nhận ảnh khớp sản phẩm gốc 2Pro, khớp mô tả & caption 100%, không lỗi giải phẫu, bộ phận thừa hoặc nhãn/chữ/logo/thông số/công dụng tự bịa/watermark.
