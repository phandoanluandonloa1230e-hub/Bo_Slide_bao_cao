# QUY TẮC TRÌNH BÀY SLIDE BÁO CÁO / BẢO VỆ ĐỒ ÁN (HÌNH THỨC & NỘI DUNG)

Tài liệu này quy định đầy đủ các tiêu chuẩn về **hình thức trình bày** và **cấu trúc nội dung** cho bộ slide LaTeX Beamer (tỷ lệ `16:9`) khi thuyết trình bảo vệ đồ án tốt nghiệp hoặc báo cáo chuyên đề tại UIT.

---

## PHẦN A. QUY TẮC HÌNH THỨC (VISUAL & LAYOUT)

### 1. Thông số kỹ thuật & Font chữ
- **Khổ khung:** Màn hình rộng `16:9` (`\documentclass[aspectratio=169,10pt]{beamer}`).
- **Mã hóa tiếng Việt:** Dùng `\usepackage[utf8]{inputenc}`, `\usepackage[T1,T5]{fontenc}` kết hợp font không chân `helvet` (`\renewcommand{\familydefault}{\sfdefault}`) để hiển thị sắc nét trên máy chiếu khi biên dịch bằng `pdflatex`.
- **Biên dịch chuẩn:** Chạy **3 lượt** `pdflatex -interaction=nonstopmode slides.tex` để các nhóm ô `equal height group` của `tcolorbox` tự động cân bằng chiều cao và cập nhật đúng tổng số trang ở chân trang (`N / Total`).

### 2. Bảng màu sáng chuẩn (Bright Academic Palette)
- **Nền slide:** Trắng tinh (`#FFFFFF`) giúp chữ và biểu đồ đạt độ tương phản cao nhất trên máy chiếu phòng hội đồng.
- **Thanh tiêu đề slide (`frametitle`):** Xanh dương hoàng gia (`royal`, `RGB(38,48,168)` / `#2630A8`), chữ trắng in đậm (`\bfseries\large`).
- **Màu nhấn & Khối nội dung:**
  - `deepindigo` (`#1D2282`) trên nền `lightindigo` (`#EEF0F8`): Dùng cho kiến thức nền tảng, kiến trúc, đề xuất chính.
  - `mintgreen` (`#007838`) trên nền `lightmint` (`#EAF4EE`): Dùng cho ưu điểm, kết quả vượt trội, hướng phát triển.
  - `crimsonred` (`#BC0000`) trên nền `lightrose` (`#FAEEEE`): Dùng cho hạn chế, thách thức, điểm yếu cần lưu ý.
  - `brightemerald` (`#009966`): Dải phân cách trang bìa, trang cảm ơn và thanh gạch chân trang chuyển mục.
  - Tô màu nền nhẹ cho các dòng quan trọng trong bảng (`rowmint`, `rowsky`, `rowamber`).

### 3. Bố cục Trang bìa, Trang chuyển mục & Chân trang
- **Trang bìa & Trang cảm ơn:** Thiết kế chia 2 tầng rõ rệt:
  - Nửa trên (`56%`–`58%` chiều cao): Nền xanh `royal`, chữ trắng in đậm, có hình mờ (watermark) đồ thị trang trí ở góc và dải phân cách xanh ngọc `brightemerald`.
  - Nửa dưới (`42%`–`44%` chiều cao): Nền trắng, chia 2 cột `NHÓM SINH VIÊN THỰC HIỆN` và `GIẢNG VIÊN HƯỚNG DẪN`.
- **Trang chuyển mục (`\AtBeginSection`):** Chữ tiêu đề cỡ lớn `\Huge\bfseries` dùng màu sáng rõ `royal` (`#2630A8`), căn giữa kèm thanh gạch chân `brightemerald`.
- **Chân trang (`footline`):** Thanh 3 ô màu `deepindigo` – `royal` – `deepindigo`, hiển thị ngắn gọn: Tên nhóm/đơn vị | Tên đề tài rút gọn | Địa điểm, năm & số trang (`trang / tổng`).

### 4. Đồng bộ kích thước khối & Chống lỗi hiển thị
- **Kích thước ô đồng đều:** Toàn bộ các cặp khối song song (2 cột hoặc lưới 2×2) **bắt buộc** sử dụng `tcolorbox` (`indigocard`, `mintcard`, `redcard`) với `equal height group=<tên_nhóm>` để hai ô cạnh nhau luôn cao bằng nhau, không bị lệch cao-thấp.
- **Chống tràn & đè chữ:**
  - Các nhãn ghi chú trong sơ đồ TikZ phải khai báo `text width` và `align=center` để tự xuống dòng gọn gàng, kèm mũi tên nối rõ ràng.
  - Bảng nhiều cột dùng `\scriptsize` kèm `\setlength{\tabcolsep}{3pt..4pt}` hoặc bọc `\resizebox{\columnwidth}{!}{...}` để không phát sinh `Overfull \hbox`.

---

## PHẦN B. QUY TẮC NỘI DUNG & ĐÁNH SỐ ĐỀ MỤC

### 1. Đánh số đề mục khớp với báo cáo chính (`main.pdf`)
Mọi slide nội dung đều phải gắn đúng số chương và số mục từ tài liệu báo cáo gốc để Hội đồng dễ theo dõi song song:
- **Slide 1:** Trang bìa (Tên đề tài, Nhóm SV, MSSV, GVHD, Địa điểm/Năm).
- **Slide 2:** Nội dung trình bày (tóm tắt theo 6 chương).
- **Chương 1. Giới thiệu vấn đề:**
  - `1.1.` Đặt vấn đề & Bối cảnh bài toán (nêu rõ số liệu thách thức + biểu đồ minh họa).
  - `1.6.` Mục tiêu và 4 Đóng góp chính của đồ án.
- **Chương 2. Các nghiên cứu liên quan:**
  - `2.1 & 2.2.` Hạn chế của các hướng tiếp cận truyền thống / trước đó.
  - `2.3.` Bảng tổng quan so sánh các công trình liên quan & Định vị đề tài.
- **Chương 3. Giới thiệu về bộ dữ liệu:**
  - `3.1 & 3.4.` Thống kê tổng quan bộ dữ liệu, quy trình tiền xử lý/ETL và phân chia Train/Val/Test.
  - `3.3.` Ví dụ trực quan từ dữ liệu thô thực tế $\rightarrow$ biểu diễn đầu vào của mô hình + Các mẫu hình/lớp đặc trưng.
- **Chương 4. Cơ sở lý thuyết:**
  - `4.1 & 4.2.` Công thức toán học cốt lõi & Cơ chế xử lý chính.
  - `4.3.` Không gian đặc trưng / Kiến trúc từng tầng & Số lượng tham số.
  - `4.4.` Sơ đồ kiến trúc tổng thể hệ thống (TikZ).
  - `4.5.` Mô hình huấn luyện & Cấu hình siêu tham số.
- **Chương 5. Thực nghiệm:**
  - `5.1.` Môi trường thực nghiệm & Hiệu năng xử lý (độ trễ, thông lượng, tài nguyên).
  - `5.2.` Kết quả tìm kiếm siêu tham số (*Grid Search*), tối ưu ngưỡng, bảng kết quả trên Test, đường cong PR/ROC và ma trận nhầm lẫn.
  - `5.3.` Nghiên cứu bóc tách (*Ablation Study*), kiểm định ổn định đa hạt giống và đối chiếu với các mô hình SOTA.
  - `5.4.` Giải thích mô hình (XAI / SHAP) và kiểm toán phân tích lỗi chi tiết.
  - `5.5.` Đánh đổi vận hành & Khuyến nghị triển khai thực tế.
- **Chương 6. Kết luận và Hướng phát triển:**
  - `6.1.` Kết luận tổng quát.
  - `6.2 & 6.3.` Hạn chế còn tồn tại và Hướng phát triển tiếp theo.
- **Slide cuối:** Trang Cảm ơn Hội đồng.

### 2. Nguyên tắc viết nội dung trên slide
- **Ngắn gọn, gạch ý (Bullet points):** Mỗi ý tối đa 1–2 dòng, làm nổi bật con số hoặc từ khóa bằng màu nhấn (`skyaccent`, `mintgreen`, `crimsonred`) hoặc `\textbf{...}` đúng chỗ.
- **Trình bày song ngữ hợp lý:** Viết tiếng Việt chuẩn xác, giữ nguyên thuật ngữ tiếng Anh chuyên ngành phổ biến (ví dụ: *Early Stopping*, *Grid Search*, *Ablation Study*, *PR-AUC*, *Precision*, *Recall*, *SHAP*).
- **Trung thực số liệu:** Mọi bảng, công thức, tham số cây/mạng và biểu đồ nhúng từ `figures/` phải khớp 100% với báo cáo gốc.
