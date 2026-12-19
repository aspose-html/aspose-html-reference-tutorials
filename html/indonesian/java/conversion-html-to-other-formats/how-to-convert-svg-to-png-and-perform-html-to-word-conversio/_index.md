---
category: general
date: 2026-12-19
description: Pelajari cara mengonversi SVG ke PNG dan melakukan konversi HTML ke Word
  dengan panduan lengkap C# menggunakan GroupDocs.Conversion.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert svg to png
- html to word conversion
- vector to raster conversion
- how to convert xhtml
- how to convert svg
language: id
lastmod: 2026-12-19
og_description: Konversi SVG ke PNG dan konversi HTML ke Word dalam C#. Ikuti panduan
  lengkap ini untuk menangani konversi vektor ke raster dan dokumen XHTML.
og_image_alt: Screenshot showing C# code that converts SVG to PNG and XHTML to DOCX
og_title: Mengonversi SVG ke PNG dan HTML ke Word dalam C# – panduan langkah demi
  langkah
schemas:
- author: GroupDocs
  dateModified: '2026-12-19'
  description: Learn how to convert svg to png and achieve html to word conversion
    with a complete C# guide using GroupDocs.Conversion.
  headline: How to convert svg to png and perform html to word conversion in C#
  type: TechArticle
tags:
- C#
- file conversion
- GroupDocs
- SVG
- DOCX
title: Cara mengonversi SVG ke PNG dan melakukan konversi HTML ke Word dalam C#
url: /id/java/conversion-html-to-other-formats/how-to-convert-svg-to-png-and-perform-html-to-word-conversio/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara mengonversi svg ke png dan melakukan konversi html ke word di C#

Jika Anda perlu **convert svg to png** dengan cepat, panduan ini menunjukkan solusi siap‑jalankan. Panduan ini juga mencakup **html to word conversion**, sehingga Anda dapat mengubah file XHTML menjadi dokumen DOCX dalam proyek yang sama. Anda akan melihat mengapa menggunakan satu pustaka menyederhanakan baik *vector to raster conversion* maupun *HTML to Word conversion*.

Dalam tutorial ini Anda akan:

* Menyiapkan aplikasi konsol .NET dengan paket NuGet yang diperlukan.  
* Mengonversi gambar SVG ke file PNG (konversi *vector to raster conversion* klasik).  
* Mengonversi file XHTML ke dokumen DOCX (konversi *html to word conversion* tipikal).  
* Menjalankan program dan memverifikasi output.

Satu-satunya prasyarat adalah .NET SDK terbaru (6.0 atau lebih baru) dan Visual Studio 2022 atau IDE apa pun yang Anda sukai.

## Prerequisites

| Requirement | Why it matters |
|-------------|----------------|
| .NET 6.0 SDK atau yang lebih baru | Menyediakan runtime untuk aplikasi konsol C#. |
| GroupDocs.Conversion untuk .NET (`GroupDocs.Conversion`) | Menangani konversi SVG → PNG dan XHTML → DOCX dengan API terpadu. |
| Pengetahuan dasar C# | Memungkinkan Anda memahami dan memodifikasi contoh kode. |

> **Pro tip:** Tingkat gratis GroupDocs.Conversion sudah cukup untuk pengembangan dan pengujian. Untuk beban kerja produksi Anda mungkin memerlukan lisensi komersial.

## Step 1: Create the project and add the conversion library

Buka terminal dan jalankan:

```bash
dotnet new console -n FileConversionDemo
cd FileConversionDemo
dotnet add package GroupDocs.Conversion --version 23.10
```

Perintah `dotnet add package` mengunduh pustaka **GroupDocs.Conversion**, yang mengimplementasikan fitur *how to convert svg* dan *how to convert xhtml* yang kita perlukan.

## Step 2: Write the conversion code

Ganti isi `Program.cs` dengan program lengkap berikut. Program ini berisi dua metode independen—satu untuk **convert svg to png** dan satu lagi untuk **html to word conversion**.

```csharp
using System;
using GroupDocs.Conversion;
using GroupDocs.Conversion.Options.Convert;

namespace FileConversionDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Define input and output folders (adjust to your environment)
            string basePath = @"YOUR_DIRECTORY";
            string svgInput  = System.IO.Path.Combine(basePath, "input.svg");
            string pngOutput = System.IO.Path.Combine(basePath, "output.png");
            string xhtmlInput  = System.IO.Path.Combine(basePath, "input.xhtml");
            string docxOutput = System.IO.Path.Combine(basePath, "output.docx");

            try
            {
                // 1️⃣ Convert SVG to PNG (vector to raster conversion)
                ConvertSvgToPng(svgInput, pngOutput);
                Console.WriteLine($"✅ SVG converted to PNG: {pngOutput}");

                // 2️⃣ Convert XHTML to DOCX (html to word conversion)
                ConvertXhtmlToDocx(xhtmlInput, docxOutput);
                Console.WriteLine($"✅ XHTML converted to DOCX: {docxOutput}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"❌ Conversion failed: {ex.Message}");
            }
        }

        /// <summary>
        /// Converts an SVG image to a PNG file.
        /// This method demonstrates the recommended way to **convert svg to png** using GroupDocs.
        /// </summary>
        static void ConvertSvgToPng(string inputPath, string outputPath)
        {
            // Load the source SVG file
            using var converter = new Converter(inputPath);

            // Set PNG as the target format
            var pngOptions = new PngConvertOptions();

            // Execute the conversion
            converter.Convert(outputPath, pngOptions);
        }

        /// <summary>
        /// Converts an XHTML document to a DOCX file.
        /// This fulfills the typical **html to word conversion** scenario.
        /// </summary>
        static void ConvertXhtmlToDocx(string inputPath, string outputPath)
        {
            // Load the source XHTML file
            using var converter = new Converter(inputPath);

            // DOCX is the desired output format
            var docxOptions = new DocxConvertOptions();

            // Perform the conversion
            converter.Convert(outputPath, docxOptions);
        }
    }
}
```

### Why this code works

* `Converter` adalah kelas tunggal yang mengabstraksi deteksi format file.  
* `PngConvertOptions` memberi tahu pustaka untuk merender SVG sebagai gambar raster—tepat *vector to raster conversion* yang Anda minta.  
* `DocxConvertOptions` menginstruksikan mesin untuk menghasilkan dokumen Word, menangani *html to word conversion* secara otomatis.  
* Penggunaan pernyataan `using` menjamin sumber daya tak terkelola (misalnya, stream) dilepaskan dengan cepat.

## Step 3: Prepare sample input files

Letakkan dua file di `YOUR_DIRECTORY`:

1. **input.svg** – markup SVG yang valid (misalnya, lingkaran sederhana).  
2. **input.xhtml** – dokumen XHTML yang mematuhi spesifikasi W3C XHTML 1.0.

Contoh `input.svg`:

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <rect width="200" height="200" fill="#4CAF50"/>
  <text x="100" y="115" font-size="30" text-anchor="middle" fill="white">SVG</text>
</svg>
```

Contoh `input.xhtml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
  "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
  <head><title>Sample XHTML</title></head>
  <body>
    <h1>Hello, Word!</h1>
    <p>This paragraph will appear in the generated DOCX file.</p>
  </body>
</html>
```

## Step 4: Run the application

```bash
dotnet run
```

Anda akan melihat output konsol yang mirip dengan:

```
✅ SVG converted to PNG: YOUR_DIRECTORY\output.png
✅ XHTML converted to DOCX: YOUR_DIRECTORY\output.docx
```

### Expected results

* **output.png** – gambar raster yang tampak persis seperti SVG asli (operasi *convert svg to png* berhasil).  
* **output.docx** – dokumen Word yang mempertahankan heading dan struktur paragraf dari sumber XHTML (operasi *html to word conversion* berhasil).

Buka PNG dengan penampil gambar apa pun dan DOCX dengan Microsoft Word atau LibreOffice Writer untuk memverifikasi bahwa konversi mempertahankan kesetiaan visual.

## Common questions and edge cases

| Question | Answer |
|----------|--------|
| *Can I control PNG resolution?* | Ya. Atur `pngOptions.Width` dan `pngOptions.Height` sebelum memanggil `Convert`. |
| *What if the SVG contains external fonts?* | Sematkan font dalam SVG atau sediakan `FontResolver` khusus untuk konverter. |
| *Will the converter handle CSS in XHTML?* | GroupDocs menghormati style inline dan blok `<style>` yang disematkan. File CSS eksternal harus di‑inline terlebih dahulu. |
| *How to convert a batch of SVG files?* | Bungkus `ConvertSvgToPng` dalam loop `foreach (var file in Directory.GetFiles(..., "*.svg"))`. |
| *Is there a way to convert SVG to JPEG instead of PNG?* | Gunakan `JpegConvertOptions` alih‑alih `PngConvertOptions`. |

## Step 5: Extending the solution (optional)

Jika Anda perlu **convert svg to png** untuk banyak gambar, pertimbangkan:

* Paralelisasi konversi dengan `Parallel.ForEach`.  
* Menyimpan instance konverter untuk penggunaan berulang (konstruktornya ringan).  

Untuk skenario *html to word conversion* yang lebih maju, jelajahi:

* `DocxConvertOptions.PreserveFormatting` untuk mempertahankan style CSS.  
* Menambahkan `IImageHandler` khusus untuk mengganti gambar yang hilang selama konversi.

## Conclusion

Anda kini memiliki contoh lengkap yang siap produksi yang **convert svg to png** dan melakukan **html to word conversion** menggunakan satu pustaka .NET. Panduan ini mencakup penyiapan proyek, kode sumber lengkap, persiapan input, eksekusi, dan langkah verifikasi.  

Dari sini Anda dapat bereksperimen dengan format lain yang didukung GroupDocs (misalnya, SVG → JPEG, HTML → PDF) atau mengintegrasikan logika konversi ke dalam API web untuk pemrosesan on‑demand.  

Selamat coding, dan silakan jelajahi langkah selanjutnya seperti **vector to raster conversion** untuk pipeline gambar batch atau memperluas **how to convert xhtml** ke format Office lainnya.

## What Should You Learn Next?

Tutorial berikut membahas topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Convert SVG to PNG in Java – Batch Conversion Guide](/html/english/java/conversion-html-to-various-image-formats/convert-svg-to-png-in-java-batch-conversion-guide/)
- [Convert SVG to PNG in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-svg-to-png-in-python-complete-step-by-step-guide/)
- [How to convert HTML file to Word document and PNG images with Python](/html/english/python/general/how-to-convert-html-file-to-word-document-and-png-images-wit/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}