---
category: general
date: 2026-11-30
description: Python के साथ एक सरल स्क्रिप्ट का उपयोग करके HTML को PDF में बदलें। साथ
  ही सीखें कि HTML को PNG के रूप में कैसे सहेजें और HTML से जल्दी PDF कैसे बनाएं।
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: hi
lastmod: 2026-11-30
og_description: Python का उपयोग करके HTML को PDF में बदलें और साथ ही HTML को PNG के
  रूप में सहेजें। HTML से तेज़ी से PDF और छवियाँ बनाने के लिए इस चरण‑दर‑चरण ट्यूटोरियल
  का पालन करें।
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: HTML को PDF में बदलें और HTML को PNG के रूप में सहेजें – Python गाइड
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Convert HTML to PDF using Python with a simple script. Also learn how
    to save HTML as PNG and generate PDF from HTML quickly.
  headline: Convert HTML to PDF and save HTML as PNG in Python – complete guide
  type: TechArticle
tags:
- html conversion
- pdf generation
- image generation
title: Python में HTML को PDF में बदलें और HTML को PNG के रूप में सहेजें – पूर्ण मार्गदर्शिका
url: /hi/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# HTML को PDF में बदलें और Python में HTML को PNG के रूप में सहेजें – पूर्ण गाइड

यदि आपको तुरंत **HTML को PDF में बदलने** की आवश्यकता है, तो यह ट्यूटोरियल आपको एक तैयार‑से‑चलाने वाला Python स्क्रिप्ट दिखाता है जो बिल्कुल यही करता है। अतिरिक्त रूप से, आप देखेंगे कि **HTML को PNG के रूप में सहेजना** कैसे किया जाता है ताकि आप उसी स्रोत फ़ाइल से कोडबेस छोड़े बिना एक छवि बना सकें।

आप हल्का‑वज़न वाला रैपर स्थापित करने, नीचे के इंजन को कॉन्फ़िगर करने, और कुछ पंक्तियों का कोड लिखने के माध्यम से PDF और PNG दोनों आउटपुट को संभालेंगे। अंत तक आप केवल एक फ़ंक्शन कॉल से **HTML से PDF उत्पन्न** और **HTML से इमेज उत्पन्न** करने में सक्षम हो जाएंगे।

## Prerequisites

शुरू करने से पहले सुनिश्चित करें कि आपके पास है:

- Python 3.8 या उससे नया स्थापित हो
- कमांड लाइन की बुनियादी जानकारी
- एक HTML फ़ाइल जिसे आप बदलना चाहते हैं (जैसे, `report.html`)

कोई बाहरी सेवा आवश्यक नहीं है; सब कुछ स्थानीय रूप से चलता है।

## Step 1: Install the required libraries

हम PDF आउटपुट के लिए **pdfkit** और PNG आउटपुट के लिए **imgkit** का उपयोग करेंगे। दोनों `wkhtmltopdf`/`wkhtmltoimage` बाइनरी के चारों ओर हल्के Python रैपर हैं, जो WebKit इंजन का उपयोग करके HTML रेंडर करते हैं।

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **इन टूल्स का चयन क्यों?**  
> `wkhtmltopdf` और `wkhtmltoimage` पिक्सेल‑परफेक्ट परिणाम देते हैं क्योंकि वे पेज को बिल्कुल उसी तरह रेंडर करते हैं जैसा एक ब्राउज़र करता है। वे CSS, JavaScript, और आधुनिक HTML5 फीचर्स को भी सपोर्ट करते हैं, जिससे वे प्रोडक्शन वर्कलोड के लिए भरोसेमंद बनते हैं।

## Step 2: Verify the binary locations

रैपर को यह जानना आवश्यक है कि `wkhtmltopdf` और `wkhtmltoimage` एग्जीक्यूटेबल्स कहाँ स्थित हैं। अधिकांश सिस्टमों पर इंस्टॉलर इन्हें `PATH` में रख देते हैं, लेकिन आप स्पष्ट पथ भी निर्दिष्ट कर सकते हैं।

```python
import pdfkit
import imgkit
import os

# Detect the platform‑specific binary locations
if os.name == "nt":  # Windows
    WKHTMLTOPDF_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe"
    WKHTMLTOIMAGE_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltoimage.exe"
else:  # macOS / Linux
    WKHTMLTOPDF_PATH = "/usr/local/bin/wkhtmltopdf"
    WKHTMLTOIMAGE_PATH = "/usr/local/bin/wkhtmltoimage"

# Create configuration objects for pdfkit and imgkit
pdf_config = pdfkit.configuration(wkhtmltopdf=WKHTMLTOPDF_PATH)
img_config = imgkit.config(wkhtmltoimage=WKHTMLTOIMAGE_PATH)
```

> **टिप:** यदि बाइनरीज़ पहले से ही आपके `PATH` में हैं, तो आप स्पष्ट पथ को छोड़ सकते हैं और बस `pdfkit.configuration()` को बिना आर्ग्यूमेंट्स के उपयोग कर सकते हैं।

## Step 3: Write a reusable conversion function

नीचे एक संक्षिप्त फ़ंक्शन दिया गया है जो HTML फ़ाइल पथ को स्वीकार करता है और PDF तथा PNG दोनों उत्पन्न करता है। यह एक ही कॉल में **HTML को PDF के रूप में सहेजना** और **HTML को PNG के रूप में सहेजना** दर्शाता है।

```python
def convert_html(input_html: str, output_pdf: str, output_png: str) -> None:
    """
    Convert an HTML document to PDF and PNG.

    Args:
        input_html: Path to the source HTML file.
        output_pdf: Desired path for the generated PDF.
        output_png: Desired path for the generated PNG image.

    Raises:
        FileNotFoundError: If ``input_html`` does not exist.
        RuntimeError: If the conversion tools return a non‑zero exit code.
    """
    if not os.path.isfile(input_html):
        raise FileNotFoundError(f"HTML source not found: {input_html}")

    # 1️⃣ Save HTML as PDF
    pdf_options = {
        "enable-local-file-access": None,  # allow loading local CSS/JS
        "quiet": ""                         # suppress console output
    }
    try:
        pdfkit.from_file(input_html, output_pdf, options=pdf_options, configuration=pdf_config)
        print(f"✅ PDF saved to {output_pdf}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PDF: {e}")

    # 2️⃣ Save HTML as PNG
    png_options = {
        "format": "png",
        "quality": "100",
        "enable-local-file-access": None,
        "quiet": ""
    }
    try:
        imgkit.from_file(input_html, output_png, options=png_options, config=img_config)
        print(f"✅ PNG saved to {output_png}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PNG: {e}")
```

### मुख्य भागों की व्याख्या

- **फ़ाइल अस्तित्व जांच** – जब HTML पथ गलत हो तो मौन विफलता को रोकता है।
- **`enable-local-file-access`** – तब आवश्यक होता है जब आपका HTML स्थानीय CSS या छवियों को संदर्भित करता है।
- **अलग‑अलग विकल्प शब्दकोश** – PDF बनाम PNG जनरेशन पर सूक्ष्म नियंत्रण प्रदान करते हैं।
- **अपवाद संभालना** – स्पष्ट त्रुटि संदेश दिखाता है, जो CI पाइपलाइन में डिबगिंग के लिए आवश्यक है।

## Step 4: Run the conversion script

एक छोटा ड्राइवर स्क्रिप्ट बनाएँ (या इंटरैक्टिव रूप से चलाएँ) जो आपकी HTML फ़ाइल और इच्छित आउटपुट स्थानों की ओर इशारा करता है।

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

जब आप स्क्रिप्ट चलाते हैं:

```bash
python convert_html.py
```

आपको यह दिखना चाहिए:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

दोनों फ़ाइलें निर्दिष्ट डायरेक्टरी में दिखाई देंगी, आगे की प्रोसेसिंग (जैसे, ईमेल अटैचमेंट, अभिलेखीय संग्रह, या वेब सर्विंग) के लिए तैयार।

## Step 5: Verify the output (optional)

आप कुछ Python जाँचों के साथ परिणाम जल्दी से पुष्टि कर सकते हैं:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

शून्य‑से‑अधिक आकार सफल परिवर्तन दर्शाता है। PDF को किसी भी व्यूअर में और PNG को इमेज एडिटर में खोलें ताकि लेआउट मूल HTML से मेल खाता हो यह सुनिश्चित हो सके।

## Edge Cases & Common Pitfalls

| स्थिति                                 | समाधान                                                                                     |
|----------------------------------------|--------------------------------------------------------------------------------------------|
| HTML सापेक्ष URLs का उपयोग करता है   | स्क्रिप्ट को HTML वाली डायरेक्टरी से चलाएँ, या विकल्पों में `base_url` सेट करें।        |
| बड़ी पृष्ठों से मेमोरी स्पाइक होते हैं | रेंडरिंग को नियंत्रित करने के लिए `--javascript-delay` या `--zoom` विकल्प जोड़ें।      |
| सर्वर पर फ़ॉन्ट्स गायब हैं               | आवश्यक फ़ॉन्ट पैकेज स्थापित करें या HTML में `<link>` के माध्यम से वेब फ़ॉन्ट एम्बेड करें। |
| “exit status 1” के साथ परिवर्तन विफल   | सुनिश्चित करें कि `enable-local-file-access` सेट है; साथ ही wkhtml बाइनरीज़ को executable बनाएं। |

## Pro tip: Batch conversion

यदि आपको दर्जनों फ़ाइलों के लिए **HTML से PDF उत्पन्न** करना है, तो `convert_html` कॉल को लूप में लपेटें:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

यह पैटर्न न्यूनतम कोड परिवर्तन के साथ हजारों दस्तावेज़ों तक स्केल करता है।

## Conclusion

अब आपके पास Python का उपयोग करके **HTML को PDF में बदलने** और **HTML को PNG के रूप में सहेजने** का एक विश्वसनीय, क्रॉस‑प्लेटफ़ॉर्म तरीका है। एकल `convert_html` फ़ंक्शन दोनों **HTML को PDF के रूप में सहेजना** और **HTML को PNG के रूप में सहेजना** दर्शाता है, जबकि आसपास की सेटअप **HTML से PDF उत्पन्न** और **HTML से इमेज उत्पन्न** को स्पष्ट, पुनरुत्पादनीय तरीके से समझाती है।

अब आप निम्न उन्नत विषयों का अन्वेषण कर सकते हैं:

- PDF में हेडर/फ़ूटर जोड़ना (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- JavaScript‑ड्रिवेन चार्ट्स के साथ पृष्ठ रेंडर करना (`pdf_options["javascript-delay"]`)
- `concurrent.futures` के साथ बैच जॉब्स को समानांतर करना

विभिन्न विकल्पों के साथ प्रयोग करने, कस्टम CSS एम्बेड करने, या स्क्रिप्ट को ऐसे वेब सर्विस में एकीकृत करने के लिए स्वतंत्र महसूस करें जो HTML पेलोड स्वीकार करता हो।

## What Should You Learn Next?

निम्न ट्यूटोरियल्स उन विषयों को कवर करते हैं जो इस गाइड में प्रदर्शित तकनीकों पर आधारित हैं। प्रत्येक संसाधन में पूर्ण कार्यशील कोड उदाहरण और चरण‑दर‑चरण व्याख्याएँ शामिल हैं, जिससे आप अतिरिक्त API फीचर्स में निपुण हो सकें और अपने प्रोजेक्ट्स में वैकल्पिक कार्यान्वयन दृष्टिकोणों का पता लगा सकें।

- [Python में HTML को PDF में बदलें – पूर्ण चरण‑दर‑चरण गाइड](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [Python में Aspose का उपयोग करके HTML को PDF के रूप में सहेजना](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [Python में Aspose.HTML का उपयोग करके HTML को PDF में बदलना](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}