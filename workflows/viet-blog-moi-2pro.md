---
type: workflow
name: Viết blog mới 2Pro
slug: viet-blog-moi-2pro
status: active
group: Marketing
description: 'Quy trình 6 bước chuyên sâu 2Pro: Chuyên gia SEO hoạch định Topic Cluster
  & chống ăn thịt từ khóa -> Nghiên cứu từ khóa & lập dàn ý chi tiết -> Biên tập bài
  viết AIO/GEO & kế hoạch 4 ảnh -> Chuyên gia Hình ảnh 2Pro (ưu tiên nhìn & tái sử
  dụng ảnh Media có sẵn, chỉ tạo mới khi cần chuẩn 8:5 WebP <60KB) -> Đăng nháp WordPress
  với Rank Math tối ưu -> Báo cáo tự động vào Google Sheet theo dõi tiến độ.'
steps:
- agent: agency-marketing-seo-specialist
  task: "Yêu cầu gốc: {{input}}\n(LƯU Ý QUAN TRỌNG: Đây là bài viết MỚI độc lập. Tuyệt\
    \ đối KHÔNG sửa bài cũ 22301. Nếu input không có chủ đề cụ thể hoặc để trống,\
    \ tự động chọn 01 chủ đề mới tiềm năng từ các ngành hàng chủ lực của 2Pro).\n\n\
    MỤC TIÊU: Hoàn thành nhanh Chiến lược Cụm Chủ Đề (Topic Cluster) & Rà soát Chống\
    \ Ăn Thịt Từ Khóa (Cannibalization) trong tối đa 1 lượt phân tích, cô đọng dưới\
    \ 500 từ để bàn giao sang Bước 2:\n\nCƠ CHẾ ƯU TIÊN KẾ HOẠCH NỘI DUNG (CONTENT\
    \ PIPELINE FAST-TRACK - TIẾT KIỆM 70% THỜI GIAN & TOKEN):\n- Đọc file Kế hoạch\
    \ nội dung đã khóa tại `D:\\Javis OS\\brains\\2Pro SEO\\work\\content-pipeline-2pro.md`\
    \ (hoặc GitHub `plans/content-pipeline-2pro.md`).\n- Nếu có đề tài mang trạng\
    \ thái `Pending` và người dùng không yêu cầu chủ đề riêng biệt:\n  + BẮT BUỘC kiểm tra nhanh kho WordPress live (`published`, `draft`, `pending`)\
    \ theo từ khóa và Search Intent trước khi chốt. Nếu `2pro.biz` đã có bài cùng\
    \ intent (kể cả khác từ khóa như \"Cách chọn...\" vs \"Kinh nghiệm mua...\"),\
    \ bỏ qua đề tài trùng để xét đề tài `Pending` kế tiếp hoặc đổi sang 5 trục intent\
    \ mới (Vệ sinh/bảo quản, Cấu tạo/nguyên lý, Nguyên nhân/sự cố, Vận hành phụ,\
    \ Thao tác sử dụng).\n  + Chỉ khi không trùng mới kế thừa\
    \ 100% Từ khóa chính, Dàn 7-8 từ khóa phụ, Tiêu đề H1 và Sản phẩm 2Pro đối chiếu\
    \ đã nghiên cứu sẵn.\n  + Xuất nhanh bản tóm lược để chuyển thẳng sang bước Biên\
    \ tập bài viết!\n\n1. RÀ SOÁT CHỐNG ĂN THỊT TỪ KHÓA:\n   - Xác định rõ Search\
    \ Intent của bài blog là Informational (Tư vấn, hướng dẫn, so sánh kỹ thuật, tiêu\
    \ chí lựa chọn).\n   - Khẳng định bài blog KHÔNG cướp từ khóa bán hàng ngắn của\
    \ các trang sản phẩm/danh mục 2Pro.\n\n2. KHUNG TOPIC CLUSTER & PILLAR LINK:\n\
    \   - Chọn 01 Pillar Page tương ứng trên 2pro.biz để bài blog trỏ về (ví dụ: Dụng\
    \ cụ vệ sinh, Hộp đựng xà phòng, Hộp đựng giấy, Thảm sàn, Giấy Sống Vàng, Hóa\
    \ chất công nghiệp, Bảo hộ lao động).\n   - Nêu 3-5 anchor text chiến lược tự\
    \ nhiên dẫn về danh mục/sản phẩm mục tiêu.\n\n3. ĐỊNH HƯỚNG ANSWER BOX:\n   -\
    \ Soạn 01 đoạn tóm tắt định nghĩa/giải pháp (40-60 từ) ngay đầu bài để kích hoạt\
    \ Google AI Overviews / Featured Snippets.\n   - Bàn giao ngay bản chiến lược\
    \ Topic Cluster ngắn gọn sang Bước 2 (Phân tích cơ hội SEO) để lên dàn ý chi tiết.\n"
- agent: phan-tich-co-hoi-seo-2pro
  task: "Yêu cầu gốc: {{input}}\nBản chiến lược Topic Cluster & Chống ăn thịt từ khóa\
    \ từ Chuyên gia SEO (Bước 1):\n{{prev}}\n\nMỤC TIÊU: Kế thừa chiến lược Topic\
    \ Cluster từ Bước 1, nghiên cứu từ khóa chi tiết & lập dàn ý SEO chuyên sâu cho\
    \ 01 bài blog mới trên 2pro.biz (hoặc cập nhật nếu có chỉ định rõ ID/URL).\n\n\
    1. QUY CHẾ NGHIÊN CỨU TỪ KHÓA TỰ ĐỘNG (ĐA NGUỒN DỮ LIỆU - JAVIS TỰ ĐỘNG KHAI THÁC):\n\
    \   - TỰ ĐỘNG TỔNG HỢP TOÀN DIỆN: Javis phối hợp đa nguồn dữ liệu để nghiên cứu\
    \ từ khóa và phân tích đối thủ cạnh tranh. Người dùng KHÔNG cần phải nhập thủ\
    \ công nếu chỉ đưa ra chủ đề hoặc để trống.\n   - NGUỒN 1 - SEMRUSH & KEYWORD\
    \ EXPLORER (DASHBOARD TOOL): Tự động quét và đọc các file CSV nghiên cứu từ khóa,\
    \ Keyword Gap, phân tích đối thủ (như Hanhtinhxanh, Lan Anh, Bich Ha...) trong\
    \ thư mục Downloads (`~/Downloads`). Đây là nguồn dữ liệu chuyên sâu hàng đầu\
    \ để tìm khoảng trống từ khóa (Content Gap), xu hướng đối thủ và Search Volume\
    \ chuẩn xác.\n   - NGUỒN 2 - GOOGLE SEARCH CONSOLE: Tự động truy vấn GSC của `sc-domain:2pro.biz`\
    \ để tìm các truy vấn thực tế có impression, CTR thấp hoặc vị trí 4-20 liên quan\
    \ đến chủ đề để khai thác kéo rank.\n   - NGUỒN 3 - GOOGLE SEARCH SUGGESTIONS\
    \ & SERP (VIỆT NAM): Tự động tìm kiếm các gợi ý thời gian thực từ Google Việt\
    \ Nam cho các biến thể long-tail (\"cách chọn...\", \"tiêu chuẩn chọn...\", \"\
    kinh nghiệm...\", \"loại nào tốt...\", \"so sánh...\") và **chuỗi câu hỏi hội\
    \ thoại nhiều bước theo hoàn cảnh sử dụng** (truy vấn AI Mode thường dài gấp ~3\
    \ lần truy vấn truyền thống).\n   - NGUỒN 4 - AIKTP\
    \ KEYWORD PLANNER & KHO TRI THỨC: Đối soát Search Volume, Keyword Difficulty và\
    \ chùm từ khóa LSI từ AIKTP / thư mục `knowledge/keywords`.\n   - TỰ ĐỘNG CHỐT\
    \ BỘ TỪ KHÓA CHUẨN:\n     + 01 Primary Keyword (slug <= 40 ký tự, intent Thông\
    \ tin / Hướng dẫn / Giải pháp B2B).\n     + 7-8 Secondary Keywords (từ khóa phụ\
    \ LSI) bao quát vật liệu, ứng dụng công trình và thông số kỹ thuật.\n   - TỰ ĐỘNG\
    \ BÀN GIAO: Chốt dàn ý H2/H3 chi tiết và chuyển thẳng sang Bước 3 (Biên tập nội\
    \ dung), không dừng lại ở Bước 2.\n\n2. CHỐNG ĂN THỊT TỪ KHÓA & TRÙNG INTENT (CANNIBALIZATION & INTENT SEPARATION):\n\
    \   - Kiểm tra cả bài `published`, `draft`, `pending` trên `2pro.biz`: hai từ khóa\
    \ khác nhau nhưng CÙNG Search Intent (\"Cách chọn...\" vs \"Kinh nghiệm chọn...\")\
    \ vẫn là trùng đề tài, tuyệt đối không tạo bài mới. Nếu đã có bài chọn mua,\
    \ mở rộng sang 5 trục intent mới (Vệ sinh/bảo quản, Cấu tạo/nguyên lý, Nguyên\
    \ nhân/sự cố, Vận hành phụ, Thao tác sử dụng) hoặc tầng TOFU theo công trình.\n\
    \   - Tuyệt đối KHÔNG đặt từ khóa chính trùng với từ khóa của bài sản phẩm đã\
    \ bán trên 2Pro.biz (ví dụ: bài sản phẩm đã giữ từ khóa \"giá treo dụng cụ vệ\
    \ sinh\" thì bài blog phải dùng long-tail \"cách chọn giá treo dụng cụ vệ sinh\"\
    ).\n   - Đảm bảo từ khóa chính có search intent thông tin của người dùng tìm hiểu\
    \ giải pháp.\n\n3. MẠNG LƯỚI TOPICAL MAP & LIÊN KẾT NỘI BỘ (INTERNAL LINKS):\n\
    \   - Quét kho bài viết đã xuất bản trên 2pro.biz, đề xuất 7-10 anchor text liên\
    \ quan mật thiết.\n   - Toàn bộ anchor text bắt buộc phải được in đậm (<a ...><strong>anchor\
    \ text</strong></a>).\n   - Phân bổ anchor text rải rác tự nhiên từ đầu đến cuối\
    \ bài, không dồn cục vào một khu vực.\n\n4. THIẾT KẾ DÀN Ý & BÀN GIAO:\n   - Đề\
    \ xuất slug ngắn chuẩn SEO (BẮT BUỘC slug <= 40 ký tự để khi ghép với URL chuyên\
    \ mục https://2pro.biz/.../ thì tổng URL <= 75 ký tự theo chuẩn Rank Math). Bắt\
    \ buộc slug phải chứa trọn vẹn từ khóa chính; độ dài từ khóa chính khi nghiên\
    \ cứu ở Bước 1 phải được tính toán trước để không vượt quá giới hạn này.\n   -\
    \ SEO Title (55-60 ký tự chuẩn XANH Rank Math, áp dụng cẩm nang [[cong-thuc-viet-tieu-de-va-hook-2pro]],\
    \ chứa từ khóa chính ngay đầu kết hợp **lợi ích kỹ thuật, đối tượng công trình,\
    \ hoặc số định lượng có căn cứ** để tối ưu CTR). BÀI BLOG: TUYỆT ĐỐI KHÔNG thêm\
    \ 2Pro, Lead hoặc tên thương hiệu thừa vào SEO Title. Thương hiệu chỉ xuất hiện\
    \ ở H2 cuối bài và khối liên hệ.\n   - Khóa đủ **3 trụ trước khi viết: Primary\
    \ Keyword - Search Intent - Entity** và xác định rõ vị trí bài trong cụm **Pillar\
    \ / Tier 1 / Tier 2**.\n   - Meta\
    \ Description (<920px render width, khoảng 120-135 ký tự, chứa từ khóa chính ở\
    \ đầu).\n   - ĐỊNH HƯỚNG PHẠM VI SẢN PHẨM (SINGLE vs MULTI-PRODUCT INTENT - QUAN\
    \ TRỌNG):\n     + Nếu từ khóa/tiêu đề mang tính tổng quan, cẩm nang lựa chọn danh\
    \ mục (\"Cách chọn...\", \"Tiêu chuẩn chọn...\", \"Kinh nghiệm...\", \"Nên dùng\
    \ loại nào...\"): Dàn ý BẮT BUỘC phải đối chiếu kho sản phẩm thực tế 2Pro (`2pro.biz`),\
    \ phân bổ thành các phân khúc ứng dụng và giới thiệu đa dạng các dòng/mẫu mã 2Pro\
    \ đang phân phối (ví dụ: dòng cơ học nút nhấn inox, dòng cần gạt trợ lực, dòng\
    \ bình đôi đa năng, dòng dung tích lớn). Bảng so sánh phải đối chiếu trực tiếp\
    \ giữa các dòng sản phẩm của 2Pro. TUYỆT ĐỐI CẤM thiên lệch toàn bộ bài viết vào\
    \ duy nhất một sản phẩm lẻ.\n     + Nếu từ khóa/tiêu đề tập trung vào 1 sản phẩm\
    \ cụ thể (\"Đánh giá hộp xà phòng cần gạt chữ T 450ml...\"): Lúc này dàn ý mới\
    \ đào sâu chuyên biệt vào một sản phẩm đó.\n   - Dàn ý H2/H3 ngữ nghĩa sạch sẽ,\
    \ KHÔNG đánh số thứ tự đầu tiêu đề (trừ khi là danh sách có liên quan đến list).\n\
    \   - BẮT BUỘC MỖI H2 CHÍNH PHẢI CÓ TỪ 2 ĐẾN 3 THẺ CON H3: Chia nhỏ các góc nhìn\
    \ kỹ thuật, tính năng, quy trình. Tuyệt đối không để H2 rỗng không có H3 khiến\
    \ nội dung bị dồn cục thành khối chữ đơn điệu.\n   - BẮT BUỘC CÓ H2 CHUYỂN TIẾP\
    \ TRƯỚC KHỐI LIÊN HỆ: Dàn ý bắt buộc phải có phần H2 tổng kết bài viết và dẫn\
    \ dắt tự nhiên về thông tin công ty (ví dụ: `<h2>Tổng kết kinh nghiệm và địa chỉ\
    \ cung ứng [tên sản phẩm] uy tín</h2>`), gồm 2 thẻ con H3: (1) `<h3>Đúc kết các\
    \ tiêu chí cốt lõi khi lựa chọn cho công trình</h3>` và (2) `<h3>Kho sỉ 2Pro –\
    \ Đối tác phân phối thiết bị vệ sinh dự án tin cậy</h3>`. Sau đó mới đặt Khối\
    \ liên hệ, và cuối cùng mới là H2 FAQ.\n   - Bàn giao trọn vẹn bộ từ khóa, dàn\
    \ ý H2/H3 chi tiết và danh sách internal links sang bước Biên tập.\n"
- agent: bien-tap-noi-dung-seo-2pro
  task: "Yêu cầu gốc: {{input}}\nKết quả nghiên cứu dàn ý & từ khóa từ bước 1:\n{{prev}}\n\
    \nMỤC TIÊU: Viết hoàn chỉnh nội dung bài viết chuyên sâu (CHUẨN 3.000 - 3.700\
    \ TỪ) chuẩn AIO/GEO/AEO, tích hợp mạng lưới Topical Map và chuẩn bị gói 4 hình\
    \ ảnh chuẩn 2Pro.\n\n1. CHUẨN AIO, GEO & ĐỘ DÀI LÝ TƯỞNG:\n   - ĐỘ DÀI BÀI VIẾT:\
    \ Bắt buộc nằm trong khoảng 3.000 đến 3.700 từ (không vượt quá 3.700 từ).\n  \
    \ - Mở bài Sapo trực diện: Đi thẳng vào giải pháp kỹ thuật và điểm đau vận hành\
    \ theo cẩm nang [[cong-thuc-viet-tieu-de-va-hook-2pro]], định danh rõ thực thể\
    \ ngay câu đầu tiên. Cấu trúc 3 câu vàng: Câu 1 nêu giải pháp + từ khóa chính\
    \ in đậm; Câu 2 nêu rủi ro khi chọn sai; Câu 3 định vị 2Pro là tổng kho vật tư\
    \ vệ sinh công nghiệp.\n   - CẤM TUYỆT ĐỐI câu hỏi tu từ dẫn dắt gián tiếp (\"\
    Bạn đang phân vân...\", \"Bạn có biết...\", \"Trong thời đại ngày nay...\").\n\
    \   - CẤM cụm từ sáo rỗng (\"Tóm lại\", \"Như đã đề cập ở trên\").\n   - CẤM TUYỆT\
    \ ĐỐI dùng: \"100%\", \"tuyệt đối\", \"chắc chắn\" trong nội dung thân bài mô\
    \ tả tính năng sản phẩm. Thay bằng: \"hiệu quả cao\", \"bảo vệ tối đa\", \"giảm\
    \ thiểu rủi ro\", \"ngăn chặn hiệu quả\". (Không áp dụng cho template HTML khối\
    \ liên hệ cố định).\n   - ĐỘ DÀI VÀ CẤU TRÚC ĐOẠN VĂN CHUẨN RANK MATH: Tuyệt đối\
    \ KHÔNG viết theo kiểu \"1 câu 1 dòng\" rời rạc, cộc lốc khiến bài viết giống\
    \ danh sách thiếu tự nhiên. Mỗi đoạn văn <p> phải gồm từ 2 đến 4 câu liên kết\
    \ mạch lạc, mở rộng và phát triển ý hoàn chỉnh. Độ dài lý tưởng của mỗi đoạn văn\
    \ <p> là từ 60 đến 90 từ. GIỚI HẠN TỐI ĐA: Tuyệt đối KHÔNG để đoạn văn nào vượt\
    \ quá 100-110 từ (vì Rank Math coi đoạn trên 120 từ là dài và sẽ báo lỗi đỏ).\n\
    \   - Không tự bịa số liệu thống kê ảo giác; sử dụng thông số kỹ thuật thực tế,\
    \ case thực tế triển khai của sản phẩm 2Pro và **nêu rõ điều kiện áp dụng** (khi\
    \ nào nên dùng / không nên dùng từng dòng sản phẩm cho từng loại công trình) để\
    \ đáp ứng truy vấn hội thoại nhiều bước trong AI Search, tránh nội dung chung\
    \ chung.\n   - Tối ưu đa phương thức: ảnh từng bộ phận/thao tác đúng ngữ cảnh (`alt`\
    \ mô tả chính xác nội dung nhìn thấy) và nhúng video thực tế 2Pro (nếu có) giúp\
    \ minh họa điều văn bản khó diễn tả.\n   - Thuần Việt 100%: Loại bỏ tiếng Anh chêm vào khi đã\
    \ có thuật ngữ tiếng Việt chuẩn xác.\n   - Tiêu đề H2/H3: KHÔNG đánh số thứ tự\
    \ (1, 1.1, 2...) trừ khi tiêu đề liên quan trực tiếp đến list.\n   - CẤU TRÚC\
    \ PHÂN TẦNG H2/H3 & ĐA DẠNG HÓA HÌNH THỨC TRÌNH BÀY (CHỐNG BỨC TƯỜNG CHỮ - WALL\
    \ OF TEXT):\n     + BẮT BUỘC mỗi H2 chính phải phân nhánh thành 2 đến 3 thẻ con\
    \ H3 chuyên sâu để bóc tách từng khía cạnh kỹ thuật cụ thể.\n     + TUYỆT ĐỐI\
    \ CẤM tình trạng 1 H2 chỉ gồm 7-8 đoạn văn <p> liên tiếp không có tiêu đề phụ\
    \ H3 hoặc các yếu tố trực quan ngắt nhịp.\n     + ĐA DẠNG HÓA CÁC HÌNH THỨC NỘI\
    \ DUNG DƯỚI MỖI H2/H3:\n       * Đoạn văn tự nhiên mạch lạc (từ 60-90 từ mỗi thẻ\
    \ <p>, tuyệt đối không vượt quá 110 từ).\n       * Danh sách gạch đầu dòng tính\
    \ năng/ưu thế (<ul><li>).\n       * Quy trình hướng dẫn thao tác từng bước có\
    \ thứ tự (<ol><li>).\n       * Hộp checklist kiểm tra thực tế (hộp callout bo\
    \ góc viền màu với các mục đánh dấu ☑).\n       * Bảng số liệu so sánh đối chiếu\
    \ kỹ thuật (<table>) chuẩn responsive.\n       * Khung tóm tắt khuyến nghị lựa\
    \ chọn theo từng loại hình công trình.\n     + NHỊP ĐIỆU THỊ GIÁC (VISUAL RHYTHM):\
    \ Cứ sau 1-2 đoạn văn ngắn là luân chuyển sang danh sách gạch đầu dòng, checklist,\
    \ bảng biểu hoặc ảnh minh họa. Giúp độc giả B2B và AI Overviews dễ dàng đọc quét\
    \ (scan) thông tin trong vài giây.\n   - Quy tắc In đậm (De-bolding): CHỈ in đậm\
    \ từ khóa chính 1 LẦN DUY NHẤT ở câu đầu tiên của Sapo (<strong>...</strong>).\
    \ Tất cả các lần xuất hiện khác của từ khóa trong thân bài để chữ thường không\
    \ in đậm.\n   - Anchor text liên kết nội bộ: Toàn bộ 7-10 anchor text phải được\
    \ in đậm (<a ...><strong>anchor text</strong></a>) và rải đều khắp bài.\n   -\
    \ MẬT ĐỘ TỪ KHÓA CHUẨN RANK MATH GREEN ZONE (BẮT BUỘC >= 1.05% - 1.25%): BẮT BUỘC\
    \ mật độ từ khóa tính trên tổng số từ thực tế phải đạt từ 1.05% đến 1.25% (Rank\
    \ Math báo lỗi vàng nếu dưới 1.00%). CÔNG THỨC: Số lần xuất hiện = (Tổng số từ\
    \ bài viết * 1.10%) / 100. Với bài ~3.200 từ: 36-40 lần; bài ~3.700 từ: 41-44\
    \ lần; bài dài ~4.000-4.300 từ: BẮT BUỘC xuất hiện 46-50 lần (tuyệt đối không\
    \ để hụt mức 0.98% / 42 lần khiến Rank Math báo vàng). Rải đều từ khóa vào tiêu\
    \ đề H2/H3, bullet points và đoạn văn tự nhiên.\n\n2. QUY TRÌNH HÌNH ẢNH THỰC\
    \ TẾ & BẢO TOÀN SẢN PHẨM (1 BÌA + 3 THÂN BÀI) - BÁM SÁT [[tieu-chuan-hinh-anh-da-dang-thuc-te-2pro]]:\n\
    \   - TẤT CẢ 4 ẢNH ĐỀU CÓ: Tỉ lệ chuẩn 8:5 (800x500 px), định dạng WebP, dung\
    \ lượng nhẹ DƯỚI 60KB (<60KB).\n   - PHƯƠNG PHÁP TẠO ẢNH BỐI CẢNH (IMAGE-TO-IMAGE\
    \ / MULTIMODAL PROMPTING):\n     + NGUỒN ẢNH THAM CHIẾU DUY NHẤT (BẮT BUỘC 100%\
    \ LẤY TỪ KHO SẢN PHẨM 2PRO): Tuyệt đối KHÔNG tìm kiếm hoặc tải ảnh tham chiếu\
    \ từ Google, Shopee, Lazada hay bất kỳ nguồn bên ngoài nào. Việc lấy ảnh bên ngoài\
    \ sẽ khiến AI sinh ra sản phẩm sai lệch mẫu mã và màu sắc dị biệt (như màu tím,\
    \ hồng) mà 2Pro không bán.\n     + CƠ CHẾ TRÍCH XUẤT ẢNH GỐC: Agent BẮT BUỘC gọi\
    \ aafm-get-post theo Product ID đối chiếu trong kế hoạch bài viết (ví dụ Product\
    \ 24039, 11118, 25228...) để trích xuất trực tiếp URL ảnh sản phẩm thật (featured_image.url\
    \ từ thư viện WordPress 2Pro) đưa vào tham số images của javis_generate_image\
    \ (Image-to-Image).\n     + Tuyệt đối KHÔNG cắt ghép 2D thủ công từ ảnh nền trắng\
    \ dán lên background (trông sẽ bị giả, lộ viền, sai đổ bóng và sai góc tụ phối\
    \ cảnh). AI nhìn thấy sản phẩm thật của 2Pro sẽ tự động tái tạo ánh sáng, vật\
    \ liệu inox/nhôm, đầu kẹp xanh ngọc/công nghiệp và bóng đổ sàn 3D tự nhiên.\n\
    \       * CẤM lặp lại cùng 1 tư thế sản phẩm dựng đứng thẳng đơ giữa sàn qua các\
    \ ảnh.\n       * LUÂN PHIÊN CÁC TRẠNG THÁI & GÓC MÁY:\n         Mẫu 1 (Thao tác\
    \ thực tế / Action Shot): \"tạo ảnh chụp chân thực, thực tế tại Việt Nam, kích\
    \ thước 8:5. Nhân viên vệ sinh Việt Nam mặc đồng phục tạp vụ lịch sự gọn gàng,\
    \ đeo găng tay cao su, đang đẩy [tên sản phẩm] lau sàn trên nền gạch men/sàn epoxy\
    \ sạch bóng của [nhà máy / bệnh viện / văn phòng]. Góc máy nghiêng tự nhiên, không\
    \ gian sạch sẽ, chuẩn 5S.\"\n         Mẫu 2 (Trạm dụng cụ / Xe đẩy 5S): \"tạo\
    \ ảnh chụp thực tế góc trạm dụng cụ vệ sinh chuẩn 5S tại Việt Nam, kích thước\
    \ 8:5. Dụng cụ [tên sản phẩm] được xếp đặt ngay ngắn trên xe đẩy vệ sinh 3 tầng\
    \ (hoặc treo trên giá kim loại 5S gắn tường theo mã màu). Bối cảnh kho đệm sạch\
    \ sẽ, ánh sáng rõ ràng, không gian thoáng đãng.\"\n         Mẫu 3 (Ảnh đồ họa\
    \ minh họa / Infographic): \"tạo ảnh đồ họa infographic chuyên nghiệp, kích thước\
    \ 8:5, phong cách vector hiện đại nền trắng sáng. Minh họa sơ đồ phân vùng mã\
    \ màu dụng cụ vệ sinh 4 khu vực (hoặc sơ đồ thông số kỹ thuật chi tiết). Chú thích\
    \ chữ tiếng Việt rõ nét, bố cục cân đối.\"\n   - CHỐNG DỊ TẬT SẢN PHẨM, GIẢI PHẪU\
    \ CON NGƯỜI & CHỮ RÁC AI (ANTI-MUTATION & ANATOMY GUARDRAILS):\n      + DỊ TẬT\
    \ GIẢI PHẪU CON NGƯỜI (LỖI ĐỎ BẮT BUỘC REJECT):\n        * Bàn chân & Giày: Mỗi\
    \ người CHỈ CÓ ĐÚNG 02 CHÂN và 02 CHIẾC GIÀY. TUYỆT ĐỐI CẤM hiện tượng 3 chân,\
    \ 3 chiếc giày, hoặc chân mọc thừa từ sau gót gác lên bánh xe đẩy / kệ hàng.\n\
    \        * Bàn tay: Đủ 5 ngón, không dính ngón, không thừa ngón. Ưu tiên đeo găng\
    \ tay lao động gọn gàng.\n        * Nguyên tắc Đơn hành động: Mỗi người chỉ làm\
    \ 1 hành động tự nhiên (hoặc đẩy xe, hoặc quỳ kiểm tra khóa bánh, hoặc kéo khay).\
    \ TUYỆT ĐỐI CẤM giao 2 hành động đối nghịch cùng lúc (vừa cúi thao tác tay bên\
    \ này vừa với chân ra sau đạp phanh bên kia), vì AI Diffusion sẽ phân rã thành\
    \ 2 nhánh render sinh ra 3 chân.\n        * Ưu tiên Ảnh Tĩnh Sản Phẩm (Still Life)\
    \ hoặc Cận cảnh thao tác (Close-up hands) khi bối cảnh có nhiều kết cấu kim loại/bánh\
    \ xe phức tạp.\n      + DỊ TẬT DỤNG CỤ: TUYỆT ĐỐI CẤM sản phẩm biến dạng / lộ\
    \ AI rõ rệt: Cây gạt nước \"2 đầu\" (trên đỉnh chuôi cầm lại mọc thêm lưỡi gạt\
    \ cao su trong khi đáy dưới đã có bàn gạt sàn); chổi mọc thêm đầu lau; cán xuyên\
    \ qua nhau; khớp nối méo mó.\n      + CHỮ RÁC AI: TUYỆT ĐỐI CẤM chữ rác AI (ký\
    \ tự vô nghĩa, chữ tượng hình, chữ tiếng Nga/Cyrillic như \"СПЕЦМОПОВ\") trên\
    \ biển hiệu, nhãn tường hay thùng đồ. Biển hiệu chỉ dùng tiếng Việt chuẩn hoặc\
    \ để bảng trơn phẳng không chữ.\n      + Khi sinh ảnh trạm dụng cụ: Ưu tiên bố\
    \ cục thoáng trên xe đẩy dọn vệ sinh 3 tầng (Janitor trolley) chuẩn để AI phân\
    \ tách từng món độc lập.\n    - CAPTION ẢNH THÂN BÀI: BỔ SUNG GIÁ TRỊ CHO NỘI\
    \ DUNG, KHÔNG KỂ LẠI ẢNH:\n     + Mỗi caption gắn với luận điểm H2/H3 và đoạn\
    \ văn kề ảnh. Viết 1-2 câu ngắn nêu tiêu chí chọn mua, lưu ý sử dụng, cách kiểm\
    \ tra hoặc kết luận kỹ thuật giúp người đọc quyết định; không lặp nguyên văn đoạn\
    \ văn.\n     + Dùng chi tiết nhìn thấy làm điểm tựa khi phù hợp, nhưng không liệt\
    \ kê người, vật, màu sắc, tư thế hay bối cảnh chỉ để tả ảnh. Không gán tính năng,\
    \ vật liệu, thông số hoặc hiệu quả chưa được nguồn sản phẩm 2Pro hay nội dung\
    \ đã kiểm chứng xác nhận. Không nói ảnh chứng minh điều ảnh không thể hiện.\n\
    \     + Ví dụ cho bài găng tay chống hóa chất: thay “Người lao động đeo găng tay\
    \ màu xanh trong nhà xưởng” bằng “Khi chọn găng chống hóa chất, đối chiếu vật\
    \ liệu găng với hóa chất sử dụng và thời gian tiếp xúc trong bảng khuyến nghị\
    \ của nhà sản xuất.” Chỉ dùng khi phù hợp chủ đề và có căn cứ.\n     + Trước khi\
    \ chèn, dùng javis_describe_image xác minh ảnh đúng sản phẩm và không mâu thuẫn\
    \ với caption. Viết caption theo ngữ cảnh bài sau khi xem ảnh. Nếu không có thông\
    \ tin hữu ích được kiểm chứng, bỏ caption thay vì điền câu mô tả cho đủ. ALT mô\
    \ tả ngắn gọn nội dung nhìn thấy để hỗ trợ khả năng truy cập; caption dành cho\
     \ giá trị biên tập. ALT của ít nhất 01 ảnh thân bài phải chứa nguyên vẹn Focus Keyword.\n     + Sau khi chèn ảnh, quét lại toàn bộ `content_html` và ghi `focus_keyword_in_image_alt=true`; nếu thiếu thì sửa alt trước khi bàn giao, không chuyển gói sang bước hình ảnh.\n   - DANH MỤC BỘ 4 ẢNH CỦA BÀI VIẾT:\n     + 01 Ảnh bìa (Cover\
    \ Banner): BẮT BUỘC tạo mới theo chuẩn tỉ lệ 8:5 (800x500 px), bố cục split-screen\
    \ (Trái 42-46%: flat graphic editorial panel phẳng, tuyệt đối không dùng khung\
    \ kính mờ, căn lề an toàn >=45px; Phải 54-58%: ảnh chụp thực tế 50mm f/1.8 góc\
    \ ngang tầm mắt hoặc hơi chếch, tránh góc từ trên xuống). XOAY VÒNG 4 kiểu\
    \ hình học (A: cắt chéo; B: sóng cong hữu cơ; C: dải ruy-băng xếp tầng chuyển\
    \ mềm; D: chia đứng sạch + thanh nhấn cạnh trái & đường kẻ mảnh), kèm 2-3\
    \ icon nét mảnh (line-art stroke). MÀU SẮC BẮT BUỘC trích xuất từ ảnh sản\
    \ phẩm thực tế - KHÔNG dùng màu navy/slate tối cố định lặp lại cho mọi bài\
    \ (inox → xám than/xanh rêu+vàng hổ phách+đỏ; nhựa ABS → xanh slate+trắng\
    \ sứ; hóa chất/chai → màu nhãn chai; gỗ/thảm → nâu đất+xanh rêu+kem). CHỮ\
    \ trên ảnh chia 3 tầng rõ ràng: Tầng 1 hook IN HOA + Tầng 2 từ khóa IN HOA\
    \ màu nhấn + Tầng 3 ngữ cảnh chữ thường đặt trong dải ruy-băng/pill tương\
    \ phản. BẮT BUỘC tuân thủ skill [[blog-cover-image]] và cẩm nang\
    \ [[cong-thuc-tao-anh-bia-blog-gemini-style]], dùng javis_generate_image\
    \ sinh ảnh bìa chuẩn 8:5 (800x500 px) WebP <60KB: sản phẩm bên phải giữ\
    \ chuẩn tỷ lệ thực 1:1 so với người/đồ vật xung quanh, tuyệt đối không bóp\
    \ méo hay co kéo sản phẩm.\n     + 01 Ảnh sơ đồ kỹ thuật gốc hoặc ảnh đồ họa minh\
    \ họa Infographic: Bảo toàn thông số, kích thước hoặc sơ đồ phân vùng mã màu rõ\
    \ nét.\n     + 02 Ảnh bối cảnh thực tế đa dạng: 01 ảnh nhân viên đang thao tác\
    \ thực tế (Action Shot) và 01 ảnh bố trí trạm dụng cụ / xe đẩy chuẩn 5S (Storage\
    \ Shot). Tuyệt đối không để 2 ảnh cùng đứng thẳng đơ một tư thế.\n   - NGUYÊN\
    \ TẮC CHỌN ẢNH THÂN BÀI & BỘ LỌC THỊ GIÁC (VISION VALIDATION):\n     + CƠ CHẾ\
    \ XEM ẢNH THẬT BẰNG VISION (javis_describe_image): Khi chọn ảnh từ Media Library\
    \ hoặc sau khi sinh ảnh mới, Javis KHÔNG ĐƯỢC chỉ nhìn vào tên file hay alt text.\
    \ BẮT BUỘC dùng công cụ javis_describe_image để kiểm tra trực quan sản phẩm trong\
    \ ảnh:\n       * Chất liệu thực tế: Nếu mục viết về nhựa ABS thì ảnh PHẢI là vỏ\
    \ nhựa ABS; nếu mục viết về inox 304 thì ảnh PHẢI là kim loại inox. Tuyệt đối\
    \ không cắm râu ông nọ cắm cằm bà kia.\n       * Kiểm định giải phẫu người (Human\
    \ Anatomy Check): Nếu ảnh có người, kiểm tra kỹ đếm đủ 2 chân, 2 tay, không có\
    \ chân/giày thứ 3 mọc thừa từ sau gót hay bánh xe. Nếu phát hiện dị tật giải phẫu,\
    \ BẮT BUỘC REJECT và sinh lại ảnh.\n       * Nhận diện thương hiệu: Kiểm tra xem\
    \ ảnh có gắn logo, nhãn mác hoặc bối cảnh của bên khác (như Sóng Vàng hay các\
    \ shop sàn TMĐT) hay không. TUYỆT ĐỐI CẤM nhắc hoặc dùng ảnh của Sóng Vàng / đơn\
    \ vị khác trong bài blog 2Pro.\n       * Kiểm tra chữ đồ họa: Đảm bảo ảnh KHÔNG\
    \ có text đồ họa to (không phải ảnh bìa của bài viết khác).\n     + NGUYÊN TẮC\
    \ THƯƠNG HIỆU ĐỘC QUYỀN 2PRO: Bài viết thuộc blog 2pro.biz, nghiêm cấm quảng bá\
    \ hoặc gắn tên thương hiệu bên ngoài như Sóng Vàng. Định vị duy nhất là Tổng kho\
    \ vật tư vệ sinh 2Pro (CÔNG TY TNHH ĐẦU TƯ LEAD).\n   - PHÂN BỔ VỊ TRÍ ĐẶT ẢNH\
    \ CHUẨN UX (CHỐNG DỒN CỤC ẢNH):\n     + Chia đều theo nhịp thị giác ~1.000 từ\
    \ / 1 ảnh:\n       * Ảnh 1: Đặt ở Phần 1 (sau phần phân tích nguyên lý chống ẩm\
    \ mốc & kiểm soát nhiễm khuẩn).\n       * Ảnh 2: Đặt ở Phần 2 (sau phần phân tích\
    \ cơ chế ngàm kẹp con lăn cao su).\n       * Ảnh 3: Đặt ở Phần 3 (ngay trước Bảng\
    \ đối chiếu so sánh thông số kỹ thuật).\n   - Cách chèn ảnh thân bài trong HTML:\
    \ BẮT BUỘC dùng shortcode caption chuẩn của WordPress:\n     [caption id=\"attachment_ID\"\
    \ align=\"aligncenter\" width=\"800\"]<img style=\"max-width: 100%; height: auto;\
    \ border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.08);\" src=\"URL\" alt=\"\
    ALT\" width=\"800\" height=\"500\" /> Caption nêu tiêu chí, lưu ý hoặc kết luận\
    \ hữu ích gắn với đoạn viết[/caption]\n\n3. CẤU TRÚC H2 CHUYỂN TIẾP TỰ NHIÊN &\
    \ KHỐI LIÊN HỆ CHUẨN (CHỐNG ĐỘT NGỘT):\n   - TUYỆT ĐỐI CẤM thả khối liên hệ đột\
    \ ngột ngay sau mục hướng dẫn kỹ thuật hoặc bảo dưỡng.\n   - BẮT BUỘC PHẢI CÓ\
    \ 1 PHẦN H2 RIÊNG LÀM CẦU NỐI: `<h2>Tổng kết kinh nghiệm và địa chỉ cung ứng [tên\
    \ sản phẩm] uy tín</h2>` (hoặc tiêu đề tương đương theo chủ đề bài viết).\n  \
    \ - NỘI DUNG CỦA H2 CHUYỂN TIẾP NÀY GỒM:\n     + 01 đoạn dẫn tóm tắt giá trị vận\
    \ hành và giải pháp cho công trình.\n     + Thẻ con `<h3>Đúc kết các tiêu chí\
    \ cốt lõi khi lựa chọn cho công trình</h3>`: Chứa danh sách bullet points (<ul><li>)\
    \ tóm tắt nhanh 4-5 tiêu chuẩn then chốt đã phân tích trong bài.\n     + Thẻ con\
    \ `<h3>Kho sỉ 2Pro – Đối tác phân phối thiết bị vệ sinh dự án tin cậy</h3>`: Đoạn\
    \ văn chuyển tiếp tự nhiên giới thiệu vị thế Tổng kho vật tư vệ sinh 2Pro (CÔNG\
    \ TY TNHH ĐẦU TƯ LEAD) – nhà phân phối trực tiếp số lượng lớn cho các dự án khách\
    \ sạn, tòa nhà, bệnh viện trên toàn quốc với giá sỉ tận gốc, đầy đủ linh kiện\
    \ thay thế và hóa đơn VAT.\n   - NGAY DƯỚI PHẦN DẪN DẮT TRÊN MỚI LÀ KHỐI LIÊN\
    \ HỆ CHUẨN (BẮT BUỘC COPY NGUYÊN VĂN 100% ĐOẠN HTML DƯỚI ĐÂY, CẤM TỰ Ý RÚT GỌN\
    \ LÀM MẤT 2 NÚT BẤM GỌI/ZALO VÀ BADGE):\n     ```html\n     <div style=\"background:\
    \ #ffffff; border: 2px solid #22c55e; border-radius: 12px; padding: 24px; margin:\
    \ 32px 0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,\
    \ Helvetica, Arial, sans-serif; box-shadow: 0 4px 12px rgba(34, 197, 94, 0.08);\"\
    >\n       <!-- Header Card -->\n       <div style=\"display: flex; justify-content:\
    \ space-between; align-items: center; border-bottom: 1px solid #dcfce7; padding-bottom:\
    \ 12px; margin-bottom: 14px;\">\n         <span style=\"font-size: 16px; font-weight:\
    \ 800; color: #15803d; text-transform: uppercase;\">CÔNG TY TNHH ĐẦU TƯ LEAD</span>\n\
    \         <span style=\"background: #dcfce7; color: #166534; font-size: 12px;\
    \ font-weight: 700; padding: 4px 12px; border-radius: 20px;\">Kho sỉ 2Pro</span>\n\
    \       </div>\n     \n       <!-- Thông tin pháp nhân -->\n       <p style=\"\
    margin: 0 0 8px 0; font-size: 14.5px; color: #4b5563;\"><strong>Văn phòng điều\
    \ hành:</strong> Số 10/2 Phan Trọng Tuệ, xã Đại Thanh, TP. Hà Nội</p>\n      \
    \ <p style=\"margin: 0 0 16px 0; font-size: 14.5px; color: #4b5563;\">\n     \
    \    <strong>Kênh thông tin:</strong> <a href=\"https://2pro.biz/\" target=\"\
    _blank\" rel=\"noopener\" style=\"color: #16a34a; font-weight: 600; text-decoration:\
    \ none;\">2pro.biz</a> \n         <span style=\"color: #cbd5e1; margin: 0 6px;\"\
    >-</span> \n         <strong>Fanpage:</strong> <a href=\"https://www.facebook.com/thietbivadungcuvesinh2pro/\"\
    \ target=\"_blank\" rel=\"noopener\" style=\"color: #16a34a; font-weight: 600;\
    \ text-decoration: none;\">2Pro</a>\n       </p>\n     \n       <!-- Khung nổi\
    \ bật Số điện thoại & 2 Nút bấm dài -->\n       <div style=\"background-color:\
    \ #f0fdf4; border-radius: 10px; padding: 16px 20px; display: flex; flex-wrap:\
    \ wrap; align-items: center; justify-content: space-between; gap: 16px;\">\n \
    \        <div>\n           <span style=\"display: block; font-size: 12px; color:\
    \ #6b7280; font-weight: 700; text-transform: uppercase; letter-spacing: 0.3px;\"\
    >Tư vấn kỹ thuật & Chiết khấu dự án:</span>\n           <span style=\"font-size:\
    \ 22px; font-weight: 800; color: #15803d; line-height: 1.3;\">0974.947.391</span>\n\
    \         </div>\n         \n         <div style=\"display: flex; flex-wrap: wrap;\
    \ gap: 12px;\">\n           <!-- Nút Gọi Trực Tiếp (Kéo dài) -->\n           <a\
    \ href=\"tel:0974947391\" style=\"display: inline-flex; align-items: center; justify-content:\
    \ center; min-width: 140px; background-color: #15803d; color: #ffffff; padding:\
    \ 12px 24px; border-radius: 8px; text-decoration: none; font-weight: 700; font-size:\
    \ 15px; box-shadow: 0 2px 4px rgba(21, 128, 61, 0.2);\">\n             \U0001F4DE\
    \ Gọi trực tiếp\n           </a>\n           <!-- Nút Nhắn Zalo (Kéo dài) -->\n\
    \           <a href=\"https://zalo.me/0974947391\" target=\"_blank\" rel=\"noopener\"\
    \ style=\"display: inline-flex; align-items: center; justify-content: center;\
    \ min-width: 140px; background-color: #0068ff; color: #ffffff; padding: 12px 24px;\
    \ border-radius: 8px; text-decoration: none; font-weight: 700; font-size: 15px;\
    \ box-shadow: 0 2px 4px rgba(0, 104, 255, 0.2);\">\n             \U0001F4AC Nhắn\
    \ Zalo\n           </a>\n         </div>\n       </div>\n     </div>\n     ```\n\
    \   - Cấu trúc FAQ ở cuối bài: 3-4 câu hỏi thực tế của khách hàng. Câu đầu tiên\
    \ của mỗi phần trả lời bắt buộc đi thẳng vào đáp án với độ dài 40-60 từ.\n\n4.\
    \ BÀN GIAO:\n   - Nội dung HTML hoàn chỉnh (không chứa thẻ <h1>).\n   - Bàn giao\
    \ trọn vẹn: Tiêu đề H1, SEO Title, Meta Description, Slug, Danh mục (\"Review\
    \ sản phẩm\" ID 17), Chuỗi Focus Keyword, và kế hoạch 4 ảnh (`image_plan`: 01\
    \ ảnh bìa + 03 ảnh thân bài kèm ngữ cảnh H2/H3, sản phẩm đối chiếu và gợi ý caption)\
    \ để bàn giao sang Bước 4 (`chuyen-gia-hinh-anh-2pro`) xử lý hình ảnh.\n"
- agent: chuyen-gia-hinh-anh-2pro
  task: "Yêu cầu gốc: {{input}}\nGói bài viết hoàn chỉnh & kế hoạch 4 ảnh từ Bước\
    \ 3 (Biên tập nội dung SEO):\n{{prev}}\n\nMỤC TIÊU: Hoàn thiện bộ 4 ảnh cho bài\
    \ blog (01 Ảnh bìa Featured + 03 Ảnh thân bài) và chèn sẵn shortcode `[caption]`\
    \ vào HTML để bàn giao sang Bước 5 (Xuất bản WordPress).\n\n1. QUY TẮC CỐT LÕI:\
    \ MEDIA-FIRST & BẮT BUỘC NHÌN ẢNH TRỰC TIẾP (VISION CHECK):\n   - **ƯU TIÊN TÁI\
    \ SỬ DỤNG ẢNH ĐÃ CÓ TRÊN MEDIA LIBRARY:** Trước khi nghĩ tới tạo ảnh mới, gọi\
    \ `wordpress-2pro-bai-nhap__aafm-get-media` tìm các ảnh đã tải lên từ trước liên\
    \ quan đến sản phẩm/chủ đề đang viết.\n   - **DÙNG CÔNG CỤ ĐỂ NHÌN ẢNH (`javis_describe_image`),\
    \ TUYỆT ĐỐI KHÔNG CHỈ DỰA VÀO TÊN FILE HAY MÔ TẢ:**\n     + Với mỗi ảnh ứng viên\
    \ tìm được trên Media Library, BẮT BUỘC gọi `javis_describe_image` để nhìn trực\
    \ tiếp bên trong ảnh: kiểm tra đúng sản phẩm/chất liệu (nhựa ABS, inox, cao su...),\
    \ đúng ngữ cảnh đoạn viết đang nói, không dính watermark/logo bên thứ ba (Sóng\
    \ Vàng, shop TMĐT...), không có chữ tiêu đề to đè lên ảnh (tránh lấy ảnh bìa bài\
    \ khác làm ảnh thân bài) và không lỗi giải phẫu.\n     + Nếu ảnh trên Media Library\
    \ thực sự phù hợp với nội dung đoạn văn -> **TÁI SỬ DỤNG NGAY** (giữ nguyên `attachment_id`\
    \ & URL; đảm bảo đạt chuẩn hiển thị `8:5`).\n   - **CHỈ TẠO ẢNH MỚI KHI THẬT SỰ\
    \ KHÔNG TÌM ĐƯỢC ẢNH PHÙ HỢP TRÊN MEDIA:** Khi tìm khắp Media Library mà không\
    \ có ảnh nào khớp bối cảnh/sản phẩm (hoặc cần 01 Ảnh bìa Cover Banner riêng cho\
    \ chủ đề mới), mới tiến hành tạo ảnh:\n     + Tra cứu ảnh sản phẩm nền trắng 2Pro\
    \ qua `skills/2pro-tao-anh-chuyen-nghiep/scripts/catalog_lookup.py` (ưu tiên Cache\
    \ Hit).\n     + Chọn đúng **1 trong 6 Khuôn (`1, 2A-2C, 3, 4, 5, 6`)** theo `[[tieu-chuan-hinh-anh-da-dang-thuc-te-2pro]]`\
    \ và gọi `javis_generate_image` với `aspect_ratio=\"landscape\"`.\n     + Kiểm\
    \ định lại ảnh vừa tạo bằng `javis_describe_image` (khớp sản phẩm gốc 2Pro, khớp\
    \ nội dung/caption, đúng giải phẫu, không chữ rác/logo lạ).\n\n2. CHUẨN ĐẦU RA\
    \ BẮT BUỘC TRƯỚC KHI UPLOAD LÊN MEDIA:\n   - Toàn bộ ảnh tạo mới BẮT BUỘC xử lý\
    \ qua ImageMagick về đúng kích thước **`800x500 px` (tỷ lệ `8:5`)**, định dạng\
    \ **`WebP`** và dung lượng **`< 60 KB`** thì mới được upload qua `wordpress-2pro-bai-nhap__aafm-upload-media`.\n\
    \   - Viết lại `alt` (mô tả ngắn gọn nội dung thật trong ảnh; **BẮT BUỘC ít nhất 01 ảnh\
    \ trong thân bài, ưu tiên Ảnh 1, phải có `alt` chứa NGUYÊN VĂN Từ khóa chính** để\
    \ đạt chuẩn Rank Math) và `caption` (1-2\
    \ câu nêu tiêu chí/lưu ý kỹ thuật gắn với đoạn viết và đúng vật thể thực sự nhìn\
    \ thấy trong ảnh). Chèn đủ 03 shortcode `[caption id=\"attachment_ID\" align=\"\
    aligncenter\" width=\"800\"]...[/caption]` vào đúng 3 vị trí trong `content_html`\
    \ (~1.000 từ/ảnh).\n\n3. BÀN GIAO SANG BƯỚC 5 (XUẤT BẢN WORDPRESS):\n   - Trả\
    \ nguyên vẹn toàn bộ gói dữ liệu từ Bước 3 (Tiêu đề H1, SEO Title, Meta Description,\
    \ Slug, Danh mục, Focus Keyword) + `content_html` đã chèn đủ ảnh + `featured_media`\
    \ (ID & URL ảnh bìa `800x500` WebP `< 60 KB`) + `media_search_log` (ghi rõ ảnh\
    \ nào tái sử dụng từ Media ID nào, ảnh nào tạo mới và kết quả `javis_describe_image`).\n"
- agent: xuat-ban-wordpress-2pro
  task: "Yêu cầu gốc: {{input}}\nNội dung hoàn chỉnh từ bước biên tập:\n{{prev}}\n\
    \nMỤC TIÊU: Đăng hoặc cập nhật bản nháp (DRAFT) lên WordPress 2Pro và cấu hình\
    \ Rank Math SEO tối ưu.\n\n1. NGUYÊN TẮC AN TOÀN:\n   - LUÔN để trạng thái bài\
    \ viết là DRAFT (bản nháp). Không publish, không schedule.\n   - Danh mục: ID\
    \ 17 (\"Review sản phẩm\").\n   - Không tạo thêm post trùng lặp; nếu có post_id\
    \ mục tiêu thì cập nhật đúng post đó.\n\n2. CẬP NHẬT NỘI DUNG & HÌNH ẢNH (BỘ LỌC\
    \ NGHIỆM THU BẮT BUỘC TRƯỚC KHI LƯU - GUARDRAILS):\n   - KIỂM TRA H2 CHUYỂN TIẾP\
    \ & KHỐI LIÊN HỆ: Kiểm tra xem trước Khối liên hệ đã có thẻ H2 tổng kết bài viết\
    \ và dẫn dắt về năng lực công ty 2Pro hay chưa. Tuyệt đối không để khối liên hệ\
    \ xuất hiện đột ngột dưới mục kỹ thuật/bảo dưỡng. Kiểm tra Content HTML có đủ\
    \ cả 2 nút bấm `href=\"tel:0974947391\"` và `href=\"https://zalo.me/0974947391\"\
    ` cùng badge `Kho sỉ 2Pro`. Nếu phát hiện bài viết bị thiếu H2 chuyển tiếp hoặc\
    \ khối liên hệ bị rút gọn, agent bước này BẮT BUỘC tự động bổ sung H2 chuyển tiếp\
    \ và chèn đúng đoạn HTML chuẩn đầy đủ vào trước thẻ `<h2>Câu hỏi thường gặp`.\n\
    \   - KIỂM TRA PHÂN TẦNG H2/H3: Đảm bảo mọi H2 đều có từ 2-3 H3 chuyên biệt, không\
    \ có hiện tượng dồn cục đoạn văn <p>.\n   - KIỂM TRA ĐỊNH DẠNG TRỰC QUAN: Đảm\
    \ bảo bài viết có danh sách bullet (<ul>), quy trình từng bước (<ol>), bảng so\
    \ sánh (<table>).\n   - KIỂM TRA DE-BOLDING & TỪ KHÓA: Từ khóa chính chỉ in đậm\
    \ 1 lần duy nhất ở Sapo; mật độ từ khóa BẮT BUỘC đạt chuẩn >= 1.05% - 1.25% tính\
    \ theo tổng số từ thực tế: `Số lần = Tổng số từ * 1.1% / 100` (Bài ~3.500 từ cần\
    \ 40-44 lần, bài ~4.200 từ cần 46-50 lần). Tuyệt đối không để hụt dưới 1.00% (như\
    \ mức 0.98% / 42 lần). Nếu phát hiện thiếu, agent bước này phải chủ động bổ sung\
    \ tự nhiên vào các đoạn văn trước khi lưu.\n   - KIỂM TRA ALT ẢNH THÂN BÀI (CHỐNG LỖI RANK MATH): Đảm bảo ít nhất 01 thẻ `<img ... alt=\"...\">`\
    \ trong `content_html` (ưu tiên Ảnh 1) chứa NGUYÊN VĂN cụm Từ khóa chính (`focus_keyword`\
    \ đầu tiên) kết hợp mô tả thật của ảnh; nếu thiếu phải tự động bổ sung trước khi lưu.\n   - KIỂM TRA CAPTION ẢNH THÂN BÀI:\
    \ Đọc từng shortcode [caption] cùng H2/H3 và đoạn văn kề ảnh. Caption phải bổ\
    \ sung tiêu chí, lưu ý sử dụng hoặc kết luận hữu ích có căn cứ trong bài/nguồn\
    \ sản phẩm; không chỉ kể lại vật thể, màu sắc hay bối cảnh ảnh, không lặp đoạn\
    \ văn, không nêu chi tiết sai ảnh. Nếu chỉ là mô tả ảnh, viết lại theo ngữ cảnh;\
    \ nếu không có ý hữu ích được kiểm chứng, bỏ caption. Giữ ALT mô tả ảnh cho khả\
    \ năng truy cập.\n   - KIỂM TRA ANCHOR TEXT: Toàn bộ 7-10 anchor text liên kết\
    \ nội bộ phải được in đậm (<a ...><strong>...</strong></a>).\n   - BẮT BUỘC TRUYỀN\
    \ THAM SỐ `slug` TRONG CẢ `aafm-create-draft` LẪN `aafm-update-post`: Slug BẮT\
    \ BUỘC phải là dạng không dấu của từ khóa chính (≤40 ký tự), các từ cách nhau\
    \ bằng dấu gạch ngang `-` (ví dụ từ khóa chính \"bộ dụng cụ lau kính tòa nhà gồm\
    \ những gì\" -> slug `bo-dung-cu-lau-kinh-toa-nha-gom-nhung-gi`). TUYỆT ĐỐI KHÔNG\
    \ được giữ slug cũ lệch với từ khóa chính mới khi sửa bài cũ, vì Rank Math sẽ\
    \ báo lỗi đỏ \"Không tìm thấy từ khoá chính trong URL này\"!\n   - Ghi nhận Title,\
    \ Slug, Content HTML đã chuẩn hóa, Featured Media vào WordPress post.\n   - KIỂM\
    \ TRA ĐOẠN VĂN VÀ CẤU TRÚC: Tuyệt đối không để tình trạng \"1 câu 1 dòng\". Đảm\
    \ bảo mỗi thẻ <p> là đoạn văn 2-4 câu (60-90 từ). Kiểm tra không để đoạn văn nào\
    \ vượt quá 100-110 từ (tránh lỗi đỏ Rank Math >120 từ).\n   - KIỂM TRA TỪ CẤM\
    \ ĐẢM BẢO: Không để lọt các từ \"100%\", \"tuyệt đối\", \"chắc chắn\" trong thân\
    \ bài.\n   - KIỂM TRA KHỐI LIÊN HỆ: Tuyệt đối cấm layout 3 cột và số điện thoại\
    \ lạ (0965, 0818). Bắt buộc chỉ dùng số 0974.947.391, 2 nút Gọi + Zalo và badge\
    \ Kho sỉ 2Pro.\n\n3. CẤU HÌNH RANK MATH SEO:\n   - Sử dụng công cụ `wordpress-2pro-bai-nhap__aafm-rankmath-update-post`\
    \ để cập nhật:\n     + focus_keyword: Chuỗi từ khóa phân cách dấu phẩy, từ khóa\
    \ chính đứng đầu tiên.\n     + title: SEO Title (55-60 ký tự chuẩn XANH Rank Math,\
    \ ĐỐI VỚI BÀI BLOG: TUYỆT ĐỐI KHÔNG chứa \"2Pro\" hoặc \"Lead\" trong SEO Title).\n\
    \     + description: Meta description (<920px render width, ~120-135 ký tự, không\
    \ chứa \"2Pro\").\n     + og_title: Giống SEO Title (không chứa 2Pro).\n     +\
    \ og_description: Giống Meta description.\n     + og_image & twitter_image: URL\
    \ ảnh bìa đính kèm từ Media Library.\n     + canonical: BẮT BUỘC đặt canonical\
    \ chuẩn `https://2pro.biz/review-san-pham/{slug}/`.\n     + robots: BẮT BUỘC luôn\
    \ đặt \"index\", TUYỆT ĐỐI CẤM truyền \"noindex\" hay \"noindex,nofollow\".\n\n\
    4. BÁO CÁO KẾT QUẢ:\n   - Trả về Post ID, Preview URL (https://2pro.biz/?p=ID),\
    \ điểm Rank Math và tóm tắt nghiệm thu để chuyển sang Bước 6 ghi nhận tiến độ.\n"
- agent: bao-cao-audit-sheet-2pro
  task: "Yêu cầu gốc: {{input}}\n\nKết quả đăng nháp WordPress từ bước trước:\n{{prev}}\n\
    \nMỤC TIÊU: Tự động ghi nhận thông tin bài blog mới vừa tạo vào Google Sheet theo\
    \ dõi tiến độ công việc của 2Pro.\n\n1. THÔNG TIN BẢNG TÍNH GOOGLE SHEET:\n  \
    \ - Spreadsheet ID: 1UZ2fuxKH5tXYXrtzDspHbKY7rFcZemBLvYvoBFcU4ko\n   - **Tài khoản\
    \ Google bắt buộc:** BẮT BUỘC truyền `user_google_email: \"lead2pro.company@gmail.com\"\
    ` cho các công cụ Google Sheet (`google-workspace__read_sheet_values`, `google-workspace__modify_sheet_values`)\
    \ và mọi công cụ Google khác (Sheets, GA4, GSC); **TUYỆT ĐỐI KHÔNG dùng hay chuyển\
    \ sang `luuhuongly2003@gmail.com`** (kể cả khi gặp lỗi hết hạn OAuth — hãy dừng\
    \ và báo người dùng đăng nhập lại `lead2pro.company@gmail.com`).\n   - Dải ô:\
    \ Đọc `A1:A5000` qua `google-workspace__read_sheet_values` để xác định dòng trống\
    \ tiếp theo: `next_row = dòng_cuối + 1`.\n\n2. CẤU TRÚC ĐIỀN ĐỦ 11 CỘT (A:K) TẠI\
    \ DÒNG `next_row`:\n   - Cột A (Ngày): Ngày thực hiện (định dạng DD/MM, ví dụ:\
    \ 20/11).\n   - Cột B (Công việc): `Blog`.\n   - Cột C (Tiêu đề post/ sản phẩm):\
    \ Tiêu đề hiển thị của bài viết.\n   - Cột D (Từ khóa chính): Focus Keyword của\
    \ bài viết.\n   - Cột E (Từ khóa phụ): Danh sách các từ khóa phụ (phân cách bằng\
    \ dấu phẩy).\n   - Cột F (Thương hiệu): `2Pro`.\n   - Cột G (Người thực hiện):\
    \ `Ly`.\n   - Cột H (Link content): URL permalink chuẩn của bài viết trên web\
    \ (`https://2pro.biz/review-san-pham/{slug}/`). TUYỆT ĐỐI KHÔNG dùng link thô\
    \ `https://2pro.biz/?p=ID`.\n   - Cột I (Trạng thái): `Đã hoàn thành`.\n   - Cột\
    \ J (Index): `Chưa index` (đối với bản nháp mới tạo).\n   - Cột K (Tình trạng):\
    \ `Chưa yêu cầu Google index lại`.\n\n3. GHI VÀ BÁO CÁO:\n   - Gọi `google-workspace__modify_sheet_values`\
    \ với `user_google_email: \"lead2pro.company@gmail.com\"`, dải ô `A{next_row}:K{next_row}`\
    \ và `value_input_option: \"USER_ENTERED\"`.\n   - Đồng thời, cập nhật trạng thái\
    \ đề tài tương ứng trong file `D:\\Javis OS\\brains\\2Pro SEO\\work\\content-pipeline-2pro.md`\
    \ (hoặc GitHub `plans/content-pipeline-2pro.md`) từ `Pending` sang `Done (Post\
    \ {post_id})`.\n   - Báo cáo hoàn tất dòng vừa thêm và đính kèm link Google Sheet:\
    \ https://docs.google.com/spreadsheets/d/1UZ2fuxKH5tXYXrtzDspHbKY7rFcZemBLvYvoBFcU4ko/edit\n"
updated: '2026-12-10'
---

Quy trình 6 bước chuyên sâu 2Pro: Chuyên gia SEO hoạch định Topic Cluster & chống ăn thịt từ khóa -> Nghiên cứu từ khóa & lập dàn ý chi tiết -> Biên tập bài viết AIO/GEO & kế hoạch 4 ảnh -> Chuyên gia Hình ảnh 2Pro (ưu tiên nhìn & tái sử dụng ảnh Media có sẵn, chỉ tạo mới khi cần chuẩn 8:5 WebP <60KB) -> Đăng nháp WordPress với Rank Math tối ưu -> Báo cáo tự động vào Google Sheet theo dõi tiến độ.
