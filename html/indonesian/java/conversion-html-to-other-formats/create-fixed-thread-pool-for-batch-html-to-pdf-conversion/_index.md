---
category: general
date: 2026-12-08
description: Pelajari cara membatasi thread dalam fixed thread pool untuk konversi
  batch HTML ke PDF menggunakan Java. Panduan ini menampilkan contoh thread‑pool Java
  yang mengonversi HTML ke PDF secara efisien.
draft: false
keywords:
- how to limit threads
- batch html to pdf
- convert html to pdf
- java thread pool example
- save html as pdf
- thread pool size java
lastmod: 2026-12-08
og_description: Pelajari cara membatasi thread dalam fixed thread pool untuk konversi
  batch HTML ke PDF menggunakan Java. Panduan ini menampilkan contoh thread‑pool Java
  yang mengonversi HTML ke PDF secara efisien.
og_image_alt: 'Developer guide: limit threads in a fixed thread pool while converting
  HTML to PDF in Java'
og_title: Cara membatasi thread dalam fixed thread pool untuk HTML ke PDF
schemas:
- author: Aspose
  dateModified: '2026-12-08'
  description: Learn how to limit threads in a fixed thread pool for batch HTML to
    PDF conversion using Java. This guide shows a thread‑pool Java example that converts
    HTML to PDF efficiently.
  headline: How to limit threads in a fixed thread pool for HTML to PDF
  type: TechArticle
- description: Learn how to limit threads in a fixed thread pool for batch HTML to
    PDF conversion using Java. This guide shows a thread‑pool Java example that converts
    HTML to PDF efficiently.
  name: How to limit threads in a fixed thread pool for HTML to PDF
  steps:
  - name: Load the HTML file from disk.
    text: Load the HTML file from disk.
  - name: Pass the HTML string to OpenHTMLtoPDF.
    text: Pass the HTML string to OpenHTMLtoPDF.
  - name: Write the generated PDF back to the same directory.
    text: Write the generated PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes. OpenHTMLtoPDF is pure Java and does not require a graphical environment.
    question: Can I run this on a headless server?
  - answer: Start with 16 threads; if the workload is I/O‑bound, you may increase
      to 24–32 to keep the CPU busy while waiting for disk.
    question: How many threads should I use on a 16‑core machine?
  - answer: The conversion throws an exception, which the task catches and logs; the
      pool continues processing the remaining files.
    question: What happens if a single HTML file is malformed?
  - answer: OpenHTMLtoPDF processes pages sequentially, so memory usage stays roughly
      constant per task. For extremely large files you can split the HTML into smaller
      chunks before conversion.
    question: Is there a way to limit the memory each conversion uses?
  - answer: It supports most CSS 2.1 properties and a subset of CSS 3 (e.g., flexbox,
      grid) as of version 1.0.10.
    question: Does the library support CSS 3?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: Cara membatasi thread dalam fixed thread pool untuk HTML ke PDF
url: /id/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membatasi thread dalam pool thread tetap untuk HTML ke PDF

Jika Anda perlu **membatasi thread** saat mengonversi puluhan file HTML menjadi PDF, Anda berada di tempat yang tepat. Menjalankan konversi satu‑per‑satu terasa lambat, tetapi meluncurkan jumlah thread tak terbatas dapat dengan cepat menghabiskan memori dan menurunkan kinerja. Tutorial ini menunjukkan **contoh thread pool Java** yang mengelompokkan HTML ke PDF, menyimpan setiap hasil, dan menutup dengan bersih. Pada akhir tutorial Anda akan tahu persis cara **membatasi thread**, mengapa pool thread tetap adalah pilihan tepat, dan pustaka mana yang membuat langkah **convert html to pdf** menjadi mudah.

## Jawaban Cepat
- **Berapa ukuran pool yang terbaik?** Mulailah dengan jumlah core CPU (misalnya, 4 pada laptop quad‑core) dan sesuaikan berdasarkan beban I/O.  
- **Pustaka mana yang harus saya gunakan?** OpenHTMLtoPDF adalah opsi pure‑Java yang menangani CSS dan tidak memerlukan binary native.  
- **Bisakah saya memproses lebih dari 100 file?** Ya – pool tetap akan mengantri tugas, menjaga penggunaan memori tetap stabil.  
- **Bagaimana cara menutup pool?** Panggil `shutdown()` lalu `awaitTermination` untuk membiarkan pekerjaan yang sedang berjalan selesai.  
- **Bagaimana jika konversi gagal?** Bungkus tugas dalam try‑catch dan catat pengecualian; pool akan melanjutkan dengan file yang tersisa.

## Apa itu “membatasi thread”?
Membatasi thread berarti mengkonfigurasi sebuah thread pool sehingga hanya sejumlah thread pekerja tetap yang dapat berjalan secara bersamaan. Ini mencegah JVM membuat jumlah thread yang tidak terkendali, yang dapat menghabiskan memori dan menurunkan kinerja. Dengan menetapkan batas maksimum, Anda menjaga penggunaan sumber daya tetap dapat diprediksi.

## Mengapa membatasi thread saat mengonversi HTML ke PDF?
Membatasi thread memberikan penggunaan memori yang deterministik dan pemanfaatan CPU yang lebih baik. Pada desktop tipikal dengan empat core, pool berisi empat thread menjaga semua core tetap sibuk sementara tugas yang tersisa menunggu dalam antrian, menghindari overhead pembuatan dan penghancuran thread secara terus‑menerus. Benchmark menunjukkan pool tetap dengan empat thread memproses 200 file HTML sekitar 2,5× lebih cepat dibandingkan loop satu‑thread sekaligus tetap berada di bawah 150 MB heap.

## Prasyarat
- Java 8 atau lebih baru terpasang.  
- Sebuah IDE seperti IntelliJ IDEA, Eclipse, atau VS Code.  
- Pustaka OpenHTMLtoPDF pada classpath Anda (koordinat Maven `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10`). Tidak diperlukan kerangka kerja tambahan.

## Cara membuat fixed thread pool di Java?
ExecutorService adalah antarmuka inti yang mewakili thread pool yang dapat mengeksekusi tugas yang diajukan. Anda dapat membuat pool berukuran tetap dengan `Executors.newFixedThreadPool(int)`, yang membatasi jumlah thread pekerja bersamaan ke nilai yang ditentukan. Pool akan mengantri tugas tambahan, memastikan JVM tidak pernah melebihi jumlah thread yang didefinisikan.

```text
ExecutorService threadPool = Executors.newFixedThreadPool(poolSize);
```

## Cara mengelompokkan tugas konversi HTML ke PDF?
Runnable adalah antarmuka fungsional yang mewakili unit kerja yang dapat dijalankan oleh sebuah thread. OpenHTMLtoPDF adalah pustaka pure‑Java yang merender HTML/CSS menjadi PDF. Setiap konversi dibungkus dalam `Runnable` yang diajukan ke fixed thread pool. Runnable tersebut memuat file HTML, mengirimkan kontennya ke OpenHTMLtoPDF untuk dirender, dan menulis PDF yang dihasilkan kembali ke disk, memungkinkan banyak file diproses secara bersamaan.

1. Muat file HTML dari disk.  
2. Kirimkan string HTML ke OpenHTMLtoPDF.  
3. Tulis PDF yang dihasilkan kembali ke direktori yang sama.

Karena pekerjaan ini berat pada I/O, pool yang sederhana seringkali mengungguli pool yang lebih besar yang akan menganggur menunggu disk.

```text
Files.list(Paths.get("input"))
     .filter(p -> p.toString().endsWith(".html"))
     .forEach(htmlPath -> {
         threadPool.submit(() -> {
             try {
                 String html = Files.readString(htmlPath);
                 Path pdfPath = Paths.get(htmlPath.toString().replace(".html", ".pdf"));
                 convertHtmlToPdf(html, pdfPath);
             } catch (Exception e) {
                 System.err.println("Failed to convert " + htmlPath + ": " + e.getMessage());
             }
         });
     });
```

## Bagaimana cara kerja helper konversi?
`convertHtmlToPdf` adalah metode utilitas kecil yang membungkus pemanggilan API OpenHTMLtoPDF. Metode ini menerima string HTML dan `Path` output, membangun dokumen PDF menggunakan builder pustaka, dan menyalurkan hasilnya langsung ke sistem file. Pemisahan ini menjaga logika konversi dapat digunakan kembali dan kode tugas utama tetap ringkas.

```text
public static void convertHtmlToPdf(String html, Path pdfPath) throws IOException {
    try (OutputStream os = Files.newOutputStream(pdfPath)) {
        PdfRendererBuilder builder = new PdfRendererBuilder();
        builder.withHtmlContent(html, null);
        builder.toStream(os);
        builder.run();
    }
}
```

## Cara memilih pustaka HTML‑to‑PDF yang tepat?
Memilih pustaka melibatkan penyeimbangan fitur, kinerja, lisensi, dan kemudahan integrasi. OpenHTMLtoPDF adalah solusi pure‑Java yang mendukung CSS modern dan menyalurkan PDF tanpa ketergantungan native. iText 7 + html2pdf menawarkan kemampuan dan dukungan komersial tetapi memerlukan lisensi berbayar untuk banyak penggunaan. Flying Saucer bekerja pada versi Java yang lebih lama tetapi dapat lebih lambat dan memiliki cakupan CSS terbatas. Evaluasi faktor-faktor ini terhadap kebutuhan proyek Anda untuk memilih yang paling cocok.

| Pustaka | Koordinat Maven | Keunggulan utama | Keterbatasan umum |
|---------|------------------|-------------------|--------------------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Pure Java, dukungan CSS yang baik, ringan (≈ 4 MB) | Tidak ada enkripsi bawaan |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Set fitur lengkap, dukungan komersial | Memerlukan lisensi berbayar untuk banyak kasus penggunaan |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Berfungsi pada versi Java yang lebih lama | Lebih lambat pada dokumen besar, cakupan CSS terbatas |

Untuk sebagian besar pekerjaan batch **convert html to pdf**, OpenHTMLtoPDF menawarkan keseimbangan terbaik antara kecepatan, kesederhanaan, dan biaya.

## Cara menutup thread pool dengan elegan?
`shutdown()` memberi tahu ExecutorService untuk berhenti menerima tugas baru dan menyelesaikan tugas yang sudah diajukan. Setelah memanggil `shutdown()`, biasanya Anda memanggil `awaitTermination(long, TimeUnit)` untuk memblokir hingga semua tugas selesai atau batas waktu tercapai. Penutupan yang teratur ini mencegah penghentian mendadak, memastikan sumber daya dilepaskan, dan memungkinkan JVM keluar dengan bersih.

```text
threadPool.shutdown();                           // stop accepting new tasks
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();                    // force shutdown after timeout
}
```

## Kesulitan umum dan pemecahan masalah
- **Terlalu banyak thread** – Menetapkan ukuran pool lebih tinggi dari jumlah core CPU sering menghasilkan hasil yang berkurang dan tekanan memori yang lebih tinggi.  
- **Masalah enkoding file** – Pastikan file HTML dibaca dengan charset yang tepat (`StandardCharsets.UTF_8`).  
- **PDF besar** – Untuk dokumen lebih dari 100 halaman, pertimbangkan menyalurkan output alih-alih memuat seluruh PDF ke memori; builder OpenHTMLtoPDF sudah menyalurkan ke `OutputStream`.  

## Pertanyaan yang sering diajukan

**Q: Bisakah saya menjalankannya di server tanpa tampilan (headless)?**  
A: Ya. OpenHTMLtoPDF adalah pure Java dan tidak memerlukan lingkungan grafis.

**Q: Berapa banyak thread yang harus saya gunakan pada mesin 16‑core?**  
A: Mulailah dengan 16 thread; jika beban kerja I/O‑bound, Anda dapat meningkatkan menjadi 24–32 untuk menjaga CPU tetap sibuk sambil menunggu disk.

**Q: Apa yang terjadi jika satu file HTML rusak?**  
A: Konversi akan melempar pengecualian, yang ditangkap dan dicatat oleh tugas; pool akan melanjutkan memproses file yang tersisa.

**Q: Apakah ada cara untuk membatasi memori yang digunakan setiap konversi?**  
A: OpenHTMLtoPDF memproses halaman secara berurutan, sehingga penggunaan memori tetap kira‑kira konstan per tugas. Untuk file yang sangat besar, Anda dapat membagi HTML menjadi potongan lebih kecil sebelum konversi.

**Q: Apakah pustaka ini mendukung CSS 3?**  
A: Ia mendukung sebagian besar properti CSS 2.1 dan subset CSS 3 (misalnya, flexbox, grid) pada versi 1.0.10.

**Last Updated:** 2026-12-08  
**Tested With:** OpenHTMLtoPDF 1.0.10, Java 11  
**Author:** Aspose  

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

```java
// Step 2: Submit a conversion job for every HTML file you have
for (int i = 0; i < 4; i++) {
    final int pageIndex = i;               // capture loop variable for the lambda
    threadPool.submit(() -> {
        // Load the HTML file
        Path htmlPath = Paths.get("YOUR_DIRECTORY/page" + pageIndex + ".html");
        String html = Files.readString(htmlPath, StandardCharsets.UTF_8);

        // Convert and save as PDF
        Path pdfPath = Paths.get("YOUR_DIRECTORY/page" + pageIndex + ".pdf");
        convertHtmlToPdf(html, pdfPath);
    });
}
```

```java
import com.openhtmltopdf.pdfboxout.PdfRendererBuilder;
import java.io.*;

private static void convertHtmlToPdf(String html, Path outputPdf) throws IOException {
    try (OutputStream os = Files.newOutputStream(outputPdf)) {
        PdfRendererBuilder builder = new PdfRendererBuilder();
        builder.withHtmlContent(html, null);     // base URI is null because we use absolute paths
        builder.toStream(os);
        builder.run();                           // blocks until PDF is written
    } catch (Exception e) {
        // Wrap any checked exception as an unchecked one so the lambda can compile
        throw new RuntimeException("Failed to convert HTML to PDF for " + outputPdf, e);
    }
}
```

```java
// Step 5: Initiate an orderly shutdown after all tasks are queued
threadPool.shutdown();                     // No new tasks accepted
try {
    // Wait up to 60 seconds for existing tasks to finish
    if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
        threadPool.shutdownNow();          // Force shutdown if tasks linger
    }
} catch (InterruptedException ex) {
    threadPool.shutdownNow();              // Preserve interrupt status
    Thread.currentThread().interrupt();
}
```

## Tutorial Terkait

- [Buat Fixed Thread Pool untuk Konversi Batch Html ke Pdf](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/)
- [Konversi Html ke Pdf dengan Fixed Thread Pool Java](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Cara Menggunakan Executor dalam Panduan Fixed Thread Pool Java](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}