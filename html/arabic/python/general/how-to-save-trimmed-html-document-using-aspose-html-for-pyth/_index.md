---
category: general
date: 2026-12-30
description: تعلم كيفية حفظ مستند HTML مقصوص باستخدام Aspose.HTML للبايثون. قم بتكوين
  عمق معالجة الموارد وتوليد مخرجات نظيفة في دقائق.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save trimmed html document
- Aspose.HTML for Python
- HTMLDocument class
- HtmlSaveOptions
- resource handling depth
- trim HTML resources
language: ar
lastmod: 2026-12-30
og_description: احفظ مستند HTML مقصوص باستخدام Aspose.HTML للبايثون. اتبع هذا الدليل
  لتكوين عمق معالجة الموارد وإنتاج مخرجات HTML نظيفة.
og_image_alt: Screenshot of Python code using Aspose.HTML to save a trimmed HTML document
og_title: حفظ مستند HTML مقصوص باستخدام Aspose.HTML للبايثون – دليل خطوة بخطوة
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  headline: How to save trimmed HTML document using Aspose.HTML for Python
  type: TechArticle
- description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  name: How to save trimmed HTML document using Aspose.HTML for Python
  steps:
  - name: Understanding “resource handling depth”
    text: '- **Depth 0** – No external resources are saved; only the original HTML
      remains. - **Depth 1** – Directly linked resources (images, CSS, JS) are saved.
      - **Depth 2‑4** – Nested resources (e.g., CSS importing other CSS) are also
      saved. - **Depth > 4** – Rarely needed; may increase processing time.'
  - name: 1. Missing resources
    text: 'If a linked resource does not exist on disk or cannot be downloaded, Aspose.HTML
      skips it silently. To detect missing assets, enable logging:'
  - name: 2. Large CSS files with many imports
    text: Deep CSS import chains can exceed the default depth. Increase `max_handling_depth`
      cautiously, as higher values may increase memory consumption.
  - name: 3. Preserving specific resources
    text: 'If you need to keep a particular script or stylesheet regardless of depth,
      add it manually after saving:'
  - name: 4. Encoding issues
    text: 'Aspose.HTML respects the original document’s encoding. For UTF‑8 source
      files, no extra steps are required. For other encodings, specify the charset
      when loading:'
  type: HowTo
- questions:
  - answer: Yes. Inline `style` attributes are part of the HTML markup and are preserved
      regardless of depth.
    question: Does the trimmed document retain inline styles?
  - answer: Set `save_options.resource_handling_options.resource_type = ResourceType.CSS`
      to limit handling to CSS only.
    question: Can I exclude JavaScript while keeping CSS?
  - answer: 'Fonts referenced via `@font-face` are treated as resources. Their inclusion
      depends on the configured depth and the `resource_type` filter. ## Conclusion
      You now know how to **save trimmed HTML document** using Aspose.HTML for Python,
      configure `resource handling depth`, and verify the clean output.'
    question: Will external fonts be downloaded?
  type: FAQPage
tags:
- Aspose.HTML
- Python
- HTML processing
- resource handling
title: كيفية حفظ مستند HTML مقصوص باستخدام Aspose.HTML للبايثون
url: /ar/python/general/how-to-save-trimmed-html-document-using-aspose-html-for-pyth/
---

# كيفية حفظ مستند HTML مقصوص باستخدام Aspose.HTML للبايثون

إذا كنت بحاجة إلى **حفظ مستند HTML مقصوص** بعد إزالة الموارد غير الضرورية، يوضح لك هذا الدليل الخطوات الدقيقة. سترى كيف تقوم بتحميل ملف HTML، وتكوين عمق معالجة الموارد، وكتابة ملف إخراج نظيف باستخدام Aspose.HTML للبايثون.

تقليل حجم HTML يقلل من حجم الصفحة، ويحسن زمن التحميل، ويزيل الروابط المعطلة. يغطي الدرس سير العمل الكامل، من المتطلبات المسبقة إلى التحقق، ويجيب على سيناريوهات “ماذا لو” الشائعة مثل معالجة أشجار الموارد العميقة أو الحفاظ على أصول معينة.

## المتطلبات المسبقة

- Python 3.8 أو أحدث مثبت.
- رخصة نشطة لـ Aspose.HTML للبايثون (أو مفتاح تقييم مؤقت).
- حزمة `aspose-html` مثبتة عبر `pip install aspose-html`.
- ملف HTML مصدر (`input.html`) موجود في دليل معروف.

تضمن هذه العناصر تشغيل الكود دون إعدادات إضافية.

## الخطوة 1: تحميل مستند HTML باستخدام الفئة HTMLDocument

تمثل الفئة `HTMLDocument` الملف المصدر في الذاكرة. تحميل الملف هو المتطلب الأول لأي معالجة لاحقة.

```python
from aspose.html import HTMLDocument

# Load the source HTML document
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html")
```

*لماذا هذا مهم*: إنشاء كائن `HTMLDocument` يحلل العلامات، يبني شجرة DOM، ويجهز المستند للتعديل. بدون تحميل المستند، لا يكون لخيارات الحفظ اللاحقة أي سياق.

## الخطوة 2: إنشاء HtmlSaveOptions وتعيين عمق معالجة الموارد

`HtmlSaveOptions` تتيح لك التحكم في كيفية معالجة الموارد (الصور، CSS، السكريبتات) أثناء عملية الحفظ. تعديل `resource_handling_options.max_handling_depth` يحدد عدد مستويات الموارد المرتبطة التي سيتبعها المكتبة.

```python
from aspose.html import HtmlSaveOptions, ResourceHandlingOptions

# Create save options and configure resource handling depth
save_options = HtmlSaveOptions()
save_options.resource_handling_options = ResourceHandlingOptions()
save_options.resource_handling_options.max_handling_depth = 4
```

*لماذا هذا مهم*: عمق `4` يخبر Aspose.HTML بمتابعة ما يصل إلى أربع طبقات من الموارد المرتبطة (مثلاً ملف CSS يستورد ملف CSS آخر). ضبط العمق يمنع التكرار اللانهائي ويقصر الإخراج على الأصول الأكثر صلة.

### فهم “عمق معالجة الموارد”

- **Depth 0** – لا يتم حفظ أي موارد خارجية؛ يبقى فقط HTML الأصلي.
- **Depth 1** – يتم حفظ الموارد المرتبطة مباشرة (الصور، CSS، JS).
- **Depth 2‑4** – يتم أيضًا حفظ الموارد المتداخلة (مثلاً CSS يستورد CSS آخر).
- **Depth > 4** – نادراً ما يكون مطلوباً؛ قد يزيد من زمن المعالجة.

اختر عمقًا يتناسب مع متطلبات مشروعك. بالنسبة لمعظم مهام تقليم صفحات الويب، يُعد عمق 3‑4 توازنًا بين الاكتمال والأداء.

## الخطوة 3: حفظ مستند HTML المقصوص

بعد تكوين الخيارات، استدعِ طريقة `save` لكتابة الملف المنقّح. تحترم هذه العملية إعداد العمق وتزيل أي موارد تتجاوز الحد المحدد.

```python
# Save the trimmed document using the configured options
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

*لماذا هذا مهم*: طريقة `save` تكتب ملف HTML جديد يحتوي فقط على الموارد حتى العمق المحدد. النتيجة هي **مستند HTML مقصوص محفوظ** يتحمّل أسرع ويسهل أرشفته.

## الخطوة 4: التحقق من الإخراج (اختياري لكن موصى به)

بعد الحفظ، افتح `output.html` في متصفح أو قم بتحليله بأداة مثل BeautifulSoup للتأكد من إزالة الموارد غير المرغوب فيها.

```python
from bs4 import BeautifulSoup

with open("YOUR_DIRECTORY/output.html", "r", encoding="utf-8") as f:
    soup = BeautifulSoup(f, "html.parser")

# Count <img> tags to verify image trimming
img_count = len(soup.find_all("img"))
print(f"Number of images in trimmed document: {img_count}")
```

يجب أن يعكس العدد المطبع فقط الصور التي كانت ضمن عمق المعالجة. إذا كان العدد أعلى مما تتوقع، أعد مراجعة قيمة `max_handling_depth`.

## معالجة الحالات الطرفية الشائعة

### 1. الموارد المفقودة

إذا لم يكن المورد المرتبط موجودًا على القرص أو لا يمكن تنزيله، يتخطى Aspose.HTML ذلك بصمت. لاكتشاف الأصول المفقودة، فعّل التسجيل:

```python
save_options.logging = True  # Enable detailed logs
```

تحقق من مخرجات وحدة التحكم للعثور على تحذيرات حول الملفات غير المتوفرة.

### 2. ملفات CSS الكبيرة مع العديد من الاستيرادات

سلاسل استيراد CSS العميقة قد تتجاوز العمق الافتراضي. زد `max_handling_depth` بحذر، حيث قد تزيد القيم الأعلى من استهلاك الذاكرة.

### 3. الحفاظ على موارد محددة

إذا كنت بحاجة إلى الاحتفاظ بسكريبت أو ورقة أنماط معينة بغض النظر عن العمق، أضفها يدويًا بعد الحفظ:

```python
# Append a custom script tag after trimming
script_tag = html_doc.create_element("script")
script_tag.set_attribute("src", "essential.js")
html_doc.body.append_child(script_tag)
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

### 4. مشاكل الترميز

يحترم Aspose.HTML ترميز المستند الأصلي. بالنسبة لملفات المصدر UTF‑8، لا توجد خطوات إضافية مطلوبة. بالنسبة للترميزات الأخرى، حدد مجموعة الأحرف عند التحميل:

```python
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html", encoding="iso-8859-1")
```

## نصائح احترافية للتقليم الأمثل

- **Reuse save options**: أنشئ نسخة واحدة من `HtmlSaveOptions` إذا كنت تعالج ملفات متعددة في حلقة؛ هذا يقلل من عبء إنشاء الكائنات.
- **Batch processing**: اجمع بين التحميل، التكوين، والحفظ داخل حلقة `for` لأتمتة تقليم دليل كامل.
- **Profile performance**: استخدم وحدة `time` في بايثون لقياس كيف تؤثر قيم العمق المختلفة على زمن المعالجة، خاصة للمواقع الكبيرة.

```python
import time, os

def trim_html(file_path, out_path, depth=4):
    start = time.time()
    doc = HTMLDocument(file_path)
    opts = HtmlSaveOptions()
    opts.resource_handling_options = ResourceHandlingOptions()
    opts.resource_handling_options.max_handling_depth = depth
    doc.save(out_path, opts)
    print(f"Trimmed {os.path.basename(file_path)} in {time.time() - start:.2f}s")

# Example batch call
for file in os.listdir("YOUR_DIRECTORY"):
    if file.endswith(".html"):
        trim_html(f"YOUR_DIRECTORY/{file}", f"YOUR_DIRECTORY/trimmed/{file}")
```

## الأسئلة المتكررة

**س: هل يحتفظ المستند المقصوص بالأنماط المضمنة؟**  
ج: نعم. سمات `style` المضمنة هي جزء من علامات HTML وتُحفظ بغض النظر عن العمق.

**س: هل يمكنني استبعاد JavaScript مع الحفاظ على CSS؟**  
ج: اضبط `save_options.resource_handling_options.resource_type = ResourceType.CSS` لتقييد المعالجة بـ CSS فقط.

**س: هل سيتم تنزيل الخطوط الخارجية؟**  
ج: الخطوط المشار إليها عبر `@font-face` تُعامل كموارد. يعتمد تضمينها على العمق المكوّن ومرشح `resource_type`.

## الخاتمة

أنت الآن تعرف كيف **تحفظ مستند HTML مقصوص** باستخدام Aspose.HTML للبايثون، وتكوّن `resource handling depth`، وتتحقق من الإخراج النظيف. يغطي الدليل تحميل فئة HTMLDocument، إعداد HtmlSaveOptions، معالجة الحالات الطرفية، وتحسين عمليات الدفعات.

بعد ذلك، استكشف المواضيع ذات الصلة مثل **تحويل HTML إلى PDF باستخدام Aspose.HTML**، **دمج الخطوط في الصفحات المقصوصة**، أو **دمج عملية التقليم في خط أنابيب CI**. جرّب قيم عمق مختلفة ومرشحات الموارد لتخصيص الإخراج وفقًا لأهداف أداء مشروعك.

---  

## ماذا يجب أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [كيفية تكوين معالجة موارد HTML في بايثون وتحميل مستند HTML](/html/english/python/general/how-to-configure-html-resource-handling-in-python-and-load-a/)
- [كيفية تعيين max_handling_depth في Aspose.HTML بايثون – دليل كامل](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [كيفية تحديد عمق الموارد المتداخلة مع Aspose.HTML في بايثون](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)