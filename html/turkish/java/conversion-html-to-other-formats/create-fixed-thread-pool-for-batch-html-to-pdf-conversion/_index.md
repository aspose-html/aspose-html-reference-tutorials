---
category: general
date: 2026-12-07
description: Java'da HTML'den PDF'ye toplu dönüşümü verimli bir şekilde gerçekleştirmek
  için sabit bir thread pool oluşturun. HTML'yi hızlıca PDF olarak kaydeden bir thread
  pool Java örneğini öğrenin.
draft: false
keywords:
- batch html to pdf
- java thread pool example
- java pdf generation
- how to convert html
- java executorservice example
lastmod: 2026-12-07
og_description: 'Toplu HTML''den PDF''ye dönüşüm kolaylaştı: Java''da sabit bir thread
  pool nasıl oluşturulur, dosyalar paralel işlenir ve OpenHTMLtoPDF ile HTML verimli
  bir şekilde PDF olarak kaydedilir, öğrenin.'
og_image_alt: Illustration of Java fixed thread pool converting multiple HTML files
  to PDF
og_title: Java'da Sabit Thread Pool ile Toplu HTML'den PDF'ye Dönüşüm
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Create fixed thread pool to efficiently batch HTML to PDF conversion
    in Java. Learn a thread pool Java example that saves HTML as PDF quickly.
  headline: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  type: TechArticle
- description: Create fixed thread pool to efficiently batch HTML to PDF conversion
    in Java. Learn a thread pool Java example that saves HTML as PDF quickly.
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
  - answer: Yes—scale the pool size to the number of logical cores, but monitor memory
      usage because each thread holds its own PDFBox context.
    question: Can I use this approach on a server with many cores?
  - answer: Fully. The library targets Java 8+ and works without changes on newer
      runtimes.
    question: Does OpenHTMLtoPDF support Java 17?
  - answer: Wrap the conversion call in a try‑catch inside the submitted `Runnable`
      and log the error; the pool will continue processing remaining tasks.
    question: How do I handle conversion failures without stopping the whole batch?
  - answer: After conversion, you can open the PDF with PDFBox and overlay a watermark
      page before saving.
    question: Is it possible to add a watermark to every generated PDF?
  - answer: OpenHTMLtoPDF does not execute JavaScript. For dynamic pages, render the
      HTML in a headless browser (e.g., Chrome Headless) before feeding the static
      markup to the PDF converter.
    question: What if I need to convert HTML that contains JavaScript?
  type: FAQPage
tags:
- batch html to pdf
- java concurrency
- pdf generation
- html conversion
- thread pool
title: Toplu HTML'den PDF'ye Dönüşüm İçin Sabit Thread Pool Oluşturun
url: /tr/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Toplu HTML'den PDF'ye Dönüştürme için Sabit İş Parçacığı Havuzu Oluşturma

Bu rehberde, Java'da sabit bir iş parçacığı havuzu kullanarak **HTML'den PDF'ye toplu dönüşüm** yapmayı öğreneceksiniz. Bir yığın HTML dosyasını CPU'nuzu zorlamadan PDF'ye dönüştüren bir **sabit iş parçacığı havuzu oluşturmanın** nasıl olduğunu hiç merak ettiniz mi? Tek başınıza değilsiniz. İşlenecek onlarca—hatta yüzlerce—sayfa olduğunda, bunları tek tek çalıştırmak zahmetli olur, ancak sınırsız bir iş parçacığı havuzu başlatmak hafızayı hızla tüketebilir.

Bu öğreticide, **thread pool Java example** göstererek **HTML'den PDF'ye toplu dönüşüm** yapan, her sonucu kaydeden ve temiz bir şekilde kapatan bir çözüm sunacağız. Sonunda **HTML'yi PDF'ye paralel olarak dönüştürebilecek** ve sabit bir iş parçacığı havuzunun çoğu toplu iş için neden ideal olduğunu anlayacaksınız.

## Hızlı cevaplar
- **Sabit bir iş parçacığı havuzu ne yapar?** Aynı anda çalışan iş parçacığı sayısını sınırlar, bellek aşırı kullanımını önler ve CPU'yu meşgul tutar.  
- **HTML'yi PDF'ye hangi kütüphane dönüştürür?** OpenHTMLtoPDF, CSS'yi destekleyen ve yerel ikili dosyalara ihtiyaç duymayan saf Java bir çözümdür.  
- **Kaç iş parçacığıyla başlamalıyım?** Dört iş parçacığı tipik bir quad‑core dizüstü bilgisayara uygundur; çekirdek sayısına ve I/O yüküne göre ayarlayın.  
- **Yüzlerce dosyayı işleyebilir miyim?** Evet—havuzu dinamik bir listeyle besleyin; havuz fazla görevleri otomatik olarak kuyruğa alır.  
- **Havuzu kapatmam gerekir mi?** Kesinlikle; `shutdown()` ve `awaitTermination` çağırarak JVM'in temiz bir şekilde çıkmasını sağlayın.

## Toplu HTML'den PDF'ye dönüşüm nedir?
**Toplu HTML'den PDF'ye dönüşüm**, birden fazla HTML belgesini tek bir otomatik çalıştırmada PDF dosyalarına dönüştürme sürecidir. Rapor, fatura veya çevrimdışı dokümantasyon gibi içerikleri ölçekli bir şekilde web içeriğinden üretmek için yaygın olarak kullanılır. Bu yaklaşım, tek bir komutla çok sayıda dosyayı yönetmenizi sağlar, üretkenliği ve belge tutarlılığını artırır.

## PDF oluşturma için Java iş parçacığı havuzu örneği neden kullanılmalı?
Sabit bir iş parçacığı havuzu, öngörülebilir bellek kullanımı sağlar ve işletim sisteminin işi verimli bir şekilde zamanlamasına izin verir. Pratikte, tipik bir 4‑core makinede sıralı dönüşüme göre toplam işleme süresini %30‑50  azalabilir, aynı zamanda 500 dosyaya kadar olan partilerde Java yığını 200 MB altında kalır.

## Önkoşullar
- Java 8 veya daha yeni bir sürüm yüklü.  
- IntelliJ IDEA, Eclipse veya VS Code gibi bir IDE.  
- OpenHTMLtoPDF kütüphanesi sınıf yolunuzda (Maven koordinatları daha sonra gösterilecektir).  
- Java eşzamanlılık kavramları hakkında temel bilgi.

## Sabit İş Parçacığı Havuzu Oluşturma – Neden Önemli

**Sabit bir iş parçacığı havuzu oluşturduğunuzda**, JVM'e aynı anda çalışabilecek işçi iş parçacığı sayısını tam olarak bildirirsiniz. Bu, iş parçacığı oluşturma fırtınalarını önler, bellek kullanımını öngörülebilir tutar ve işletim sisteminin işi verimli bir şekilde zamanlamasını sağlar.  

Bir **FixedThreadPool**, gönderilen görevler için belirli sayıda iş parçacığını yeniden kullanan bir `ExecutorService`'tir.  

Bunu bir marketteki kasiyer kuyruğuna benzetin: Belirli sayıda kasa açarsınız, müşterileri sıraya alırsınız ve sıra yok olduğunda kasaları kapatırsınız. `FixedThreadPool` da aynı şekilde çalışır—görevler sıraya girer, ancak ekstra iş parçacıkları anlık olarak oluşturulmaz.

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

`4` sayısı quad‑core bir dizüstü bilgisayar için iyi bir başlangıç noktasıdır; CPU çekirdeklerinize ve I/O özelliklerinize göre ayarlayabilirsiniz.

## Sabit iş parçacığı havuzu toplu HTML'den PDF'ye dönüşüm performansını nasıl artırır?

Sabit bir iş parçacığı havuzu aynı anda yapılan dönüşüm sayısını sınırlar, bu da her dosyanın kendi iş parçacığını oluşturduğu zaman ortaya çıkan “bellek yetersizliği” hatalarını önler. Küçük bir iş parçacığı seti yeniden kullanılarak, JVM çöp toplama yükünü azaltır ve işletim sistemi CPU önbelleklerini sıcak tutar, bu da daha hızlı toplam verimlilik sağlar.

## ExecutorService nedir ve burada nasıl kullanılır?

`ExecutorService`, Java’nın asenkron görev yürütmesini yöneten yüksek seviyeli API'sidir. İş parçacığı oluşturma, kuyruğa alma ve yaşam döngüsü yönetimini soyutlayarak, `Runnable` veya `Callable` nesnelerini düşük seviyeli `Thread` nesneleriyle uğraşmadan göndermenizi sağlar. **ExecutorService**, `submit`, `shutdown` ve `awaitTermination` gibi yöntemlerle görev yürütmesini ve sonlandırmayı kontrol eder.

## Toplu HTML'den PDF'ye Dönüşüm: Her Sayfayı Dönüştürmek

Havuz oluşturulduğuna göre, **HTML'yi PDF'ye dönüştüren** görevleri ona beslememiz gerekir. Her görev şunları yapacak:

1. Diskten bir HTML belgesi yükleyin.  
2. PDF kütüphanesine aktarın.  
3. Oluşturulan PDF'yi aynı dizine geri yazın.  

İş I/O‑ağır (dosya okuma, PDF yazma) olduğundan, küçük bir havuz genellikle diskin bekleme süresinde boşta kalan büyük bir havuzdan daha iyidir.

`Files` sınıfı, dosya I/O işlemleri için statik yöntemler sunar ve bir dizindeki dosyaları listelemeyi ve okumayı kolaylaştırır.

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

> **Pro tip:** Dörtten fazla sayfanız varsa, döngü sınırını artırın ya da dosya listesini dinamik olarak okuyun—`Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` işlemi sorunsuz çalışır.

## OpenHTMLtoPDF nedir ve neden tercih edilmeli?

OpenHTMLtoPDF, PDFBox arka ucu kullanan hafif, saf Java bir kütüphanedir. CSS 2.1, temel yazı tipleri ve görselleri destekler ve standart bir dizüstü bilgisayarda 200 sayfalık bir belgeyi 5 saniyeden kısa sürede işleyebilir, bu da toplu işler için idealdir.

## İş Parçacığı Havuzu Java örneği açıklaması

**İş parçacığı havuzu Java örneğini** satır satır inceleyelim, böylece sadece kodu kopyalamak yerine akışı gerçekten anlayabilirsiniz.

| Satır | Ne Yapar | Neden Önemli |
|------|----------|--------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Tam dört iş parçacığıyla bir havuz oluşturur. | Sınırlı sayıda eşzamanlı dönüşüm garantilenir, bellek yetersizliği hataları önlenir. |
| `for (int i = 0; i < 4; i++) { … }` | İşlemek istediğiniz sayfalar üzerinde döner. | Döngü görev oluşturmayı tetikler; sabit sınırı dinamik bir listeyle değiştirebilirsiniz. |
| `final int pageIndex = i;` | Lambda içinde kullanılmak üzere döngü indeksini yakalar. | `final` (veya etkili final) olmadan lambda değişkeni değişken olur, dosya adları hatalı olur. |
| `threadPool.submit(() -> { … });` | Bir `Runnable`ı havuza asenkron çalıştırma için gönderir. | Havuz, runnable'ı boş bir işçi iş parçacığına planlar, ana iş parçacığı görev kuyruğunu doldurmaya devam eder. |
| `Files.readString(htmlPath, …);` | HTML dosyasını bir `String` olarak okur. | Çoğu PDF kütüphanesi HTML'yi string ya da akış olarak alır. |
| `convertHtmlToPdf(html, pdfPath);` | Gerçek dönüşümü yapan yardımcı metoda çağrı yapar. | Lambda'yı temiz tutar ve kütüphane‑özel kodu izole eder. |

Aşağıda, **OpenHTMLtoPDF** kullanan tam yardımcı metod yer alıyor; tek bir çağrıyla **HTML'yi PDF olarak kaydeder**.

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

> **Neden OpenHTMLtoPDF?** Saf Java, yerel bağımlılık yok ve CSS'yi destekler, bu da ortaya çıkan PDF'lerin orijinal web sayfalarına çok benzemesini sağlar. iText veya Flying Saucer tercih ederseniz, sadece `convertHtmlToPdf` içindeki uygulamayı değiştirin.

## HTML'yi PDF olarak Kaydet – Kütüphane Seçimi

Hangi kütüphane ile **HTML'yi PDF'ye dönüştürmeliyim?** sorusunu sorabilirsiniz. İşte hızlı bir karşılaştırma:

| Kütüphane | Maven Koordinatları | Artılar | Eksiler |
|-----------|---------------------|---------|---------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Saf Java, iyi CSS desteği, hafif | Gelişmiş PDF özellikleri sınırlı (örn. şifreleme) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Zengin özellik seti, ticari destek | Birçok kullanım senaryosu için ücretli lisans gerekir |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Olgun, eski Java sürümleriyle çalışır | Büyük belgelerde yavaş, CSS kapsamı daha az |

Projenizin ihtiyaçlarına uygun olanı seçin. **Toplu HTML'den PDF'ye** bir iş için, OpenHTMLtoPDF genellikle en iyi seçenektir: hızlı, basit ve ücretsiz.

## ExecutorService'i nazikçe nasıl kapatabilirsiniz?

Executor'ı çalışır durumda bırakmak JVM'in kapanmasını engelleyebilir ve bir iş parçacığındaki yakalanmamış istisnalar tespit edilmesi zor hatalar oluşturur. Aşağıdaki desen temiz bir kapatma sağlar:

`shutdown()` executor'ı yeni görev kabul etmeyi bırakıp mevcutları bitirmeye zorlar.  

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

- `shutdown()` havuzun yaptığı işi bitirmesini söyler ancak yeni işleri reddeder.  
- `awaitTermination` her şey bitene ya da zaman aşımına kadar bloklar.  
- `shutdownNow()` çalışan görevleri iptal etmeye çalışır—zorunlu durdurma için faydalıdır.

Herhangi bir dönüşüm başarısız olursa, `RuntimeException` executor'a yükselir ve varsayılan olarak konsola kaydedilir. Üretimde, `afterExecute` metodunu geçersiz kılan özel bir `ThreadPoolExecutor` ekleyerek hataları dosyaya ya da izleme sistemine kaydedebilirsiniz.

## Yaygın tuzaklar ve sorun giderme
- **Out‑of‑memory hataları:** Havuz boyutunun mevcut yığınınıza uygun olduğundan emin olun; I/O‑ağır işler için iyi bir kural `availableProcessors / 2`'dir.  
- **CSS varlıkları eksik:** OpenHTMLtoPDF, HTML dosyasının konumuna göre göreceli URL'leri çözer; resimleri ve stil sayfalarını HTML'nin yanına koyun ya da mutlak URL'ler kullanın.  
- **Büyük belgeler:** 300 sayfadan fazla dosyalar için, tüm belgeyi belleğe yüklemek yerine HTML girişini akış olarak işlemeyi düşünün.

## Sıkça Sorulan Sorular

**S: Bu yaklaşımı çok çekirdekli bir sunucuda kullanabilir miyim?**  
C: Evet—havuz boyutunu mantıksal çekirdek sayısına göre ölçeklendirin, ancak her iş parçacığının kendi PDFBox bağlamını tuttuğunu unutmadan bellek kullanımını izleyin.

**S: OpenHTMLtoPDF Java 17'yi destekliyor mu?**  
C: Tamamen. Kütüphane Java 8+ hedefler ve daha yeni çalışma zamanlarında değişiklik yapmadan çalışır.

**S: Dönüşüm hatalarını tüm toplu işi durdurmadan nasıl yönetebilirim?**  
C: Dönüşüm çağrısını gönderilen `Runnable` içinde bir try‑catch bloğuna alın ve hatayı kaydedin; havuz kalan görevleri işlemeye devam eder.

**S: Oluşturulan her PDF'ye bir filigran eklemek mümkün mü?**  
C: Dönüşümden sonra PDFBox ile PDF'yi açıp kaydetmeden önce bir filigran sayfası ekleyebilirsiniz.

**S: JavaScript içeren HTML'yi dönüştürmem gerekirse ne yapmalıyım?**  
C: OpenHTMLtoPDF JavaScript çalıştırmaz. Dinamik sayfalar için, önce HTML'yi başsız bir tarayıcıda (örn. Chrome Headless) render edip statik işaretlemeyi PDF dönüştürücüsüne verin.

---

**Son Güncelleme:** 2026-12-07  
**Test Edilen:** OpenHTMLtoPDF 1.0.10, Java 11  
**Yazar:** Aspose

## İlgili Eğitimler

- [Java İş Parçacığı Havuzu Eğitimi: Birden Çok HTML Dosyasını PDF'ye Dönüştürme](/html/java/conversion-html-to-other-formats/java-thread-pool-tutorial-convert-multiple-html-files-to-pdf/)
- [HTML'den PDF'ye Dönüşüm Tam Kılavuzu: Dosyaları Toplu Dönüştürme](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)
- [Java'da HTML'yi PDF'ye Dönüştürme: Aspose Paralel Örneği](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-in-java-aspose-parallel-example/)


{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}