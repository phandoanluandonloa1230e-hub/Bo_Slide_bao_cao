# QUY TẮC BẮT BUỘC KHI TẠO SLIDE BÁO CÁO / BẢO VỆ (UIT)

Repo này tích hợp sẵn các kỹ năng (`scientific-slides`, `slide-generation`) trong `.agents/skills/`, bộ quy chuẩn trình bày slide LaTeX Beamer tại `Quy_tac.md` và bộ quy chuẩn soạn kịch bản thuyết trình LaTeX (`xelatex`) tại `script.md`. Khi người dùng yêu cầu tạo/sửa slide (`slides.tex`), Antigravity IDE **bắt buộc** đọc `.agents/skills/scientific-slides/SKILL.md` và `Quy_tac.md`; khi yêu cầu tạo/sửa kịch bản thuyết trình (`script_thuyet_trinh.tex/.pdf/.md`), **bắt buộc** đọc và tuân thủ tuyệt đối `script.md`:

## 1. Quy tắc Hình thức & Thẩm mỹ (Bright Academic Theme)
- **Khổ khung & Font (`pdflatex`):** `aspectratio=169`, `10pt`, `\usepackage[utf8]{inputenc}`, `\usepackage[T1,T5]{fontenc}`, `\usepackage{helvet}` (`\renewcommand{\familydefault}{\sfdefault}`). Dùng macro `\tOne{...}` (`{\fontencoding{T1}\selectfont ...}`) cho ký tự Latin đặc biệt ngoài bảng mã `T5`.
- **Bảng màu sáng chuẩn:**
  - Nền trang: Trắng sáng (`#FFFFFF`), tuyệt đối không dùng nền tối.
  - Thanh tiêu đề đầu slide (`frametitle`): Nền `royal` (`#2630A8`), chữ trắng in đậm, **căn giữa theo chiều dọc** (`\vbox to 1.02cm{\vfil\hbox{...\strut\insertframetitle}\vfil}`), **không dùng `\texttt{...}`** trong tiêu đề đầu slide, dòng tên môn học trang bìa hay tiêu đề thẻ để đảm bảo đồng nhất 1 font in đậm.
  - Điểm nhấn & đường phân cách: `brightemerald` (`#009966`), `deepindigo` (`#1D2282`), `mintgreen` (`#007838`), `crimsonred` (`#BC0000`), `skyaccent` (`#0077B6`), `amberaccent` (`#D26E00`).
  - Nền thẻ pastel: `lightindigo` (`#EEF0F8`), `lightmint` (`#EAF4EE`), `lightrose` (`#FAEEEE`); màu tô dòng bảng: `rowmint`, `rowsky`, `rowamber`.
- **Slide Bìa & Slide Cảm ơn:** Bố cục 2 tầng (nửa trên nền `royal` kèm watermark đồ thị nhẹ và dải phân cách `brightemerald`, tiêu đề chính viết **IN HOA**, cỡ cân đối hài hòa `\fontsize{13.8}{19.5}\selectfont\bfseries` ngắt dòng đều 2 dòng; nửa dưới nền trắng chia 2 cột `NHÓM SINH VIÊN THỰC HIỆN` và `GIẢNG VIÊN HƯỚNG DẪN`, dùng `anchor=base west` để khóa thẳng cùng đường baseline).
- **Trang tiêu đề / chuyển chương (`\sectioncover`):** Nửa trên (`40%`) nền xanh dương sáng `skyaccent` (`#0077B6`) + dải `brightemerald`, không ghi chữ `PHẦN`, không đặt watermark 5 vòng tròn; ô số chương `01`..`05` nền kính mờ trong suốt (`fill=white, fill opacity=0.18, draw=white!65`), tiêu đề trắng in đậm `18.5pt`. Nửa dưới nền trắng **không kẻ khung**, mục `NỘI DUNG CHÍNH` cùng định dạng `GIẢNG VIÊN HƯỚNG DẪN` (`\small\bfseries` màu `brightemerald` + đường kẻ mảnh), danh sách tiểu mục **bỏ dấu chấm tròn đầu dòng**, số mục `\pos{...}`, đồng nhất 100% font chữ (không dùng `\texttt`), chỉ liệt kê đúng các slide nội dung (không đưa `Lời cám ơn` vào danh mục), và nhớ rà soát cập nhật lại mọi tham chiếu `(Slide X)` sau khi chèn trang chuyển chương.
- **Chân trang (`footline`):** 3 ô `deepindigo | royal | deepindigo`, ghi ngắn gọn (không lặp từ thừa).
- **Căn đều hai bên (`Justified`) trong mọi ô thẻ:** Nạp `ragged2e` và `etoolbox`; mọi nội dung bên trong `indigocard`/`mintcard`/`redcard` (kể cả `itemize`/`enumerate`) bắt buộc căn đều hai bên (`\justifying\emergencystretch=2em` qua `before upper`, `\@listi`, `\@listii` và template `itemize/enumerate`). Tiêu đề slide và tiêu đề thẻ (`halign title=flush left`) vẫn căn trái.
- **Đồng bộ kích thước ô & Căn khít mép ngoài:**
  - Các ô song song / lưới 2×2 chia đều `0.485\textwidth` và bằng nhau tuyệt đối chiều cao (`equal height group` hoặc `height=<X>cm`); thanh tiêu đề màu đậm của 2 thẻ cạnh nhau giữ cỡ to rõ (`\bfseries\small`), bọc `\parbox[c][2.25\baselineskip][c]{\linewidth}{\raggedright ...}` khi khác số dòng để cao bằng nhau tuyệt đối.
  - Không để dòng chữ rời lòi ra ngoài lưới 2×2 — gom vào thanh tổng kết chạy trọn `\textwidth` bên dưới.
  - Các ô trong sơ đồ TikZ dùng chung 1 style (`text width`, `minimum height`); bọc `\noindent\resizebox{\textwidth}{!}` kèm `\pgfresetboundingbox` loại phần dư bóng đổ để hai mép trái–phải thẳng tắp với các khung thẻ trên/dưới.
- **Bảng biểu & Đồ thị:**
  - Bảng có `\rowcolor` **không dùng `@{}`** ở hai đầu định nghĩa cột `tabular` để nền tô khớp chính xác chiều dài đường kẻ đen và bề rộng khung trên/dưới.
  - Đồ thị tỷ lệ ngang rộng ưu tiên đặt phía dưới thẻ mô tả 2 cột gọn, cắt viền trắng thừa (`trim/clip`) khi cần để phóng to tối đa mà không tràn khung.
- **Biên dịch & Nghiệm thu:** Xóa `.aux` cũ nếu đổi chiều cao thẻ hoặc đổi tọa độ TikZ `remember picture`, biên dịch **3 lượt** `pdflatex -interaction=nonstopmode slides.tex`, kiểm tra `.log` đạt **`0` Errors, `0` Warnings, `0` Overfull `\vbox`, `0` Overfull `\hbox`** và kiểm tra trực quan ảnh xuất từng trang.

## 2. Quy tắc Nội dung & Đánh số Đề mục (Áp dụng cho mọi đề tài)
- **Đánh số đề mục linh hoạt theo báo cáo gốc (`main.pdf` / `main.toc`):**
  - Mọi trang chuyển mục (`\section{...}`) và tiêu đề slide (`\begin{frame}{...}`) phải bám đúng tên Chương và số hiệu tiểu mục (`1.1.`, `2.1.`, `3.2.`, ...) của **chính đề tài đang thực hiện**.
- **Khung nội dung chuẩn thích ứng theo loại đề tài:** Mở đầu → Nghiên cứu liên quan → Dữ liệu / Yêu cầu hệ thống → Cơ sở lý thuyết & Thiết kế → Thực nghiệm / Triển khai & Đánh giá → Kết luận & Hướng phát triển.
- **Nguyên tắc biên tập & Trung thực:**
  - Khi chuẩn hóa bố cục từ slide có sẵn theo yêu cầu giữ nguyên nội dung: giữ nguyên 100% nội dung, số liệu, công thức, trích dẫn và tổng số slide.
  - Viết tiếng Việt ngắn gọn, súc tích kèm thuật ngữ tiếng Anh chuyên ngành; tuyệt đối không bịa đặt số liệu hay trích dẫn.
