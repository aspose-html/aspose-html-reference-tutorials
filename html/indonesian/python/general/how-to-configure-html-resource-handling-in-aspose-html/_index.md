---
category: general
date: 2026-12-30
description: Pelajari cara mengonfigurasi penanganan sumber daya HTML dengan Aspose.HTML.
  Batasi kedalaman sumber daya bersarang dan simpan dokumen secara efisien menggunakan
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
language: id
lastmod: 2026-12-30
og_description: Konfigurasikan penanganan sumber daya HTML di Aspose.HTML untuk membatasi
  kedalaman sumber daya bersarang. Ikuti panduan lengkap ini untuk menyimpan HTML
  secara efisien.
og_image_alt: Code view illustrating how to configure HTML resource handling with
  Aspose.HTML
og_title: Mengonfigurasi Penanganan Sumber Daya HTML – panduan langkah demi langkah
  untuk Aspose.HTML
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
title: Cara mengkonfigurasi penanganan sumber daya HTML di Aspose.HTML
url: /id/python/general/how-to-configure-html-resource-handling-in-aspose-html/
---

# Cara mengonfigurasi penanganan sumber daya HTML di Aspose.HTML

Jika Anda perlu **mengonfigurasi penanganan sumber daya HTML** untuk halaman web besar, panduan ini menunjukkan langkah‑langkah tepatnya. Dengan membatasi kedalaman sumber daya bersarang, Anda mencegah unduhan yang tak terkendali dan menjaga file keluaran tetap dapat diprediksi.

Dalam tutorial ini Anda akan melihat cara menggunakan **ResourceHandlingOptions**, melampirkannya ke **HtmlSaveOptions**, dan akhirnya menyimpan sebuah `HTMLDocument` dengan batas yang telah dikonfigurasi. Tidak diperlukan alat eksternal—hanya pustaka Aspose.HTML untuk .NET.

## Prasyarat

* .NET 6.0 atau yang lebih baru terpasang  
* Lisensi atau salinan evaluasi gratis **Aspose.HTML for .NET**  
* IDE seperti Visual Studio 2022 (editor apa pun yang mendukung C# dapat digunakan)  

Potongan kode mengasumsikan Anda telah menambahkan paket NuGet `Aspose.Html` ke proyek Anda:

```bash
dotnet add package Aspose.Html
```

## Langkah 1: Buat dan konfigurasikan **resource handling options**

Hal pertama yang harus dilakukan adalah menginstansiasi objek `ResourceHandlingOptions` dan mengatur `MaxHandlingDepth`. Properti ini memberi tahu penyimpan berapa banyak tingkat sumber daya yang ditautkan (gambar, CSS, skrip, dll.) yang harus diikuti sebelum berhenti.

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

*Mengapa ini penting:* Halaman HTML besar sering merujuk ke halaman lain, yang pada gilirannya merujuk ke lebih banyak sumber daya. Tanpa batas kedalaman, penyimpan dapat menelusuri seluruh web, menyebabkan kesalahan out‑of‑memory atau file keluaran yang terlalu besar. Menetapkan `MaxHandlingDepth` ke angka yang wajar, seperti **5**, menyeimbangkan kelengkapan dengan kinerja.

## Langkah 2: Lampirkan opsi ke **HtmlSaveOptions**

Selanjutnya, buat instance `HtmlSaveOptions` dan tetapkan `ResourceHandlingOptions` yang baru saja Anda konfigurasikan. `HtmlSaveOptions` mengontrol bagaimana dokumen ditulis ke disk, termasuk apakah sumber daya disematkan, disimpan secara eksternal, atau diabaikan.

```csharp
// Step 2 – attach the handling options to save options
var saveOptions = new HtmlSaveOptions
{
    ResourceHandlingOptions = handlingOptions,
    // Optional: embed all resources into the HTML file.
    EmbedResources = true
};
```

*Mengapa ini penting:* Dengan menautkan `ResourceHandlingOptions` ke `HtmlSaveOptions`, Anda memastikan batas kedalaman dihormati selama operasi penyimpanan. Flag `EmbedResources` bersifat opsional tetapi sering berguna ketika Anda memerlukan satu file HTML yang berdiri sendiri.

## Langkah 3: Muat dokumen HTML sumber dan simpan dengan opsi yang dikonfigurasi

Sekarang muat file HTML asli dengan `HTMLDocument` dan panggil `Save`, sambil memberikan `HtmlSaveOptions`. Penyimpan akan menghormati kedalaman penanganan maksimum yang Anda tetapkan sebelumnya.

```csharp
// Step 3 – load and save the document using the configured options
var sourcePath = @"YOUR_DIRECTORY\big.html";
var outputPath = @"YOUR_DIRECTORY\out.html";

var document = new HTMLDocument(sourcePath);
document.Save(outputPath, saveOptions);
```

*Mengapa ini penting:* Panggilan tunggal ini melakukan pekerjaan berat—mengurai sumber, mengunduh sumber daya yang ditautkan hingga kedalaman yang ditentukan, dan menulis HTML akhir. Karena Anda telah **mengonfigurasi penanganan sumber daya HTML**, operasi selesai dengan cepat dan ukuran keluaran tetap terkendali.

### Output yang diharapkan

Setelah menjalankan program, `out.html` akan berisi:

* Markup asli dari `big.html`  
* Semua sumber daya hingga lima tingkat kedalaman (gambar, CSS, font, dll.) disematkan langsung jika `EmbedResources` bernilai `true`  
* Tidak ada referensi ke sumber daya di luar tingkat kelima, mencegah unduhan yang rusak atau tak berujung  

Buka `out.html` di peramban untuk memverifikasi bahwa halaman ditampilkan dengan benar dan tidak ada panggilan jaringan eksternal yang dilakukan untuk sumber daya yang lebih dalam.

## Variasi umum dan kasus tepi

| Situasi | Cara menyesuaikan kode |
|-----------|-----------------------|
| **Anda ingin mengabaikan semua sumber daya eksternal** | Set `saveOptions.EmbedResources = false` dan opsional `saveOptions.ResourceSavingMode = ResourceSavingMode.NoResources`. |
| **Kedalaman berbeda diperlukan untuk proyek tertentu** | Ubah `handlingOptions.MaxHandlingDepth` ke angka yang dibutuhkan (mis., `2` untuk penyimpanan dangkal). |
| **Menyimpan ke stream memori alih-alih file** | Ganti `document.Save(outputPath, saveOptions);` dengan `using var stream = new MemoryStream(); document.Save(stream, saveOptions);` |
| **Menjalankan di .NET Core tanpa lisensi** | Gunakan mode evaluasi gratis; penggunaan API tetap sama. |
| **Memproses banyak file HTML secara batch** | Bungkus logika tiga langkah dalam loop `foreach` dan gunakan kembali objek `saveOptions` yang sama untuk menghindari alokasi berulang. |

**Tip pro:** Jika Anda melihat gambar yang hilang setelah penyimpanan, tingkatkan `MaxHandlingDepth` atau periksa HTML sumber untuk `<iframe>` yang bersarang dalam atau pernyataan CSS `@import` yang mungkin melampaui batas.

## Contoh lengkap yang dapat dijalankan

Berikut adalah aplikasi konsol lengkap yang mendemonstrasikan seluruh alur kerja. Salin kode ke dalam `.csproj` baru dan jalankan.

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

**Apa yang dilakukan program ini:**

1. Menetapkan batas kedalaman lima tingkat untuk penanganan sumber daya.  
2. Menyematkan semua sumber daya yang diizinkan langsung ke dalam HTML keluaran.  
3. Memuat `big.html` dari direktori yang ditentukan.  
4. Menyimpan file yang diproses sebagai `out.html`, menghormati batas kedalaman.  

Jalankan program, lalu buka `out.html` di peramban apa pun. Anda akan melihat halaman ditampilkan persis seperti aslinya, tetapi tanpa permintaan jaringan untuk sumber daya yang lebih dalam dari lima tingkat.

## Kesimpulan

Sekarang Anda tahu cara **mengonfigurasi penanganan sumber daya HTML** di Aspose.HTML, membatasi kedalaman sumber daya bersarang, dan menyimpan dokumen secara efisien. Dengan membuat objek `ResourceHandlingOptions`, melampirkannya ke `HtmlSaveOptions`, dan menggunakan opsi tersebut saat memanggil `HTMLDocument.Save`, Anda memperoleh kontrol penuh atas cara aset eksternal diproses.

Selanjutnya, Anda mungkin ingin menjelajahi:

* **Menyempurnakan mode penyimpanan sumber daya** (mis., `ResourceSavingMode.External`)  
* **Mengompresi sumber daya yang disematkan** untuk mengurangi ukuran file  
* **Pemrosesan batch banyak file HTML** dengan paralelisme untuk migrasi skala besar  

Bereksperimenlah dengan nilai `MaxHandlingDepth` yang berbeda dan strategi penyematan untuk menemukan titik optimal bagi kinerja dan kebutuhan ukuran proyek Anda. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang sangat terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Penanganan Sumber Daya Kustom di Aspose HTML – Panduan Simpan ke Stream](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Cara membatasi kedalaman sumber daya bersarang dengan Aspose.HTML di Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)
- [Buat opsi penanganan sumber daya dan muat dokumen HTML di Python](/html/english/python/general/create-resource-handling-options-and-load-an-html-document-i/)