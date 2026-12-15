# Bộ Slide Báo Cáo & Bảo Vệ Đồ Án LaTeX Beamer (UIT)

Kho lưu trữ chuẩn hóa dành cho **bộ slide thuyết trình bảo vệ đồ án / khóa luận tốt nghiệp (UIT)** bằng LaTeX Beamer (`16:9`), tích hợp sẵn bộ **Skills** và **Quy tắc trình bày** cho Antigravity IDE / Codex. Người dùng chỉ cần tải về là có thể sử dụng ngay mà không cần cài đặt thêm skill ngoài.

## Cấu trúc thư mục

```text
Bo_Slide_bao_cao/
├── .agents/skills/
│   ├── scientific-slides/   # Skill thiết kế slide khoa học Beamer
│   └── slide-generation/    # Skill chuyển đổi bài báo/khóa luận sang slide
├── figures/                 # Thư mục chứa hình ảnh/biểu đồ nhúng vào slide
├── GEMINI.md                # Quy tắc bắt buộc cho AI Agent khi tạo/sửa slide
├── Quy_tac.md               # Bộ quy chuẩn chi tiết Hình thức, Căn lề & Nội dung
├── slides.tex               # Mẫu slide LaTeX Beamer 16:9 sáng đẹp, cân ô, căn đều 2 bên
├── slides.pdf               # Bản PDF mẫu đã biên dịch sẵn
└── README.md
```

## Hướng dẫn sử dụng nhanh

1. **Tải repo về máy** (`git clone` hoặc tải ZIP) và mở thư mục bằng **Antigravity IDE** (hoặc trình soạn thảo LaTeX bất kỳ).
2. Toàn bộ các skill trong `.agents/skills/` và quy tắc trong `GEMINI.md` / `Quy_tac.md` được nạp tự động — không cần chạy lệnh cài đặt skill bổ sung.
3. Chép các hình ảnh vào thư mục `figures/`, chỉnh sửa thông tin đề tài và nội dung trong `slides.tex` (hoặc yêu cầu AI Agent sinh/chỉnh slide từ báo cáo của bạn theo `GEMINI.md` và `Quy_tac.md`).
4. **Biên dịch chuẩn (chạy 3 lượt `pdflatex` để `tcolorbox` cân bằng chiều cao các ô):**
   ```bash
   pdflatex -interaction=nonstopmode slides.tex
   pdflatex -interaction=nonstopmode slides.tex
   pdflatex -interaction=nonstopmode slides.tex
   ```
5. Đọc đầy đủ quy chuẩn trình bày hình thức, căn lề, bảng biểu, đồ thị và nội dung tại [Quy_tac.md](Quy_tac.md).
