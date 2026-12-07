---
category: general
date: 2026-12-07
description: Java के साथ HTML से PDF जल्दी बनाएं। जानें कि HTML को PDF में कैसे बदलें,
  HTML को PDF के रूप में कैसे सहेजें, और एक ही ट्यूटोरियल में सामान्य किनारी मामलों
  को कैसे संभालें।
draft: false
keywords:
- create pdf from html
- convert html to pdf
- save html as pdf
- java html to pdf
- set pdf page size
lastmod: 2026-12-07
og_description: Java का उपयोग करके HTML से PDF बनाएं। यह गाइड आपको दिखाता है कि HTML
  को PDF में कैसे बदलें, HTML को PDF के रूप में कैसे सहेजें, और बड़े फ़ाइलों और कस्टम
  फ़ॉन्ट्स को संभालते समय सामान्य समस्याओं का समाधान कैसे करें।
og_image_alt: Diagram illustrating HTML to PDF conversion flow using Aspose.HTML in
  Java
og_title: Java में HTML से PDF कैसे बनाएं – पूर्ण चरण‑दर‑चरण गाइड
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Create PDF from HTML quickly with Java. Learn how to convert HTML to
    PDF, save HTML as PDF, and handle common edge cases in a single tutorial.
  headline: How to create PDF from HTML in Java – Complete step‑by‑step guide
  type: TechArticle
- description: Create PDF from HTML quickly with Java. Learn how to convert HTML to
    PDF, save HTML as PDF, and handle common edge cases in a single tutorial.
  name: How to create PDF from HTML in Java – Complete step‑by‑step guide
  steps:
  - name: '**Relative paths** – Are CSS and images stored next to `input.html`?'
    text: '**Relative paths** – Are CSS and images stored next to `input.html`?'
  - name: '**Network access** – Does the remote server require authentication or a
      proxy?'
    text: '**Network access** – Does the remote server require authentication or a
      proxy?'
  - name: '**License status** – An unlicensed build adds a watermark; load a valid
      license file to get a clean document.'
    text: '**License status** – An unlicensed build adds a watermark; load a valid
      license file to get a clean document.'
  type: HowTo
- questions:
  - answer: Yes, a commercial license removes the trial watermark and grants unlimited
      deployment rights.
    question: Can I use this solution in a commercial application?
  - answer: It supports the majority of CSS2.1 and many CSS3 properties, including
      flexbox, grid, and media queries, ensuring modern layouts render correctly.
    question: Does Aspose.HTML support CSS3 features?
  - answer: Aspose.HTML can create PDFs exceeding 2 GB in size; streaming mode ensures
      memory usage stays low regardless of output size.
    question: How large a PDF can the library generate?
  - answer: By default, JavaScript execution is disabled for security. You can enable
      it via `options.setEnableJavaScript(true)` if needed, but be aware of potential
      performance impacts.
    question: Is it possible to convert HTML that contains JavaScript?
  - answer: The library runs on any platform that supports Java 8+, including Windows,
      Linux, and macOS, and works in containerized environments such as Docker.
    question: What platforms are supported?
  type: FAQPage
tags:
- create pdf from html
- java html to pdf
- aspose html
- pdf conversion
title: Java में HTML से PDF कैसे बनाएं – पूर्ण चरण‑दर‑चरण गाइड
url: /hi/java/conversion-html-to-other-formats/create-pdf-from-html-in-java-complete-step-by-step-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# जावा में HTML से PDF बनाने की पूरी‑स्टेप‑बाय‑स्टेप गाइड

यदि आपको जावा एप्लिकेशन में **HTML से PDF बनाना** है, तो आप शायद यह जानने की कोशिश कर रहे हैं कि कौन‑सी लाइब्रेरी विश्वसनीयता, प्रदर्शन और उपयोग में आसानी का सबसे अच्छा संतुलन देती है। Aspose.HTML for Java इस प्रश्न का उत्तर देती है, किसी भी HTML पेज—चाहे वह स्थैतिक फ़ाइल हो, गतिशील टेम्पलेट हो, या रिमोट URL—को कुछ ही कोड लाइनों से पिक्सेल‑परफेक्ट PDF में बदल देती है। इस ट्यूटोरियल में आप सीखेंगे कि लाइब्रेरी को कैसे सेट‑अप करें, रूपांतरण विकल्पों को कैसे कॉन्फ़िगर करें, सामान्य किनारे के मामलों को कैसे संभालें, और परिणाम को वॉटरमार्क या PDF मर्जिंग जैसे पोस्ट‑प्रोसेसिंग चरणों से कैसे विस्तारित करें।

![HTML से PDF बनाने का आरेख](https://example.com/images/create-pdf-from-html.png "HTML → PDF रूपांतरण प्रवाह को दर्शाता आरेख – HTML से PDF बनाएं")

## त्वरित उत्तर
- **जावा में HTML से PDF बनाने वाली लाइब्रेरी कौन सी है?** Aspose.HTML for Java.
- **बुनियादी रूपांतरण के लिए कितनी कोड लाइनों की आवश्यकता है?** लाइब्रेरी जोड़ने के बाद दो लाइने।
- **उत्पादन उपयोग के लिए लाइसेंस चाहिए?** हाँ, वैध लाइसेंस ट्रायल वॉटरमार्क को हटाता है।
- **क्या रिमोट URL को सीधे रूपांतरित किया जा सकता है?** हाँ, कनवर्टर CSS, इमेज और फ़ॉन्ट्स को स्वचालित रूप से प्राप्त करता है।
- **कौन सा जावा संस्करण आवश्यक है?** Java 8 या नया।

## HTML से PDF बनाना क्या है?
*HTML से PDF बनाना* वह प्रक्रिया है जिसमें एक HTML दस्तावेज़—CSS स्टाइलिंग, इमेज और एम्बेडेड फ़ॉन्ट्स सहित—को एक पोर्टेबल डॉक्यूमेंट फ़ॉर्मेट फ़ाइल में रेंडर किया जाता है, जो सभी प्लेटफ़ॉर्म पर लेआउट को संरक्षित रखता है। Aspose.HTML यह रेंडरिंग सर्वर साइड पर करता है, इसलिए आपको ब्राउज़र या बाहरी रेंडरिंग इंजन की आवश्यकता नहीं होती।

## HTML से PDF रूपांतरण के लिए Aspose.HTML क्यों उपयोग करें?
Aspose.HTML **50+ इनपुट फ़ॉर्मेट** (HTML, SVG, Markdown सहित) को सपोर्ट करता है और **PDF, DOCX, PNG, JPEG** आदि आउटपुट कर सकता है। यह मानक 2 GHz CPU पर एक मिनट से कम समय में सैकड़ों पेज वाले दस्तावेज़ को प्रोसेस करता है, और बड़े इनपुट को डिस्क पर स्ट्रीम कर सकता है जिससे मेमोरी उपयोग 200 MB से नीचे रहता है। ये मात्रात्मक क्षमताएँ इसे उच्च‑वॉल्यूम एंटरप्राइज़ पाइपलाइन के लिए भरोसेमंद बनाती हैं।

## पूर्वापेक्षाएँ
- Java 8 या नया (बेहतर प्रदर्शन के लिए Java 11 या बाद का संस्करण अनुशंसित)।
- Maven 3 या Gradle 7 डिपेंडेंसी मैनेजमेंट के लिए।
- जावा में फ़ाइल I/O की बुनियादी समझ।
- Aspose.HTML ट्रायल या कमर्शियल लाइसेंस फ़ाइल (`Aspose.Total.Java.lic`)।

## जावा में HTML को PDF में कैसे बदलें?

HTML स्रोत लोड करें और रूपांतरण मेथड को कॉल करें – यही 45 शब्दों में मुख्य उत्तर है। `Converter.convert` को स्रोत पाथ या URL के साथ उपयोग करें, वैकल्पिक रूप से एक `PdfSaveOptions` इंस्टेंस पास करें, और गंतव्य फ़ाइल नाम निर्दिष्ट करें। लाइब्रेरी बाहरी संसाधनों को हल करती है, CSS लागू करती है, और एक ही कॉल में पूर्ण‑फ़ीचर PDF लिखती है।

### चरण 1 – अपने प्रोजेक्ट में Aspose.HTML जोड़ें
Maven के लिए, `pom.xml` में डिपेंडेंसी डालें:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-html</artifactId>
    <version>23.12</version> <!-- check for the latest version -->
</dependency>
```

Gradle के लिए, `build.gradle` में निम्न पंक्ति जोड़ें:

```gradle
implementation 'com.aspose:aspose-html:23.12' // latest at time of writing
```

> **Pro tip:** मुफ्त 30‑दिन ट्रायल लाइसेंस के बिना काम करता है लेकिन प्रत्येक पेज पर छोटा “Aspose Trial” वॉटरमार्क जोड़ता है। इसे हटाने के लिए प्रारम्भ में ही लाइसेंस लागू करें।

### चरण 2 – आवश्यक क्लासेस इम्पोर्ट करें
`Converter` क्लास समर्थित फ़ॉर्मेट्स के बीच रूपांतरण के लिए मुख्य एंट्री पॉइंट है।  
`PdfSaveOptions` PDF आउटपुट के जनरेशन को कॉन्फ़िगर करता है, जिसमें पेज साइज और कम्प्रेशन सेटिंग्स शामिल हैं।

```java
import com.aspose.html.converters.Converter;
import com.aspose.html.converters.PdfSaveOptions;
```

`Converter` सभी फ़ॉर्मेट ट्रांसफ़ॉर्मेशन का एंट्री पॉइंट है, जबकि `PdfSaveOptions` PDF आउटपुट को नियंत्रित करता है।

## PdfSaveOptions क्या है?
`PdfSaveOptions` Aspose.HTML की कॉन्फ़िगरेशन ऑब्जेक्ट है जो आपको PDF लिखे जाने से पहले पेज साइज, मार्जिन, इमेज कम्प्रेशन और फ़ॉन्ट एम्बेडिंग सेट करने देती है। यह सुनिश्चित करता है कि अंतिम दस्तावेज़ आपके लेआउट और आकार की आवश्यकताओं से मेल खाए। आप PDF संस्करण, PDF/A अनुपालन, और फ़ॉन्ट एम्बेड या सिस्टम फ़ॉन्ट उपयोग को भी नियंत्रित कर सकते हैं।

## PDF पेज साइज और मार्जिन कैसे सेट करें?
एक `PdfSaveOptions` इंस्टेंस बनाएं, फिर पेज डायमेंशन और मार्जिन के लिए उसके सेटर्स को कॉल करें। उदाहरण के लिए, `options.setPageSize(PageSize.A4)` और `options.setMargins(10, 10, 10, 10)` एक A4 पेज को प्रत्येक तरफ 10 pt मार्जिन के साथ कॉन्फ़िगर करता है। `PageSize` सामान्य कागज़ आकार जैसे A4, Letter, Legal के लिए प्री‑डिफ़ाइन्ड कॉन्स्टेंट प्रदान करता है। आप कस्टम पेज चौड़ाई और ऊँचाई भी सेट कर सकते हैं, या Letter या Legal जैसे प्री‑डिफ़ाइन्ड साइज का उपयोग करके मार्जिन यूनिट को मिलिमीटर में बदल सकते हैं यदि आवश्यक हो।

```java
PdfSaveOptions pdfOptions = new PdfSaveOptions();

// Example customizations:
pdfOptions.setPageSize(PdfSaveOptions.PageSize.A4);      // A4 instead of Letter
pdfOptions.setMargins(10, 10, 10, 10);                  // 10 pt margins on all sides
pdfOptions.setEmbedStandardFonts(true);                // Guarantees same look on any device
```

> **Edge case:** बड़े बैकग्राउंड इमेज़ PDF साइज को बढ़ा सकते हैं। `options.setCompressImages(true)` को सक्षम करके उन्हें बिना उल्लेखनीय गुणवत्ता हानि के छोटा किया जा सकता है।

## अपना HTML स्रोत कैसे चुनें?
आप कनवर्टर को स्थानीय फ़ाइल पाथ या रिमोट URL पर पॉइंट कर सकते हैं। स्रोत वेरिएबल को उसी अनुसार परिभाषित करें, फिर उसे `Converter.convert` को पास करें। URL उपयोग करने पर, इंजन स्वचालित रूप से रीडायरेक्ट फॉलो करता है, यदि प्रदान किया गया हो तो HTTP ऑथेंटिकेशन संभालता है, और पेज के बेस URL के आधार पर रिलेटिव रिसोर्स लिंक को हल करता है।

```java
// Local file example – replace with your actual path
String htmlPath = "C:/my-project/input.html";

// Remote URL example – uncomment if you prefer a web page
// String htmlPath = "https://example.com/report.html";
```

जब स्रोत URL होता है, तो इंजन स्वचालित रूप से लिंक्ड CSS, JavaScript (यदि अनुमति हो), इमेज और वेब फ़ॉन्ट्स डाउनलोड करता है। स्थानीय फ़ाइलों के लिए, सुनिश्चित करें कि रिलेटिव पाथ सही ढंग से हल हों, इसके लिए एसेट्स को उसी फ़ोल्डर में रखें या बेस URI सेट करें।

## रूपांतरण कैसे करें?
`Converter.convert` को स्रोत, `PdfSaveOptions` (यदि बनाया है) और गंतव्य फ़ाइल नाम के साथ इनवोक करें। यह मेथड एक बूलियन रिटर्न करता है जो सफलता दर्शाता है, और गायब रिसोर्सेज़, अमान्य HTML, या लाइसेंसिंग समस्याओं के लिए विस्तृत एक्सेप्शन थ्रो करता है, जिससे आप अपने एप्लिकेशन में मजबूत एरर हैंडलिंग लागू कर सकते हैं। यह एकल लाइन भारी काम करती है: यह HTML को पार्स करता है, CSS लागू करता है, लेआउट रेंडर करता है, और PDF को डिस्क पर लिखता है।

```java
// Destination PDF file – adjust the folder as needed
String pdfPath = "C:/my-project/output.pdf";

try {
    Converter.convert(htmlPath, pdfOptions, pdfPath);
    System.out.println("PDF created at " + pdfPath);
} catch (Exception e) {
    System.err.println("Conversion failed: " + e.getMessage());
    e.printStackTrace();
}
```

## परिणाम कैसे सत्यापित करें?
`output.pdf` को किसी भी PDF व्यूअर में खोलें। आपको मूल HTML की पिक्सेल‑परफेक्ट प्रतिलिपि दिखनी चाहिए, जिसमें फ़ॉन्ट, रंग और इमेज शामिल हों। एक त्वरित दृश्य निरीक्षण लेआउट, टाइपोग्राफी और ग्राफ़िक एलिमेंट्स की सटीकता की पुष्टि कर सकता है। यदि तत्व गायब हैं, तो तीन सामान्य कारणों की जाँच करें:

1. **रिलेटिव पाथ** – क्या CSS और इमेज `input.html` के साथ रखी गई हैं?
2. **नेटवर्क एक्सेस** – क्या रिमोट सर्वर को ऑथेंटिकेशन या प्रॉक्सी की आवश्यकता है?
3. **लाइसेंस स्थिति** – अनलाइसेंस्ड बिल्ड वॉटरमार्क जोड़ता है; वैध लाइसेंस फ़ाइल लोड करके साफ़ दस्तावेज़ प्राप्त करें।

## संरक्षित पेजों के लिए ऑथेंटिकेशन कैसे संभालें?
यदि HTML पेज बेसिक ऑथेंटिकेशन के पीछे है, तो क्रेडेंशियल्स को सीधे URL में एम्बेड करें (`https://user:pass@example.com/report.html`) या कनवर्टर पर कस्टम `HttpClient` कॉन्फ़िगर करें। `HttpClient` HTTP अनुरोधों की कस्टम कॉन्फ़िगरेशन की अनुमति देता है, जिसमें हेडर्स और ऑथेंटिकेशन शामिल हैं, जिससे कनवर्टर संरक्षित रिसोर्सेज़ को बिना मैनुअल हस्तक्षेप के प्राप्त कर सके। वैकल्पिक रूप से, आप हेडर्स के साथ कस्टम `HttpClient` प्रदान कर सकते हैं या अधिक जटिल ऑथेंटिकेशन स्कीम जैसे OAuth को प्रॉक्सी कॉन्फ़िगरेशन के माध्यम से मैनेज कर सकते हैं।

## बड़ी HTML फ़ाइलों को मेमोरी ख़त्म किए बिना कैसे प्रोसेस करें?
स्ट्रीमिंग मोड को सक्षम करें ताकि इंजन अस्थायी डेटा को डिस्क पर लिखे बजाय RAM में रखे। स्ट्रीमिंग `options.setEnableStreaming(true)` के माध्यम से सक्रिय किया जा सकता है, जो मध्यवर्ती रेंडरिंग डेटा को एक अस्थायी फ़ोल्डर में लिखता है और प्रत्येक पेज प्रोसेस होने के बाद मेमोरी मुक्त करता है, जिससे यह सीमित हीप वाले सर्वर पर बैच जॉब्स के लिए उपयुक्त बनता है।

```java
pdfOptions.setEnableMemoryManagement(true);
```

स्ट्रीमिंग Java हीप को 200 MB से नीचे रखता है, यहाँ तक कि 500‑पेज HTML दस्तावेज़ों के लिए भी, जिससे रूपांतरण सर्वर‑साइड बैच जॉब्स के लिए उपयुक्त बनता है।

## पूरी वेबसाइट को PDF में कैसे बदलें?
URL की सूची पर लूप चलाएँ, प्रत्येक पेज के लिए `Converter.convert` कॉल करें, और फिर परिणामी PDFs को Aspose.PDF या किसी थर्ड‑पार्टी मर्जर से मर्ज करें। आप रूपांतरण के दौरान पेज टाइटल एकत्र करके टेबल ऑफ़ कंटेंट बना सकते हैं और Aspose.PDF का उपयोग करके बुकमार्क जोड़ सकते हैं, जिससे अंतिम संयुक्त दस्तावेज़ में आसान नेविगेशन सुनिश्चित हो। यह दृष्टिकोण सैकड़ों पेजों तक स्केल करता है और नेविगेशन क्रम को संरक्षित रखता है।

## डायनामिक फ़ाइल नाम के साथ HTML को PDF के रूप में कैसे सहेजें?
जब आप HTML को ऑन‑द‑फ्लाई जनरेट करते हैं, तो उसे एक अस्थायी फ़ाइल में लिखें, उस पाथ को कनवर्टर को पास करें, और रूपांतरण के बाद अस्थायी फ़ाइल को हटा दें। टकराव से बचने के लिए `Files.createTempFile` का उपयोग करें और सुनिश्चित करें कि अस्थायी फ़ाइल सिस्टम के टेम्प डायरेक्टरी में रखी गई है, फिर PDF सफलतापूर्वक बन जाने के बाद `Files.deleteIfExists` से साफ़ करें।

```java
Path tempHtml = Files.createTempFile("report", ".html");
Files.writeString(tempHtml, generatedHtml);
Converter.convert(tempHtml.toString(), pdfOptions, pdfPath);
Files.deleteIfExists(tempHtml);
```

## प्रो टिप्स & गोट्चास
- **लाइसेंस प्लेसमेंट:** `main` की शुरुआत में लाइसेंस लोड करें `License license = new License(); license.setLicense("Aspose.Total.Java.lic");` ताकि वॉटरमार्क हट जाए।
- **फ़ॉन्ट फॉलबैक:** यदि वेब फ़ॉन्ट लोड नहीं होता, तो उसे स्थानीय रूप से एम्बेड करें और `@font-face` नियम के साथ रिलेटिव URL रेफ़रेंस दें।
- **परफ़ॉर्मेंस टिप:** बैच रूपांतरण के लिए एक ही `PdfSaveOptions` इंस्टेंस पुनः उपयोग करें; प्रत्येक फ़ाइल के लिए नया इंस्टेंस बनाना अनावश्यक ओवरहेड जोड़ता है।
- **डिबगिंग सहायता:** `System.setProperty("com.aspose.html.debug", "true");` सेट करके रिसोर्स लोडिंग और रेंडरिंग स्टेप्स के विस्तृत लॉग प्राप्त करें।

## PDF बनाने के बाद आगे क्या करें?
- **वॉटरमार्क जोड़ें** Aspose.PDF का उपयोग करके ब्रांडिंग या गोपनीयता के लिए।
- **कई PDFs को मर्ज करें** एकल रिपोर्ट में इनवॉइसिंग या बैच एक्सपोर्ट परिदृश्यों के लिए।
- **HTML को अन्य फ़ॉर्मेट्स** जैसे DOCX, PNG, या EPUB में बदलें उसी `Converter` क्लास का उपयोग करके—थंबनेल या वैकल्पिक डिलीवरी के लिए शानदार।
- **Spring Boot में REST एंडपॉइंट एक्सपोज़ करें** जो HTML पेलोड प्राप्त करता है और PDF स्ट्रीम रिटर्न करता है, जिससे वेब एप्लिकेशन में ऑन‑डिमांड डॉक्यूमेंट जेनरेशन सक्षम हो।

## अक्सर पूछे जाने वाले प्रश्न

**Q: क्या मैं इस समाधान को व्यावसायिक एप्लिकेशन में उपयोग कर सकता हूँ?**  
A: हाँ, व्यावसायिक लाइसेंस ट्रायल वॉटरमार्क को हटाता है और असीमित डिप्लॉयमेंट अधिकार देता है।

**Q: क्या Aspose.HTML CSS3 फीचर्स को सपोर्ट करता है?**  
A: यह अधिकांश CSS2.1 और कई CSS3 प्रॉपर्टीज़, जैसे flexbox, grid, और media queries को सपोर्ट करता है, जिससे आधुनिक लेआउट सही ढंग से रेंडर होते हैं।

**Q: लाइब्रेरी कितनी बड़ी PDF बना सकती है?**  
A: Aspose.HTML 2 GB से बड़ी PDFs बना सकता है; स्ट्रीमिंग मोड मेमोरी उपयोग को कम रखता है चाहे आउटपुट साइज कुछ भी हो।

**Q: क्या JavaScript वाले HTML को रूपांतरित करना संभव है?**  
A: डिफ़ॉल्ट रूप से JavaScript निष्पादन सुरक्षा कारणों से बंद है। आवश्यकता पड़ने पर `options.setEnableJavaScript(true)` से इसे सक्षम किया जा सकता है, लेकिन प्रदर्शन पर प्रभाव पड़ सकता है।

**Q: कौन‑से प्लेटफ़ॉर्म सपोर्टेड हैं?**  
A: लाइब्रेरी किसी भी प्लेटफ़ॉर्म पर चलती है जो Java 8+ को सपोर्ट करता है, जिसमें Windows, Linux, macOS शामिल हैं, और Docker जैसे कंटेनराइज़्ड वातावरण में भी काम करती है।

---

**अंतिम अपडेट:** 2026-12-07  
**टेस्टेड विथ:** Aspose.HTML for Java 24.11  
**लेखक:** Aspose  






```java
import com.aspose.html.converters.Converter;
import com.aspose.html.converters.PdfSaveOptions;

public class ConvertHtmlToPdf {
    public static void main(String[] args) throws Exception {

        // Step 1: Specify the HTML source (local file or remote URL)
        String htmlPath = "C:/my-project/input.html";

        // Step 2: Specify the target PDF file path
        String pdfPath = "C:/my-project/output.pdf";

        // Step 3: Create PDF save options (customize if needed)
        PdfSaveOptions pdfOptions = new PdfSaveOptions();
        pdfOptions.setPageSize(PdfSaveOptions.PageSize.A4);
        pdfOptions.setMargins(10, 10, 10, 10);
        pdfOptions.setEmbedStandardFonts(true);

        // Step 4: Convert the HTML to PDF in a single call
        try {
            Converter.convert(htmlPath, pdfOptions, pdfPath);
            System.out.println("PDF created at " + pdfPath);
        } catch (Exception e) {
            System.err.println("Failed to create PDF: " + e.getMessage());
            e.printStackTrace();
        }
    }
}
```

```
PDF created at C:/my-project/output.pdf
```

## संबंधित ट्यूटोरियल्स

- [जावा में PDF पेज साइज सेट करें – पूर्ण HTML से PDF गाइड](/html/java/conversion-html-to-other-formats/set-pdf-page-size-in-java-complete-html-to-pdf-guide/)
- [जावा NIO के साथ बैच में HTML को PDF में बदलें – Parallel Pro गाइड](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-in-bulk-java-nio-guide-with-parallel-pro/)
- [Aspose.HTML के साथ HTML को PDF में बदलें – शीर्षक और पेज नंबर के लिए CSS एक्सटेंशन जोड़ें](/html/java/advanced-usage/css-extensions-adding-title-page-number/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}