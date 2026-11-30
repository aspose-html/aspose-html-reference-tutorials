---
category: general
date: 2026-11-30
description: Học cách tạo tài liệu SVG, đặt màu tô cho SVG, và lưu tệp SVG trong Python
  để xuất logo dưới dạng SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: vi
lastmod: 2026-11-30
og_description: Tạo tài liệu SVG bằng Python, đặt màu nền cho SVG và lưu tệp SVG để
  xuất logo dưới dạng SVG trong vài bước đơn giản.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Tạo tài liệu SVG trong Python – hướng dẫn từng bước
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create SVG document, set fill color SVG, and save SVG
    file in Python to export a logo as SVG.
  headline: How to create SVG document and export a logo with Python
  type: TechArticle
tags:
- SVG
- Python
- graphics
title: Cách tạo tài liệu SVG và xuất logo bằng Python
url: /vi/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tạo tài liệu SVG và xuất logo bằng Python

Nếu bạn cần **create SVG document** một cách lập trình, hướng dẫn này sẽ chỉ cho bạn cách thực hiện. Bạn sẽ thấy cách **set fill color SVG**, thêm các hình dạng cơ bản, và **save SVG file** để bạn có thể **export logo as SVG** cho việc sử dụng trên web hoặc in ấn.

Việc tạo đồ họa vector một cách tự động loại bỏ nhu cầu sử dụng các công cụ thiết kế thủ công. Khi kết thúc hướng dẫn này, bạn sẽ có một hàm Python có thể tái sử dụng, tạo ra một logo SVG sạch sẽ với bất kỳ kích thước nào bạn chọn.

## Yêu cầu trước

Trước khi bắt đầu, hãy chắc chắn rằng bạn đã có:

* Python 3.8+ đã được cài đặt  
* Thư viện `svgwrite` (`pip install svgwrite`) – một thư viện tạo SVG nhẹ  
* Kiến thức cơ bản về hàm Python và đường dẫn tệp  

Không cần phụ thuộc hệ thống bổ sung.

## Bước 1: Tạo tài liệu SVG với svgwrite

Bước đầu tiên là khởi tạo một đối tượng `svgwrite.Drawing`. Đối tượng này đại diện cho toàn bộ tệp SVG và cung cấp cho bạn các phương thức để thêm hình dạng, văn bản và các phần tử vector khác.

```python
import svgwrite
from pathlib import Path

def create_svg_document(filename: str, size: tuple[int, int] = (200, 200)) -> svgwrite.Drawing:
    """
    Returns a new SVG document ready for drawing.

    Args:
        filename: Path where the SVG will be saved.
        size: Width and height of the canvas in pixels.

    Returns:
        An svgwrite.Drawing instance.
    """
    # The `profile='tiny'` flag keeps the output lightweight for logos.
    dwg = svgwrite.Drawing(filename=filename, size=size, profile='tiny')
    return dwg
```

*​Tại sao điều này quan trọng*: Khởi tạo tài liệu tách biệt ngữ cảnh vẽ, cho phép bạn tái sử dụng cùng một hàm cho nhiều logo hoặc biểu tượng mà không cần định nghĩa lại mã boilerplate.

## Bước 2: Đặt fill color SVG và thêm các hình dạng

Một logo thường bao gồm các hình dạng hình học đơn giản. Dưới đây chúng ta vẽ một vòng tròn màu xanh và một hình chữ nhật màu trắng, minh họa **set fill color SVG** cho mỗi phần tử.

```python
def add_logo_elements(dwg: svgwrite.Drawing) -> None:
    """
    Draws a sample logo consisting of a circle and a rectangle.

    The circle uses a custom fill color, while the rectangle uses the default (none).
    """
    # Center the circle in the canvas
    circle = dwg.circle(center=('50%', '50%'), r=60)
    # set fill color SVG – blue with 80% opacity
    circle.fill(color='#1E90FF', opacity=0.8)
    dwg.add(circle)

    # Add a white rectangle on top of the circle
    rect = dwg.rect(insert=('30%', '30%'), size=('40%', '40%'))
    rect.fill(color='white')
    dwg.add(rect)
```

*​Tại sao điều này quan trọng*: Việc đặt màu fill một cách rõ ràng đảm bảo việc hiển thị nhất quán trên các trình duyệt và trình chỉnh sửa vector. Phương thức `fill` chấp nhận bất kỳ chuỗi màu CSS nào, cho phép bạn khớp chính xác bảng màu thương hiệu.

## Bước 3: Lưu tệp SVG vào đĩa

Sau khi xây dựng đồ họa, bạn cần **save SVG file** để nó có thể được sử dụng bởi các trình duyệt, công cụ thiết kế, hoặc quy trình CI.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

Phương thức `svgwrite.Drawing.save()` ghi một tệp `.svg` được mã hoá UTF‑8. Vì tên tệp đã được cung cấp khi tài liệu được tạo, vị trí đầu ra là xác định.

## Ví dụ đầy đủ: Export logo as SVG

Kết hợp các phần lại với nhau cho bạn một hàm có thể gọi được duy nhất, **export logo as SVG** chỉ với một dòng lệnh.

```python
def export_logo_as_svg(output_dir: Path, filename: str = "logo.svg") -> Path:
    """
    Generates a simple logo and saves it as an SVG file.

    Returns the path to the created file.
    """
    output_path = output_dir / filename
    dwg = create_svg_document(str(output_path))
    add_logo_elements(dwg)
    save_svg(dwg)
    return output_path

# ------------------------------------------------------------------
# Usage example
if __name__ == "__main__":
    # Choose a directory where you have write permission
    target_dir = Path.cwd() / "generated_svgs"
    target_dir.mkdir(parents=True, exist_ok=True)

    svg_path = export_logo_as_svg(target_dir)
    print(f"✅ SVG logo created at: {svg_path.resolve()}")
```

### Kết quả mong đợi

Chạy script sẽ tạo ra một tệp `generated_svgs/logo.svg` với nội dung tương tự như:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Mở tệp trong trình duyệt sẽ hiển thị một vòng tròn màu xanh với một hình vuông màu trắng phủ lên—đúng là logo chúng ta đã lập trình.

![Diagram showing a created SVG document with a logo](logo-preview.svg){alt="Sơ đồ hiển thị tài liệu SVG đã tạo với một logo"}

## Các biến thể phổ biến và trường hợp đặc biệt

| Tình huống | Cách điều chỉnh mã |
|-----------|-----------------------|
| **Kích thước canvas khác** | Gửi một tuple `size` tùy chỉnh vào `create_svg_document`, ví dụ `(400, 400)`. |
| **Nhiều màu** | Gọi `element.fill(color='…')` cho mỗi hình; bạn cũng có thể sử dụng gradient qua `svgwrite.gradients`. |
| **Nền trong suốt** | Bỏ qua bất kỳ `fill` nào trên phần tử gốc `<svg>`; mặc định là trong suốt. |
| **Nhúng văn bản** | Sử dụng `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Tạo hàng loạt** | Lặp qua danh sách tên tệp và gọi `export_logo_as_svg` cho mỗi tệp, tái sử dụng cùng logic vẽ. |

**Mẹo chuyên nghiệp:** Khi tạo nhiều SVG trong một pipeline CI, đặt `profile='tiny'` để giữ kích thước tệp dưới 5 KB, giúp tăng tốc xử lý ở các bước tiếp theo.

## Kết luận

Bây giờ bạn đã biết cách **create SVG document**, **set fill color SVG**, và **save SVG file** để **export logo as SVG** bằng thư viện `svgwrite` của Python. Giải pháp hoàn chỉnh được đóng gói trong các hàm có thể tái sử dụng, giúp dễ dàng tích hợp vào dịch vụ web, script build tự động, hoặc tiện ích desktop.

Tiếp theo, bạn có thể khám phá:

* Thêm **cách tạo hoạt ảnh SVG** với các phần tử `<animate>`  
* Chuyển đổi SVG sang PNG ngay lập tức bằng `cairosvg`  
* Nhúng SVG đã tạo trực tiếp vào các mẫu HTML để tạo thương hiệu động  

Hãy thoải mái thử nghiệm với các hình dạng, màu sắc và kích thước khác nhau—đồ họa vector cung cấp khả năng mở rộng vô hạn mà không mất chất lượng. Chúc lập trình vui vẻ!

## Bạn Nên Học Gì Tiếp Theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên đều có các ví dụ mã hoạt động đầy đủ kèm theo giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}