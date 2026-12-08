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
- **Chống tràn, lấn chân trang & đè chữ:**
  - Tuyệt đối không để khối nội dung (`tcolorbox` / `block`) hoặc chữ tràn sát/lấn xuống thanh chân trang (`footline`); phải cân đối khoảng cách, dùng `\small`/`\footnotesize` hoặc tách thành nhiều slide để đạt **`0` `Overfull \vbox`** và **`0` `Overfull \hbox`**.
  - Các nhãn ghi chú trong sơ đồ TikZ phải khai báo `text width` và `align=center` để tự xuống dòng gọn gàng, kèm mũi tên nối rõ ràng.
  - Bảng nhiều cột dùng `\scriptsize` kèm `\setlength{\tabcolsep}{3pt..4pt}` hoặc bọc `\resizebox{\columnwidth}{!}{...}` để không tràn ngang.

---

## PHẦN B. QUY TẮC NỘI DUNG & ĐÁNH SỐ ĐỀ MỤC (ÁP DỤNG CHO MỌI ĐỀ TÀI)

### 1. Nguyên tắc đánh số đề mục theo báo cáo chính (`main.pdf` / `main.toc`)
Mọi slide nội dung đều phải gắn **đúng số chương và số tiểu mục tương ứng của chính đề tài đang thực hiện** (ví dụ: `Chương 1`, `1.1.`, `2.1.`, `3.2.`, ...) để Hội đồng dễ theo dõi song song với cuốn báo cáo. Tùy thuộc vào cấu trúc báo cáo của từng ngành (AI/Khoa học dữ liệu, Kỹ thuật phần mềm, Hệ thống thông tin, Mạng/An toàn thông tin, IoT/Nhúng...), tên chương và tiểu mục được ánh xạ linh hoạt theo dàn ý chuẩn sau:

- **Slide 1 (Trang bìa):** Tên đề tài, Khoa/Ngành, Nhóm SV (Họ tên, MSSV), GVHD, Địa điểm/Năm.
- **Slide 2 (Nội dung trình bày):** Dàn ý tổng quát chia theo các Chương của báo cáo.
- **Chương 1 -- Giới thiệu vấn đề:** Bối cảnh thực tế, bài toán đặt ra, hạn chế hiện trạng, mục tiêu, phạm vi và đóng góp chính của đề tài.
- **Chương 2 -- Nghiên cứu liên quan / Khảo sát hiện trạng:** Tổng quan các công trình, hệ thống hoặc thuật toán hiện có; bảng so sánh ưu/nhược điểm và định vị điểm mới của đề tài.
- **Chương 3 -- Dữ liệu hoặc Phân tích yêu cầu hệ thống:**
  - *Nhóm đề tài AI / Data:* Thống kê bộ dữ liệu, quy trình làm sạch/ETL, phân chia tập và ví dụ trực quan chuyển đổi dữ liệu thô $\rightarrow$ đầu vào mô hình.
  - *Nhóm đề tài Phần mềm / Hệ thống / IoT:* Yêu cầu chức năng & phi chức năng, tác nhân sử dụng, mô hình dữ liệu/CSDL hoặc sơ đồ phần cứng đầu vào.
- **Chương 4 -- Cơ sở lý thuyết & Thiết kế giải pháp:** Nền tảng toán học/thuật toán cốt lõi, sơ đồ kiến trúc tổng thể (TikZ), chi tiết từng tầng/module xử lý và cấu hình tham số/công nghệ.
- **Chương 5 -- Thực nghiệm / Triển khai & Đánh giá:** Môi trường thực thi, kịch bản kiểm thử hoặc tinh chỉnh tham số, bảng kết quả đối sánh định lượng/định tính với giải pháp đối chứng, phân tích trường hợp lỗi/biên và đánh giá hiệu năng vận hành.
- **Chương 6 -- Kết luận & Hướng phát triển:** Tổng kết kết quả đạt được so với mục tiêu ban đầu, hạn chế còn tồn tại và hướng mở rộng tiếp theo.
- **Slide cuối (Trang Cảm ơn):** Lời cảm ơn Hội đồng và thông tin nhóm thực hiện.

### 2. Nguyên tắc viết nội dung trên slide
- **Ngắn gọn, gạch ý (Bullet points):** Mỗi ý tối đa 1–2 dòng, làm nổi bật con số hoặc từ khóa bằng màu nhấn (`skyaccent`, `mintgreen`, `crimsonred`) hoặc `\textbf{...}` đúng chỗ.
- **Trình bày song ngữ hợp lý:** Viết tiếng Việt chuẩn xác, giữ nguyên thuật ngữ tiếng Anh chuyên ngành phổ biến (tùy lĩnh vực: *API*, *Microservices*, *Latency*, *Throughput*, *Precision/Recall*, *F1-Score*, *Ablation Study*...).
- **Trung thực số liệu:** Mọi bảng, công thức, tham số hệ thống và biểu đồ nhúng từ `figures/` phải khớp 100% với báo cáo gốc.
