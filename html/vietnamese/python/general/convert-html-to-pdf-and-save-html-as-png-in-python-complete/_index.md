---
category: general
date: 2026-11-30
description: Chuyển đổi HTML sang PDF bằng Python với một script đơn giản. Cũng học
  cách lưu HTML dưới dạng PNG và tạo PDF từ HTML nhanh chóng.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: vi
lastmod: 2026-11-30
og_description: Chuyển đổi HTML sang PDF bằng Python và lưu HTML dưới dạng PNG. Hãy
  làm theo hướng dẫn từng bước này để nhanh chóng tạo PDF và hình ảnh từ HTML.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Chuyển đổi HTML sang PDF và lưu HTML dưới dạng PNG – Hướng dẫn Python
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Convert HTML to PDF using Python with a simple script. Also learn how
    to save HTML as PNG and generate PDF from HTML quickly.
  headline: Convert HTML to PDF and save HTML as PNG in Python – complete guide
  type: TechArticle
tags:
- html conversion
- pdf generation
- image generation
title: Chuyển đổi HTML sang PDF và lưu HTML dưới dạng PNG trong Python – hướng dẫn
  đầy đủ
url: /vi/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Chuyển đổi HTML sang PDF và lưu HTML dưới dạng PNG trong Python – hướng dẫn đầy đủ

Nếu bạn cần **convert HTML to PDF** ngay lập tức, hướng dẫn này sẽ cho bạn một script Python sẵn sàng chạy để thực hiện điều đó. Ngoài ra, bạn sẽ thấy cách **save HTML as PNG** để có thể tạo hình ảnh từ cùng một tệp nguồn mà không rời khỏi codebase của mình.

Bạn sẽ đi qua quá trình cài đặt một wrapper nhẹ, cấu hình engine nền, và viết một vài dòng code để xử lý cả đầu ra PDF và PNG. Khi hoàn thành, bạn sẽ có thể **generate PDF from HTML** và **generate image from HTML** chỉ với một lời gọi hàm duy nhất.

## Yêu cầu trước

- Python 3.8 hoặc mới hơn đã được cài đặt
- Hiểu biết cơ bản về dòng lệnh
- Một tệp HTML bạn muốn chuyển đổi (ví dụ: `report.html`)

Không cần dịch vụ bên ngoài; mọi thứ chạy cục bộ.

## Bước 1: Cài đặt các thư viện cần thiết

Chúng ta sẽ sử dụng **pdfkit** để xuất PDF và **imgkit** để xuất PNG. Cả hai đều là các wrapper Python mỏng quanh các binary `wkhtmltopdf`/`wkhtmltoimage`, chúng render HTML bằng engine WebKit.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Tại sao chọn các công cụ này?**  
> `wkhtmltopdf` và `wkhtmltoimage` tạo ra kết quả pixel‑perfect vì chúng render trang giống như trình duyệt. Chúng cũng hỗ trợ CSS, JavaScript và các tính năng HTML5 hiện đại, làm cho chúng đáng tin cậy cho các tải công việc sản xuất.

## Bước 2: Xác minh vị trí binary

Các wrapper cần biết `wkhtmltopdf` và `wkhtmltoimage` executable nằm ở đâu. Trên hầu hết hệ thống, trình cài đặt đặt chúng vào `PATH`, nhưng bạn cũng có thể chỉ định đường dẫn cụ thể.

```python
import pdfkit
import imgkit
import os

# Detect the platform‑specific binary locations
if os.name == "nt":  # Windows
    WKHTMLTOPDF_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe"
    WKHTMLTOIMAGE_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltoimage.exe"
else:  # macOS / Linux
    WKHTMLTOPDF_PATH = "/usr/local/bin/wkhtmltopdf"
    WKHTMLTOIMAGE_PATH = "/usr/local/bin/wkhtmltoimage"

# Create configuration objects for pdfkit and imgkit
pdf_config = pdfkit.configuration(wkhtmltopdf=WKHTMLTOPDF_PATH)
img_config = imgkit.config(wkhtmltoimage=WKHTMLTOIMAGE_PATH)
```

> **Mẹo:** Nếu các binary đã có trong `PATH` của bạn, bạn có thể bỏ qua đường dẫn cụ thể và chỉ cần sử dụng `pdfkit.configuration()` mà không có đối số.

## Bước 3: Viết hàm chuyển đổi có thể tái sử dụng

Dưới đây là một hàm ngắn gọn nhận đường dẫn tệp HTML và tạo cả PDF và PNG. Nó minh họa **save HTML as PDF** và **save HTML as PNG** trong một lời gọi duy nhất.

```python
def convert_html(input_html: str, output_pdf: str, output_png: str) -> None:
    """
    Convert an HTML document to PDF and PNG.

    Args:
        input_html: Path to the source HTML file.
        output_pdf: Desired path for the generated PDF.
        output_png: Desired path for the generated PNG image.

    Raises:
        FileNotFoundError: If ``input_html`` does not exist.
        RuntimeError: If the conversion tools return a non‑zero exit code.
    """
    if not os.path.isfile(input_html):
        raise FileNotFoundError(f"HTML source not found: {input_html}")

    # 1️⃣ Save HTML as PDF
    pdf_options = {
        "enable-local-file-access": None,  # allow loading local CSS/JS
        "quiet": ""                         # suppress console output
    }
    try:
        pdfkit.from_file(input_html, output_pdf, options=pdf_options, configuration=pdf_config)
        print(f"✅ PDF saved to {output_pdf}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PDF: {e}")

    # 2️⃣ Save HTML as PNG
    png_options = {
        "format": "png",
        "quality": "100",
        "enable-local-file-access": None,
        "quiet": ""
    }
    try:
        imgkit.from_file(input_html, output_png, options=png_options, config=img_config)
        print(f"✅ PNG saved to {output_png}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PNG: {e}")
```

### Giải thích các phần chính

- **Kiểm tra tồn tại tệp** – ngăn ngừa lỗi im lặng khi đường dẫn HTML sai.
- `enable-local-file-access` – cần thiết khi HTML của bạn tham chiếu tới CSS hoặc hình ảnh cục bộ.
- **Các dictionary tùy chọn riêng biệt** – cho phép bạn kiểm soát chi tiết việc tạo PDF so với PNG.
- **Xử lý ngoại lệ** – hiển thị thông báo lỗi rõ ràng, điều này rất quan trọng cho việc gỡ lỗi trong các pipeline CI.

## Bước 4: Chạy script chuyển đổi

Tạo một script driver nhỏ (hoặc chạy tương tác) để chỉ tới tệp HTML và vị trí đầu ra mong muốn.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Khi bạn thực thi script:

```bash
python convert_html.py
```

bạn sẽ thấy:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Cả hai tệp sẽ xuất hiện trong thư mục đã chỉ định, sẵn sàng cho các xử lý tiếp theo (ví dụ: đính kèm email, lưu trữ lưu trữ, hoặc phục vụ web).

## Bước 5: Xác minh đầu ra (tùy chọn)

Bạn có thể nhanh chóng xác nhận kết quả bằng một vài kiểm tra Python:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Kích thước khác 0 cho thấy chuyển đổi thành công. Mở PDF bằng bất kỳ trình xem nào và PNG trong trình chỉnh sửa ảnh để đảm bảo bố cục khớp với HTML gốc.

## Trường hợp đặc biệt & Những lỗi thường gặp

| Situation                               | Solution                                                                                     |
|---------------------------------------- |----------------------------------------------------------------------------------------------|
| HTML sử dụng URL tương đối cho tài nguyên      | Chạy script từ thư mục chứa HTML, hoặc đặt `base_url` trong các tùy chọn.   |
| Các trang lớn gây tăng đột biến bộ nhớ         | Thêm tùy chọn `--javascript-delay` hoặc `--zoom` để kiểm soát việc render.                          |
| Phông chữ thiếu trên máy chủ             | Cài đặt các gói phông chữ cần thiết hoặc nhúng web fonts qua `<link>` trong HTML.            |
| Chuyển đổi thất bại với “exit status 1”   | Đảm bảo `enable-local-file-access` được bật; đồng thời kiểm tra các binary wkhtml có thể thực thi. |

## Mẹo chuyên nghiệp: Chuyển đổi hàng loạt

Nếu bạn cần **generate PDF from HTML** cho hàng chục tệp, hãy bao quanh lời gọi `convert_html` trong một vòng lặp:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Mẫu này mở rộng lên hàng nghìn tài liệu với ít thay đổi code.

## Kết luận

Bây giờ bạn có một phương pháp đáng tin cậy, đa nền tảng để **convert HTML to PDF** và **save HTML as PNG** bằng Python. Hàm `convert_html` duy nhất minh họa cả **save HTML as PDF** và **save HTML as PNG**, trong khi phần thiết lập xung quanh giải thích **generate PDF from HTML** và **generate image from HTML** một cách rõ ràng, có thể tái tạo.

Từ đây bạn có thể khám phá các chủ đề nâng cao như:

- Thêm header/footer vào PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Render trang với biểu đồ được điều khiển bởi JavaScript (`pdf_options["javascript-delay"]`)
- Song song hoá các công việc batch với `concurrent.futures`

Bạn có thể thoải mái thử nghiệm các tùy chọn khác nhau, nhúng CSS tùy chỉnh, hoặc tích hợp script vào dịch vụ web nhận payload HTML

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ code hoàn chỉnh với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Chuyển đổi HTML sang PDF trong Python – Hướng dẫn chi tiết từng bước](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [Cách lưu HTML dưới dạng PDF trong Python bằng Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [Cách chuyển đổi HTML sang PDF trong Python bằng Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}