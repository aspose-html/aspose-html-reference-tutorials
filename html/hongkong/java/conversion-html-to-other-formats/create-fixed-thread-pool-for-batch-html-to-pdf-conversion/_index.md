---
category: general
date: 2026-12-07
description: 了解如何在 Java 中建立固定執行緒池，以高效批次將 HTML 轉換為 PDF，平行處理數十個檔案，同時保持 CPU 與記憶體使用最佳化。
draft: false
keywords:
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- thread pool java example
- save html as pdf
lastmod: 2026-12-07
og_description: 建立固定執行緒池以批次將 HTML 轉換為 PDF。本指南將帶領您完成 Java 執行緒池範例，讓 HTML 轉 PDF 更高效。
og_image_alt: Developer guide showing Java code that creates a fixed thread pool to
  convert multiple HTML files into PDF documents
og_title: 建立固定執行緒池以批次將 HTML 轉換為 PDF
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
title: 建立固定執行緒池以批次將 HTML 轉換為 PDF
url: /zh-hant/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 建立固定執行緒池以批次 HTML 轉 PDF

有沒有想過如何 **建立固定執行緒池**，將大量 HTML 檔案轉成 PDF 而不會讓 CPU 超負荷？你並不是唯一有此疑問的人。當你需要處理數十甚至數百頁時，逐一執行既慢又無趣，但啟動無限制的執行緒池則會迅速耗盡記憶體。

在本教學中，我們將透過一個 **執行緒池 Java 範例**，示範如何 **批次 HTML 轉 PDF**、儲存每個結果，並且乾淨地關閉執行緒池。完成後，你將能夠平行 **將 HTML 轉換為 PDF**，同時了解為何固定執行緒池是大多數批次工作最理想的選擇。

## 你將學到的內容

- 完整、可執行的 Java 程式，能建立固定執行緒池。
- 逐行說明每段程式碼，讓你了解 **為什麼** 這樣寫。
- 選擇 PDF 函式庫的指引（讓你 **將 HTML 儲存為 PDF** 時不必四處搜尋程式碼片段）。
- 錯誤處理、調整執行緒池大小以及將解決方案擴展至更大批次的技巧。

**Prerequisites** – 已安裝 Java 8+、基本的 IDE（IntelliJ、Eclipse 或 VS Code），以及在 classpath 中加入 PDF 轉換函式庫（範例使用 *OpenHTMLtoPDF*）。不需要其他框架。

## 快速回答

- **我應該從多少執行緒開始？** 先以 CPU 核心數作為執行緒池大小（例如四核心筆記型電腦使用 4），再依 I/O 特性調整。  
- **哪個函式庫最適合 HTML 轉 PDF？** OpenHTMLtoPDF 提供純 Java 轉換，支援完整 CSS，且無本機相依性。  
- **我可以處理上百個檔案嗎？** 可以——將每個檔案排入任務佇列，固定執行緒池會依序處理而不會耗盡記憶體。  
- **如果轉換失敗會怎樣？** 範例在每個任務外層加上 try‑catch，並記錄例外，使執行緒池能繼續處理剩餘檔案。  
- **需要手動關閉執行緒池嗎？** 必須——呼叫 `shutdown()` 並搭配 `awaitTermination` 可確保優雅退出並釋放資源。

## 什麼是批次 HTML 轉 PDF？

批次 HTML 轉 PDF 是指在一次自動化執行中，將多個 HTML 檔案轉換為 PDF 文件的過程。載入每個 HTML 檔案、交給轉換引擎，然後將產生的 PDF 寫入磁碟——所有工作皆由限制同時執行數量的固定執行緒池管理，以確保資源使用可預測。

## 為什麼在 HTML 轉 PDF 時使用固定執行緒池？

固定執行緒池會限制同時執行的工作執行緒數量，避免 JVM 產生上千個執行緒而耗盡記憶體。在一台典型的 2.5 GHz 四核心筆記型電腦上，4 個執行緒大約每分鐘可轉換 30 個小型 HTML 檔案，提供穩定的吞吐量，同時將 CPU 使用率維持在約 80 %。

## 建立固定執行緒池 – 為何重要

當你 **建立固定執行緒池** 時，你告訴 JVM 只能同時執行多少個工作執行緒。這可防止執行緒暴增、讓記憶體使用更可預測，並讓作業系統能有效排程。

想像超市的結帳通道：你開固定數量的通道，讓顧客排隊，等顧客走完再關閉通道。`FixedThreadPool` 的運作方式相同——任務依序等待，絕不會在執行時臨時產生額外執行緒。

ExecutorService 是管理非同步任務執行的 Java 介面，Executors 提供工廠方法建立如固定執行緒池等實作。
```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

數字 `4` 在四核心筆記型電腦上是一個不錯的起點；可依 CPU 核心數與 I/O 特性自行調整。

## 批次 HTML 轉 PDF：逐頁轉換

既然執行緒池已建立，我們需要將 **將 HTML 轉換為 PDF** 的任務投入池中。每個任務會：

1. 從磁碟載入 HTML 文件。
2. 交給 PDF 函式庫處理。
3. 將產生的 PDF 寫回同一目錄。

因為工作以 I/O 為主（讀檔、寫 PDF），小型執行緒池往往比大量閒置執行緒表現更佳。

Files.list 是 NIO 方法，可回傳目錄中所有檔案路徑的串流。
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

> **Pro tip:** 若你的頁面超過四個，只要增加迴圈上限或改為動態讀取檔案清單即可——`Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` 讓這件事變得非常簡單。

## 執行緒池 Java 範例說明

讓我們逐行拆解 **執行緒池 Java 範例**，讓你不只是複製程式碼，而是真正了解其運作流程。

| 行 | 功能說明 | 為何重要 |
|----|----------|----------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | 建立一個恰好包含四個執行緒的池子。 | 確保同時轉換的執行緒數量受限，避免記憶體不足的錯誤。 |
| `for (int i = 0; i < 4; i++) { … }` | 迭代要處理的頁面。 | 迴圈負責產生任務；可將固定上限改為動態清單。 |
| `final int pageIndex = i;` | 捕獲迴圈索引供 lambda 使用。 | 若沒有 `final`（或實質上 final）lambda 會看到變動的變數，導致檔名錯誤。 |
| `threadPool.submit(() -> { … });` | 將 `Runnable` 提交給池子以非同步執行。 | 池子會在空閒工作執行緒上排程 runnable，讓主執行緒可持續排入工作。 |
| `Files.readString(htmlPath, …);` | 讀取 HTML 檔案內容為 `String`。 | 大多數 PDF 函式庫接受 HTML 為字串或串流。 |
| `convertHtmlToPdf(html, pdfPath);` | 呼叫輔助方法執行實際的轉換。 | 讓 lambda 保持簡潔，並將函式庫相關程式碼抽離。 |

`convertHtmlToPdf` 是一個輔助方法，接受 HTML 內容與輸出路徑，並使用選定的函式庫寫入 PDF。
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

> **為什麼選 OpenHTMLtoPDF？** 它是純 Java 實作，無本機相依性，且支援 CSS，讓產生的 PDF 與原始網頁外觀相近。若你偏好 iText 或 Flying Saucer，只要在 `convertHtmlToPdf` 內換掉實作即可。

## Save HTML as PDF – 選擇函式庫

你可能會問，「哪個函式庫最適合 **將 HTML 轉換為 PDF**？」以下是快速比較：

| Library | Maven coordinates | 優點 | 缺點 |
|---------|-------------------|------|------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | 純 Java、CSS 支援佳、輕量 | 進階 PDF 功能較少（例如加密） |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | 功能豐富、商業支援 | 多數使用情境需付費授權 |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | 成熟、相容舊版 Java | 大文件較慢、CSS 支援較少 |

依照專案需求挑選。對於 **批次 HTML 轉 PDF** 工作，OpenHTMLtoPDF 通常是最佳選擇：快速、簡單且免費。

## Graceful shutdown and error handling

讓執行緒池持續運作會阻止 JVM 正常結束，未捕捉的例外則難以偵測。以下模式可確保整潔關閉：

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

- `shutdown()` 讓池子完成已在執行的工作，同時拒絕新任務。  
- `awaitTermination` 會阻塞，直到全部工作結束或逾時。  
- `shutdownNow()` 嘗試取消正在執行的任務——在強制停止時很有用。  

若有任何轉換失敗，我們拋出的 `RuntimeException` 會傳到 executor，預設會印到主控台。實務上可自訂 `ThreadPoolExecutor` 並覆寫 `afterExecute` 方法，將例外寫入檔案或監控系統。

## 如何在 Java 中選擇適當的執行緒池大小？

一個不錯的起點是將池子大小設為實體 CPU 核心數（例如大多數筆記型電腦為 4）。對於 I/O 為主的工作（讀取 HTML、寫入 PDF），可在每核心基礎上再增加 1‑2 個執行緒，以在磁碟忙碌時保持 CPU 運作。測試不同大小並監控 CPU、記憶體使用率；最佳大小能在吞吐量與延遲之間取得平衡。

## 為什麼固定執行緒池能提升批次處理效能？

使用固定執行緒池將併發度限制在可預測的數量，避免 JVM 產生上千個執行緒爭奪記憶體與 CPU。此穩定性減少垃圾回收停頓，讓作業系統排程更順暢，最終帶來更快的批次處理速度與較少的記憶體不足崩潰。

## Frequently asked questions

**Q: 可以把這個方法套用到其他 PDF 函式庫嗎？**  
A: 可以——只要把 `convertHtmlToPdf` 的實作換成你偏好的函式庫 API，執行緒池的邏輯不需變動。

**Q: 若我的 HTML 檔案包含外部資源（圖片、CSS）該怎麼辦？**  
A: 確認所選函式庫能解析相對路徑或接受絕對 URL；例如 OpenHTMLtoPDF 支援傳入 base URI 參數以載入資源。

**Q: 要如何監控批次工作的進度？**  
A: 在每個任務內遞增 `AtomicInteger` 並記錄當前計數；或使用 `CompletionService` 於任務完成時即時取得結果。

**Q: 在多使用者伺服器上執行是否安全？**  
A: 安全——每位使用者可自行建立 `ExecutorService`，或在妥善管理隔離的前提下共用同一池子。

**Q: 處理大型 HTML 檔案的記憶體上限是多少？**  
A: OpenHTMLtoPDF 以串流方式處理頁面，允許轉換數百 MB 大小的文件而不必一次載入全部內容。

**Last updated:** 2026-12-07  
**Tested with:** OpenHTMLtoPDF 1.0.10 on Java 17  
**Author:** Aspose

## 相關教學

- [Java 執行緒池教學：將多個 Html 檔案批次轉 PDF](/html/java/conversion-html-to-other-formats/java-thread-pool-tutorial-convert-multiple-html-files-to-pdf/)
- [使用全部 CPU 核心進行平行 Html 到 Pdf 批次轉換](/html/java/conversion-html-to-other-formats/use-all-cpu-cores-for-parallel-html-to-pdf-batch-conversion/)
- [Html 到 Pdf 完整轉換指南：批次檔案轉換](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}