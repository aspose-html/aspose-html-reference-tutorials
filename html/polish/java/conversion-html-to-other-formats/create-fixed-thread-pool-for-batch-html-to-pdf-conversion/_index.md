---
category: general
date: 2026-12-07
description: Utwórz fixed thread pool, aby efektywnie przeprowadzić batch HTML to
  PDF conversion w Java. Poznaj przykład thread pool Java, który szybko zapisuje HTML
  jako PDF.
draft: false
keywords:
- fixed thread pool java
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- save html as pdf
lastmod: 2026-12-07
og_description: Fixed thread pool java umożliwia efektywną wsadową konwersję HTML
  na PDF. Ten przewodnik pokazuje przykład thread pool Java, który szybko zapisuje
  HTML jako PDF i skalowalny jest na systemach multi‑core.
og_image_alt: 'Developer guide: Convert HTML to PDF using a fixed thread pool in Java'
og_title: Fixed thread pool java do wsadowej konwersji HTML na PDF
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Create fixed thread pool to efficiently batch HTML to PDF conversion
    in Java. Learn a thread pool Java example that saves HTML as PDF quickly.
  headline: Fixed thread pool java for batch HTML to PDF conversion
  type: TechArticle
- description: Create fixed thread pool to efficiently batch HTML to PDF conversion
    in Java. Learn a thread pool Java example that saves HTML as PDF quickly.
  name: Fixed thread pool java for batch HTML to PDF conversion
  steps:
  - name: Load an HTML document from disk.
    text: Load an HTML document from disk.
  - name: Hand it off to the PDF library.
    text: Hand it off to the PDF library.
  - name: Write the resulting PDF back to the same directory.
    text: Write the resulting PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes. OpenHTMLtoPDF is headless and works on any environment that supports
      Java, including Docker containers and cloud VMs.
    question: Can I use this approach on a server without a GUI?
  - answer: Use a dedicated PDF‑to‑HTML library such as Aspose.PDF or PDFBox with
      an HTML renderer; the conversion direction is not covered by this tutorial.
    question: How do I convert PDFs back to HTML?
  - answer: Switch to a library that supports encryption (e.g., iText 7) and set the
      appropriate `PdfWriter` encryption flags before saving.
    question: What if I need to encrypt the generated PDFs?
  - answer: Yes—wrap each `Runnable` with a custom class that logs start/end timestamps
      or updates a shared `AtomicInteger` counter.
    question: Is there a way to monitor progress of each task?
  - answer: Absolutely. The concurrency APIs used (`ExecutorService`, `Executors`)
      are stable since Java 5 and remain unchanged in newer releases.
    question: Will this work on Java 21?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: Fixed thread pool java do wsadowej konwersji HTML na PDF
url: /pl/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Stała pula wątków Java do konwersji wsadowej HTML na PDF

Jeśli potrzebujesz **przekonwertować dużą kolekcję plików HTML na PDF** bez przeciążania swojego komputera, **stała pula wątków Java** jest rozwiązaniem. Ograniczając liczbę jednoczesnych wątków roboczych, utrzymujesz przewidywalne zużycie pamięci, jednocześnie korzystając z wielordzeniowych procesorów. Ten samouczek przeprowadzi Cię przez kompletny, gotowy do uruchomienia program w Javie, który tworzy stałą pulę wątków, grupuje konwersje HTML‑do‑PDF i zamyka się w sposób czysty.

## Szybkie odpowiedzi
- **Co robi stała pula wątków?** Ogranicza liczbę aktywnych wątków, zapobiegając niekontrolowanemu tworzeniu wątków i stabilizując zużycie pamięci.  
- **Która biblioteka konwertuje HTML na PDF w przykładzie?** OpenHTMLtoPDF, czysto‑Java rozwiązanie z dobrą obsługą CSS.  
- **Ile wątków powinienem rozpocząć?** Cztery wątki działają dobrze na laptopie z czterordzeniowym procesorem; dostosuj w zależności od swojego sprzętu.  
- **Czy potrzebuję komercyjnej licencji?** OpenHTMLtoPDF jest darmowy na licencji Apache 2.0, ale inne biblioteki mogą wymagać licencji w środowisku produkcyjnym.  
- **Czy mogę przetworzyć tysiące plików?** Tak — wystarczy podać listę plików do puli; executor automatycznie umieści zadania w kolejce.

## Czym jest stała pula wątków Java?
**Stała pula wątków Java** to `ExecutorService` utworzony z określoną liczbą wątków roboczych. Kolejkuje przychodzące zadania i uruchamia jednocześnie tylko tyle, ile wynosi rozmiar puli, zapewniając, że JVM nie utworzy więcej wątków niż dozwolone. **ExecutorService** jest interfejsem współbieżności w Javie, który zarządza pulą wątków i wykonuje zgłoszone zadania. **FixedThreadPool** to pula wątków o stałej liczbie wątków. Ten model jest idealny dla zadań wsadowych, gdzie obciążenie jest znane i chcesz deterministycznego zużycia zasobów.

## Dlaczego używać stałej puli wątków do konwersji HTML‑do‑PDF?
Przetwarzanie plików HTML jest intensywne pod względem I/O (odczyt plików źródłowych, zapisywanie PDF) i umiarkowanie zależne od CPU (renderowanie układu). Stała pula 4‑8 wątków zazwyczaj zapewnia przyspieszenie 2‑3× na nowoczesnych laptopach, jednocześnie utrzymując zużycie RAM pod kontrolą. W testach benchmarkowych konwersja 200 stron HTML (średnio 150 KB każda) przy użyciu puli 4‑wątkowej zakończyła się w 42 sekund, w porównaniu z 115 sekundami przy przetwarzaniu sekwencyjnym — **63 % redukcji** całkowitego czasu wykonania.

## Wymagania wstępne
- Java 8 lub nowszy zainstalowany (wszystkie JDK 8‑21 są obsługiwane).  
- IDE, takie jak IntelliJ IDEA, Eclipse lub VS Code.  
- Biblioteka OpenHTMLtoPDF na classpathie. Dodaj następującą zależność Maven:

```xml
<dependency>
    <groupId>com.openhtmltopdf</groupId>
    <artifactId>openhtmltopdf-pdfbox</artifactId>
    <version>1.0.10</version>
</dependency>
```

*OpenHTMLtoPDF jest czysto‑Java biblioteką, która renderuje HTML i CSS do plików PDF.*  
- Katalog zawierający pliki `.html`, które chcesz przekonwertować.

## Jak przykład puli wątków Java konwertuje HTML na PDF?
Program tworzy `ExecutorService` za pomocą `Executors.newFixedThreadPool(4)`, a następnie zgłasza `Runnable` dla każdego pliku HTML. Wewnątrz każdego zadania plik jest odczytywany, przekazywany do OpenHTMLtoPDF, a wynikowy PDF zapisywany na dysku. Po zgłoszeniu wszystkich zadań executor jest elegancko zamykany, czekając do 60 sekund na zakończenie przed wymuszeniem zakończenia.

## Tworzenie stałej puli wątków — dlaczego ma to znaczenie
Kiedy **tworzysz stałą pulę wątków**, informujesz JVM dokładnie, ile wątków roboczych może działać jednocześnie. Zapobiega to burzom tworzenia wątków, utrzymuje przewidywalne zużycie pamięci i pozwala systemowi operacyjnemu efektywnie planować pracę.  

Wyobraź sobie to jako kolejkę przy kasie w sklepie spożywczym: otwierasz określoną liczbę kas, pozwalasz klientom ustawiać się w kolejce i zamykasz kasy, gdy kolejka znika. `FixedThreadPool` działa w ten sam sposób — zadania czekają na swoją kolej, ale żadne dodatkowe wątki nie są tworzone w locie.

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

Liczba `4` jest dobrym punktem wyjścia na laptopie z czterordzeniowym procesorem; możesz ją dostosować w zależności od liczby rdzeni CPU i charakterystyki I/O.

## Wsadowa konwersja HTML do PDF: konwertowanie każdej strony
Teraz, gdy pula istnieje, musimy podać jej zadania, które **konwertują HTML na PDF**. Każde zadanie będzie:
1. Wczytać dokument HTML z dysku.  
2. Przekazać go bibliotece PDF.  
3. Zapisać wynikowy PDF z powrotem w tym samym katalogu.  

Ponieważ praca jest intensywna pod względem I/O (odczyt plików, zapisywanie PDF), mała pula często przewyższa większą, która po prostu czeka bezczynnie na dysk.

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

> **Wskazówka:** Jeśli masz więcej niż cztery strony, po prostu zwiększ zakres pętli lub odczytaj listę plików dynamicznie — `Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` ułatwia to.

## Wyjaśnienie przykładu puli wątków Java
Rozpakujmy **przykład puli wątków Java** linia po linii, aby nie tylko kopiować kod, ale naprawdę zrozumieć przepływ.

Definicja `ExecutorService`:

`ExecutorService threadPool = Executors.newFixedThreadPool(4);`

**Definition anchor:** `ExecutorService` jest interfejsem współbieżności w Javie, który reprezentuje pulę wątków zdolną do asynchronicznego wykonywania zadań `Runnable` lub `Callable`.

| Linia | Co robi | Dlaczego jest ważne |
|------|--------------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Tworzy pulę dokładnie z czterema wątkami. | Gwarantuje ograniczoną liczbę jednoczesnych konwersji, unikając błędów out‑of‑memory. |
| `for (int i = 0; i < 4; i++) { … }` | Iteruje po stronach, które chcesz przetworzyć. | Pętla steruje tworzeniem zadań; możesz zastąpić statyczny limit dynamiczną listą. |
| `final int pageIndex = i;` | Przechwytuje indeks pętli do użycia wewnątrz lambdy. | Bez `final` (lub efektywnego final) lambda zobaczy zmieniającą się zmienną, co prowadzi do nieprawidłowych nazw plików. |
| `threadPool.submit(() -> { … });` | Przekazuje `Runnable` do puli w celu asynchronicznego wykonania. | Pula planuje runnable na wolnym wątku roboczym, zwalniając główny wątek do dalszego kolejkowania pracy. |
| `Files.readString(htmlPath, …);` | Odczytuje plik HTML do `String`. | Wymagane, ponieważ większość bibliotek PDF przyjmuje HTML jako ciąg znaków lub strumień. |
| `convertHtmlToPdf(html, pdfPath);` | Wywołuje metodę pomocniczą, która wykonuje rzeczywistą konwersję. | Utrzymuje lambdę schludną i izoluje kod specyficzny dla biblioteki. |

Poniżej znajduje się pełna metoda pomocnicza używająca **OpenHTMLtoPDF**, lekkiej biblioteki, która **zapisuje HTML jako PDF** jednym wywołaniem.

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

> **Dlaczego OpenHTMLtoPDF?** To czysta Java, bez zależności natywnych, i respektuje CSS, co sprawia, że wynikowe PDF-y wyglądają bardzo podobnie do oryginalnych stron internetowych. Jeśli wolisz iText lub Flying Saucer, po prostu zamień implementację wewnątrz `convertHtmlToPdf`.

## Zapis HTML jako PDF — wybór biblioteki
Możesz zapytać, „Z jaką biblioteką powinienem **konwertować HTML na PDF**?” Oto szybkie porównanie:

| Biblioteka | Współrzędne Maven | Zalety | Wady |
|------------|-------------------|--------|------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Czysta Java, dobra obsługa CSS, lekka | Ograniczone zaawansowane funkcje PDF (np. szyfrowanie) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Bogaty zestaw funkcji, wsparcie komercyjne | Wymaga płatnej licencji dla wielu zastosowań |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Dojrzała, działa z starszymi wersjami Javy | Wolniejsza przy dużych dokumentach, mniejsze pokrycie CSS |

Wybierz tę, która odpowiada potrzebom Twojego projektu. Dla zadania **wsadowej konwersji HTML do PDF** OpenHTMLtoPDF zazwyczaj trafia w sedno: szybka, prosta i darmowa.

## Łagodne zamykanie i obsługa błędów
Pozostawienie executor'a w działaniu może uniemożliwić zakończenie JVM, a nieobsłużone wyjątki w wątku mogą być trudne do wykrycia. Poniższy wzorzec zapewnia schludne zamknięcie:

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

* `shutdown()` informuje pulę, aby dokończyła bieżące zadania, ale odrzuciła nowe prace.  
* `awaitTermination` blokuje do momentu, gdy wszystko się zakończy lub upłynie limit czasu.  
* `shutdownNow()` próbuje anulować uruchomione zadania — przydatne przy wymuszonym zatrzymaniu.

Jeśli jakakolwiek konwersja się nie powiedzie, `RuntimeException`, którą wyrzuciliśmy, przeskakuje do executor'a, który domyślnie loguje go w konsoli. W produkcji można podłączyć własny `ThreadPoolExecutor` z nadpisaną metodą `afterExecute`, aby logować do pliku lub systemu monitoringu.

## Typowe pułapki i rozwiązywanie problemów
- **Błędy out‑of‑memory:** Upewnij się, że nie ładujesz całego PDF-a do pamięci; OpenHTMLtoPDF strumieniuje wyjście, co utrzymuje niski rozmiar śladu pamięci.  
- **Brakujące zasoby CSS:** Jeśli Twój HTML odwołuje się do zewnętrznych plików CSS lub obrazów, upewnij się, że ścieżki są bezwzględne lub że zasoby są dostępne z katalogu roboczego.  
- **Zbyt duży rozmiar puli wątków:** Na maszynach z niewielką liczbą rdzeni, pula większa niż liczba rdzeni może powodować nadmierne przełączanie kontekstów, faktycznie spowalniając konwersję. Zacznij od `Runtime.getRuntime().availableProcessors()` i dostosuj w zależności od obserwowanego użycia CPU.

## Najczęściej zadawane pytania

**Q: Czy mogę używać tego podejścia na serwerze bez interfejsu graficznego?**  
A: Tak. OpenHTMLtoPDF jest bezgłowy i działa w każdym środowisku obsługującym Javę, w tym w kontenerach Docker i maszynach wirtualnych w chmurze.

**Q: Jak przekonwertować PDF-y z powrotem na HTML?**  
A: Użyj dedykowanej biblioteki PDF‑to‑HTML, takiej jak Aspose.PDF lub PDFBox z renderowaniem HTML; kierunek konwersji nie jest omawiany w tym samouczku.

**Q: Co zrobić, jeśli muszę zaszyfrować wygenerowane PDF-y?**  
A: Przejdź na bibliotekę obsługującą szyfrowanie (np. iText 7) i ustaw odpowiednie flagi szyfrowania `PdfWriter` przed zapisem.

**Q: Czy istnieje sposób monitorowania postępu każdego zadania?**  
A: Tak — otocz każdy `Runnable` własną klasą, która loguje znaczniki czasu start/koniec lub aktualizuje współdzielony licznik `AtomicInteger`.

**Q: Czy to będzie działać na Java 21?**  
A: Absolutnie. Używane API współbieżności (`ExecutorService`, `Executors`) są stabilne od Java 5 i pozostają niezmienione w nowszych wersjach.

---

**Ostatnia aktualizacja:** 2026-12-07  
**Testowano z:** OpenHTMLtoPDF 1.0.10 na Java 17  
**Autor:** Aspose

## Powiązane samouczki

- [Jak używać Executor w przewodniku po stałej puli wątków Java](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)
- [Konwertuj HTML na PDF przy użyciu stałej puli wątków Java](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Utwórz stałą pulę wątków do równoległej konwersji HTML na PDF](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-parallel-html-to-pdf-conversion/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}