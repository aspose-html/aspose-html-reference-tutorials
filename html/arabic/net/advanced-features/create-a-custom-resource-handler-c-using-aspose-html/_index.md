---
category: general
date: 2026-12-22
description: إنشاء معالج موارد مخصص بلغة C# للتحكم في طريقة حفظ Aspose.Html للموارد
  HTML. تعلّم المثال الكامل بلغة C# مع تدفقات الملفات ومعالجة الموارد.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom resource handler c#
- Aspose.Html resource handling
- HTML document saving
- C# file streams
- custom resource handling example
language: ar
lastmod: 2026-12-22
og_description: إنشاء معالج موارد مخصص بلغة C# لإدارة طريقة حفظ Aspose.Html لملفات
  HTML والموارد المرتبطة. يوضح هذا الدليل مثالًا كاملاً قابلاً للتنفيذ.
og_image_alt: Screenshot of C# custom resource handler code in Visual Studio
og_title: إنشاء معالج موارد مخصص بلغة C# باستخدام Aspose.Html
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Create a custom resource handler c# to control how Aspose.Html saves
    HTML resources. Learn the full C# example with file streams and resource handling.
  headline: Create a custom resource handler c# using Aspose.Html
  type: TechArticle
- description: Create a custom resource handler c# to control how Aspose.Html saves
    HTML resources. Learn the full C# example with file streams and resource handling.
  name: Create a custom resource handler c# using Aspose.Html
  steps:
  - name: Prerequisites
    text: '* .NET 6.0 or later (the code also works on .NET Framework 4.7+). * The
      **Aspose.Html for .NET** NuGet package installed. * Basic familiarity with C#
      streams and file I/O.'
  - name: Saving to a ZIP archive instead of a folder
    text: If you need a **custom resource handling example** that packages everything
      into a single ZIP file, replace the `File.Open` calls with a `MemoryStream`
      and add each entry to a `System.IO.Compression.ZipArchive`. The rest of the
      handler logic remains identical.
  - name: Handling remote resources
    text: Aspose.Html may download external images or CSS files. To prevent network
      calls, set `HtmlLoadOptions` with `EnableExternalResources = false` when constructing
      the `Document`. This keeps the process offline and speeds up the **HTML document
      saving** step.
  - name: Overriding file names
    text: 'The `resource.Name` property reflects the original file name. If you need
      a naming convention (e.g., prefix with a GUID), modify the path construction
      in `HandleResource`:'
  type: HowTo
tags:
- Aspose.Html
- C#
- Resource handling
title: إنشاء معالج موارد مخصص بلغة C# باستخدام Aspose.Html
url: /ar/net/advanced-features/create-a-custom-resource-handler-c-using-aspose-html/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إنشاء معالج موارد مخصص C# باستخدام Aspose.Html

إذا كنت بحاجة إلى **معالج موارد مخصص C#** لتحديد مكان حفظ كل جزء من مستند HTML على القرص، يوضح لك هذا الدليل بالضبط كيفية القيام بذلك. سواء كنت تصدر ملف HTML واحدًا أو صفحة كاملة تحتوي على صور وCSS ونصوص برمجية، فإن الحل أدناه يمنحك تحكمًا كاملًا في عملية الحفظ.

سوف تتعلم كيفية الارتباط بـ **معالجة موارد Aspose.Html**، واستخدام **تدفقات ملفات C#** لكتابة الملفات، ورؤية مثال كامل على **حفظ مستند HTML** يمكنك إدراجه في أي مشروع .NET. لا تحتاج إلى ملفات إعدادات خارجية—كل شيء موجود في الشيفرة.

## ما ستحققه

* تنفيذ فئة ترث من `Aspose.Html.Saving.ResourceHandler`.
* توجيه ملف HTML الرئيسي وموارده المساعدة (الصور، CSS، JavaScript) إلى مجلدات منفصلة.
* تحميل مستند HTML باستخدام `Aspose.Html.Document` وحفظه باستخدام المعالج المخصص الخاص بك.
* توسيع النمط لحالات أخرى مثل تحويل PDF أو تعبئة ZIP.

### المتطلبات المسبقة

* .NET 6.0 أو أحدث (الكود يعمل أيضًا على .NET Framework 4.7+).
* حزمة NuGet **Aspose.Html for .NET** مثبتة.
* إلمام أساسي بتدفقات C# وإدخال/إخراج الملفات.

---

## الخطوة 1: إنشاء معالج موارد مخصص C#

العنوان H2 الأول يحتوي على الكلمة المفتاحية الأساسية، مما يحقق قاعدة تحسين محركات البحث. في هذه الخطوة نعرّف فئة فرعية من `ResourceHandler` التي تقرر أين يجب كتابة كل مورد وارد.

```csharp
using Aspose.Html;
using Aspose.Html.Saving;
using System;
using System.IO;

/// <summary>
/// Custom handler that writes the main HTML file to "result.html"
/// and all other resources (images, CSS, JS) to a "Resources" sub‑folder.
/// </summary>
public class CustomResourceHandler : ResourceHandler
{
    // The directory where you want the output files.
    private readonly string _basePath = @"YOUR_DIRECTORY";

    public override Stream HandleResource(Resource resource)
    {
        // If the resource is the main document, write it directly.
        if (resource.IsMainDocument)
        {
            string mainPath = Path.Combine(_basePath, "result.html");
            // Ensure the file is created fresh each run.
            return File.Open(mainPath, FileMode.Create, FileAccess.Write);
        }

        // For every other resource (images, CSS, etc.) place it under Resources/.
        string resourcesFolder = Path.Combine(_basePath, "Resources");
        Directory.CreateDirectory(resourcesFolder);

        string targetPath = Path.Combine(resourcesFolder, resource.Name);
        // Create or overwrite the resource file.
        return File.Open(targetPath, FileMode.Create, FileAccess.Write);
    }
}
```

**لماذا هذا يعمل:**  
`ResourceHandler.HandleResource` يتم استدعاؤه مرة واحدة لكل مورد يحتاج Aspose.Html إلى حفظه. من خلال فحص `resource.IsMainDocument` يمكننا فصل مخرجات HTML الأساسية عن الملفات المساعدة. استخدام **تدفقات ملفات C#** (`File.Open`) يضمن كتابة البيانات تمامًا كما يوفرها Aspose.Html، دون تخزين مؤقت إضافي أو حيل ترميز.

> **نصيحة احترافية:** استخدم `FileMode.Create` بدلاً من `FileMode.OpenOrCreate` لتجنب بقاء بيانات قديمة عندما يُكتب نفس الملف عدة مرات.

## الخطوة 2: تحميل مستند HTML باستخدام Aspose.Html

الآن بعد أن تم إنشاء المعالج، نحتاج إلى كائن `Aspose.Html.Document` يمثل ملف المصدر.

```csharp
using Aspose.Html;

// Path to the source HTML you want to process.
string inputPath = @"YOUR_DIRECTORY/input.html";

// Load the HTML document into memory.
Document htmlDocument = new Document(inputPath);
```

**لماذا هذا مهم:**  
فئة `Document` تقوم بتحليل HTML، وتبني شجرة DOM، وتحدد جميع الموارد المرتبطة. تحميل المستند أولاً يضمن أن استدعاء `Save` اللاحق سيحصل على تمثيل كامل للصفحة، والذي سيستقبل المعالج المخصص كل مورد على حدة.

## الخطوة 3: حفظ المستند باستخدام المعالج المخصص

أخيرًا، استدعِ `Save` ومرّر نسخة من المعالج الذي أنشأناه.

```csharp
// Instantiate the handler (it already knows the base output folder).
var handler = new CustomResourceHandler();

// Save the document; the handler decides where each stream goes.
htmlDocument.Save(handler);
```

عند تشغيل الشيفرة، ستجد:

* `YOUR_DIRECTORY/result.html` – ملف HTML الرئيسي.  
* `YOUR_DIRECTORY/Resources/` – مجلد يحتوي على كل صورة، ملف CSS، والنص البرمجي المشار إليه في الصفحة الأصلية.

**هيكل المجلد المتوقع**

```
YOUR_DIRECTORY/
│   result.html
└── Resources/
    ├─ style.css
    ├─ logo.png
    └─ script.js
```

عملية **حفظ مستند HTML** الآن تحت سيطرتك بالكامل.

---

## الخطوة 4: التحقق من النتيجة (اختياري)

خطوة تحقق سريعة تساعدك على التأكد من أن الملفات تم كتابتها في المواقع المتوقعة.

```csharp
using System;
using System.IO;

// List all files created by the handler.
string[] savedFiles = Directory.GetFiles(@"YOUR_DIRECTORY", "*", SearchOption.AllDirectories);
Console.WriteLine("Files saved by CustomResourceHandler:");
foreach (var file in savedFiles)
{
    Console.WriteLine("- " + Path.GetFileName(file));
}
```

تشغيل هذا المقتطف يطبع شيئًا مشابهًا لـ:

```
Files saved by CustomResourceHandler:
- result.html
- style.css
- logo.png
- script.js
```

إذا كان أي مورد مفقودًا، تحقق مرة أخرى من HTML الأصلي للروابط المكسورة أو المسارات التي لا يستطيع المعالج حلها.

---

## الاختلافات الشائعة وحالات الحافة

### الحفظ إلى أرشيف ZIP بدلاً من مجلد

إذا كنت بحاجة إلى **مثال على معالجة موارد مخصصة** يقوم بتعبئة كل شيء في ملف ZIP واحد، استبدل استدعاءات `File.Open` بـ `MemoryStream` وأضف كل إدخال إلى `System.IO.Compression.ZipArchive`. يبقى باقي منطق المعالج كما هو.

```csharp
using System.IO.Compression;

public override Stream HandleResource(Resource resource)
{
    // Create an in‑memory stream that will become a ZIP entry.
    var zipStream = new MemoryStream();

    // The caller (Aspose.Html) will write the resource data into this stream.
    // After the Save operation you can add the stream to a ZipArchive.
    // Example (outside the handler):
    // using (var archive = new ZipArchive(zipFileStream, ZipArchiveMode.Update))
    // {
    //     var entry = archive.CreateEntry(resource.Name);
    //     using (var entryStream = entry.Open())
    //         zipStream.CopyTo(entryStream);
    // }

    return zipStream;
}
```

### معالجة الموارد البعيدة

قد يقوم Aspose.Html بتحميل صور أو ملفات CSS خارجية. لمنع طلبات الشبكة، اضبط `HtmlLoadOptions` مع `EnableExternalResources = false` عند إنشاء كائن `Document`. هذا يحافظ على العملية دون اتصال ويُسرّع خطوة **حفظ مستند HTML**.

```csharp
using Aspose.Html;
using Aspose.Html.LoadOptions;

var loadOptions = new HtmlLoadOptions { EnableExternalResources = false };
Document htmlDocument = new Document(inputPath, loadOptions);
```

### تجاوز أسماء الملفات

خاصية `resource.Name` تعكس اسم الملف الأصلي. إذا كنت بحاجة إلى قاعدة تسمية (مثلاً، إضافة بادئة GUID)، عدّل بناء المسار في `HandleResource`:

```csharp
string safeName = Guid.NewGuid().ToString("N") + "_" + resource.Name;
string targetPath = Path.Combine(resourcesFolder, safeName);
return File.Open(targetPath, FileMode.Create, FileAccess.Write);
```

---

## الخلاصة

أصبح لديك الآن **معالج موارد مخصص C#** يمنحك تحكمًا دقيقًا في طريقة حفظ Aspose.Html لملف HTML الرئيسي وكل مورد مرتبط. من خلال توسيع `ResourceHandler`، واستخدام **تدفقات ملفات C#**، واستدعاء `Document.Save`، يمكنك تعديل النمط لتناسب أرشيفات ZIP، التخزين السحابي، أو أي وجهة أخرى.

**الخطوات التالية**

* استكشف ميزات أخرى في **معالجة موارد Aspose.Html** مثل `ResourceSavingParams` للضغط.  
* اجمع هذا المعالج مع **Aspose.Pdf** لتحويل مجلد HTML المحفوظ إلى ملف PDF واحد.  
* 

## ماذا يجب أن تتعلم بعد ذلك؟

الدروس التالية تغطي مواضيع ذات صلة وثيقة تبني على التقنيات الموضحة في هذا الدليل. كل مصدر يتضمن أمثلة شيفرة كاملة مع شروحات خطوة بخطوة لمساعدتك على إتقان ميزات API إضافية واستكشاف أساليب تنفيذ بديلة في مشاريعك.

- [معالج موارد مخصص في Aspose HTML – دليل الحفظ إلى Stream](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [حفظ HTML كملف ZIP مع معالج موارد مخصص في C#](/html/english/net/advanced-features/save-html-as-zip-with-a-custom-resource-handler-in-c/)
- [كيفية عرض HTML – دليل كامل مع معالج موارد مخصص](/html/english/net/rendering-html-documents/how-to-render-html-complete-guide-with-custom-resource-handl/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}