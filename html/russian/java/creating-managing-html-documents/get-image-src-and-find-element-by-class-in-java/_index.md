---
category: general
date: 2026-12-19
description: Получить src изображения в Java, читая HTML‑файл, парся его с помощью
  XPath и выбирая элемент по классу. Следуйте полному пошаговому руководству.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: ru
lastmod: 2026-12-19
og_description: Быстро получить src изображения в Java. Этот учебник показывает, как
  прочитать HTML‑файл, разобрать его с помощью XPath и найти элементы по классу.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Получить src изображения в Java – полное руководство по парсингу HTML и
  выбору элементов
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
title: Получить src изображения и найти элемент по классу в Java
url: /ru/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Получить src изображения и найти элемент по классу в Java

Если вам нужно **получить src изображения** со страницы HTML при работе на Java, этот учебник покажет вам, как это сделать. К концу руководства вы сможете читать HTML‑файл, разбирать его с помощью XPath и находить элементы по их CSS‑классу — без внешних инструментов.

Многие разработчики начинают с извлечения элемента цены или миниатюры изображения, но часто сталкиваются с тем, как объединить работу с файловой системой, запросы XPath и селекторы в стиле CSS в едином, чистом рабочем процессе. Эта статья пошагово объясняет каждый шаг, раскрывает, почему каждый вызов API важен, и предоставляет полностью готовый пример, который можно скопировать и вставить в ваш проект.

## Что вы узнаете

* Как **читать html файл java** с использованием современного парсера.  
* Как **парсить html с помощью xpath** для поиска любого узла.  
* Как **найти элемент по классу** с помощью CSS‑подобного селектора.  
* Как **выбрать элемент xpath** и безопасно извлечь атрибут `src`.  
* Распространённые подводные камни, такие как отсутствие пространств имён, нулевые узлы и проблемы с кодировкой.

Вам понадобится только Java 17 или новее и библиотека [HtmlUnit](https://htmlunit.sourceforge.io/) (или любая совместимая реализация DOM). Концепции одинаково применимы к Jsoup, Selenium или встроенным API `javax.xml`.

## Требования

| Требование | Почему это важно |
|-------------|-------------------|
| Java 17+    | Обеспечивает `var` и улучшенную работу с `Path`. |
| HtmlUnit 2.70+ (or similar) | Предоставляет `HtmlDocument`, `HtmlNode`, XPath и поддержку CSS‑селекторов в одном пакете. |
| Basic knowledge of HTML structure | Помогает составлять точные запросы XPath или CSS. |

Если вы предпочитаете Jsoup, замените вызовы `HtmlDocument`/`HtmlNode` на `Jsoup.parse(...)` и соответственно скорректируйте синтаксис селектора — основные идеи остаются теми же.

## Шаг 1: Чтение HTML‑файла в Java

Прежде чем выполнять какие‑либо запросы, необходимо загрузить файл в объект DOM. Следующий код создаёт `HtmlDocument` из локального пути к файлу.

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

**Почему это важно:**  
Чтение файла как строки сохраняет исходную кодировку и позволяет парсеру работать с представлением в памяти. Использование `Files.readString` (доступно, начиная с Java 11) избавляет от шаблонного кода `InputStreamReader`.

> **Pro tip:** Если HTML содержит объявленную кодировку, отличную от UTF‑8, сначала прочитайте байты и позвольте парсеру определить кодировку:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Шаг 2: Парсинг HTML с помощью XPath для поиска цены

XPath отлично подходит для навигации по иерархическим структурам. Чтобы извлечь цену, заключённую в `<div class="price">…</div>`, используйте следующий запрос.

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
* `//div[@class='price']` выбирает любой `<div>`, у которого атрибут `class` равен `"price"`.  
* `evaluate(doc)` возвращает `NodeList`; мы берём первый элемент, потому что ожидаем одну цену на страницу.  
* `getTextContent()` возвращает сырой текст внутри `<div>`, который мы обрезаем, чтобы удалить пробелы.

### Пограничный случай: несколько классов

Если элемент имеет несколько классов, например `<div class="price highlighted">`, точное совпадение не сработает. Используйте функцию `contains` вместо этого:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Шаг 3: Поиск миниатюры изображения с помощью CSS‑подобного селектора

Когда нужно **найти элемент по классу** и одновременно получить URL изображения, CSS‑селектор часто короче, чем XPath. `querySelector` в HtmlUnit работает так же, как `document.querySelector` в браузере.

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
* `"img.thumbnail"` соответствует элементу `<img>`, у которого есть класс `"thumbnail"`.  
* `getAttribute("src")` возвращает точное значение атрибута `src`, что и является ответом на задачу **get image src**.

### Когда `src` относительный

Если атрибут `src` содержит относительный URL (`/images/thumb.jpg`), вероятно, вам понадобится абсолютный URL для дальнейшей обработки:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Шаг 4: Комбинирование XPath и CSS‑селекторов в едином рабочем процессе

Иногда необходимо **select element xpath** для узла, который трудно выразить с помощью CSS, а затем переключиться на CSS для дочернего элемента. Следующий шаблон демонстрирует такой гибридный подход.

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
*XPath* даёт мощные возможности иерархического таргетинга, тогда как *CSS‑селекторы* превосходны для быстрых поисков по классам. Их сочетание позволяет писать лаконичный, читаемый код без потери гибкости.

## Распространённые подводные камни и как их избежать

| Проблема | Симптомы | Решение |
|----------|----------|---------|
| Null node returned | `priceNode` or `thumbnailImg` is `null` | Убедитесь, что HTML действительно содержит нужный класс/атрибут. Используйте `contains(@class, '…')` для значений с несколькими классами. |
| Wrong encoding | Garbled characters in `priceNode.getTextContent()` | Читайте файл с правильной кодировкой или позвольте HtmlUnit автоматически определить её. |
| Relative `src` | Output shows `/images/pic.jpg` instead of a full URL | Разрешите относительный путь относительно базового URL документа с помощью `new URL(base, relative)`. |
| Namespace conflicts (XML‑based HTML) | XPath throws `XPathExpressionException` | Зарегистрируйте пространство имён HTML или используйте запросы вида `//*[local-name()='div']`. |

## Полный, исполняемый пример

Ниже представлена автономная программа, которую можно скомпилировать и запустить с помощью `javac`/`java`. Она демонстрирует **read html file java**, **parse html with xpath**, **find element by class** и **get image src** — всё в одном потоке.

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

Если один из узлов отсутствует, программа выводит сообщение об ошибке в `stderr`, что упрощает отладку.

## Заключение

Теперь вы знаете, как **получить src изображения** и **найти элемент по классу** в Java, выполнив следующие шаги:

1. **Reading the HTML file** (`read html file java`).  
2. **Parsing the DOM with XPath** (`parse html with xpath`).  
3. **Selecting nodes via CSS selectors** (`select element xpath` when

## Что стоит изучить дальше?

Следующие учебники охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогая вам освоить дополнительные возможности API и исследовать альтернативные подходы в ваших проектах.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}