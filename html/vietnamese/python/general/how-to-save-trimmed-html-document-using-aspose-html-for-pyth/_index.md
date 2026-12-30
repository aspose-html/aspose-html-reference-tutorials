---
category: general
date: 2026-12-30
description: Tìm hiểu cách lưu tài liệu HTML đã cắt gọn bằng Aspose.HTML cho Python.
  Cấu hình độ sâu xử lý tài nguyên và tạo ra đầu ra sạch sẽ trong vài phút.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save trimmed html document
- Aspose.HTML for Python
- HTMLDocument class
- HtmlSaveOptions
- resource handling depth
- trim HTML resources
language: vi
lastmod: 2026-12-30
og_description: Lưu tài liệu HTML đã cắt gọn bằng Aspose.HTML cho Python. Thực hiện
  theo hướng dẫn này để cấu hình độ sâu xử lý tài nguyên và tạo ra đầu ra HTML sạch
  sẽ.
og_image_alt: Screenshot of Python code using Aspose.HTML to save a trimmed HTML document
og_title: Lưu tài liệu HTML đã cắt tỉa bằng Aspose.HTML cho Python – hướng dẫn chi
  tiết từng bước
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  headline: How to save trimmed HTML document using Aspose.HTML for Python
  type: TechArticle
- description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  name: How to save trimmed HTML document using Aspose.HTML for Python
  steps:
  - name: Understanding “resource handling depth”
    text: '- **Depth 0** – No external resources are saved; only the original HTML
      remains. - **Depth 1** – Directly linked resources (images, CSS, JS) are saved.
      - **Depth 2‑4** – Nested resources (e.g., CSS importing other CSS) are also
      saved. - **Depth > 4** – Rarely needed; may increase processing time.'
  - name: 1. Missing resources
    text: 'If a linked resource does not exist on disk or cannot be downloaded, Aspose.HTML
      skips it silently. To detect missing assets, enable logging:'
  - name: 2. Large CSS files with many imports
    text: Deep CSS import chains can exceed the default depth. Increase `max_handling_depth`
      cautiously, as higher values may increase memory consumption.
  - name: 3. Preserving specific resources
    text: 'If you need to keep a particular script or stylesheet regardless of depth,
      add it manually after saving:'
  - name: 4. Encoding issues
    text: 'Aspose.HTML respects the original document’s encoding. For UTF‑8 source
      files, no extra steps are required. For other encodings, specify the charset
      when loading:'
  type: HowTo
- questions:
  - answer: Yes. Inline `style` attributes are part of the HTML markup and are preserved
      regardless of depth.
    question: Does the trimmed document retain inline styles?
  - answer: Set `save_options.resource_handling_options.resource_type = ResourceType.CSS`
      to limit handling to CSS only.
    question: Can I exclude JavaScript while keeping CSS?
  - answer: 'Fonts referenced via `@font-face` are treated as resources. Their inclusion
      depends on the configured depth and the `resource_type` filter. ## Conclusion
      You now know how to **save trimmed HTML document** using Aspose.HTML for Python,
      configure `resource handling depth`, and verify the clean output.'
    question: Will external fonts be downloaded?
  type: FAQPage
tags:
- Aspose.HTML
- Python
- HTML processing
- resource handling
title: Cách lưu tài liệu HTML đã cắt gọn bằng Aspose.HTML cho Python
url: /vi/python/general/how-to-save-trimmed-html-document-using-aspose-html-for-pyth/
---

# Cách lưu tài liệu HTML đã cắt gọn bằng Aspose.HTML cho Python

Nếu bạn cần **lưu tài liệu HTML đã cắt gọn** sau khi loại bỏ các tài nguyên không cần thiết, hướng dẫn này sẽ chỉ cho bạn các bước cụ thể. Bạn sẽ thấy cách tải một tệp HTML, cấu hình độ sâu xử lý tài nguyên, và ghi một tệp đầu ra sạch sẽ bằng Aspose.HTML cho Python.

Việc cắt gọn HTML giảm kích thước trang, cải thiện thời gian tải và loại bỏ các liên kết bị hỏng. Bài hướng dẫn bao gồm toàn bộ quy trình làm việc, từ các yêu cầu trước đến việc xác minh, và trả lời các kịch bản “nếu như” thường gặp như xử lý cây tài nguyên sâu hoặc bảo tồn các tài sản cụ thể.

## Yêu cầu trước

- Python 3.8 trở lên đã được cài đặt.  
- Giấy phép Aspose.HTML cho Python đang hoạt động (hoặc khóa đánh giá tạm thời).  
- Gói `aspose-html` đã được cài đặt qua `pip install aspose-html`.  
- Tệp HTML nguồn (`input.html`) được đặt trong một thư mục đã biết.  

Những mục này đảm bảo mã chạy mà không cần cấu hình bổ sung.

## Bước 1: Tải tài liệu HTML bằng lớp HTMLDocument

Lớp `HTMLDocument` đại diện cho tệp nguồn trong bộ nhớ. Việc tải tệp là yêu cầu đầu tiên cho bất kỳ xử lý tiếp theo nào.

```python
from aspose.html import HTMLDocument

# Load the source HTML document
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html")
```

*Tại sao điều này quan trọng*: Khi khởi tạo `HTMLDocument`, nó sẽ phân tích cú pháp markup, xây dựng cây DOM, và chuẩn bị tài liệu để thao tác. Nếu không tải tài liệu, các tùy chọn lưu sau này sẽ không có ngữ cảnh.

## Bước 2: Tạo HtmlSaveOptions và đặt độ sâu xử lý tài nguyên

`HtmlSaveOptions` cho phép bạn kiểm soát cách các tài nguyên (hình ảnh, CSS, script) được xử lý trong quá trình lưu. Điều chỉnh `resource_handling_options.max_handling_depth` xác định số cấp độ tài nguyên liên kết mà thư viện sẽ theo dõi.

```python
from aspose.html import HtmlSaveOptions, ResourceHandlingOptions

# Create save options and configure resource handling depth
save_options = HtmlSaveOptions()
save_options.resource_handling_options = ResourceHandlingOptions()
save_options.resource_handling_options.max_handling_depth = 4
```

*Tại sao điều này quan trọng*: Độ sâu `4` yêu cầu Aspose.HTML theo dõi tới bốn lớp tài nguyên liên kết (ví dụ, một tệp CSS nhập một tệp CSS khác). Đặt độ sâu ngăn ngừa vòng lặp vô hạn và cắt gọn đầu ra chỉ còn các tài sản liên quan nhất.

### Hiểu về “độ sâu xử lý tài nguyên”

- **Depth 0** – Không lưu bất kỳ tài nguyên bên ngoài nào; chỉ còn HTML gốc.  
- **Depth 1** – Lưu các tài nguyên được liên kết trực tiếp (hình ảnh, CSS, JS).  
- **Depth 2‑4** – Các tài nguyên lồng nhau (ví dụ, CSS nhập CSS khác) cũng được lưu.  
- **Depth > 4** – Hiếm khi cần; có thể làm tăng thời gian xử lý.  

Chọn độ sâu phù hợp với yêu cầu của dự án. Đối với hầu hết các nhiệm vụ cắt gọn trang web, độ sâu 3‑4 cân bằng giữa độ đầy đủ và hiệu suất.

## Bước 3: Lưu tài liệu HTML đã cắt gọn

Sau khi cấu hình các tùy chọn, gọi phương thức `save` để ghi tệp đã làm sạch. Thao tác này tuân theo cài đặt độ sâu và loại bỏ bất kỳ tài nguyên nào vượt quá giới hạn đã cấu hình.

```python
# Save the trimmed document using the configured options
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

*Tại sao điều này quan trọng*: Phương thức `save` ghi một tệp HTML mới chỉ chứa các tài nguyên tới độ sâu đã chỉ định. Kết quả là một **tài liệu HTML đã cắt gọn** tải nhanh hơn và dễ lưu trữ hơn.

## Bước 4: Xác minh đầu ra (tùy chọn nhưng được khuyến nghị)

Sau khi lưu, mở `output.html` trong trình duyệt hoặc phân tích nó bằng công cụ như BeautifulSoup để đảm bảo các tài nguyên không mong muốn đã bị loại bỏ.

```python
from bs4 import BeautifulSoup

with open("YOUR_DIRECTORY/output.html", "r", encoding="utf-8") as f:
    soup = BeautifulSoup(f, "html.parser")

# Count <img> tags to verify image trimming
img_count = len(soup.find_all("img"))
print(f"Number of images in trimmed document: {img_count}")
```

Số lượng được in ra chỉ nên phản ánh các hình ảnh nằm trong độ sâu xử lý. Nếu số lượng cao hơn mong đợi, hãy xem lại giá trị `max_handling_depth`.

## Xử lý các trường hợp góc cạnh phổ biến

### 1. Tài nguyên thiếu

Nếu một tài nguyên liên kết không tồn tại trên đĩa hoặc không thể tải về, Aspose.HTML sẽ bỏ qua một cách im lặng. Để phát hiện các tài sản thiếu, bật ghi log:

```python
save_options.logging = True  # Enable detailed logs
```

Kiểm tra đầu ra console để xem các cảnh báo về các tệp không khả dụng.

### 2. Các tệp CSS lớn với nhiều import

Chuỗi import CSS sâu có thể vượt quá độ sâu mặc định. Tăng `max_handling_depth` một cách thận trọng, vì giá trị cao hơn có thể làm tăng mức tiêu thụ bộ nhớ.

### 3. Bảo tồn các tài nguyên cụ thể

Nếu bạn cần giữ lại một script hoặc stylesheet cụ thể bất kể độ sâu, hãy thêm nó thủ công sau khi lưu:

```python
# Append a custom script tag after trimming
script_tag = html_doc.create_element("script")
script_tag.set_attribute("src", "essential.js")
html_doc.body.append_child(script_tag)
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

### 4. Vấn đề mã hoá

Aspose.HTML tôn trọng mã hoá của tài liệu gốc. Đối với các tệp nguồn UTF‑8, không cần bước bổ sung. Đối với các mã hoá khác, chỉ định charset khi tải:

```python
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html", encoding="iso-8859-1")
```

## Mẹo chuyên nghiệp để cắt gọn tối ưu

- **Reuse save options**: Tạo một thể hiện `HtmlSaveOptions` duy nhất nếu bạn xử lý nhiều tệp trong một vòng lặp; điều này giảm chi phí tạo đối tượng.  
- **Batch processing**: Kết hợp tải, cấu hình và lưu trong một vòng `for` để tự động cắt gọn toàn bộ thư mục.  
- **Profile performance**: Sử dụng mô-đun `time` của Python để đo mức độ ảnh hưởng của các giá trị độ sâu khác nhau tới thời gian xử lý, đặc biệt với các trang lớn.  

```python
import time, os

def trim_html(file_path, out_path, depth=4):
    start = time.time()
    doc = HTMLDocument(file_path)
    opts = HtmlSaveOptions()
    opts.resource_handling_options = ResourceHandlingOptions()
    opts.resource_handling_options.max_handling_depth = depth
    doc.save(out_path, opts)
    print(f"Trimmed {os.path.basename(file_path)} in {time.time() - start:.2f}s")

# Example batch call
for file in os.listdir("YOUR_DIRECTORY"):
    if file.endswith(".html"):
        trim_html(f"YOUR_DIRECTORY/{file}", f"YOUR_DIRECTORY/trimmed/{file}")
```

## Các câu hỏi thường gặp

**Q: Tài liệu đã cắt gọn có giữ lại các style nội tuyến không?**  
A: Có. Các thuộc tính `style` nội tuyến là một phần của markup HTML và được giữ lại bất kể độ sâu.

**Q: Tôi có thể loại bỏ JavaScript mà vẫn giữ CSS không?**  
A: Đặt `save_options.resource_handling_options.resource_type = ResourceType.CSS` để giới hạn việc xử lý chỉ ở CSS.

**Q: Các phông chữ bên ngoài có được tải về không?**  
A: Các phông chữ được tham chiếu qua `@font-face` được coi là tài nguyên. Việc bao gồm chúng phụ thuộc vào độ sâu đã cấu hình và bộ lọc `resource_type`.

## Kết luận

Bây giờ bạn đã biết cách **lưu tài liệu HTML đã cắt gọn** bằng Aspose.HTML cho Python, cấu hình `resource handling depth`, và xác minh đầu ra sạch sẽ. Hướng dẫn đã bao gồm việc tải lớp HTMLDocument, thiết lập HtmlSaveOptions, xử lý các trường hợp góc cạnh, và tối ưu hoá các thao tác batch.

Tiếp theo, khám phá các chủ đề liên quan như **chuyển đổi HTML sang PDF với Aspose.HTML**, **nhúng phông chữ vào các trang đã cắt gọn**, hoặc **tích hợp quá trình cắt gọn vào pipeline CI**. Thử nghiệm với các giá trị độ sâu và bộ lọc tài nguyên khác nhau để tùy chỉnh đầu ra phù hợp với mục tiêu hiệu suất của dự án.

---  
## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây bao gồm các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật được trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách cấu hình xử lý tài nguyên HTML trong Python và tải tài liệu HTML](/html/english/python/general/how-to-configure-html-resource-handling-in-python-and-load-a/)
- [Cách đặt max_handling_depth trong Aspose.HTML Python – Hướng dẫn đầy đủ](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [Cách giới hạn độ sâu tài nguyên lồng nhau với Aspose.HTML trong Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)