---
category: general
date: 2026-11-30
description: Python में SVG दस्तावेज़ बनाना, SVG का फ़िल रंग सेट करना, और लोगो को
  SVG के रूप में निर्यात करने के लिए SVG फ़ाइल को सहेजना सीखें।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: hi
lastmod: 2026-11-30
og_description: Python के साथ SVG दस्तावेज़ बनाएं, SVG का फ़िल रंग सेट करें, और कुछ
  आसान चरणों में लोगो को SVG के रूप में निर्यात करने के लिए SVG फ़ाइल सहेजें।
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Python में SVG दस्तावेज़ बनाएं – चरण‑दर‑चरण मार्गदर्शिका
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create SVG document, set fill color SVG, and save SVG
    file in Python to export a logo as SVG.
  headline: How to create SVG document and export a logo with Python
  type: TechArticle
tags:
- SVG
- Python
- graphics
title: Python का उपयोग करके SVG दस्तावेज़ बनाना और लोगो निर्यात करना
url: /hi/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Python से SVG दस्तावेज़ बनाएं और लोगो को एक्सपोर्ट करें

यदि आपको प्रोग्रामेटिक रूप से **SVG दस्तावेज़ बनाना** है, तो यह गाइड आपको ठीक‑ठीक दिखाएगा। आप देखेंगे कि कैसे SVG का fill color सेट करें, बेसिक शेप जोड़ें, और **SVG फ़ाइल सहेजें** ताकि आप **वेब या प्रिंट उपयोग के लिए लोगो को SVG के रूप में एक्सपोर्ट** कर सकें।

वेक्टर ग्राफ़िक्स को ऑन‑द‑फ़्लाई जेनरेट करने से मैन्युअल डिज़ाइन टूल्स की ज़रूरत नहीं रहती। इस ट्यूटोरियल के अंत तक आपके पास एक रीयूज़ेबल Python फ़ंक्शन होगा जो किसी भी आकार में एक साफ़ SVG लोगो बना सकेगा।

## आवश्यकताएँ

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

* Python 3.8+ स्थापित  
* `svgwrite` लाइब्रेरी (`pip install svgwrite`) – एक हल्की SVG जेनरेशन लाइब्रेरी  
* Python फ़ंक्शन और फ़ाइल पाथ्स की बेसिक समझ  

कोई अतिरिक्त सिस्टम डिपेंडेंसीज़ की आवश्यकता नहीं है।

## चरण 1: svgwrite से SVG दस्तावेज़ बनाएं

पहला कदम `svgwrite.Drawing` ऑब्जेक्ट को इंस्टैंशिएट करना है। यह ऑब्जेक्ट पूरे SVG फ़ाइल का प्रतिनिधित्व करता है और आपको शेप, टेक्स्ट और अन्य वेक्टर एलिमेंट्स जोड़ने के मेथड्स देता है।

```python
import svgwrite
from pathlib import Path

def create_svg_document(filename: str, size: tuple[int, int] = (200, 200)) -> svgwrite.Drawing:
    """
    Returns a new SVG document ready for drawing.

    Args:
        filename: Path where the SVG will be saved.
        size: Width and height of the canvas in pixels.

    Returns:
        An svgwrite.Drawing instance.
    """
    # The `profile='tiny'` flag keeps the output lightweight for logos.
    dwg = svgwrite.Drawing(filename=filename, size=size, profile='tiny')
    return dwg
```

*क्यों महत्वपूर्ण है*: डॉक्यूमेंट को इनिशियलाइज़ करने से ड्राइंग कॉन्टेक्स्ट अलग हो जाता है, जिससे आप एक ही फ़ंक्शन को कई लोगो या आइकॉन के लिए बिना बायलरप्लेट कोड दोबारा लिखे रीयूज़ कर सकते हैं।

## चरण 2: SVG का fill color सेट करें और शेप जोड़ें

एक लोगो आमतौर पर सरल ज्यामितीय आकारों से बनता है। नीचे हम एक नीला सर्कल और एक सफ़ेद रेक्टैंगल ड्रॉ करते हैं, जिससे **SVG का fill color सेट** करने का उदाहरण मिलता है।

```python
def add_logo_elements(dwg: svgwrite.Drawing) -> None:
    """
    Draws a sample logo consisting of a circle and a rectangle.

    The circle uses a custom fill color, while the rectangle uses the default (none).
    """
    # Center the circle in the canvas
    circle = dwg.circle(center=('50%', '50%'), r=60)
    # set fill color SVG – blue with 80% opacity
    circle.fill(color='#1E90FF', opacity=0.8)
    dwg.add(circle)

    # Add a white rectangle on top of the circle
    rect = dwg.rect(insert=('30%', '30%'), size=('40%', '40%'))
    rect.fill(color='white')
    dwg.add(rect)
```

*क्यों महत्वपूर्ण है*: स्पष्ट रूप से fill color सेट करने से ब्राउज़र और वेक्टर एडिटर्स में रेंडरिंग सुसंगत रहती है। `fill` मेथड किसी भी CSS कलर स्ट्रिंग को स्वीकार करता है, जिससे आप ब्रांड पैलेट को सटीक रूप से मिलान कर सकते हैं।

## चरण 3: SVG फ़ाइल को डिस्क पर सहेजें

ग्राफ़िक बन जाने के बाद आपको **SVG फ़ाइल सहेजनी** होगी ताकि ब्राउज़र, डिज़ाइन टूल्स या CI पाइपलाइन में उपयोग हो सके।

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

`svgwrite.Drawing.save()` मेथड UTF‑8 एन्कोडेड `.svg` फ़ाइल लिखता है। चूँकि फ़ाइलनाम डॉक्यूमेंट बनाते समय दिया गया था, आउटपुट लोकेशन निर्धारित (deterministic) रहती है।

## पूरा उदाहरण: लोगो को SVG के रूप में एक्सपोर्ट करें

सभी हिस्सों को मिलाकर आपको एक सिंगल कॉलेबल रूटीन मिलती है जो **एक लाइन कोड** से **लोगो को SVG के रूप में एक्सपोर्ट** करती है।

```python
def export_logo_as_svg(output_dir: Path, filename: str = "logo.svg") -> Path:
    """
    Generates a simple logo and saves it as an SVG file.

    Returns the path to the created file.
    """
    output_path = output_dir / filename
    dwg = create_svg_document(str(output_path))
    add_logo_elements(dwg)
    save_svg(dwg)
    return output_path

# ------------------------------------------------------------------
# Usage example
if __name__ == "__main__":
    # Choose a directory where you have write permission
    target_dir = Path.cwd() / "generated_svgs"
    target_dir.mkdir(parents=True, exist_ok=True)

    svg_path = export_logo_as_svg(target_dir)
    print(f"✅ SVG logo created at: {svg_path.resolve()}")
```

### अपेक्षित आउटपुट

स्क्रिप्ट चलाने पर `generated_svgs/logo.svg` नाम की फ़ाइल बनती है, जिसकी सामग्री इस प्रकार होगी:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

फ़ाइल को ब्राउज़र में खोलने पर एक नीला सर्कल सफ़ेद स्क्वायर ओवरले के साथ दिखेगा—बिल्कुल वही लोगो जो हमने स्क्रिप्ट किया था।

![Diagram showing a created SVG document with a logo](logo-preview.svg){alt="एक बनाए गए SVG दस्तावेज़ में लोगो दिखाते हुए डायग्राम"}

## सामान्य वैरिएशन और एज केस

| स्थिति | कोड को कैसे अनुकूलित करें |
|-----------|-----------------------|
| **विभिन्न कैनवास आकार** | `create_svg_document` को कस्टम `size` ट्यूपल पास करें, जैसे `(400, 400)`। |
| **एकाधिक रंग** | प्रत्येक शेप के लिए `element.fill(color='…')` कॉल करें; आप `svgwrite.gradients` के माध्यम से ग्रेडिएंट भी उपयोग कर सकते हैं। |
| **ट्रांसपेरेंट बैकग्राउंड** | रूट `<svg>` एलिमेंट पर कोई `fill` न दें; डिफ़ॉल्ट रूप से यह ट्रांसपेरेंट रहता है। |
| **टेक्स्ट एम्बेड करना** | `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')` का उपयोग करें। |
| **बैच जेनरेशन** | फ़ाइलनामों की लिस्ट पर लूप चलाएँ और प्रत्येक के लिए `export_logo_as_svg` कॉल करें, वही ड्राइंग लॉजिक रीयूज़ करते हुए। |

**प्रो टिप:** CI पाइपलाइन में कई SVG जेनरेट करते समय `profile='tiny'` सेट करें ताकि फ़ाइल साइज 5 KB से नीचे रहे, जिससे डाउनस्ट्रीम प्रोसेसिंग तेज़ हो जाती है।

## निष्कर्ष

अब आप जानते हैं कि **SVG दस्तावेज़ कैसे बनाएं**, **SVG का fill color कैसे सेट करें**, और **SVG फ़ाइल को सहेजें** ताकि **Python की `svgwrite` लाइब्रेरी से लोगो को SVG के रूप में एक्सपोर्ट** किया जा सके। पूरी सॉल्यूशन रीयूज़ेबल फ़ंक्शन्स में एन्कैप्सुलेटेड है, जिससे इसे वेब सर्विसेज, ऑटोमेटेड बिल्ड स्क्रिप्ट्स या डेस्कटॉप यूटिलिटीज़ में इंटीग्रेट करना आसान हो जाता है।

आगे आप खोज सकते हैं:

* `<animate>` एलिमेंट्स के साथ **SVG एनीमेशन कैसे बनाएं**  
* `cairosvg` का उपयोग करके ऑन‑द‑फ़्लाई SVG को PNG में बदलना  
* डायनामिक ब्रांडिंग के लिए जेनरेटेड SVG को सीधे HTML टेम्प्लेट्स में एम्बेड करना  

विभिन्न शेप, रंग और साइज के साथ प्रयोग करने में संकोच न करें—वेक्टर ग्राफ़िक्स आपको अनंत स्केलेबिलिटी देता है बिना क्वालिटी लॉस के। Happy coding!

## आगे आप क्या सीखें?

निम्नलिखित ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में दिखाए गए तकनीकों पर आधारित हैं। प्रत्येक रिसोर्स में पूर्ण कार्यशील कोड उदाहरण और स्टेप‑बाय‑स्टेप एक्सप्लेनेशन शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में महारत हासिल कर सकें और अपने प्रोजेक्ट्स में वैकल्पिक इम्प्लीमेंटेशन अप्रोचेज़ को एक्सप्लोर कर सकें।

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}