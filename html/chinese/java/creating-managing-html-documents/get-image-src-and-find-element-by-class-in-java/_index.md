---
category: general
date: 2026-12-19
description: 在 Java 中通过读取 HTML 文件、使用 XPath 解析，并按类选择元素来获取图像 src。遵循完整的逐步指南。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: zh
lastmod: 2026-12-19
og_description: 快速在 Java 中获取图像 src。本教程展示如何读取 HTML 文件，使用 XPath 进行解析，并按类名查找元素。
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: 在 Java 中获取图像 src – 完整指南：解析 HTML 并选择元素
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
title: 在 Java 中获取图像 src 并按类查找元素
url: /zh/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Java 中获取图像 src 并按类查找元素

如果您需要在 Java 中 **获取图像 src**，本教程将准确展示如何操作。阅读完本指南后，您将能够读取 HTML 文件，使用 XPath 进行解析，并通过 CSS 类定位元素——无需外部工具。

许多开发者会先抓取价格元素或缩略图，但常常在如何将文件 I/O、XPath 查询和 CSS 样式选择器组合到一个简洁的工作流中卡住。本文将逐步讲解每一步，说明每个 API 调用的意义，并提供完整可运行的示例，您可以直接复制粘贴到项目中。

## 您将学到的内容

* 如何使用现代解析器 **read html file java**。
* 如何使用 **parse html with xpath** 来定位任意节点。
* 如何使用类似 CSS 的选择器 **find element by class**。
* 如何 **select element xpath** 并安全地提取 `src` 属性。
* 常见陷阱，例如缺少命名空间、空节点以及编码问题。

您只需要 Java 17 或更高版本以及 [HtmlUnit](https://htmlunit.sourceforge.io/) 库（或任何兼容的 DOM 实现）。这些概念同样适用于 Jsoup、Selenium 或内置的 `javax.xml` API。

## 先决条件

| Requirement | Why it matters |
|-------------|----------------|
| Java 17+    | 提供 `var` 以及改进的 `Path` 处理。 |
| HtmlUnit 2.70+ (or similar) | 在同一包中提供 `HtmlDocument`、`HtmlNode`、XPath 和 CSS 选择器支持。 |
| Basic knowledge of HTML structure | 帮助您编写准确的 XPath 或 CSS 查询。 |

如果您更喜欢 Jsoup，请将 `HtmlDocument`/`HtmlNode` 调用替换为 `Jsoup.parse(...)`，并相应调整选择器语法——核心思路保持不变。

## 步骤 1：在 Java 中读取 HTML 文件

在进行任何查询之前，您必须将文件加载到 DOM 对象中。以下代码从本地文件路径创建一个 `HtmlDocument`。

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

**为什么这很重要：**  
读取文件为字符串可以保留原始编码，并让解析器使用内存中的表示。使用 `Files.readString`（自 Java 11 起可用）可避免 `InputStreamReader` 的冗余代码。

> **技巧提示：** 如果 HTML 声明的字符集不同于 UTF‑8，请先读取字节并让解析器检测编码：

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## 步骤 2：使用 XPath 解析 HTML 以定位价格

XPath 擅长在层次结构中导航。要提取包裹在 `<div class="price">…</div>` 中的价格，请使用以下查询。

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

**解释：**  
* `//div[@class='price']` 选择所有 `class` 属性等于 `"price"` 的 `<div>` 元素。  
* `evaluate(doc)` 返回一个 `NodeList`；我们取第一个项，因为我们期望每页只有一个价格。  
* `getTextContent()` 返回 `<div>` 内的原始文本，我们会使用 `trim` 去除空白。

### 边缘情况：多个类

如果元素拥有多个类，例如 `<div class="price highlighted">`，精确匹配将失效。此时请使用 `contains` 函数：

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## 步骤 3：使用 CSS 样式选择器查找缩略图图片

当您需要 **find element by class** 并获取图像 URL 时，CSS 选择器通常比 XPath 更简洁。HtmlUnit 的 `querySelector` 的工作方式类似于浏览器的 `document.querySelector`。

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

**为什么可行：**  
* `"img.thumbnail"` 匹配具有类 `"thumbnail"` 的 `<img>` 元素。  
* `getAttribute("src")` 返回 `src` 属性的精确值，这正是 **get image src** 问题的答案。

### 当 `src` 为相对路径时

如果 `src` 属性是相对 URL（如 `/images/thumb.jpg`），您可能需要将其转换为绝对 URL 以便后续处理：

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## 步骤 4：在单一工作流中结合 XPath 与 CSS 选择器

有时您需要对无法用 CSS 简单表达的节点使用 **select element xpath**，随后再切换到 CSS 选取其子元素。以下模式演示了这种混合方法。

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

**关键要点：**  
*XPath* 提供强大的层次定位能力，而 *CSS 选择器* 在基于类的快速查找上表现出色。将两者混合使用，可让您编写简洁、易读的代码，同时保持灵活性。

## 常见陷阱及规避方法

| Issue | Symptoms | Fix |
|-------|----------|-----|
| 返回空节点 | `priceNode` 或 `thumbnailImg` 为 `null` | 确认 HTML 实际包含该类/属性。对于多类值，请使用 `contains(@class, '…')`。 |
| 编码错误 | `priceNode.getTextContent()` 中出现乱码 | 使用正确的字符集读取文件，或让 HtmlUnit 自动检测。 |
| 相对 `src` | 输出显示 `/images/pic.jpg` 而非完整 URL | 使用 `new URL(base, relative)` 相对于文档的基准 URL 进行解析。 |
| 命名空间冲突（基于 XML 的 HTML） | XPath 抛出 `XPathExpressionException` | 注册 HTML 命名空间或使用 `//*[local-name()='div']` 形式的查询。 |

## 完整、可运行的示例

下面是一个独立的程序，您可以使用 `javac`/`java` 编译并运行。它演示了 **read html file java**、**parse html with xpath**、**find element by class** 和 **get image src**——全部在同一流程中。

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

**预期输出（假设示例 HTML 包含相关节点）：**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

如果任一节点缺失，程序会向 `stderr` 打印错误信息，便于调试。

## 结论

您现在已经掌握了在 Java 中 **get image src** 和 **find element by class** 的方法，步骤如下：

1. **读取 HTML 文件**（`read html file java`）。
2. **使用 XPath 解析 DOM**（`parse html with xpath`）。
3. **通过 CSS 选择器选择节点**（`select element xpath` when

## 接下来您应该学习什么？

以下教程涵盖与本指南紧密相关的主题，基于所示技术进行扩展。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方式。

- [遍历 NodeList Java – 读取 HTML 并获取图像 src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java 加载 html 文件 – 按类选择元素 – 完整操作指南](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [如何在 Java 中获取 HTML 元素的 CSS – 完整指南](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}