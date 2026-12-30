---
category: document-processing
date: 2026-12-30
description: บันทึก HTML พร้อมรูปภาพโดยใช้ตัวจัดการทรัพยากรแบบกำหนดเองใน Aspose.HTML
  แล้วรวมทุกอย่างเป็นไฟล์ ZIP ทำตามบทแนะนำ C# ขั้นตอนต่อขั้นตอนนี้.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: th
lastmod: 2026-12-30
og_description: บันทึก HTML พร้อมรูปภาพโดยใช้ตัวจัดการทรัพยากรแบบกำหนดเองใน Aspose.HTML
  และรวมมาร์กอัปและทรัพยากรเป็นไฟล์ ZIP เรียนรู้การทำงานเต็มรูปแบบด้วย C#
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: บันทึก HTML พร้อมรูปภาพโดยใช้ตัวจัดการทรัพยากรแบบกำหนดเอง – บทเรียน C#
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Save HTML with images using a custom resource handler in Aspose.HTML
    and bundle everything into a ZIP archive. Follow this step‑by‑step C# tutorial.
  headline: Save HTML with images using a custom resource handler – complete C# guide
  type: TechArticle
- description: Save HTML with images using a custom resource handler in Aspose.HTML
    and bundle everything into a ZIP archive. Follow this step‑by‑step C# tutorial.
  name: Save HTML with images using a custom resource handler – complete C# guide
  steps:
  - name: Use a file‑based stream instead of `MemoryStream`
    text: '`MemoryStream` works for small images, but it can exhaust memory with large
      assets. Replace it with a `FileStream` that writes directly to the temporary
      folder:'
  - name: Preserve folder hierarchy
    text: 'If you need resources to appear in subfolders (e.g., `images/logo.png`),
      set the `RelativePath` property on the `Resource` object before returning the
      stream:'
  - name: Handling CSS and fonts
    text: The same handler captures CSS files and font files referenced by the HTML.
      No extra code is required; just ensure the markup points to those resources
      correctly.
  type: HowTo
tags:
- Aspose.HTML
- C#
- ZIP
title: บันทึก HTML พร้อมรูปภาพโดยใช้ตัวจัดการทรัพยากรแบบกำหนดเอง – คู่มือ C# ฉบับสมบูรณ์
url: /th/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# บันทึก HTML พร้อมรูปภาพโดยใช้ตัวจัดการทรัพยากรแบบกำหนดเอง – คู่มือ C# ฉบับสมบูรณ์

หากคุณต้องการ **บันทึก HTML พร้อมรูปภาพโดยใช้ตัวจัดการทรัพยากรแบบกำหนดเอง** บทแนะนำนี้จะแสดงให้คุณเห็นขั้นตอนที่ทำได้อย่างแม่นยำด้วย Aspose.HTML สำหรับ .NET โดยการแนบตัวจัดการที่จับทุกทรัพยากรภายนอก คุณสามารถรวม markup และรูปภาพไว้ในไฟล์ ZIP ไฟล์เดียวที่ทำงานแบบออฟไลน์ได้

คุณจะได้เรียนรู้วิธีการ:

* สร้างและใช้งาน `ResourceHandler` แบบกำหนดเองที่รับคำขอรูปภาพแต่ละรายการ.  
* โหลดสตริง HTML ที่อ้างอิงไฟล์ภายนอก.  
* ตั้งค่า `SaveOptions` ให้ใช้ตัวจัดการ.  
* **สร้าง ZIP จาก HTML** เพื่อให้ผลลัพธ์มีทั้ง markup และทรัพยากรของมัน.

ไม่จำเป็นต้องใช้เครื่องมือของบุคคลที่สาม—เพียงแค่ Aspose.HTML และบรรทัดโค้ด C# ไม่กี่บรรทัด

## ข้อกำหนดเบื้องต้น

* .NET 6.0 หรือใหม่กว่า (โค้ดนี้ยังทำงานบน .NET Framework 4.7+).  
* แพคเกจ NuGet ของ Aspose.HTML สำหรับ .NET (`Aspose.Html`).  
* ความคุ้นเคยพื้นฐานกับ C# และ streams.

## ขั้นตอนที่ 1: สร้างตัวจัดการทรัพยากรแบบกำหนดเอง

สร้างคลาสที่สืบทอดจาก `ResourceHandler` และทำการ override เมธอด `HandleResource` เมธอดนี้จะรับอ็อบเจ็กต์ `Resource` ที่อธิบายทรัพยากรที่ร้องขอ (เช่น ไฟล์รูปภาพ) ให้คืนค่า `Stream` ที่สามารถเขียนได้ ซึ่ง Aspose.HTML จะเขียนเนื้อหาเข้าไป

```csharp
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

/// <summary>
/// Captures external resources (images, CSS, fonts) during the save process.
/// </summary>
class MyResourceHandler : ResourceHandler
{
    public override Stream HandleResource(Resource resource)
    {
        // For small assets a MemoryStream is sufficient.
        // For large files you could return a FileStream instead.
        return new MemoryStream();
    }
}
```

**ทำไมเรื่องนี้สำคัญ:** หากไม่มีตัวจัดการ Aspose.HTML จะละเลยการอ้างอิงภายนอกเมื่อบันทึกเป็น ZIP ทำให้รูปภาพเสียหาย ตัวจัดการจะรับประกันว่าทุกไฟล์ที่เชื่อมโยงจะถูกเก็บไว้พร้อมกับ HTML

## ขั้นตอนที่ 2: โหลดเนื้อหา HTML

คุณสามารถโหลด HTML จากสตริง, ไฟล์ หรือ URL ได้ ในตัวอย่างนี้ markup มีแท็ก `<img>` ที่ชี้ไปที่ `logo.png` เมื่อบันทึกเอกสาร Aspose.HTML จะเรียกตัวจัดการเพื่อขอ `logo.png`

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **เคล็ดลับ:** หากรูปภาพอยู่บนดิสก์ ให้วางไว้ในโฟลเดอร์เดียวกับ ZIP ผลลัพธ์หรือปรับแอตทริบิวต์ `src` ให้เป็นเส้นทางสัมพันธ์ที่ตัวจัดการสามารถแก้ไขได้

## ขั้นตอนที่ 3: แนบตัวจัดการกับ `SaveOptions`

`SaveOptions` ให้คุณระบุ `ResourceHandler` เมื่อคุณเรียก `Save` ภายหลัง Aspose.HTML จะเรียกตัวจัดการสำหรับทรัพยากรภายนอกแต่ละรายการ

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## ขั้นตอนที่ 4: บันทึกเอกสารเป็นไฟล์ ZIP

การเรียก `Save` ด้วย `SaveFormat.ZIP` จะสร้างไฟล์เก็บข้อมูลเดียวที่มีไฟล์ HTML และทุกทรัพยากรที่จับได้ ผลลัพธ์สามารถเปิดในเบราว์เซอร์ใดก็ได้โดยไม่มีรูปภาพหาย

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**ผลลัพธ์ที่คาดหวัง:**  

`output.zip` มี:

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

เปิด `output.html` จาก ZIP ในเบราว์เซอร์แล้วคุณจะเห็นรูปภาพแสดงผลอย่างถูกต้อง

## ข้อควรพิจารณาเพิ่มเติมสำหรับทรัพยากรขนาดใหญ่

### ใช้ stream แบบไฟล์แทน `MemoryStream`

`MemoryStream` ทำงานได้ดีกับรูปภาพขนาดเล็ก แต่กับทรัพยากรขนาดใหญ่อาจทำให้หน่วยความจำหมด ให้เปลี่ยนเป็น `FileStream` ที่เขียนโดยตรงไปยังโฟลเดอร์ชั่วคราว:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Build a unique temporary file name that preserves the original extension.
    string tempFile = Path.Combine(
        Path.GetTempPath(),
        Guid.NewGuid().ToString() + Path.GetExtension(resource.Uri));

    return new FileStream(tempFile, FileMode.Create, FileAccess.Write);
}
```

Aspose.HTML จะรวมไฟล์ชั่วคราวใน ZIP โดยอัตโนมัติและลบไฟล์เหล่านั้นหลังจากการบันทึกเสร็จสิ้น

### รักษาโครงสร้างโฟลเดอร์

หากคุณต้องการให้ทรัพยากรอยู่ในโฟลเดอร์ย่อย (เช่น `images/logo.png`) ให้ตั้งค่า property `RelativePath` ของอ็อบเจ็กต์ `Resource` ก่อนคืนค่า stream:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### การจัดการ CSS และฟอนต์

ตัวจัดการเดียวกันจะจับไฟล์ CSS และไฟล์ฟอนต์ที่ HTML อ้างอิง ไม่ต้องเขียนโค้ดเพิ่มเติม; เพียงแค่ตรวจสอบให้ markup ชี้ไปยังทรัพยากรเหล่านั้นอย่างถูกต้อง

## ตัวอย่างทำงานเต็มรูปแบบ

ด้านล่างเป็นโปรแกรมที่สมบูรณ์พร้อมรัน แค่เปลี่ยนค่า `outputDir` ให้เป็นโฟลเดอร์ที่มีอยู่บนเครื่องของคุณ

```csharp
using System;
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

class MyResourceHandler : ResourceHandler
{
    public override Stream HandleResource(Resource resource)
    {
        // Use a memory stream for demonstration purposes.
        return new MemoryStream();
    }
}

class Program
{
    static void Main()
    {
        // 1️⃣ Load HTML that references an external image.
        string html = @"<html>
<head><title>Demo</title></head>
<body>
    <h2>Hello, Aspose.HTML!</h2>
    <img src='logo.png' alt='Logo'>
</body>
</html>";

        HTMLDocument doc = new HTMLDocument(html);

        // 2️⃣ Configure save options with the custom handler.
        SaveOptions opts = new SaveOptions();
        opts.ResourceHandler = new MyResourceHandler();

        // 3️⃣ Define the output ZIP path.
        string outputDir = @"C:\Temp\AsposeDemo";
        Directory.CreateDirectory(outputDir);
        string zipPath = Path.Combine(outputDir, "output.zip");

        // 4️⃣ Save as ZIP – this bundles the HTML and the captured image.
        doc.Save(zipPath, SaveFormat.ZIP, opts);

        Console.WriteLine($"ZIP archive created at: {zipPath}");
    }
}
```

เมื่อรันโปรแกรมจะสร้าง `output.zip` ใน `C:\Temp\AsposeDemo` ให้แตกไฟล์เก็บข้อมูลแล้วเปิด `output.html`; รูปภาพจะแสดงผลเหมือนกับ markup ดั้งเดิม

## คำถามทั่วไปและกรณีขอบ

| คำถาม | คำตอบ |
|----------|--------|
| **ถ้าไฟล์รูปภาพไม่มีบนดิสก์จะทำอย่างไร?** | ตัวจัดการจะได้รับคำขอสำหรับ `logo.png`. หากไม่สามารถเปิดไฟล์ได้ Aspose.HTML จะเขียน stream ว่างเปล่า ทำให้เกิดการอ้างอิงรูปภาพที่เสียหาย เพิ่มการจัดการข้อผิดพลาดภายใน `HandleResource` เพื่อบันทึกไฟล์ที่หายหรือจัดเตรียมรูปภาพแทน |
| **ฉันสามารถควบคุมระดับการบีบอัดของ ZIP ได้หรือไม่?** | `SaveFormat.ZIP` ใช้การบีบอัด ZIP มาตรฐานอยู่แล้ว Aspose.HTML ไม่ได้เปิดเผยการตั้งค่าระดับการบีบอัด; หากต้องการข้อกำหนดพิเศษคุณต้องทำการประมวลผลต่อหลังจากสร้างไฟล์ด้วยไลบรารี ZIP แบบกำหนดเอง |
| **สามารถบันทึกโดยตรงไปยัง stream แทนไฟล์ได้หรือไม่?** | ได้. สร้าง `MemoryStream zipStream = new MemoryStream();` แล้วเรียก `doc.Save(zipStream, SaveFormat.ZIP, opts);`. จากนั้นเขียน `zipStream` ไปยังฐานข้อมูล, การตอบสนอง HTTP, หรือที่เก็บข้อมูลบนคลาวด์ |
| **วิธีนี้จะทำงานบน .NET Core / .NET 5+ หรือไม่?** | แน่นอน. Aspose.HTML ตั้งเป้าหมายที่ .NET Standard 2.0 ดังนั้นโค้ดเดียวกันทำงานบน .NET Core, .NET 5, .NET 6 และเวอร์ชันต่อ ๆ ไป |

## สรุป

ตอนนี้คุณรู้วิธี **บันทึก HTML พร้อมรูปภาพโดยใช้ตัวจัดการทรัพยากรแบบกำหนดเอง** และคุณสมบัติ **สร้าง ZIP จาก HTML** ของ Aspose.HTML แล้ว โซลูชันนี้จับทุกทรัพยากรภายนอก, รักษาโครงสร้างโฟลเดอร์, และทำงานบน .NET runtime ที่สนับสนุนทั้งหมด

จากนี้คุณสามารถ:

* **รวมทรัพยากร HTML** สำหรับเทมเพลตอีเมล, เอกสารออฟไลน์, หรือเครื่องมือสร้างเว็บไซต์แบบสเตติก.  
* ขยายตัวจัดการเพื่อเขียนทรัพยากรไปยังที่เก็บบนคลาวด์ (Azure Blob, AWS S

## สิ่งที่คุณควรเรียนต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการทำงานแบบอื่นในโปรเจกต์ของคุณ

- [บันทึก html เป็น zip ด้วยตัวจัดการทรัพยากรแบบกำหนดเอง – คู่มือขั้นตอนต่อขั้นตอน](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [ตัวจัดการทรัพยากรแบบกำหนดเองใน Aspose HTML – คู่มือบันทึกเป็น Stream](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [สร้างเอกสาร HTML C# – คู่มือฉบับสมบูรณ์พร้อมตัวจัดการทรัพยากรแบบกำหนดเอง](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)