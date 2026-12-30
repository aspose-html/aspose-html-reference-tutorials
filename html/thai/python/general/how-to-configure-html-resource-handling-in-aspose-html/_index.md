---
category: general
date: 2026-12-30
description: เรียนรู้วิธีกำหนดค่าการจัดการทรัพยากร HTML ด้วย Aspose.HTML จำกัดความลึกของทรัพยากรที่ซ้อนกันและบันทึกเอกสารอย่างมีประสิทธิภาพโดยใช้
  HtmlSaveOptions.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- configure HTML resource handling
- resource handling options
- HtmlSaveOptions
- nested resource depth
- HTMLDocument save
language: th
lastmod: 2026-12-30
og_description: กำหนดการจัดการทรัพยากร HTML ใน Aspose.HTML เพื่อจำกัดความลึกของทรัพยากรที่ซ้อนกัน
  ปฏิบัติตามคู่มือฉบับเต็มนี้เพื่อบันทึก HTML อย่างมีประสิทธิภาพ
og_image_alt: Code view illustrating how to configure HTML resource handling with
  Aspose.HTML
og_title: กำหนดค่าการจัดการทรัพยากร HTML – คู่มือขั้นตอนต่อขั้นสำหรับ Aspose.HTML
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
title: วิธีกำหนดค่าการจัดการทรัพยากร HTML ใน Aspose.HTML
url: /th/python/general/how-to-configure-html-resource-handling-in-aspose-html/
---

# วิธีกำหนดค่าการจัดการทรัพยากร HTML ใน Aspose.HTML

หากคุณต้องการ **กำหนดค่าการจัดการทรัพยากร HTML** สำหรับหน้าเว็บขนาดใหญ่ คู่มือนี้จะแสดงขั้นตอนที่แน่นอน โดยการจำกัดความลึกของทรัพยากรที่ซ้อนกัน คุณจะป้องกันการดาวน์โหลดที่ไม่สิ้นสุดและทำให้ไฟล์ผลลัพธ์คาดเดาได้

ในบทแนะนำนี้คุณจะได้เห็นวิธีใช้ **ResourceHandlingOptions**, ผูกเข้ากับ **HtmlSaveOptions**, และสุดท้ายบันทึก `HTMLDocument` ด้วยขีดจำกัดที่กำหนดไว้ ไม่จำเป็นต้องใช้เครื่องมือภายนอก—เพียงแค่ไลบรารี Aspose.HTML สำหรับ .NET

## ข้อกำหนดเบื้องต้น

* ติดตั้ง .NET 6.0 หรือรุ่นใหม่กว่า  
* ใบอนุญาตหรือสำเนาการประเมินฟรีของ **Aspose.HTML for .NET**  
* IDE เช่น Visual Studio 2022 (เครื่องมือแก้ไขใด ๆ ที่รองรับ C# ก็ใช้ได้)  

โค้ดตัวอย่างสมมติว่าคุณได้เพิ่มแพ็กเกจ NuGet `Aspose.Html` ไปยังโปรเจกต์ของคุณแล้ว:

```bash
dotnet add package Aspose.Html
```

## ขั้นตอนที่ 1: สร้างและกำหนดค่า **resource handling options**

สิ่งแรกที่ต้องทำคือสร้างอ็อบเจ็กต์ `ResourceHandlingOptions` แล้วตั้งค่า `MaxHandlingDepth` คุณสมบัตินี้บอกตัวบันทึกว่าจะตามลิงก์ของทรัพยากรระดับใด (รูปภาพ, CSS, สคริปต์ ฯลฯ) ก่อนจะหยุด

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

*ทำไมเรื่องนี้ถึงสำคัญ:* หน้า HTML ขนาดใหญ่มักอ้างอิงหน้าอื่น ซึ่งต่อมาจะอ้างอิงทรัพยากรเพิ่มเติม หากไม่มีการจำกัดความลึก ตัวบันทึกอาจสำรวจเว็บทั้งหมด ทำให้เกิดข้อผิดพลาด out‑of‑memory หรือไฟล์ผลลัพธ์ที่ใหญ่มาก การตั้งค่า `MaxHandlingDepth` ให้เป็นค่าที่สมเหตุสมผล เช่น **5** จะทำให้สมดุลระหว่างความครบถ้วนและประสิทธิภาพ

## ขั้นตอนที่ 2: ผูกตัวเลือกเข้ากับ **HtmlSaveOptions**

ต่อไป สร้างอินสแตนซ์ `HtmlSaveOptions` แล้วกำหนดค่า `ResourceHandlingOptions` ที่คุณตั้งค่าไว้ `HtmlSaveOptions` ควบคุมวิธีการเขียนเอกสารลงดิสก์ รวมถึงว่าจะฝังทรัพยากร, บันทึกเป็นไฟล์ภายนอก, หรือเพิกเฉย

```csharp
// Step 2 – attach the handling options to save options
var saveOptions = new HtmlSaveOptions
{
    ResourceHandlingOptions = handlingOptions,
    // Optional: embed all resources into the HTML file.
    EmbedResources = true
};
```

*ทำไมเรื่องนี้ถึงสำคัญ:* การเชื่อม `ResourceHandlingOptions` กับ `HtmlSaveOptions` ทำให้แน่ใจว่าขีดจำกัดความลึกจะถูกนำไปใช้ในขั้นตอนบันทึก ธง `EmbedResources` เป็นตัวเลือกเสริมแต่มักมีประโยชน์เมื่อคุณต้องการไฟล์ HTML ที่เป็นอิสระเดียว

## ขั้นตอนที่ 3: โหลดเอกสาร HTML ต้นฉบับและบันทึกด้วยตัวเลือกที่กำหนด

ตอนนี้โหลดไฟล์ HTML ต้นฉบับด้วย `HTMLDocument` แล้วเรียก `Save` พร้อมส่งผ่าน `HtmlSaveOptions` ตัวบันทึกจะปฏิบัติตามความลึกสูงสุดที่คุณกำหนดไว้ก่อนหน้า

```csharp
// Step 3 – load and save the document using the configured options
var sourcePath = @"YOUR_DIRECTORY\big.html";
var outputPath = @"YOUR_DIRECTORY\out.html";

var document = new HTMLDocument(sourcePath);
document.Save(outputPath, saveOptions);
```

*ทำไมเรื่องนี้ถึงสำคัญ:* การเรียกเดียวนี้ทำหน้าที่หนักทั้งหมด—การแยกวิเคราะห์ต้นฉบับ, ดาวน์โหลดทรัพยากรที่เชื่อมโยงจนถึงความลึกที่กำหนด, และเขียนไฟล์ HTML สุดท้าย เนื่องจากคุณ **กำหนดการจัดการทรัพยากร HTML** การทำงานจึงเสร็จเร็วและขนาดไฟล์อยู่ในระดับที่ควบคุมได้

### ผลลัพธ์ที่คาดหวัง

หลังจากรันโปรแกรม `out.html` จะประกอบด้วย:

* มาร์คอัปต้นฉบับจาก `big.html`  
* ทรัพยากรทั้งหมดที่อยู่ไม่เกินห้าระดับ (รูปภาพ, CSS, ฟอนต์ ฯลฯ) จะฝังโดยตรงหาก `EmbedResources` เป็น `true`  
* ไม่มีการอ้างอิงถึงทรัพยากรที่เกินระดับที่ห้า ป้องกันการดาวน์โหลดที่ขาดหายหรือไม่มีที่สิ้นสุด  

เปิด `out.html` ในเบราว์เซอร์เพื่อยืนยันว่าหน้าแสดงผลอย่างถูกต้องและไม่มีการเรียกเครือข่ายภายนอกสำหรับทรัพยากรที่ลึกกว่าที่กำหนด

## การปรับใช้ทั่วไปและกรณีขอบ

| สถานการณ์ | วิธีปรับโค้ด |
|-----------|--------------|
| **คุณต้องการละเว้นทรัพยากรภายนอกทั้งหมด** | ตั้งค่า `saveOptions.EmbedResources = false` และอาจตั้งค่า `saveOptions.ResourceSavingMode = ResourceSavingMode.NoResources` เพิ่มเติม |
| **ต้องการความลึกที่แตกต่างสำหรับโครงการเฉพาะ** | เปลี่ยนค่า `handlingOptions.MaxHandlingDepth` ให้เป็นจำนวนที่ต้องการ (เช่น `2` สำหรับการบันทึกแบบตื้น) |
| **บันทึกลงสตรีมหน่วยความจำแทนไฟล์** | แทนที่ `document.Save(outputPath, saveOptions);` ด้วย `using var stream = new MemoryStream(); document.Save(stream, saveOptions);` |
| **รันบน .NET Core โดยไม่มีใบอนุญาต** | ใช้โหมดประเมินฟรี; การใช้ API ยังคงเหมือนเดิม |
| **ประมวลผลไฟล์ HTML จำนวนมากเป็นชุด** | ใส่ตรรกะสามขั้นตอนในลูป `foreach` และใช้วัตถุ `saveOptions` เดียวกันซ้ำเพื่อหลีกเลี่ยงการจัดสรรซ้ำ |

**เคล็ดลับมืออาชีพ:** หากคุณพบว่าภาพหายหลังการบันทึก ให้เพิ่มค่า `MaxHandlingDepth` หรือตรวจสอบ HTML ต้นฉบับสำหรับ `<iframe>` หรือคำสั่ง CSS `@import` ที่ซ้อนลึกเกินขีดจำกัด

## ตัวอย่างเต็มที่สามารถรันได้

ด้านล่างเป็นแอปพลิเคชันคอนโซลเต็มรูปแบบที่แสดงกระบวนการทั้งหมด คัดลอกโค้ดไปยังไฟล์ `.csproj` ใหม่แล้วรัน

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

**สิ่งที่โปรแกรมนี้ทำ:**

1. ตั้งค่าขีดจำกัดความลึกเป็นห้าระดับสำหรับการจัดการทรัพยากร  
2. ฝังทรัพยากรที่อนุญาตทั้งหมดโดยตรงลงใน HTML ผลลัพธ์  
3. โหลด `big.html` จากไดเรกทอรีที่ระบุ  
4. บันทึกไฟล์ที่ประมวลผลเป็น `out.html` โดยคำนึงถึงขีดจำกัดความลึก  

รันโปรแกรมแล้วเปิด `out.html` ในเบราว์เซอร์ใดก็ได้ คุณควรเห็นหน้าที่แสดงผลเหมือนต้นฉบับ แต่ไม่มีการร้องขอเครือข่ายสำหรับทรัพยากรที่ลึกกว่าห้าระดับ

## สรุป

ตอนนี้คุณรู้วิธี **กำหนดค่าการจัดการทรัพยากร HTML** ใน Aspose.HTML, จำกัดความลึกของทรัพยากรที่ซ้อนกัน, และบันทึกเอกสารอย่างมีประสิทธิภาพ โดยการสร้างอ็อบเจ็กต์ `ResourceHandlingOptions`, ผูกเข้ากับ `HtmlSaveOptions`, และใช้ตัวเลือกเหล่านั้นเมื่อเรียก `HTMLDocument.Save` คุณจะได้การควบคุมเต็มรูปแบบว่าทรัพยากรภายนอกจะถูกประมวลผลอย่างไร

ต่อไปคุณอาจสำรวจ:

* **ปรับแต่งโหมดการบันทึกทรัพยากร** (เช่น `ResourceSavingMode.External`)  
* **บีบอัดทรัพยากรที่ฝังไว้** เพื่อลดขนาดไฟล์  
* **ประมวลผลหลายไฟล์ HTML เป็นชุด** ด้วยการทำงานขนานสำหรับการย้ายข้อมูลขนาดใหญ่  

ทดลองใช้ค่าต่าง ๆ ของ `MaxHandlingDepth` และกลยุทธ์การฝังเพื่อค้นหาจุดที่เหมาะสมที่สุดสำหรับประสิทธิภาพและขนาดของโครงการของคุณ ขอให้เขียนโค้ดอย่างสนุกสนาน!

## สิ่งที่คุณควรเรียนต่อไป

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีตัวอย่างโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจแนวทางการนำไปใช้ทางเลือกในโครงการของคุณ

- [ตัวจัดการทรัพยากรแบบกำหนดเองใน Aspose HTML – คู่มือบันทึกเป็นสตรีม](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [วิธีจำกัดความลึกของทรัพยากรที่ซ้อนกันด้วย Aspose.HTML ใน Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)
- [สร้างตัวเลือกการจัดการทรัพยากรและโหลดเอกสาร HTML ใน Python](/html/english/python/general/create-resource-handling-options-and-load-an-html-document-i/)