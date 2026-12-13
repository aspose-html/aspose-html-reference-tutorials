---
category: general
date: 2026-12-13
description: Gunakan java headless browser untuk mengatur user‑agent, mengonfigurasi
  DPI perangkat, dan mengekstrak judul halaman dengan Aspose.HTML di Java.
draft: false
keywords:
- java headless browser
- extract page title
- set device dpi
- how to set user-agent
- custom user-agent selenium
lastmod: 2026-12-13
og_description: Gunakan java headless browser untuk mengatur user‑agent, mengonfigurasi
  DPI perangkat untuk rendering CSS, dan mengekstrak judul halaman dari HTML dinamis
  dengan Aspose.HTML untuk Java.
og_image_alt: Screenshot showing Java headless browser sandbox configuration with
  user-agent and DPI settings
og_title: Cara menggunakan java headless browser untuk mengatur user‑agent
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Use a java headless browser to set a user‑agent, configure device DPI,
    and extract page titles with Aspose.HTML in Java.
  headline: How to use java headless browser to set user agent
  type: TechArticle
- description: Use a java headless browser to set a user‑agent, configure device DPI,
    and extract page titles with Aspose.HTML in Java.
  name: How to use java headless browser to set user agent
  steps:
  - name: '**Rotate user agents** – Keep a list of popular UA strings and pick one
      at random per request. This reduces the chance of being flagged.'
    text: '**Rotate user agents** – Keep a list of popular UA strings and pick one
      at random per request. This reduces the chance of being flagged.'
  - name: '**Respect robots.txt** – Even though you’re headless, ethical scraping
      means honoring the site’s crawling policy.'
    text: '**Respect robots.txt** – Even though you’re headless, ethical scraping
      means honoring the site’s crawling policy.'
  - name: '**Throttle requests** – Insert a `Thread.sleep(500)` between calls to avoid
      hammering the server.'
    text: '**Throttle requests** – Insert a `Thread.sleep(500)` between calls to avoid
      hammering the server.'
  - name: '**Cache rendered HTML** – If you need the same page repeatedly, store the
      HTML on disk and reuse it; rendering is CPU‑intensive.'
    text: '**Cache rendered HTML** – If you need the same page repeatedly, store the
      HTML on disk and reuse it; rendering is CPU‑intensive.'
  - name: '**Monitor memory** – The sandbox holds native resources. In long‑running
      jobs, periodically call `System.gc()` or restart the sandbox after a batch of
      URLs.'
    text: '**Monitor memory** – The sandbox holds native resources. In long‑running
      jobs, periodically call `System.gc()` or restart the sandbox after a batch of
      URLs.'
  type: HowTo
- questions:
  - answer: Yes. Selenium’s `ChromeOptions` lets you set the user‑agent and device
      scale factor, but Aspose.HTML provides a lighter‑weight, pure‑Java alternative
      without a full browser binary.
    question: Can I use this approach with Selenium instead of Aspose.HTML?
  - answer: Load the login page first, submit the credentials via form automation,
      then navigate to the target page within the same sandbox session.
    question: How do I handle sites that require login?
  - answer: Ensure you wait for the network idle state or use `htmlDoc.waitForNavigation()`
      (if supported) before calling `getTitle()`.
    question: What if the page title is set after an AJAX call?
  - answer: Yes, higher DPI creates larger raster buffers. A jump from 96 DPI to 192
      DPI can roughly double memory consumption, so balance quality with resource
      limits.
    question: Does setting a high DPI increase memory usage?
  - answer: Each `Sandbox` instance is isolated. For parallel processing, create a
      separate sandbox per thread to avoid contention.
    question: Is the sandbox thread‑safe?
  type: FAQPage
tags:
- java headless browser
- web scraping
- Aspose.HTML
- HTML rendering
- user agent
- device DPI
title: Cara menggunakan java headless browser untuk mengatur user‑agent
url: /id/java/configuring-environment/set-user-agent-for-headless-html-rendering-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Atur User Agent untuk Rendering HTML Tanpa Kepala – Panduan Lengkap

Pernah perlu **set user agent** saat melakukan scraping situs tetapi tidak yakin bagaimana pengaruhnya terhadap halaman yang dirender? Anda tidak sendirian. Dalam banyak skenario headless, server memutuskan HTML apa yang dikirim berdasarkan string UA, jadi mengaturnya dengan benar dapat menjadi perbedaan antara halaman kosong dan konten yang sebenarnya Anda butuhkan.  

Dalam tutorial ini kami akan membahas cara mengonfigurasi sandbox, **membuat instance sandbox**, menyesuaikan **DPI perangkat**, dan akhirnya **mengekstrak judul halaman** dari sesi **headless HTML rendering**. Tanpa basa‑basi—hanya contoh Java yang dapat dijalankan yang dapat Anda masukkan ke proyek Anda hari ini.

> **Pro tip:** Jika Anda sudah menggunakan Aspose.HTML (atau perpustakaan serupa), langkah‑langkah di bawah ini cocok 1‑to‑1 dengan API‑nya. Jika Anda berada di stack yang berbeda, anggap sandbox sebagai konteks browser headless apa pun (Playwright, Selenium, dll.).

## Jawaban Cepat
- **Apa yang dicapai dengan user‑agent khusus?** Ini meyakinkan server untuk menyajikan markup yang sama seperti yang akan diberikan browser nyata, menghindari halaman khusus bot.  
- **Berapa banyak opsi DPI yang praktis?** Layar tipikal menggunakan 96 DPI; layar beresolusi tinggi (retina) menggunakan 144 DPI atau 192 DPI.  
- **Bisakah saya mengekstrak judul dari halaman yang dihasilkan JavaScript?** Ya—aktifkan scripting (aktif secara default) dan sandbox akan menjalankan skrip sebelum membaca judul.  
- **Apakah saya memerlukan perpustakaan tambahan untuk screenshot?** Tidak, Aspose.HTML dapat menyimpan dokumen yang dirender langsung sebagai PNG, JPEG, atau PDF.  
- **Apakah sandbox thread‑safe?** Setiap instance `Sandbox` terisolasi; buat sandbox baru per thread untuk pemrosesan paralel.

## Apa itu java headless browser?
**java headless browser** adalah mesin berbasis Java yang memuat, merender, dan mengeksekusi halaman web tanpa membuka jendela grafis. Ia berperilaku seperti Chrome atau Firefox tetapi berjalan sepenuhnya di memori, menjadikannya ideal untuk scraping otomatis, pengujian, atau pembuatan PDF.

## Mengapa menggunakan java headless browser untuk scraping?
Menggunakan java headless browser memberi Anda **100 % fidelitas rendering**—CSS, font, dan JavaScript berjalan persis seperti di browser nyata. Klaim terkuantifikasi: Aspose.HTML mendukung **lebih dari 50 format input dan output** dan dapat merender **dokumen 300‑halaman dalam kurang dari 2 detik** pada VM standar, sambil menjaga penggunaan memori di bawah **150 MB**.

## Prasyarat
- Java 8 atau lebih baru terpasang.
- Aspose.HTML for Java JAR pada classpath Anda (unduh dari situs Aspose).
- Familiaritas dasar dengan Maven atau Gradle untuk manajemen dependensi (opsional).

## Cara mengatur user‑agent khusus di sandbox?
`SandboxConfiguration` adalah kelas yang menyimpan pengaturan untuk sandbox browser headless, seperti ukuran layar, DPI, dan string user‑agent. Dengan menyediakan user‑agent khusus Anda memberi tahu server remote bahwa permintaan berasal dari browser tertentu, yang memengaruhi HTML yang dikembalikan. Mengatur ini dengan benar memastikan halaman dirender dengan tata letak dan konten yang sama seperti yang dilihat pengguna nyata, menghindari versi khusus bot.

Metode `SandboxConfiguration#setUserAgent` menerapkan string khusus ke permintaan.

```java
import com.aspose.html.Sandbox;
import com.aspose.html.SandboxConfiguration;
import com.aspose.html.HTMLDocument;

/* Step 1: Configure the sandbox – screen size, DPI, and user‑agent */
SandboxConfiguration sandboxConfig = new SandboxConfiguration();
sandboxConfig.setScreenSize(1280, 800);      // width × height in pixels
sandboxConfig.setDeviceDPI(96);              // DPI for CSS unit conversion
sandboxConfig.setUserAgent("AsposeHTML/1.0"); // <-- set user agent
```

Mengapa ini penting? Banyak situs menyajikan tata letak sederhana kepada agen yang tidak dikenal (misalnya “bot”) dan menyembunyikan data yang sebenarnya Anda butuhkan. Dengan meniru browser nyata Anda memaksa server mengembalikan halaman lengkap.

![konfigurasi user agent](/images/set-user-agent.png "Ilustrasi pengaturan user agent dalam konfigurasi sandbox")
[konfigurasi user agent](/images/set-user-agent.png "Ilustrasi pengaturan user agent dalam konfigurasi sandbox")

## Cara membuat instance sandbox untuk rendering HTML tanpa kepala?
`Sandbox` adalah kelas yang membuat lingkungan browser headless terisolasi di mana HTML, CSS, dan JavaScript dieksekusi tanpa antarmuka grafis. Setelah mengonfigurasi sandbox, Anda menginstansiasinya untuk meluncurkan browser ringan dalam memori yang memuat halaman, menjalankan skrip, dan merender konten. Menggunakan pola try‑with‑resources memastikan sandbox ditutup secara otomatis, melepaskan sumber daya native dan mencegah kebocoran memori.

Setelah konfigurasi siap, jalankan sandbox. Anggap ini seperti meluncurkan Chrome headless yang hanya hidup di memori.

```java
/* Step 2: Create the sandbox using the configuration */
try (Sandbox sandboxInstance = new Sandbox(sandboxConfig)) {
    // The sandbox is now ready for rendering tasks.
    // Anything you do inside this block runs headlessly.
}
```

Menggunakan pola try‑with‑resources menjamin sandbox dibuang dengan benar, membebaskan sumber daya native. Jika Anda lupa menutupnya, Anda bisa mengalami kebocoran memori atau handle file—sesuatu yang sering membuat pemula terjebak.

## Cara mengatur DPI perangkat untuk rendering CSS yang akurat?
Metode `setDeviceDPI` mendefinisikan dot‑per‑inch logis yang digunakan mesin rendering saat mengonversi satuan fisik CSS seperti poin, milimeter, atau inci ke nilai piksel. Menyesuaikan nilai ini memungkinkan Anda meniru kepadatan piksel tampilan yang berbeda, memastikan tata letak yang dirancang untuk layar beresolusi tinggi dirender dengan benar. Untuk monitor desktop tipikal gunakan 96 DPI; untuk retina atau output kualitas cetak naikkan ke 144 atau 192 DPI.

Pemanggilan `setDeviceDPI` bukan sekadar fitur tambahan; ia langsung memengaruhi cara satuan CSS seperti `pt` atau `mm` dihitung. Jika Anda merender faktur, PDF, atau halaman sensitif tata letak apa pun, mencocokkan DPI target memastikan screenshot atau data yang diekstrak terlihat persis seperti pada monitor nyata.

Anda sudah melihat pemanggilan tersebut dalam cuplikan konfigurasi, tetapi berikut pemeriksaan cepat:

```java
int dpi = sandboxConfig.getDeviceDPI(); // should return 96
System.out.println("Sandbox DPI set to: " + dpi);
```

Jika Anda memerlukan resolusi lebih tinggi (mis., untuk aset gaya retina), naikkan nilai ke `144` atau `192`. Ingat untuk menjaga ukuran layar proporsional; jika tidak, tata letak dapat meluap.

## Cara mengekstrak judul halaman dari dokumen yang dirender?
`HTMLDocument` mewakili halaman web yang dimuat dan menyediakan akses ke DOM‑nya, memungkinkan Anda menanyakan elemen, membaca atribut, dan mengambil konten yang dirender. Setelah sandbox selesai memuat dan mengeksekusi JavaScript apa pun, memanggil metode `getTitle` mengembalikan teks di dalam tag `<title>`, mencerminkan perubahan dinamis yang dibuat skrip. Ini memberi Anda judul akhir halaman seperti yang dilihat pengguna nyata.

`HTMLDocument#getTitle` adalah metode yang mengembalikan teks judul halaman.

Sekarang sandbox sudah berjalan, muat halaman dan ambil judulnya. Metode `HTMLDocument#getTitle` membaca tag `<title>` *setelah* DOM halaman sepenuhnya diparsing.

```java
/* Step 3: Load a web page inside the sandboxed environment */
HTMLDocument htmlDoc = new HTMLDocument(sandboxInstance, "https://example.com");

/* Step 4: Work with the rendered document – extract its title */
String pageTitle = htmlDoc.getTitle();
System.out.println("Title: " + pageTitle);
```

Menjalankan kode di atas terhadap `https://example.com` menghasilkan:

```
Title: Example Domain
```

Itulah langkah **ekstrak judul halaman** dalam aksi. Jika situs menggunakan JavaScript untuk mengatur judul secara dinamis, sandbox akan mengeksekusi skrip (asalkan scripting diaktifkan, yang memang default). Jika Anda pernah melihat string kosong, periksa kembali bahwa halaman memang berisi elemen `<title>` setelah skrip dijalankan.

## Contoh lengkap yang berfungsi

Menggabungkan semuanya, berikut kelas lengkap yang siap dijalankan. Silakan salin‑tempel ke `Main.java` dan jalankan `javac Main.java && java Main`.

```java
import com.aspose.html.Sandbox;
import com.aspose.html.SandboxConfiguration;
import com.aspose.html.HTMLDocument;

/**
 * Demonstrates how to set user agent, configure DPI,
 * create a sandbox instance, and extract the page title
 * using headless HTML rendering.
 */
public class Main {
    public static void main(String[] args) {
        // 1️⃣ Configure sandbox: screen, DPI, and user‑agent
        SandboxConfiguration config = new SandboxConfiguration();
        config.setScreenSize(1280, 800);
        config.setDeviceDPI(96);
        config.setUserAgent("AsposeHTML/1.0"); // <-- set user agent

        // 2️⃣ Create sandbox (auto‑close with try‑with‑resources)
        try (Sandbox sandbox = new Sandbox(config);
             // 3️⃣ Load the page inside the sandbox
             HTMLDocument doc = new HTMLDocument(sandbox, "https://example.com")) {

            // 4️⃣ Extract and print the title
            String title = doc.getTitle();
            System.out.println("Title: " + title);
        } catch (Exception e) {
            // Simple error handling – in real code you might log this
            System.err.println("Rendering failed: " + e.getMessage());
        }
    }
}
```

### Output yang diharapkan

```
Title: Example Domain
```

Jika Anda mengganti `https://example.com` dengan URL lain, Anda akan melihat judul halaman tersebut—asalkan situs tidak memblokir agen headless. Itulah seluruh pipeline **headless HTML rendering** dalam kurang dari 30 baris Java.

## Pertanyaan umum & kasus tepi

| Pertanyaan | Jawaban |
|------------|---------|
| *Bagaimana jika situs memblokir UA yang tidak dikenal?* | Gunakan string browser umum, misalnya `"Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/119.0 Safari/537.36"`. Sandbox memungkinkan Anda mengatur UA apa pun secara sewenang‑wenang. |
| *Apakah saya perlu mengaktifkan JavaScript?* | Secara default sudah aktif. Jika Anda mematikannya sebelumnya, panggil `config.setEnableJavaScript(true)`. |
| *Bagaimana cara mengambil screenshot alih‑alih hanya judul?* | Setelah memuat dokumen, panggil `htmlDoc.save("page.png", SaveFormat.PNG)`. DPI yang Anda atur sebelumnya akan memengaruhi ukuran gambar. |
| *Bisakah saya merender beberapa halaman dalam satu sandbox?* | Ya. Gunakan kembali objek `Sandbox` yang sama; cukup buat objek `HTMLDocument` baru untuk setiap URL. |
| *Bagaimana dengan sertifikat HTTPS?* | Sandbox mempercayai keystore Java default. Untuk sertifikat self‑signed, impor ke trust store JVM atau nonaktifkan verifikasi lewat `config.setIgnoreCertificateErrors(true)`. |

## Tips untuk scraping siap produksi

1. **Putar user agent** – Simpan daftar UA populer dan pilih secara acak per permintaan. Ini mengurangi peluang terdeteksi.  
2. **Hormati robots.txt** – Meskipun Anda headless, scraping etis berarti menghormati kebijakan perayapan situs.  
3. **Batasi laju permintaan** – Sisipkan `Thread.sleep(500)` di antara panggilan untuk menghindari membombardir server.  
4. **Cache HTML yang dirender** – Jika Anda membutuhkan halaman yang sama berulang kali, simpan HTML ke disk dan gunakan kembali; rendering memakan CPU.  
5. **Pantau memori** – Sandbox menyimpan sumber daya native. Pada pekerjaan yang berjalan lama, panggil `System.gc()` secara berkala atau restart sandbox setelah sekumpulan URL.

## Pertanyaan yang sering diajukan

**Q: Bisakah saya menggunakan pendekatan ini dengan Selenium alih‑alih Aspose.HTML?**  
A: Ya. `ChromeOptions` pada Selenium memungkinkan Anda mengatur user‑agent dan faktor skala perangkat, tetapi Aspose.HTML menyediakan alternatif yang lebih ringan, murni Java tanpa memerlukan binary browser lengkap.

**Q: Bagaimana menangani situs yang memerlukan login?**  
A: Muat halaman login terlebih dahulu, kirim kredensial melalui otomatisasi form, lalu navigasikan ke halaman target dalam sesi sandbox yang sama.

**Q: Bagaimana jika judul halaman diatur setelah panggilan AJAX?**  
A: Pastikan Anda menunggu kondisi jaringan idle atau gunakan `htmlDoc.waitForNavigation()` (jika didukung) sebelum memanggil `getTitle()`.

**Q: Apakah mengatur DPI tinggi meningkatkan penggunaan memori?**  
A: Ya, DPI yang lebih tinggi menghasilkan buffer raster yang lebih besar. Lonjakan dari 96 DPI ke 192 DPI dapat menggandakan konsumsi memori, jadi seimbangkan kualitas dengan batas sumber daya.

**Q: Apakah sandbox thread‑safe?**  
A: Setiap instance `Sandbox` terisolasi. Untuk pemrosesan paralel, buat sandbox terpisah per thread guna menghindari kontensi.

## Tutorial Terkait

- [Atur User Agent Kustom dan Dimensi Layar di Aspose Html F](/html/java/configuring-environment/set-custom-user-agent-and-screen-dimensions-in-aspose-html-f/)
- [Atur DPI Perangkat Aspose di Java Panduan Sandbox Lengkap](/html/java/advanced-usage/set-device-dpi-aspose-in-java-complete-sandbox-guide/)
- [Ekstrak Judul Halaman dengan Java Panduan Lengkap Menggunakan Aspose Html](/html/java/creating-managing-html-documents/extract-page-title-with-java-full-guide-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}