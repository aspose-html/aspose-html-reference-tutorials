---
category: general
date: 2026-12-30
description: تعلم كيفية تكوين معالجة موارد HTML باستخدام Aspose.HTML. حدّ عمق الموارد
  المتداخلة واحفظ المستندات بكفاءة باستخدام HtmlSaveOptions.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- configure HTML resource handling
- resource handling options
- HtmlSaveOptions
- nested resource depth
- HTMLDocument save
language: ar
lastmod: 2026-12-30
og_description: قم بتكوين معالجة موارد HTML في Aspose.HTML لتحديد عمق الموارد المتداخلة.
  اتبع هذا الدليل الكامل لحفظ HTML بكفاءة.
og_image_alt: Code view illustrating how to configure HTML resource handling with
  Aspose.HTML
og_title: تكوين معالجة موارد HTML – دليل خطوة بخطوة لـ Aspose.HTML
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  headline: How to configure HTML resource handling in Aspose.HTML
  type: TechArticle
- description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  name: How to configure HTML resource handling in Aspose.HTML
  steps:
  - name: Sets a depth limit of five levels for resource handling.
    text: Sets a depth limit of five levels for resource handling.
  - name: Embeds all allowed resources directly into the output HTML.
    text: Embeds all allowed resources directly into the output HTML.
  - name: Loads `big.html` from the specified directory.
    text: Loads `big.html` from the specified directory.
  - name: Saves the processed file as `out.html`, respecting the depth limit.
    text: Saves the processed file as `out.html`, respecting the depth limit.
  type: HowTo
tags:
- Aspose.HTML
- HTML processing
- .NET
title: كيفية تكوين معالجة موارد HTML في Aspose.HTML
url: /ar/python/general/how-to-configure-html-resource-handling-in-aspose-html/
---

# كيفية تكوين معالجة موارد HTML في Aspose.HTML

إذا كنت بحاجة إلى **تكوين معالجة موارد HTML** للصفحات الويب الكبيرة، يوضح لك هذا الدليل الخطوات الدقيقة. من خلال تحديد عمق الموارد المتداخلة، تمنع التحميلات غير المتوقعة وتحافظ على توقع حجم ملفات الإخراج.

في هذا البرنامج التعليمي ستتعرف على كيفية استخدام **ResourceHandlingOptions**، وربطها بـ **HtmlSaveOptions**، وأخيرًا حفظ `HTMLDocument` مع الحدود المكوَّنة. لا تحتاج إلى أدوات خارجية—فقط مكتبة Aspose.HTML for .NET.

## المتطلبات المسبقة

* .NET 6.0 أو أحدث مثبت  
* رخصة أو نسخة تقييم مجانية من **Aspose.HTML for .NET**  
* بيئة تطوير متكاملة مثل Visual Studio 2022 (أي محرر يدعم C# يعمل)  

تفترض مقتطفات الشيفرة أنك قد أضفت حزمة NuGet `Aspose.Html` إلى مشروعك:

```bash
dotnet add package Aspose.Html
```

## الخطوة 1: إنشاء وتكوين **resource handling options**

أول شيء يجب القيام به هو إنشاء كائن `ResourceHandlingOptions` وتعيين الخاصية `MaxHandlingDepth`. هذه الخاصية تخبر أداة الحفظ بعدد المستويات من الموارد المرتبطة (الصور، CSS، السكريبتات، إلخ) التي يجب متابعتها قبل التوقف.

```csharp
using Aspose.Html;
using Aspose.Html.Saving;

// Step 1 – configure resource handling
var handlingOptions = new ResourceHandlingOptions
{
    // Stop after 5 levels of nested resources.
    MaxHandlingDepth = 5
};
```

*لماذا هذا مهم:* غالبًا ما تشير صفحات HTML الكبيرة إلى صفحات أخرى، والتي بدورها تشير إلى موارد إضافية. بدون حد للعمق قد تتجول أداة الحفظ عبر الويب بالكامل، مما يؤدي إلى أخطاء نفاد الذاكرة أو ملفات إخراج ضخمة جدًا. ضبط `MaxHandlingDepth` إلى رقم معقول، مثل **5**، يوازن بين الاكتمال والأداء.

## الخطوة 2: ربط الخيارات بـ **HtmlSaveOptions**

بعد ذلك، أنشئ مثيلًا من `HtmlSaveOptions` وعيّن `ResourceHandlingOptions` التي قمت بتكوينها للتو. `HtmlSaveOptions` يتحكم في طريقة كتابة المستند إلى القرص، بما في ذلك ما إذا كانت الموارد مدمجة، محفوظة خارجيًا، أو متجاهلة.

```csharp
// Step 2 – attach the handling options to save options
var saveOptions = new HtmlSaveOptions
{
    ResourceHandlingOptions = handlingOptions,
    // Optional: embed all resources into the HTML file.
    EmbedResources = true
};
```

*لماذا هذا مهم:* من خلال ربط `ResourceHandlingOptions` بـ `HtmlSaveOptions`، تضمن احترام حد العمق أثناء عملية الحفظ. علم `EmbedResources` اختياري لكنه غالبًا ما يكون مفيدًا عندما تحتاج إلى ملف HTML واحد مكتمل ذاتيًا.

## الخطوة 3: تحميل مستند HTML المصدر وحفظه باستخدام الخيارات المكوَّنة

الآن قم بتحميل ملف HTML الأصلي باستخدام `HTMLDocument` واستدعِ `Save`، مع تمرير `HtmlSaveOptions`. ستحترم أداة الحفظ الحد الأقصى للعمق الذي حددته مسبقًا.

```csharp
// Step 3 – load and save the document using the configured options
var sourcePath = @"YOUR_DIRECTORY\big.html";
var outputPath = @"YOUR_DIRECTORY\out.html";

var document = new HTMLDocument(sourcePath);
document.Save(outputPath, saveOptions);
```

*لماذا هذا مهم:* هذه الدعوة الواحدة تقوم بالعمل الشاق—تحليل المصدر، تحميل الموارد المرتبطة حتى العمق المحدد، وكتابة HTML النهائي. لأنك **قمت بتكوين معالجة موارد HTML**، تنتهي العملية بسرعة ويبقى حجم الإخراج تحت السيطرة.

### النتيجة المتوقعة

بعد تشغيل البرنامج، سيحتوي `out.html` على:

* الترميز الأصلي من `big.html`  
* جميع الموارد حتى خمسة مستويات عميقة (الصور، CSS، الخطوط، إلخ) مدمجة مباشرة إذا كان `EmbedResources` يساوي `true`  
* لا توجد إشارات إلى موارد تتجاوز المستوى الخامس، مما يمنع التحميلات المكسورة أو اللانهائية  

افتح `out.html` في متصفح للتحقق من أن الصفحة تُعرض بشكل صحيح وأنه لا يتم إجراء أي طلبات شبكة خارجية للموارد الأعمق.

## الاختلافات الشائعة وحالات الحافة

| الحالة | كيفية تعديل الشيفرة |
|-----------|-----------------------|
| **تريد تجاهل جميع الموارد الخارجية** | عيّن `saveOptions.EmbedResources = false` واختياريًا `saveOptions.ResourceSavingMode = ResourceSavingMode.NoResources`. |
| **مطلوب عمق مختلف لمشروع معين** | غيّر `handlingOptions.MaxHandlingDepth` إلى الرقم المطلوب (مثلاً `2` للحفظ الضحل). |
| **الحفظ إلى تدفق ذاكرة بدلاً من ملف** | استبدل `document.Save(outputPath, saveOptions);` بـ `using var stream = new MemoryStream(); document.Save(stream, saveOptions);` |
| **التشغيل على .NET Core بدون رخصة** | استخدم وضع التقييم المجاني؛ يبقى استخدام الـ API كما هو. |
| **معالجة العديد من ملفات HTML دفعة واحدة** | ضع منطق الخطوات الثلاث داخل حلقة `foreach` وأعد استخدام كائن `saveOptions` نفسه لتجنب التخصيصات المتكررة. |

**نصيحة احترافية:** إذا لاحظت فقدان صور بعد الحفظ، زد `MaxHandlingDepth` أو افحص HTML المصدر للعثور على `<iframe>` أو عبارات CSS `@import` المتداخلة بعمق والتي قد تتجاوز الحد.

## مثال كامل قابل للتنفيذ

فيما يلي تطبيق كونسول كامل يوضح سير العمل بالكامل. انسخ الشيفرة إلى مشروع `.csproj` جديد وشغّله.

```csharp
using System;
using Aspose.Html;
using Aspose.Html.Saving;

namespace HtmlResourceHandlingDemo
{
    class Program
    {
        static void Main()
        {
            // Configure resource handling – stop after 5 levels.
            var handlingOptions = new ResourceHandlingOptions
            {
                MaxHandlingDepth = 5
            };

            // Prepare save options and attach the handling configuration.
            var saveOptions = new HtmlSaveOptions
            {
                ResourceHandlingOptions = handlingOptions,
                EmbedResources = true   // Produce a single self‑contained HTML file.
            };

            // Paths – modify to point to your actual files.
            string sourcePath = @"YOUR_DIRECTORY\big.html";
            string outputPath = @"YOUR_DIRECTORY\out.html";

            // Load the source document.
            var document = new HTMLDocument(sourcePath);

            // Save using the configured options.
            document.Save(outputPath, saveOptions);

            Console.WriteLine($"Document saved to {outputPath} with max handling depth {handlingOptions.MaxHandlingDepth}.");
        }
    }
}
```

**ما يفعله هذا البرنامج:**

1. يحدد حد عمق قدره خمسة مستويات لمعالجة الموارد.  
2. يدمج جميع الموارد المسموح بها مباشرةً في HTML الناتج.  
3. يحمل `big.html` من الدليل المحدد.  
4. يحفظ الملف المعالج كـ `out.html`، مع احترام حد العمق.  

شغّل البرنامج، ثم افتح `out.html` في أي متصفح. يجب أن ترى الصفحة معروضة تمامًا كما الأصل، ولكن بدون أي طلبات شبكة للموارد التي تتجاوز خمسة مستويات.

## الخلاصة

أنت الآن تعرف كيفية **تكوين معالجة موارد HTML** في Aspose.HTML، وتحديد عمق الموارد المتداخلة، وحفظ المستندات بكفاءة. بإنشاء كائن `ResourceHandlingOptions`، وربطه بـ `HtmlSaveOptions`، واستخدام هذه الخيارات عند استدعاء `HTMLDocument.Save`، تحصل على تحكم كامل في كيفية معالجة الأصول الخارجية.

بعد ذلك، قد تستكشف:

* **ضبط دقيق لأنماط حفظ الموارد** (مثلاً `ResourceSavingMode.External`)  
* **ضغط الموارد المدمجة** لتقليل حجم الملف  
* **معالجة دفعة متعددة لملفات HTML** باستخدام التوازي للترحيلات على نطاق واسع  

جرّب قيمًا مختلفة لـ `MaxHandlingDepth` واستراتيجيات الدمج للعثور على النقطة المثالية لأداء مشروعك ومتطلبات حجمه. برمجة سعيدة!

## ما الذي يجب أن تتعلمه بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [معالج الموارد المخصص في Aspose HTML – دليل الحفظ إلى تدفق](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [كيفية تحديد عمق الموارد المتداخلة مع Aspose.HTML في Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)
- [إنشاء خيارات معالجة الموارد وتحميل مستند HTML في Python](/html/english/python/general/create-resource-handling-options-and-load-an-html-document-i/)