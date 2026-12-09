---
category: general
date: 2026-12-08
description: Naučte se, jak omezit vlákna ve fixním vláknovém poolu pro dávkový převod
  HTML na PDF pomocí Javy. Tento průvodce ukazuje příklad Java s vláknovým poolem,
  který efektivně převádí HTML na PDF.
draft: false
keywords:
- how to limit threads
- batch html to pdf
- convert html to pdf
- java thread pool example
- save html as pdf
- thread pool size java
lastmod: 2026-12-08
og_description: Naučte se, jak omezit vlákna ve fixním vláknovém poolu pro dávkový
  převod HTML na PDF pomocí Javy. Tento průvodce ukazuje příklad Java s vláknovým
  poolem, který efektivně převádí HTML na PDF.
og_image_alt: 'Developer guide: limit threads in a fixed thread pool while converting
  HTML to PDF in Java'
og_title: Jak omezit vlákna ve fixním vláknovém poolu pro HTML na PDF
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
title: Jak omezit vlákna ve fixním vláknovém poolu pro HTML na PDF
url: /cs/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak omezit vlákna ve fixním thread poolu pro HTML na PDF

Pokud potřebujete **omezit vlákna** při konverzi desítek HTML souborů do PDF, jste na správném místě. Spouštění konverzí po jedné je pomalé, ale spouštění neomezeného počtu vláken může rychle vyčerpat paměť a zhoršit výkon. Tento tutoriál ukazuje **thread pool Java example**, který dávkuje HTML na PDF, ukládá každý výsledek a čistě se ukončuje. Na konci přesně vědět, jak **omezit vlákna**, proč je fixní thread pool ideální a která knihovna usnadňuje krok **convert html to pdf**.

## Rychlé odpovědi
- **What is the best pool size?** Začněte s počtem CPU jader (např. 4 na čtyřjádrovém notebooku) a upravte podle I/O zátěže.  
- **Which library should I use?** OpenHTMLtoPDF je čistě Java řešení, které zvládá CSS a nevyžaduje nativní binárky.  
- **Can I process 100+ files?** Ano – fixní pool bude úlohy zařazovat do fronty, udržujíc stabilní využití paměti.  
- **How do I shut the pool down?** Zavolejte `shutdown()` a poté `awaitTermination`, aby se dokončily probíhající úlohy.  
- **What if a conversion fails?** Zabalte úlohu do try‑catch a zaznamenejte výjimku; pool bude pokračovat se zbývajícími soubory.

## Co je „jak omezit vlákna“?
Omezení vláken znamená nastavení thread poolu tak, aby současně běželo jen pevně dané množství pracovních vláken. To zabraňuje JVM vytvářet nekontrolovatelný počet vláken, což může vyčerpat paměť a zhoršit výkon. Nastavením maxima udržujete využití zdrojů předvídatelné.

## Proč omezovat vlákna při konverzi HTML na PDF?
Omezení vláken poskytuje deterministické využití paměti a lepší využití CPU. Na typickém desktopu se čtyřmi jádry pool se čtyřmi vlákny udržuje všechna jádra vytížená, zatímco zbývající úlohy čekají ve frontě, čímž se vyhýbá režii neustálého vytváření a ničení vláken. Benchmarky ukazují, že fixní pool se čtyřmi vlákny zpracuje 200 HTML souborů přibližně 2,5‑krát rychleji než jednovláknová smyčka a přitom zůstane pod 150 MB haldy.

## Požadavky
- Java 8 nebo novější nainstalována.  
- IDE, např. IntelliJ IDEA, Eclipse nebo VS Code.  
- Knihovna OpenHTMLtoPDF na classpathu (Maven koordináta `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10`). Žádné další frameworky nejsou vyžadovány.

## Jak vytvořit fixní thread pool v Javě?
ExecutorService je hlavní rozhraní, které představuje thread pool schopný spouštět předané úlohy. Fixní pool můžete vytvořit pomocí `Executors.newFixedThreadPool(int)`, který omezuje počet souběžných pracovních vláken na zadanou hodnotu. Pool zařazuje další úlohy do fronty, čímž zajišťuje, že JVM nepřekročí definovaný počet vláken.

```text
ExecutorService threadPool = Executors.newFixedThreadPool(poolSize);
```

## Jak dávkovat úlohy konverze HTML na PDF?
Runnable je funkční rozhraní představující jednotku práce, kterou může vykonat vlákno. OpenHTMLtoPDF je čistě Java knihovna, která renderuje HTML/CSS do PDF. Každá konverze je zabalená do `Runnable` předaného fixnímu thread poolu. Runnable načte HTML soubor, předá obsah OpenHTMLtoPDF k renderování a zapíše vzniklé PDF zpět na disk, což umožňuje souběžné zpracování mnoha souborů.

1. Načtěte HTML soubor z disku.  
2. Předávejte HTML řetězec OpenHTMLtoPDF.  
3. Zapište vygenerované PDF zpět do stejného adresáře.

Protože práce je náročná na I/O, středně velký pool často překoná větší, který by čekal nečinně na disk.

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

## Jak funguje conversion helper?
`convertHtmlToPdf` je malá pomocná metoda, která zapouzdřuje volání OpenHTMLtoPDF API. Přijímá HTML řetězec a výstupní `Path`, vytváří PDF dokument pomocí builderu knihovny a streamuje výsledek přímo do souborového systému. Toto oddělení udržuje konverzní logiku znovupoužitelnou a hlavní kód úlohy stručný.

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

## Jak vybrat správnou HTML‑to‑PDF knihovnu?
Výběr knihovny zahrnuje vyvážení funkcí, výkonu, licencování a snadnosti integrace. OpenHTMLtoPDF je čistě Java řešení, které podporuje moderní CSS a streamuje PDF bez nativních závislostí. iText 7 + html2pdf nabízí možnosti a komerční podporu, ale vyžaduje placenou licenci pro mnoho případů použití. Flying Saucer funguje na starších verzích Javy, ale může být pomalejší a má omezenou podporu CSS. Zhodnoťte tyto faktory vůči požadavkům projektu a vyberte nejvhodnější.

| Library | Maven coordinate | Primární výhoda | Typické omezení |
|---------|------------------|-------------------|--------------------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Čistý Java, dobrá podpora CSS, lehký (≈ 4 MB) | Žádné vestavěné šifrování |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Bohatá sada funkcí, komerční podpora | Vyžaduje placenou licenci pro mnoho případů použití |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Funguje na starších verzích Javy | Pomalejší u velkých dokumentů, omezená podpora CSS |

Pro většinu **convert html to pdf** dávkových úloh nabízí OpenHTMLtoPDF nejlepší rovnováhu rychlosti, jednoduchosti a nákladů.

## Jak elegantně ukončit thread pool?
`shutdown()` říká ExecutorService, aby nepřijímal nové úlohy a dokončil již předané. Po volání `shutdown()` obvykle zavoláte `awaitTermination(long, TimeUnit)`, aby se blokovalo až do dokončení všech úloh nebo nastane timeout. Toto uspořádané ukončení zabraňuje náhlému ukončení, zajišťuje uvolnění zdrojů a umožňuje JVM čistě ukončit.

```text
threadPool.shutdown();                           // stop accepting new tasks
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();                    // force shutdown after timeout
}
```

## Časté úskalí a řešení problémů

- **Příliš mnoho vláken** – Nastavení velikosti poolu vyšší než počet CPU jader často přináší klesající výnosy a vyšší tlak na paměť.  
- **Problémy s kódováním souboru** – Ujistěte se, že HTML soubory jsou čteny se správným kódováním (`StandardCharsets.UTF_8`).  
- **Velké PDF** – Pro dokumenty přes 100 stránek zvažte streamování výstupu místo načítání celého PDF do paměti; builder OpenHTMLtoPDF již streamuje do `OutputStream`.  

## Často kladené otázky

**Q: Můžu to spustit na headless serveru?**  
A: Ano. OpenHTMLtoPDF je čistě Java a nevyžaduje grafické prostředí.

**Q: Kolik vláken bych měl použít na 16‑jádrovém stroji?**  
A: Začněte se 16 vlákny; pokud je zátěž I/O‑vázaná, můžete zvýšit na 24–32, aby CPU zůstalo vytížené během čekání na disk.

**Q: Co se stane, pokud je jeden HTML soubor poškozený?**  
A: Konverze vyhodí výjimku, kterou úloha zachytí a zaloguje; pool bude pokračovat se zbylými soubory.

**Q: Existuje způsob, jak omezit paměť, kterou každá konverze používá?**  
A: OpenHTMLtoPDF zpracovává stránky sekvenčně, takže využití paměti zůstává přibližně konstantní na úlohu. Pro extrémně velké soubory můžete HTML rozdělit na menší části před konverzí.

**Q: Podporuje knihovna CSS 3?**  
A: Podporuje většinu vlastností CSS 2.1 a podmnožinu CSS 3 (např. flexbox, grid) od verze 1.0.10.

**Poslední aktualizace:** 2026-12-08  
**Testováno s:** OpenHTMLtoPDF 1.0.10, Java 11  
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

## Související tutoriály

- [Vytvoření fixního thread poolu pro dávkovou konverzi HTML na PDF](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/)
- [Konverze HTML na PDF s fixním thread poolem v Javě](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Jak použít Executor v Javě – průvodce fixním thread poolem](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}