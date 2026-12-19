---
category: general
date: 2026-12-19
description: Pelajari cara memuat file HTML dan menjalankan JavaScript di Java, mengeksekusi
  kode setelah halaman siap dengan penundaan sederhana.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: id
lastmod: 2026-12-19
og_description: Muat file HTML dan jalankan JavaScript di Java dengan panduan ini.
  Jalankan kode setelah halaman dimuat menggunakan HtmlUnit dan setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Muat file HTML dan jalankan JavaScript di Java – panduan langkah demi langkah
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to load an HTML file and run JavaScript in Java, executing
    code after the page is ready with a simple delay.
  headline: How to load an HTML file and run JavaScript in Java
  type: TechArticle
tags:
- HTML parsing
- Java
- JavaScript integration
title: Cara memuat file HTML dan menjalankan JavaScript di Java
url: /id/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara memuat file HTML dan menjalankan JavaScript di Java

Jika Anda perlu **memuat file HTML** dan menjalankan skrip setelah halaman selesai dimuat, panduan ini menunjukkan secara tepat cara melakukannya di Java. Anda akan melihat contoh lengkap yang dapat dijalankan yang memuat dokumen HTML lokal, menjadwalkan potongan JavaScript, dan mencetak konfirmasi setelah skrip dijalankan.

Menjalankan kode setelah halaman dimuat adalah kebutuhan umum ketika Anda menyematkan browser headless atau perlu meng-scrape konten dinamis. Pada langkah-langkah di bawah ini kami juga membahas cara **menjalankan kode setelah halaman** dirender, cara **mengeksekusi saat dokumen siap**, dan cara **menjalankan JavaScript di Java** dengan teknik **penundaan eksekusi skrip Java** yang dapat dikonfigurasi.

## Apa yang akan Anda capai

- Memuat file HTML lokal menggunakan pustaka HtmlUnit.
- Menggunakan `setTimeout` untuk **menunda eksekusi skrip Java** hingga DOM siap.
- Mencetak pesan dari blok JavaScript ke konsol Java.
- Memahami pendekatan alternatif dan jebakan umum.

## Prasyarat

- JDK 17 atau yang lebih baru terpasang.
- Pengetahuan dasar tentang Java dan Maven (atau Gradle) untuk manajemen dependensi.
- File HTML sederhana bernama `dynamic.html` ditempatkan di folder yang dapat Anda referensikan (misalnya, `src/main/resources`).

---

## Langkah 1: Tambahkan HtmlUnit ke proyek Anda

HtmlUnit menyediakan browser headless yang sepenuhnya mendukung JavaScript. Tambahkan dependensi Maven berikut (atau entri Gradle yang setara) ke proyek Anda:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Pro tip:** Gunakan versi stabil terbaru dari HtmlUnit untuk mendapatkan manfaat dari perbaikan keamanan dan dukungan JavaScript yang lebih baik.

## Langkah 2: Muat file HTML

Buat kelas Java dengan metode `main`. Langkah pertama adalah **memuat file HTML** ke dalam objek `HtmlPage`. HtmlUnit memperlakukan file tersebut sebagai halaman web biasa, sehingga semua skrip di dalamnya tersedia untuk dieksekusi.

```java
import com.gargoylesoftware.htmlunit.*;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
import java.io.File;

public class HtmlLoader {
    public static void main(String[] args) {
        // Initialize the WebClient with JavaScript enabled
        try (WebClient webClient = new WebClient(BrowserVersion.CHROME)) {
            webClient.getOptions().setJavaScriptEnabled(true);
            webClient.getOptions().setThrowExceptionOnScriptError(false);

            // Step 2: Load the HTML file from the local file system
            File htmlFile = new File("src/main/resources/dynamic.html");
            String url = htmlFile.toURI().toURL().toString();
            HtmlPage page = webClient.getPage(url);

            // Wait for background JavaScript (e.g., AJAX) to finish
            webClient.waitForBackgroundJavaScriptStartingBefore(1000);
```

`WebClient` berfungsi seperti browser, dan `getPage` **memuat file HTML** sambil secara otomatis mem-parsing DOM.

## Langkah 3: Jadwalkan skrip untuk dijalankan setelah halaman siap

Untuk **menjalankan kode setelah halaman** dimuat, kita menggunakan fungsi `window.setTimeout` milik browser. Ini meniru pola klasik “eksekusi saat dokumen siap” yang digunakan dalam pengembangan web.

```java
            // Step 3: Run JavaScript after the document is ready
            String script = """
                // Your JavaScript code goes here
                console.log('Page loaded – script executed.');
                // Communicate back to Java via a custom alert
                alert('JavaScript has finished.');
                """;

            // Schedule the script with a zero‑delay (runs after current call stack)
            page.getEnclosingWindow().setTimeout(script, 0);

            // Allow the scheduled script to run
            webClient.waitForBackgroundJavaScript(1000);
```

**Mengapa menggunakan `setTimeout`?**  
`setTimeout` dengan penundaan `0` memindahkan callback ke akhir antrian peristiwa JavaScript, memastikan DOM sepenuhnya terbentuk. Ini adalah cara paling dapat diandalkan untuk **mengeksekusi saat dokumen siap** dalam lingkungan headless.

## Langkah 4: Tangkap hasil di Java

HtmlUnit meneruskan panggilan `alert` ke `AlertHandler` Java. Dengan memasang handler khusus, Anda dapat menangkap pesan yang dicetak dari blok JavaScript.

```java
            // Step 4: Capture JavaScript alerts in Java
            webClient.setAlertHandler((page1, message) ->
                System.out.println("Alert from JavaScript: " + message)
            );

            // Give the alert a moment to fire
            Thread.sleep(500);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

Saat Anda menjalankan program, Anda harus melihat:

```
Alert from JavaScript: JavaScript has finished.
```

Pesan di konsol mengonfirmasi bahwa langkah **menjalankan JavaScript di Java** berhasil, dan skrip dijalankan **setelah halaman** selesai dimuat.

## Alternatif: Menggunakan JavaFX WebView untuk skrip berbasis UI

Jika Anda memerlukan browser grafis alih-alih headless, `WebView` JavaFX juga mendukung callback `setOnSucceeded` yang memungkinkan Anda **menjalankan kode setelah halaman** dirender. Prinsipnya sama—dengarkan peristiwa `Worker.State.SUCCEEDED` lalu sisipkan JavaScript dengan `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

Pendekatan ini berguna ketika Anda memerlukan verifikasi visual atau interaksi pengguna.

## Kasus tepi dan jebakan umum

| Situasi | Hal yang perlu diwaspadai | Perbaikan yang disarankan |
|-----------|-------------------|-----------------|
| **JavaScript dinonaktifkan** | HtmlUnit secara default mengaktifkan JavaScript, tetapi `WebClient` khusus dapat mematikannya. | Pastikan `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Penundaan skrip besar** | Menggunakan timeout yang besar (misalnya, `setTimeout(..., 5000)`) dapat membuat pengujian tidak stabil. | Pertahankan penundaan seminimal mungkin; bergantung pada `waitForBackgroundJavaScript` untuk sinkronisasi. |
| **File tidak ditemukan** | Path relatif mungkin berbeda antara IDE dan command line. | Gunakan `File.toURI().toURL()` seperti yang ditunjukkan untuk menghasilkan URL `file:` absolut. |
| **Penekanan alert** | HtmlUnit dapat menelan alert jika tidak ada handler yang diatur. | Daftarkan `AlertHandler` sebelum memuat halaman. |

## Contoh lengkap yang dapat dijalankan

Berikut adalah kelas Java lengkap yang dapat Anda salin ke proyek Maven. Ini mencakup semua impor, catatan dependensi HtmlUnit, dan langkah-langkah yang dijelaskan di atas.

```java
package com.example.htmlloader;

import com.gargoylesoftware.htmlunit.*;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
import java.io.File;

/**
 * Demonstrates how to load an HTML file and run JavaScript in Java.
 * The script is scheduled with setTimeout to ensure it runs after the document is ready.
 */
public class HtmlLoader {
    public static void main(String[] args) {
        // Create a WebClient that simulates Chrome
        try (WebClient webClient = new WebClient(BrowserVersion.CHROME)) {
            // Enable JavaScript and disable CSS for speed
            webClient.getOptions().setJavaScriptEnabled(true);
            webClient.getOptions().setCssEnabled(false);
            webClient.getOptions().setThrowExceptionOnScriptError(false);

            // Register an alert handler to capture JavaScript alerts
            webClient.setAlertHandler((page, message) ->
                System.out.println("Alert from JavaScript: " + message)
            );

            // Load the local HTML file
            File htmlFile = new File("src/main/resources/dynamic.html");
            String url = htmlFile.toURI().toURL().toString();
            HtmlPage page = webClient.getPage(url);

            // Wait for any background JavaScript (e.g., timers) to start
            webClient.waitForBackgroundJavaScriptStartingBefore(1000);

            // JavaScript to be executed


## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik yang terkait erat yang membangun pada teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan menjelajahi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Eksekusi JavaScript di Java – Jalankan JS dari HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Jalankan JavaScript di Java dan Perbarui HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Render HTML di Java – Panduan Lengkap Menunggu Muat Halaman & Query Selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}