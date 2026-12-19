---
category: general
date: 2026-12-19
description: احصل على مصدر الصورة في جافا عن طريق قراءة ملف HTML، وتحليلها باستخدام
  XPath، واختيار العنصر حسب الفئة. اتبع دليلًا كاملاً خطوة بخطوة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: ar
lastmod: 2026-12-19
og_description: احصل على مصدر الصورة في جافا بسرعة. يوضح هذا الدرس كيفية قراءة ملف
  HTML، وتحليله باستخدام XPath، والعثور على العناصر حسب الفئة.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: الحصول على src للصورة في جافا – دليل كامل لتحليل HTML واختيار العناصر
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
title: الحصول على src الصورة والعثور على العنصر حسب الفئة في جافا
url: /ar/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# الحصول على src للصورة وإيجاد العنصر حسب الفئة في Java

إذا كنت بحاجة إلى **الحصول على src للصورة** من صفحة HTML أثناء العمل بـ Java، فإن هذا الدرس يوضح لك بالضبط كيفية القيام بذلك. بنهاية الدليل ستتمكن من قراءة ملف HTML، تحليله باستخدام XPath، وتحديد العناصر بحسب فئة CSS الخاصة بها—دون الحاجة إلى أدوات خارجية.

يبدأ العديد من المطورين باستخلاص عنصر السعر أو صورة مصغرة، لكنهم غالبًا ما يواجهون صعوبة في دمج عمليات إدخال/إخراج الملفات، استعلامات XPath، ومحددات النمط الشبيهة بـ CSS في سير عمل واحد نظيف. يمر هذا المقال عبر كل خطوة، يشرح لماذا كل استدعاء API مهم، ويقدم مثالًا كاملاً قابلاً للتنفيذ يمكنك نسخه ولصقه في مشروعك.

## ما ستتعلمه

* كيفية **قراءة ملف html java** باستخدام محلل حديث.  
* كيفية **تحليل html باستخدام xpath** لتحديد أي عقدة.  
* كيفية **إيجاد عنصر حسب الفئة** باستخدام محدد شبيه بـ CSS.  
* كيفية **اختيار عنصر xpath** واستخراج سمة `src` بأمان.  
* المشكلات الشائعة مثل نقص المساحات الاسمية، العقد الفارغة، ومشكلات الترميز.

كل ما تحتاجه هو Java 17 أو أحدث ومكتبة [HtmlUnit](https://htmlunit.sourceforge.io/) (أو أي تنفيذ متوافق مع DOM). المفاهيم تنطبق بنفس القدر على Jsoup، Selenium، أو واجهات `javax.xml` المدمجة.

## المتطلبات المسبقة

| المتطلب | لماذا يهم |
|-------------|----------------|
| Java 17+    | يوفّر `var` وتحسينات في التعامل مع `Path`. |
| HtmlUnit 2.70+ (أو ما شابه) | يقدّم `HtmlDocument`، `HtmlNode`، XPath، ودعم محددات CSS في حزمة واحدة. |
| معرفة أساسية بهيكل HTML | تساعدك على صياغة استعلامات XPath أو CSS دقيقة. |

إذا كنت تفضّل Jsoup، استبدل استدعاءات `HtmlDocument`/`HtmlNode` بـ `Jsoup.parse(...)` وعدّل صياغة المحدد وفقًا لذلك—الأفكار الأساسية تبقى هي نفسها.

## الخطوة 1: قراءة ملف HTML في Java

قبل أن تتمكن من الاستعلام عن أي شيء، يجب تحميل الملف إلى كائن DOM. الشيفرة التالية تنشئ `HtmlDocument` من مسار ملف محلي.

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

**لماذا هذا مهم:**  
قراءة الملف كسلسلة نصية تحافظ على الترميز الأصلي وتسمح للمحلل بالعمل على تمثيل في الذاكرة. استخدام `Files.readString` (متاح منذ Java 11) يتجنب كتابة كود إضافي من نوع `InputStreamReader`.

> **نصيحة احترافية:** إذا كان HTML يحتوي على مجموعة محارف مُعلنة تختلف عن UTF‑8، اقرأ البايتات أولاً ودع المحلل يكتشف الترميز:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## الخطوة 2: تحليل HTML باستخدام XPath لتحديد السعر

يبرع XPath في التنقل عبر الهياكل الهرمية. لاستخراج سعر مُغلف داخل `<div class="price">…</div>`، استخدم الاستعلام التالي.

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

**شرح:**  
* `//div[@class='price']` يختار أي `<div>` تكون سمة `class` الخاصة به تساوي `"price"`.  
* `evaluate(doc)` تُعيد `NodeList`؛ نأخذ العنصر الأول لأننا نتوقع سعرًا واحدًا لكل صفحة.  
* `getTextContent()` تُعيد النص الخام داخل الـ `<div>`، ثم نقوم بتقليصه لإزالة الفراغات الزائدة.

### حالة حافة: تعدد الفئات

إذا كان للعنصر عدة فئات، مثل `<div class="price highlighted">`، فإن المطابقة الدقيقة تفشل. استخدم دالة `contains` بدلاً من ذلك:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## الخطوة 3: إيجاد الصورة المصغرة باستخدام محدد شبيه بـ CSS

عندما تحتاج إلى **إيجاد عنصر حسب الفئة** وأيضًا استرجاع عنوان URL للصورة، يكون محدد CSS غالبًا أكثر اختصارًا من XPath. `querySelector` في HtmlUnit يعمل مثل `document.querySelector` في المتصفح.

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

**لماذا هذا يعمل:**  
* `"img.thumbnail"` يطابق عنصر `<img>` يحمل الفئة `"thumbnail"`.  
* `getAttribute("src")` تُعيد القيمة الدقيقة لسمة `src`، وهي الإجابة على مشكلة **الحصول على src للصورة**.

### عندما يكون الـ `src` نسبيًا

إذا كانت سمة `src` عبارة عن URL نسبي (`/images/thumb.jpg`)، ربما تريد تحويله إلى URL مطلق للمعالجة اللاحقة:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## الخطوة 4: دمج XPath ومحددات CSS في سير عمل واحد

أحيانًا تحتاج إلى **اختيار عنصر xpath** لعقدة لا يمكن التعبير عنها بسهولة باستخدام CSS، ثم الانتقال إلى CSS للعنصر الفرعي. النمط التالي يوضح هذا النهج المختلط.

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

**النقطة الأساسية:**  
*XPath* يمنحك قدرة قوية على استهداف هياكل هرمية، بينما *محددات CSS* تتفوق في عمليات البحث السريعة بناءً على الفئات. الجمع بينهما يتيح لك كتابة كود مختصر وقابل للقراءة دون التضحية بالمرونة.

## المشكلات الشائعة وكيفية تجنّبها

| المشكلة | الأعراض | الحل |
|-------|----------|-----|
| إرجاع عقدة فارغة | `priceNode` أو `thumbnailImg` هي `null` | تحقق من أن HTML يحتوي فعليًا على الفئة/السمة. استخدم `contains(@class, '…')` للقيم التي تحتوي على فئات متعددة. |
| ترميز خاطئ | أحرف مشوشة في `priceNode.getTextContent()` | اقرأ الملف بالترميز الصحيح، أو دع HtmlUnit يكتشفه تلقائيًا. |
| `src` نسبي | النتيجة تظهر `/images/pic.jpg` بدلاً من URL كامل | حلّها مقابل URL القاعدة للوثيقة باستخدام `new URL(base, relative)`. |
| تعارض مساحات اسمية (HTML مبني على XML) | XPath يرمي `XPathExpressionException` | سجّل مساحة اسم HTML أو استخدم استعلامات من نوع `//*[local-name()='div']`. |

## مثال كامل قابل للتنفيذ

فيما يلي برنامج مستقل يمكنك تجميعه وتشغيله باستخدام `javac`/`java`. يوضح **قراءة ملف html java**، **تحليل html باستخدام xpath**، **إيجاد عنصر حسب الفئة**، و**الحصول على src للصورة**—كل ذلك في تدفق واحد.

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

**الناتج المتوقع (مع افتراض أن HTML النموذجي يحتوي على العقد المطلوبة):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

إذا كانت أي من العقد مفقودة، سيطبع البرنامج رسالة خطأ إلى `stderr`، مما يجعل عملية التصحيح مباشرة.

## الخلاصة

أنت الآن تعرف كيف **تحصل على src للصورة** و**تجد عنصرًا حسب الفئة** في Java عبر:

1. **قراءة ملف HTML** (`read html file java`).  
2. **تحليل DOM باستخدام XPath** (`parse html with xpath`).  
3. **اختيار العقد عبر محددات CSS** (`select element xpath` عندما


## ماذا يجب أن تتعلمه لاحقًا؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مورد يتضمن أمثلة شاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف نهج تنفيذ بديلة في مشاريعك.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}