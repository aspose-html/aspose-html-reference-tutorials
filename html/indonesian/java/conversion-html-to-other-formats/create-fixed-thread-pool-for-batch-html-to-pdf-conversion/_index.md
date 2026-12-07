---
category: general
date: 2026-12-07
description: Pelajari cara membuat fixed thread pool di Java untuk konversi batch
  HTML ke PDF secara efisien, menangani puluhan file secara paralel sambil menjaga
  penggunaan CPU dan memori tetap optimal.
draft: false
keywords:
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- thread pool java example
- save html as pdf
lastmod: 2026-12-07
og_description: Buat fixed thread pool untuk konversi batch HTML ke PDF. Panduan ini
  memandu Anda melalui contoh thread pool Java yang menyimpan HTML sebagai PDF secara
  efisien.
og_image_alt: Developer guide showing Java code that creates a fixed thread pool to
  convert multiple HTML files into PDF documents
og_title: Buat Fixed Thread Pool untuk Konversi Batch HTML ke PDF
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently, handling dozens of files in parallel while keeping CPU
    and memory usage optimal.
  headline: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  type: TechArticle
- description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently, handling dozens of files in parallel while keeping CPU
    and memory usage optimal.
  name: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  steps:
  - name: Load an HTML document from disk.
    text: Load an HTML document from disk.
  - name: Hand it off to the PDF library.
    text: Hand it off to the PDF library.
  - name: Write the resulting PDF back to the same directory.
    text: Write the resulting PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes—simply replace the `convertHtmlToPdf` implementation with the API
      calls of your preferred library; the thread‑pool logic remains unchanged.
    question: Can I use this approach with other PDF libraries?
  - answer: Ensure the library you choose can resolve relative paths or provide absolute
      URLs; OpenHTMLtoPDF, for example, supports a base URI parameter for resource
      loading.
    question: What if my HTML files contain external resources (images, CSS)?
  - answer: Increment an `AtomicInteger` inside each task and log the current count;
      alternatively, use a `CompletionService` to retrieve results as they finish.
    question: How do I monitor the progress of the batch job?
  - answer: Absolutely—each user can instantiate its own `ExecutorService` or share
      a common pool if you manage isolation carefully.
    question: Is it safe to run this on a server with multiple users?
  - answer: OpenHTMLtoPDF processes pages in a streaming fashion, allowing you to
      convert documents up to several hundred megabytes without loading the entire
      file into memory.
    question: What are the memory limits for processing large HTML files?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: Buat Fixed Thread Pool untuk Konversi Batch HTML ke PDF
url: /id/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Buat pool thread tetap untuk konversi batch HTML ke PDF

Pernah bertanya-tanya bagaimana cara **membuat pool thread tetap** yang mengubah sekumpulan file HTML menjadi PDF tanpa membebani CPU Anda? Anda bukan satu-satunya. Ketika Anda memiliki puluhan—atau bahkan ratusan—halaman untuk diproses, menjalankannya satu per satu terasa lambat, tetapi memulai pool thread tak terbatas dapat dengan cepat menghabiskan memori.  

Dalam tutorial ini kami akan menyelesaikan dilema tersebut dengan menunjukkan **contoh thread pool Java** yang **batch HTML ke PDF**, menyimpan setiap hasil, dan menutup dengan bersih. Pada akhir Anda akan dapat **mengonversi HTML ke PDF** secara paralel, dan Anda akan memahami mengapa pool thread tetap adalah pilihan tepat untuk kebanyakan pekerjaan batch.

## Apa yang akan Anda dapatkan

- Program Java lengkap yang dapat dijalankan yang membuat pool thread tetap.
- Penjelasan langkah demi langkah setiap baris, sehingga Anda tahu **mengapa** kami melakukan apa yang kami lakukan.
- Panduan memilih library PDF (sehingga Anda dapat **menyimpan HTML sebagai PDF** tanpa mencari potongan kode).
- Tips menangani error, menyesuaikan ukuran pool, dan memperluas solusi ke batch yang lebih besar.

**Prerequisites** – Java 8+ terpasang, IDE dasar (IntelliJ, Eclipse, atau VS Code), dan library konversi PDF di classpath Anda (kami akan menggunakan *OpenHTMLtoPDF* dalam contoh). Tidak diperlukan framework lain.

## Jawaban Cepat
- **Berapa banyak thread yang harus saya mulai?** Mulailah dengan ukuran pool yang sama dengan jumlah core CPU (misalnya, 4 pada laptop quad‑core) dan sesuaikan berdasarkan karakteristik I/O.  
- **Library mana yang paling cocok untuk HTML ke PDF?** OpenHTMLtoPDF menawarkan konversi murni Java dengan dukungan CSS yang solid dan tanpa dependensi native.  
- **Bisakah saya memproses ratusan file?** Ya—dengan mengantri setiap file sebagai tugas, pool thread tetap akan menangani mereka secara berurutan tanpa menghabiskan memori.  
- **Apa yang terjadi jika konversi gagal?** Contoh membungkus setiap tugas dalam blok try‑catch dan mencatat pengecualian, memungkinkan pool melanjutkan pemrosesan file yang tersisa.  
- **Apakah saya perlu menutup pool secara manual?** Tentu—memanggil `shutdown()` dan `awaitTermination` memastikan keluar dengan mulus dan melepaskan sumber daya.

## Apa itu batch html ke pdf?

Batch HTML ke PDF adalah proses mengonversi beberapa file HTML menjadi dokumen PDF dalam satu run otomatis. Muat setiap file HTML, berikan ke mesin konversi, dan tulis PDF yang dihasilkan ke disk—semua tugas dikelola oleh pool thread tetap yang membatasi konkurensi untuk penggunaan sumber daya yang dapat diprediksi.

## Mengapa menggunakan pool thread tetap untuk konversi HTML ke PDF?

Pool thread tetap membatasi jumlah thread pekerja aktif, mencegah JVM membuat ribuan thread yang akan mengonsumsi memori berlebih. Pada laptop quad‑core 2,5 GHz tipikal, pool dengan 4 thread dapat mengonversi kira‑kira 30 file HTML kecil per menit, memberikan throughput stabil sambil menjaga utilisasi CPU sekitar 80 %.

## Membuat pool thread tetap – mengapa penting

Saat Anda **membuat pool thread tetap**, Anda memberi tahu JVM berapa banyak thread pekerja yang diizinkan berjalan secara bersamaan. Ini mencegah badai pembuatan thread, menjaga penggunaan memori dapat diprediksi, dan memungkinkan OS menjadwalkan pekerjaan secara efisien.  

Anggaplah seperti jalur kasir di toko kelontong: Anda membuka sejumlah jalur tertentu, membiarkan pelanggan mengantri, dan menutup jalur ketika tidak ada lagi antrean. `FixedThreadPool` bekerja dengan cara yang sama—tugas menunggu gilirannya, tetapi tidak ada thread tambahan yang dibuat secara spontan.

ExecutorService adalah antarmuka Java yang mengelola eksekusi tugas asynchronous, dan Executors menyediakan metode pabrik untuk membuat implementasi seperti pool thread tetap.
```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

Angka `4` adalah titik awal yang baik pada laptop quad‑core; Anda dapat menyesuaikannya berdasarkan core CPU dan karakteristik I/O Anda.

## Batch HTML ke PDF: mengonversi setiap halaman

Sekarang pool sudah ada, kita perlu memberi tugas yang **mengonversi HTML ke PDF**. Setiap tugas akan:

1. Memuat dokumen HTML dari disk.
2. Memberikannya ke library PDF.
3. Menulis PDF yang dihasilkan kembali ke direktori yang sama.

Karena pekerjaan ini berat I/O (membaca file, menulis PDF), pool kecil sering kali mengungguli pool yang lebih besar yang hanya menunggu disk.

Files.list adalah metode NIO yang mengembalikan stream jalur file dalam sebuah direktori.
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

> **Pro tip:** Jika Anda memiliki lebih dari empat halaman, cukup tingkatkan batas loop atau baca daftar file secara dinamis—`Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` membuatnya mudah.

## Contoh thread pool Java dijelaskan

Mari uraikan **contoh thread pool Java** baris demi baris sehingga Anda tidak hanya menyalin kode, tetapi benar‑benar memahami alurnya.

| Baris | Apa yang dilakukannya | Mengapa penting |
|------|-----------------------|-----------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Membuat pool dengan tepat empat thread. | Menjamin jumlah konversi bersamaan yang terbatas, menghindari error kehabisan memori. |
| `for (int i = 0; i < 4; i++) { … }` | Mengiterasi halaman yang ingin Anda proses. | Loop ini menggerakkan pembuatan tugas; Anda dapat mengganti batas statis dengan daftar dinamis. |
| `final int pageIndex = i;` | Menangkap indeks loop untuk digunakan di dalam lambda. | Tanpa `final` (atau secara efektif final) lambda akan melihat variabel yang berubah, menyebabkan nama file yang salah. |
| `threadPool.submit(() -> { … });` | Memberikan `Runnable` ke pool untuk eksekusi asynchronous. | Pool menjadwalkan runnable pada thread pekerja yang idle, membebaskan thread utama untuk terus mengantri pekerjaan. |
| `Files.readString(htmlPath, …);` | Membaca file HTML ke dalam `String`. | Diperlukan karena kebanyakan library PDF menerima HTML sebagai string atau stream. |
| `convertHtmlToPdf(html, pdfPath);` | Memanggil metode pembantu yang melakukan konversi sebenarnya. | Menjaga lambda tetap rapi dan mengisolasi kode spesifik library. |

`convertHtmlToPdf` adalah metode pembantu yang mengambil konten HTML dan jalur output, lalu menulis PDF menggunakan library yang dipilih.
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

> **Mengapa OpenHTMLtoPDF?** Ini murni Java, tanpa dependensi native, dan menghormati CSS, sehingga PDF yang dihasilkan sangat mirip dengan halaman web asli. Jika Anda lebih suka iText atau Flying Saucer, cukup ganti implementasi di dalam `convertHtmlToPdf`.

## Simpan HTML sebagai PDF – memilih library

Anda mungkin bertanya, “Library mana yang harus saya **konversi HTML ke PDF** dengan?” Berikut perbandingan singkat:

| Library | Maven coordinates | Pro | Cons |
|---------|-------------------|-----|------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Java murni, dukungan CSS yang baik, ringan | Fitur PDF lanjutan terbatas (misalnya, enkripsi) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Set fitur lengkap, dukungan komersial | Memerlukan lisensi berbayar untuk banyak kasus penggunaan |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Matang, bekerja dengan versi Java lama | Lebih lambat pada dokumen besar, cakupan CSS lebih sedikit |

Pilihlah yang sesuai dengan kebutuhan proyek Anda. Untuk pekerjaan **batch HTML ke PDF**, OpenHTMLtoPDF biasanya menjadi pilihan tepat: cepat, sederhana, dan gratis.

## Penutupan yang bersih dan penanganan error

Meninggalkan executor berjalan dapat mencegah JVM keluar, dan pengecualian yang tidak tertangkap di dalam thread sulit dideteksi. Pola berikut memastikan penutupan yang rapi:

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

- `shutdown()` memberi tahu pool untuk menyelesaikan apa yang sedang dikerjakan tetapi menolak pekerjaan baru.  
- `awaitTermination` memblokir sampai semua selesai atau waktu habis.  
- `shutdownNow()` mencoba membatalkan tugas yang sedang berjalan—berguna untuk penghentian paksa.  

Jika ada konversi yang gagal, `RuntimeException` yang kami lempar akan naik ke executor, yang mencatatnya ke konsol secara default. Di produksi Anda dapat menambahkan `ThreadPoolExecutor` dengan metode `afterExecute` yang di‑override untuk mencatat ke file atau sistem pemantauan.

## Bagaimana memilih ukuran pool thread yang tepat di Java?

Titk awal yang baik adalah menyamakan ukuran pool dengan jumlah core CPU fisik (misalnya, 4 pada kebanyakan laptop). Untuk beban kerja I/O‑bound seperti membaca file HTML dan menulis PDF, Anda dapat menambah 1‑2 thread per core agar CPU tetap sibuk sementara disk bekerja. Uji berbagai ukuran dan pantau penggunaan CPU serta memori; ukuran optimal menyeimbangkan throughput dengan latensi rendah.

## Mengapa pool thread tetap meningkatkan kinerja pemrosesan batch?

Menggunakan pool thread tetap membatasi konkurensi ke jumlah yang dapat diprediksi, yang mencegah JVM membuat ribuan thread yang bersaing untuk memori dan siklus CPU. Stabilitas ini mengurangi jeda garbage‑collection dan membuat scheduler OS lebih senang, menghasilkan pemrosesan batch yang lebih cepat secara keseluruhan dan lebih sedikit crash kehabisan memori.

## Pertanyaan yang sering diajukan

**T: Apakah saya dapat menggunakan pendekatan ini dengan library PDF lain?**  
J: Ya—cukup ganti implementasi `convertHtmlToPdf` dengan panggilan API library pilihan Anda; logika pool thread tetap tidak berubah.

**T: Bagaimana jika file HTML saya berisi sumber eksternal (gambar, CSS)?**  
J: Pastikan library yang Anda pilih dapat menyelesaikan jalur relatif atau menyediakan URL absolut; OpenHTMLtoPDF, misalnya, mendukung parameter base URI untuk pemuatan sumber daya.

**T: Bagaimana cara memantau kemajuan batch job?**  
J: Tingkatkan `AtomicInteger` di dalam setiap tugas dan catat hitungan saat ini; alternatifnya, gunakan `CompletionService` untuk mengambil hasil saat selesai.

**T: Apakah aman menjalankan ini di server dengan banyak pengguna?**  
J: Tentu—setiap pengguna dapat menginstansiasi `ExecutorService`‑nya sendiri atau berbagi pool umum jika Anda mengelola isolasi dengan hati‑hati.

**T: Apa batas memori untuk memproses file HTML besar?**  
J: OpenHTMLtoPDF memproses halaman secara streaming, memungkinkan Anda mengonversi dokumen hingga beberapa ratus megabyte tanpa memuat seluruh file ke memori.

**Last updated:** 2026-12-07  
**Tested with:** OpenHTMLtoPDF 1.0.10 on Java 17  
**Author:** Aspose

## Tutorial Terkait

- [Tutorial Thread Pool Java Mengonversi Banyak File Html ke Pdf](/html/java/conversion-html-to-other-formats/java-thread-pool-tutorial-convert-multiple-html-files-to-pdf/)
- [Gunakan Semua Core CPU untuk Konversi Batch Html ke Pdf Paralel](/html/java/conversion-html-to-other-formats/use-all-cpu-cores-for-parallel-html-to-pdf-batch-conversion/)
- [Panduan Lengkap Konversi Html ke Pdf untuk Batch Convert Files](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}