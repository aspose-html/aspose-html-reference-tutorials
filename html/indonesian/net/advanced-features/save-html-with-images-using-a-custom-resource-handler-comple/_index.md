---
category: document-processing
date: 2026-12-30
description: Simpan HTML beserta gambar menggunakan penangan sumber daya khusus di
  Aspose.HTML dan gabungkan semuanya ke dalam arsip ZIP. Ikuti tutorial C# langkah
  demi langkah ini.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: id
lastmod: 2026-12-30
og_description: Simpan HTML dengan gambar menggunakan penangan sumber daya khusus
  di Aspose.HTML dan gabungkan markup serta aset ke dalam file ZIP. Pelajari implementasi
  C# lengkap.
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: Simpan HTML dengan gambar menggunakan penangan sumber daya khusus – tutorial
  C#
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
title: Simpan HTML dengan gambar menggunakan penangan sumber daya khusus – panduan
  lengkap C#
url: /id/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# Simpan HTML dengan gambar menggunakan penangan sumber daya khusus – panduan lengkap C#

Jika Anda perlu **menyimpan HTML dengan gambar menggunakan penangan sumber daya khusus**, tutorial ini menunjukkan secara tepat cara melakukannya dengan Aspose.HTML untuk .NET. Dengan melampirkan penangan yang menangkap setiap aset eksternal, Anda dapat menggabungkan markup dan gambarnya ke dalam satu file ZIP yang dapat bekerja secara offline.

Anda akan belajar bagaimana:

* Menerapkan `ResourceHandler` khusus yang menerima setiap permintaan gambar.  
* Muat string HTML yang merujuk ke file eksternal.  
* Konfigurasikan `SaveOptions` untuk menggunakan penangan.  
* **Buat ZIP dari HTML** sehingga output berisi markup dan asetnya.

Tidak diperlukan alat pihak ketiga—hanya Aspose.HTML dan beberapa baris C#.

## Prerequisites

* .NET 6.0 atau lebih baru (kode juga dapat dijalankan pada .NET Framework 4.7+).  
* Paket NuGet Aspose.HTML untuk .NET (`Aspose.Html`).  
* Familiaritas dasar dengan C# dan stream.

## Step 1: Implement the custom resource handler

Buat kelas yang diturunkan dari `ResourceHandler` dan menimpa `HandleResource`. Metode ini menerima objek `Resource` yang menjelaskan aset yang diminta (misalnya, file gambar). Kembalikan `Stream` yang dapat ditulisi di mana Aspose.HTML akan menulis kontennya.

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

**Mengapa ini penting:** Tanpa penangan, Aspose.HTML akan mengabaikan referensi eksternal saat menyimpan ke ZIP, menghasilkan gambar yang rusak. Penangan memastikan setiap file yang ditautkan disimpan bersama HTML.

## Step 2: Load the HTML content

Anda dapat memuat HTML dari string, file, atau URL. Pada contoh ini markup berisi tag `<img>` yang mengarah ke `logo.png`. Ketika dokumen disimpan, Aspose.HTML akan meminta penangan untuk `logo.png`.

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **Tip:** Jika gambar berada di disk, letakkan di folder yang sama dengan ZIP output atau sesuaikan atribut `src` ke jalur relatif yang dapat dipecahkan oleh penangan.

## Step 3: Attach the handler to `SaveOptions`

`SaveOptions` memungkinkan Anda menentukan `ResourceHandler`. Ketika Anda kemudian memanggil `Save`, Aspose.HTML akan memanggil penangan untuk setiap aset eksternal.

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## Step 4: Save the document as a ZIP archive

Memanggil `Save` dengan `SaveFormat.ZIP` membuat satu arsip yang berisi file HTML dan semua sumber daya yang ditangkap. File yang dihasilkan dapat dibuka di browser apa pun tanpa gambar yang hilang.

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**Output yang diharapkan:**  

`output.zip` berisi:

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

Buka `output.html` dari ZIP di browser dan Anda akan melihat gambar ditampilkan dengan benar.

## Additional considerations for large resources

### Use a file‑based stream instead of `MemoryStream`

`MemoryStream` berfungsi untuk gambar kecil, tetapi dapat menghabiskan memori dengan aset besar. Ganti dengan `FileStream` yang menulis langsung ke folder sementara:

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

Aspose.HTML secara otomatis memasukkan file sementara ke dalam ZIP dan menghapusnya setelah operasi penyimpanan.

### Preserve folder hierarchy

Jika Anda memerlukan sumber daya muncul di subfolder (mis., `images/logo.png`), atur properti `RelativePath` pada objek `Resource` sebelum mengembalikan stream:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### Handling CSS and fonts

Penangan yang sama menangkap file CSS dan file font yang direferensikan oleh HTML. Tidak diperlukan kode tambahan; cukup pastikan markup mengarah ke sumber daya tersebut dengan benar.

## Full working example

Berikut adalah program lengkap yang siap dijalankan. Ganti nilai `outputDir` dengan folder yang ada di mesin Anda.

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

Menjalankan program menghasilkan `output.zip` di `C:\Temp\AsposeDemo`. Ekstrak arsip dan buka `output.html`; gambar muncul persis seperti pada markup asli.

## Common questions and edge cases

| Pertanyaan | Jawaban |
|------------|---------|
| **Bagaimana jika file gambar tidak ada di disk?** | Penangan menerima permintaan untuk `logo.png`. Jika file tidak dapat dibuka, Aspose.HTML menulis stream kosong, menghasilkan referensi gambar yang rusak. Tambahkan penanganan error di dalam `HandleResource` untuk mencatat file yang hilang atau menyediakan gambar placeholder. |
| **Apakah saya dapat mengontrol tingkat kompresi ZIP?** | `SaveFormat.ZIP` sudah menerapkan kompresi ZIP standar. Aspose.HTML tidak menyediakan pengaturan tingkat kompresi; Anda perlu memproses ulang arsip dengan pustaka ZIP khusus jika memiliki kebutuhan khusus. |
| **Apakah memungkinkan menyimpan langsung ke stream alih-alih file?** | Ya. Buat `MemoryStream zipStream = new MemoryStream();` dan panggil `doc.Save(zipStream, SaveFormat.ZIP, opts);`. Kemudian tulis `zipStream` ke basis data, respons HTTP, atau penyimpanan cloud. |
| **Apakah ini akan bekerja pada .NET Core / .NET 5+?** | Tentu saja. Aspose.HTML menargetkan .NET Standard 2.0, sehingga kode yang sama berjalan pada .NET Core, .NET 5, .NET 6, dan versi selanjutnya. |

## Conclusion

Anda kini tahu cara **menyimpan HTML dengan gambar menggunakan penangan sumber daya khusus** dan fitur **buat ZIP dari HTML** pada Aspose.HTML. Solusi ini menangkap setiap aset eksternal, mempertahankan struktur folder, dan bekerja di semua runtime .NET yang didukung.

Dari sini Anda dapat:

* **Kemas aset HTML** untuk templat email, dokumentasi offline, atau generator situs statis.  
* Perluas penangan untuk menulis sumber daya ke penyimpanan cloud (Azure Blob, AWS S

## What Should You Learn Next?

Tutorial berikut mencakup topik yang sangat terkait dan membangun di atas teknik yang ditunjukkan dalam panduan ini. Setiap sumber daya menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [simpan html sebagai zip dengan penangan sumber daya khusus – panduan langkah‑demi‑langkah](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [Penangan Sumber Daya Khusus di Aspose HTML – Panduan Simpan ke Stream](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Buat Dokumen HTML C# – Panduan Lengkap dengan Penangan Sumber Daya Khusus](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)