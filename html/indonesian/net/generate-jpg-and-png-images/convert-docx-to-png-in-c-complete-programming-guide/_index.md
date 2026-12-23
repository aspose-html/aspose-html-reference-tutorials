---
category: general
date: 2026-12-22
description: Konversi docx ke png di C# menggunakan GroupDocs.Viewer dengan antialiasing.
  Pelajari cara mengekspor dokumen Word sebagai PNG dengan cepat dan andal.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert docx to png
- export word document as png
- how to export word to image format
- GroupDocs Viewer C#
- image rendering options
language: id
lastmod: 2026-12-22
og_description: Konversi docx ke png di C# dengan contoh kode lengkap. Tutorial ini
  menunjukkan cara mengekspor dokumen Word sebagai PNG menggunakan antialiasing untuk
  hasil yang tajam.
og_image_alt: Screenshot of a Word page rendered as a PNG image after conversion
og_title: Mengonversi docx ke png di C# – panduan langkah demi langkah
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Convert docx to png in C# using GroupDocs.Viewer with antialiasing.
    Learn how to export a Word document as PNG quickly and reliably.
  headline: Convert docx to png in C# – complete programming guide
  type: TechArticle
- description: Convert docx to png in C# using GroupDocs.Viewer with antialiasing.
    Learn how to export a Word document as PNG quickly and reliably.
  name: Convert docx to png in C# – complete programming guide
  steps:
  - name: 5‑a. Render a single page (or the first page only)
    text: '```csharp // Render only the first page viewOptions.PageNumber = 1; viewer.View(viewOptions);
      Console.WriteLine("Page 1 rendered as PNG."); ```'
  - name: 5‑b. Render every page in a multi‑page DOCX
    text: '```csharp int pageCount = viewer.GetPagesCount();'
  - name: How to run
    text: '1. Replace `YOUR_DIRECTORY` with an absolute or relative path on your machine.
      2. Build the project: `dotnet build`. 3. Execute: `dotnet run`.'
  type: HowTo
tags:
- C#
- Word
- Image conversion
title: Mengonversi docx ke png di C# – panduan pemrograman lengkap
url: /id/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-complete-programming-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Mengonversi docx ke png di C# – panduan pemrograman lengkap

Jika Anda perlu **mengonversi docx ke png**, panduan ini menunjukkan secara tepat cara melakukannya. Anda akan belajar cara yang dapat diandalkan untuk **mengekspor dokumen Word sebagai png** sambil menjaga tepi tetap halus di setiap platform.

Anda akan dipandu melalui setiap langkah yang diperlukan, mulai dari menginstal paket NuGet hingga menangani jebakan umum seperti file yang hilang atau keanehan rendering spesifik platform. Pada akhir tutorial, Anda akan memiliki aplikasi konsol mandiri yang menghasilkan gambar PNG berkualitas tinggi dari file DOCX apa pun.

## Apa yang akan Anda pelajari

* Cara memuat file `.docx` dengan pustaka **GroupDocs.Viewer** untuk .NET.  
* Cara mengonfigurasi `ImageViewOptions` untuk antialiasing.  
* Cara merender dan menyimpan setiap halaman sebagai file PNG.  
* Tips untuk pemecahan masalah dan memperluas solusi ke dokumen multi‑halaman.  

## Prasyarat

| Persyaratan | Alasan |
|-------------|--------|
| .NET 6.0 SDK or later | Contoh ini menargetkan .NET 6, tetapi runtime .NET 5+ mana pun dapat digunakan. |
| Visual Studio 2022 (or any IDE) | Menyediakan IntelliSense dan pembuatan proyek yang mudah. |
| GroupDocs.Viewer for .NET (NuGet) | Menyediakan kelas `Viewer` dan `ImageViewOptions` yang digunakan dalam kode. |
| A DOCX file to test with | Dokumen sumber yang ingin Anda konversi. |

> **Pro tip:** Jika Anda lebih suka pustaka lain (mis., Aspose.Words), alur keseluruhan tetap sama—muat, konfigurasikan, lalu render. Potongan kode di bawah ini khusus untuk GroupDocs.Viewer karena `ImageViewOptions`‑nya menyediakan antialiasing secara bawaan.

## Langkah 1: Instal paket NuGet GroupDocs.Viewer

Buka terminal di folder proyek Anda dan jalankan:

```bash
dotnet add package GroupDocs.Viewer
```

Paket ini menambahkan namespace `GroupDocs.Viewer`, yang berisi kelas `Viewer` yang digunakan untuk rendering.

## Langkah 2: Buat proyek konsol dan tambahkan direktif using

```csharp
using System;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;
```

Direktif ini memberi Anda akses ke API rendering inti dan opsi khusus gambar yang akan kami butuhkan.

## Langkah 3: Validasi file input dan buat instance viewer

```csharp
// Replace with the actual path to your .docx file
string inputPath = @"YOUR_DIRECTORY/input.docx";

if (!System.IO.File.Exists(inputPath))
{
    Console.WriteLine($"Error: The file '{inputPath}' does not exist.");
    return;
}

// The Viewer class represents the Word file you want to render
Viewer viewer = new Viewer(inputPath);
```

*Mengapa langkah ini penting*: `Viewer` mengabstraksi format Word dan menyiapkannya untuk rendering. Memeriksa keberadaan file mencegah `FileNotFoundException` pada runtime.

## Langkah 4: Konfigurasikan `ImageViewOptions` untuk antialiasing

Antialiasing melunakkan tepi pada Linux, macOS, dan tampilan resolusi rendah. Tanpa itu, teks dan grafik vektor dapat terlihat bergerigi.

```csharp
ImageViewOptions viewOptions = new ImageViewOptions(Path.Combine(@"YOUR_DIRECTORY", "page_{0}.png"))
{
    // Render each page as a PNG image
    ImageFormat = ImageFileType.Png,

    // Enable antialiasing for smoother edges
    UseAntialiasing = true,

    // Optional: set the DPI to control image size and quality (default is 96)
    // DpiX = 150,
    // DpiY = 150
};
```

> **Catatan:** `ImageViewOptions` berfungsi untuk PNG, JPEG, dan BMP. Flag `UseAntialiasing` adalah satu‑satunya properti yang diperlukan untuk output PNG yang tajam.

## Langkah 5: Render dokumen – skenario satu‑halaman dan multi‑halaman

### 5‑a. Render satu halaman (atau hanya halaman pertama)

```csharp
// Render only the first page
viewOptions.PageNumber = 1;
viewer.View(viewOptions);
Console.WriteLine("Page 1 rendered as PNG.");
```

### 5‑b. Render setiap halaman dalam DOCX multi‑halaman

```csharp
int pageCount = viewer.GetPagesCount();

for (int i = 1; i <= pageCount; i++)
{
    viewOptions.PageNumber = i;                     // Set the current page
    viewOptions.OutputFilePath = 
        string.Format(@"YOUR_DIRECTORY\page_{0}.png", i); // Unique file name per page

    viewer.View(viewOptions);
    Console.WriteLine($"Page {i} saved as PNG.");
}
```

`Viewer.GetPagesCount()` mengembalikan total jumlah halaman, menghilangkan kebutuhan akan properti `Pages.Count` yang tidak ada.

## Langkah 6: Verifikasi output

Buka file PNG yang dihasilkan dengan penampil gambar apa pun. Anda harus melihat representasi pixel‑perfect dari halaman Word asli, dengan teks dan garis halus berkat antialiasing.

Jika gambar terlihat buram, tingkatkan nilai `DpiX` dan `DpiY` dalam `ImageViewOptions`. DPI yang lebih tinggi menghasilkan lebih banyak piksel per inci, meningkatkan kejelasan dengan biaya ukuran file yang lebih besar.

## Contoh lengkap yang dapat dijalankan

Berikut adalah `Program.cs` lengkap yang dapat Anda salin ke proyek konsol baru.

```csharp
using System;
using System.IO;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

namespace DocxToPngDemo
{
    internal class Program
    {
        private static void Main(string[] args)
        {
            // -------------------------------------------------
            // 1️⃣ Define input and output folder
            // -------------------------------------------------
            string inputPath = @"YOUR_DIRECTORY/input.docx";
            string outputFolder = @"YOUR_DIRECTORY";

            // -------------------------------------------------
            // 2️⃣ Validate the source file
            // -------------------------------------------------
            if (!File.Exists(inputPath))
            {
                Console.WriteLine($"Error: File not found – {inputPath}");
                return;
            }

            // -------------------------------------------------
            // 3️⃣ Create the Viewer instance
            // -------------------------------------------------
            Viewer viewer = new Viewer(inputPath);

            // -------------------------------------------------
            // 4️⃣ Prepare rendering options (antialiasing enabled)
            // -------------------------------------------------
            ImageViewOptions viewOptions = new ImageViewOptions(Path.Combine(outputFolder, "page_{0}.png"))
            {
                ImageFormat = ImageFileType.Png,
                UseAntialiasing = true,
                // DpiX = 150,
                // DpiY = 150
            };

            // -------------------------------------------------
            // 5️⃣ Render each page as a separate PNG
            // -------------------------------------------------
            int pageCount = viewer.GetPagesCount();

            for (int i = 1; i <= pageCount; i++)
            {
                viewOptions.PageNumber = i;
                viewOptions.OutputFilePath = string.Format(Path.Combine(outputFolder, "page_{0}.png"), i);
                viewer.View(viewOptions);
                Console.WriteLine($"Page {i} saved to {viewOptions.OutputFilePath}");
            }

            Console.WriteLine("Document conversion completed successfully.");
        }
    }
}
```

### Cara menjalankan

1. Ganti `YOUR_DIRECTORY` dengan path absolut atau relatif di mesin Anda.  
2. Build proyek: `dotnet build`.  
3. Jalankan: `dotnet run`.  

Anda harus melihat pesan sukses diikuti oleh satu file PNG per halaman di folder target.

## Kesulitan umum dan cara menghindarinya

| Gejala | Penyebab | Solusi |
|---------|----------|--------|
| `System.TypeInitializationException` | Ketergantungan native yang hilang pada Linux | Instal `libgdiplus` (`sudo apt-get install libgdiplus`). |
| Output PNG kosong | File input dilindungi password atau rusak | Berikan password melalui `LoadOptions` saat membuat `Viewer`. |
| File PNG sangat besar | DPI dibiarkan pada nilai tinggi untuk dokumen sederhana | Gunakan DPI default 96 DPI atau setel nilai sedang (150–300) hanya bila diperlukan. |
| Beberapa file PNG dengan nama tak terduga | `OutputFilePath` tidak diperbarui per iterasi | Pastikan path file menyertakan indeks halaman, seperti yang ditunjukkan dalam loop di atas. |

## Memperluas solusi

* **Ekspor ke JPEG** – Ubah `ImageFormat = ImageFileType.Jpeg` dan sesuaikan ekstensi file di `OutputFilePath`.  
* **Konversi batch** – Bungkus logika rendering dalam loop `foreach` yang mengiterasi semua file `.docx` dalam sebuah direktori.  
* **Integrasi ASP.NET Core** – Kembalikan PNG sebagai `FileResult` dari aksi controller untuk konversi sesuai permintaan.  

## Kesimpulan

Anda sekarang tahu cara **mengonversi docx ke png** di C# menggunakan GroupDocs.Viewer, lengkap dengan antialiasing untuk hasil yang tajam. Tutorial ini mencakup semuanya mulai dari menginstal pustaka hingga menangani multi‑halaman

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Cara Mengaktifkan Antialiasing Saat Mengonversi DOCX ke PNG/JPG](/html/english/net/generate-jpg-and-png-images/how-to-enable-antialiasing-when-converting-docx-to-png-jpg/)
- [Mengonversi docx ke png di C# – Panduan Langkah‑per‑Langkah Lengkap](/html/english/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-full-step-by-step-guide/)
- [Ekspor docx sebagai png – Panduan C# Lengkap](/html/english/net/generate-jpg-and-png-images/export-docx-as-png-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}