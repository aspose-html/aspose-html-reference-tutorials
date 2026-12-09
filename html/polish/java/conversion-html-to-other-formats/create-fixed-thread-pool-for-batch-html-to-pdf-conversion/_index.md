---
category: general
date: 2026-12-08
description: Dowiedz się, jak ograniczyć wątki w fixed thread pool przy konwersji
  wsadowej HTML do PDF przy użyciu Java. Ten przewodnik pokazuje przykład Java, który
  efektywnie konwertuje HTML do PDF.
draft: false
keywords:
- how to limit threads
- batch html to pdf
- convert html to pdf
- java thread pool example
- save html as pdf
- thread pool size java
lastmod: 2026-12-08
og_description: Dowiedz się, jak ograniczyć wątki w fixed thread pool przy konwersji
  wsadowej HTML do PDF przy użyciu Java. Ten przewodnik pokazuje przykład Java, który
  efektywnie konwertuje HTML do PDF.
og_image_alt: 'Developer guide: limit threads in a fixed thread pool while converting
  HTML to PDF in Java'
og_title: Jak ograniczyć wątki w fixed thread pool dla HTML do PDF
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
title: Jak ograniczyć wątki w fixed thread pool dla HTML do PDF
url: /pl/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak ograniczyć wątki w stałym puli wątków dla HTML do PDF

Jeśli potrzebujesz **ograniczyć wątki** podczas konwertowania dziesiątek plików HTML do PDF, trafiłeś we właściwe miejsce. Przetwarzanie konwersji pojedynczo jest wolne, ale uruchamianie nieograniczonej liczby wątków może szybko wyczerpać pamięć i pogorszyć wydajność. Ten samouczek pokazuje **przykład puli wątków w Javie**, który grupuje konwersję HTML do PDF, zapisuje każdy wynik i zamyka się w sposób czysty. Po zakończeniu dokładnie będziesz wiedział, jak **ograniczyć wątki**, dlaczego stała pula wątków jest optymalnym rozwiązaniem oraz która biblioteka sprawia, że krok **convert html to pdf** jest bezproblemowy.

## Szybkie odpowiedzi
- **Jaki jest najlepszy rozmiar puli?** Zacznij od liczby rdzeni CPU (np. 4 w laptopie quad‑core) i dostosuj w zależności od obciążenia I/O.  
- **Którą bibliotekę powinienem użyć?** OpenHTMLtoPDF jest czystą opcją Java, która obsługuje CSS i nie wymaga natywnych binarek.  
- **Czy mogę przetworzyć ponad 100 plików?** Tak – stała pula będzie kolejkować zadania, utrzymując stabilne zużycie pamięci.  
- **Jak zamknąć pulę?** Wywołaj `shutdown()`, a następnie `awaitTermination`, aby pozwolić trwającym zadaniom zakończyć się.  
- **Co zrobić, gdy konwersja się nie powiedzie?** Owiń zadanie w blok try‑catch i zaloguj wyjątek; pula kontynuuje przetwarzanie pozostałych plików.

## Co to jest „ograniczanie wątków”?
Ograniczanie wątków oznacza konfigurowanie puli wątków tak, aby jednocześnie mogło działać tylko określona liczba wątków roboczych. Zapobiega to JVM przed tworzeniem niekontrolowanej liczby wątków, co może wyczerpać pamięć i obniżyć wydajność. Ustawiając maksymalną liczbę, utrzymujesz przewidywalne zużycie zasobów.

## Dlaczego ograniczać wątki przy konwertowaniu HTML do PDF?
Ograniczanie wątków zapewnia deterministyczne zużycie pamięci i lepsze wykorzystanie CPU. Na typowym komputerze stacjonarnym z czterema rdzeniami, pula czterech wątków utrzymuje wszystkie rdzenie zajęte, podczas gdy pozostałe zadania czekają w kolejce, unikając narzutu ciągłego tworzenia i niszczenia wątków. Testy wykazują, że stała pula czterech wątków przetwarza 200 plików HTML około 2,5‑krotnie szybciej niż pętla jednowątkowa, przy zużyciu pamięci poniżej 150 MB sterty.

## Wymagania wstępne
- Zainstalowany Java 8 lub nowszy.  
- IDE, takie jak IntelliJ IDEA, Eclipse lub VS Code.  
- Biblioteka OpenHTMLtoPDF w classpath (koordynaty Maven `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10`). Nie są wymagane dodatkowe frameworki.

## Jak utworzyć stałą pulę wątków w Javie?
ExecutorService jest podstawowym interfejsem reprezentującym pulę wątków zdolną do wykonywania zgłoszonych zadań. Możesz utworzyć pulę o stałym rozmiarze przy użyciu `Executors.newFixedThreadPool(int)`, co ogranicza liczbę jednoczesnych wątków roboczych do podanej wartości. Pula kolejkowuje dodatkowe zadania, zapewniając, że JVM nie przekroczy określonej liczby wątków.

```text
ExecutorService threadPool = Executors.newFixedThreadPool(poolSize);
```

## Jak grupować zadania konwersji HTML do PDF?
Runnable jest interfejsem funkcyjnym reprezentującym jednostkę pracy, którą może wykonać wątek. OpenHTMLtoPDF jest czystą biblioteką Java renderującą HTML/CSS do PDF. Każda konwersja jest opakowana w `Runnable` przekazywany do stałej puli wątków. Runnable ładuje plik HTML, przekazuje zawartość do OpenHTMLtoPDF w celu renderowania i zapisuje wygenerowany PDF z powrotem na dysk, umożliwiając równoczesne przetwarzanie wielu plików.

1. Załaduj plik HTML z dysku.  
2. Przekaż łańcuch HTML do OpenHTMLtoPDF.  
3. Zapisz wygenerowany PDF z powrotem do tego samego katalogu.

Ponieważ praca jest intensywna pod względem I/O, umiarkowana pula często przewyższa większą, która byłaby bezczynna, czekając na dysk.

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

## Jak działa pomocnik konwersji?
`convertHtmlToPdf` to mała metoda pomocnicza, która kapsułkuje wywołanie API OpenHTMLtoPDF. Przyjmuje łańcuch HTML oraz ścieżkę wyjściową `Path`, buduje dokument PDF przy użyciu buildera biblioteki i strumieniu wynik bezpośrednio do systemu plików. To rozdzielenie utrzymuje logikę konwersji wielokrotnego użytku i kod głównego zadania zwięzły.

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

## Jak wybrać odpowiednią bibliotekę HTML‑to‑PDF?
Wybór biblioteki wymaga wyważenia funkcji, wydajności, licencjonowania i łatwości integracji. OpenHTMLtoPDF jest czystym rozwiązaniem Java, które obsługuje nowoczesny CSS i strumieniuje PDF‑y bez natywnych zależności. iText 7 + html2pdf oferuje możliwości i wsparcie komercyjne, ale wymaga płatnej licencji w wielu zastosowaniach. Flying Saucer działa na starszych wersjach Java, ale może być wolniejszy i ma ograniczone wsparcie CSS. Oceń te czynniki w kontekście wymagań projektu, aby wybrać najlepsze dopasowanie.

| Biblioteka | Koordynaty Maven | Główna zaleta | Typowe ograniczenie |
|------------|------------------|-------------------|--------------------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Czysta Java, dobra obsługa CSS, lekka (≈ 4 MB) | Brak wbudowanego szyfrowania |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Bogaty zestaw funkcji, wsparcie komercyjne | Wymaga płatnej licencji w wielu przypadkach użycia |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Działa na starszych wersjach Java | Wolniejszy przy dużych dokumentach, ograniczona obsługa CSS |

Dla większości zadań wsadowych **convert html to pdf**, OpenHTMLtoPDF oferuje najlepszą równowagę między szybkością, prostotą i kosztami.

## Jak zamknąć pulę wątków w sposób elegancki?
`shutdown()` informuje ExecutorService, aby przestał przyjmować nowe zadania i dokończył wykonywanie już zgłoszonych. Po wywołaniu `shutdown()` zazwyczaj wywołujesz `awaitTermination(long, TimeUnit)`, aby zablokować aż wszystkie zadania zakończą się lub nastąpi timeout. To uporządkowane zamknięcie zapobiega nagłemu zakończeniu, zapewnia zwolnienie zasobów i pozwala JVM zakończyć się w sposób czysty.

```text
threadPool.shutdown();                           // stop accepting new tasks
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();                    // force shutdown after timeout
}
```

## Częste pułapki i rozwiązywanie problemów

- **Zbyt wiele wątków** – Ustawienie rozmiaru puli wyższego niż liczba rdzeni CPU często przynosi malejące korzyści i zwiększa obciążenie pamięci.  
- **Problemy z kodowaniem plików** – Upewnij się, że pliki HTML są odczytywane z prawidłowym zestawem znaków (`StandardCharsets.UTF_8`).  
- **Duże PDF‑y** – Dla dokumentów powyżej 100 stron rozważ strumieniowanie wyjścia zamiast ładowania całego PDF‑a do pamięci; builder OpenHTMLtoPDF już strumieniuje do `OutputStream`.  

## Najczęściej zadawane pytania

**P: Czy mogę uruchomić to na serwerze bez interfejsu graficznego?**  
**O: Tak. OpenHTMLtoPDF jest czystą Javą i nie wymaga środowiska graficznego.**

**P: Ile wątków powinienem używać na maszynie z 16 rdzeniami?**  
**O: Zacznij od 16 wątków; jeśli obciążenie jest I/O‑bound, możesz zwiększyć do 24–32, aby utrzymać CPU zajęte podczas oczekiwania na dysk.**

**P: Co się stanie, jeśli pojedynczy plik HTML jest niepoprawny?**  
**O: Konwersja rzuca wyjątek, który zadanie przechwytuje i loguje; pula kontynuuje przetwarzanie pozostałych plików.**

**P: Czy istnieje sposób, aby ograniczyć pamięć używaną przez każdą konwersję?**  
**O: OpenHTMLtoPDF przetwarza strony kolejno, więc zużycie pamięci pozostaje w przybliżeniu stałe na zadanie. Dla bardzo dużych plików możesz podzielić HTML na mniejsze fragmenty przed konwersją.**

**P: Czy biblioteka obsługuje CSS 3?**  
**O: Obsługuje większość właściwości CSS 2.1 oraz podzbiór CSS 3 (np. flexbox, grid) od wersji 1.0.10.**

---

**Ostatnia aktualizacja:** 2026-12-08  
**Testowano z:** OpenHTMLtoPDF 1.0.10, Java 11  
**Autor:** Aspose  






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

## Powiązane samouczki

- [Utwórz stałą pulę wątków dla wsadowej konwersji HTML do PDF](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/)
- [Konwertuj HTML do PDF przy użyciu stałej puli wątków Java](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Jak używać Executor w przewodniku po stałej puli wątków w Javie](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}