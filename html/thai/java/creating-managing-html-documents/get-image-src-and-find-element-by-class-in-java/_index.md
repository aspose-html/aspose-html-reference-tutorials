---
category: general
date: 2026-12-19
description: รับค่า src ของรูปภาพใน Java โดยอ่านไฟล์ HTML, แยกวิเคราะห์ด้วย XPath,
  และเลือกองค์ประกอบตามคลาส. ทำตามคู่มือขั้นตอนเต็มรูปแบบ.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: th
lastmod: 2026-12-19
og_description: รับค่า src ของรูปภาพใน Java อย่างรวดเร็ว บทแนะนำนี้แสดงวิธีอ่านไฟล์
  HTML, แยกวิเคราะห์ด้วย XPath, และค้นหาองค์ประกอบตามคลาส.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: ดึงค่า src ของรูปภาพใน Java – คู่มือเต็มสำหรับการแยกวิเคราะห์ HTML และเลือกองค์ประกอบ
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
title: ดึงค่า src ของรูปภาพและค้นหาองค์ประกอบโดยคลาสใน Java
url: /th/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# ดึงค่า src ของรูปภาพและค้นหาองค์ประกอบโดยคลาสใน Java

หากคุณต้อง **ดึงค่า src ของรูปภาพ** จากหน้า HTML ขณะทำงานใน Java บทเรียนนี้จะแสดงวิธีทำอย่างละเอียด เมื่ออ่านจบคุณจะสามารถอ่านไฟล์ HTML, แยกวิเคราะห์ด้วย XPath, และค้นหาองค์ประกอบโดยคลาส CSS — ไม่ต้องพึ่งเครื่องมือภายนอก

หลายคนเริ่มจากการดึงข้อมูลราคาหรือรูปภาพขนาดย่อ, แต่บ่อยครั้งเจออุปสรรคในการรวมการทำงานของ I/O, คำสั่ง XPath, และตัวเลือกสไตล์ CSS ไว้ในขั้นตอนเดียวที่เรียบง่าย บทความนี้จะอธิบายแต่ละขั้นตอน, ทำไมการเรียก API แต่ละอย่างถึงสำคัญ, และให้ตัวอย่างที่ทำงานได้เต็มรูปแบบที่คุณสามารถคัดลอก‑วางเข้าโปรเจคของคุณได้

## สิ่งที่คุณจะได้เรียน

* วิธี **อ่านไฟล์ html ด้วย Java** ด้วยตัวแยกวิเคราะห์สมัยใหม่
* วิธี **แยกวิเคราะห์ html ด้วย xpath** เพื่อค้นหาโหนดใด ๆ
* วิธี **ค้นหาองค์ประกอบโดยคลาส** ด้วยตัวเลือกแบบ CSS
* วิธี **เลือกองค์ประกอบด้วย xpath** และดึงแอตทริบิวต์ `src` อย่างปลอดภัย
* ปัญหาที่พบบ่อย เช่น การขาด namespace, โหนดเป็น null, และปัญหา encoding

คุณต้องมี Java 17 หรือใหม่กว่าและไลบรารี [HtmlUnit](https://htmlunit.sourceforge.io/) (หรือ DOM implementation ที่เข้ากันได้) แนวคิดนี้ยังใช้ได้กับ Jsoup, Selenium หรือ API `javax.xml` ที่มาพร้อม Java

## ข้อกำหนดเบื้องต้น

| Requirement | Why it matters |
|-------------|----------------|
| Java 17+    | ให้ `var` และการจัดการ `Path` ที่ดีขึ้น |
| HtmlUnit 2.70+ (หรือคล้ายกัน) | มี `HtmlDocument`, `HtmlNode`, XPath, และการสนับสนุน CSS‑selector ในแพคเกจเดียว |
| ความรู้พื้นฐานเกี่ยวกับโครงสร้าง HTML | ช่วยให้คุณสร้าง XPath หรือ CSS query ที่แม่นยำ |

หากคุณชอบใช้ Jsoup ให้แทนที่การเรียก `HtmlDocument`/`HtmlNode` ด้วย `Jsoup.parse(...)` และปรับไวยากรณ์ของ selector ตามนั้น — แนวคิดหลักยังคงเหมือนเดิม

## ขั้นตอนที่ 1: อ่านไฟล์ HTML ใน Java

ก่อนที่คุณจะ query อะไรก็ตาม คุณต้องโหลดไฟล์เข้าสู่วัตถุ DOM โค้ดต่อไปนี้สร้าง `HtmlDocument` จากพาธไฟล์ในเครื่อง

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

**ทำไมถึงสำคัญ:**  
การอ่านไฟล์เป็นสตริงช่วยรักษา encoding ดั้งเดิมและทำให้ parser ทำงานกับข้อมูลในหน่วยความจำได้ การใช้ `Files.readString` (พร้อมใช้งานตั้งแต่ Java 11) ทำให้หลีกเลี่ยงโค้ดซ้ำซ้อนของ `InputStreamReader`

> **Pro tip:** หาก HTML มี charset ที่ระบุแตกต่างจาก UTF‑8 ให้อ่านเป็นไบต์ก่อนแล้วให้ parser ตรวจจับ encoding เอง:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## ขั้นตอนที่ 2: แยกวิเคราะห์ HTML ด้วย XPath เพื่อค้นหาราคา

XPath มีความสามารถในการนำทางโครงสร้างแบบลำดับชั้นอย่างยอดเยี่ยม เพื่อดึงราคาที่อยู่ใน `<div class="price">…</div>` ให้ใช้ query ดังต่อไปนี้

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

**คำอธิบาย:**  
* `//div[@class='price']` เลือก `<div>` ใด ๆ ที่แอตทริบิวต์ `class` มีค่าเท่ากับ `"price"`  
* `evaluate(doc)` คืนค่า `NodeList`; เราเลือกรายการแรกเพราะคาดว่าหน้าจะมีราคาเดียว  
* `getTextContent()` คืนข้อความดิบภายใน `<div>` แล้วเราตัด whitespace ออก

### กรณีขอบ: มีหลายคลาส

หากองค์ประกอบมีหลายคลาส เช่น `<div class="price highlighted">` การแมตช์แบบเท่ากับจะล้มเหลว ให้ใช้ฟังก์ชัน `contains` แทน:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## ขั้นตอนที่ 3: ค้นหารูปภาพขนาดย่อด้วยตัวเลือกสไตล์ CSS

เมื่อคุณต้อง **ค้นหาองค์ประกอบโดยคลาส** และต้องการดึง URL ของรูปภาพ ตัวเลือก CSS มักสั้นกว่า XPath มากกว่า `querySelector` ของ HtmlUnit ทำงานเหมือน `document.querySelector` ของเบราว์เซอร์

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

**ทำไมวิธีนี้ถึงได้ผล:**  
* `"img.thumbnail"` จะจับ `<img>` ที่มีคลาส `"thumbnail"`  
* `getAttribute("src")` คืนค่าที่อยู่ของแอตทริบิวต์ `src` ซึ่งเป็นคำตอบของปัญหา **get image src**

### เมื่อ `src` เป็นแบบ relative

หากแอตทริบิวต์ `src` เป็น URL แบบ relative (`/images/thumb.jpg`) คุณอาจต้องการ URL แบบ absolute สำหรับการประมวลผลต่อไป:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## ขั้นตอนที่ 4: ผสาน XPath และ CSS selector ใน workflow เดียว

บางครั้งคุณต้อง **select element xpath** สำหรับโหนดที่ไม่สามารถอธิบายด้วย CSS ได้ง่าย แล้วจึงสลับไปใช้ CSS สำหรับโหนดลูก ตัวอย่างต่อไปนี้แสดงแนวทางแบบไฮบริด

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

**ข้อสรุปสำคัญ:**  
*XPath* ให้คุณกำหนดเป้าหมายแบบลำดับชั้นที่ทรงพลัง, ส่วน *CSS selector* เหมาะกับการค้นหาแบบคลาสอย่างรวดเร็ว การผสมผสานทำให้โค้ดกระชับ, อ่านง่ายโดยไม่เสียความยืดหยุ่น

## ปัญหาที่พบบ่อยและวิธีหลีกเลี่ยง

| Issue | Symptoms | Fix |
|-------|----------|-----|
| โหนดเป็น null | `priceNode` หรือ `thumbnailImg` เป็น `null` | ตรวจสอบว่า HTML มีคลาส/แอตทริบิวต์นั้นจริงหรือไม่ ใช้ `contains(@class, '…')` สำหรับค่าที่มีหลายคลาส |
| Encoding ผิด | ตัวอักษรใน `priceNode.getTextContent()` แสดงเป็นอักขระเสีย | อ่านไฟล์ด้วย charset ที่ถูกต้อง หรือให้ HtmlUnit ตรวจจับอัตโนมัติ |
| `src` เป็น relative | ผลลัพธ์แสดงเป็น `/images/pic.jpg` แทน URL เต็ม | แก้ไขด้วย `new URL(base, relative)` เพื่ออ้างอิง base URL ของเอกสาร |
| ขัดแย้ง namespace (HTML แบบ XML) | XPath โยน `XPathExpressionException` | ลงทะเบียน namespace ของ HTML หรือใช้ query แบบ `//*[local-name()='div']` |

## ตัวอย่างเต็มที่สามารถรันได้

ด้านล่างเป็นโปรแกรมที่สมบูรณ์แบบซึ่งคุณสามารถคอมไพล์และรันด้วย `javac`/`java` มันสาธิต **read html file java**, **parse html with xpath**, **find element by class**, และ **get image src** — ทั้งหมดในขั้นตอนเดียว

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

**ผลลัพธ์ที่คาดหวัง (สมมติว่า HTML ตัวอย่างมีโหนดที่เกี่ยวข้อง):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

หากโหนดใดหายไป โปรแกรมจะพิมพ์ข้อความข้อผิดพลาดไปที่ `stderr` ทำให้การดีบักเป็นเรื่องง่าย

## สรุป

คุณได้เรียนรู้วิธี **ดึงค่า src ของรูปภาพ** และ **ค้นหาองค์ประกอบโดยคลาส** ใน Java ด้วยขั้นตอน:

1. **อ่านไฟล์ HTML** (`read html file java`)
2. **แยกวิเคราะห์ DOM ด้วย XPath** (`parse html with xpath`)
3. **เลือกโหนดด้วย CSS selector** (`select element xpath` when

## คุณควรเรียนรู้อะไรต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งรวมตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยคุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบอื่นในโปรเจคของคุณ

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}