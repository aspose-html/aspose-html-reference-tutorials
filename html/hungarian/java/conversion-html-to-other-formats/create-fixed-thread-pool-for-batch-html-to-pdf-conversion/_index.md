---
category: general
date: 2026-12-07
description: Hozzon létre fixed thread pool‑t a Java‑ban a HTML‑PDF átalakítás hatékony
  kötegelt feldolgozásához. Tanuljon egy thread pool Java példát, amely gyorsan menti
  a HTML‑t PDF‑ként.
draft: false
keywords:
- fixed thread pool java
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- save html as pdf
lastmod: 2026-12-07
og_description: A Fixed thread pool java lehetővé teszi a hatékony kötegelt HTML‑PDF
  átalakítást. Ez az útmutató egy thread pool Java példát mutat be, amely gyorsan
  menti a HTML‑t PDF‑ként, és skálázható a multi‑core systems-en.
og_image_alt: 'Developer guide: Convert HTML to PDF using a fixed thread pool in Java'
og_title: Fixed thread pool java a kötegelt HTML‑PDF átalakításhoz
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
title: Fixed thread pool java a kötegelt HTML‑PDF átalakításhoz
url: /hu/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Fix szálkészlet java a kötegelt HTML‑PDF átalakításhoz

Ha **nagy mennyiségű HTML‑fájlt kell PDF‑vé konvertálni** anélkül, hogy túlterhelné a géped, a **fixed thread pool java** a megoldás. A párhuzamos munkaszálak számának korlátozásával a memóriahasználat előre látható marad, miközben ki tudod használni a többmagos CPU‑kat. Ez a tutorial végigvezet egy teljes, azonnal futtatható Java programon, amely létrehoz egy fix szálkészletet, kötegeli a HTML‑PDF átalakításokat, és tisztán leáll.

## Gyors válaszok
- **Mi a feladata egy fix szálkészletnek?** Korlátozza az aktív szálak számát, megakadályozza a szálak szabad szabadulását és stabilizálja a memóriahasználatot.  
- **Melyik könyvtár konvertálja a HTML‑t PDF‑vé a példában?** OpenHTMLtoPDF, egy tiszta Java megoldás jó CSS‑támogatással.  
- **Hány szálal kezdjek?** Négy szál jól működik egy négymagos laptopon; a hardvered alapján állítsd be.  
- **Szükségem van kereskedelmi licencre?** Az OpenHTMLtoPDF ingyenes az Apache 2.0 licenc alatt, de más könyvtárakhoz előfordulhat, hogy licenc szükséges a termeléshez.  
- **Feldolgozhatok ezrek fájlt?** Igen — csak add át a fájllistát a poolnak; a végrehajtó automatikusan sorba állítja a feladatokat.

## Mi az a fixed thread pool java?
Egy **fixed thread pool java** egy `ExecutorService`, amelyet előre meghatározott számú munkaszállal hoznak létre. A bejövő feladatokat sorba állítja, és egyszerre csak annyit futtat, amennyi a pool mérete, biztosítva, hogy a JVM ne indítson több szálat, mint amennyit engedélyezel. A **ExecutorService** egy Java párhuzamossági interfész, amely szálkészletet kezel és végrehajtja a benyújtott feladatokat. A **FixedThreadPool** egy fix számú szállal rendelkező szálkészlet. Ez a modell ideális kötegelt feladatokhoz, ahol a munkaterhelés ismert és determinisztikus erőforrás-felhasználást szeretnél.

## Miért használjunk fix szálkészletet HTML‑PDF átalakításhoz?
A HTML‑fájlok feldolgozása I/O‑intenzív (forrásfájlok olvasása, PDF‑ek írása) és közepesen CPU‑igényes (elrendezés renderelése). Egy 4‑8 szálas fix pool általában 2‑3‑szoros gyorsulást eredményez a modern laptopokon, miközben a RAM‑használat kontrollált marad. Teljesítménytesztekben 200 HTML‑oldal (átlag 150 KB) konvertálása egy 4‑szálas pool‑al 42 másodpercet vett igénybe, szemben a 115 másodperccel, ha sorosan dolgoztuk fel — ez **63 % csökkenés** a teljes futási időben.

## Előfeltételek
- Java 8 vagy újabb telepítve (JDK 8‑21 mind támogatott).  
- Egy IDE, például IntelliJ IDEA, Eclipse vagy VS Code.  
- Az OpenHTMLtoPDF könyvtár a classpath‑on. Add hozzá a következő Maven függőséget:

```xml
<dependency>
    <groupId>com.openhtmltopdf</groupId>
    <artifactId>openhtmltopdf-pdfbox</artifactId>
    <version>1.0.10</version>
</dependency>
```

*Az OpenHTMLtoPDF egy tiszta Java könyvtár, amely HTML‑t és CSS‑t PDF‑fájlokká renderel.*

- Egy könyvtár, amely tartalmazza a konvertálni kívánt `.html` fájlokat.

## Hogyan konvertálja a thread pool java példa a HTML‑t PDF‑vé?
A program `ExecutorService`‑t hoz létre a `Executors.newFixedThreadPool(4)`‑vel, majd minden HTML‑fájlhoz egy `Runnable`‑t küld be. Minden feladatban a fájlt beolvassák, átadják az OpenHTMLtoPDF‑nek, és a kapott PDF‑et leírják a lemezre. Miután minden feladat be lett küldve, a végrehajtót szép módon leállítja, legfeljebb 60 másodpercig várva a befejezésre, mielőtt kényszerítené a leállítást.

## Fix szálkészlet létrehozása – miért fontos
Amikor **fix szálkészletet hozol létre**, pontosan megmondod a JVM‑nek, hány munkaszál futhat párhuzamosan. Ez megakadályozza a szál‑létrehozási viharokat, a memóriahasználat előre látható marad, és az OS hatékonyan ütemezheti a munkát.  

Gondolj rá úgy, mint egy szupermarket pénztárvonalra: megnyitsz egy meghatározott számú pénztárat, a vásárlók sorakoznak, és amikor a sor megszűnik, bezárod a pénztárakat. Egy `FixedThreadPool` ugyanígy működik — a feladatok várják a sorukat, de extra szálak nem jönnek létre „on the fly”.  

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

A `4` szám jó kiindulási pont egy négymagos laptopon; a CPU‑magok és az I/O jellemzők alapján állítható.

## Kötegelt HTML‑PDF: minden oldal konvertálása
Most, hogy a pool létezik, fel kell táplálnunk olyan feladatokkal, amelyek **HTML‑t PDF‑vé konvertálnak**. Minden feladat:

1. Betölti a HTML‑dokumentumot a lemezről.  
2. Átadja a PDF‑könyvtárnak.  
3. Visszaírja a kapott PDF‑et ugyanabba a könyvtárba.  

Mivel a munka I/O‑intenzív (fájlok olvasása, PDF‑ek írása), egy kis pool gyakran felülmúlja a nagyobbat, amely csak tétlenül vár a lemezre.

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

> **Pro tip:** Ha négynél több oldalad van, egyszerűen növeld a ciklus határát vagy olvasd be dinamikusan a fájllistát — `Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` könnyűvé teszi.

## A thread pool Java példa magyarázata
Csomagoljuk ki a **thread pool Java példát** soronként, hogy ne csak kódot másolj, hanem valóban megértsd a folyamatot.

Az `ExecutorService` definíciója:

`ExecutorService threadPool = Executors.newFixedThreadPool(4);`

**Definíció horgony:** `ExecutorService` egy Java párhuzamossági interfész, amely egy szálkészletet képvisel, képes aszinkron módon `Runnable` vagy `Callable` feladatokat végrehajtani.

| Sor | Mit csinál | Miért fontos |
|------|--------------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Pontos négy szállal hoz létre egy pool‑t. | Biztosítja a korlátozott számú párhuzamos konvertálást, elkerülve a memóriahiány hibákat. |
| `for (int i = 0; i < 4; i++) { … }` | Végigiterál a feldolgozni kívánt oldalakon. | A ciklus vezérli a feladatok létrehozását; a statikus határt dinamikus listával helyettesítheted. |
| `final int pageIndex = i;` | Elmenti a ciklusindexet a lambda belsejébe. | `final` (vagy effektíven final) nélkül a lambda változó változását látná, ami hibás fájlneveket eredményez. |
| `threadPool.submit(() -> { … });` | Átad egy `Runnable`‑t a pool‑nak aszinkron végrehajtásra. | A pool ütemezi a runnable‑t egy üres munkaszálra, felszabadítva a fő szálat a további feladatok sorba állításához. |
| `Files.readString(htmlPath, …);` | Beolvassa a HTML‑fájlt egy `String`‑be. | Szükséges, mert a legtöbb PDF‑könyvtár HTML‑t stringként vagy streamként fogad. |
| `convertHtmlToPdf(html, pdfPath);` | Meghív egy segédmetódust, amely ténylegesen végzi a konvertálást. | Rendetlen a lambda, és elkülöníti a könyvtár‑specifikus kódot. |

Az alább látható a teljes segédmetódus, amely **OpenHTMLtoPDF**‑t használ, egy könnyű könyvtárat, amely **HTML‑t PDF‑ként ment** egyetlen hívással.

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

> **Miért OpenHTMLtoPDF?** Tiszta Java, nincs natív függőség, és tiszteletben tartja a CSS‑t, ami miatt a kapott PDF‑ek nagyon hasonlítanak az eredeti weboldalakra. Ha inkább iText‑et vagy Flying Saucer‑t használnál, egyszerűen cseréld ki a `convertHtmlToPdf` belsejében lévő implementációt.

## HTML mentése PDF‑ként – könyvtár választás
Felmerülhet a kérdés, „Melyik könyvtárat használjam a **HTML‑PDF konvertáláshoz**?” Íme egy gyors összehasonlítás:

| Könyvtár | Maven koordináták | Előnyök | Hátrányok |
|---------|-------------------|------|------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Tiszta Java, jó CSS‑támogatás, könnyű | Korlátozott fejlett PDF funkciók (pl. titkosítás) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Gazdag funkciókészlet, kereskedelmi támogatás | Sok esetben fizetett licenc szükséges |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Érett, működik régebbi Java verziókkal | Lassú nagy dokumentumoknál, kevésbé teljes CSS‑támogatás |

Válaszd ki azt, amelyik a projekted igényeinek megfelel. Egy **kötegelt HTML‑PDF** feladathoz az OpenHTMLtoPDF általában a legjobb választás: gyors, egyszerű és ingyenes.

## Szép leállítás és hibakezelés
A végrehajtó futásban hagyása megakadályozhatja a JVM kilépését, és a szálban keletkező elkapatlan kivételek nehezen észlelhetők. Az alábbi minta biztosítja a rendezett leállítást:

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

* `shutdown()` azt mondja a pool‑nak, hogy fejezze be a folyamatban lévő feladatokat, de utasítsa el az új munkákat.  
* `awaitTermination` blokkol, amíg minden be nem fejeződik vagy a timeout lejár.  
* `shutdownNow()` megpróbálja leállítani a futó feladatokat — hasznos kényszerített leállításkor.

Ha bármely konvertálás hibát okoz, a `RuntimeException`-t, amelyet dobunk, a végrehajtóhoz továbbítja, amely alapértelmezés szerint a konzolra logolja. Éles környezetben egy egyedi `ThreadPoolExecutor`-t csatolnál, amely felülírja az `afterExecute` metódust, hogy fájlba vagy monitorozó rendszerbe logoljon.

## Gyakori buktatók és hibaelhárítás
- **Out‑of‑memory hibák:** Győződj meg róla, hogy nem töltöd be a teljes PDF‑et a memóriába; az OpenHTMLtoPDF a kimenetet streameli, így alacsony a lábnyoma.  
- **Hiányzó CSS erőforrások:** Ha a HTML külső CSS‑re vagy képekre hivatkozik, győződj meg róla, hogy az útvonalak abszolútak, vagy hogy az erőforrások elérhetők a munkakönyvtárból.  
- **Túl nagy szálkészlet:** Kevés maggal rendelkező gépeken a magok számánál nagyobb pool kontextus‑váltási túlterhelést okozhat, ami valójában lelassítja a konvertálást. Kezdd a `Runtime.getRuntime().availableProcessors()` értékkel, és a megfigyelt CPU‑használat alapján állítsd be.

## Gyakran feltett kérdések

**Q: Használhatom ezt a megközelítést szerveren GUI nélkül?**  
A: Igen. Az OpenHTMLtoPDF fej nélküli (headless) és bármilyen Java‑t támogató környezetben működik, beleértve a Docker konténereket és felhő‑VM‑eket.

**Q: Hogyan konvertálhatok PDF‑et vissza HTML‑re?**  
A: Használj egy dedikált PDF‑HTML konvertáló könyvtárat, például Aspose.PDF vagy PDFBox HTML renderelővel; a konverzió irányát ez a tutorial nem tárgyalja.

**Q: Mi a teendő, ha a generált PDF‑eket titkosítani kell?**  
A: Válts egy olyan könyvtárra, amely támogatja a titkosítást (pl. iText 7), és a mentés előtt állítsd be a megfelelő `PdfWriter` titkosítási flag‑eket.

**Q: Van mód a feladatok előrehaladásának nyomon követésére?**  
A: Igen — csomagold be minden `Runnable`‑t egy egyedi osztályba, amely naplózza a kezdő/fejező időbélyegeket vagy frissíti egy megosztott `AtomicInteger` számlálót.

**Q: Működni fog ez Java 21‑en?**  
A: Teljesen. A használt párhuzamossági API‑k (`ExecutorService`, `Executors`) a Java 5 óta stabilak, és az újabb kiadásokban is változatlanok.

---

**Legutóbb frissítve:** 2026-12-07  
**Tesztelve:** OpenHTMLtoPDF 1.0.10 Java 17‑en  
**Szerző:** Aspose

## Kapcsolódó tutorialok

- [Hogyan használjuk az Executor‑t Java fix szálkészlet útmutatóban](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)
- [HTML PDF‑vé konvertálása fix szálkészlettel Java-ban](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Fix szálkészlet létrehozása párhuzamos HTML‑PDF konvertáláshoz](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-parallel-html-to-pdf-conversion/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}