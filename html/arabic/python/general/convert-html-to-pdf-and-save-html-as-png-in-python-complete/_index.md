---
category: general
date: 2026-11-30
description: تحويل HTML إلى PDF باستخدام بايثون عبر سكريبت بسيط. كما يمكنك تعلم كيفية
  حفظ HTML كصورة PNG وتوليد PDF من HTML بسرعة.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: ar
lastmod: 2026-11-30
og_description: حوّل HTML إلى PDF باستخدام بايثون واحفظ HTML كصورة PNG. اتبع هذا الدليل
  خطوة بخطوة لإنشاء ملفات PDF وصور من HTML بسرعة.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: تحويل HTML إلى PDF وحفظ HTML كـ PNG – دليل بايثون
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
title: تحويل HTML إلى PDF وحفظ HTML كصورة PNG في بايثون – دليل كامل
url: /ar/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# تحويل HTML إلى PDF وحفظ HTML كـ PNG في بايثون – دليل كامل

إذا كنت بحاجة إلى **تحويل HTML إلى PDF** مباشرةً، فإن هذا الدرس يوضح لك سكريبت بايثون جاهز للتنفيذ يقوم بذلك بالضبط. بالإضافة إلى ذلك، ستتعرف على كيفية **حفظ HTML كـ PNG** لتتمكن من إنشاء صورة من نفس ملف المصدر دون مغادرة قاعدة الشيفرة الخاصة بك.

ستمرّ بعملية تثبيت غلاف خفيف الوزن، وتكوين المحرك الأساسي، وكتابة بضع أسطر من الشيفرة التي تتعامل مع كل من مخرجات PDF و PNG. في النهاية، ستكون قادرًا على **إنشاء PDF من HTML** و **إنشاء صورة من HTML** باستدعاء دالة واحدة فقط.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

- بايثون 3.8 أو أحدث مثبت
- إلمام أساسي بسطر الأوامر
- ملف HTML تريد تحويله (مثال: `report.html`)

لا توجد خدمات خارجية مطلوبة؛ كل شيء يعمل محليًا.

## الخطوة 1: تثبيت المكتبات المطلوبة

سنستخدم **pdfkit** لإنتاج PDF و **imgkit** لإنتاج PNG. كلاهما أغطية بايثون رقيقة حول الثنائيات `wkhtmltopdf`/`wkhtmltoimage`، التي تقوم بتصوير HTML باستخدام محرك WebKit.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **لماذا هذه الأدوات؟**  
> `wkhtmltopdf` و `wkhtmltoimage` ينتجان نتائج دقيقة بالبكسل لأنهما يصوران الصفحة كما يفعل المتصفح. كما أنهما يدعمان CSS، JavaScript، وميزات HTML5 الحديثة، مما يجعلهما موثوقين لأعباء العمل الإنتاجية.

## الخطوة 2: التحقق من مواقع الثنائيات

يحتاج الغلاف إلى معرفة مكان وجود تنفيذيات `wkhtmltopdf` و `wkhtmltoimage`. في معظم الأنظمة يقوم المثبت بوضعها في `PATH`، لكن يمكنك أيضًا تحديد مسار صريح.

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

> **نصيحة:** إذا كانت الثنائيات موجودة بالفعل في `PATH` الخاص بك، يمكنك حذف المسار الصريح واستخدام `pdfkit.configuration()` دون أي وسائط.

## الخطوة 3: كتابة دالة تحويل قابلة لإعادة الاستخدام

فيما يلي دالة مختصرة تقبل مسار ملف HTML وتنتج كلًا من PDF و PNG. تُظهر **حفظ HTML كـ PDF** و **حفظ HTML كـ PNG** في استدعاء واحد.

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

### شرح الأجزاء الرئيسية

- **التحقق من وجود الملف** – يمنع الفشل الصامت عندما يكون مسار HTML غير صحيح.
- **`enable-local-file-access`** – مطلوب عندما يشير HTML إلى ملفات CSS أو صور محلية.
- **قواميس الخيارات المنفصلة** – تمنحك تحكمًا دقيقًا في توليد PDF مقابل PNG.
- **معالجة الاستثناءات** – تعرض رسائل خطأ واضحة، وهو أمر أساسي لتصحيح الأخطاء في خطوط الأنابيب CI.

## الخطوة 4: تشغيل سكريبت التحويل

أنشئ سكريبت تشغيل صغير (أو نفّذه تفاعليًا) يشير إلى ملف HTML الخاص بك ومواقع الإخراج المطلوبة.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

عند تنفيذ السكريبت:

```bash
python convert_html.py
```

يجب أن ترى:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

سيظهر كلا الملفين في الدليل المحدد، جاهزين للمعالجة اللاحقة (مثل مرفقات البريد الإلكتروني، التخزين الأرشيفي، أو تقديم الويب).

## الخطوة 5: التحقق من النتيجة (اختياري)

يمكنك بسرعة التأكد من النتائج باستخدام بعض الفحوصات في بايثون:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

حجم غير صفري يدل على نجاح التحويل. افتح ملف PDF في أي عارض وملف PNG في محرر صور لتتأكد من أن التخطيط يطابق HTML الأصلي.

## الحالات الخاصة والمشكلات الشائعة

| الحالة                                   | الحل                                                                                         |
|------------------------------------------|----------------------------------------------------------------------------------------------|
| يستخدم HTML عناوين URL نسبية للأصول      | شغّل السكريبت من الدليل الذي يحتوي على ملف HTML، أو عيّن `base_url` في الخيارات.          |
| الصفحات الكبيرة تسبب ارتفاعًا في الذاكرة | أضف خيارات `--javascript-delay` أو `--zoom` للتحكم في عملية التصوير.                     |
| الخطوط مفقودة على الخادم                 | ثبّت حزم الخطوط المطلوبة أو أدمج خطوط الويب عبر `<link>` في HTML.                         |
| فشل التحويل مع “exit status 1”           | تأكد من ضبط `enable-local-file-access`؛ كما تحقق من أن ثنائيات wkhtml قابلة للتنفيذ.      |

## نصيحة احترافية: التحويل على دفعات

إذا كنت بحاجة إلى **إنشاء PDF من HTML** لعشرات الملفات، غلف استدعاء `convert_html` داخل حلقة:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

هذا النمط يتوسع إلى آلاف المستندات مع تغييرات قليلة في الشيفرة.

## الخلاصة

أصبح لديك الآن طريقة موثوقة وعبر المنصات **لتحويل HTML إلى PDF** و **لحفظ HTML كـ PNG** باستخدام بايثون. تُظهر الدالة الوحيدة `convert_html` كلًا من **حفظ HTML كـ PDF** و **حفظ HTML كـ PNG**، بينما يشرح الإعداد المحيط **إنشاء PDF من HTML** و **إنشاء صورة من HTML** بطريقة واضحة وقابلة للتكرار.

من هنا يمكنك استكشاف مواضيع متقدمة مثل:

- إضافة رؤوس/تذييلات إلى PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- تصوير صفحات تحتوي على مخططات مدفوعة بـ JavaScript (`pdf_options["javascript-delay"]`)
- تنفيذ التحويلات الدفعة بالتوازي باستخدام `concurrent.futures`

لا تتردد في تجربة خيارات مختلفة، دمج CSS مخصص، أو دمج السكريبت في خدمة ويب تستقبل حمولات HTML.

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف نهج تنفيذ بديلة في مشاريعك.

- [تحويل HTML إلى PDF في بايثون – دليل خطوة بخطوة كامل](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [كيفية حفظ HTML كـ PDF في بايثون باستخدام Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [كيفية تحويل HTML إلى PDF في بايثون باستخدام Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}