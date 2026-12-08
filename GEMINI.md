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
- **Chống tràn khung & Chữ đè nhau:** Mọi nhãn TikZ phải đặt `text width` và `align=center` hợp lý; bảng nhiều cột phải căn chỉnh `\tabcolsep` hoặc bọc `\resizebox{\columnwidth}{!}{...}`. Biên dịch **3 lượt** `pdflatex -interaction=nonstopmode slides.tex` để `tcolorbox` cân bằng chiều cao hoàn chỉnh và đảm bảo `0` Errors, `0` Overfull `\hbox`.

## 2. Quy tắc Nội dung & Đánh số Đề mục
- **Đánh số đề mục khớp `main.pdf`:**
  - Các trang chuyển mục giữ nguyên tên chương: `Chương 1. Giới thiệu vấn đề`, `Chương 2. Các nghiên cứu liên quan`, `Chương 3. Giới thiệu về bộ dữ liệu`, `Chương 4. Cơ sở lý thuyết`, `Chương 5. Thực nghiệm`, `Chương 6. Kết luận và Hướng phát triển`.
  - Mọi tiêu đề slide (`\begin{frame}{...}`) phải mang đúng số hiệu tiểu mục tương ứng từ khóa luận/đồ án (ví dụ: `1.1.`, `1.6.`, `2.1 & 2.2.`, `3.3.`, `4.4.`, `5.2.`, `5.3.1.`, `6.1.`).
- **Đủ ý, cô đọng, trực quan:**
  - Viết tiếng Việt ngắn gọn, súc tích kèm thuật ngữ tiếng Anh chuyên ngành trong ngoặc hoặc in nghiêng; không chép nguyên văn cả đoạn văn xuôi dài vào slide.
  - Ưu tiên hình ảnh gốc từ `figures/`, sơ đồ TikZ, bảng số liệu đối chiếu thực đo, ví dụ chuyển đổi dữ liệu thực tế (CSV $\rightarrow$ đồ thị/tensor), cấu hình tham số, *Grid Search*, *Ablation Study*, đối chiếu SOTA và phân tích giải thích/lỗi (XAI).
  - Không bịa đặt số liệu hay trích dẫn; mọi con số phải khớp hoàn toàn với báo cáo gốc.
