---
category: general
date: 2026-12-19
description: Pelajari cara membatasi kedalaman saat mengonversi HTML menggunakan Aspose.HTML
  di Python. Panduan ini menunjukkan cara mengonfigurasi ResourceHandlingOptions untuk
  konversi yang aman.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to limit depth
- resource handling options
- Aspose.HTML Python
- max handling depth
- save options configuration
language: id
lastmod: 2026-12-19
og_description: Cara membatasi kedalaman saat mengonversi HTML dengan Aspose.HTML
  di Python. Konfigurasikan ResourceHandlingOptions untuk mengontrol pemrosesan sumber
  daya bersarang.
og_image_alt: Screenshot showing Python code that limits depth for resource handling
og_title: Cara membatasi kedalaman penanganan sumber daya dengan Aspose.HTML di Python
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to limit depth when converting HTML using Aspose.HTML in
    Python. This guide shows configuring ResourceHandlingOptions for safe conversions.
  headline: How to limit depth for resource handling with Aspose.HTML in Python
  type: TechArticle
- description: Learn how to limit depth when converting HTML using Aspose.HTML in
    Python. This guide shows configuring ResourceHandlingOptions for safe conversions.
  name: How to limit depth for resource handling with Aspose.HTML in Python
  steps:
  - name: Import the required classes
    text: '```python from aspose.html import HTMLDocument from aspose.html import
      PdfSaveOptions from aspose.html import ResourceHandlingOptions ```'
  - name: Create and configure ResourceHandlingOptions
    text: '```python # Create an instance of the options resource_opts = ResourceHandlingOptions()'
  - name: Attach the options to your save options
    text: '```python # Set up PDF save options save_opts = PdfSaveOptions()'
  - name: Load the HTML document and perform the conversion
    text: '```python def convert_html_to_pdf(input_path: str, output_path: str, max_depth:
      int = 5) -> None: """ Convert an HTML file to PDF while limiting resource handling
      depth. """ # Load the HTML file doc = HTMLDocument(input_path)'
  - name: Verify the result
    text: 'Open the generated PDF and confirm that:'
  - name: Edge cases and best‑practice tips
    text: '| Situation | Recommended setting | |-----------|----------------------|
      | Document contains no external resources | Set `max_handling_depth` to `0`
      to skip resource handling entirely. | | Depth value is negative | Aspose.HTML
      raises `ArgumentException`. Validate user input before passing it to the '
  type: HowTo
tags:
- Aspose.HTML
- Python
- HTML conversion
- Resource handling
title: Cara membatasi kedalaman penanganan sumber daya dengan Aspose.HTML di Python
url: /id/python/general/how-to-limit-depth-for-resource-handling-with-aspose-html-in/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membatasi kedalaman untuk penanganan sumber daya dengan Aspose.HTML di Python

Jika Anda perlu **membatasi kedalaman** saat mengonversi dokumen HTML, panduan ini memberi Anda solusi siap‑jalankan. Dengan mengonfigurasi `ResourceHandlingOptions` Anda mengontrol berapa banyak sumber daya bersarang yang diproses Aspose.HTML, yang mencegah rekursi tak terkendali dan mengurangi tekanan memori.

Contoh di bawah mencakup konversi end‑to‑end lengkap dari HTML ke PDF, mendemonstrasikan kelas **resource handling options**, dan menjelaskan mengapa pengaturan **max handling depth** penting untuk proyek dunia nyata.

## Apa yang Anda butuhkan

- Python 3.8 atau lebih baru  
- Aspose.HTML untuk Python via `pip install aspose-html`  
- File HTML yang merujuk ke sumber daya eksternal (gambar, CSS, iframe, dll.)  

Tidak ada pustaka tambahan yang diperlukan.

## Cara membatasi kedalaman saat mengonversi HTML dengan Aspose.HTML

Langkah‑langkah berikut memandu Anda melalui proses lengkap. Setiap langkah mencakup cuplikan kode, penjelasan singkat, dan tip yang membantu Anda menghindari jebakan umum.

### Langkah 1: Impor kelas yang diperlukan

```python
from aspose.html import HTMLDocument
from aspose.html import PdfSaveOptions
from aspose.html import ResourceHandlingOptions
```

`HTMLDocument` memuat file sumber, `PdfSaveOptions` memberi tahu Aspose.HTML untuk menghasilkan PDF, dan `ResourceHandlingOptions` adalah tempat Anda mengatur batas kedalaman.

### Langkah 2: Buat dan konfigurasikan ResourceHandlingOptions

```python
# Create an instance of the options
resource_opts = ResourceHandlingOptions()

# Limit the depth of nested resource handling (e.g., stop after 5 levels)
resource_opts.max_handling_depth = 5
```

`max_handling_depth` menentukan berapa banyak tingkat sumber daya bersarang yang diikuti Aspose.HTML. Kedalaman 5 bekerja untuk kebanyakan halaman web; tingkatkan hanya jika Anda tahu dokumen berisi penumpukan yang lebih dalam.

**Mengapa ini penting** – Tanpa batas, sebuah halaman yang menyematkan iframe yang memuat halaman lain yang berisi iframe lain dapat menyebabkan loop tak terbatas, menghabiskan memori, dan membuat konversi gagal.

### Langkah 3: Lampirkan opsi ke opsi penyimpanan Anda

```python
# Set up PDF save options
save_opts = PdfSaveOptions()

# Pass the configured options to the save options you use for conversion
save_opts.resource_handling_options = resource_opts
```

**Konfigurasi opsi penyimpanan** menghubungkan batas kedalaman ke proses konversi. Jika Anda melewatkan langkah ini, Aspose.HTML menggunakan kedalaman tak terbatas defaultnya, yang menghilangkan tujuan pembatasan kedalaman.

### Langkah 4: Muat dokumen HTML dan lakukan konversi

```python
def convert_html_to_pdf(input_path: str, output_path: str, max_depth: int = 5) -> None:
    """
    Convert an HTML file to PDF while limiting resource handling depth.
    """
    # Load the HTML file
    doc = HTMLDocument(input_path)

    # Apply the depth limit
    resource_opts = ResourceHandlingOptions()
    resource_opts.max_handling_depth = max_depth

    # Configure save options
    save_opts = PdfSaveOptions()
    save_opts.resource_handling_options = resource_opts

    # Save the result as PDF
    doc.save(output_path, save_opts)


if __name__ == "__main__":
    # Example usage – change the paths to match your environment
    convert_html_to_pdf("sample.html", "sample.pdf", max_depth=5)
```

Menjalankan skrip ini menghasilkan `sample.pdf` di folder yang sama. Konversi menghormati **max handling depth** yang Anda tetapkan, melewatkan sumber daya apa pun yang melebihi batas.

### Langkah 5: Verifikasi hasil

Buka PDF yang dihasilkan dan pastikan bahwa:

- Gambar, CSS, dan skrip yang berada dalam lima tingkat penumpukan muncul dengan benar.  
- Sumber daya yang lebih dalam dari lima tingkat diabaikan tanpa memunculkan pengecualian.  

Jika Anda melihat aset yang hilang padahal seharusnya ada, tingkatkan nilai kedalaman dan jalankan kembali skrip.

![Kode Python yang membatasi kedalaman untuk penanganan sumber daya](placeholder.png "cara membatasi kedalaman untuk penanganan sumber daya dengan Aspose.HTML di Python")

*Image alt text: cara membatasi kedalaman untuk penanganan sumber daya dengan Aspose.HTML di Python*

## Mengapa Anda harus membatasi kedalaman dalam pipeline produksi

- **Performance** – Lebih sedikit panggilan jaringan dan penggunaan memori yang berkurang mempercepat konversi batch.  
- **Security** – Mencegah pengambilan konten eksternal secara tidak sengaja yang dapat berisi kode berbahaya.  
- **Predictability** – Menjamin setiap konversi selesai dalam jendela waktu yang diketahui, yang penting untuk lingkungan serverless atau CI.

### Kasus tepi dan tip praktik terbaik

| Situasi | Pengaturan yang disarankan |
|-----------|----------------------|
| Dokumen tidak mengandung sumber daya eksternal | Setel `max_handling_depth` ke `0` untuk melewatkan penanganan sumber daya sepenuhnya. |
| Nilai kedalaman negatif | Aspose.HTML mengeluarkan `ArgumentException`. Validasi input pengguna sebelum mengirimkannya ke API. |
| Penumpukan sangat dalam (mis., portal dokumentasi) | Mulailah dengan `max_handling_depth = 10` dan profil penggunaan memori; turunkan jika Anda mencapai batas. |
| Anda perlu men-debug sumber daya mana yang dilewati | Aktifkan logging pada `ResourceHandlingOptions` dengan mengatur `resource_opts.enable_logging = True` (tersedia di versi SDK yang lebih baru). |

## Ringkasan

Anda sekarang tahu **cara membatasi kedalaman** untuk penanganan sumber daya saat mengonversi HTML dengan Aspose.HTML di Python. Dengan membuat instance `ResourceHandlingOptions`, mengatur `max_handling_depth`, dan melampirkannya ke `PdfSaveOptions`, Anda memperoleh kontrol halus atas pemrosesan sumber daya bersarang.

## Langkah selanjutnya

- Bereksperimen dengan nilai kedalaman yang berbeda pada halaman kompleks yang menggunakan iframe bersarang.  
- Gabungkan batas kedalaman dengan **resource handling options** seperti `max_resource_size` untuk lebih memperketat konsumsi sumber daya.  
- Jelajahi format penyimpanan lain (mis., DOCX, PNG) dengan mengganti `PdfSaveOptions` dengan kelas yang sesuai sambil menggunakan kembali logika pembatasan kedalaman yang sama.

Silakan sesuaikan skrip untuk pemrosesan batch atau integrasikan ke layanan web yang menawarkan konversi HTML‑to‑PDF secara langsung. Membatasi kedalaman menjaga layanan Anda dapat diandalkan, cepat, dan aman.

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Cara Mengatur max_handling_depth di Aspose.HTML Python – Panduan Lengkap](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [Cara membatasi sumber daya saat mengonversi HTML ke PDF di Python](/html/english/python/general/how-to-limit-resources-when-converting-html-to-pdf-in-python/)
- [Cara Menyimpan HTML dengan Kedalaman Terkontrol – Panduan Python Langkah‑per‑Langkah](/html/english/python/general/how-to-save-html-with-controlled-depth-step-by-step-python-g/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}