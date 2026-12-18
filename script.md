# QUY TẮC SOẠN KỊCH BẢN THUYẾT TRÌNH LATEX (`SCRIPT_THUYET_TRINH.pdf`)

Tài liệu tổng hợp đầy đủ các quy chuẩn về **phong cách trình bày bình dân dễ hiểu**, **phiên âm cách đọc chi tiết**, **mạch dẫn dắt giữa các slide**, **hộp giải thích đủ 100% số trang**, **phân vai & thời lượng**, và **cấu hình LaTeX (`xelatex`) sạch lỗi** được đúc kết từ bản chuẩn `SCRIPT_THUYET_TRINH.pdf` (16 trang A4, khớp 1–1 với 25 slide `24730111_24730095_24730135.pdf` và báo cáo `main.pdf`).

---

## 1. Nguyên tắc nội dung, Giọng văn & Phiên âm cách đọc

- **Tối ưu cho người nghe chưa biết gì — lời nói bình dân, sát nghĩa tiếng Việt:** Diễn đạt theo ngôn ngữ nói tự nhiên, gần gũi, dễ học, dễ nhớ; **tuyệt đối không dịch cứng word-by-word hay dùng từ ngữ xa lạ, kỳ cục**. Mọi khái niệm học thuật đều gắn kèm ẩn dụ đời thường dễ hình dung (ví dụ: *Train/Val/Test* = *"sách giáo khoa / đề thi thử / đề thi thật"*; *quá làm mịn* = *"pha màu nước quá nhiều lần"*; *Softmax* = *"chia 100% sự tập trung"*).
- **Phiên âm cách đọc trực tiếp `(đọc là: ...)` bằng chữ in nghiêng:** Kèm ngay cạnh mọi thuật ngữ tiếng Anh, tên riêng tác giả/hội nghị, mã lớp, mã bài (`#938` $\to$ *thăng chín ba tám*), tên viết tắt đặc trưng (`ISR`, `RD`, `EXT`, `RL`, `PP1`, `avgRD`, `BST`, `MNR`, `PR`, `NR`, `ETG`, `R-U-R`, `R-T-R`, `R-S-R`), tên mô hình/thư viện (`GAT`, `GATv2`, `YelpChi`, `Softmax`, `LeakyReLU`, `ELU`, `BatchNorm`, `Dropout`, `Adam`, `ROC-AUC`, `PR-AUC`, `Macro-F1`, `GMean`, `PC-GNN`, `PyTorch Geometric`, `Jupyter`) và **từng công thức / ký hiệu toán học** ($\mathcal{V}$, $\mathcal{E}$, $\mathbf{h}_i^{(l-1)}$, $\alpha_{ij}$, $\tau^*$, $O(|\mathcal{V}|FF'+|\mathcal{E}|F')$, $10^{-4}$, $\hat{p}_i$...) để người mới đứng thuyết trình đọc trôi chảy không bao giờ bị vấp.
- **Bao phủ 100% nội dung trên slide — không bỏ sót:** Mọi chữ, con số, từng dòng bảng, biểu đồ, ví dụ tình huống, tài liệu tham khảo, **công thức và từng ký hiệu toán học** xuất hiện trên slide đều phải được thuyết trình thành lời rõ ràng, tham chiếu trung thực từ báo cáo gốc (`main.pdf`).
- **Kỷ luật thời lượng:** Giữ lời nói gọn gàng để toàn bộ phần slide nằm trong khung thời gian quy định (ví dụ ~15–16 phút cho 25 slide), chừa sẵn quỹ thời gian cho phần **demo code** và **Hỏi đáp**.

---

## 2. Cấu trúc bắt buộc 3 tầng trên MỖI slide (Đủ `N/N` trang)

Kịch bản phải khớp **1–1 theo đúng số trang thực tế** của tệp PDF slide (bao gồm cả Trang bìa, tất cả các trang mở phần `\sectioncover`, các slide nội dung, Tài liệu tham khảo và Trang Cám ơn). Mỗi slide (`Slide 1` $\to$ `Slide N`) bắt buộc có đủ **3 tầng** sau:

1. **Tầng 1 — Lời thuyết trình chính (`slidebox`):**
   - Kèm chỉ dẫn thao tác ngắn gọn bằng `\cue{[Chỉ vào cột bên trái...]}` và nhãn nhịp độ `\quickbadge` (*LƯỚT NHANH*) hoặc `\coverbadge` (*TRANG MỞ PHẦN*) để người nói điều tiết tốc độ.
   - Đọc/giải thích mượt mà mọi số liệu, công thức và ký hiệu kèm phiên âm `\emph{(đọc là: ...)}`.
2. **Tầng 2 — Hộp dẫn dắt chuyển slide (`\lead{Dẫn sang Slide X}{...}`):**
   - Nằm ngay cuối phần lời nói của mỗi slide (nền xanh lá nhạt `leadbg`, viền trái `sp2green`).
   - Đặt câu hỏi mở hoặc cầu nối nhân–quả tự nhiên nối thẳng sang slide kế tiếp (*Slide trước đặt vấn đề $\to$ Slide sau trả lời*), giúp người nghe không bị "khựng" khi chuyển trang.
   - Tại **slide cuối cùng (Trang Cám ơn)**: dùng `\lead` để cám ơn phần slide và **giới thiệu rõ tên thành viên tiếp theo lên thuyết trình chi tiết phần code** mà nhóm đã chạy (hoặc chuyển sang Hỏi đáp nếu không có demo code).
3. **Tầng 3 — Hộp giải thích chi tiết & Phiên âm (`\begin{explainbox}{Slide X/N}`):**
   - **BẮT BUỘC có mặt ở 100% số trang (`Slide 1/N` đến `Slide N/N`, không được thiếu bất kỳ trang nào).**
   - Nằm ngay bên dưới hộp dẫn dắt (nền xanh tím nhạt `explainbg`, viền trái `uitnavy`), tiêu đề chuẩn: `Giải thích chi tiết & Phiên âm cách đọc (Slide X/N)`.
   - Giải thích chi tiết nhưng dễ hiểu toàn bộ **cụm từ chuyên ngành, từ viết tắt, phiên âm cách đọc, ký hiệu toán học, công thức, cách tính tỷ lệ `%` / hệ số `lần`, và đơn vị đo** (`%`, `sao`, `ngày`, `cạnh/nút`, `s`, thang `0 → 1`) xuất hiện trên đúng slide đó.

---

## 3. Bố cục Trang 1, Phân vai & Đồng bộ màu người nói

- **Trang 1 mở đầu gọn đẹp, không rớt chữ lẻ:**
  - Khối tiêu đề chính canh giữa trên đúng **1 dòng** (`\Large\sffamily\bfseries\color{uitnavy} KỊCH BẢN THUYẾT TRÌNH \& PHIÊN ÂM CÁCH ĐỌC (ĐỦ N SLIDE)`), tiếp theo là tên đề tài IN HOA, phụ đề, môn học, GVHD và danh sách nhóm (**đồng bộ chính xác thứ tự họ tên và MSSV với Trang bìa slide**).
  - Ngay bên dưới đặt **BẢNG PHÂN CÔNG & THỜI LƯỢNG DỰ KIẾN (`~XX phút XX giây`)** với 4 cột: *Người nói | Phụ trách | Thời lượng | Nội dung chính & Điểm bàn giao*.
- **Tiêu đề mỗi phần dùng `\large` để không rớt chữ lẻ sang dòng 2:**
  ```latex
  \section*{\large\sffamily\color{sp1blue} PHẦN 1: ... (Slide 1 $\to$ Slide 6 -- Người nói 1)}
  ```
- **Đồng bộ 1 màu duy nhất cho mỗi người nói** xuyên suốt toàn bộ đoạn phụ trách:
  - **Người nói 1:** Xanh dương (`sp1blue` `#0077B6`)
  - **Người nói 2:** Xanh lá (`sp2green` `#007838`)
  - **Người nói 3:** Cam (`sp3orange` `#C24E00`)
- **Phụ lục Hỏi đáp (tùy chọn):** Chỉ thêm khi cần chuẩn bị riêng bộ câu hỏi phản biện; nếu chuyển thể từ file nội dung có sẵn (như `.docx`) thì giữ trung thực đúng cấu trúc nội dung nguồn.

---

## 4. Cấu hình kỹ thuật LaTeX chuẩn (`xelatex`)

### 4.1. Khai báo tài liệu, Font & Header/Footer sạch cảnh báo
- **Cỡ chữ chuẩn `article`:** Dùng `\documentclass[10pt,a4paper]{article}` (chỉ dùng `10pt`, `11pt` hoặc `12pt`; **không dùng `10.5pt`** để tránh warning `Unused global option`).
- **Font Unicode tiếng Việt (`xelatex`):**
  ```latex
  \usepackage{fontspec}
  \setmainfont{Times New Roman}
  \setsansfont{Arial}
  \setmonofont{Consolas}[Scale=0.88]
  ```
- **Lề trang & `headheight`:** Bắt buộc khai báo `headheight=14pt` trong `geometry` để triệt tiêu hoàn toàn cảnh báo `Package fancyhdr Warning: \headheight is too small`:
  ```latex
  \usepackage[top=1.6cm,bottom=1.6cm,left=1.75cm,right=1.75cm,headheight=14pt]{geometry}
  ```
- **Tiêu đề đầu trang (`fancyhead`):** Dùng `\footnotesize\sffamily\color{mutedgray}` và giữ nội dung 2 bên ngắn gọn để không đè chữ giữa lề trái và lề phải.
- **Căn đều 2 bên và tắt thụt đầu dòng trong `tcolorbox`:** Luôn đặt `before upper={\justifying\setlength{\parindent}{0pt}\setlength{\parskip}{3.2pt}}`.

### 4.2. Bộ macro khung chuẩn (`slidebox`, `\lead`, `explainbox`)
```latex
\definecolor{uitnavy}{HTML}{1D2282}
\definecolor{sp1blue}{HTML}{0077B6}
\definecolor{sp2green}{HTML}{007838}
\definecolor{sp3orange}{HTML}{C24E00}
\definecolor{softbg}{HTML}{F4F6FB}
\definecolor{explainbg}{HTML}{F7F8FC}
\definecolor{leadbg}{HTML}{EEF7F3}
\definecolor{mutedgray}{HTML}{555B6E}

\newcommand{\cue}[1]{{\sffamily\itshape\color{mutedgray}[#1]}}
\newcommand{\coverbadge}{{\sffamily\scriptsize\bfseries\colorbox{sp1blue!14}{\textcolor{sp1blue}{TRANG MỞ PHẦN}}}}
\newcommand{\quickbadge}{{\sffamily\scriptsize\bfseries\colorbox{sp3orange!14}{\textcolor{sp3orange}{LƯỚT NHANH}}}}

\newcommand{\lead}[2]{%
  \par\vspace{3pt}%
  \begin{tcolorbox}[
    colback=leadbg, colframe=sp2green!55,
    boxrule=0.4pt, leftrule=2.5pt, arc=2pt,
    top=2.8pt, bottom=2.8pt, left=6.5pt, right=6.5pt,
    before skip=2pt, after skip=2pt,
    fontupper=\small\linespread{1.15}\selectfont,
    before upper={\justifying\setlength{\parindent}{0pt}}
  ]
    {\sffamily\bfseries\color{sp2green} $\Rightarrow$ #1:} #2
  \end{tcolorbox}%
}

\newtcolorbox{slidebox}[4][]{
  enhanced, breakable, colback=white, colframe=#2,
  boxrule=0.8pt, leftrule=3.5pt, arc=3pt,
  top=5pt, bottom=5pt, left=8pt, right=8pt,
  before skip=6.5pt, after skip=6.5pt,
  title={\sffamily\bfseries\small #3 \hfill {\scriptsize\normalfont #4}},
  colbacktitle=#2!10, coltitle=#2!90!black,
  fontupper=\normalsize\linespread{1.18}\selectfont,
  before upper={\justifying\setlength{\parindent}{0pt}\setlength{\parskip}{3.2pt}},
  #1
}

\newtcolorbox{explainbox}[1]{
  enhanced, breakable, colback=explainbg, colframe=uitnavy!40,
  boxrule=0.45pt, leftrule=2.4pt, arc=2pt,
  top=3.5pt, bottom=3.5pt, left=6.5pt, right=6.5pt,
  before skip=3.5pt, after skip=1pt,
  title={\sffamily\bfseries\footnotesize\color{uitnavy} Giải thích chi tiết \& Phiên âm cách đọc (#1)},
  colbacktitle=uitnavy!9,
  fontupper=\footnotesize\linespread{1.16}\selectfont,
  before upper={\justifying\setlength{\parindent}{0pt}\setlength{\parskip}{2pt}}
}
```

### 4.3. Bẫy ký tự LaTeX bắt buộc tránh
- Luôn thoát `&` thành `\&`, `#` thành `\#`, `%` thành `\%`, `_` thành `\_` ngoài môi trường toán học (đặc biệt trong `\cue{...}`, `\lead{...}`, tiêu đề `slidebox` và tên hàm code như `share\_weights=True`).
- Không để sót cú pháp Markdown (`*...*`, `**...**`) trong tệp `.tex` (dùng `\emph{...}` và `\textbf{...}`).
- Các công thức toán học luôn bọc trong `$ ... $` hoặc `\[ ... \]` để hiển thị chỉ số trên/dưới, phân số, dấu tổng $\sum$, căn bậc hai $\sqrt{\cdot}$ và tập hợp $\mathbb{R}, \mathcal{V}, \mathcal{E}, \mathcal{N}$ sắc nét.

---

## 5. Quy trình biên dịch, kiểm định & bàn giao

1. **Biên dịch 2 lượt bằng `xelatex`** (để cập nhật đầy đủ bookmark PDF và số trang):
   ```bash
   xelatex -interaction=nonstopmode script_thuyet_trinh.tex
   xelatex -interaction=nonstopmode script_thuyet_trinh.tex
   ```
2. **Kiểm định tự động trước khi bàn giao:**
   - Kiểm tra `.log`: **`0` Errors, `0` Warnings, `0` Overfull `\hbox`, `0` Overfull `\vbox`**.
   - Đếm tự động xác nhận **`Số lượng \begin{slidebox} == Số lượng \begin{explainbox} == Tổng số trang slide PDF`** (đủ 100% không thiếu trang nào).
   - Xuất ảnh kiểm tra trực quan trang đầu, trang nhiều công thức và trang cuối bằng `pdftoppm -png -r 120` để chắc chắn tiêu đề không rớt chữ lẻ, header không đè chữ, công thức sắc nét và khung ngắt trang tự nhiên.
3. **Đồng bộ & dọn dẹp:** Lưu sạch file tạm (`.aux`, `.log`, `.out`) khi đẩy lên Git; giữ đồng bộ `script.tex` và `script.pdf` mẫu để người khác tải về thấy ngay định dạng thực tế.
