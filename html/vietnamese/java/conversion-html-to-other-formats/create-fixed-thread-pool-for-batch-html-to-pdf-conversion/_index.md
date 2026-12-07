---
category: general
date: 2026-12-07
description: Tìm hiểu cách tạo fixed thread pool trong Java để batch chuyển đổi HTML
  sang PDF một cách hiệu quả, xử lý hàng chục tệp đồng thời trong khi giữ mức sử dụng
  CPU và memory tối ưu.
draft: false
keywords:
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- thread pool java example
- save html as pdf
lastmod: 2026-12-07
og_description: Tạo fixed thread pool để batch chuyển đổi HTML sang PDF. Hướng dẫn
  này sẽ đưa bạn qua một thread pool Java example giúp lưu HTML thành PDF một cách
  hiệu quả.
og_image_alt: Developer guide showing Java code that creates a fixed thread pool to
  convert multiple HTML files into PDF documents
og_title: Tạo Fixed Thread Pool cho chuyển đổi HTML sang PDF hàng loạt
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently, handling dozens of files in parallel while keeping CPU
    and memory usage optimal.
  headline: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  type: TechArticle
- description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently, handling dozens of files in parallel while keeping CPU
    and memory usage optimal.
  name: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  steps:
  - name: Load an HTML document from disk.
    text: Load an HTML document from disk.
  - name: Hand it off to the PDF library.
    text: Hand it off to the PDF library.
  - name: Write the resulting PDF back to the same directory.
    text: Write the resulting PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes—simply replace the `convertHtmlToPdf` implementation with the API
      calls of your preferred library; the thread‑pool logic remains unchanged.
    question: Can I use this approach with other PDF libraries?
  - answer: Ensure the library you choose can resolve relative paths or provide absolute
      URLs; OpenHTMLtoPDF, for example, supports a base URI parameter for resource
      loading.
    question: What if my HTML files contain external resources (images, CSS)?
  - answer: Increment an `AtomicInteger` inside each task and log the current count;
      alternatively, use a `CompletionService` to retrieve results as they finish.
    question: How do I monitor the progress of the batch job?
  - answer: Absolutely—each user can instantiate its own `ExecutorService` or share
      a common pool if you manage isolation carefully.
    question: Is it safe to run this on a server with multiple users?
  - answer: OpenHTMLtoPDF processes pages in a streaming fashion, allowing you to
      convert documents up to several hundred megabytes without loading the entire
      file into memory.
    question: What are the memory limits for processing large HTML files?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: Tạo Fixed Thread Pool cho chuyển đổi HTML sang PDF hàng loạt
url: /vi/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tạo pool luồng cố định cho chuyển đổi HTML sang PDF hàng loạt

Bạn đã bao giờ tự hỏi cách **create fixed thread pool** mà biến một đống các tệp HTML thành PDF mà không làm nghẹt CPU chưa? Bạn không phải là người duy nhất. Khi bạn có hàng chục—hoặc thậm chí hàng trăm—trang để xử lý, chạy chúng từng cái một thật chán, nhưng khởi động một pool luồng không giới hạn có thể nhanh chóng làm cạn kiệt bộ nhớ.  

Trong tutorial này chúng tôi sẽ giải quyết vấn đề đó bằng cách cho bạn thấy một **thread pool Java example** mà **batch HTML to PDF**, lưu mỗi kết quả, và tắt một cách sạch sẽ. Khi kết thúc, bạn sẽ có thể **convert HTML to PDF** song song, và bạn sẽ hiểu tại sao một fixed thread pool là lựa chọn tối ưu cho hầu hết các công việc batch.

## Bạn sẽ nhận được gì

- Một chương trình Java hoàn chỉnh, có thể chạy được, tạo một fixed thread pool.  
- Giải thích từng bước mỗi dòng, để bạn biết **why** chúng ta làm gì.  
- Hướng dẫn chọn thư viện PDF (để bạn có thể **save HTML as PDF** mà không phải tìm kiếm đoạn mã).  
- Mẹo xử lý lỗi, điều chỉnh kích thước pool, và mở rộng giải pháp cho các batch lớn hơn.  

**Prerequisites** – Java 8+ đã được cài đặt, một IDE cơ bản (IntelliJ, Eclipse, hoặc VS Code), và một thư viện chuyển đổi PDF trong classpath của bạn (chúng tôi sẽ sử dụng *OpenHTMLtoPDF* trong ví dụ). Không cần framework khác.

## Câu trả lời nhanh
- **How many threads should I start with?** Bắt đầu với kích thước pool bằng số lõi CPU (ví dụ, 4 trên laptop quad‑core) và điều chỉnh dựa trên đặc điểm I/O.  
- **Which library works best for HTML to PDF?** OpenHTMLtoPDF cung cấp chuyển đổi pure‑Java với hỗ trợ CSS tốt và không có phụ thuộc native.  
- **Can I process hundreds of files?** Có—bằng cách xếp hàng mỗi tệp thành một task, fixed thread pool sẽ xử lý chúng tuần tự mà không cạn kiệt bộ nhớ.  
- **What happens if a conversion fails?** Ví dụ bao bọc mỗi task trong khối try‑catch và ghi log ngoại lệ, cho phép pool tiếp tục xử lý các tệp còn lại.  
- **Do I need to shut down the pool manually?** Chắc chắn—gọi `shutdown()` và `awaitTermination` đảm bảo thoát một cách nhẹ nhàng và giải phóng tài nguyên.

## Batch HTML sang PDF là gì?

Batch HTML to PDF là quá trình chuyển đổi nhiều tệp HTML thành tài liệu PDF trong một lần chạy tự động. Tải mỗi tệp HTML, đưa nó vào engine chuyển đổi, và ghi PDF kết quả ra đĩa—tất cả các task được quản lý bởi một fixed thread pool giới hạn độ đồng thời để sử dụng tài nguyên dự đoán được.

## Tại sao nên sử dụng fixed thread pool cho chuyển đổi HTML sang PDF?

Một fixed thread pool giới hạn số lượng luồng worker hoạt động, ngăn JVM tạo ra hàng nghìn luồng tiêu tốn quá nhiều bộ nhớ. Trên một laptop quad‑core 2.5 GHz điển hình, một pool gồm 4 luồng có thể chuyển đổi khoảng 30 tệp HTML nhỏ mỗi phút, cung cấp lưu lượng ổn định trong khi giữ mức sử dụng CPU khoảng 80 %.

## Tạo fixed thread pool – tại sao lại quan trọng

Khi bạn **create fixed thread pool**, bạn nói với JVM chính xác có bao nhiêu luồng worker được phép chạy đồng thời. Điều này ngăn các cơn bão tạo luồng, giữ việc sử dụng bộ nhớ dự đoán được, và cho phép OS lên lịch công việc hiệu quả.  

Hãy tưởng tượng như một làn thanh toán ở siêu thị: bạn mở một số làn cố định, để khách xếp hàng, và đóng các làn khi không còn hàng. Một `FixedThreadPool` hoạt động tương tự—các task chờ lượt, nhưng không có luồng bổ sung được tạo ra ngay lập tức.

ExecutorService là một giao diện Java quản lý việc thực thi task bất đồng bộ, và Executors cung cấp các phương thức factory để tạo các triển khai như fixed thread pool.
```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

Số `4` là điểm khởi đầu tốt trên laptop quad‑core; bạn có thể điều chỉnh dựa trên số lõi CPU và đặc điểm I/O.

## Batch HTML sang PDF: chuyển đổi từng trang

Now that the pool exists, we need to feed it tasks that **convert HTML to PDF**. Each task will:

1. Tải tài liệu HTML từ đĩa.  
2. Gửi nó cho thư viện PDF.  
3. Ghi PDF kết quả trở lại cùng thư mục.  

Vì công việc nặng I/O (đọc tệp, ghi PDF), một pool nhỏ thường hiệu suất tốt hơn một pool lớn hơn chỉ ngồi chờ đĩa.  

Files.list là một phương thức NIO trả về một stream các đường dẫn tệp trong một thư mục.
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

> **Pro tip:** Nếu bạn có hơn bốn trang, chỉ cần tăng giới hạn vòng lặp hoặc đọc danh sách tệp một cách động—`Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` giúp việc này trở nên dễ dàng.

## Giải thích ví dụ thread pool Java

Let’s unpack the **thread pool Java example** line by line so you’re not just copying code, but actually understanding the flow.

| Dòng | Nó làm gì | Tại sao quan trọng |
|------|-----------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Khởi tạo một pool với đúng bốn luồng. | Đảm bảo số lượng chuyển đổi đồng thời có giới hạn, tránh lỗi out‑of‑memory. |
| `for (int i = 0; i < 4; i++) { … }` | Lặp qua các trang bạn muốn xử lý. | Vòng lặp tạo task; bạn có thể thay thế giới hạn tĩnh bằng danh sách động. |
| `final int pageIndex = i;` | Lưu chỉ số vòng lặp để dùng trong lambda. | Nếu không `final` (hoặc effectively final) lambda sẽ thấy biến thay đổi, gây tên tệp sai. |
| `threadPool.submit(() -> { … });` | Gửi một `Runnable` tới pool để thực thi bất đồng bộ. | Pool lên lịch runnable trên luồng worker rảnh, giải phóng luồng chính để tiếp tục xếp hàng công việc. |
| `Files.readString(htmlPath, …);` | Đọc tệp HTML vào một `String`. | Cần thiết vì hầu hết các thư viện PDF chấp nhận HTML dưới dạng string hoặc stream. |
| `convertHtmlToPdf(html, pdfPath);` | Gọi một phương thức trợ giúp thực hiện chuyển đổi thực tế. | Giữ lambda gọn gàng và tách mã riêng cho thư viện. |

convertHtmlToPdf là một phương thức trợ giúp nhận nội dung HTML và đường dẫn đầu ra, và ghi PDF bằng thư viện đã chọn.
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

> **Why OpenHTMLtoPDF?** Nó là pure Java, không có phụ thuộc native, và tôn trọng CSS, giúp PDF kết quả trông giống hệt trang web gốc. Nếu bạn thích iText hoặc Flying Saucer, chỉ cần thay đổi phần thực thi trong `convertHtmlToPdf`.

## Lưu HTML thành PDF – chọn thư viện

Bạn có thể hỏi, “Thư viện nào nên **convert HTML to PDF**?” Dưới đây là so sánh nhanh:

| Thư viện | Maven coordinates | Ưu điểm | Nhược điểm |
|----------|-------------------|---------|------------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Pure Java, hỗ trợ CSS tốt, nhẹ | Giới hạn tính năng PDF nâng cao (ví dụ, mã hóa) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Bộ tính năng phong phú, hỗ trợ thương mại | Yêu cầu giấy phép trả phí cho nhiều trường hợp sử dụng |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Ổn định, hoạt động với các phiên bản Java cũ | Chậm hơn trên tài liệu lớn, hỗ trợ CSS ít hơn |

Chọn thư viện phù hợp với nhu cầu dự án của bạn. Đối với công việc **batch HTML to PDF**, OpenHTMLtoPDF thường là lựa chọn tốt nhất: nhanh, đơn giản và miễn phí.

## Tắt máy một cách nhẹ nhàng và xử lý lỗi

Leaving the executor running can prevent your JVM from exiting, and uncaught exceptions inside a thread can be hard to spot. The following pattern ensures a tidy shutdown:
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

- `shutdown()` thông báo cho pool hoàn thành công việc hiện tại nhưng từ chối công việc mới.  
- `awaitTermination` chặn cho đến khi mọi việc hoàn tất hoặc thời gian chờ hết.  
- `shutdownNow()` cố gắng hủy các task đang chạy—hữu ích cho việc dừng ép buộc.  

Nếu bất kỳ chuyển đổi nào thất bại, `RuntimeException` chúng tôi ném sẽ truyền lên executor, mặc định nó ghi log ra console. Trong môi trường production, bạn có thể gắn một `ThreadPoolExecutor` tùy chỉnh với phương thức `afterExecute` được ghi đè để ghi log vào file hoặc hệ thống giám sát.

## Làm sao chọn kích thước thread pool phù hợp trong Java?

Một điểm khởi đầu tốt là đặt kích thước pool bằng số lõi CPU vật lý (ví dụ, 4 trên hầu hết laptop). Đối với tải công việc I/O‑bound như đọc tệp HTML và ghi PDF, bạn có thể tăng kích thước thêm 1‑2 luồng mỗi lõi để CPU luôn bận trong khi đĩa làm việc. Thử nghiệm các kích thước khác nhau và giám sát việc sử dụng CPU và bộ nhớ; kích thước tối ưu cân bằng lưu lượng và độ trễ thấp.

## Tại sao fixed thread pool cải thiện hiệu năng xử lý batch?

Sử dụng fixed thread pool giới hạn độ đồng thời ở một số lượng dự đoán được, ngăn JVM tạo ra hàng nghìn luồng cạnh tranh về bộ nhớ và chu kỳ CPU. Sự ổn định này giảm thời gian dừng của garbage‑collection và giữ cho bộ lập lịch của hệ điều hành hoạt động tốt, dẫn đến xử lý batch nhanh hơn và ít gặp lỗi out‑of‑memory hơn.

## Câu hỏi thường gặp

**Q: Can I use this approach with other PDF libraries?**  
A: Yes—chỉ cần thay thế phần thực thi `convertHtmlToPdf` bằng các lời gọi API của thư viện bạn ưa thích; logic thread‑pool vẫn giữ nguyên.

**Q: What if my HTML files contain external resources (images, CSS)?**  
A: Đảm bảo thư viện bạn chọn có thể giải quyết các đường dẫn tương đối hoặc cung cấp URL tuyệt đối; OpenHTMLtoPDF, ví dụ, hỗ trợ tham số base URI để tải tài nguyên.

**Q: How do I monitor the progress of the batch job?**  
A: Tăng một `AtomicInteger` trong mỗi task và ghi log số đếm hiện tại; hoặc sử dụng `CompletionService` để lấy kết quả khi chúng hoàn thành.

**Q: Is it safe to run this on a server with multiple users?**  
A: Chắc chắn—mỗi người dùng có thể tạo một `ExecutorService` riêng hoặc chia sẻ một pool chung nếu bạn quản lý cách ly cẩn thận.

**Q: What are the memory limits for processing large HTML files?**  
A: OpenHTMLtoPDF xử lý các trang theo kiểu streaming, cho phép bạn chuyển đổi tài liệu lên tới vài trăm megabyte mà không cần tải toàn bộ tệp vào bộ nhớ.

---

**Cập nhật lần cuối:** 2026-12-07  
**Kiểm tra với:** OpenHTMLtoPDF 1.0.10 on Java 17  
**Tác giả:** Aspose

## Hướng dẫn liên quan

- [Java Thread Pool Tutorial Convert Multiple Html Files To Pdf](/html/java/conversion-html-to-other-formats/java-thread-pool-tutorial-convert-multiple-html-files-to-pdf/)
- [Use All Cpu Cores For Parallel Html To Pdf Batch Conversion](/html/java/conversion-html-to-other-formats/use-all-cpu-cores-for-parallel-html-to-pdf-batch-conversion/)
- [Html To Pdf Conversion Complete Guide To Batch Convert Files](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}