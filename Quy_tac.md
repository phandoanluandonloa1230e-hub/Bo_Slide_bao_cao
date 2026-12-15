# QUY TẮC CHUẨN HÓA SLIDE BÁO CÁO / BẢO VỆ LATEX BEAMER (UIT)

Tài liệu tổng hợp đầy đủ các quy chuẩn về **kỹ thuật biên dịch**, **hình thức thẩm mỹ (Bright Academic Theme)**, **cân đối bố cục**, **căn lề**, **bảng biểu**, **đồ thị** và **nội dung** được đúc kết và kiểm chứng thực tế từ bộ slide chuẩn (`24730111_24730095_24730135.pdf` / `refs/slides.tex`) để áp dụng thống nhất cho các lần soạn slide LaTeX Beamer tiếp theo.

---

## 1. Cấu hình kỹ thuật, Font chữ & Quy trình biên dịch

- **Khổ khung & Cỡ chữ gốc:** `16:9`, `10pt` (`\documentclass[aspectratio=169,10pt]{beamer}`).
- **Font tiếng Việt chuẩn cho `pdflatex`:**
  ```latex
  \usepackage[utf8]{inputenc}
  \usepackage[T1,T5]{fontenc}
  \usepackage{helvet}
  \renewcommand{\familydefault}{\sfdefault}
  ```
  - *Mẹo ký tự Latin đặc biệt (như `Veličković`, `Liò`):* Khai báo `\newcommand{\tOne}[1]{{\fontencoding{T1}\selectfont #1}}` để hiển thị chuẩn xác khi đang dùng bảng mã tiếng Việt `T5`.
- **Các gói bắt buộc:** `graphicx`, `amsmath`, `amssymb`, `mathtools`, `booktabs`, `array`, `colortbl`, `ragged2e`, `etoolbox`, `tikz` (`arrows.meta,positioning,calc,shadows`), `\usepackage[most]{tcolorbox}`, `\usepackage[open,openlevel=1]{bookmark}`.
- **Quy trình biên dịch chuẩn (3 lượt `pdflatex`):**
  ```bash
  pdflatex -interaction=nonstopmode slides.tex
  pdflatex -interaction=nonstopmode slides.tex
  pdflatex -interaction=nonstopmode slides.tex
  ```
  - *Lưu ý quan trọng:* Khi thay đổi cỡ chữ hoặc chiều cao thẻ dùng `equal height group`, cần **xóa tệp `.aux` cũ** trước khi chạy 3 lượt `pdflatex` để `tcolorbox` không bị giữ lại chiều cao lớn cũ.
- **Tiêu chuẩn nghiệm thu bắt buộc:**
  - Kiểm tra tệp `.log`: **`0` Errors, `0` Warnings, `0` Overfull `\hbox`, `0` Overfull `\vbox`**.
  - Xuất ảnh từng trang PDF (ví dụ bằng `pdftoppm -png -r 130 slides.pdf preview/slide`) để rà soát trực quan 100% các trang: không tràn khung, không đè chữ, không lấn chân trang.

---

## 2. Bảng màu sáng chuẩn (Bright Academic Palette)

- **Nền slide:** Trắng tinh (`#FFFFFF`), tuyệt đối không dùng nền tối.
- **Hệ màu chính & Màu nhấn:**
  - `royal` (`RGB(38, 48, 168)` / `#2630A8`): Thanh tiêu đề đầu slide (`frametitle`), nửa trên trang bìa/cảm ơn, tiêu đề trang chuyển mục.
  - `deepindigo` (`RGB(29, 34, 130)` / `#1D2282`): Viền/tiêu đề `indigocard`, ô trái/phải chân trang, dấu chấm đầu dòng cấp 1.
  - `brightemerald` (`RGB(0, 153, 102)` / `#009966`): Dải phân cách trang bìa/cảm ơn, thanh gạch chân trang chuyển mục.
  - `mintgreen` (`RGB(0, 120, 56)` / `#007838`): Viền/tiêu đề `mintcard`, màu nhấn kết quả nổi bật (`\HL`).
  - `crimsonred` (`RGB(188, 0, 0)` / `#BC0000`): Viền/tiêu đề `redcard`, màu nhấn hạn chế/cảnh báo (`\con`).
  - `skyaccent` (`RGB(0, 119, 182)` / `#0077B6`): Màu nhấn con số/ưu điểm (`\pos`), dấu đầu dòng cấp 2.
  - `amberaccent` (`RGB(210, 110, 0)` / `#D26E00`): Màu nhấn khối kiểm tra/đánh giá.
  - `softgray` (`RGB(110, 115, 130)` / `#6E7382`): Chú thích mờ (`\muted`), MSSV, địa điểm/năm.
- **Màu nền pastel thẻ & tô dòng bảng:**
  - Nền thẻ: `lightindigo` (`#EEF0F8`), `lightmint` (`#EAF4EE`), `lightrose` (`#FAEEEE`).
  - Tô dòng bảng: `rowmint` (`#DDF2EA` — dòng kết quả chính), `rowsky` (`#E4F2FC` — dòng tổng kết/chênh lệch), `rowamber` (`#FDF2DF` — dòng cảnh báo/đồng nhất).

---

## 3. Thanh tiêu đề đầu slide (`frametitle`) & Chân trang (`footline`)

- **Căn giữa theo chiều dọc trong khung xanh đậm (`royal`):**
  - Không để chữ tiêu đề bị lệch xuống mép dưới của thanh xanh đậm. Sử dụng `\vbox` có `\vfil` trên–dưới kèm `\strut` để khóa chính giữa dọc trên mọi slide:
  ```latex
  \setbeamertemplate{frametitle}{%
    \nointerlineskip%
    \begin{beamercolorbox}[wd=\paperwidth,ht=1.02cm,dp=0pt,leftskip=0.45cm,rightskip=0.30cm]{frametitle}%
      \vbox to 1.02cm{%
        \vfil%
        \hbox{\usebeamerfont{frametitle}\bfseries\fontsize{11.5}{13.5}\selectfont\strut\insertframetitle}%
        \vfil%
      }%
    \end{beamercolorbox}%
  }
  ```
- **Đồng nhất 1 loại chữ in đậm ở mọi tiêu đề:**
  - Tuyệt đối **không dùng `\texttt{...}`** trong tiêu đề đầu slide (`\begin{frame}{...}`), dòng tên môn học trên trang bìa, hay thanh tiêu đề của thẻ `tcolorbox` — tránh tình trạng chữ lúc đậm lúc mảnh không đồng đều.
- **Đánh số đề mục:** Gắn số hiệu tiểu mục (`1.1.`, `1.2.`, `2.1.`, ...) ở đầu tiêu đề mỗi slide bám sát cấu trúc báo cáo gốc và cây bookmark PDF.
- **Chân trang 3 ô (`deepindigo | royal | deepindigo`):**
  - Trái (`.36\paperwidth`): `<Mã lớp> -- Đề tài <X> (UIT)` (ghi ngắn gọn, bỏ từ thừa như `Nhóm` nếu không cần).
  - Giữa (`.42\paperwidth`): `<Tên đề tài rút gọn>`.
  - Phải (`.22\paperwidth`): `TP. HCM, <Năm>` kèm `<trang> / <tổng>`.

---

## 4. Trang bìa, Trang chuyển chương & Trang Cảm ơn

- **Trang bìa & Trang Cảm ơn (bố cục 2 tầng):**
  - Nửa trên (`56%`–`58%` chiều cao): Nền `royal` (`#2630A8`), chữ trắng in đậm, watermark đồ thị mờ (`opacity=0.13–0.16`) bên góc phải, dải phân cách xanh ngọc `brightemerald` (`#009966`).
  - **Tiêu đề chính đề tài trên trang bìa:** Viết **IN HOA toàn bộ**, cỡ chữ nổi bật nhưng **cân đối hài hòa** với dòng tên môn học phía trên và phụ đề phía dưới (ví dụ `\fontsize{13.8}{19.5}\selectfont\bfseries` cho tiêu đề 2 dòng cân đối; không quá khổng lồ và không để rớt lẻ 1 từ sang dòng mới).
  - Dòng tên môn học / mã lớp trên trang bìa phải cùng font và cùng độ đậm toàn dòng (không bọc mã lớp trong `\texttt{...}`).
  - Nửa dưới (`42%`–`44%` chiều cao): Nền trắng chia 2 cột `NHÓM SINH VIÊN THỰC HIỆN` (trái) và `GIẢNG VIÊN HƯỚNG DẪN` (phải).
  - **Căn thẳng cùng đường cơ sở & đồng bộ thành viên:** Bắt buộc dùng `anchor=base west` cho tất cả các node chữ ở nửa dưới để hai cột trái–phải thẳng tắp trên cùng một đường baseline bất kể dấu tiếng Việt trên/dưới; đồng bộ chính xác thứ tự họ tên và MSSV thành viên giữa Trang bìa và Trang Cảm ơn.
- **Trang tiêu đề / chuyển chương (`\sectioncover`) đứng trước mỗi mục/chương (`01`, `02`, ...):**
  - **Tách biệt tông màu với Trang bìa chính:** Nửa trên (`40%` chiều cao) dùng nền **xanh dương sáng (`skyaccent #0077B6`)**, dải phân cách `brightemerald` (`#009966`), **không ghi chữ `PHẦN 1`..`PHẦN 5`** và **không đặt hình minh họa 5 vòng tròn mờ** ở góc phải.
  - **Ô số chương `01`, `02`, ... trong suốt hài hòa:** Dùng phong cách kính mờ (`fill=white, fill opacity=0.18, draw=white!65, draw opacity=0.75, line width=1.1pt, text=white, text opacity=1`) nổi bật nhẹ nhàng trên nền `skyaccent`.
  - **Tiêu đề chương:** Chữ trắng in đậm cỡ `\fontsize{18.5}{23.5}\selectfont\bfseries`, ngắt dòng gọn không rớt lẻ từ.
  - **Nửa dưới không kẻ khung (`frameless`), theo đúng định dạng `GIẢNG VIÊN HƯỚNG DẪN` của trang bìa:**
    - Tiêu đề `NỘI DUNG CHÍNH` in đậm `\small\bfseries`, màu `brightemerald`, kèm đường kẻ mảnh `brightemerald!45` ngay bên dưới.
    - Danh sách tiểu mục bên dưới **bỏ hoàn toàn dấu chấm tròn đầu dòng** (`\setbeamertemplate{itemize item}{}`, `\setlength{\leftmargini}{0pt}`), căn thẳng lề trái dưới `NỘI DUNG CHÍNH`, số tiểu mục in đậm màu `skyaccent` (`\pos{1.1.}`...), **đồng nhất 100% cùng một font chữ** (không dùng `\texttt{...}` trong danh sách mục lục chương) và thống nhất khoảng cách dòng (`\itemsep=5pt`).
    - *Mẹo kỹ thuật LaTeX:* Đặt danh sách tiểu mục **bên ngoài** `tikzpicture[remember picture, overlay]` và nhớ thêm `\par` ngay sau `\end{tikzpicture}` trước `\vspace*{...}` để không bị trượt tọa độ.
    - **Khớp chính xác nội dung chương & không liệt kê trang Cảm ơn:** Tên các mục trong danh sách `NỘI DUNG CHÍNH` phải khớp chính xác với tiêu đề các slide nội dung của chương đó (ví dụ `5.3. Tài liệu tham khảo`), **không** đưa `Lời cám ơn` thành một tiểu mục đánh số trong trang chuyển chương cuối.
    - **Rà soát lại tham chiếu `(Slide X)` sau khi chèn trang chuyển chương:** Khi thêm các trang `\sectioncover` làm dịch chuyển số trang tổng thể, bắt buộc kiểm tra và cập nhật mọi tham chiếu nội bộ dạng `(Slide X)` trong toàn bộ file `.tex` cho khớp đúng số trang thực tế trên bản PDF cuối cùng.
    - Gắn `\pdfbookmark[1]{...}{secN}` trực tiếp trên trang tiêu đề chương.

---

## 5. Căn đều hai bên (`Justified`) cho toàn bộ nội dung trong ô

- **Quy tắc bắt buộc:** Mọi nội dung văn bản nằm bên trong ô thẻ (`tcolorbox`: đoạn văn, `itemize`, `enumerate`, danh mục tài liệu tham khảo) đều phải **căn đều hai bên (`justified`)** thẳng tắp cả mép trái lẫn mép phải. Ngoại lệ: tiêu đề đầu slide (`1.1.`, `1.2.`, ...) và thanh tiêu đề của thẻ (`halign title=flush left`) vẫn căn trái.
- **Cấu hình chuẩn (khắc phục việc Beamer tự ép căn trái trong `itemize`/`enumerate`):**
  ```latex
  \usepackage{ragged2e}
  \usepackage{etoolbox}
  \makeatletter
  \apptocmd{\@listi}{\justifying\emergencystretch=2em}{}{}
  \apptocmd{\@listii}{\justifying\emergencystretch=2em}{}{}
  \makeatother
  \addtobeamertemplate{itemize/enumerate body begin}{}{\justifying\emergencystretch=2em}
  \addtobeamertemplate{itemize/enumerate subbody begin}{}{\justifying\emergencystretch=2em}
  \addtobeamertemplate{itemize item}{}{\justifying}
  \addtobeamertemplate{enumerate item}{}{\justifying}
  ```
  Và trong định nghĩa `indigocard`, `mintcard`, `redcard`:
  ```latex
  halign title=flush left, halign=justify,
  before upper={\justifying\let\raggedright\justifying\emergencystretch=1.5em},
  ```

---

## 6. Đồng bộ kích thước khung, Căn khít mép ngoài & Lấp đầy hợp lý

- **Các ô song song / lưới 2×2 phải bằng nhau tuyệt đối cả chiều rộng lẫn chiều cao:**
  - Bố cục 2 cột cạnh nhau luôn chia đều `0.485\textwidth` mỗi cột (tránh lệch tỷ lệ như `0.44` vs `0.53` hay `0.52` vs `0.45`).
  - Dùng `equal height group=<nhóm>` hoặc cố định `height=<X>cm` khi cần đồng bộ chính xác 4 ô trong lưới 2×2 hoặc khóa chiều cao tuyệt đối giữa 2 thẻ.
  - Khi slide có hàng trên (biểu đồ + bảng) và hàng dưới (2 thẻ nhận xét), tách riêng hàng dưới thành một khối `columns` độc lập (`0.485\textwidth` × 2 + `equal height group`) để 2 thẻ dưới bằng nhau và nằm cùng một hàng ngang.
- **Thanh tiêu đề màu đậm của 2 thẻ cạnh nhau phải to rõ và bằng nhau về kích thước:**
  - Không thu nhỏ cỡ chữ tiêu đề thẻ quá mức chỉ để ép thành 1 dòng; giữ cỡ chữ tiêu đề thẻ to rõ (`\bfseries\small` trở lên) và không dùng `\texttt{...}` bên trong tiêu đề thẻ để đảm bảo đồng nhất 1 font in đậm.
  - Khi hai thẻ cạnh nhau có tiêu đề dài ngắn khác nhau (1 dòng vs 2 dòng), bọc cả hai tiêu đề bằng `\parbox[c][2.25\baselineskip][c]{\linewidth}{\raggedright ...}` để hai thanh tiêu đề màu đậm luôn cao bằng nhau tuyệt đối và căn giữa dọc.
- **Không để dòng chữ lẻ loi lòi ra ngoài lưới khung:**
  - Nếu có dòng tiêu đề phụ hoặc dòng nhận xét đi kèm lưới 2×2, đưa vào một thanh tổng kết toàn chiều ngang (`\textwidth`, nền pastel nhẹ) chạy đều phía dưới lưới 2×2 để toàn trang đối xứng hoàn toàn.
- **Đồng nhất kích thước các ô trong sơ đồ TikZ:**
  - Mọi ô trong cùng một lưu đồ ngang (4 ô, 5 ô, 6 ô) phải dùng chung một style cơ sở với cùng `text width` và cùng `minimum height` để toàn bộ các ô bằng nhau tuyệt đối.
- **Căn khít hai mép ngoài cùng trái–phải giữa phần trên và phần dưới:**
  - Mọi sơ đồ TikZ và bảng nằm trên/dưới dãy thẻ đều đặt đúng `100%` bề rộng bằng `\noindent\resizebox{\textwidth}{!}{...}`.
  - Với sơ đồ TikZ có `drop shadow`, thêm lệnh đặt lại khung bao theo đúng 2 nút đầu–cuối để không bị hụt mép phải do phần bóng đổ:
    ```latex
    \pgfresetboundingbox
    \path[use as bounding box] ([xshift=-0.6pt,yshift=-2.5pt]first.south west)
                               rectangle ([xshift=0.6pt,yshift=0.6pt]last.north east);
    ```
- **Không để nhiều khoảng trống thừa trên các slide ít chữ:**
  - Với slide có lưu đồ/thanh tỷ lệ + 2 thẻ ngắn, chủ động tăng chiều cao ô TikZ (`1.45cm`–`1.75cm`), nâng cỡ chữ thẻ lên `\small` và tăng padding (`top=6pt, bottom=6pt`) để nội dung đầy đặn, cân giữa khung hình và dễ đọc từ xa.

---

## 7. Quy tắc Bảng biểu & Đồ thị / Hình ảnh

- **Bảng có tô màu dòng (`\rowcolor`):**
  - **Không dùng `@{}`** ở hai đầu định nghĩa cột `tabular` (viết `\begin{tabular}{l c c ...}` thay vì `{@{}l c c ...@{}}`). Điều này đảm bảo dải màu `\rowcolor` khớp chính xác bằng đúng chiều dài đường kẻ đen (`\toprule`, `\midrule`, `\bottomrule`) và bằng đúng bề rộng thẻ phía trên/dưới, không bị dư hai đầu.
- **Cân bằng dọc cho slide có bảng lớn + 2 thẻ dưới:**
  - Giữ `\arraystretch` gọn (`1.10`–`1.15`), cỡ chữ bảng vừa phải (`\scriptsize` hoặc `\footnotesize`) và căn khoảng cách trên–dưới đều nhau để hàng thẻ dưới không bị lồi sát thanh chân trang.
- **Phóng to tối đa đồ thị/hình ảnh nhưng không tràn khung:**
  - Với hình ngang tỷ lệ rộng (ví dụ 2 đồ thị ghép ngang tỷ lệ `~2:1`), đưa khối mô tả thành một thẻ 2 cột gọn ở phía trên và dành trọn bề ngang phía dưới cho đồ thị.
  - Kiểm tra biên trắng thừa của ảnh gốc (ví dụ bằng Python PIL `getbbox()`) và cắt gọn bằng `trim=<l> <b> <r> <t>, clip` khi cần để đồ thị lớn nhất có thể mà vẫn chừa đủ chỗ cho dòng chú thích và chân trang.
  - Thiết lập `\graphicspath{{../figures/}{../latex-report/figures/}{figures/}}` để biên dịch linh hoạt ở nhiều vị trí thư mục.

---

## 8. Quy tắc Biên tập & Trung thực Nội dung

- **Giữ nguyên nội dung khi chuẩn hóa lại slide có sẵn:** Khi yêu cầu chỉ chỉnh hình thức/cân đối, phải giữ nguyên 100% nội dung, số liệu, công thức, trích dẫn và tổng số slide (đảm bảo khớp với script thuyết trình).
- **Trình bày súc tích, song ngữ chuẩn xác:** Gạch ý ngắn gọn, giữ thuật ngữ tiếng Anh chuyên ngành phổ biến; không chép đoạn văn xuôi dài.
- **Trung thực tuyệt đối:** Mọi số liệu, bảng biểu, hình vẽ phải khớp 100% với báo cáo gốc, tuyệt đối không bịa đặt số liệu hay tài liệu tham khảo.
