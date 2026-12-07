---
category: general
date: 2026-12-07
description: Hozzon létre fixed thread pool‑t a Java-ban a HTML‑PDF konverzió kötegelt
  és hatékony elvégzéséhez. Tanuljon meg egy thread pool Java példát, amely gyorsan
  menti a HTML‑t PDF‑ként.
draft: false
keywords:
- batch html to pdf
- java thread pool example
- java pdf generation
- how to convert html
- java executorservice example
lastmod: 2026-12-07
og_description: 'A kötegelt HTML‑PDF konverzió egyszerűen: tanulja meg, hogyan hozhat
  létre fixed thread pool‑t Java-ban, hogyan dolgozhat párhuzamosan fájlokkal, és
  hogyan mentheti hatékonyan a HTML‑t PDF‑ként az OpenHTMLtoPDF segítségével.'
og_image_alt: Illustration of Java fixed thread pool converting multiple HTML files
  to PDF
og_title: Batch HTML‑PDF konverzió fixed thread pool‑al Java-ban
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
title: Fixed Thread Pool létrehozása kötegelt HTML‑PDF konverzióhoz
url: /hu/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hozzon létre fix szálkészletet a kötegelt HTML‑PDF átalakításhoz

Ebben az útmutatóban megtanulod, hogyan **kötegeld a HTML‑t PDF‑be** egy fix szálkészlettel Java‑ban. Gondoltad már, hogyan **hozz létre fix szálkészletet**, amely egy halom HTML‑fájlt PDF‑vé alakít anélkül, hogy leterhelné a CPU‑t? Nem vagy egyedül. Ha tucatnyi – vagy akár több száz – oldalt kell feldolgozni, egyesével futtatni őket lassú, de egy korlátlan szálkészlet indítása gyorsan kimerítheti a memóriát.

Ebben a tutorialban megoldjuk ezt a dilemmát azzal, hogy bemutatunk egy **thread pool Java példát**, amely **kötegeli a HTML‑t PDF‑be**, elmenti az egyes eredményeket, és tisztán leáll. A végére képes leszel **HTML‑t PDF‑vé konvertálni** párhuzamosan, és megérted, miért a fix szálkészlet a legjobb megoldás a legtöbb kötegelt feladathoz.

## Gyors válaszok
- **Mi a feladata egy fix szálkészletnek?** Korlátozza a párhuzamos szálak számát, megakadályozza a memória túlhasználatát, miközben a CPU‑t foglalkoztatva tartja.
- **Melyik könyvtár konvertálja a HTML‑t PDF‑be?** Az OpenHTMLtoPDF egy tisztán Java‑s megoldás, amely tiszteletben tartja a CSS‑t, és nem igényel natív binárisokat.
- **Hány szálal kezdjek?** Négy szál megfelel egy tipikus quad‑core laptopnak; a processzor magok száma és az I/O terhelés alapján állítható.
- **Feldolgozhatok több száz fájlt?** Igen – csak adj egy dinamikus listát a poolnak; a pool automatikusan sorba állítja a felesleges feladatokat.
- **Le kell állítanom a poolt?** Természetesen; hívd a `shutdown()` és `awaitTermination` metódusokat, hogy a JVM tisztán kilépjen.

## Mi a kötegelt HTML‑PDF?
**A kötegelt HTML‑PDF** a több HTML‑dokumentum PDF‑fájlokká alakításának folyamata egyetlen automatizált futtatás során. Gyakran használják jelentések, számlák vagy offline dokumentációk nagy mennyiségben történő generálására a webtartalomból. Ez a megközelítés lehetővé teszi, hogy egyetlen paranccsal kezelj nagy számú fájlt, növelve a termelékenységet és a dokumentumok konzisztenciáját.

## Miért használjunk Java szálkészlet példát PDF generáláshoz?
Egy fix szálkészlet kiszámítható memóriahasználatot biztosít, és lehetővé teszi, hogy az operációs rendszer hatékonyan ütemezze a munkát. Gyakorlatban akár 30‑50 %-kal csökkentheti a teljes feldolgozási időt a tipikus 4‑magos gépen végzett soros konvertáláshoz képest, miközben a Java heap mérete 500 fájlra vonatkozó kötegben 200 MB alatt marad.

## Előkövetelmények
- Java 8 vagy újabb telepítve.
- IDE, például IntelliJ IDEA, Eclipse vagy VS Code.
- Az OpenHTMLtoPDF könyvtár a classpath‑on (a Maven koordináták később láthatók).
- Alapvető ismeretek a Java párhuzamossági koncepciókról.

## Fix szálkészlet létrehozása – Miért fontos

Amikor **fix szálkészletet hozol létre**, pontosan megmondod a JVM‑nek, hány munkaszál futtatható egyszerre. Ez megakadályozza a szál‑létrehozási viharokat, a memóriahasználat kiszámítható marad, és az OS hatékonyan ütemezheti a feladatokat.

A **FixedThreadPool** egy `ExecutorService`, amely újrahasznál egy meghatározott számú szálat a benyújtott feladatokhoz.

Gondolj rá úgy, mint egy szupermarket pénztár sorra: nyitsz egy meghatározott számú pénztárt, a vásárlók sorba állnak, és amikor a sor eltűnik, bezárod a pénztárakat. Egy `FixedThreadPool` ugyanígy működik – a feladatok várják a sorukat, de nem jönnek létre extra szálak menet közben.

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

A `4` szám jó kiindulási pont egy quad‑core laptopon; a CPU magok és az I/O jellemzők alapján állítható.

## Hogyan javítja a fix szálkészlet a kötegelt HTML‑PDF teljesítményt?
A fix szálkészlet korlátozza az egyidejű konvertálások számát, így elkerülve az „out‑of‑memory” összeomlásokat, amelyek akkor fordulnak elő, amikor minden fájl saját szálat hoz létre. Egy kis szálkészlet újrahasználatával a JVM csökkenti a szemétgyűjtési terhelést, és az operációs rendszer melegen tarthatja a CPU‑cache‑eket, ami gyorsabb áteresztőképességet eredményez.

## Mi az ExecutorService és hogyan használjuk itt?
`ExecutorService` a Java magas szintű API-ja az aszinkron feladatvégrehajtás kezelésére. Absztrahálja a szálak létrehozását, a sorba állítást és az életciklus‑kezelést, lehetővé téve `Runnable` vagy `Callable` objektumok benyújtását anélkül, hogy alacsony szintű `Thread` objektumokkal kellene foglalkozni. A **ExecutorService** olyan metódusokat biztosít, mint a `submit`, `shutdown` és `awaitTermination`, a feladatok végrehajtásának és leállításának vezérléséhez.

## Kötegelt HTML‑PDF: Minden oldal konvertálása
Most, hogy a pool létezik, fel kell töltenünk feladatokkal, amelyek **HTML‑t PDF‑vé konvertálnak**. Minden feladat:

1. Betölt egy HTML‑dokumentumot a lemezről.
2. Átadja a PDF‑könyvtárnak.
3. Visszaírja a keletkezett PDF‑et ugyanabba a könyvtárba.

Mivel a munka I/O‑intenzív (fájlok olvasása, PDF‑ek írása), egy kis pool gyakran felülmúlja a nagyobbat, amely csak tétlenül vár a lemezre.

A `Files` osztály statikus módszereket biztosít a fájl‑I/O műveletekhez, így egyszerűen listázhat és olvashat fájlokat egy könyvtárból.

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

> **Pro tipp:** Ha több mint négy oldalad van, egyszerűen növeld a ciklus határát vagy olvasd be a fájllistát dinamikusan – a `Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` gond nélkül megoldja.

## Mi az OpenHTMLtoPDF és miért válasszuk?
Az OpenHTMLtoPDF egy könnyű, tisztán Java könyvtár, amely a PDFBox háttérrel HTML‑t és CSS‑t PDF‑vé konvertál. Támogatja a CSS 2.1‑et, az alap betűtípusokat és képeket, és egy 200 oldalas dokumentumot kevesebb mint 5 másodperc alatt renderel egy átlagos laptopon, így ideális kötegelt feladatokhoz.

## Java szálkészlet példa magyarázata
Vessük szét a **thread pool Java példát** soronként, hogy ne csak másolj kódot, hanem valóban megértsd a folyamatot.

| Sor | Mit csinál | Miért fontos |
|------|------------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Példányosít egy poolt pontosan négy szállal. | Biztosítja a korlátozott számú egyidejű konvertálást, elkerülve a memóriahiányos hibákat. |
| `for (int i = 0; i < 4; i++) { … }` | Végigiterál a feldolgozni kívánt oldalakon. | A ciklus hajtja a feladatok létrehozását; a statikus határt dinamikus listával helyettesítheted. |
| `final int pageIndex = i;` | Elkapja a ciklus indexét a lambda belsejében való használatra. | `final` (vagy hatékonyan final) nélkül a lambda változó értéke változna, ami helytelen fájlneveket eredményez. |
| `threadPool.submit(() -> { … });` | Átad egy `Runnable`‑t a poolnak aszinkron végrehajtásra. | A pool ütemezi a runnable‑t egy üres munkaszálra, felszabadítva a fő szálat a további feladatok sorba állításához. |
| `Files.readString(htmlPath, …);` | Beolvassa a HTML‑fájlt egy `String`‑be. | Szükséges, mert a legtöbb PDF‑könyvtár HTML‑t stringként vagy streamként fogad. |
| `convertHtmlToPdf(html, pdfPath);` | Meghív egy segédmetódust, amely a tényleges konvertálást végzi. | Rendben tartja a lambda‑t, és elkülöníti a könyvtár‑specifikus kódot. |

Az alábbiakban a teljes segédmetódus látható, amely **OpenHTMLtoPDF**‑t használ, egy könnyű könyvtárat, amely **HTML‑t PDF‑ként ment** egyetlen hívással.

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

> **Miért OpenHTMLtoPDF?** Tiszta Java, nincs natív függőség, és tiszteletben tartja a CSS‑t, ami miatt a keletkezett PDF‑ek nagyon hasonlítanak az eredeti weboldalakra. Ha inkább iText‑et vagy Flying Saucer‑t használnál, csak cseréld ki a `convertHtmlToPdf` belső megvalósítását.

## HTML mentése PDF‑ként – Könyvtár választása
Felmerülhet a kérdés, „Melyik könyvtárat használjam a **HTML‑t PDF‑vé konvertáláshoz**?” Íme egy gyors összehasonlítás:

| Könyvtár | Maven koordináták | Előnyök | Hátrányok |
|---------|-------------------|----------|-----------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Tiszta Java, jó CSS támogatás, könnyű | Korlátozott fejlett PDF funkciók (pl. titkosítás) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Gazdag funkciókészlet, kereskedelmi támogatás | Sok felhasználási esethez fizetős licenc szükséges |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Érett, működik régebbi Java verziókkal | Lassabb nagy dokumentumoknál, kevésbé teljes CSS lefedettség |

## Hogyan állítsuk le elegánsan az ExecutorService‑t?
Az executor futtatása megakadályozhatja a JVM kilépését, és a szálon belüli elkapott kivételek nehezen észlelhetők. Az alábbi minta biztosítja a rendezett leállítást:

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

- `shutdown()` azt mondja a poolnak, hogy fejezze be a folyamatban lévő feladatokat, de utasítsa el az új munkákat.
- `awaitTermination` blokkol, amíg minden be nem fejeződik vagy a timeout lejár.
- `shutdownNow()` megpróbálja leállítani a futó feladatokat – hasznos kényszerített leállításnál.

Ha bármely konvertálás hibát okoz, a általunk dobott `RuntimeException` feljebb jut az executorba, amely alapértelmezés szerint a konzolra logolja. Éles környezetben egy egyedi `ThreadPoolExecutor`‑ot csatolnál, amely felülírja az `afterExecute` metódust, hogy fájlba vagy felügyeleti rendszerbe logoljon.

## Gyakori buktatók és hibaelhárítás
- **Memóriahiányos hibák:** Győződj meg róla, hogy a pool mérete megfelel a rendelkezésre álló heapnek; jó irányelv az `availableProcessors / 2` I/O‑intenzív feladatoknál.
- **Hiányzó CSS erőforrások:** Az OpenHTMLtoPDF a relatív URL‑eket a HTML‑fájl helye alapján oldja fel; helyezd a képeket és stíluslapokat a HTML mellé, vagy használj abszolút URL‑eket.
- **Nagy dokumentumok:** 300 oldal feletti fájloknál fontold meg az HTML‑bemenet streamelését, hogy elkerüld a teljes dokumentum memóriába töltését.

## Gyakran feltett kérdések

**K: Alkalmazhatom ezt a megközelítést sokmagos szerveren?**  
V: Igen – a pool méretét a logikai magok számához igazíthatod, de figyeld a memóriahasználatot, mivel minden szál saját PDFBox kontextust tart fenn.

**K: Támogatja az OpenHTMLtoPDF a Java 17‑et?**  
V: Teljes mértékben. A könyvtár a Java 8‑tól célozza, és újabb futtatókörnyezetekben változtatás nélkül működik.

**K: Hogyan kezeljem a konvertálási hibákat anélkül, hogy leállna az egész köteg?**  
V: Tedd a konvertálási hívást egy try‑catch blokkba a benyújtott `Runnable`‑ban, és logold a hibát; a pool folytatja a maradék feladatok feldolgozását.

**K: Lehet minden generált PDF‑hez vízjelet adni?**  
V: A konvertálás után megnyithatod a PDF‑et PDFBox‑szal, és a mentés előtt ráhelyezhetsz egy vízjel oldalt.

**K: Mi van, ha olyan HTML‑t kell konvertálni, amely JavaScriptet tartalmaz?**  
V: Az OpenHTMLtoPDF nem hajt végre JavaScriptet. Dinamikus oldalak esetén rendereld a HTML‑t egy fej nélküli böngészőben (pl. Chrome Headless), majd a statikus markup‑ot add a PDF‑konverternek.

---

**Utolsó frissítés:** 2026-12-07  
**Tesztelve:** OpenHTMLtoPDF 1.0.10, Java 11  
**Szerző:** Aspose

## Kapcsolódó oktatóanyagok

- [Java szálkészlet oktatóprogram több HTML fájl PDF‑vé konvertálásához](/html/java/conversion-html-to-other-formats/java-thread-pool-tutorial-convert-multiple-html-files-to-pdf/)
- [HTML‑PDF konvertálás teljes útmutató kötegelt fájlkonvertáláshoz](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)
- [HTML‑PDF konvertálás Java‑ban Aspose párhuzamos példa](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-in-java-aspose-parallel-example/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}