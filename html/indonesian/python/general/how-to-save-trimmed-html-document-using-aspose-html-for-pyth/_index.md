---
category: general
date: 2026-12-30
description: Pelajari cara menyimpan dokumen HTML yang dipangkas dengan Aspose.HTML
  untuk Python. Atur kedalaman penanganan sumber daya dan hasilkan output bersih dalam
  hitungan menit.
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
language: id
lastmod: 2026-12-30
og_description: Simpan dokumen HTML yang dipangkas dengan Aspose.HTML untuk Python.
  Ikuti panduan ini untuk mengonfigurasi kedalaman penanganan sumber daya dan menghasilkan
  output HTML yang bersih.
og_image_alt: Screenshot of Python code using Aspose.HTML to save a trimmed HTML document
og_title: Simpan dokumen HTML yang dipangkas dengan Aspose.HTML untuk Python – panduan
  langkah demi langkah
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
title: Cara menyimpan dokumen HTML yang dipangkas menggunakan Aspose.HTML untuk Python
url: /id/python/general/how-to-save-trimmed-html-document-using-aspose-html-for-pyth/
---

# How to save trimmed HTML document using Aspose.HTML for Python

Jika Anda perlu **menyimpan dokumen HTML yang dipangkas** setelah menghapus sumber daya yang tidak diperlukan, panduan ini menunjukkan langkah‑langkah tepatnya. Anda akan melihat cara memuat file HTML, mengonfigurasi kedalaman penanganan sumber daya, dan menulis file output yang bersih dengan Aspose.HTML for Python.

Memangkas HTML mengurangi ukuran halaman, meningkatkan waktu muat, dan menghilangkan tautan yang rusak. Tutorial ini mencakup alur kerja lengkap, mulai dari prasyarat hingga verifikasi, serta menjawab skenario “bagaimana jika” umum seperti menangani pohon sumber daya yang dalam atau mempertahankan aset tertentu.

## Prerequisites

Sebelum Anda memulai, pastikan Anda memiliki:

- Python 3.8 atau yang lebih baru terpasang.
- Lisensi aktif Aspose.HTML for Python (atau kunci evaluasi sementara).
- Paket `aspose-html` terinstal melalui `pip install aspose-html`.
- File HTML sumber (`input.html`) ditempatkan di direktori yang diketahui.

Item‑item ini memastikan kode dapat berjalan tanpa konfigurasi tambahan.

## Step 1: Load the HTML document with the HTMLDocument class

Kelas `HTMLDocument` mewakili file sumber dalam memori. Memuat file adalah persyaratan pertama untuk pemrosesan selanjutnya.

```python
from aspose.html import HTMLDocument

# Load the source HTML document
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html")
```

*Why this matters*: Instantiating `HTMLDocument` parses the markup, builds a DOM tree, and prepares the document for manipulation. Without loading the document, subsequent save options have no context.

## Step 2: Create HtmlSaveOptions and set resource handling depth

`HtmlSaveOptions` memungkinkan Anda mengontrol bagaimana sumber daya (gambar, CSS, skrip) diperlakukan selama operasi penyimpanan. Menyesuaikan `resource_handling_options.max_handling_depth` menentukan berapa banyak tingkat sumber daya yang ditautkan akan diikuti oleh perpustakaan.

```python
from aspose.html import HtmlSaveOptions, ResourceHandlingOptions

# Create save options and configure resource handling depth
save_options = HtmlSaveOptions()
save_options.resource_handling_options = ResourceHandlingOptions()
save_options.resource_handling_options.max_handling_depth = 4
```

*Why this matters*: A depth of `4` tells Aspose.HTML to follow up to four layers of linked resources (e.g., a CSS file that imports another CSS file). Setting the depth prevents infinite recursion and trims the output to the most relevant assets.

### Understanding “resource handling depth”

- **Depth 0** – No external resources are saved; only the original HTML remains.
- **Depth 1** – Directly linked resources (images, CSS, JS) are saved.
- **Depth 2‑4** – Nested resources (e.g., CSS importing other CSS) are also saved.
- **Depth > 4** – Rarely needed; may increase processing time.

Pilih kedalaman yang sesuai dengan kebutuhan proyek Anda. Untuk kebanyakan tugas pemangkasan halaman web, kedalaman 3‑4 memberikan keseimbangan antara kelengkapan dan kinerja.

## Step 3: Save the trimmed HTML document

Dengan opsi yang telah dikonfigurasi, panggil metode `save` untuk menulis file yang telah dibersihkan. Operasi ini menghormati pengaturan kedalaman dan menghapus semua sumber daya di luar batas yang ditentukan.

```python
# Save the trimmed document using the configured options
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

*Why this matters*: The `save` method writes a new HTML file that contains only the resources up to the specified depth. The result is a **save trimmed html document** that loads faster and is easier to archive.

## Step 4: Verify the output (optional but recommended)

Setelah menyimpan, buka `output.html` di peramban atau parsing dengan alat seperti BeautifulSoup untuk memastikan sumber daya yang tidak diinginkan telah hilang.

```python
from bs4 import BeautifulSoup

with open("YOUR_DIRECTORY/output.html", "r", encoding="utf-8") as f:
    soup = BeautifulSoup(f, "html.parser")

# Count <img> tags to verify image trimming
img_count = len(soup.find_all("img"))
print(f"Number of images in trimmed document: {img_count}")
```

Jumlah yang dicetak seharusnya hanya mencerminkan gambar yang berada dalam kedalaman penanganan. Jika angkanya lebih tinggi dari yang diharapkan, tinjau kembali nilai `max_handling_depth`.

## Handling common edge cases

### 1. Missing resources

Jika sebuah sumber daya yang ditautkan tidak ada di disk atau tidak dapat diunduh, Aspose.HTML akan melewatinya secara diam‑diam. Untuk mendeteksi aset yang hilang, aktifkan logging:

```python
save_options.logging = True  # Enable detailed logs
```

Periksa output konsol untuk peringatan tentang file yang tidak tersedia.

### 2. Large CSS files with many imports

Rantai impor CSS yang dalam dapat melampaui kedalaman default. Tingkatkan `max_handling_depth` dengan hati‑hati, karena nilai yang lebih tinggi dapat meningkatkan konsumsi memori.

### 3. Preserving specific resources

Jika Anda perlu mempertahankan skrip atau stylesheet tertentu terlepas dari kedalaman, tambahkan secara manual setelah penyimpanan:

```python
# Append a custom script tag after trimming
script_tag = html_doc.create_element("script")
script_tag.set_attribute("src", "essential.js")
html_doc.body.append_child(script_tag)
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

### 4. Encoding issues

Aspose.HTML menghormati encoding dokumen asli. Untuk file sumber UTF‑8, tidak diperlukan langkah tambahan. Untuk encoding lain, tentukan charset saat memuat:

```python
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html", encoding="iso-8859-1")
```

## Pro tips for optimal trimming

- **Reuse save options**: Create a single `HtmlSaveOptions` instance if you process many files in a loop; this reduces object‑creation overhead.
- **Batch processing**: Combine loading, configuring, and saving inside a `for` loop to automate trimming of an entire directory.
- **Profile performance**: Use Python’s `time` module to measure how different depth values affect processing time, especially for large sites.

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

## Frequently asked questions

**Q: Does the trimmed document retain inline styles?**  
A: Yes. Inline `style` attributes are part of the HTML markup and are preserved regardless of depth.

**Q: Can I exclude JavaScript while keeping CSS?**  
A: Set `save_options.resource_handling_options.resource_type = ResourceType.CSS` to limit handling to CSS only.

**Q: Will external fonts be downloaded?**  
A: Fonts referenced via `@font-face` are treated as resources. Their inclusion depends on the configured depth and the `resource_type` filter.

## Conclusion

Anda kini tahu cara **menyimpan dokumen HTML yang dipangkas** menggunakan Aspose.HTML for Python, mengonfigurasi `resource handling depth`, dan memverifikasi output yang bersih. Panduan ini mencakup pemuatan kelas HTMLDocument, pengaturan HtmlSaveOptions, penanganan kasus tepi, serta optimalisasi operasi batch.

Selanjutnya, jelajahi topik terkait seperti **convert HTML to PDF with Aspose.HTML**, **embed fonts in trimmed pages**, atau **integrate the trimming process into a CI pipeline**. Bereksperimenlah dengan nilai kedalaman dan filter sumber daya untuk menyesuaikan output dengan tujuan kinerja proyek Anda.

---  
## What Should You Learn Next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to configure HTML resource handling in Python and load an HTML document](/html/english/python/general/how-to-configure-html-resource-handling-in-python-and-load-a/)
- [How to Set max_handling_depth in Aspose.HTML Python – Complete Guide](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [How to limit nested resource depth with Aspose.HTML in Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)