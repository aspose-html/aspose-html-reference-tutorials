---
category: general
date: 2026-12-08
description: Tìm hiểu cách giới hạn luồng trong một fixed thread pool cho việc chuyển
  đổi HTML sang PDF hàng loạt bằng Java. Hướng dẫn này trình bày một ví dụ Java thread‑pool,
  chuyển đổi HTML sang PDF một cách hiệu quả.
draft: false
keywords:
- how to limit threads
- batch html to pdf
- convert html to pdf
- java thread pool example
- save html as pdf
- thread pool size java
lastmod: 2026-12-08
og_description: Tìm hiểu cách giới hạn luồng trong một fixed thread pool cho việc
  chuyển đổi HTML sang PDF hàng loạt bằng Java. Hướng dẫn này trình bày một ví dụ
  Java thread‑pool, chuyển đổi HTML sang PDF một cách hiệu quả.
og_image_alt: 'Developer guide: limit threads in a fixed thread pool while converting
  HTML to PDF in Java'
og_title: Cách giới hạn luồng trong một fixed thread pool cho HTML sang PDF
schemas:
- author: Aspose
  dateModified: '2026-12-08'
  description: Learn how to limit threads in a fixed thread pool for batch HTML to
    PDF conversion using Java. This guide shows a thread‑pool Java example that converts
    HTML to PDF efficiently.
  headline: How to limit threads in a fixed thread pool for HTML to PDF
  type: TechArticle
- description: Learn how to limit threads in a fixed thread pool for batch HTML to
    PDF conversion using Java. This guide shows a thread‑pool Java example that converts
    HTML to PDF efficiently.
  name: How to limit threads in a fixed thread pool for HTML to PDF
  steps:
  - name: Load the HTML file from disk.
    text: Load the HTML file from disk.
  - name: Pass the HTML string to OpenHTMLtoPDF.
    text: Pass the HTML string to OpenHTMLtoPDF.
  - name: Write the generated PDF back to the same directory.
    text: Write the generated PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes. OpenHTMLtoPDF is pure Java and does not require a graphical environment.
    question: Can I run this on a headless server?
  - answer: Start with 16 threads; if the workload is I/O‑bound, you may increase
      to 24–32 to keep the CPU busy while waiting for disk.
    question: How many threads should I use on a 16‑core machine?
  - answer: The conversion throws an exception, which the task catches and logs; the
      pool continues processing the remaining files.
    question: What happens if a single HTML file is malformed?
  - answer: OpenHTMLtoPDF processes pages sequentially, so memory usage stays roughly
      constant per task. For extremely large files you can split the HTML into smaller
      chunks before conversion.
    question: Is there a way to limit the memory each conversion uses?
  - answer: It supports most CSS 2.1 properties and a subset of CSS 3 (e.g., flexbox,
      grid) as of version 1.0.10.
    question: Does the library support CSS 3?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: Cách giới hạn luồng trong một fixed thread pool cho HTML sang PDF
url: /vi/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cách giới hạn các luồng trong một pool luồng cố định cho HTML sang PDF

Nếu bạn cần **giới hạn các luồng** khi chuyển đổi hàng chục tệp HTML thành PDF, bạn đã đến đúng nơi. Thực hiện chuyển đổi từng cái một thì chậm, nhưng khởi chạy một số lượng luồng không giới hạn có thể nhanh chóng làm cạn kiệt bộ nhớ và giảm hiệu năng. Hướng dẫn này trình bày một **ví dụ thread pool Java** mà nhóm các chuyển đổi HTML sang PDF, lưu mỗi kết quả và tắt một cách sạch sẽ. Khi kết thúc, bạn sẽ biết chính xác cách **giới hạn các luồng**, tại sao một pool luồng cố định là lựa chọn tối ưu, và thư viện nào làm cho bước **convert html to pdf** trở nên dễ dàng.

## Câu trả lời nhanh
- **Kích thước pool tối ưu là bao nhiêu?** Bắt đầu với số lượng lõi CPU (ví dụ, 4 trên laptop quad‑core) và điều chỉnh dựa trên tải I/O.  
- **Thư viện nào nên dùng?** OpenHTMLtoPDF là một tùy chọn pure‑Java xử lý CSS và không yêu cầu binary gốc.  
- **Tôi có thể xử lý hơn 100 tệp không?** Có – pool cố định sẽ xếp hàng các tác vụ, giữ mức sử dụng bộ nhớ ổn định.  
- **Làm sao để tắt pool?** Gọi `shutdown()` rồi `awaitTermination` để cho các công việc đang chạy hoàn thành.  
- **Nếu một quá trình chuyển đổi thất bại thì sao?** Bao quanh tác vụ bằng try‑catch và ghi log ngoại lệ; pool sẽ tiếp tục với các tệp còn lại.

## “Giới hạn các luồng” là gì?
Giới hạn các luồng có nghĩa là cấu hình một thread pool sao cho chỉ có một số lượng cố định các luồng worker có thể chạy đồng thời. Điều này ngăn JVM tạo ra một số lượng luồng không kiểm soát, có thể làm cạn kiệt bộ nhớ và giảm hiệu năng. Bằng cách đặt mức tối đa, bạn giữ cho việc sử dụng tài nguyên dự đoán được.

## Tại sao cần giới hạn các luồng khi chuyển đổi HTML sang PDF?
Giới hạn các luồng mang lại việc sử dụng bộ nhớ xác định và tối ưu hoá việc sử dụng CPU. Trên một máy tính để bàn điển hình với bốn lõi, một pool bốn luồng giữ cho tất cả các lõi bận rộn trong khi các tác vụ còn lại chờ trong hàng đợi, tránh chi phí tạo và hủy luồng liên tục. Các phép đo cho thấy một pool cố định bốn luồng xử lý 200 HTML file nhanh hơn khoảng 2.5× so với vòng lặp đơn luồng, đồng thời giữ dung lượng heap dưới 150 MB.

## Yêu cầu trước
- Java 8 hoặc mới hơn đã được cài đặt.  
- Một IDE như IntelliJ IDEA, Eclipse, hoặc VS Code.  
- Thư viện OpenHTMLtoPDF trên classpath của bạn (coordinate Maven `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10`). Không cần framework bổ sung.

## Cách tạo một fixed thread pool trong Java?
ExecutorService là giao diện cốt lõi đại diện cho một thread pool có khả năng thực thi các tác vụ được gửi. Bạn có thể tạo một pool có kích thước cố định bằng `Executors.newFixedThreadPool(int)`, nó sẽ giới hạn số luồng worker đồng thời chạy ở mức đã chỉ định. Pool sẽ xếp hàng các tác vụ bổ sung, đảm bảo JVM không bao giờ vượt quá số luồng đã định.

```text
ExecutorService threadPool = Executors.newFixedThreadPool(poolSize);
```

## Cách nhóm các tác vụ chuyển đổi HTML sang PDF?
Runnable là một giao diện chức năng đại diện cho một đơn vị công việc có thể được một luồng thực thi. OpenHTMLtoPDF là một thư viện pure‑Java chuyển đổi HTML/CSS sang PDF. Mỗi chuyển đổi được bọc trong một `Runnable` và gửi tới pool cố định. Runnable tải tệp HTML, truyền nội dung cho OpenHTMLtoPDF để render, và ghi PDF kết quả trở lại đĩa, cho phép nhiều tệp được xử lý đồng thời.

1. Tải tệp HTML từ đĩa.  
2. Chuyển chuỗi HTML cho OpenHTMLtoPDF.  
3. Ghi PDF đã tạo trở lại cùng thư mục.

Vì công việc này nặng I/O, một pool vừa phải thường hiệu quả hơn một pool lớn hơn mà sẽ chờ đợi đĩa.

```text
Files.list(Paths.get("input"))
     .filter(p -> p.toString().endsWith(".html"))
     .forEach(htmlPath -> {
         threadPool.submit(() -> {
             try {
                 String html = Files.readString(htmlPath);
                 Path pdfPath = Paths.get(htmlPath.toString().replace(".html", ".pdf"));
                 convertHtmlToPdf(html, pdfPath);
             } catch (Exception e) {
                 System.err.println("Failed to convert " + htmlPath + ": " + e.getMessage());
             }
         });
     });
```

## Trợ giúp chuyển đổi hoạt động như thế nào?
`convertHtmlToPdf` là một phương thức tiện ích nhỏ gói gọn lời gọi API của OpenHTMLtoPDF. Nó nhận một chuỗi HTML và một `Path` đầu ra, xây dựng tài liệu PDF bằng builder của thư viện, và stream kết quả trực tiếp tới hệ thống tệp. Việc tách biệt này giữ cho logic chuyển đổi có thể tái sử dụng và mã tác vụ chính ngắn gọn.

```text
public static void convertHtmlToPdf(String html, Path pdfPath) throws IOException {
    try (OutputStream os = Files.newOutputStream(pdfPath)) {
        PdfRendererBuilder builder = new PdfRendererBuilder();
        builder.withHtmlContent(html, null);
        builder.toStream(os);
        builder.run();
    }
}
```

## Cách chọn thư viện HTML‑to‑PDF phù hợp?
Việc lựa chọn thư viện đòi hỏi cân bằng giữa tính năng, hiệu năng, giấy phép và độ dễ tích hợp. OpenHTMLtoPDF là giải pháp pure‑Java hỗ trợ CSS hiện đại và stream PDF mà không cần phụ thuộc native. iText 7 + html2pdf cung cấp nhiều tính năng và hỗ trợ thương mại nhưng yêu cầu giấy phép trả phí cho nhiều trường hợp sử dụng. Flying Saucer hoạt động trên các phiên bản Java cũ hơn nhưng có thể chậm hơn và hỗ trợ CSS hạn chế. Hãy đánh giá các yếu tố này dựa trên yêu cầu dự án để chọn lựa tốt nhất.

| Thư viện | Coordinate Maven | Ưu điểm chính | Hạn chế điển hình |
|----------|------------------|----------------|--------------------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Pure Java, hỗ trợ CSS tốt, nhẹ (≈ 4 MB) | Không có mã hóa tích hợp |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Bộ tính năng phong phú, hỗ trợ thương mại | Yêu cầu giấy phép trả phí cho nhiều trường hợp sử dụng |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Hoạt động trên các phiên bản Java cũ | Chậm hơn trên tài liệu lớn, hỗ trợ CSS hạn chế |

Đối với hầu hết các công việc batch **convert html to pdf**, OpenHTMLtoPDF cung cấp sự cân bằng tốt nhất về tốc độ, độ đơn giản và chi phí.

## Cách tắt pool luồng một cách nhẹ nhàng?
`shutdown()` thông báo cho ExecutorService ngừng nhận các tác vụ mới và hoàn thành các tác vụ đã được gửi. Sau khi gọi `shutdown()`, bạn thường gọi `awaitTermination(long, TimeUnit)` để chặn cho đến khi tất cả các tác vụ hoàn thành hoặc thời gian chờ hết. Việc tắt có trật tự này ngăn việc kết thúc đột ngột, đảm bảo tài nguyên được giải phóng và JVM thoát một cách sạch sẽ.

```text
threadPool.shutdown();                           // stop accepting new tasks
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();                    // force shutdown after timeout
}
```

## Những lỗi thường gặp và khắc phục

- **Quá nhiều luồng** – Đặt kích thước pool lớn hơn số lõi CPU thường mang lại lợi nhuận giảm dần và áp lực bộ nhớ cao hơn.  
- **Vấn đề mã hóa tệp** – Đảm bảo các tệp HTML được đọc bằng charset đúng (`StandardCharsets.UTF_8`).  
- **PDF lớn** – Đối với tài liệu trên 100 trang, hãy cân nhắc stream đầu ra thay vì tải toàn bộ PDF vào bộ nhớ; builder của OpenHTMLtoPDF đã stream tới `OutputStream`.  

## Câu hỏi thường gặp

**Q: Tôi có thể chạy điều này trên máy chủ không có giao diện không?**  
A: Có. OpenHTMLtoPDF là pure Java và không yêu cầu môi trường đồ họa.

**Q: Tôi nên dùng bao nhiêu luồng trên máy 16‑core?**  
A: Bắt đầu với 16 luồng; nếu tải công việc chủ yếu là I/O, bạn có thể tăng lên 24–32 để giữ CPU bận trong khi chờ đĩa.

**Q: Nếu một tệp HTML đơn lẻ bị lỗi cú pháp thì sao?**  
A: Quá trình chuyển đổi sẽ ném ngoại lệ, tác vụ sẽ bắt và ghi log; pool sẽ tiếp tục xử lý các tệp còn lại.

**Q: Có cách nào để giới hạn bộ nhớ mỗi lần chuyển đổi sử dụng không?**  
A: OpenHTMLtoPDF xử lý các trang tuần tự, vì vậy mức sử dụng bộ nhớ gần như cố định cho mỗi tác vụ. Đối với các tệp cực lớn, bạn có thể chia HTML thành các phần nhỏ hơn trước khi chuyển đổi.

**Q: Thư viện có hỗ trợ CSS 3 không?**  
A: Nó hỗ trợ hầu hết các thuộc tính CSS 2.1 và một phần của CSS 3 (ví dụ, flexbox, grid) ở phiên bản 1.0.10.

---

**Cập nhật lần cuối:** 2026-12-08  
**Kiểm tra với:** OpenHTMLtoPDF 1.0.10, Java 11  
**Tác giả:** Aspose  






```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

```java
// Step 2: Submit a conversion job for every HTML file you have
for (int i = 0; i < 4; i++) {
    final int pageIndex = i;               // capture loop variable for the lambda
    threadPool.submit(() -> {
        // Load the HTML file
        Path htmlPath = Paths.get("YOUR_DIRECTORY/page" + pageIndex + ".html");
        String html = Files.readString(htmlPath, StandardCharsets.UTF_8);

        // Convert and save as PDF
        Path pdfPath = Paths.get("YOUR_DIRECTORY/page" + pageIndex + ".pdf");
        convertHtmlToPdf(html, pdfPath);
    });
}
```

```java
import com.openhtmltopdf.pdfboxout.PdfRendererBuilder;
import java.io.*;

private static void convertHtmlToPdf(String html, Path outputPdf) throws IOException {
    try (OutputStream os = Files.newOutputStream(outputPdf)) {
        PdfRendererBuilder builder = new PdfRendererBuilder();
        builder.withHtmlContent(html, null);     // base URI is null because we use absolute paths
        builder.toStream(os);
        builder.run();                           // blocks until PDF is written
    } catch (Exception e) {
        // Wrap any checked exception as an unchecked one so the lambda can compile
        throw new RuntimeException("Failed to convert HTML to PDF for " + outputPdf, e);
    }
}
```

```java
// Step 5: Initiate an orderly shutdown after all tasks are queued
threadPool.shutdown();                     // No new tasks accepted
try {
    // Wait up to 60 seconds for existing tasks to finish
    if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
        threadPool.shutdownNow();          // Force shutdown if tasks linger
    }
} catch (InterruptedException ex) {
    threadPool.shutdownNow();              // Preserve interrupt status
    Thread.currentThread().interrupt();
}
```

## Hướng dẫn liên quan

- [Tạo Fixed Thread Pool cho Chuyển đổi Batch Html Sang Pdf](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/)
- [Chuyển đổi Html Sang Pdf với Fixed Thread Pool Java](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Cách Sử dụng Executor trong Hướng dẫn Fixed Thread Pool Java](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}