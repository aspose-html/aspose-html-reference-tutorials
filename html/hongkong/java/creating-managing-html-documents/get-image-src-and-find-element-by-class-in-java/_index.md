---
category: general
date: 2026-12-19
description: 在 Java 中透過讀取 HTML 檔案、使用 XPath 解析，並依類別選取元素，取得圖片 src。請遵循完整的逐步教學。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: zh-hant
lastmod: 2026-12-19
og_description: 快速在 Java 中取得圖片 src。本教學示範如何讀取 HTML 檔案、使用 XPath 解析，並依 class 找出元素。
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: 在 Java 中取得圖片 src – 完整指南：解析 HTML 與選取元素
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
title: 在 Java 中取得圖片 src 並以類別搜尋元素
url: /zh-hant/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Java 中取得圖像 src 並依 class 找元素

如果你在 Java 中需要從 HTML 頁面 **取得圖像 src**，本教學會完整示範如何操作。完成本指南後，你將能讀取 HTML 檔案、使用 XPath 解析，並依 CSS 類別定位元素——不需要外部工具。

許多開發者會先抓取價格元素或縮圖，但常常卡在如何在同一個乾淨的工作流程中結合檔案 I/O、XPath 查詢與 CSS 風格的選擇器。本篇文章會逐步說明每個步驟、解釋每個 API 呼叫的意義，並提供完整、可直接執行的範例，讓你直接複製貼上到專案中。

## 你將學會

* 如何使用現代解析器 **read html file java**。
* 如何使用 **parse html with xpath** 來定位任意節點。
* 如何使用類 CSS 選擇器 **find element by class**。
* 如何 **select element xpath** 並安全地擷取 `src` 屬性。
* 常見的陷阱，例如缺少命名空間、null 節點與編碼問題。

你只需要 Java 17 或更新版本，以及 [HtmlUnit](https://htmlunit.sourceforge.io/) 函式庫（或任何相容的 DOM 實作）。這些概念同樣適用於 Jsoup、Selenium，或內建的 `javax.xml` API。

## 前置條件

| 需求 | 為何重要 |
|------|----------|
| Java 17+ | 提供 `var` 以及改進的 `Path` 處理。 |
| HtmlUnit 2.70+ (or similar) | 在同一套件中提供 `HtmlDocument`、`HtmlNode`、XPath 與 CSS‑selector 支援。 |
| 基本的 HTML 結構知識 | 協助你編寫精確的 XPath 或 CSS 查詢。 |

如果你偏好使用 Jsoup，請將 `HtmlDocument`/`HtmlNode` 的呼叫改為 `Jsoup.parse(...)`，並相應調整選擇器語法——核心概念保持不變。

## 步驟 1：在 Java 中讀取 HTML 檔案

在執行任何查詢之前，你必須先將檔案載入為 DOM 物件。以下程式碼會從本機檔案路徑建立 `HtmlDocument`。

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

**為何重要：**  
將檔案以字串方式讀取可保留原始編碼，並讓解析器以記憶體中的表示方式運作。使用 `Files.readString`（自 Java 11 起可用）可避免 `InputStreamReader` 的樣板程式碼。

> **Pro tip:** 如果 HTML 宣告的字元集不同於 UTF‑8，請先讀取位元組，讓解析器自行偵測編碼：

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## 步驟 2：使用 XPath 解析 HTML 以定位價格

XPath 擅長在層級結構中導航。若要擷取包在 `<div class="price">…</div>` 內的價格，請使用以下查詢。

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

**說明：**  
* `//div[@class='price']` 會選取任何 `class` 屬性等於 "price" 的 `<div>`。  
* `evaluate(doc)` 會回傳 `NodeList`；我們取第一個項目，因為每頁預期只有一個價格。  
* `getTextContent()` 會回傳 `<div>` 內的原始文字，我們會使用 `trim` 去除空白。

### 邊緣情況：多個類別

如果元素有多個類別，例如 `<div class="price highlighted">`，精確匹配會失敗。此時請改用 `contains` 函式：

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## 步驟 3：使用類 CSS 選擇器找尋縮圖圖片

當你需要 **find element by class** 並取得圖片 URL 時，CSS 選擇器通常比 XPath 更簡潔。HtmlUnit 的 `querySelector` 如同瀏覽器的 `document.querySelector`。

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

**為何有效：**  
* `"img.thumbnail"` 會匹配具有 `"thumbnail"` 類別的 `<img>` 元素。  
* `getAttribute("src")` 會回傳 `src` 屬性的精確值，這就是 **get image src** 的解答。

### 當 `src` 為相對路徑時

如果 `src` 屬性是相對 URL（`/images/thumb.jpg`），你可能需要取得絕對 URL 以供後續處理：

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## 步驟 4：在單一工作流程中結合 XPath 與 CSS 選擇器

有時你需要對無法以 CSS 表示的節點使用 **select element xpath**，之後再切換到 CSS 取得子元素。以下範例示範此混合方式。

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

**重點摘要：**  
*XPath* 提供強大的階層定位能力，而 *CSS selectors* 則在快速基於類別的查找上表現優秀。將兩者混合使用，可讓你寫出簡潔、易讀的程式碼，同時不失彈性。

## 常見陷阱與避免方法

| 問題 | 徵兆 | 解決方式 |
|------|------|----------|
| 返回 null 節點 | `priceNode` 或 `thumbnailImg` 為 `null` | 確認 HTML 確實包含該類別/屬性。對多類別值使用 `contains(@class, '…')`。 |
| 編碼錯誤 | `priceNode.getTextContent()` 出現亂碼 | 使用正確的字元集讀取檔案，或讓 HtmlUnit 自動偵測。 |
| 相對 `src` | 輸出顯示 `/images/pic.jpg` 而非完整 URL | 使用 `new URL(base, relative)` 以文件的基礎 URL 解析。 |
| 命名空間衝突（基於 XML 的 HTML） | XPath 拋出 `XPathExpressionException` | 註冊 HTML 命名空間或使用 `//*[local-name()='div']` 之類的查詢。 |

## 完整、可執行的範例

以下是一個獨立的程式，你可以使用 `javac`/`java` 編譯與執行。它示範了 **read html file java**、**parse html with xpath**、**find element by class** 與 **get image src**——全部在同一流程中。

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

**預期輸出（假設範例 HTML 包含相關節點）：**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

如果任一節點缺失，程式會將錯誤訊息輸出至 `stderr`，讓除錯變得直接。

## 結論

你現在已掌握在 Java 中 **get image src** 與 **find element by class** 的方法，步驟如下：

1. **讀取 HTML 檔案**（`read html file java`）。
2. **使用 XPath 解析 DOM**（`parse html with xpath`）。
3. **透過 CSS 選擇器選取節點**（`select element xpath` when

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，建立在所示技巧之上。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助你精通更多 API 功能，並在專案中探索替代的實作方式。

- [遍歷 NodeList Java – 讀取 HTML 並取得圖像 src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java 載入 html 檔案 – 依類別選取元素 – 完整操作指南](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [如何在 Java 中從 HTML 元素取得 CSS – 完整指南](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}