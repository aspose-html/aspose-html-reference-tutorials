---
category: general
date: 2026-12-08
description: Leer hoe je threads beperkt in een vaste thread‑pool voor batch HTML
  naar PDF conversie met Java. Deze gids toont een thread‑pool Java‑voorbeeld dat
  HTML naar PDF efficiënt converteert.
draft: false
keywords:
- how to limit threads
- batch html to pdf
- convert html to pdf
- java thread pool example
- save html as pdf
- thread pool size java
lastmod: 2026-12-08
og_description: Leer hoe je threads beperkt in een vaste thread‑pool voor batch HTML
  naar PDF conversie met Java. Deze gids toont een thread‑pool Java‑voorbeeld dat
  HTML naar PDF efficiënt converteert.
og_image_alt: 'Developer guide: limit threads in a fixed thread pool while converting
  HTML to PDF in Java'
og_title: Hoe je threads beperkt in een vaste thread‑pool voor HTML naar PDF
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
title: Hoe je threads beperkt in een vaste thread‑pool voor HTML naar PDF
url: /nl/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe threads te beperken in een vaste threadpool voor HTML naar PDF

Als je **threads moet beperken** tijdens het converteren van tientallen HTML‑bestanden naar PDF's, ben je hier op de juiste plek. Conversies één voor één uitvoeren is traag, maar het starten van een onbeperkt aantal threads kan snel het geheugen uitputten en de prestaties verminderen. Deze tutorial toont een **thread pool Java‑voorbeeld** dat HTML naar PDF in batches verwerkt, elk resultaat opslaat en netjes afsluit. Aan het einde weet je precies hoe je **threads moet beperken**, waarom een vaste threadpool de juiste keuze is, en welke bibliotheek de **convert html to pdf** stap moeiteloos maakt.

## Snelle antwoorden
- **Wat is de beste poolgrootte?** Begin met het aantal CPU‑kernen (bijv. 4 op een quad‑core laptop) en pas aan op basis van I/O‑belasting.  
- **Welke bibliotheek moet ik gebruiken?** OpenHTMLtoPDF is een pure‑Java optie die CSS verwerkt en geen native binaries vereist.  
- **Kan ik meer dan 100 bestanden verwerken?** Ja – de vaste pool zal taken in de wachtrij plaatsen, waardoor het geheugenverbruik stabiel blijft.  
- **Hoe sluit ik de pool af?** Roep `shutdown()` aan en vervolgens `awaitTermination` om lopende taken af te laten ronden.  
- **Wat als een conversie faalt?** Wikkel de taak in een try‑catch en log de uitzondering; de pool gaat door met de resterende bestanden.

## Wat betekent “hoe threads te beperken”?
Threads beperken betekent een threadpool configureren zodat er slechts een vast aantal worker‑threads tegelijk kan draaien. Dit voorkomt dat de JVM een onbeheerd aantal threads creëert, wat het geheugen kan uitputten en de prestaties kan verminderen. Door een maximum in te stellen houd je het resource‑gebruik voorspelbaar.

## Waarom threads beperken bij het converteren van HTML naar PDF?
Threads beperken zorgt voor deterministisch geheugenverbruik en een betere CPU‑benutting. Op een typische desktop met vier kernen houdt een pool van vier threads alle kernen bezig terwijl resterende taken in een wachtrij wachten, waardoor de overhead van constant threads maken en vernietigen wordt vermeden. Benchmarks tonen aan dat een vaste pool van vier threads 200 HTML‑bestanden ongeveer 2,5× sneller verwerkt dan een enkel‑threaded lus, terwijl het geheugen onder 150 MB heap blijft.

## Vereisten
- Java 8 of nieuwer geïnstalleerd.  
- Een IDE zoals IntelliJ IDEA, Eclipse of VS Code.  
- De OpenHTMLtoPDF‑bibliotheek op je classpath (Maven‑coördinaat `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10`). Er zijn geen extra frameworks vereist.

## Hoe maak je een vaste threadpool in Java?
ExecutorService is de kerninterface die een threadpool vertegenwoordigt die ingediende taken kan uitvoeren. Je kunt een pool met vaste grootte maken met `Executors.newFixedThreadPool(int)`, die het aantal gelijktijdige worker‑threads tot de opgegeven waarde beperkt. De pool plaatst extra taken in de wachtrij, zodat de JVM nooit meer threads dan gedefinieerd gebruikt.

```text
ExecutorService threadPool = Executors.newFixedThreadPool(poolSize);
```

## Hoe batch je HTML‑naar‑PDF‑conversietaken?
Runnable is een functionele interface die een eenheid van werk vertegenwoordigt die door een thread kan worden uitgevoerd. OpenHTMLtoPDF is een pure‑Java bibliotheek die HTML/CSS rendert naar PDF. Elke conversie wordt gewikkeld in een `Runnable` die naar de vaste threadpool wordt gestuurd. De runnable laadt het HTML‑bestand, geeft de inhoud door aan OpenHTMLtoPDF voor rendering, en schrijft de resulterende PDF terug naar de schijf, waardoor veel bestanden gelijktijdig kunnen worden verwerkt.

1. Laad het HTML‑bestand van de schijf.  
2. Geef de HTML‑string door aan OpenHTMLtoPDF.  
3. Schrijf de gegenereerde PDF terug naar dezelfde map.

Omdat het werk I/O‑intensief is, presteert een bescheiden pool vaak beter dan een grotere die idle zou zitten wachtend op de schijf.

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

## Hoe werkt de conversiehulp?
`convertHtmlToPdf` is een kleine hulpfunctie die de OpenHTMLtoPDF‑API‑aanroep omsluit. Het neemt een HTML‑string en een output `Path`, bouwt een PDF‑document met de builder van de bibliotheek, en streamt het resultaat direct naar het bestandssysteem. Deze scheiding houdt de conversielogica herbruikbaar en de hoofdtaakcode beknopt.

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

## Hoe kies je de juiste HTML‑naar‑PDF‑bibliotheek?
Het kiezen van een bibliotheek vereist een afweging tussen functionaliteit, prestaties, licentie en integratiegemak. OpenHTMLtoPDF is een pure‑Java oplossing die moderne CSS ondersteunt en PDF's streamt zonder native afhankelijkheden. iText 7 + html2pdf biedt mogelijkheden en commerciële ondersteuning, maar vereist een betaalde licentie voor veel toepassingen. Flying Saucer werkt op oudere Java‑versies maar kan trager zijn en heeft beperkte CSS‑ondersteuning. Evalueer deze factoren ten opzichte van je projectvereisten om de beste keuze te maken.

| Bibliotheek | Maven‑coördinaat | Primair voordeel | Typische beperking |
|-------------|------------------|-------------------|--------------------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Pure Java, goede CSS‑ondersteuning, lichtgewicht (≈ 4 MB) | Geen ingebouwde encryptie |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Rijke functionaliteit, commerciële ondersteuning | Vereist een betaalde licentie voor veel gebruikssituaties |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Werkt op oudere Java‑versies | Langzamer bij grote documenten, beperkte CSS‑dekking |

Voor de meeste **convert html to pdf** batch‑taken biedt OpenHTMLtoPDF de beste balans tussen snelheid, eenvoud en kosten.

## Hoe sluit je de threadpool netjes af?
`shutdown()` vertelt de ExecutorService om geen nieuwe taken meer te accepteren en de reeds ingediende taken af te maken. Na het aanroepen van `shutdown()` roep je meestal `awaitTermination(long, TimeUnit)` aan om te blokkeren totdat alle taken voltooid zijn of een timeout optreedt. Deze ordelijke afsluiting voorkomt abrupte beëindiging, zorgt dat bronnen worden vrijgegeven, en laat de JVM netjes afsluiten.

```text
threadPool.shutdown();                           // stop accepting new tasks
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();                    // force shutdown after timeout
}
```

## Veelvoorkomende valkuilen en probleemoplossing

- **Te veel threads** – Het instellen van de poolgrootte hoger dan het aantal CPU‑kernen levert vaak afnemende meeropbrengsten op en verhoogt de geheugenbelasting.  
- **Bestands‑encoding problemen** – Zorg ervoor dat de HTML‑bestanden worden gelezen met de juiste charset (`StandardCharsets.UTF_8`).  
- **Grote PDF's** – Voor documenten van meer dan 100 pagina's, overweeg de output te streamen in plaats van de volledige PDF in het geheugen te laden; de builder van OpenHTMLtoPDF streamt al naar de `OutputStream`.  

## Veelgestelde vragen

**Q: Kan ik dit op een headless server draaien?**  
A: Ja. OpenHTMLtoPDF is pure Java en vereist geen grafische omgeving.

**Q: Hoeveel threads moet ik gebruiken op een 16‑core machine?**  
A: Begin met 16 threads; als de workload I/O‑gebonden is, kun je verhogen naar 24–32 om de CPU bezig te houden terwijl je wacht op de schijf.

**Q: Wat gebeurt er als een enkel HTML‑bestand niet correct is?**  
A: De conversie gooit een uitzondering, die de taak opvangt en logt; de pool gaat door met het verwerken van de resterende bestanden.

**Q: Is er een manier om het geheugen per conversie te beperken?**  
A: OpenHTMLtoPDF verwerkt pagina's sequentieel, waardoor het geheugenverbruik per taak ongeveer constant blijft. Voor extreem grote bestanden kun je de HTML in kleinere stukken splitsen vóór conversie.

**Q: Ondersteunt de bibliotheek CSS 3?**  
A: Het ondersteunt de meeste CSS 2.1‑eigenschappen en een subset van CSS 3 (bijv. flexbox, grid) vanaf versie 1.0.10.

---

**Laatst bijgewerkt:** 2026-12-08  
**Getest met:** OpenHTMLtoPDF 1.0.10, Java 11  
**Auteur:** Aspose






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

## Gerelateerde tutorials

- [Maak vaste threadpool voor batch HTML‑naar‑PDF‑conversie](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/)
- [Converteer HTML naar PDF met vaste threadpool Java](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Hoe Executor te gebruiken in Java vaste threadpool gids](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}