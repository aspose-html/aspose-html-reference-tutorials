---
category: general
date: 2026-12-19
description: 學習如何在 Java 中載入 HTML 檔案並執行 JavaScript，並在頁面就緒後以簡單的延遲執行程式碼。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: zh-hant
lastmod: 2026-12-19
og_description: 載入 HTML 檔案並在 Java 中執行 JavaScript，請參考本指南。使用 HtmlUnit 及 setTimeout 在頁面載入後執行程式碼。
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: 載入 HTML 檔案並在 Java 中執行 JavaScript – 逐步指南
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
title: 如何在 Java 中載入 HTML 檔案並執行 JavaScript
url: /zh-hant/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中載入 HTML 檔案並執行 JavaScript

如果你需要 **load HTML file** 並在頁面載入完成後執行腳本，本指南會精確說明如何在 Java 中做到這點。你將看到一個完整、可執行的範例，載入本機 HTML 文件、排程 JavaScript 片段，並在腳本執行後印出確認訊息。

在頁面載入後執行程式碼是嵌入無頭瀏覽器或需要抓取動態內容時的常見需求。以下步驟同時說明如何 **run code after page** 渲染、如何 **execute when document ready**，以及如何使用可配置的 **delay script execution Java** 技術 **run JavaScript in Java**。

## 你將達成的目標

- 使用 HtmlUnit 函式庫載入本機 HTML 檔案。
- 使用 `setTimeout` 來 **delay script execution Java**，直至 DOM 準備完成。
- 將 JavaScript 區塊的訊息印到 Java 主控台。
- 了解替代方法與常見陷阱。

## 前置條件

- 已安裝 JDK 17 或更新版本。
- 具備 Java 以及 Maven（或 Gradle）依賴管理的基本知識。
- 一個名為 `dynamic.html` 的簡易 HTML 檔案，放置於可參考的資料夾中（例如 `src/main/resources`）。

---

## 步驟 1：將 HtmlUnit 加入專案

HtmlUnit 提供支援完整 JavaScript 的無頭瀏覽器。將以下 Maven 依賴（或等效的 Gradle 條目）加入你的專案：

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Pro tip:** 使用最新的穩定版 HtmlUnit，以獲得安全性修補與改進的 JavaScript 支援。

## 步驟 2：載入 HTML 檔案

建立一個含有 `main` 方法的 Java 類別。第一步是將 **load HTML file** 載入 `HtmlPage` 物件。HtmlUnit 會將該檔案視為一般的網頁，因而其中的所有腳本皆可執行。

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

`WebClient` 的行為類似瀏覽器，`getPage` **loads the HTML file** 並自動解析 DOM。

## 步驟 3：排程腳本於頁面就緒後執行

為了 **run code after page** 載入，我們使用瀏覽器的 `window.setTimeout` 函式。這模仿了網頁開發中常見的 “execute when document ready” 模式。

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

**Why use `setTimeout`?**  
`setTimeout` 設定延遲為 `0` 時，會將回呼函式推至 JavaScript 事件佇列的最後，確保 DOM 完全建構。這是在無頭環境中最可靠的 **execute when document ready** 方式。

## 步驟 4：在 Java 中捕獲結果

HtmlUnit 會將 `alert` 呼叫轉發給 Java 的 `AlertHandler`。安裝自訂的處理程式後，你即可捕獲 JavaScript 區塊印出的訊息。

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

執行程式後，你應該會看到：

```
Alert from JavaScript: JavaScript has finished.
```

主控台訊息確認 **run JavaScript in Java** 步驟成功，且腳本已於 **after the page** 完成載入後執行。

## 替代方案：使用 JavaFX WebView 進行 UI‑based 腳本

如果需要圖形化瀏覽器而非無頭瀏覽器，JavaFX 的 `WebView` 亦支援 `setOnSucceeded` 回呼，讓你 **run code after page** 渲染。原理相同——監聽 `Worker.State.SUCCEEDED` 事件，然後使用 `engine.executeScript(...)` 注入 JavaScript。

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

當你需要視覺驗證或使用者互動時，此方法相當有用。

## 邊緣情況與常見陷阱

| Situation | What to watch for | Recommended fix |
|-----------|-------------------|-----------------|
| **JavaScript disabled** | HtmlUnit 預設啟用 JavaScript，但自訂的 `WebClient` 可能會關閉它。 | 確保 `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Large script delays** | 使用過長的 timeout（例如 `setTimeout(..., 5000)`）會導致測試不穩定。 | 保持延遲最小；依賴 `waitForBackgroundJavaScript` 來同步。 |
| **File not found** | 相對路徑在 IDE 與命令列間可能不同。 | 如範例所示使用 `File.toURI().toURL()` 產生絕對的 `file:` URL。 |
| **Alert suppression** | 若未設定處理程式，HtmlUnit 可能會吞掉 alert。 | 在載入頁面前註冊 `AlertHandler`。 |

## 完整、可執行的範例

以下是完整的 Java 類別，你可以複製到 Maven 專案中。它包含所有匯入、HtmlUnit 依賴說明，以及上述步驟。

```java
package com.example.htmlloader;

import com.gargoylesoftware.htmlunit.*;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
import java.io.File;

/**
 * Demonstrates how to load an HTML file and run JavaScript in Java.
 * The script is scheduled with setTimeout to ensure it runs after the document is ready.
 */
public class HtmlLoader {
    public static void main(String[] args) {
        // Create a WebClient that simulates Chrome
        try (WebClient webClient = new WebClient(BrowserVersion.CHROME)) {
            // Enable JavaScript and disable CSS for speed
            webClient.getOptions().setJavaScriptEnabled(true);
            webClient.getOptions().setCssEnabled(false);
            webClient.getOptions().setThrowExceptionOnScriptError(false);

            // Register an alert handler to capture JavaScript alerts
            webClient.setAlertHandler((page, message) ->
                System.out.println("Alert from JavaScript: " + message)
            );

            // Load the local HTML file
            File htmlFile = new File("src/main/resources/dynamic.html");
            String url = htmlFile.toURI().toURL().toString();
            HtmlPage page = webClient.getPage(url);

            // Wait for any background JavaScript (e.g., timers) to start
            webClient.waitForBackgroundJavaScriptStartingBefore(1000);

            // JavaScript to be executed


## 接下來你應該學習什麼？

以下教學涵蓋與本指南技術密切相關的主題。每個資源皆提供完整可運作的程式碼範例與逐步說明，協助你精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [在 Java 中執行 JavaScript – 從 HTML 執行 JS](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async：在 Java 中執行 JavaScript 並更新 HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [在 Java 中渲染 HTML – 完整指南：等待頁面載入與 Query Selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}