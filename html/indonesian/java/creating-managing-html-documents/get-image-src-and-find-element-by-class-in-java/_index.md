---
category: general
date: 2026-12-19
description: Dapatkan src gambar di Java dengan membaca file HTML, mem-parsing menggunakan
  XPath, dan memilih elemen berdasarkan kelas. Ikuti panduan langkah demi langkah
  yang lengkap.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: id
lastmod: 2026-12-19
og_description: Dapatkan src gambar di Java dengan cepat. Tutorial ini menunjukkan
  cara membaca file HTML, mengurai dengan XPath, dan menemukan elemen berdasarkan
  kelas.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Dapatkan src gambar di Java – panduan lengkap untuk mengurai HTML dan memilih
  elemen
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  headline: Get image src and find element by class in Java
  type: TechArticle
- description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  name: Get image src and find element by class in Java
  steps:
  - name: '**Reading the HTML file** (`read html file java`).'
    text: '**Reading the HTML file** (`read html file java`).'
  - name: '**Parsing the DOM with XPath** (`parse html with xpath`).'
    text: '**Parsing the DOM with XPath** (`parse html with xpath`).'
  - name: '**Selecting nodes via CSS selectors** (`select element xpath` when'
    text: '**Selecting nodes via CSS selectors** (`select element xpath` when'
  type: HowTo
tags:
- Java
- HTML parsing
- XPath
- DOM manipulation
title: Dapatkan src gambar dan temukan elemen berdasarkan kelas di Java
url: /id/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Dapatkan src gambar dan temukan elemen berdasarkan kelas di Java

Jika Anda perlu **mendapatkan src gambar** dari halaman HTML saat bekerja dengan Java, tutorial ini menunjukkan secara tepat cara melakukannya. Pada akhir panduan Anda akan dapat membaca file HTML, mem‑parse‑nya dengan XPath, dan menemukan elemen berdasarkan kelas CSS‑nya—tanpa memerlukan alat eksternal.

Banyak pengembang memulai dengan men‑scrape elemen harga atau gambar thumbnail, tetapi sering kali terhambat oleh cara menggabungkan I/O file, kueri XPath, dan selector bergaya CSS dalam satu alur kerja yang bersih. Artikel ini membahas setiap langkah, menjelaskan mengapa setiap pemanggilan API penting, dan menyediakan contoh lengkap yang dapat dijalankan yang dapat Anda salin‑tempel ke proyek Anda.

## Apa yang akan Anda pelajari

* Cara **membaca file html java** menggunakan parser modern.  
* Cara **mem‑parse html dengan xpath** untuk menemukan node apa pun.  
* Cara **menemukan elemen berdasarkan kelas** dengan selector bergaya CSS.  
* Cara **memilih elemen xpath** dan mengekstrak atribut `src` dengan aman.  
* Jebakan umum seperti namespace yang hilang, node null, dan masalah enkoding.

Anda hanya memerlukan Java 17 atau lebih baru serta pustaka [HtmlUnit](https://htmlunit.sourceforge.io/) (atau implementasi DOM kompatibel lainnya). Konsep ini berlaku sama untuk Jsoup, Selenium, atau API bawaan `javax.xml`.

## Prasyarat

| Persyaratan | Mengapa penting |
|-------------|-----------------|
| Java 17+    | Menyediakan `var` dan penanganan `Path` yang lebih baik. |
| HtmlUnit 2.70+ (atau serupa) | Menyediakan `HtmlDocument`, `HtmlNode`, XPath, dan dukungan selector CSS dalam satu paket. |
| Pengetahuan dasar tentang struktur HTML | Membantu Anda merancang kueri XPath atau CSS yang akurat. |

Jika Anda lebih suka Jsoup, ganti pemanggilan `HtmlDocument`/`HtmlNode` dengan `Jsoup.parse(...)` dan sesuaikan sintaks selector‑nya—ide dasarnya tetap sama.

## Langkah 1: Baca file HTML di Java

Sebelum Anda dapat melakukan kueri apa pun, Anda harus memuat file ke dalam objek DOM. Kode berikut membuat sebuah `HtmlDocument` dari jalur file lokal.

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import java.nio.file.Files;
import java.nio.file.Path;

// Step 1: Load the HTML document from disk
Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");

// HtmlUnit can parse a raw string; we read the file as UTF‑8.
String htmlContent = Files.readString(htmlPath);
HtmlDocument doc = new HtmlDocument(htmlContent);
```

**Mengapa ini penting:**  
Membaca file sebagai string mempertahankan enkoding asli dan memungkinkan parser bekerja dengan representasi dalam memori. Menggunakan `Files.readString` (tersedia sejak Java 11) menghindari boiler‑plate `InputStreamReader`.

> **Tips profesional:** Jika HTML berisi charset yang dideklarasikan berbeda dari UTF‑8, baca byte‑nya terlebih dahulu dan biarkan parser mendeteksi enkodingnya:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Langkah 2: Parse HTML dengan XPath untuk menemukan harga

XPath sangat handal dalam menavigasi struktur hierarkis. Untuk mengekstrak harga yang dibungkus dalam `<div class="price">…</div>`, gunakan kueri berikut.

```java
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

// Step 2: Find the price element using an XPath query
XPath xpath = new XPath("//div[@class='price']");
HtmlNode priceNode = (HtmlNode) xpath.evaluate(doc).item(0);

if (priceNode == null) {
    System.err.println("Price element not found – check the class name or HTML structure.");
} else {
    System.out.println("Price: " + priceNode.getTextContent().trim());
}
```

**Penjelasan:**  
* `//div[@class='price']` memilih semua `<div>` yang atribut `class`‑nya sama dengan `"price"`.  
* `evaluate(doc)` mengembalikan sebuah `NodeList`; kami mengambil item pertama karena mengharapkan satu harga per halaman.  
* `getTextContent()` mengembalikan teks mentah di dalam `<div>`, yang kemudian kami `trim` untuk menghilangkan spasi kosong.

### Kasus tepi: banyak kelas

Jika elemen memiliki beberapa kelas, misalnya `<div class="price highlighted">`, pencocokan tepat tidak akan berhasil. Gunakan fungsi `contains` sebagai gantinya:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Langkah 3: Temukan gambar thumbnail menggunakan selector bergaya CSS

Saat Anda perlu **menemukan elemen berdasarkan kelas** sekaligus mengambil URL gambar, selector CSS seringkali lebih ringkas daripada XPath. `querySelector` milik HtmlUnit berfungsi seperti `document.querySelector` di browser.

```java
// Step 3: Find the thumbnail image using a CSS selector query
HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");

if (thumbnailImg == null) {
    System.err.println("Thumbnail image not found – verify the selector.");
} else {
    // Step 4: Get the image src attribute (the core “get image src” operation)
    String imgSrc = thumbnailImg.getAttribute("src");
    System.out.println("Thumbnail src: " + imgSrc);
}
```

**Mengapa ini berhasil:**  
* `"img.thumbnail"` mencocokkan elemen `<img>` yang memiliki kelas `"thumbnail"`.  
* `getAttribute("src")` mengembalikan nilai tepat dari atribut `src`, yang merupakan jawaban atas masalah **get image src**.

### Ketika `src` bersifat relatif

Jika atribut `src` berupa URL relatif (`/images/thumb.jpg`), Anda mungkin menginginkan URL absolut untuk pemrosesan selanjutnya:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Langkah 4: Gabungkan XPath dan selector CSS dalam satu alur kerja

Terkadang Anda perlu **memilih elemen xpath** untuk node yang tidak mudah diekspresikan dengan CSS, lalu beralih ke CSS untuk elemen anaknya. Pola berikut memperlihatkan pendekatan hibrida tersebut.

```java
// Locate a product container with XPath
XPath productXPath = new XPath("//div[contains(@class, 'product')]");
HtmlNode productNode = (HtmlNode) productXPath.evaluate(doc).item(0);

if (productNode != null) {
    // Within the product container, use CSS to find the thumbnail
    HtmlNode img = productNode.querySelector("img.thumbnail");
    if (img != null) {
        String src = img.getAttribute("src");
        System.out.println("Product thumbnail src: " + src);
    }
}
```

**Intisari utama:**  
*XPath* memberi Anda kemampuan penargetan hierarkis yang kuat, sementara *selector CSS* unggul dalam pencarian cepat berbasis kelas. Menggabungkannya memungkinkan Anda menulis kode yang ringkas, mudah dibaca, tanpa mengorbankan fleksibilitas.

## Jebakan umum dan cara menghindarinya

| Masalah | Gejala | Solusi |
|---------|--------|--------|
| Node null dikembalikan | `priceNode` atau `thumbnailImg` bernilai `null` | Pastikan HTML memang mengandung kelas/atribut tersebut. Gunakan `contains(@class, '…')` untuk nilai multi‑kelas. |
| Enkoding salah | Karakter kacau pada `priceNode.getTextContent()` | Baca file dengan charset yang tepat, atau biarkan HtmlUnit mendeteksi secara otomatis. |
| `src` relatif | Output menampilkan `/images/pic.jpg` alih‑alih URL lengkap | Resolusi terhadap URL dasar dokumen dengan `new URL(base, relative)`. |
| Konflik namespace (HTML berbasis XML) | XPath melempar `XPathExpressionException` | Daftarkan namespace HTML atau gunakan kueri gaya `//*[local-name()='div']`. |

## Contoh lengkap yang dapat dijalankan

Berikut adalah program mandiri yang dapat Anda kompilasi dan jalankan dengan `javac`/`java`. Program ini mendemonstrasikan **read html file java**, **parse html with xpath**, **find element by class**, dan **get image src**—semua dalam satu alur.

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCharsets;

public class HtmlExtractor {

    public static void main(String[] args) throws Exception {
        // ----- Step 1: Load the HTML file -----
        Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");
        String html = Files.readString(htmlPath, StandardCharsets.UTF_8);
        HtmlDocument doc = new HtmlDocument(html);

        // ----- Step 2: Extract price with XPath -----
        XPath priceXPath = new XPath("//div[contains(@class, 'price')]");
        HtmlNode priceNode = (HtmlNode) priceXPath.evaluate(doc).item(0);
        if (priceNode != null) {
            System.out.println("Price: " + priceNode.getTextContent().trim());
        } else {
            System.err.println("Price element not found.");
        }

        // ----- Step 3: Find thumbnail image with CSS selector -----
        HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");
        if (thumbnailImg != null) {
            String src = thumbnailImg.getAttribute("src");
            // Resolve relative URLs if needed
            String base = doc.getUrl().toString(); // may be null for local files
            if (base != null && !src.startsWith("http")) {
                src = new java.net.URL(new java.net.URL(base), src).toString();
            }
            System.out.println("Thumbnail src: " + src);
        } else {
            System.err.println("Thumbnail image not found.");
        }
    }
}
```

**Output yang diharapkan (asumsi HTML contoh berisi node yang relevan):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Jika salah satu node tidak ada, program akan mencetak pesan error ke `stderr`, sehingga proses debugging menjadi sederhana.

## Kesimpulan

Anda kini tahu cara **mendapatkan src gambar** dan **menemukan elemen berdasarkan kelas** di Java dengan:

1. **Membaca file HTML** (`read html file java`).  
2. **Mem‑parse DOM dengan XPath** (`parse html with xpath`).  
3. **Memilih node via selector CSS** (`select element xpath` when

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap dengan penjelasan langkah‑demi‑langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}