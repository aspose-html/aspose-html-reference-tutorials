---
category: general
date: 2026-12-19
description: HTML फ़ाइल पढ़कर, XPath के साथ पार्स करके, और क्लास द्वारा तत्व का चयन
  करके जावा में इमेज src प्राप्त करें। एक पूर्ण चरण‑दर‑चरण गाइड का पालन करें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: hi
lastmod: 2026-12-19
og_description: जावा में जल्दी से इमेज src प्राप्त करें। यह ट्यूटोरियल दिखाता है कि
  कैसे एक HTML फ़ाइल पढ़ें, उसे XPath के साथ पार्स करें, और क्लास द्वारा एलिमेंट्स
  खोजें।
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: जावा में इमेज src प्राप्त करें – HTML पार्स करने और एलिमेंट्स चुनने के लिए
  पूर्ण गाइड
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
title: Java में छवि src प्राप्त करें और क्लास द्वारा तत्व खोजें
url: /hi/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java में इमेज src प्राप्त करें और क्लास द्वारा एलिमेंट खोजें

यदि आपको Java में काम करते हुए HTML पेज से **इमेज src** प्राप्त करना है, तो यह ट्यूटोरियल आपको ठीक-ठीक बताता है कि इसे कैसे किया जाए। गाइड के अंत तक आप एक HTML फ़ाइल पढ़ सकेंगे, उसे XPath के साथ पार्स कर सकेंगे, और उनके CSS क्लास द्वारा एलिमेंट खोज सकेंगे—बिना किसी बाहरी टूल के।

कई डेवलपर्स कीमत वाला एलिमेंट या थंबनेल इमेज स्क्रैप करके शुरू करते हैं, लेकिन अक्सर उन्हें फ़ाइल I/O, XPath क्वेरी, और CSS‑स्टाइल सिलेक्टर्स को एक ही साफ़ वर्कफ़्लो में संयोजित करने में दिक्कत होती है। यह लेख प्रत्येक चरण को विस्तार से दिखाता है, बताता है कि प्रत्येक API कॉल क्यों महत्वपूर्ण है, और एक पूर्ण, चलाने योग्य उदाहरण प्रदान करता है जिसे आप अपने प्रोजेक्ट में कॉपी‑पेस्ट कर सकते हैं।

## आप क्या सीखेंगे

* आधुनिक पार्सर का उपयोग करके **read html file java** कैसे करें।  
* किसी भी नोड को खोजने के लिए **parse html with xpath** कैसे करें।  
* CSS‑जैसे सिलेक्टर के साथ **find element by class** कैसे करें।  
* `src` एट्रिब्यूट को सुरक्षित रूप से निकालने के लिए **select element xpath** कैसे करें।  
* आम समस्याएँ जैसे कि गायब नेमस्पेस, null नोड्स, और एन्कोडिंग समस्याएँ।

आपको केवल Java 17 या उससे नया और [HtmlUnit](https://htmlunit.sourceforge.io/) लाइब्रेरी (या कोई समान DOM इम्प्लीमेंटेशन) चाहिए। ये अवधारणाएँ Jsoup, Selenium, या बिल्ट‑इन `javax.xml` APIs पर भी समान रूप से लागू होती हैं।

## पूर्वापेक्षाएँ

| आवश्यकता | क्यों महत्वपूर्ण है |
|-------------|----------------|
| Java 17+    | `var` और बेहतर `Path` हैंडलिंग प्रदान करता है। |
| HtmlUnit 2.70+ (or similar) | `HtmlDocument`, `HtmlNode`, XPath, और CSS‑selector समर्थन एक ही पैकेज में प्रदान करता है। |
| Basic knowledge of HTML structure | सटीक XPath या CSS क्वेरी बनाने में मदद करता है। |

यदि आप Jsoup को प्राथमिकता देते हैं, तो `HtmlDocument`/`HtmlNode` कॉल को `Jsoup.parse(...)` से बदलें और सिलेक्टर सिंटैक्स को उसी अनुसार समायोजित करें—मुख्य विचार वही रहता है।

## चरण 1: Java में HTML फ़ाइल पढ़ें

किसी भी क्वेरी को चलाने से पहले, आपको फ़ाइल को DOM ऑब्जेक्ट में लोड करना होगा। नीचे दिया गया कोड एक स्थानीय फ़ाइल पाथ से `HtmlDocument` बनाता है।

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
फ़ाइल को स्ट्रिंग के रूप में पढ़ने से मूल एन्कोडिंग संरक्षित रहती है और पार्सर को इन‑मे़मोरी प्रतिनिधित्व के साथ काम करने देता है। `Files.readString` (Java 11 से उपलब्ध) का उपयोग करने से `InputStreamReader` की बोइलरप्लेट से बचा जा सकता है।

> **Pro tip:** यदि HTML में घोषित charset UTF‑8 से अलग है, तो पहले बाइट्स पढ़ें और पार्सर को एन्कोडिंग का पता लगाने दें:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## चरण 2: कीमत खोजने के लिए XPath के साथ HTML पार्स करें

XPath पदानुक्रमित संरचनाओं को नेविगेट करने में उत्कृष्ट है। `<div class="price">…</div>` में लिपटी कीमत निकालने के लिए, नीचे दिया गया क्वेरी उपयोग करें।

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
* `//div[@class='price']` किसी भी `<div>` को चुनता है जिसका `class` एट्रिब्यूट `"price"` के बराबर हो।  
* `evaluate(doc)` एक `NodeList` लौटाता है; हम पहला आइटम लेते हैं क्योंकि हम प्रत्येक पेज पर एक ही कीमत की अपेक्षा करते हैं।  
* `getTextContent()` `<div>` के भीतर का कच्चा टेक्स्ट लौटाता है, जिसे हम व्हाइटस्पेस हटाने के लिए ट्रिम करते हैं।

### किनारे का मामला: कई क्लासेज़

यदि एलिमेंट में कई क्लासेज़ हों, जैसे `<div class="price highlighted">`, तो सटीक मिलान विफल हो जाएगा। इसके बजाय `contains` फ़ंक्शन का उपयोग करें:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## चरण 3: CSS‑स्टाइल सिलेक्टर का उपयोग करके थंबनेल इमेज खोजें

जब आपको **find element by class** की आवश्यकता हो और साथ ही इमेज URL प्राप्त करना हो, तो CSS सिलेक्टर अक्सर XPath से अधिक संक्षिप्त होता है। HtmlUnit का `querySelector` ब्राउज़र के `document.querySelector` की तरह काम करता है।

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
* `"img.thumbnail"` उस `<img>` एलिमेंट से मेल खाता है जिसकी क्लास `"thumbnail"` है।  
* `getAttribute("src")` `src` एट्रिब्यूट का सटीक मान लौटाता है, जो **get image src** समस्या का उत्तर है।

### जब `src` रिलेटिव हो

यदि `src` एट्रिब्यूट एक रिलेटिव URL (`/images/thumb.jpg`) है, तो आप संभवतः डाउनस्ट्रीम प्रोसेसिंग के लिए एक एब्सोल्यूट URL चाहते हैं:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## चरण 4: एक ही वर्कफ़्लो में XPath और CSS सिलेक्टर्स को संयोजित करें

कभी-कभी आपको CSS से आसानी से व्यक्त न हो सकने वाले नोड के लिए **select element xpath** की आवश्यकता होती है, फिर बच्चे एलिमेंट के लिए CSS पर स्विच करना पड़ता है। नीचे दिया गया पैटर्न इस हाइब्रिड अप्रोच को दर्शाता है।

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
*XPath* आपको शक्तिशाली पदानुक्रमित टार्गेटिंग देता है, जबकि *CSS selectors* तेज़ क्लास‑आधारित लुकअप में उत्कृष्ट हैं। इन्हें मिलाकर आप संक्षिप्त, पठनीय कोड लिख सकते हैं बिना लचीलापन खोए।

## सामान्य समस्याएँ और उन्हें कैसे टालें

| समस्या | लक्षण | समाधान |
|-------|----------|-----|
| Null node returned | `priceNode` या `thumbnailImg` `null` है | सुनिश्चित करें कि HTML में वास्तव में वह क्लास/एट्रिब्यूट मौजूद है। मल्टी‑क्लास मानों के लिए `contains(@class, '…')` का उपयोग करें। |
| Wrong encoding | `priceNode.getTextContent()` में गड़बड़ अक्षर | फ़ाइल को सही charset के साथ पढ़ें, या HtmlUnit को ऑटो‑डिटेक्ट करने दें। |
| Relative `src` | आउटपुट में `/images/pic.jpg` दिखता है, पूर्ण URL नहीं | दस्तावेज़ के बेस URL के विरुद्ध `new URL(base, relative)` से हल करें। |
| Namespace conflicts (XML‑based HTML) | XPath `XPathExpressionException` फेंकता है | HTML नेमस्पेस रजिस्टर करें या `//*[local-name()='div']` शैली की क्वेरी उपयोग करें। |

## पूर्ण, चलाने योग्य उदाहरण

नीचे एक स्व-समाहित प्रोग्राम है जिसे आप `javac`/`java` से कंपाइल और रन कर सकते हैं। यह **read html file java**, **parse html with xpath**, **find element by class**, और **get image src**—सब एक ही प्रवाह में दर्शाता है।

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

यदि कोई भी नोड अनुपलब्ध है, तो प्रोग्राम `stderr` पर एक त्रुटि संदेश प्रिंट करता है, जिससे डिबगिंग सीधा हो जाता है।

## निष्कर्ष

आप अब जानते हैं कि Java में **इमेज src प्राप्त करें** और **क्लास द्वारा एलिमेंट खोजें** कैसे करें:

1. **HTML फ़ाइल पढ़ें** (`read html file java`)।  
2. **DOM को XPath के साथ पार्स करें** (`parse html with xpath`)।  
3. **CSS सिलेक्टर्स के माध्यम से नोड्स चुनें** (`select element xpath` when

## अब आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स इस गाइड में दर्शाए गए तकनीकों पर आधारित निकट-संबंधित विषयों को कवर करते हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जो आपको अतिरिक्त API फीचर्स में महारत हासिल करने और अपने प्रोजेक्ट में वैकल्पिक इम्प्लीमेंटेशन अप्रोच को एक्सप्लोर करने में मदद करेंगे।

- [Iterate NodeList Java – HTML पढ़ें और इमेज src प्राप्त करें](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – क्लास द्वारा एलिमेंट चुनें – पूर्ण How‑To गाइड](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [Java में HTML एलिमेंट से CSS कैसे प्राप्त करें – पूर्ण गाइड](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}