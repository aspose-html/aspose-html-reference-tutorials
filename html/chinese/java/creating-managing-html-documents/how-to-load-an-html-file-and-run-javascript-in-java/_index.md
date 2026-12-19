---
category: general
date: 2026-12-19
description: 学习如何在 Java 中加载 HTML 文件并运行 JavaScript，在页面就绪后通过简单的延迟执行代码。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: zh
lastmod: 2026-12-19
og_description: 使用本指南在 Java 中加载 HTML 文件并运行 JavaScript。使用 HtmlUnit 和 setTimeout 在页面加载后执行代码。
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: 在 Java 中加载 HTML 文件并运行 JavaScript – 步骤指南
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
title: 如何在 Java 中加载 HTML 文件并运行 JavaScript
url: /zh/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何在 Java 中加载 HTML 文件并运行 JavaScript

如果您需要 **加载 HTML 文件** 并在页面加载完成后运行脚本，本指南将向您展示在 Java 中的具体实现方法。您将看到一个完整的、可运行的示例，它加载本地 HTML 文档，安排一个 JavaScript 代码片段，并在脚本执行后打印确认信息。

在页面加载后运行代码是嵌入无头浏览器或抓取动态内容时的常见需求。在下面的步骤中，我们还会介绍如何 **在页面渲染后运行代码**、如何 **在文档就绪时执行**，以及如何使用可配置的 **延迟脚本执行 Java** 技术来 **在 Java 中运行 JavaScript**。

## 您将实现的目标

- 使用 HtmlUnit 库加载本地 HTML 文件。
- 使用 `setTimeout` **延迟脚本执行 Java**，直至 DOM 准备就绪。
- 将 JavaScript 块中的消息打印到 Java 控制台。
- 了解替代方案和常见陷阱。

## 前置条件

- 已安装 JDK 17 或更高版本。
- 具备 Java 和 Maven（或 Gradle）依赖管理的基础知识。
- 一个名为 `dynamic.html` 的简单 HTML 文件，放置在可引用的文件夹中（例如 `src/main/resources`）。

---

## 步骤 1：将 HtmlUnit 添加到项目中

HtmlUnit 提供了一个完全支持 JavaScript 的无头浏览器。请在项目中添加以下 Maven 依赖（或等效的 Gradle 条目）：

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **技巧提示：** 使用最新的稳定版 HtmlUnit，以获得安全补丁和改进的 JavaScript 支持。

## 步骤 2：加载 HTML 文件

创建一个带有 `main` 方法的 Java 类。第一步是将 **HTML 文件加载** 到 `HtmlPage` 对象中。HtmlUnit 将该文件视为普通网页，因此其中的所有脚本都可执行。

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

`WebClient` 的行为类似浏览器，`getPage` 在自动解析 DOM 的同时 **加载 HTML 文件**。

## 步骤 3：安排脚本在页面就绪后运行

要 **在页面加载后运行代码**，我们使用浏览器的 `window.setTimeout` 函数。这模拟了 Web 开发中常用的 “文档就绪时执行” 模式。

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

**为什么使用 `setTimeout`？**  
延迟为 `0` 的 `setTimeout` 会将回调函数推到 JavaScript 事件队列的末尾，确保 DOM 完全构建。这是在无头环境中 **文档就绪时执行** 的最可靠方式。

## 步骤 4：在 Java 中捕获结果

HtmlUnit 会将 `alert` 调用转发给 Java 的 `AlertHandler`。通过安装自定义处理器，您可以捕获 JavaScript 块中打印的消息。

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

运行程序后，您应该会看到：

```
Alert from JavaScript: JavaScript has finished.
```

控制台信息确认了 **在 Java 中运行 JavaScript** 步骤成功，并且脚本已在 **页面加载完成后** 执行。

## 替代方案：使用 JavaFX WebView 进行基于 UI 的脚本

如果您需要图形化浏览器而非无头浏览器，JavaFX 的 `WebView` 也支持 `setOnSucceeded` 回调，允许您 **在页面渲染后运行代码**。原理相同——监听 `Worker.State.SUCCEEDED` 事件，然后使用 `engine.executeScript(...)` 注入 JavaScript。

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

当您需要可视化验证或用户交互时，此方法非常有用。

## 边缘情况和常见陷阱

| 情况 | 需要注意的点 | 推荐的解决方案 |
|-----------|-------------------|-----------------|
| **JavaScript 已禁用** | HtmlUnit 默认启用 JavaScript，但自定义的 `WebClient` 可能会将其关闭。 | 确保 `webClient.getOptions().setJavaScriptEnabled(true);` |
| **脚本延迟过长** | 使用较大的超时时间（例如 `setTimeout(..., 5000)`）可能导致测试不稳定。 | 保持延迟最小；依赖 `waitForBackgroundJavaScript` 进行同步。 |
| **文件未找到** | 相对路径在 IDE 与命令行之间可能不同。 | 如示例所示使用 `File.toURI().toURL()` 生成绝对的 `file:` URL。 |
| **Alert 被抑制** | 如果未设置处理器，HtmlUnit 可能会吞掉 alert。 | 在加载页面之前注册 `AlertHandler`。 |

## 完整、可运行的示例

下面是完整的 Java 类，您可以复制到 Maven 项目中。它包含所有导入、HtmlUnit 依赖说明以及上述步骤。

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


## 接下来您可以学习什么？

以下教程涵盖与本指南技术密切相关的主题。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方案。

- [在 Java 中执行 JavaScript – 从 HTML 运行 JS](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async：在 Java 中运行 JavaScript 并更新 HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [在 Java 中渲染 HTML – 完整指南：等待页面加载与 Query Selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}