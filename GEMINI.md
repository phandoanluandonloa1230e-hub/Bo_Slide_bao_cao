# QUY TẮC BẮT BUỘC KHI TẠO SLIDE BÁO CÁO / BẢO VỆ (UIT)

Repo này tích hợp sẵn các kỹ năng (`scientific-slides`, `slide-generation`) trong `.agents/skills/` và bộ quy chuẩn trình bày slide LaTeX Beamer dành cho sinh viên UIT. Khi người dùng yêu cầu tạo hoặc chỉnh sửa slide (`slides.tex`), Antigravity IDE phải đọc `.agents/skills/scientific-slides/SKILL.md` và tuân thủ tuyệt đối các quy tắc dưới đây:

## 1. Quy tắc Hình thức & Thẩm mỹ (Bright Academic Theme)
- **Khổ khung & Font:** `aspectratio=169`, `10pt`, sử dụng `\usepackage[utf8]{inputenc}`, `\usepackage[T1,T5]{fontenc}`, `\usepackage{helvet}` (`\renewcommand{\familydefault}{\sfdefault}`) để hiển thị chuẩn tiếng Việt có dấu bằng `pdflatex` (hoặc dùng `xelatex` nếu chuyển sang font hệ thống).
- **Bảng màu sáng chuẩn:**
  - Nền trang: Trắng sáng (`#FFFFFF`), tuyệt đối không dùng nền tối.
  - Thanh tiêu đề slide (`frametitle`): Xanh dương hoàng gia (`#2630A8` - `royal`), chữ trắng in đậm.
  - Điểm nhấn & đường phân cách: Xanh ngọc (`#009966` - `brightemerald`), xanh dương đậm (`#1D2282` - `deepindigo`), xanh lá (`#007838` - `mintgreen`), đỏ đậm (`#BC0000` - `crimsonred`).
  - Thân khối nội dung: Dùng nền pastel sáng (`#EEF0F8`, `#EAF4EE`, `#FAEEEE`) và tô màu highlight dòng kết quả chính trong bảng (`rowmint`, `rowsky`, `rowamber`).
- **Slide Bìa & Slide Cảm ơn:** Bố cục chia 2 phần (nửa trên nền `royal` `#2630A8` kèm watermark đồ thị nhẹ và dải phân cách `brightemerald` `#009966`; nửa dưới nền trắng chia rõ cột `NHÓM SINH VIÊN THỰC HIỆN` và `GIẢNG VIÊN HƯỚNG DẪN`).
- **Cân bằng chiều cao các ô (`Equal Height`):** Khi đặt 2 hoặc 4 khối song song trong `columns`, bắt buộc dùng `tcolorbox` (`indigocard`, `mintcard`, `redcard`) kèm thuộc tính `equal height group=<tên_nhóm>` để hai ô cạnh nhau luôn có chiều cao bằng nhau tuyệt đối.
- **Tiêu đề chuyển mục (`\AtBeginSection`):** Dùng màu sáng rõ, nổi bật (`\color{royal}`), cỡ `\Huge\bfseries` kèm thanh gạch chân `brightemerald`, không dùng màu xám mờ.
- **Chống tràn khung, lấn chân trang & chữ đè nhau:** Mọi nhãn TikZ phải đặt `text width` và `align=center` hợp lý; bảng nhiều cột phải căn chỉnh `\tabcolsep` hoặc bọc `\resizebox{\columnwidth}{!}{...}`. Tuyệt đối không để khối nội dung (`tcolorbox` / `block`) hay văn bản lấn xuống thanh chân trang (`footline`) hoặc tràn mép ngang; điều chỉnh cỡ chữ (`\small` / `\footnotesize`) hoặc tách slide khi cần. Biên dịch **3 lượt** `pdflatex -interaction=nonstopmode slides.tex` để `tcolorbox` cân bằng chiều cao hoàn chỉnh và kiểm tra file `.log` đảm bảo **`0` Errors, `0` Overfull `\vbox` và `0` Overfull `\hbox`**.

## 2. Quy tắc Nội dung & Đánh số Đề mục (Áp dụng cho mọi đề tài)
- **Đánh số đề mục linh hoạt theo báo cáo gốc (`main.pdf` / `main.toc`):**
  - Mọi trang chuyển mục (`\section{...}`) và tiêu đề slide (`\begin{frame}{...}`) phải bám đúng tên Chương và số hiệu tiểu mục (`1.1.`, `2.1.`, `3.2.`, ...) của **chính đề tài đang thực hiện**, không áp cứng số mục của một đề tài mẫu nào.
- **Khung nội dung chuẩn thích ứng theo loại đề tài:**
  - **Mở đầu:** Bối cảnh thực tế, bài toán cần giải quyết, mục tiêu và đóng góp chính.
  - **Nghiên cứu liên quan / Khảo sát:** Bảng so sánh các giải pháp/công trình hiện có và định vị điểm mới của đề tài.
  - **Dữ liệu / Yêu cầu hệ thống:** Tổng quan bộ dữ liệu + ví dụ trực quan tiền xử lý (với đề tài AI/Data), hoặc phân tích yêu cầu, kiến trúc CSDL/phần cứng (với đề tài Phần mềm/Hệ thống/IoT).
  - **Cơ sở lý thuyết & Thiết kế:** Nền tảng toán học/thuật toán, sơ đồ kiến trúc tổng thể (TikZ), cấu hình các tầng/module và thông số kỹ thuật.
  - **Thực nghiệm / Triển khai & Đánh giá:** Môi trường thực thi, kịch bản kiểm thử/tinh chỉnh tham số, bảng đối sánh kết quả với giải pháp đối chứng, phân tích lỗi/hạn chế và đánh giá hiệu năng vận hành.
  - **Kết luận & Hướng phát triển:** Đối chiếu kết quả với mục tiêu đề ra, nêu hạn chế và hướng mở rộng.
- **Nguyên tắc biên tập & Trung thực:**
  - Viết tiếng Việt ngắn gọn, súc tích kèm thuật ngữ tiếng Anh chuyên ngành; không chép cả đoạn văn xuôi dài vào slide.
  - Ưu tiên hình ảnh gốc từ `figures/`, sơ đồ TikZ, bảng số liệu thực đo; tuyệt đối không bịa đặt số liệu hay trích dẫn.
