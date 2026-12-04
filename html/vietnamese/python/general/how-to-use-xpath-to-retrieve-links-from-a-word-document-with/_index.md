---
category: general
date: 2026-12-03
description: Tìm hiểu cách sử dụng XPath trong Python với Aspose.Words để chọn các
  phần tử theo lớp và trích xuất liên kết từ tài liệu Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to use xpath
- select elements by class
- how to query word
- retrieve links from word
- select nodes with xpath
language: vi
lastmod: 2026-12-03
og_description: Cách sử dụng XPath trong Python với Aspose.Words để chọn các phần
  tử theo lớp và trích xuất liên kết từ tài liệu Word. Xem ví dụ đầy đủ.
og_image_alt: Diagram illustrating how to use XPath to select link elements in a Word
  document
og_title: Cách sử dụng XPath để lấy liên kết từ tài liệu Word – hướng dẫn từng bước
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Learn how to use XPath in Python with Aspose.Words to select elements
    by class and retrieve links from a Word document.
  headline: How to use XPath to retrieve links from a Word document with Aspose.Words
  type: TechArticle
tags:
- Aspose.Words
- Python
- XPath
- Word automation
title: Cách sử dụng XPath để lấy liên kết từ tài liệu Word bằng Aspose.Words
url: /vi/python/general/how-to-use-xpath-to-retrieve-links-from-a-word-document-with/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách sử dụng XPath để lấy liên kết từ tài liệu Word bằng Aspose.Words

Nếu bạn cần **how to use xpath** để trích xuất dữ liệu cụ thể từ một tệp Word, hướng dẫn này sẽ chỉ cho bạn cách thực hiện. Bạn sẽ thấy cách truy vấn một .docx, chọn các phần tử theo lớp, và lấy liên kết từ Word mà không cần viết XML bằng tay.

Ví dụ sử dụng Aspose.Words cho Python qua .NET, nhưng các khái niệm—cú pháp XPath, lựa chọn dựa trên lớp, và truy xuất nút—áp dụng cho bất kỳ thư viện nào cung cấp DOM của Word. Khi kết thúc hướng dẫn này, bạn sẽ có thể:

* Tải một tài liệu Word bằng chương trình.  
* Sử dụng biểu thức XPath để **select elements by class**.  
* Sử dụng bộ chọn CSS như một lựa chọn thay thế.  
* Lặp qua tập kết quả và trích xuất URL của hyperlink.  

> **Prerequisite** – Bạn nên có giấy phép Aspose.Words cho Python hợp lệ (hoặc sử dụng bản đánh giá miễn phí) và đã cài đặt Python 3.8+.

---

## Cách sử dụng XPath với Aspose.Words

Bước đầu tiên là tạo một đối tượng `Document` đại diện cho tệp .docx. Aspose.Words tải toàn bộ gói Open XML vào bộ nhớ, cung cấp một API kiểu DOM mà bạn có thể truy vấn bằng XPath.

```python
# Step 1: Load the document you want to query
from aspose.words import Document

# Replace the path with your own .docx file
doc = Document("YOUR_DIRECTORY/input.docx")
```

**Why this matters:** Tải tài liệu một lần cung cấp cho bạn một nguồn dữ liệu duy nhất. Tất cả các truy vấn tiếp theo sẽ chạy trên mô hình trong bộ nhớ này, nhanh và an toàn cho việc truy cập lặp lại.

---

## Chọn các phần tử theo lớp bằng XPath

XPath có thể lọc các nút dựa trên giá trị thuộc tính, làm cho nó hoàn hảo cho các trường hợp “select elements by class”. Trong tài liệu Word, các hyperlink được lưu dưới dạng phần tử `<w:hyperlink>` và hiển thị như `<a>` trong chế độ xem HTML. Thuộc tính `class` không phải là một phần của schema Word gốc, nhưng nếu bạn đã chèn HTML tùy chỉnh hoặc sử dụng các content control ánh xạ tới một lớp, thuộc tính này sẽ xuất hiện.

```python
# Step 2: Select all <a> elements with class="link" using an XPath expression
xpath_nodes = doc.select_nodes("//a[@class='link']")
```

**Giải thích**

* `//a` – chọn bất kỳ phần tử `<a>` nào ở bất kỳ độ sâu nào.  
* `[@class='link']` – giới hạn lựa chọn chỉ các nút có thuộc tính `class` bằng **link**.  

Kết quả, `xpath_nodes`, là một tập hợp các đối tượng `Node` mà bạn có thể lặp qua.

---

## Lấy liên kết từ Word bằng bộ chọn CSS

Aspose.Words cũng hỗ trợ các bộ chọn kiểu CSS thông qua phương thức `query_selector_all`. Điều này hữu ích khi bạn quen thuộc hơn với cú pháp CSS hoặc cần kết hợp nhiều bộ chọn.

```python
# Step 3: Select the same elements using a CSS selector
css_nodes = doc.query_selector_all("a.link")
```

**Why use CSS?**  
Các bộ chọn CSS thường ngắn gọn và dễ đọc hơn cho các nhà phát triển làm việc với front‑end web. Bộ chọn `a.link` có nghĩa là “bất kỳ phần tử `<a>` nào có lớp *link*”, tương đương trực tiếp với biểu thức XPath chúng ta đã dùng ở trên.

---

## Lặp qua các nút đã chọn và trích xuất URL

Cả `xpath_nodes` và `css_nodes` đều chứa các đối tượng hyperlink. Bạn có thể lấy thuộc tính `href` (URL thực tế) như sau:

```python
def extract_hyperlinks(node_collection):
    links = []
    for node in node_collection:
        # The node represents a hyperlink; its "href" attribute holds the URL.
        href = node.get_attribute("href")
        if href:
            links.append(href)
    return links

# Using XPath result
xpath_links = extract_hyperlinks(xpath_nodes)
print("Links found with XPath:", xpath_links)

# Using CSS selector result
css_links = extract_hyperlinks(css_nodes)
print("Links found with CSS selector:", css_links)
```

**Expected output**

```
Links found with XPath: ['https://example.com/page1', 'https://example.org/resource']
Links found with CSS selector: ['https://example.com/page1', 'https://example.org/resource']
```

Nếu tài liệu không chứa bất kỳ phần tử `<a class="link">` nào phù hợp, cả hai danh sách sẽ rỗng.

---

## Chọn nút bằng XPath – mẹo nâng cao

Trong khi biểu thức cơ bản hoạt động cho một lớp duy nhất, các tệp Word thực tế thường có nhiều lớp hoặc thuộc tính bổ sung. Dưới đây là một vài mẫu bạn có thể cần:

| Mục tiêu | XPath expression | Giải thích |
|------|------------------|-------------|
| Khớp bất kỳ `<a>` nào có **link** *hoặc* **button** làm lớp | `//a[contains(@class, 'link') or contains(@class, 'button')]` | `contains()` kiểm tra một chuỗi con, hữu ích khi thuộc tính `class` chứa nhiều giá trị cách nhau bằng dấu cách. |
| Chọn các hyperlink có URL chứa `example.com` | `//a[contains(@href, 'example.com')]` | Lọc trực tiếp trên thuộc tính `href`. |
| Lấy liên kết trong một kiểu đoạn văn cụ thể | `//p[@style='Heading1']//a[@class='link']` | Giới hạn tìm kiếm trong một vùng có kiểu dáng cụ thể. |

**Pro tip:** Khi làm việc với nhiều lớp, tránh các kết quả sai bằng cách khớp toàn từ:

```python
# Exact match for a single class among many
xpath_nodes = doc.select_nodes("//a[contains(concat(' ', normalize-space(@class), ' '), ' link ')]")
```

---

## Những lỗi thường gặp và cách tránh chúng

| Vấn đề | Triệu chứng | Cách khắc phục |
|-------|------------|----------------|
| **Missing `class` attribute** – bạn đã thêm một hyperlink nhưng không đặt lớp. | `xpath_nodes` trả về 0 kết quả. | Đảm bảo bạn đặt lớp khi chèn hyperlink, ví dụ `doc.insert_hyperlink(..., class_name='link')`. |
| **Namespace confusion** – XML Word sử dụng không gian tên (`w:`) có thể làm hỏng XPath đơn giản. | XPath ném lỗi “Invalid expression”. | Sử dụng overload `select_nodes` chấp nhận `NamespaceManager`, hoặc dựa vào chế độ xem HTML đơn giản mà Aspose.Words cung cấp (như trên). |
| **Case sensitivity** – XPath phân biệt chữ hoa chữ thường. | Tìm kiếm `//A[@class='link']` không trả về gì. | Luôn khớp đúng chữ hoa/chữ thường của tên phần tử (`a`). |
| **Large documents** – Truy vấn tệp Word 100 trang có thể chậm. | Hiệu năng có vẻ chậm. | Tải tài liệu một lần, tái sử dụng cùng một đối tượng `Document`, và giới hạn phạm vi XPath vào một subtree nhỏ hơn nếu có thể (ví dụ `//body//a[@class='link']`). |

---

## Ví dụ đầy đủ, có thể chạy

Dưới đây là một script tự chứa mà bạn có thể sao chép, điều chỉnh đường dẫn tệp, và chạy trực tiếp.

```python
# ------------------------------------------------------------
# Full example: retrieve all hyperlinks with class="link"
# from a Word document using Aspose.Words for Python.
# ------------------------------------------------------------
from aspose.words import Document

def load_document(path: str) -> Document:
    """Loads a .docx file and returns the Document object."""
    return Document(path)

def select_by_xpath(doc: Document):
    """Selects <a> elements with class='link' using XPath."""
    return doc.select_nodes("//a[@class='link']")

def select_by_css(doc: Document):
    """Selects the same elements using a CSS selector."""
    return doc.query_selector_all("a.link")

def extract_hyperlinks(nodes):
    """Extracts the href attribute from a collection of nodes."""
    links = []
    for node in nodes:
        href = node.get_attribute("href")
        if href:
            links.append(href)
    return links

def main():
    # Adjust this path to point at your .docx file
    doc_path = "YOUR_DIRECTORY/input.docx"
    doc = load_document(doc_path)

    xpath_nodes = select_by_xpath(doc)
    css_nodes   = select_by_css(doc)

    xpath_links = extract_hyperlinks(xpath_nodes)
    css_links   = extract_hyperlinks(css_nodes)

    print("Links found with XPath:", xpath_links)
    print("Links found with CSS selector:", css_links)

if __name__ == "__main__":
    main()
```

Chạy script sẽ in ra hai danh sách giống hệt nhau—một danh sách được tạo bởi **how to use xpath**, danh sách còn lại bằng cách thay thế CSS. Điều này chứng minh rằng cả hai kiểu truy vấn đều có thể hoán đổi cho trường hợp “select elements by class”.

---

## Kết luận

Bạn bây giờ đã biết **how to use xpath** với Aspose.Words để **select elements by class**, **retrieve links from Word**, và thậm chí **select nodes with xpath** bằng các mẫu nâng cao hơn. Các kỹ thuật tương tự cho phép bạn **how to query word** các tài liệu để trích xuất bất kỳ dữ liệu dựa trên thuộc tính nào, cung cấp cho bạn khả năng kiểm soát chi tiết các tác vụ tự động hoá Word.

Các bước tiếp theo bạn có thể khám phá:

* Kết hợp XPath với các content control của Word để trích xuất dữ liệu biểu mẫu.  
* Sử dụng bộ chọn CSS cho các truy vấn động khi tên lớp được cung cấp bởi người dùng.  
* Xuất các URL đã trích xuất ra CSV hoặc cơ sở dữ liệu để xử lý tiếp theo.  

Hãy tự do thử nghiệm các mẫu trên, và điều chỉnh chúng cho cấu trúc tài liệu của riêng bạn. Chúc bạn lập trình vui vẻ!

## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích từng bước để giúp bạn làm chủ các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Cách sử dụng Aspose – Chuyển đổi HTML sang Markdown và Trích xuất Liên kết](/html/english/python/general/how-to-use-aspose-convert-html-to-markdown-and-extract-links/)
- [Cách xuất Liên kết: Chuyển đổi HTML sang Markdown với Aspose.Words](/html/english/python/general/how-to-export-links-convert-html-to-markdown-with-aspose-wor/)
- [Cách sử dụng tùy chọn tài nguyên với Aspose.HTML cho Python](/html/english/python/general/how-to-use-resource-options-with-aspose-html-for-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}