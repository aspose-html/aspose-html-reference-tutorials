---
category: general
date: 2026-11-30
description: تعلم كيفية إنشاء مستند SVG، وتعيين لون التعبئة في SVG، وحفظ ملف SVG باستخدام
  بايثون لتصدير شعار كملف SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: ar
lastmod: 2026-11-30
og_description: إنشاء مستند SVG باستخدام بايثون، تعيين لون التعبئة في SVG، وحفظ ملف
  SVG لتصدير الشعار كملف SVG في بضع خطوات سهلة.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: إنشاء مستند SVG في بايثون – دليل خطوة بخطوة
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
title: كيفية إنشاء مستند SVG وتصدير شعار باستخدام Python
url: /ar/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إنشاء مستند SVG وتصدير شعار باستخدام بايثون

إذا كنت بحاجة إلى **إنشاء مستند SVG** برمجياً، يوضح لك هذا الدليل الخطوات بالضبط. ستتعرف على كيفية **تعيين لون التعبئة في SVG**، إضافة الأشكال الأساسية، و**حفظ ملف SVG** حتى تتمكن من **تصدير الشعار كملف SVG** للاستخدام على الويب أو للطباعة.

إنشاء الرسومات المتجهة في الوقت الفعلي يلغي الحاجة إلى أدوات التصميم اليدوية. بنهاية هذا الدرس ستحصل على دالة بايثون قابلة لإعادة الاستخدام تُنتج شعار SVG نظيف بأي حجم تختاره.

## المتطلبات المسبقة

قبل أن تبدأ، تأكد من وجود ما يلي:

* Python 3.8+ مثبت  
* مكتبة `svgwrite` (`pip install svgwrite`) – مكتبة خفيفة لإنشاء SVG  
* إلمام أساسي بدوال بايثون ومسارات الملفات  

لا توجد تبعيات نظام إضافية مطلوبة.

## الخطوة 1: إنشاء مستند SVG باستخدام svgwrite

الخطوة الأولى هي إنشاء كائن `svgwrite.Drawing`. يمثل هذا الكائن ملف SVG بالكامل ويزودك بطرق لإضافة الأشكال والنص والعناصر المتجهة الأخرى.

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

*لماذا هذا مهم*: تهيئة المستند تعزل سياق الرسم، مما يتيح لك إعادة استخدام نفس الدالة لشعارات أو أيقونات متعددة دون الحاجة لإعادة تعريف الشيفرة الأساسية.

## الخطوة 2: تعيين لون التعبئة في SVG وإضافة الأشكال

عادةً ما يتكون الشعار من أشكال هندسية بسيطة. أدناه نرسم دائرة زرقاء ومستطيل أبيض، موضحين **تعيين لون التعبئة في SVG** لكل عنصر.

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

*لماذا هذا مهم*: تعيين لون التعبئة صراحةً يضمن عرضًا متسقًا عبر المتصفحات ومحررات المتجهات. طريقة `fill` تقبل أي سلسلة لون CSS، مما يتيح لك مطابقة ألوان العلامة التجارية بدقة.

## الخطوة 3: حفظ ملف SVG على القرص

بعد بناء الرسم، تحتاج إلى **حفظ ملف SVG** حتى يمكن استخدامه من قبل المتصفحات أو أدوات التصميم أو خطوط أنابيب CI.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

طريقة `svgwrite.Drawing.save()` تكتب ملف `.svg` بترميز UTF‑8. بما أن اسم الملف تم تمريره عند إنشاء المستند، فإن موقع الإخراج يكون محددًا مسبقًا.

## مثال كامل: تصدير الشعار كملف SVG

جمع الأجزاء معًا يمنحك روتينًا واحدًا قابلًا للاستدعاء **لتصدير الشعار كملف SVG** بسطر واحد فقط من الشيفرة.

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

### النتيجة المتوقعة

تشغيل السكريبت ينتج ملف `generated_svgs/logo.svg` بمحتوى مشابه لـ:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

فتح الملف في المتصفح يعرض دائرة زرقاء مع مربع أبيض فوقها — بالضبط الشعار الذي برمجناه.

![Diagram showing a created SVG document with a logo](logo-preview.svg){alt="مخطط يوضح مستند SVG تم إنشاؤه مع شعار"}

## الاختلافات الشائعة وحالات الحافة

| الحالة | كيفية تعديل الشيفرة |
|-----------|-----------------------|
| **حجم لوحة رسم مختلف** | مرّر زوج `size` مخصص إلى `create_svg_document`، مثلًا `(400, 400)`. |
| **ألوان متعددة** | استدعِ `element.fill(color='…')` لكل شكل؛ يمكنك أيضًا استخدام التدرجات عبر `svgwrite.gradients`. |
| **خلفية شفافة** | احذف أي `fill` على عنصر `<svg>` الجذري؛ القيمة الافتراضية شفافة. |
| **إدراج نص** | استخدم `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **إنشاء دفعات** | كرّر عبر قائمة من أسماء الملفات واستدعِ `export_logo_as_svg` لكل منها، مع إعادة استخدام منطق الرسم نفسه. |

**نصيحة محترف:** عند إنشاء العديد من ملفات SVG في خط أنابيب CI، اضبط `profile='tiny'` للحفاظ على حجم الملف أقل من 5 KB، مما يسرّع المعالجة اللاحقة.

## الخلاصة

أنت الآن تعرف كيف **تنشئ مستند SVG**، **تحدد لون التعبئة في SVG**، وت **حفظ ملف SVG** لت **تصدير الشعار كملف SVG** باستخدام مكتبة `svgwrite` في بايثون. الحل الكامل مُغلق في دوال قابلة لإعادة الاستخدام، مما يسهل دمجه في خدمات الويب، سكريبتات البناء الآلية، أو الأدوات المكتبية.

الخطوات التالية التي قد تستكشفها:

* إضافة **كيفية إنشاء رسومات SVG متحركة** باستخدام عناصر `<animate>`  
* تحويل SVG إلى PNG في الوقت الفعلي باستخدام `cairosvg`  
* تضمين SVG المُنشأ مباشرةً في قوالب HTML للعلامة التجارية الديناميكية  

لا تتردد في تجربة أشكال، ألوان، وأحجام مختلفة—الرسومات المتجهة تمنحك قابلية توسع لا نهائية دون فقدان الجودة. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات التي تم توضيحها في هذا الدليل. كل مورد يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}