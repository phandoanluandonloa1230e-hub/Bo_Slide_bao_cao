# QUY TẮC SOẠN KỊCH BẢN THUYẾT TRÌNH LATEX (`SCRIPT_THUYET_TRINH.pdf`)

Tài liệu tổng hợp toàn bộ quy chuẩn về **phong cách trình bày dễ hiểu cho người mới**, **mạch dẫn dắt giữa các slide**, **hộp giải thích chi tiết đủ 100% số trang**, **phân vai & kiểm soát thời lượng**, và **cấu hình LaTeX (`xelatex`) sạch lỗi** được đúc kết từ bản chuẩn `SCRIPT_THUYET_TRINH.pdf` (khớp 1–1 với bộ 25 slide `24730111_24730095_24730135.pdf` và báo cáo `main.pdf`).

---

## 1. Nguyên tắc cốt lõi & Phong cách truyền đạt

- **Tối ưu cho người nghe chưa biết gì:** Diễn đạt theo ngôn ngữ nói tự nhiên, ngắn gọn, thân thiện; mọi khái niệm học thuật đều gắn kèm ẩn dụ đời thường dễ hình dung (ví dụ: *chia tập Train/Val/Test* = *"sách giáo khoa / đề thi thử / đề thi thật"*; *quá làm mịn* = *"pha trộn màu nước quá nhiều lần"*; *Softmax* = *"chia 100% sự tập trung"*).
- **Bao phủ 100% nội dung trên slide — không bỏ sót:** Mọi chữ, con số, từng dòng trong bảng, biểu đồ, ví dụ tình huống, tên viết tắt đặc trưng, tài liệu tham khảo, **công thức và từng ký hiệu toán học** xuất hiện trên slide đều phải được thuyết trình thành lời rõ ràng.
- **Tham chiếu trung thực từ báo cáo gốc (`main.pdf`):** Khi cần diễn giải sâu hơn bản chất kỹ thuật, tham khảo trực tiếp báo cáo gốc; tuyệt đối không bịa đặt số liệu hay trích dẫn.
- **Kỷ luật thời lượng:** Giữ lời nói cô đọng để toàn bộ phần slide nằm gọn trong thời gian quy định (ví dụ ~14–15 phút cho 25 slide), luôn chừa sẵn quỹ thời gian cho phần **demo code** (~5 phút) và **Hỏi đáp** (10 phút).

---

## 2. Cấu trúc bắt buộc 3 tầng trên MỖI slide (Đủ `N/N` trang)

Kịch bản phải khớp **1–1 theo đúng số trang thực tế** của tệp PDF slide (bao gồm cả Trang bìa, tất cả các trang mở phần `\sectioncover`, các slide nội dung, Tài liệu tham khảo và Trang Cám ơn). Mỗi slide (`Slide 1` $\to$ `Slide N`) bắt buộc có đủ **3 tầng** sau:

1. **Tầng 1 — Lời thuyết trình chính (`slidebox`):**
   - Kèm chỉ dẫn thao tác ngắn gọn bằng `\cue{[Chỉ cột trái...]}` và nhãn nhịp độ `\quickbadge` (*LƯỚT NHANH*) hoặc `\coverbadge` (*TRANG MỞ PHẦN*) để người nói điều tiết tốc độ.
   - Đọc/giải thích mượt mà mọi công thức và ký hiệu xuất hiện trên trang.
2. **Tầng 2 — Hộp dẫn dắt chuyển slide (`\lead{Dẫn sang Slide X}{...}`):**
   - Nằm ngay cuối phần lời nói của mỗi slide (nền xanh lá nhạt `leadbg`, viền trái `sp2green`).
   - Đặt một câu hỏi mở hoặc cầu nối nhân–quả tự nhiên nối thẳng sang slide tiếp theo (*Slide trước đặt vấn đề $\to$ Slide sau trả lời*), giúp người nghe không bao giờ bị "khựng" khi chuyển trang.
   - Tại **slide cuối cùng (Trang Cám ơn)**: dùng `\lead` để cám ơn phần slide và **giới thiệu rõ tên thành viên tiếp theo lên thuyết trình chi tiết phần code** mà nhóm đã chạy (hoặc chuyển sang phần Hỏi đáp nếu không có demo code).
3. **Tầng 3 — Hộp giải thích chi tiết (`\begin{explainbox}{Slide X}`):**
   - **BẮT BUỘC có mặt ở 100% số trang (`Slide 1` đến `Slide N`, không được thiếu bất kỳ trang nào).**
   - Nằm ngay bên dưới hộp dẫn dắt (nền xanh tím nhạt `explainbg`, viền trái `uitnavy`).
   - Giải thích chi tiết nhưng dễ hiểu toàn bộ **cụm từ chuyên ngành, từ viết tắt, ký hiệu toán học, công thức, cách tính tỷ lệ `%` / hệ số `lần`, và đơn vị đo** xuất hiện trên đúng slide đó (ví dụ: `y=0/1`, `[0, 1]`, `H/L`, `ISR`, `RD`, `EXT`, `RL`, `PP1`, `BST`, `MNR`, `ETG`, `R-U-R/R-T-R/R-S-R`, $\mathcal{V}$, $\mathcal{E}$, $\mathbf{h}_i^{(l-1)}$, $\mathcal{N}(i)$, $\mathbf{m}_{j\to i}^{(l)}$, $\mathbf{W}$, $\|$, $\mathbf{a}^\top$, $e_{ij}$, $\alpha_{ij}$, $\exp$, $\sum$, $\sigma$, $O(|\mathcal{V}|FF' + |\mathcal{E}|F')$, $\hat{p}_i$, $\tau^*$, $\mathbf{W}_l = \mathbf{W}_r$, $w_1=w_0=1$, $L_2=10^{-4}$, $\alpha^{(2)}$, $\alpha_{ii}$, `TP/FP/FN`, `ROC-AUC`, `PR-AUC`, `Macro-F1`, `GMean`, đơn vị `sao`, `ngày`, `cạnh/nút`, `s`, thang `0 → 1`).

---

## 3. Phân vai người nói, Đồng bộ màu & Bảng tổng quan

- **Trang 1 mở đầu tài liệu** gồm: Tiêu đề tài liệu, thông tin môn học/GVHD/nhóm sinh viên (**đồng bộ chính xác thứ tự họ tên và MSSV với Trang bìa slide**), hộp tóm tắt nguyên tắc sử dụng, và **Bảng phân vai & Thời lượng** (cột: *Người nói | Phụ trách | Thời lượng | Mạch nội dung & Điểm chuyển lời*, kèm cả dòng *Demo Code* nếu có).
- **Đồng bộ 1 màu duy nhất cho mỗi người nói** xuyên suốt toàn bộ đoạn slide phụ trách để khi cầm tài liệu nhìn vào biết ngay phần của mình:
  - **Người nói 1:** Xanh dương (`sp1blue` `#0077B6`)
  - **Người nói 2:** Xanh lá (`sp2green` `#007838`)
  - **Người nói 3:** Cam (`sp3orange` `#C24E00`)
- **Phụ lục cuối tài liệu — Gợi ý trả lời nhanh khi Hỏi đáp:** Tổng hợp 5–6 câu hỏi phản biện trọng tâm nhất, trả lời súc tích trong 2–3 câu kèm số liệu thực chứng từ báo cáo.

---

## 4. Cấu hình kỹ thuật LaTeX chuẩn (`xelatex`)

### 4.1. Khai báo tài liệu, Font & Header/Footer sạch cảnh báo
- **Cỡ chữ chuẩn `article`:** Dùng `\documentclass[10pt,a4paper]{article}` (chỉ dùng `10pt`, `11pt` hoặc `12pt`; **không dùng `10.5pt`** để tránh cảnh báo `Unused global option`).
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
- **Tiêu đề đầu trang (`fancyhead`):** Dùng `\footnotesize\sffamily\color{mutedgray}` và giữ nội dung 2 bên ngắn gọn để tuyệt đối không đè chữ giữa lề trái và lề phải.
- **Căn đều 2 bên nhưng không thụt đầu dòng trong khung `tcolorbox`:** Luôn đặt `before upper={\justifying\setlength{\parindent}{0pt}\setlength{\parskip}{3.2pt}}` để mọi đoạn văn thẳng mép trái–phải mà không bị thụt đầu dòng lẻ.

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
  fontupper=\normalsize\linespread{1.17}\selectfont,
  before upper={\justifying\setlength{\parindent}{0pt}\setlength{\parskip}{3.2pt}},
  #1
}

\newtcolorbox{explainbox}[1]{
  enhanced, breakable, colback=explainbg, colframe=uitnavy!40,
  boxrule=0.45pt, leftrule=2.4pt, arc=2pt,
  top=3.5pt, bottom=3.5pt, left=6.5pt, right=6.5pt,
  before skip=3.5pt, after skip=1pt,
  title={\sffamily\bfseries\footnotesize\color{uitnavy} Giải thích chi tiết từ ngữ, ký hiệu, công thức \& đơn vị -- #1},
  colbacktitle=uitnavy!9,
  fontupper=\footnotesize\linespread{1.16}\selectfont,
  before upper={\justifying\setlength{\parindent}{0pt}\setlength{\parskip}{2pt}}
}
```

### 4.3. Bẫy ký tự LaTeX bắt buộc tránh
- Luôn thoát ký tự `&` thành `\&` trong `\cue{...}`, `\lead{...}`, tiêu đề `slidebox` và mọi đoạn văn bản (nếu quên sẽ báo lỗi `Misplaced alignment tab character &`).
- Không để sót cú pháp Markdown như `*...*` hay `**...**` trong tệp `.tex` (phải dùng `\emph{...}` và `\textbf{...}`).
- Với các tiêu đề dài trên thanh `slidebox`, đặt phần thời lượng bên phải ở cỡ `\scriptsize\normalfont` để thanh tiêu đề gọn trên 1 dòng.

---

## 5. Quy trình biên dịch, kiểm định & đồng bộ tệp

1. **Biên dịch 2 lượt bằng `xelatex`** (để cập nhật đầy đủ bookmark PDF và số trang):
   ```bash
   xelatex -interaction=nonstopmode script_thuyet_trinh.tex
   xelatex -interaction=nonstopmode script_thuyet_trinh.tex
   ```
2. **Kiểm định tự động trước khi bàn giao:**
   - Kiểm tra `.log`: **`0` Errors, `0` Warnings, `0` Overfull `\hbox`, `0` Overfull `\vbox`**.
   - Đếm tự động xác nhận **`Số lượng \begin{slidebox} == Số lượng \begin{explainbox} == Tổng số trang slide PDF`** (không thiếu bất kỳ slide nào).
   - Xuất ảnh kiểm tra trực quan trang đầu, trang nhiều công thức và trang cuối bằng `pdftoppm -png -r 120` để chắc chắn header không đè chữ, công thức sắc nét và khung ngắt trang tự nhiên.
3. **Đồng bộ song song 3 tệp:** Luôn giữ đồng nhất nội dung giữa `script_thuyet_trinh.tex` (mã nguồn), `script_thuyet_trinh.pdf` (bản in/đọc) và `script_thuyet_trinh.md` (bản chữ dễ chỉnh nhanh).
