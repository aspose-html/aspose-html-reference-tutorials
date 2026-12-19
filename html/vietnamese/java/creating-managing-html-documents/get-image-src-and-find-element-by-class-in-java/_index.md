---
category: general
date: 2026-12-19
description: Lấy src của hình ảnh trong Java bằng cách đọc tệp HTML, phân tích bằng
  XPath và chọn phần tử theo lớp. Thực hiện theo hướng dẫn chi tiết từng bước.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: vi
lastmod: 2026-12-19
og_description: Lấy src của hình ảnh trong Java nhanh chóng. Hướng dẫn này cho thấy
  cách đọc tệp HTML, phân tích nó bằng XPath và tìm các phần tử theo lớp.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Lấy src của hình ảnh trong Java – hướng dẫn đầy đủ để phân tích HTML và
  chọn phần tử
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  headline: Get image src and find element by class in Java
  type: TechArticle
- description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  name: Get image src and find element by class in Java
  steps:
  - name: '**Reading the HTML file** (`read html file java`).'
    text: '**Reading the HTML file** (`read html file java`).'
  - name: '**Parsing the DOM with XPath** (`parse html with xpath`).'
    text: '**Parsing the DOM with XPath** (`parse html with xpath`).'
  - name: '**Selecting nodes via CSS selectors** (`select element xpath` when'
    text: '**Selecting nodes via CSS selectors** (`select element xpath` when'
  type: HowTo
tags:
- Java
- HTML parsing
- XPath
- DOM manipulation
title: Lấy src của hình ảnh và tìm phần tử theo lớp trong Java
url: /vi/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Lấy src của hình ảnh và tìm phần tử theo lớp trong Java

Nếu bạn cần **lấy src của hình ảnh** từ một trang HTML khi làm việc bằng Java, hướng dẫn này sẽ chỉ cho bạn cách thực hiện chính xác. Khi kết thúc bài viết, bạn sẽ có thể đọc một tệp HTML, phân tích nó bằng XPath và xác định các phần tử theo lớp CSS của chúng—không cần công cụ bên ngoài nào.

Nhiều nhà phát triển bắt đầu bằng việc thu thập một phần tử giá hoặc một hình ảnh thu nhỏ, nhưng thường gặp khó khăn khi kết hợp I/O tệp, truy vấn XPath và bộ chọn kiểu CSS trong một quy trình sạch sẽ. Bài viết này sẽ đi qua từng bước, giải thích lý do mỗi lời gọi API quan trọng, và cung cấp một ví dụ hoàn chỉnh, có thể chạy được mà bạn có thể sao chép‑dán vào dự án của mình.

## Những gì bạn sẽ học

* Cách **đọc tệp html java** bằng một bộ phân tích hiện đại.  
* Cách **phân tích html với xpath** để định vị bất kỳ nút nào.  
* Cách **tìm phần tử theo lớp** bằng bộ chọn kiểu CSS.  
* Cách **chọn phần tử xpath** và trích xuất an toàn thuộc tính `src`.  
* Những bẫy thường gặp như thiếu namespace, nút null và vấn đề mã hoá.

Bạn chỉ cần Java 17 trở lên và thư viện [HtmlUnit](https://htmlunit.sourceforge.io/) (hoặc bất kỳ triển khai DOM tương thích nào). Các khái niệm này cũng áp dụng tương tự cho Jsoup, Selenium, hoặc các API `javax.xml` tích hợp sẵn.

## Yêu cầu trước

| Yêu cầu | Tại sao quan trọng |
|-------------|----------------|
| Java 17+    | Cung cấp `var` và cải thiện xử lý `Path`. |
| HtmlUnit 2.70+ (hoặc tương tự) | Cung cấp `HtmlDocument`, `HtmlNode`, XPath và hỗ trợ bộ chọn CSS trong một gói. |
| Kiến thức cơ bản về cấu trúc HTML | Giúp bạn tạo các truy vấn XPath hoặc CSS chính xác. |

Nếu bạn thích Jsoup, hãy thay thế các lời gọi `HtmlDocument`/`HtmlNode` bằng `Jsoup.parse(...)` và điều chỉnh cú pháp bộ chọn cho phù hợp—các ý tưởng cốt lõi vẫn giữ nguyên.

## Bước 1: Đọc tệp HTML trong Java

Trước khi có thể truy vấn bất cứ thứ gì, bạn phải tải tệp vào một đối tượng DOM. Đoạn mã sau tạo một `HtmlDocument` từ đường dẫn tệp cục bộ.

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import java.nio.file.Files;
import java.nio.file.Path;

// Step 1: Load the HTML document from disk
Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");

// HtmlUnit can parse a raw string; we read the file as UTF‑8.
String htmlContent = Files.readString(htmlPath);
HtmlDocument doc = new HtmlDocument(htmlContent);
```

**Tại sao điều này quan trọng:**  
Đọc tệp dưới dạng chuỗi giữ nguyên mã hoá gốc và cho phép bộ phân tích làm việc với một biểu diễn trong bộ nhớ. Sử dụng `Files.readString` (có sẵn từ Java 11) tránh việc phải viết nhiều mã boiler‑plate cho `InputStreamReader`.

> **Mẹo chuyên nghiệp:** Nếu HTML chứa charset được khai báo khác UTF‑8, hãy đọc byte trước và để bộ phân tích tự động phát hiện mã hoá:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Bước 2: Phân tích HTML với XPath để định vị giá

XPath xuất sắc trong việc di chuyển qua các cấu trúc phân cấp. Để trích xuất một giá được bao bọc trong `<div class="price">…</div>`, hãy dùng truy vấn sau.

```java
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

// Step 2: Find the price element using an XPath query
XPath xpath = new XPath("//div[@class='price']");
HtmlNode priceNode = (HtmlNode) xpath.evaluate(doc).item(0);

if (priceNode == null) {
    System.err.println("Price element not found – check the class name or HTML structure.");
} else {
    System.out.println("Price: " + priceNode.getTextContent().trim());
}
```

**Giải thích:**  
* `//div[@class='price']` chọn bất kỳ `<div>` nào có thuộc tính `class` bằng `"price"`.  
* `evaluate(doc)` trả về một `NodeList`; chúng ta lấy mục đầu tiên vì mong đợi chỉ có một giá trên mỗi trang.  
* `getTextContent()` trả về văn bản thô bên trong `<div>`, chúng ta dùng `trim()` để loại bỏ khoảng trắng.

### Trường hợp đặc biệt: nhiều lớp

Nếu phần tử có nhiều lớp, ví dụ `<div class="price highlighted">`, việc so khớp chính xác sẽ thất bại. Hãy dùng hàm `contains` thay thế:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Bước 3: Tìm hình ảnh thu nhỏ bằng bộ chọn kiểu CSS

Khi bạn cần **tìm phần tử theo lớp** và đồng thời lấy URL của hình ảnh, bộ chọn CSS thường ngắn gọn hơn XPath. `querySelector` của HtmlUnit hoạt động giống như `document.querySelector` trong trình duyệt.

```java
// Step 3: Find the thumbnail image using a CSS selector query
HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");

if (thumbnailImg == null) {
    System.err.println("Thumbnail image not found – verify the selector.");
} else {
    // Step 4: Get the image src attribute (the core “get image src” operation)
    String imgSrc = thumbnailImg.getAttribute("src");
    System.out.println("Thumbnail src: " + imgSrc);
}
```

**Tại sao cách này hoạt động:**  
* `"img.thumbnail"` khớp với một phần tử `<img>` có lớp `"thumbnail"`.  
* `getAttribute("src")` trả về giá trị chính xác của thuộc tính `src`, đáp án cho vấn đề **lấy src của hình ảnh**.

### Khi `src` là đường dẫn tương đối

Nếu thuộc tính `src` là một URL tương đối (`/images/thumb.jpg`), bạn có thể muốn chuyển thành URL tuyệt đối để xử lý tiếp:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Bước 4: Kết hợp XPath và bộ chọn CSS trong một quy trình duy nhất

Đôi khi bạn cần **chọn phần tử xpath** cho một nút không thể diễn đạt dễ dàng bằng CSS, sau đó chuyển sang CSS để lấy phần tử con. Mẫu dưới đây minh họa cách tiếp cận hybrid này.

```java
// Locate a product container with XPath
XPath productXPath = new XPath("//div[contains(@class, 'product')]");
HtmlNode productNode = (HtmlNode) productXPath.evaluate(doc).item(0);

if (productNode != null) {
    // Within the product container, use CSS to find the thumbnail
    HtmlNode img = productNode.querySelector("img.thumbnail");
    if (img != null) {
        String src = img.getAttribute("src");
        System.out.println("Product thumbnail src: " + src);
    }
}
```

**Điểm chính cần nhớ:**  
*XPath* cho bạn khả năng nhắm mục tiêu phân cấp mạnh mẽ, trong khi *bộ chọn CSS* xuất sắc trong việc tra cứu nhanh dựa trên lớp. Kết hợp chúng cho phép bạn viết mã ngắn gọn, dễ đọc mà không mất tính linh hoạt.

## Những bẫy thường gặp và cách tránh chúng

| Vấn đề | Triệu chứng | Giải pháp |
|-------|----------|-----|
| Nút null được trả về | `priceNode` hoặc `thumbnailImg` là `null` | Kiểm tra HTML thực sự chứa lớp/thuộc tính đó. Dùng `contains(@class, '…')` cho giá trị đa‑lớp. |
| Mã hoá sai | Ký tự bị rối trong `priceNode.getTextContent()` | Đọc tệp với charset đúng, hoặc để HtmlUnit tự động phát hiện. |
| `src` tương đối | Kết quả hiển thị `/images/pic.jpg` thay vì URL đầy đủ | Giải quyết dựa trên URL gốc của tài liệu bằng `new URL(base, relative)`. |
| Xung đột namespace (HTML dựa trên XML) | XPath ném `XPathExpressionException` | Đăng ký namespace HTML hoặc dùng truy vấn dạng `//*[local-name()='div']`. |

## Ví dụ đầy đủ, có thể chạy được

Dưới đây là một chương trình tự chứa mà bạn có thể biên dịch và chạy bằng `javac`/`java`. Nó minh họa **đọc tệp html java**, **phân tích html với xpath**, **tìm phần tử theo lớp**, và **lấy src của hình ảnh**—tất cả trong một luồng.

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCharsets;

public class HtmlExtractor {

    public static void main(String[] args) throws Exception {
        // ----- Step 1: Load the HTML file -----
        Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");
        String html = Files.readString(htmlPath, StandardCharsets.UTF_8);
        HtmlDocument doc = new HtmlDocument(html);

        // ----- Step 2: Extract price with XPath -----
        XPath priceXPath = new XPath("//div[contains(@class, 'price')]");
        HtmlNode priceNode = (HtmlNode) priceXPath.evaluate(doc).item(0);
        if (priceNode != null) {
            System.out.println("Price: " + priceNode.getTextContent().trim());
        } else {
            System.err.println("Price element not found.");
        }

        // ----- Step 3: Find thumbnail image with CSS selector -----
        HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");
        if (thumbnailImg != null) {
            String src = thumbnailImg.getAttribute("src");
            // Resolve relative URLs if needed
            String base = doc.getUrl().toString(); // may be null for local files
            if (base != null && !src.startsWith("http")) {
                src = new java.net.URL(new java.net.URL(base), src).toString();
            }
            System.out.println("Thumbnail src: " + src);
        } else {
            System.err.println("Thumbnail image not found.");
        }
    }
}
```

**Kết quả mong đợi (giả sử HTML mẫu chứa các nút liên quan):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Nếu một trong các nút bị thiếu, chương trình sẽ in thông báo lỗi ra `stderr`, giúp việc gỡ lỗi trở nên đơn giản.

## Kết luận

Bạn đã biết cách **lấy src của hình ảnh** và **tìm phần tử theo lớp** trong Java bằng cách:

1. **Đọc tệp HTML** (`read html file java`).  
2. **Phân tích DOM bằng XPath** (`parse html with xpath`).  
3. **Chọn nút qua bộ chọn CSS** (`select element xpath` khi

## Bạn Nên Học Gì Tiếp Theo?


Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, xây dựng trên các kỹ thuật đã được trình bày trong bài viết này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích chi tiết từng bước, giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}