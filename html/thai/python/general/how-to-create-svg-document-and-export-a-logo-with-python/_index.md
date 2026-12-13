---
category: general
date: 2026-11-30
description: เรียนรู้วิธีสร้างเอกสาร SVG, ตั้งค่าสีเติมของ SVG, และบันทึกไฟล์ SVG
  ด้วย Python เพื่อส่งออกโลโก้เป็น SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: th
lastmod: 2026-11-30
og_description: สร้างเอกสาร SVG ด้วย Python ตั้งค่าสีเติมของ SVG แล้วบันทึกไฟล์ SVG
  เพื่อส่งออกโลโก้เป็น SVG ในไม่กี่ขั้นตอนง่าย ๆ.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: สร้างเอกสาร SVG ด้วย Python – คู่มือแบบทีละขั้นตอน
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
title: วิธีสร้างเอกสาร SVG และส่งออกโลโก้ด้วย Python
url: /th/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีสร้างเอกสาร SVG และส่งออกโลโก้ด้วย Python

หากคุณต้องการ **สร้างเอกสาร SVG** ด้วยโปรแกรม คำแนะนำนี้จะแสดงให้คุณเห็นขั้นตอนอย่างละเอียด คุณจะได้เรียนรู้วิธีตั้งค่า fill color SVG, เพิ่มรูปทรงพื้นฐาน, และ **บันทึกไฟล์ SVG** เพื่อที่คุณจะ **ส่งออกโลโก้เป็น SVG** สำหรับการใช้งานบนเว็บหรือการพิมพ์

การสร้างกราฟิกเวกเตอร์แบบอัตโนมัติช่วยลดความจำเป็นในการใช้เครื่องมือออกแบบด้วยมือ เมื่อจบบทเรียนนี้คุณจะมีฟังก์ชัน Python ที่สามารถสร้างโลโก้ SVG ที่สะอาดและขนาดใดก็ได้ตามที่คุณต้องการ

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำตามขั้นตอน ให้ตรวจสอบว่าคุณมี:

* Python 3.8+ ติดตั้งอยู่  
* ไลบรารี `svgwrite` (`pip install svgwrite`) – ไลบรารีสร้าง SVG ที่มีน้ำหนักเบา  
* ความคุ้นเคยพื้นฐานกับฟังก์ชัน Python และเส้นทางไฟล์  

ไม่ต้องการการพึ่งพาระบบเพิ่มเติมใด ๆ

## ขั้นตอนที่ 1: สร้างเอกสาร SVG ด้วย svgwrite

ขั้นตอนแรกคือการสร้างอ็อบเจ็กต์ `svgwrite.Drawing` อ็อบเจ็กต์นี้เป็นตัวแทนของไฟล์ SVG ทั้งหมดและให้เมธอดสำหรับเพิ่มรูปทรง, ข้อความ, และองค์ประกอบเวกเตอร์อื่น ๆ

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

*ทำไมจึงสำคัญ*: การเริ่มต้นเอกสารทำให้บริบทการวาดแยกออกจากกัน ช่วยให้คุณใช้ฟังก์ชันเดียวกันสำหรับโลโก้หรือไอคอนหลาย ๆ ตัวโดยไม่ต้องเขียนโค้ดซ้ำ

## ขั้นตอนที่ 2: ตั้งค่า fill color SVG และเพิ่มรูปทรง

โลโก้มักประกอบด้วยรูปทรงเรขาคณิตง่าย ๆ ด้านล่างเราจะวาดวงกลมสีน้ำเงินและสี่เหลี่ยมสีขาว เพื่อสาธิต **set fill color SVG** สำหรับแต่ละองค์ประกอบ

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

*ทำไมจึงสำคัญ*: การกำหนดสี fill อย่างชัดเจนทำให้การแสดงผลสอดคล้องกันในทุกเบราว์เซอร์และโปรแกรมแก้ไขเวกเตอร์ เมธอด `fill` ยอมรับสตริงสี CSS ใด ๆ ทำให้คุณแมตช์พาเลตสีของแบรนด์ได้อย่างแม่นยำ

## ขั้นตอนที่ 3: บันทึกไฟล์ SVG ลงดิสก์

หลังจากสร้างกราฟิกเสร็จแล้ว คุณต้อง **บันทึกไฟล์ SVG** เพื่อให้เบราว์เซอร์, เครื่องมือออกแบบ, หรือ pipeline CI สามารถนำไปใช้ได้

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

เมธอด `svgwrite.Drawing.save()` จะเขียนไฟล์ `.svg` ที่เข้ารหัสเป็น UTF‑8 เนื่องจากชื่อไฟล์ถูกกำหนดตอนสร้างเอกสาร ตำแหน่งผลลัพธ์จึงคงที่

## ตัวอย่างเต็ม: ส่งออกโลโก้เป็น SVG

การรวมส่วนต่าง ๆ เข้าด้วยกันทำให้คุณได้ฟังก์ชันที่เรียกใช้ได้เพียงบรรทัดเดียวเพื่อ **export logo as SVG**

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

### ผลลัพธ์ที่คาดหวัง

การรันสคริปต์จะสร้างไฟล์ `generated_svgs/logo.svg` ที่มีเนื้อหาใกล้เคียงกับ:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

เปิดไฟล์ในเบราว์เซอร์จะแสดงวงกลมสีน้ำเงินพร้อมสี่เหลี่ยมสีขาวซ้อนอยู่ — โลโก้ที่เราสคริปต์ไว้ตรงตามที่คาด

![Diagram showing a created SVG document with a logo](logo-preview.svg){alt="แผนภาพแสดงเอกสาร SVG ที่สร้างขึ้นพร้อมโลโก้"}

## ความแตกต่างทั่วไปและกรณีขอบ

| สถานการณ์ | วิธีปรับโค้ด |
|-----------|-----------------------|
| **ขนาดแคนวาสต่างกัน** | ส่งค่า `size` แบบกำหนดเองให้กับ `create_svg_document` เช่น `(400, 400)` |
| **หลายสี** | เรียก `element.fill(color='…')` สำหรับแต่ละรูปทรง; สามารถใช้ gradient ผ่าน `svgwrite.gradients` |
| **พื้นหลังโปร่งใส** | ไม่ใส่ `fill` บนองค์ประกอบ `<svg>` ราก; ค่าเริ่มต้นคือโปร่งใส |
| **ฝังข้อความ** | ใช้ `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')` |
| **การสร้างเป็นชุด** | วนลูปผ่านรายการชื่อไฟล์และเรียก `export_logo_as_svg` สำหรับแต่ละไฟล์ โดยใช้ตรรกะการวาดเดียวกัน |

**เคล็ดลับ:** เมื่อสร้าง SVG จำนวนมากใน pipeline CI ให้ตั้งค่า `profile='tiny'` เพื่อให้ขนาดไฟล์อยู่ต่ำกว่า 5 KB ซึ่งช่วยเร่งการประมวลผลต่อไป

## สรุป

คุณได้เรียนรู้วิธี **create SVG document**, **set fill color SVG**, และ **save SVG file** เพื่อ **export logo as SVG** ด้วยไลบรารี `svgwrite` ของ Python โซลูชันทั้งหมดถูกบรรจุในฟังก์ชันที่นำกลับมาใช้ใหม่ได้ง่าย ทำให้คุณสามารถผสานเข้ากับเว็บเซอร์วิส, สคริปต์ build อัตโนมัติ, หรือยูทิลิตี้บนเดสก์ท็อปได้อย่างสะดวก

ต่อไปคุณอาจสนใจ:

* เพิ่ม **วิธีสร้างแอนิเมชัน SVG** ด้วยแท็ก `<animate>`  
* แปลง SVG เป็น PNG แบบเรียลไทม์ด้วย `cairosvg`  
* ฝัง SVG ที่สร้างขึ้นโดยตรงในเทมเพลต HTML เพื่อการแบรนด์แบบไดนามิก  

อย่ากลัวที่จะทดลองรูปทรง, สี, และขนาดต่าง ๆ — กราฟิกเวกเตอร์ให้ความยืดหยุ่นไม่จำกัดโดยไม่สูญเสียคุณภาพ ขอให้สนุกกับการเขียนโค้ด!

## คุณควรเรียนรู้อะไรต่อไป?

บทแนะนำต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคในคู่มือนี้ แต่ละแหล่งข้อมูลมีโค้ดตัวอย่างทำงานเต็มรูปแบบพร้อมคำอธิบายขั้นตอนเพื่อช่วยคุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบต่าง ๆ ในโปรเจกต์ของคุณ

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}