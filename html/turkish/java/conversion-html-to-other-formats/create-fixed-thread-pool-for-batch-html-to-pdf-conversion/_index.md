---
category: general
date: 2026-12-07
description: Java'da sabit iş parçacığı havuzu ile HTML'den PDF'ye dönüşümünü verimli
  bir şekilde toplu işleme nasıl yapılacağını öğrenin. Bu rehber, tam bir örnek, library
  karşılaştırması ve best‑practice tips sunar.
draft: false
keywords:
- batch html to pdf
- thread pool java example
- save html as pdf
- java fixed thread pool
- create fixed thread pool
lastmod: 2026-12-07
og_description: Java'da sabit iş parçacığı havuzu kullanarak HTML'den PDF'ye dönüşümünü
  verimli bir şekilde toplu işleme nasıl yapılacağını öğrenin. Rehber, tam bir örnek,
  library karşılaştırması ve performance tips içerir.
og_image_alt: Developer guide showing Java code that creates a fixed thread pool to
  convert HTML files into PDFs
og_title: Java'da sabit iş parçacığı havuzu ile HTML'den PDF'ye toplu işleme nasıl
  yapılır
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to batch HTML to PDF conversion efficiently with a fixed
    thread pool in Java. This guide provides a complete example, library comparison,
    and best‑practice tips.
  headline: How to batch HTML with a fixed thread pool in Java
  type: TechArticle
- description: Learn how to batch HTML to PDF conversion efficiently with a fixed
    thread pool in Java. This guide provides a complete example, library comparison,
    and best‑practice tips.
  name: How to batch HTML with a fixed thread pool in Java
  steps:
  - name: Load an HTML document from disk.
    text: Load an HTML document from disk.
  - name: Hand it off to the PDF library.
    text: Hand it off to the PDF library.
  - name: Write the resulting PDF back to the same directory.
    text: Write the resulting PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes. Scale the pool size to match the number of physical cores or a fraction
      thereof (e.g., `cores * 0.75`) to leave headroom for I/O.
    question: Can I use this approach on a server with dozens of cores?
  - answer: Absolutely. The library is compiled for Java 8+, so it runs on Java 17
      without changes.
    question: Does OpenHTMLtoPDF support Java 17?
  - answer: Use OpenHTMLtoPDF’s `PdfRendererBuilder` to inject a common HTML fragment
      (containing header/footer markup) before rendering each document.
    question: How do I add a header or footer to every PDF?
  - answer: Wrap the conversion call in a try‑catch block, log the error, and let
      the thread continue processing the remaining files. The executor will not terminate
      because of one failure.
    question: What if a single HTML file fails to convert?
  - answer: Submit `Callable` tasks that return a status object, then collect the
      `Future`s and poll `isDone()` or use a `CompletionService` to retrieve results
      as they finish.
    question: Is there a way to monitor the progress of the batch job?
  type: FAQPage
tags:
- batch html to pdf
- Java concurrency
- PDF generation
- OpenHTMLtoPDF
- thread pool
title: Java'da sabit iş parçacığı havuzu ile HTML toplu işleme nasıl yapılır
url: /tr/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Java'da Sabit İş Parçacığı Havuzu ile HTML'yi PDF'ye Toplu İşleme

CPU'nuzu boğmadan bir yığın HTML dosyasını PDF'ye dönüştüren **create fixed thread pool** hiç merak ettiniz mi? Tek başınıza değilsiniz. İşlenecek onlarca—hatta yüzlerce—sayfa olduğunda, bunları tek tek çalıştırmak zahmetli, ancak sınırsız bir iş parçacığı havuzu başlatmak belleği hızla tüketebilir.  

Bu öğreticide, **thread pool Java example** göstererek bu ikilemi çözeceğiz; **batch HTML to PDF**, her sonucu kaydedecek ve temiz bir şekilde kapatacak. Sonunda **convert HTML to PDF**'yi paralel olarak yapabilecek ve sabit bir iş parçacığı havuzunun çoğu toplu iş için neden ideal olduğunu anlayacaksınız.

## Hızlı cevaplar
- **What is the main benefit of a fixed thread pool?** Aynı anda çalışan iş parçacığı sayısını sınırlar, bellek taşmalarını önlerken CPU kullanımını yüksek tutar.  
- **Which library works best for HTML‑to‑PDF conversion in Java?** OpenHTMLtoPDF, iyi CSS desteği ve yerel bağımlılıkları olmayan saf Java dönüşümü sunar.  
- **How many threads should I start with?** Genel bir kural, fiziksel CPU çekirdek sayısıdır; dört çekirdekli bir dizüstü bilgisayar için 4 iş parçacığıyla başlayın.  
- **Do I need a commercial license?** OpenHTMLtoPDF açık kaynaklıdır (Apache 2.0), bu yüzden ticari projelerde özgürce kullanabilirsiniz.  
- **Can I scale this to thousands of files?** Evet—havuzu dinamik bir dosya listesiyle besleyin; yürütücü fazla işleri otomatik olarak kuyruğa alır.

## Ne kazanacaksınız
- Sabit bir iş parçacığı havuzu oluşturan tam, çalıştırılabilir bir Java programı.
- Her satırın adım adım açıklaması, böylece **why** yaptığımızı bilirsiniz.
- PDF kütüphanesi seçimi konusunda rehberlik (kod parçacıkları aramadan **save HTML as PDF** yapabilmeniz için).
- Hataları ele alma, havuz boyutunu ayarlama ve çözümü daha büyük toplulara genişletme ipuçları.

**Prerequisites** – Java 8+ yüklü, temel bir IDE (IntelliJ, Eclipse veya VS Code) ve sınıf yolunuzda bir PDF dönüşüm kütüphanesi (örnekte *OpenHTMLtoPDF* kullanacağız). Başka bir çerçeveye gerek yok.

## Sabit bir iş parçacığı havuzu performansı nasıl artırır?
Sabit bir iş parçacığı havuzu aynı anda çalışan görev sayısını sınırlar, bu da JVM'nin CPU ve bellek için yarışacak binlerce iş parçacığı oluşturmasını önler. Sınırlı bir işçi iş parçacığı seti yeniden kullanılarak öngörülebilir gecikme, daha düşük çöp toplama baskısı ve çok çekirdekli sistemlerde daha iyi genel verim elde edilir.

## Sabit iş parçacığı havuzu oluşturma – neden önemli

When you **create fixed thread pool**, JVM'ye aynı anda çalışmasına izin verilen işçi iş parçacığı sayısını tam olarak söylersiniz. Bu, iş parçacığı oluşturma fırtınalarını önler, bellek kullanımını öngörülebilir tutar ve işletim sisteminin işi verimli bir şekilde zamanlamasını sağlar.  

Bunu bir marketteki kasaları açmak gibi düşünün: belirli sayıda kasayı açarsınız, müşterileri sıraya alırsınız ve sıra yok olduğunda kasaları kapatırsınız. `FixedThreadPool` da aynı şekilde çalışır—görevler sıralarını bekler, ancak ekstra iş parçacıkları anında oluşturulmaz.

`ExecutorService` Java'da asenkron görevleri gönderme, zamanlama ve yönetme metodları sağlayan bir arayüzdür.  
`Executors.newFixedThreadPool(int n)` tam olarak *n* işçi iş parçacığını koruyan bir uygulama döndürür.

`4` sayısı dört çekirdekli bir dizüstü bilgisayar için iyi bir başlangıçtır; CPU çekirdekleriniz ve I/O özelliklerine göre ayarlayabilirsiniz.

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

## HTML'yi PDF'ye Toplu İşleme: Her sayfayı dönüştürme

Artık havuz mevcut, ona **convert HTML to PDF** görevleri vermemiz gerekiyor. Her görev şunları yapacak:

1. Diskten bir HTML belgesi yükleyin.  
2. PDF kütüphanesine teslim edin.  
3. Oluşan PDF'yi aynı dizine geri yazın.

Çünkü iş I/O ağırlıklı (dosya okuma, PDF yazma), küçük bir havuz genellikle diskin beklemesinde duran daha büyük bir havuzdan daha iyi performans gösterir.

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

> **Pro ipucu:** Dört sayfadan fazlasına sahipseniz, döngü sınırını artırın veya dosya listesini dinamik olarak okuyun—`Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` bunu zahmetsiz hâle getirir.

## Doğru HTML‑to‑PDF kütüphanesini nasıl seçersiniz?

OpenHTMLtoPDF hafif, saf Java çözümüdür ve CSS 3, web fontları ve SVG'yi destekler. Belgeleri **200 MB**'a kadar işleyebilir ve tipik olarak iki sayfalık bir HTML dosyasını modern bir dizüstü bilgisayarda **200 ms**'nin altında dönüştürür. Ayrıca çoğu CSS 3 özelliğine saygı gösterir, gömülü fontları işler ve orijinal düzeni koruyan PDF'ler üretir. PDF/A uyumluluğu, şifreleme veya dijital imzalar gerekiyorsa iText 7 + html2pdf (ticari) veya Flying Saucer (eski ama stabil) düşünün. Fonksiyonel ve lisans gereksinimlerinize uyan kütüphaneyi seçin; çoğu toplu iş için OpenHTMLtoPDF hız, basitlik ve açık kaynak lisansı açısından en iyi dengeyi sunar.

## Thread pool Java örneği açıklaması

Satır satır **thread pool Java example**'ı inceleyelim, böylece sadece kodu kopyalamak yerine akışı gerçekten anlayacaksınız.

| Line | What it does | Why it’s important |
|------|--------------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Tam olarak dört iş parçacığıyla bir havuz oluşturur. | Sınırlı sayıda eşzamanlı dönüşüm garantiler, bellek yetersizliği hatalarını önler. |
| `for (int i = 0; i < 4; i++) { … }` | İşlemek istediğiniz sayfalar üzerinde döner. | Döngü görev oluşturmayı yönlendirir; sabit sınırı dinamik bir listeyle değiştirebilirsiniz. |
| `final int pageIndex = i;` | Lambda içinde kullanılmak üzere döngü indeksini yakalar. | `final` (veya etkili final) olmadan lambda değişen bir değişken görür, bu da yanlış dosya adlarına yol açar. |
| `threadPool.submit(() -> { … });` | Havuzun asenkron yürütmesi için bir `Runnable` verir. | Havuz, boşta bir işçi iş parçacığına runnable'ı zamanlar, ana iş parçacığını işi kuyruğa eklemeye devam etmesi için serbest bırakır. |
| `Files.readString(htmlPath, …);` | HTML dosyasını bir `String`'e okur. | Çünkü çoğu PDF kütüphanesi HTML'yi bir string veya akış olarak kabul eder. |
| `convertHtmlToPdf(html, pdfPath);` | Gerçek dönüşümü yapan yardımcı bir metodu çağırır. | Lambda'yı düzenli tutar ve kütüphane‑özel kodu izole eder. |

Aşağıda **OpenHTMLtoPDF** kullanan tam yardımcı metod bulunmaktadır; tek bir çağrı ile **save HTML as PDF** yapan hafif bir kütüphane.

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

> **Neden OpenHTMLtoPDF?** Saf Java'dır, yerel bağımlılıkları yoktur ve CSS'ye saygı gösterir, bu da ortaya çıkan PDF'lerin orijinal web sayfalarına çok benzemesini sağlar. iText veya Flying Saucer tercih ederseniz, `convertHtmlToPdf` içindeki uygulamayı değiştirmeniz yeterlidir.

## Yürütücüyü nazikçe nasıl kapatır ve hataları nasıl ele alırız?

Temiz bir kapatma, JVM'nin takılmasını önler ve devam eden dönüşümlerin bitmesini veya raporlanmasını sağlar. İlk olarak, yeni görevleri kabul etmeyi durdurup mevcut görevlerin tamamlanmasına izin vermek için `shutdown()` çağırın. Ardından, tüm iş tamamlanana veya zaman aşımına kadar beklemek için `awaitTermination` kullanın. Zaman aşımı gerçekleşirse, `shutdownNow()` çalışan görevleri iptal etmeye çalışır. Her dönüşümü bir try‑catch bloğuna sarın, herhangi bir `RuntimeException`'ı kaydedin ve çağıranın yanıt vermesini istiyorsanız yeniden fırlatın. Bu desen, kaynakların serbest bırakılmasını garanti eder ve sorun giderme sürecini kolaylaştırır.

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

- `shutdown()` havuza yaptığı işi bitirmesini söyler ancak yeni işi reddeder.  
- `awaitTermination` her şey bitene ya da zaman aşımına kadar bekler.  
- `shutdownNow()` çalışan görevleri iptal etmeye çalışır—zorunlu durdurma için faydalıdır.  

Herhangi bir dönüşüm başarısız olursa, fırlattığımız `RuntimeException` yürütücüye yükselir ve varsayılan olarak konsola kaydeder. Üretimde, bir dosyaya veya izleme sistemine kaydetmek için `afterExecute` metodu geçersiz kılınmış özel bir `ThreadPoolExecutor` eklerdiniz.

## Yaygın tuzaklar ve sorun giderme ipuçları

- **Bellek yetersizliği hataları:** Aynı anda büyük HTML dosyalarını belleğe yüklemediğinizden emin olun. 100 MB'ı aşarsa dosyayı akış olarak işleyin.  
- **Yanlış CSS render'ı:** OpenHTMLtoPDF çoğu CSS 3'ü destekler, ancak bazı gelişmiş seçiciler (ör. `:has`) henüz uygulanmamıştır. Düzen sorunları görürseniz stil sayfasını basitleştirin.  
- **İş parçacığı açlığı:** Havuz boyutunuz CPU‑ağırlıklı bir iş yükü için çok düşükse, genel verim düşer. Havuz boyutunu yavaşça artırın ve CPU kullanımını izleyin.  
- **Dosya izin sorunları:** Dönüşüm iş parçacığı JVM ile aynı kullanıcı altında çalışır. Kaynak ve hedef dizinlerde okuma/yazma izinlerini doğrulayın.

## Sıkça Sorulan Sorular

**S: Bu yaklaşımı onlarca çekirdeği olan bir sunucuda kullanabilir miyim?**  
C: Evet. Havuz boyutunu fiziksel çekirdek sayısına ya da bir kısmına (ör. `cores * 0.75`) göre ölçeklendirin, I/O için boşluk bırakın.

**S: OpenHTMLtoPDF Java 17'yi destekliyor mu?**  
C: Kesinlikle. Kütüphane Java 8+ için derlenmiştir, bu yüzden Java 17'de değişiklik yapmadan çalışır.

**S: Her PDF'ye bir başlık veya alt bilgi nasıl eklerim?**  
C: OpenHTMLtoPDF’nin `PdfRendererBuilder`ını kullanarak her belgeyi render etmeden önce ortak bir HTML parçacığı (başlık/alt bilgi işaretlemesi içeren) enjekte edin.

**S: Tek bir HTML dosyası dönüştürülemezse ne olur?**  
C: Dönüşüm çağrısını bir try‑catch bloğuna sarın, hatayı kaydedin ve iş parçacığının kalan dosyaları işlemeye devam etmesine izin verin. Yürütücü tek bir hatadan dolayı sonlanmaz.

**S: Toplu işin ilerlemesini izlemek için bir yol var mı?**  
C: Durum nesnesi döndüren `Callable` görevleri gönderin, ardından `Future`'ları toplayın ve `isDone()` ile sorgulayın ya da sonuçları tamamlandıkça almak için bir `CompletionService` kullanın.

**Son Güncelleme:** 2026-12-07  
**Test Edilen:** OpenHTMLtoPDF 1.0.10 on Java 11  
**Yazar:** Aspose

## İlgili Öğreticiler

- [Java ile Thread Pool Kullanarak HTML'yi PDF Olarak Kaydetme Tam Kılavuzu](/html/java/conversion-html-to-other-formats/save-html-as-pdf-with-java-complete-guide-using-thread-pool/)
- [HTML'den PDF'ye Dönüşüm Tam Kılavuzu: Dosyaları Toplu Dönüştürme](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)
- [Java Sabit İş Parçacığı Havuzu Rehberinde Executor Kullanımı](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}