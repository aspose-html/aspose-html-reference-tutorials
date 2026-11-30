---
category: general
date: 2026-11-30
description: Konversi HTML ke PDF menggunakan Python dengan skrip sederhana. Juga
  pelajari cara menyimpan HTML sebagai PNG dan menghasilkan PDF dari HTML dengan cepat.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: id
lastmod: 2026-11-30
og_description: Konversi HTML ke PDF menggunakan Python dan juga simpan HTML sebagai
  PNG. Ikuti tutorial langkah demi langkah ini untuk menghasilkan PDF dan gambar dari
  HTML dengan cepat.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Konversi HTML ke PDF dan simpan HTML sebagai PNG – Panduan Python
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
title: Mengonversi HTML ke PDF dan menyimpan HTML sebagai PNG di Python – panduan
  lengkap
url: /id/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Mengonversi HTML ke PDF dan menyimpan HTML sebagai PNG di Python – panduan lengkap

Jika Anda perlu **mengonversi HTML ke PDF** secara langsung, tutorial ini menunjukkan skrip Python siap‑jalankan yang melakukan hal tersebut. Selain itu, Anda akan melihat cara **menyimpan HTML sebagai PNG** sehingga dapat menghasilkan gambar dari file sumber yang sama tanpa meninggalkan basis kode Anda.

Anda akan melewati proses instalasi wrapper ringan, konfigurasi mesin di baliknya, dan menulis beberapa baris kode yang menangani output PDF dan PNG. Pada akhir tutorial Anda akan dapat **menghasilkan PDF dari HTML** dan **menghasilkan gambar dari HTML** hanya dengan satu pemanggilan fungsi.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

- Python 3.8 atau lebih baru terpasang
- Familiaritas dasar dengan command line
- File HTML yang ingin Anda konversi (misalnya, `report.html`)

Tidak ada layanan eksternal yang diperlukan; semuanya berjalan secara lokal.

## Langkah 1: Instal pustaka yang diperlukan

Kami akan menggunakan **pdfkit** untuk output PDF dan **imgkit** untuk output PNG. Kedua‑nya adalah wrapper Python tipis di atas binary `wkhtmltopdf`/`wkhtmltoimage`, yang merender HTML menggunakan mesin WebKit.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Mengapa alat ini?**  
> `wkhtmltopdf` dan `wkhtmltoimage` menghasilkan hasil pixel‑perfect karena mereka merender halaman persis seperti browser. Mereka juga mendukung CSS, JavaScript, dan fitur HTML5 modern, menjadikannya andal untuk beban kerja produksi.

## Langkah 2: Verifikasi lokasi binary

Wrapper perlu mengetahui di mana executable `wkhtmltopdf` dan `wkhtmltoimage` berada. Pada kebanyakan sistem installer menempatkannya di `PATH`, tetapi Anda juga dapat menentukan path eksplisit.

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

> **Tip:** Jika binary sudah ada di `PATH` Anda, dapat menghilangkan path eksplisit dan cukup gunakan `pdfkit.configuration()` tanpa argumen.

## Langkah 3: Tulis fungsi konversi yang dapat digunakan kembali

Berikut adalah fungsi ringkas yang menerima path file HTML dan menghasilkan baik PDF maupun PNG. Fungsi ini mendemonstrasikan **save HTML as PDF** dan **save HTML as PNG** dalam satu panggilan.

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

### Penjelasan bagian‑bagian utama

- **Pemeriksaan keberadaan file** – mencegah kegagalan diam ketika path HTML salah.
- **`enable-local-file-access`** – diperlukan ketika HTML Anda merujuk ke CSS atau gambar lokal.
- **Dictionary opsi terpisah** – memberi Anda kontrol detail atas generasi PDF vs. PNG.
- **Penanganan pengecualian** – menampilkan pesan error yang jelas, yang penting untuk debugging dalam pipeline CI.

## Langkah 4: Jalankan skrip konversi

Buat skrip driver kecil (atau jalankan secara interaktif) yang menunjuk ke file HTML Anda dan lokasi output yang diinginkan.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Saat Anda mengeksekusi skrip:

```bash
python convert_html.py
```

Anda akan melihat:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Kedua file akan muncul di direktori yang ditentukan, siap untuk diproses lebih lanjut (misalnya, lampiran email, penyimpanan arsip, atau penyajian web).

## Langkah 5: Verifikasi output (opsional)

Anda dapat dengan cepat mengonfirmasi hasil dengan beberapa pemeriksaan Python:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Ukuran non‑zero menunjukkan konversi berhasil. Buka PDF di viewer apa pun dan PNG di editor gambar untuk memastikan tata letak cocok dengan HTML asli.

## Kasus Khusus & Jebakan Umum

| Situasi                                 | Solusi                                                                                     |
|---------------------------------------- |--------------------------------------------------------------------------------------------|
| HTML menggunakan URL relatif untuk aset | Jalankan skrip dari direktori yang berisi HTML, atau tetapkan `base_url` di opsi.        |
| Halaman besar menyebabkan lonjakan memori | Tambahkan opsi `--javascript-delay` atau `--zoom` untuk mengontrol rendering.            |
| Font tidak tersedia di server           | Instal paket font yang diperlukan atau sematkan web font melalui `<link>` di HTML.       |
| Konversi gagal dengan “exit status 1”   | Pastikan `enable-local-file-access` diatur; juga periksa bahwa binary wkhtml dapat dieksekusi. |

## Pro tip: Konversi batch

Jika Anda perlu **menghasilkan PDF dari HTML** untuk puluhan file, bungkus pemanggilan `convert_html` dalam loop:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Pola ini dapat diskalakan ke ribuan dokumen dengan perubahan kode minimal.

## Kesimpulan

Anda kini memiliki metode lintas‑platform yang dapat diandalkan untuk **mengonversi HTML ke PDF** dan **menyimpan HTML sebagai PNG** menggunakan Python. Fungsi tunggal `convert_html` mendemonstrasikan baik **save HTML as PDF** maupun **save HTML as PNG**, sementara setup di sekitarnya menjelaskan **generate PDF from HTML** dan **generate image from HTML** secara jelas dan dapat direproduksi.

Dari sini Anda dapat menjelajahi topik lanjutan seperti:

- Menambahkan header/footer ke PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Merender halaman dengan chart yang digerakkan JavaScript (`pdf_options["javascript-delay"]`)
- Memparallelkan pekerjaan batch dengan `concurrent.futures`

Silakan bereksperimen dengan opsi berbeda, sematkan CSS khusus, atau integrasikan skrip ke layanan web yang menerima payload HTML


## Apa yang Harus Anda Pelajari Selanjutnya?


Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda.

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}