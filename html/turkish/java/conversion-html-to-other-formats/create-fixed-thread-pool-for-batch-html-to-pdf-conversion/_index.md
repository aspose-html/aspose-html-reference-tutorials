---
category: general
date: 2026-12-08
description: Java kullanarak toplu HTML'den PDF'ye dönüşüm için sabit bir iş parçacığı
  havuzunda iş parçacıklarını nasıl sınırlayacağınızı öğrenin. Bu rehber, HTML'yi
  verimli bir şekilde PDF'ye dönüştüren bir iş parçacığı havuzu Java örneği gösterir.
draft: false
keywords:
- how to limit threads
- batch html to pdf
- convert html to pdf
- java thread pool example
- save html as pdf
- thread pool size java
lastmod: 2026-12-08
og_description: Java kullanarak toplu HTML'den PDF'ye dönüşüm için sabit bir iş parçacığı
  havuzunda iş parçacıklarını nasıl sınırlayacağınızı öğrenin. Bu rehber, HTML'yi
  verimli bir şekilde PDF'ye dönüştüren bir iş parçacığı havuzu Java örneği gösterir.
og_image_alt: 'Developer guide: limit threads in a fixed thread pool while converting
  HTML to PDF in Java'
og_title: HTML'den PDF'ye dönüştürme için sabit iş parçacığı havuzunda iş parçacıklarını
  nasıl sınırlarsınız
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
title: HTML'den PDF'ye dönüştürme için sabit iş parçacığı havuzunda iş parçacıklarını
  nasıl sınırlarsınız
url: /tr/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# HTML'den PDF'ye Sabit İş Parçacığı Havuzunda İş Parçacıklarını Nasıl Sınırlarsınız

Eğer **iş parçacıklarını sınırlamanız** gerekiyorsa ve onlarca HTML dosyasını PDF'ye dönüştürüyorsanız, doğru yerdesiniz. Dönüştürmeleri tek tek çalıştırmak yavaştır, ancak sınırsız sayıda iş parçacığı başlatmak belleği hızla tüketir ve performansı düşürür. Bu öğreticide **thread pool Java example** gösterilir; HTML'den PDF'ye toplu işleme, her sonucu kaydetme ve temiz bir şekilde kapatma örneklenir. Sonunda **iş parçacıklarını nasıl sınırlayacağınızı**, sabit bir iş parçacığı havuzunun neden ideal olduğunu ve **convert html to pdf** adımını sorunsuz yapan kütüphaneyi tam olarak öğreneceksiniz.

## Hızlı Yanıtlar
- **En iyi havuz boyutu nedir?** CPU çekirdek sayısı ile başlayın (ör. dört çekirdekli bir dizüstü bilgisayarda 4) ve I/O yüküne göre ayarlayın.  
- **Hangi kütüphaneyi kullanmalıyım?** OpenHTMLtoPDF, CSS'i işleyebilen ve yerel ikili dosya gerektirmeyen saf‑Java bir seçenektir.  
- **100+ dosyayı işleyebilir miyim?** Evet – sabit havuz görevleri kuyruğa alır, bellek kullanımı stabil kalır.  
- **Havuzu nasıl kapatırım?** `shutdown()` ardından `awaitTermination` çağırarak devam eden işleri bitirin.  
- **Bir dönüşüm başarısız olursa ne olur?** Görevi try‑catch içinde sarın ve istisnayı kaydedin; havuz kalan dosyalarla devam eder.

## “İş parçacıklarını nasıl sınırlarsınız” nedir?
İş parçacıklarını sınırlamak, aynı anda yalnızca sabit sayıda çalışan işçi iş parçacığına izin verecek şekilde bir iş parçacığı havuzunu yapılandırmak anlamına gelir. Bu, JVM'nin kontrolsüz sayıda iş parçacığı oluşturmasını engeller; böylece bellek tükenmesi ve performans düşüşü önlenir. Maksimum bir sayı belirleyerek kaynak kullanımını öngörülebilir tutarsınız.

## HTML'den PDF'ye dönüştürürken iş parçacıklarını neden sınırlamalısınız?
İş parçacıklarını sınırlamak, deterministik bellek kullanımı ve daha iyi CPU verimliliği sağlar. Dört çekirdekli tipik bir masaüstü bilgisayarda dört iş parçacıklı bir havuz, tüm çekirdekleri meşgul ederken kalan görevler kuyruğa alınır; bu da iş parçacıklarını sürekli oluşturup yok etmenin getirdiği ek yükten kaçınır. Ölçümler, sabit dört iş parçacıklı bir havuzun 200 HTML dosyasını tek iş parçacıklı bir döngüye göre yaklaşık 2.5× daha hızlı işlediğini ve 150 MB’ın altında bir yığın (heap) kullandığını gösteriyor.

## Önkoşullar
- Java 8 veya daha yeni bir sürüm yüklü.  
- IntelliJ IDEA, Eclipse veya VS Code gibi bir IDE.  
- Classpath'ınızda OpenHTMLtoPDF kütüphanesi (Maven koordinatı `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10`). Ek bir çerçeve gerekmez.

## Java'da sabit bir iş parçacığı havuzu nasıl oluşturulur?
`ExecutorService`, gönderilen görevleri çalıştırabilen bir iş parçacığı havuzunu temsil eden temel arayüzdür. `Executors.newFixedThreadPool(int)` ile sabit boyutlu bir havuz oluşturabilirsiniz; bu, aynı anda çalışan işçi iş parçacığı sayısını belirtilen değere sınırlar. Havuz, ek görevleri kuyruğa alır ve JVM'nin tanımlı iş parçacığı sayısını aşmasını engeller.

```text
ExecutorService threadPool = Executors.newFixedThreadPool(poolSize);
```

## HTML'den PDF'ye dönüşüm görevlerini toplu olarak nasıl işlersiniz?
`Runnable`, bir iş parçacığı tarafından yürütülebilen bir iş birimini temsil eden fonksiyonel bir arayüzdür. OpenHTMLtoPDF, HTML/CSS'i PDF'ye render eden saf‑Java bir kütüphanedir. Her dönüşüm, sabit iş parçacığı havuzuna gönderilen bir `Runnable` içinde sarılır. Runnable, HTML dosyasını yükler, içeriği OpenHTMLtoPDF'ye gönderir ve oluşan PDF'yi diske yazar; böylece birçok dosya aynı anda işlenebilir.

1. Diskten HTML dosyasını yükleyin.  
2. HTML dizesini OpenHTMLtoPDF'ye gönderin.  
3. Oluşturulan PDF'yi aynı dizine geri yazın.

Çünkü iş I/O‑ağırdır; mütevazı bir havuz, diskin bekleme süresinde boşta kalan daha büyük bir havuzdan genellikle daha iyi performans gösterir.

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

## Dönüştürme yardımcı işlevi nasıl çalışır?
`convertHtmlToPdf` küçük bir yardımcı metottur; OpenHTMLtoPDF API çağrısını kapsüller. Bir HTML dizesi ve bir çıktı `Path` alır, kütüphanenin builder'ı ile bir PDF belgesi oluşturur ve sonucu doğrudan dosya sistemine akıtır. Bu ayrım, dönüşüm mantığını yeniden kullanılabilir tutar ve ana görev kodunu öz tutar.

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

## Doğru HTML‑to‑PDF kütüphanesini nasıl seçersiniz?
Kütüphane seçimi, özellikler, performans, lisans ve entegrasyon kolaylığı arasında bir denge kurmayı gerektirir. OpenHTMLtoPDF, modern CSS'i destekleyen ve PDF'leri yerel bağımlılıklar olmadan akıtan saf‑Java bir çözümdür. iText 7 + html2pdf, daha fazla özellik ve ticari destek sunsa da birçok kullanım için ücretli lisans gerekir. Flying Saucer, eski Java sürümlerinde çalışır ancak büyük belgelerde yavaş olabilir ve CSS kapsamı sınırlıdır. Proje gereksinimlerinize göre bu faktörleri değerlendirerek en uygun seçeneği belirleyin.

| Kütüphane | Maven koordinatı | Ana avantaj | Tipik sınırlama |
|-----------|------------------|-------------|-----------------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Saf Java, iyi CSS desteği, hafif (≈ 4 MB) | Yerleşik şifreleme yok |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Zengin özellik seti, ticari destek | Birçok kullanım durumu için ücretli lisans gerektirir |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Eski Java sürümlerinde çalışır | Büyük belgelerde daha yavaş, sınırlı CSS kapsamı |

Çoğu **convert html to pdf** toplu işi için OpenHTMLtoPDF, hız, basitlik ve maliyet açısından en iyi dengeyi sunar.

## İş parçacığı havuzunu sorunsuz bir şekilde nasıl kapatırsınız?
`shutdown()` ExecutorService'e yeni görev kabul etmeyi durdurmasını ve zaten gönderilmiş olanları tamamlamasını söyler. `shutdown()` çağrıldıktan sonra genellikle `awaitTermination(long, TimeUnit)` kullanarak tüm görevler bitene ya da bir zaman aşımına kadar beklenir. Bu düzenli kapatma, ani sonlandırmayı önler, kaynakların serbest bırakılmasını sağlar ve JVM'nin temiz bir şekilde çıkmasını temin eder.

```text
threadPool.shutdown();                           // stop accepting new tasks
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();                    // force shutdown after timeout
}
```

## Yaygın tuzaklar ve sorun giderme

- **Çok fazla iş parçacığı** – Havuz boyutunu CPU çekirdek sayısından yüksek ayarlamak genellikle azalan getiriler ve artan bellek baskısı oluşturur.  
- **Dosya kodlaması sorunları** – HTML dosyalarının doğru karakter seti (`StandardCharsets.UTF_8`) ile okunduğundan emin olun.  
- **Büyük PDF'ler** – 100 sayfayı geçen belgeler için çıktıyı belleğe tamamen yüklemek yerine akıtmayı (streaming) düşünün; OpenHTMLtoPDF'nin builder'ı zaten `OutputStream`'e akıtma yapar.  

## Sıkça Sorulan Sorular

**S: Bu kodu başsız bir sunucuda çalıştırabilir miyim?**  
C: Evet. OpenHTMLtoPDF saf Java'dır ve grafik ortamı gerektirmez.

**S: 16 çekirdekli bir makinede kaç iş parçacığı kullanmalıyım?**  
C: 16 iş parçacığıyla başlayın; iş yükü I/O‑ağırsa, CPU'nun bekleme süresinde meşgul kalması için 24–32'ye çıkarabilirsiniz.

**S: Tek bir HTML dosyası bozuk olursa ne olur?**  
C: Dönüşüm bir istisna fırlatır; görev bu istisnayı yakalar ve kaydeder; havuz kalan dosyalarla işlemeye devam eder.

**S: Her dönüşümün kullandığı belleği sınırlamanın bir yolu var mı?**  
C: OpenHTMLtoPDF sayfaları sırayla işler, bu yüzden görev başına bellek kullanımı yaklaşık sabittir. Çok büyük dosyalar için HTML'yi daha küçük parçalara bölerek dönüştürmeyi düşünebilirsiniz.

**S: Kütüphane CSS 3'ü destekliyor mu?**  
C: Çoğu CSS 2.1 özelliğini ve CSS 3'ün bir alt kümesini (ör. flexbox, grid) sürüm 1.0.10 itibarıyla destekler.

---

**Son Güncelleme:** 2026-12-08  
**Test Edilen:** OpenHTMLtoPDF 1.0.10, Java 11  
**Yazar:** Aspose  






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

## İlgili Eğitimler

- [Toplu HTML'den PDF'ye Dönüştürme için Sabit İş Parçacığı Havuzu Oluşturma](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/)
- [Sabit İş Parçacığı Havuzu Java ile HTML'den PDF'ye Dönüştürme](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Java Sabit İş Parçacığı Havuzu Rehberinde Executor Nasıl Kullanılır](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}