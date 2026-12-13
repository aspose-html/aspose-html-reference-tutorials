---
category: general
date: 2026-11-30
description: แปลง HTML เป็น PDF ด้วย Python ด้วยสคริปต์ง่าย ๆ นอกจากนี้ยังเรียนรู้วิธีบันทึก
  HTML เป็น PNG และสร้าง PDF จาก HTML อย่างรวดเร็ว.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: th
lastmod: 2026-11-30
og_description: แปลง HTML เป็น PDF ด้วย Python และบันทึก HTML เป็น PNG ตามขั้นตอนในบทเรียนนี้เพื่อสร้าง
  PDF และรูปภาพจาก HTML อย่างรวดเร็ว
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: แปลง HTML เป็น PDF และบันทึก HTML เป็น PNG – คู่มือ Python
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
title: แปลง HTML เป็น PDF และบันทึก HTML เป็น PNG ด้วย Python – คู่มือครบถ้วน
url: /th/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# แปลง HTML เป็น PDF และบันทึก HTML เป็น PNG ใน Python – คู่มือฉบับสมบูรณ์

หากคุณต้องการ **แปลง HTML เป็น PDF** อย่างรวดเร็ว คู่มือนี้จะแสดงสคริปต์ Python ที่พร้อมใช้งานซึ่งทำสิ่งนั้นได้อย่างแม่นยำ นอกจากนี้คุณยังจะได้เรียนรู้วิธี **บันทึก HTML เป็น PNG** เพื่อสร้างภาพจากไฟล์ต้นฉบับเดียวกันโดยไม่ต้องออกจากโค้ดของคุณ

คุณจะได้ทำตามขั้นตอนการติดตั้ง wrapper ขนาดเบา การกำหนดค่าเอนจินพื้นฐาน และการเขียนโค้ดเพียงไม่กี่บรรทัดที่จัดการทั้งการสร้าง PDF และ PNG เมื่อเสร็จแล้วคุณจะสามารถ **สร้าง PDF จาก HTML** และ **สร้างภาพจาก HTML** ได้ด้วยการเรียกฟังก์ชันเดียว

## ข้อกำหนดเบื้องต้น

ก่อนเริ่มทำงาน โปรดตรวจสอบว่าคุณมี:

- Python 3.8 หรือใหม่กว่า
- ความคุ้นเคยพื้นฐานกับ command line
- ไฟล์ HTML ที่ต้องการแปลง (เช่น `report.html`)

ไม่ต้องใช้บริการภายนอก; ทุกอย่างทำงานบนเครื่องของคุณ

## ขั้นตอนที่ 1: ติดตั้งไลบรารีที่จำเป็น

เราจะใช้ **pdfkit** สำหรับการสร้าง PDF และ **imgkit** สำหรับการสร้าง PNG ทั้งสองเป็น wrapper Python ที่เบา ๆ รอบไบนารี `wkhtmltopdf`/`wkhtmltoimage` ซึ่งเรนเดอร์ HTML ด้วยเอนจิน WebKit

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **ทำไมต้องใช้เครื่องมือเหล่านี้?**  
> `wkhtmltopdf` และ `wkhtmltoimage` ให้ผลลัพธ์ที่พิกเซล‑เพอร์เฟคท์ เพราะพวกมันเรนเดอร์หน้าเว็บเหมือนกับเบราว์เซอร์จริง ๆ อีกทั้งยังรองรับ CSS, JavaScript และฟีเจอร์ HTML5 สมัยใหม่ ทำให้เชื่อถือได้สำหรับงานผลิตจริง

## ขั้นตอนที่ 2: ตรวจสอบตำแหน่งของไบนารี

Wrapper จำเป็นต้องรู้ว่าไฟล์ executable ของ `wkhtmltopdf` และ `wkhtmltoimage` อยู่ที่ไหน บนระบบส่วนใหญ่ตัวติดตั้งจะวางไว้ใน `PATH` แต่คุณก็สามารถระบุตำแหน่งโดยตรงได้เช่นกัน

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

> **เคล็ดลับ:** หากไบนารีอยู่ใน `PATH` ของคุณแล้ว คุณสามารถละเว้นการระบุตำแหน่งโดยใช้ `pdfkit.configuration()` โดยไม่ต้องใส่อาร์กิวเมนต์ใด ๆ

## ขั้นตอนที่ 3: เขียนฟังก์ชันแปลงที่ใช้ซ้ำได้

ด้านล่างเป็นฟังก์ชันสั้น ๆ ที่รับพาธของไฟล์ HTML แล้วสร้างทั้ง PDF และ PNG พร้อมกัน มันแสดง **บันทึก HTML เป็น PDF** และ **บันทึก HTML เป็น PNG** ด้วยการเรียกเดียว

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

### คำอธิบายส่วนสำคัญ

- **การตรวจสอบไฟล์มีอยู่** – ป้องกันการล้มเหลวแบบเงียบเมื่อพาธ HTML ผิด
- **`enable-local-file-access`** – จำเป็นเมื่อ HTML ของคุณอ้างอิง CSS หรือรูปภาพในเครื่อง
- **พจนานุกรมตัวเลือกแยกกัน** – ให้คุณควบคุมการสร้าง PDF กับ PNG อย่างละเอียด
- **การจัดการข้อยกเว้น** – แสดงข้อความข้อผิดพลาดที่ชัดเจน ซึ่งสำคัญสำหรับการดีบักใน pipeline ของ CI

## ขั้นตอนที่ 4: รันสคริปต์แปลง

สร้างสคริปต์ driver เล็ก ๆ (หรือรันแบบ interactive) ที่ชี้ไปยังไฟล์ HTML ของคุณและตำแหน่งไฟล์ผลลัพธ์ที่ต้องการ

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

เมื่อคุณเรียกใช้สคริปต์:

```bash
python convert_html.py
```

คุณควรเห็น:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

ไฟล์ทั้งสองจะปรากฏในไดเรกทอรีที่ระบุ พร้อมสำหรับการประมวลผลต่อ (เช่น แนบอีเมล, เก็บถาวร, หรือให้บริการบนเว็บ)

## ขั้นตอนที่ 5: ตรวจสอบผลลัพธ์ (ไม่บังคับ)

คุณสามารถตรวจสอบผลลัพธ์อย่างรวดเร็วด้วยการตรวจสอบขนาดไฟล์ใน Python:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

ขนาดไม่เป็นศูนย์แสดงว่าการแปลงสำเร็จ เปิด PDF ด้วยโปรแกรมอ่านใดก็ได้และเปิด PNG ด้วยโปรแกรมแก้ไขรูปภาพเพื่อยืนยันว่าเลย์เอาต์ตรงกับ HTML ต้นฉบับ

## กรณีขอบและข้อผิดพลาดทั่วไป

| สถานการณ์                                 | วิธีแก้                                                                                     |
|-------------------------------------------|--------------------------------------------------------------------------------------------|
| HTML ใช้ URL แบบ relative สำหรับ assets   | รันสคริปต์จากไดเรกทอรีที่มีไฟล์ HTML หรือกำหนด `base_url` ใน options                     |
| หน้าใหญ่ทำให้ใช้หน่วยความจำสูง          | เพิ่มตัวเลือก `--javascript-delay` หรือ `--zoom` เพื่อควบคุมการเรนเดอร์                    |
| ฟอนต์หายบนเซิร์ฟเวอร์                    | ติดตั้งแพคเกจฟอนต์ที่ต้องการหรือฝังเว็บฟอนต์ผ่าน `<link>` ใน HTML                        |
| การแปลงล้มเหลวด้วยข้อความ “exit status 1” | ตรวจสอบให้แน่ใจว่าเปิด `enable-local-file-access`; ตรวจสอบว่าไบนารี wkhtml มีสิทธิ์ทำงาน |

## เคล็ดลับขั้นสูง: แปลงเป็นชุด

หากต้องการ **สร้าง PDF จาก HTML** ให้หลายไฟล์ ให้ใส่การเรียก `convert_html` ไว้ในลูป:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

รูปแบบนี้สามารถขยายเป็นพันเอกสารได้โดยเปลี่ยนโค้ดเพียงเล็กน้อย

## สรุป

ตอนนี้คุณมีวิธีที่เชื่อถือได้และทำงานข้ามแพลตฟอร์มเพื่อ **แปลง HTML เป็น PDF** และ **บันทึก HTML เป็น PNG** ด้วย Python ฟังก์ชัน `convert_html` เดียวแสดงทั้ง **บันทึก HTML เป็น PDF** และ **บันทึก HTML เป็น PNG** ส่วนการตั้งค่าที่อธิบายไว้ข้างต้นช่วยให้คุณเข้าใจการ **สร้าง PDF จาก HTML** และ **สร้างภาพจาก HTML** อย่างชัดเจนและทำซ้ำได้

จากจุดนี้คุณสามารถสำรวจหัวข้อขั้นสูงต่อไปได้ เช่น:

- เพิ่มหัว/ท้ายกระดาษใน PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- เรนเดอร์หน้าเว็บที่มีกราฟจาก JavaScript (`pdf_options["javascript-delay"]`)
- ทำงานแบบขนานสำหรับงานชุดด้วย `concurrent.futures`

ลองปรับแต่งตัวเลือกต่าง ๆ ฝัง CSS ของคุณเอง หรือรวมสคริปต์นี้เข้าไปในเว็บเซอร์วิสที่รับ payload HTML

## คุณควรเรียนรู้อะไรต่อไป?

บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งรวมโค้ดทำงานเต็มรูปแบบพร้อมคำอธิบายทีละขั้นตอนเพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานทางเลือกในโปรเจกต์ของคุณ

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}