---
category: general
date: 2026-12-19
description: Tìm hiểu cách tải tệp HTML và chạy JavaScript trong Java, thực thi mã
  sau khi trang đã sẵn sàng bằng một độ trễ đơn giản.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: vi
lastmod: 2026-12-19
og_description: Tải tệp HTML và chạy JavaScript trong Java với hướng dẫn này. Thực
  thi mã sau khi trang tải xong bằng HtmlUnit và setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Tải tệp HTML và chạy JavaScript trong Java – hướng dẫn từng bước
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to load an HTML file and run JavaScript in Java, executing
    code after the page is ready with a simple delay.
  headline: How to load an HTML file and run JavaScript in Java
  type: TechArticle
tags:
- HTML parsing
- Java
- JavaScript integration
title: Cách tải tệp HTML và chạy JavaScript trong Java
url: /vi/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách tải tệp HTML và chạy JavaScript trong Java

Nếu bạn cần **tải tệp HTML** và chạy một đoạn script sau khi trang hoàn tất tải, hướng dẫn này sẽ chỉ cho bạn cách thực hiện trong Java. Bạn sẽ thấy một ví dụ đầy đủ, có thể chạy được, tải một tài liệu HTML cục bộ, lên lịch một đoạn JavaScript, và in ra xác nhận khi script được thực thi.

Việc chạy code sau khi một trang tải xong là yêu cầu phổ biến khi bạn nhúng một trình duyệt headless hoặc cần thu thập nội dung động. Trong các bước dưới đây, chúng tôi cũng sẽ đề cập cách **chạy code sau khi trang** được render, cách **thực thi khi document ready**, và cách **chạy JavaScript trong Java** bằng kỹ thuật **delay script execution Java** có thể cấu hình.

## Bạn sẽ đạt được gì

- Tải một tệp HTML cục bộ bằng thư viện HtmlUnit.  
- Sử dụng `setTimeout` để **delay script execution Java** cho đến khi DOM sẵn sàng.  
- In một thông báo từ khối JavaScript ra console của Java.  
- Hiểu các cách tiếp cận thay thế và các lỗi thường gặp.

## Điều kiện tiên quyết

- JDK 17 hoặc mới hơn đã được cài đặt.  
- Kiến thức cơ bản về Java và Maven (hoặc Gradle) để quản lý phụ thuộc.  
- Một tệp HTML đơn giản có tên `dynamic.html` được đặt trong thư mục bạn có thể tham chiếu (ví dụ: `src/main/resources`).

---

## Bước 1: Thêm HtmlUnit vào dự án của bạn

HtmlUnit cung cấp một trình duyệt headless hỗ trợ đầy đủ JavaScript. Thêm phụ thuộc Maven sau (hoặc mục tương đương trong Gradle) vào dự án:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Mẹo:** Sử dụng phiên bản ổn định mới nhất của HtmlUnit để được hưởng các bản vá bảo mật và cải thiện hỗ trợ JavaScript.

## Bước 2: Tải tệp HTML

Tạo một lớp Java với phương thức `main`. Bước đầu tiên là **load HTML file** vào một đối tượng `HtmlPage`. HtmlUnit xử lý tệp như một trang web thông thường, vì vậy mọi script bên trong đều có thể được thực thi.

```java
import com.gargoylesoftware.htmlunit.*;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
import java.io.File;

public class HtmlLoader {
    public static void main(String[] args) {
        // Initialize the WebClient with JavaScript enabled
        try (WebClient webClient = new WebClient(BrowserVersion.CHROME)) {
            webClient.getOptions().setJavaScriptEnabled(true);
            webClient.getOptions().setThrowExceptionOnScriptError(false);

            // Step 2: Load the HTML file from the local file system
            File htmlFile = new File("src/main/resources/dynamic.html");
            String url = htmlFile.toURI().toURL().toString();
            HtmlPage page = webClient.getPage(url);

            // Wait for background JavaScript (e.g., AJAX) to finish
            webClient.waitForBackgroundJavaScriptStartingBefore(1000);
```

`WebClient` hoạt động giống như một trình duyệt, và `getPage` **loads the HTML file** đồng thời tự động phân tích DOM.

## Bước 3: Lên lịch một script chạy sau khi trang sẵn sàng

Để **run code after page** load, chúng ta sử dụng hàm `window.setTimeout` của trình duyệt. Điều này mô phỏng mẫu “execute when document ready” cổ điển được dùng trong phát triển web.

```java
            // Step 3: Run JavaScript after the document is ready
            String script = """
                // Your JavaScript code goes here
                console.log('Page loaded – script executed.');
                // Communicate back to Java via a custom alert
                alert('JavaScript has finished.');
                """;

            // Schedule the script with a zero‑delay (runs after current call stack)
            page.getEnclosingWindow().setTimeout(script, 0);

            // Allow the scheduled script to run
            webClient.waitForBackgroundJavaScript(1000);
```

**Tại sao lại dùng `setTimeout`?**  
`setTimeout` với độ trễ `0` đẩy callback lên cuối hàng đợi sự kiện JavaScript, đảm bảo DOM đã được xây dựng hoàn toàn. Đây là cách đáng tin cậy nhất để **execute when document ready** trong môi trường headless.

## Bước 4: Ghi nhận kết quả trong Java

HtmlUnit chuyển các lời gọi `alert` tới một `AlertHandler` của Java. Bằng cách cài đặt một handler tùy chỉnh, bạn có thể bắt thông điệp được in từ khối JavaScript.

```java
            // Step 4: Capture JavaScript alerts in Java
            webClient.setAlertHandler((page1, message) ->
                System.out.println("Alert from JavaScript: " + message)
            );

            // Give the alert a moment to fire
            Thread.sleep(500);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

Khi bạn chạy chương trình, bạn sẽ thấy:

```
Alert from JavaScript: JavaScript has finished.
```

Thông báo trên console xác nhận bước **run JavaScript in Java** đã thành công, và script đã được thực thi **after the page** hoàn tất tải.

## Thay thế: Sử dụng JavaFX WebView cho các script dựa trên UI

Nếu bạn cần một trình duyệt đồ họa thay vì headless, `WebView` của JavaFX cũng hỗ trợ các callback `setOnSucceeded` cho phép bạn **run code after page** render. Nguyên tắc vẫn giống nhau — lắng nghe sự kiện `Worker.State.SUCCEEDED` rồi chèn JavaScript bằng `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

Cách tiếp cận này hữu ích khi bạn cần kiểm tra trực quan hoặc tương tác người dùng.

## Trường hợp đặc biệt và lỗi thường gặp

| Tình huống | Cần chú ý | Khắc phục đề xuất |
|-----------|-----------|-------------------|
| **JavaScript bị tắt** | HtmlUnit mặc định bật JavaScript, nhưng một `WebClient` tùy chỉnh có thể tắt nó. | Đảm bảo `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Độ trễ script lớn** | Sử dụng timeout lớn (ví dụ: `setTimeout(..., 5000)`) có thể làm cho các test không ổn định. | Giữ độ trễ tối thiểu; dựa vào `waitForBackgroundJavaScript` để đồng bộ. |
| **Không tìm thấy tệp** | Đường dẫn tương đối có thể khác nhau giữa IDE và dòng lệnh. | Sử dụng `File.toURI().toURL()` như trong ví dụ để tạo URL `file:` tuyệt đối. |
| **Bị ẩn cảnh báo** | HtmlUnit có thể bỏ qua các alert nếu không có handler được thiết lập. | Đăng ký một `AlertHandler` trước khi tải trang. |

## Ví dụ đầy đủ, có thể chạy

Dưới đây là lớp Java hoàn chỉnh mà bạn có thể sao chép vào dự án Maven. Nó bao gồm tất cả các import, ghi chú phụ thuộc HtmlUnit, và các bước đã mô tả ở trên.



## Bạn nên học gì tiếp theo?

Các hướng dẫn sau đây đề cập đến các chủ đề liên quan chặt chẽ, mở rộng các kỹ thuật đã trình bày trong hướng dẫn này. Mỗi tài nguyên bao gồm các ví dụ mã hoàn chỉnh với giải thích chi tiết từng bước, giúp bạn nắm vững các tính năng API bổ sung và khám phá các cách triển khai thay thế trong dự án của mình.

- [Execute JavaScript in Java – Run JS from HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Run JavaScript in Java and Update HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Render HTML in Java – Complete Guide to Waiting for Page Load & Query Selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}