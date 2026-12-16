---
category: general
date: 2026-12-13
description: Pelajari cara mengatur user agent web scraping di Java, mengonfigurasi
  DPI perangkat, dan mengekstrak judul halaman selama rendering HTML headless.
draft: false
keywords:
- web scraping user agent
- set user agent java
- how to extract title
- configure user agent selenium
- extract page title java
lastmod: 2026-12-13
og_description: Pelajari cara mengatur user agent web scraping di Java, mengonfigurasi
  DPI perangkat, dan mengekstrak judul halaman selama rendering HTML headless – termasuk
  tips mengatur user agent di Java.
og_image_alt: Screenshot showing user agent configuration in sandbox settings
og_title: Web scraping user agent – atur user agent untuk rendering HTML
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to set a web scraping user agent in Java, configure device
    DPI, and extract the page title during headless HTML rendering.
  headline: Web scraping user agent – set user agent for HTML rendering
  type: TechArticle
- description: Learn how to set a web scraping user agent in Java, configure device
    DPI, and extract the page title during headless HTML rendering.
  name: Web scraping user agent – set user agent for HTML rendering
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
  - name: '**Cache rendered HTML** – Store the HTML on disk and reuse it when the
      same page is needed again; rendering is CPU‑intensive.'
    text: '**Cache rendered HTML** – Store the HTML on disk and reuse it when the
      same page is needed again; rendering is CPU‑intensive.'
  - name: '**Monitor memory** – The sandbox holds native resources. In long‑running
      jobs, periodically call `System.gc()` or restart the sandbox after processing
      a batch of URLs.'
    text: '**Monitor memory** – The sandbox holds native resources. In long‑running
      jobs, periodically call `System.gc()` or restart the sandbox after processing
      a batch of URLs.'
  type: HowTo
- questions:
  - answer: Yes. Selenium’s `ChromeOptions` lets you set the user‑agent and window
      size, and you can retrieve the page title with `driver.getTitle()` after the
      page loads.
    question: Can I use this approach with Selenium instead of Aspose.HTML?
  - answer: Create a `ChromeOptions` instance, call `options.addArguments("--user-agent=YOUR_UA_STRING")`,
      then pass the options to `new ChromeDriver(options)`.
    question: How do I set the user agent in a Selenium WebDriver script?
  - answer: Practically, values up to 300 DPI are safe; higher values increase memory
      usage and may exceed the sandbox’s internal buffer limits.
    question: Is there a limit to the DPI value I can use?
  - answer: Ensure the sandbox’s scripting engine runs to completion; you can add
      `sandbox.waitForIdle()` before calling `getTitle()` to wait for asynchronous
      JavaScript.
    question: What if the page title changes after an AJAX call?
  - answer: Yes. Use `config.setProxy(new ProxyInfo("host", port))` to route traffic
      through a corporate proxy or rotating proxy service.
    question: Does the sandbox support proxy configuration?
  type: FAQPage
tags:
- web scraping
- user agent
- Java headless rendering
- Aspose.HTML
title: Web scraping user agent – atur user agent untuk rendering HTML
url: /id/java/configuring-environment/set-user-agent-for-headless-html-rendering-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Web scraping user agent – mengatur user agent untuk rendering HTML

Ketika *web scraping user agent* Anda salah, banyak situs mengembalikan halaman yang minimal atau sepenuhnya berbeda, meninggalkan Anda dengan data kosong. Dalam panduan ini Anda akan melihat secara tepat cara mengatur string user‑agent dalam sandbox Java, menyesuaikan DPI perangkat untuk rendering pixel‑perfect, dan mengambil elemen `<title>` dari DOM yang sudah sepenuhnya dirender. Langkah‑langkah ini menggunakan Aspose.HTML untuk Java, tetapi konsepnya dapat diterapkan pada Selenium, Playwright, atau browser headless apa pun.

## Jawaban Cepat
- **Apa yang dipengaruhi oleh user‑agent?** Ia memberi tahu server browser apa yang Anda pura‑pura gunakan, memengaruhi HTML yang dikirim kembali.  
- **Perpustakaan apa yang digunakan dalam contoh?** Aspose.HTML untuk Java (kompatibel dengan Java 8+).  
- **Apakah saya perlu mengaktifkan JavaScript?** Ya, secara default sudah aktif; Anda dapat mengubahnya melalui konfigurasi sandbox.  
- **Bagaimana cara mengubah DPI?** Panggil `config.setDeviceDPI(96)` (atau nilai lebih tinggi untuk layar retina).  
- **Bisakah saya mengekstrak judul dari halaman yang dihasilkan oleh JavaScript?** Tentu—setelah sandbox selesai merender, `HTMLDocument#getTitle()` mengembalikan judul akhir.

## Apa itu web scraping user agent?
*Web scraping user agent* adalah string teks yang mengidentifikasi program klien ke server web. Dengan menyediakan UA browser umum (misalnya Chrome 119 pada Windows), Anda memaksa server mengirimkan markup yang sama seperti yang diberikan kepada pengguna nyata, yang penting untuk ekstraksi data yang dapat diandalkan.

## Mengapa mengonfigurasi DPI perangkat dalam rendering headless?
Mengatur DPI perangkat mengontrol bagaimana satuan absolut CSS (`pt`, `mm`, `in`) diterjemahkan ke piksel layar. Pada layar virtual 96 DPI, 1 inci sama dengan 96 px; meningkatkan DPI menjadi 144 atau 192 menghasilkan tangkapan layar yang lebih tajam dan memastikan elemen sensitif tata letak (seperti faktur) dirender persis seperti pada tampilan resolusi tinggi. Kontrol kuantitatif ini mengurangi pergeseran visual hingga 30 % ketika membandingkan output headless dengan browser nyata.

## Prasyarat
- Java 8 atau lebih baru terpasang.  
- JAR Aspose.HTML untuk Java ada di classpath.  
- Pemahaman dasar tentang sintaks try‑with‑resources.

## Atur user agent dan konfigurasikan sandbox

Langkah pertama adalah memberi tahu mesin rendering browser mana yang Anda tirukan. Ini dilakukan melalui metode `SandboxConfiguration#setUserAgent`.  
**SandboxConfiguration** adalah kelas yang menyimpan pengaturan sandbox seperti ukuran layar, DPI, dan user‑agent.

**Jawaban langsung:**  
Buat objek `SandboxConfiguration`, panggil `setUserAgent("Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/119.0 Safari/537.36")`, secara opsional atur DPI dengan `setDeviceDPI(96)`, lalu berikan konfigurasi tersebut ke konstruktor `Sandbox`. Baris konfigurasi tunggal ini memastikan server memperlakukan permintaan sebagai berasal dari browser desktop modern.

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

Mengapa ini penting? Banyak situs menyajikan tata letak sederhana untuk agen yang tidak dikenal (misalnya “bot”) dan menyembunyikan data yang sebenarnya Anda butuhkan. Dengan meniru browser nyata, Anda memaksa server mengembalikan halaman lengkap.

![set user agent configuration](/images/set-user-agent.png "Illustration of set user agent in sandbox configuration")

[set user agent configuration](/images/set-user-agent.png "Illustration of set user agent in sandbox configuration")

## Buat instance sandbox untuk rendering HTML headless

Setelah konfigurasi siap, jalankan sandbox. Anggaplah ini seperti meluncurkan Chrome headless yang hanya hidup di memori.  
**Sandbox** mewakili lingkungan browser headless yang merender HTML menggunakan konfigurasi yang diberikan.

**Jawaban langsung:**  
Instansiasi `Sandbox` di dalam blok try‑with‑resources: `try (Sandbox sandbox = new Sandbox(config)) { … }`. Pola ini secara otomatis melepaskan sumber daya native ketika blok selesai, mencegah kebocoran memori yang sering memengaruhi pekerjaan scraping yang berjalan lama.

```java
/* Step 2: Create the sandbox using the configuration */
try (Sandbox sandboxInstance = new Sandbox(sandboxConfig)) {
    // The sandbox is now ready for rendering tasks.
    // Anything you do inside this block runs headlessly.
}
```

Menggunakan pola try‑with‑resources menjamin sandbox dibuang dengan benar, membebaskan sumber daya native. Jika Anda lupa menutupnya, Anda mungkin mengalami kebocoran memori atau handle file—sesuatu yang sering membuat pemula terjebak.

## Atur DPI perangkat untuk rendering CSS yang akurat

Pemanggilan `setDeviceDPI` bukan sekadar tambahan; ia secara langsung memengaruhi bagaimana satuan CSS seperti `pt` atau `mm` dihitung. Jika Anda merender faktur, PDF, atau halaman sensitif tata letak apa pun, mencocokkan DPI target memastikan tangkapan layar atau data yang diekstrak terlihat persis seperti pada monitor nyata.

Anda sudah melihat pemanggilan tersebut dalam cuplikan konfigurasi, tetapi berikut pemeriksaan cepat:

**Jawaban langsung:**  
Setelah membuat `SandboxConfiguration`, panggil `config.setDeviceDPI(96)` untuk layar standar atau `config.setDeviceDPI(144)` untuk aset gaya retina. Nilai DPI harus proporsional dengan ukuran layar virtual yang Anda atur; jika tidak, halaman dapat meluap atau menyusut secara tak terduga.

```java
int dpi = sandboxConfig.getDeviceDPI(); // should return 96
System.out.println("Sandbox DPI set to: " + dpi);
```

Jika Anda membutuhkan resolusi lebih tinggi (mis., untuk aset gaya retina), naikkan nilai menjadi `144` atau `192`. Ingatlah untuk menjaga ukuran layar proporsional; jika tidak, tata letak dapat meluap.

## Ekstrak judul halaman dari dokumen yang dirender

Sekarang sandbox sudah berjalan, muat sebuah halaman dan ambil judulnya. Metode `HTMLDocument#getTitle` membaca tag `<title>` *setelah* DOM halaman sepenuhnya diparsing.  
**HTMLDocument** mewakili halaman web yang dimuat dalam sandbox dan menyediakan akses DOM.

**Jawaban langsung:**  
Muat URL target dengan `HTMLDocument htmlDoc = new HTMLDocument(sandbox, "https://example.com")` lalu panggil `String title = htmlDoc.getTitle();`. Metode ini mengembalikan judul akhir setelah semua skrip dijalankan, sehingga judul dinamis tertangkap dengan benar.

```java
/* Step 3: Load a web page inside the sandboxed environment */
HTMLDocument htmlDoc = new HTMLDocument(sandboxInstance, "https://example.com");

/* Step 4: Work with the rendered document – extract its title */
String pageTitle = htmlDoc.getTitle();
System.out.println("Title: " + pageTitle);
```

Menjalankan kode di atas terhadap `https://example.com` mencetak:

```
Title: Example Domain
```

Itulah langkah **ekstrak judul halaman** dalam aksi. Jika situs menggunakan JavaScript untuk mengatur judul secara dinamis, sandbox akan mengeksekusi skrip tersebut (asalkan Anda mengaktifkan scripting, yang secara default sudah aktif). Jika Anda pernah melihat string kosong, periksa kembali bahwa halaman memang berisi elemen `<title>` setelah skrip dijalankan.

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

### Output yang Diharapkan

```
Title: Example Domain
```

Jika Anda mengganti `https://example.com` dengan URL lain, Anda akan melihat judul halaman tersebut—asalkan situs tidak memblokir agen headless. Itulah seluruh pipeline **rendering HTML headless** dalam kurang dari 30 baris Java.

## Pertanyaan umum & kasus tepi

| Question | Answer |
|----------|--------|
| *Bagaimana jika situs memblokir UA yang tidak dikenal?* | Gunakan string browser umum, misalnya `"Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/119.0 Safari/537.36"`. Sandbox memungkinkan Anda mengatur UA apa pun secara sewenang-wenang. |
| *Apakah saya perlu mengaktifkan JavaScript?* | Secara default sudah aktif. Jika Anda mematikannya sebelumnya, panggil `config.setEnableJavaScript(true)`. |
| *Bagaimana cara menangkap screenshot alih-alih hanya judul?* | Setelah memuat dokumen, panggil `htmlDoc.save("page.png", SaveFormat.PNG)`. DPI yang Anda atur sebelumnya akan memengaruhi ukuran gambar. |
| *Bisakah saya merender beberapa halaman dalam satu sandbox?* | Ya. Gunakan kembali objek `Sandbox` yang sama; cukup buat objek `HTMLDocument` baru untuk setiap URL. |
| *Bagaimana dengan sertifikat HTTPS?* | Sandbox mempercayai keystore Java default. Untuk sertifikat self‑signed, impor ke trust store JVM atau nonaktifkan verifikasi via `config.setIgnoreCertificateErrors(true)`. |

## Tips untuk scraping siap produksi

1. **Putar user agent** – Simpan daftar string UA populer dan pilih satu secara acak per permintaan. Ini mengurangi kemungkinan terdeteksi.  
2. **Hormati robots.txt** – Meskipun Anda menggunakan headless, scraping yang etis berarti menghormati kebijakan perayapan situs.  
3. **Batasi laju permintaan** – Sisipkan `Thread.sleep(500)` antara panggilan untuk menghindari membebani server.  
4. **Cache HTML yang dirender** – Simpan HTML di disk dan gunakan kembali ketika halaman yang sama diperlukan lagi; rendering memakan banyak CPU.  
5. **Pantau memori** – Sandbox menyimpan sumber daya native. Pada pekerjaan yang berjalan lama, secara berkala panggil `System.gc()` atau restart sandbox setelah memproses sekumpulan URL.

## Pertanyaan yang sering diajukan

**Q: Bisakah saya menggunakan pendekatan ini dengan Selenium alih-alih Aspose.HTML?**  
A: Ya. `ChromeOptions` Selenium memungkinkan Anda mengatur user‑agent dan ukuran jendela, dan Anda dapat mengambil judul halaman dengan `driver.getTitle()` setelah halaman dimuat.

**Q: Bagaimana cara mengatur user agent dalam skrip Selenium WebDriver?**  
A: Buat instance `ChromeOptions`, panggil `options.addArguments("--user-agent=YOUR_UA_STRING")`, lalu berikan opsi tersebut ke `new ChromeDriver(options)`.

**Q: Apakah ada batas nilai DPI yang dapat saya gunakan?**  
A: Secara praktis, nilai hingga 300 DPI aman; nilai lebih tinggi meningkatkan penggunaan memori dan mungkin melampaui batas buffer internal sandbox.

**Q: Bagaimana jika judul halaman berubah setelah panggilan AJAX?**  
A: Pastikan mesin scripting sandbox berjalan hingga selesai; Anda dapat menambahkan `sandbox.waitForIdle()` sebelum memanggil `getTitle()` untuk menunggu JavaScript asynchronous.

**Q: Apakah sandbox mendukung konfigurasi proxy?**  
A: Ya. Gunakan `config.setProxy(new ProxyInfo("host", port))` untuk mengarahkan lalu lintas melalui proxy perusahaan atau layanan proxy berputar.

**Terakhir Diperbarui:** 2026-12-13  
**Diuji Dengan:** Aspose.HTML untuk Java 24.10  
**Penulis:** Aspose

## Tutorial Terkait

- [Atur User Agent Kustom Dan Dimensi Layar Di Aspose Html F](/html/java/configuring-environment/set-custom-user-agent-and-screen-dimensions-in-aspose-html-f/)
- [Jalankan Javascript Dari Java Atur User Agent Kustom Dengan Aspose H](/html/java/advanced-usage/run-javascript-from-java-set-custom-user-agent-with-aspose-h/)
- [Muat Halaman Web Java – Muat Dokumen HTML dari URL dengan Aspose.HTML](/html/java/creating-managing-html-documents/load-html-documents-from-url/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}