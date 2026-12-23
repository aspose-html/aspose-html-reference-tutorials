---
category: general
date: 2026-12-22
description: Buat PNG dari HTML menggunakan C# dan GroupDocs.Viewer. Pelajari cara
  merender HTML ke PNG, mengonversi HTML ke PNG, dan menyimpan HTML sebagai PNG dalam
  beberapa baris kode.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: id
lastmod: 2026-12-22
og_description: Buat PNG dari HTML di C#. Tutorial ini menunjukkan cara merender HTML
  ke PNG, mengonversi HTML ke PNG, dan menyimpan HTML sebagai PNG secara efisien.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Buat PNG dari HTML dengan C# – panduan langkah demi langkah cepat
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render
    HTML to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
  headline: How to create PNG from HTML with C# and GroupDocs.Viewer
  type: TechArticle
- description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render
    HTML to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
  name: How to create PNG from HTML with C# and GroupDocs.Viewer
  steps:
  - name: Why these namespaces?
    text: '* `GroupDocs.Viewer` provides the `Viewer` class that parses HTML and other
      document types. * `GroupDocs.Viewer.Options` contains `ImageOptions`, which
      control how the PNG is generated (size, resolution, etc.).'
  - name: Initialize the viewer
    text: '```csharp var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath)
      }; using (var viewer = new Viewer(htmlPath, loadOptions)) ```'
  - name: Configure image rendering options
    text: '```csharp var options = new ImageOptions { // Width, Height, and Resolution
      can be set here. }; ```'
  - name: Render and save the PNG
    text: '```csharp using (var outStream = new FileStream(pngPath, FileMode.Create))
      { viewer.View(options, outStream); } ```'
  - name: What to explore next
    text: '* **Render HTML to JPEG** – change the output extension to `.jpeg` and
      adjust compression settings via `options.JpegQuality`. * **Batch conversion**
      – iterate over a directory of HTML files and call `ConvertHtmlToPng` for each
      file. * **ASP.NET Core endpoint** – return the PNG stream directly from a'
  type: HowTo
tags:
- C#
- GroupDocs.Viewer
- Image conversion
title: Cara membuat PNG dari HTML dengan C# dan GroupDocs.Viewer
url: /id/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara Membuat PNG dari HTML dengan C# dan GroupDocs.Viewer

Jika Anda perlu **membuat PNG dari HTML** dalam aplikasi .NET, panduan ini akan memandu Anda melalui langkah‑langkah yang tepat. Anda akan melihat cara merender HTML ke PNG, mengonversi HTML ke PNG, dan menyimpan HTML sebagai PNG hanya dengan beberapa baris kode C#.

Merender HTML sebagai gambar sangat berguna ketika Anda ingin menghasilkan thumbnail, menyematkan konten web dalam laporan, atau mengarsipkan halaman sebagai visual statis. Contoh di bawah ini menggunakan pustaka resmi GroupDocs.Viewer untuk .NET, sehingga kode hanya bergantung pada panggilan API yang sesungguhnya.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* .NET 6.0 SDK atau yang lebih baru terpasang  
* IDE yang kompatibel dengan C# (Visual Studio, Rider, VS Code, dll.)  
* Lisensi GroupDocs.Viewer untuk .NET yang valid (versi percobaan gratis dapat digunakan untuk pengujian)  
* File HTML (`styled.html`) yang ingin Anda konversi  

## Langkah 1: Instal paket NuGet GroupDocs.Viewer

Buka terminal di folder proyek Anda dan jalankan:

```bash
dotnet add package GroupDocs.Viewer
```

Paket ini menambahkan kelas `Viewer` dan tipe `ImageOptions` yang Anda perlukan untuk **merender HTML ke PNG**.

## Langkah 2: Siapkan proyek dan impor namespace

Buat aplikasi konsol baru atau tambahkan kode berikut ke proyek yang sudah ada:

```csharp
using System;
using System.IO;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

namespace HtmlToPngDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Convert the HTML file to a PNG image
            ConvertHtmlToPng(
                htmlPath: @"C:\Temp\styled.html",
                pngPath:  @"C:\Temp\styled.png");
        }

        /// <summary>
        /// Renders a local HTML file to a PNG image using GroupDocs.Viewer.
        /// </summary>
        private static void ConvertHtmlToPng(string htmlPath, string pngPath)
        {
            // Initialize the viewer with the HTML document.
            // The optional LoadOptions lets you set a base directory for external resources.
            var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
            using (var viewer = new Viewer(htmlPath, loadOptions))
            {
                // Configure image rendering options.
                var options = new ImageOptions
                {
                    // The output format is inferred from the file extension (.png).
                    // You can also set Width, Height, or Resolution for custom sizing.
                    // Example: options.Width = 1024;
                    // Example: options.Resolution = 300;
                };

                // Render the whole document to a PNG file.
                using (var outStream = new FileStream(pngPath, FileMode.Create))
                {
                    // The View method writes the rendered image to the provided stream.
                    viewer.View(options, outStream);
                }
            }
        }
    }
}
```

### Mengapa namespace ini?

* `GroupDocs.Viewer` menyediakan kelas `Viewer` yang mem‑parsing HTML dan tipe dokumen lainnya.  
* `GroupDocs.Viewer.Options` berisi `ImageOptions`, yang mengontrol cara PNG dihasilkan (ukuran, resolusi, dll.).  

## Langkah 3: Jelaskan setiap bagian kode

### Inisialisasi viewer

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*Constructor `Viewer` membaca file HTML dan membangun representasi internal yang siap untuk dirender.*  
`LoadOptions.BasePath` memberi tahu viewer di mana mencari file CSS, gambar, atau font yang terhubung, sehingga mencegah kesalahan “resource not found”.

### Konfigurasi opsi rendering gambar

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` tidak menampilkan properti `FontStyle` karena viewer secara otomatis menghormati `<b>`, `<i>`, dan deklarasi CSS font‑weight/‑style yang ada di HTML sumber. Anda masih dapat mengontrol ukuran output dan DPI, yang berguna untuk thumbnail beresolusi tinggi.

### Render dan simpan PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

Metode `View` menulis gambar yang dirender langsung ke `Stream` yang diberikan. Ekstensi file (`.png`) menentukan format gambar, sehingga Anda dapat beralih ke `.jpeg` hanya dengan mengubah jalur output.

## Langkah 4: Jalankan program dan verifikasi output

1. Bangun proyek: `dotnet build`  
2. Jalankan: `dotnet run`  

Setelah program selesai, buka `C:\Temp\styled.png`. Anda seharusnya melihat rendering pixel‑perfect dari `styled.html`.

![HTML dirender sebagai PNG](rendered-html.png "Hasil rendering styled.html menjadi PNG")

*Teks alternatif untuk gambar di atas: “HTML dirender sebagai PNG menggunakan GroupDocs.Viewer di C#”*  

## Variasi umum dan kasus tepi

| Situasi | Cara menanganinya |
|-----------|-----------------|
| **File HTML besar** | Lakukan perulangan pada `viewer.PageCount` dan panggil `viewer.View(options, stream)` untuk setiap halaman guna menghasilkan beberapa file PNG. |
| **Sumber daya eksternal (CSS, gambar)** | Atur `LoadOptions.BasePath` ke folder yang berisi sumber daya tersebut (seperti yang ditunjukkan dalam kode). |
| **Diperlukan latar belakang transparan** | Tambahkan `options.BackgroundColor = System.Drawing.Color.Transparent;` – PNG mendukung transparansi. |
| **DPI berbeda** | Atur `options.Resolution = 300;` untuk output kualitas cetak. |
| **Hanya sebagian halaman** | Gunakan `options.CropArea` untuk mendefinisikan persegi panjang yang harus di‑capture. |

**Pro tip:** Saat mengonversi banyak file HTML secara batch, gunakan kembali satu instance `Viewer` per file dan segera dispose‑kan. Ini mengurangi tekanan memori pada layanan yang berjalan lama.

## Langkah 5: Bersihkan sumber daya (opsional)

Kelas `Viewer` mengimplementasikan `IDisposable`. Membungkusnya dalam blok `using`, seperti yang ditunjukkan di atas, memastikan bahwa sumber daya tidak terkelola (pustaka native, handle file) dilepaskan segera setelah konversi selesai.

Jika Anda lebih suka disposisi eksplisit, Anda dapat menulis:

```csharp
var viewer = new Viewer(htmlPath, loadOptions);
try
{
    viewer.View(options, outStream);
}
finally
{
    viewer.Dispose();
}
```

## Kesimpulan

Anda kini tahu cara **membuat PNG dari HTML** menggunakan C# dan GroupDocs.Viewer. Solusi lengkap memuat file HTML, mengonfigurasi opsi rendering gambar, dan menyimpan hasilnya sebagai gambar PNG—semua dalam beberapa baris kode yang singkat.

### Apa yang dapat dijelajahi selanjutnya

* **Render HTML ke JPEG** – ubah ekstensi output menjadi `.jpeg` dan sesuaikan pengaturan kompresi melalui `options.JpegQuality`.  
* **Konversi batch** – iterasi melalui direktori file HTML dan panggil `ConvertHtmlToPng` untuk setiap file.  
* **Endpoint ASP.NET Core** – kembalikan aliran PNG langsung dari aksi controller untuk rendering secara langsung.  

Silakan bereksperimen dengan opsi rendering untuk menyesuaikan kebutuhan visual proyek Anda. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Buat Dokumen HTML C# – Render HTML ke PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Buat Dokumen HTML C# – Render ke PNG dengan Output Berkualitas Tinggi](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Render HTML ke PNG dan Simpan ke ZIP dengan C# – Panduan Lengkap](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}