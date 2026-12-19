---
category: general
date: 2026-12-19
description: HTML 파일을 읽고 XPath로 파싱한 뒤 클래스로 요소를 선택하여 Java에서 이미지 src를 가져옵니다. 전체 단계별
  가이드를 따라하세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: ko
lastmod: 2026-12-19
og_description: Java에서 이미지 src를 빠르게 가져오기. 이 튜토리얼에서는 HTML 파일을 읽고, XPath로 파싱하며, 클래스로
  요소를 찾는 방법을 보여줍니다.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Java에서 이미지 src 가져오기 – HTML을 파싱하고 요소를 선택하는 완전 가이드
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
title: Java에서 이미지 src 가져오기 및 클래스별 요소 찾기
url: /ko/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Get image src and find element by class in Java

Java에서 HTML 페이지의 **이미지 src**를 가져와야 할 때, 이 튜토리얼은 정확한 방법을 보여줍니다. 가이드를 끝까지 읽으면 HTML 파일을 읽고, XPath로 파싱하며, CSS 클래스별로 요소를 찾는 방법을 외부 도구 없이 구현할 수 있습니다.

많은 개발자가 가격 요소나 썸네일 이미지를 스크래핑하려고 시작하지만, 파일 I/O, XPath 쿼리, CSS‑스타일 선택자를 하나의 깔끔한 워크플로우에 결합하는 방법에서 자주 막히게 됩니다. 이 글은 각 단계를 차근차근 설명하고, 왜 각 API 호출이 중요한지 알려주며, 프로젝트에 바로 복사‑붙여넣기 할 수 있는 완전한 실행 예제를 제공합니다.

## What you’ll learn

* **read html file java**를 최신 파서로 읽는 방법
* **parse html with xpath**를 사용해 원하는 노드를 찾는 방법
* CSS‑유사 선택자를 이용해 **find element by class** 하는 방법
* **select element xpath**로 요소를 선택하고 `src` 속성을 안전하게 추출하는 방법
* 네임스페이스 누락, null 노드, 인코딩 문제와 같은 흔한 함정

Java 17 이상과 [HtmlUnit](https://htmlunit.sourceforge.io/) 라이브러리(또는 호환되는 DOM 구현)만 있으면 됩니다. 이 개념은 Jsoup, Selenium, 혹은 내장 `javax.xml` API에도 동일하게 적용됩니다.

## Prerequisites

| Requirement | Why it matters |
|-------------|----------------|
| Java 17+    | `var`와 향상된 `Path` 처리를 제공 |
| HtmlUnit 2.70+ (or similar) | `HtmlDocument`, `HtmlNode`, XPath, CSS‑selector 지원을 한 패키지에 제공 |
| Basic knowledge of HTML structure | 정확한 XPath 또는 CSS 쿼리를 작성하는 데 도움 |

Jsoup을 선호한다면 `HtmlDocument`/`HtmlNode` 호출을 `Jsoup.parse(...)` 로 교체하고 선택자 문법만 조정하면 됩니다—핵심 아이디어는 동일합니다.

## Step 1: Read the HTML file in Java

아무것도 쿼리하기 전에 파일을 DOM 객체로 로드해야 합니다. 아래 코드는 로컬 파일 경로에서 `HtmlDocument`를 생성합니다.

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

**Why this matters:**  
파일을 문자열로 읽으면 원본 인코딩이 보존되고 파서가 메모리 내 표현으로 작업할 수 있습니다. `Files.readString`(Java 11부터 사용 가능)을 사용하면 `InputStreamReader`의 번거로운 코드를 피할 수 있습니다.

> **Pro tip:** HTML에 선언된 charset가 UTF‑8과 다르면, 먼저 바이트를 읽고 파서가 인코딩을 감지하도록 하세요:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Step 2: Parse HTML with XPath to locate the price

XPath는 계층 구조를 탐색하는 데 뛰어납니다. `<div class="price">…</div>` 안에 있는 가격을 추출하려면 다음 쿼리를 사용합니다.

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

**Explanation:**  
* `//div[@class='price']`는 `class` 속성이 `"price"`와 정확히 일치하는 모든 `<div>`를 선택합니다.  
* `evaluate(doc)`은 `NodeList`를 반환하고, 페이지당 하나의 가격만 존재한다고 가정해 첫 번째 항목을 사용합니다.  
* `getTextContent()`는 `<div>` 내부의 원시 텍스트를 반환하며, `trim()`으로 공백을 제거합니다.

### Edge case: multiple classes

요소에 여러 클래스가 있는 경우, 예를 들어 `<div class="price highlighted">`와 같이 정확히 일치하지 않으므로 `contains` 함수를 사용합니다:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Step 3: Find the thumbnail image using a CSS‑style selector

**find element by class**와 동시에 이미지 URL을 얻어야 할 때, CSS 선택자는 XPath보다 간결할 때가 많습니다. HtmlUnit의 `querySelector`는 브라우저의 `document.querySelector`와 동일하게 동작합니다.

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

**Why this works:**  
* `"img.thumbnail"`은 클래스가 `"thumbnail"`인 `<img>` 요소와 매치됩니다.  
* `getAttribute("src")`는 `src` 속성의 정확한 값을 반환하며, 이는 **get image src** 문제의 답이 됩니다.

### When the `src` is relative

`src` 속성이 상대 URL(`/images/thumb.jpg`)인 경우, 후속 처리에 사용할 절대 URL이 필요할 수 있습니다:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Step 4: Combine XPath and CSS selectors in a single workflow

때로는 CSS로는 표현하기 어려운 노드에 대해 **select element xpath**를 사용하고, 그 자식 요소는 CSS로 찾는 것이 편리합니다. 아래 패턴은 그런 하이브리드 접근법을 보여줍니다.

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

**Key takeaway:**  
*XPath*는 강력한 계층 타깃팅을 제공하고, *CSS selectors*는 빠른 클래스 기반 조회에 뛰어납니다. 두 가지를 혼합하면 유연성을 잃지 않으면서도 간결하고 가독성 좋은 코드를 작성할 수 있습니다.

## Common pitfalls and how to avoid them

| Issue | Symptoms | Fix |
|-------|----------|-----|
| Null node returned | `priceNode` 또는 `thumbnailImg`가 `null` | HTML에 해당 클래스/속성이 실제로 존재하는지 확인하고, 다중 클래스 값에는 `contains(@class, '…')` 사용 |
| Wrong encoding | `priceNode.getTextContent()`에서 문자 깨짐 | 올바른 charset으로 파일을 읽거나 HtmlUnit이 자동 감지하도록 함 |
| Relative `src` | 출력이 `/images/pic.jpg`와 같이 절대 URL이 아님 | `new URL(base, relative)` 로 문서의 base URL에 대해 해결 |
| Namespace conflicts (XML‑based HTML) | XPath가 `XPathExpressionException`을 발생 | HTML 네임스페이스를 등록하거나 `//*[local-name()='div']` 형태의 쿼리 사용 |

## Full, runnable example

아래는 `javac`/`java`로 컴파일하고 실행할 수 있는 독립형 프로그램입니다. **read html file java**, **parse html with xpath**, **find element by class**, **get image src**를 한 흐름으로 보여줍니다.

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

**Expected output (assuming the sample HTML contains the relevant nodes):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

노드 중 하나라도 없으면 프로그램은 `stderr`에 오류 메시지를 출력하므로 디버깅이 쉽습니다.

## Conclusion

이제 Java에서 **get image src**와 **find element by class**를 수행하는 방법을 알게 되었습니다:

1. **HTML 파일 읽기** (`read html file java`)
2. **XPath로 DOM 파싱** (`parse html with xpath`)
3. **CSS 선택자로 노드 선택** (`select element xpath` when

## What Should You Learn Next?

다음 튜토리얼들은 이 가이드에서 배운 기술을 확장하는 관련 주제를 다룹니다. 각 리소스는 완전한 코드 예제와 단계별 설명을 포함해 추가 API 기능을 마스터하고 프로젝트에 다양한 구현 방식을 적용하도록 돕습니다.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}