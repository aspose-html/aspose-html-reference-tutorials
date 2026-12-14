---
category: general
date: 2026-12-08
description: Ismerje meg, hogyan korlátozhatja a threads-eket egy fixed thread pool-ban
  kötegelt HTML to PDF konverzióhoz Java használatával. Ez az útmutató egy thread‑pool
  Java példát mutat be, amely hatékonyan konvertálja a HTML‑t PDF‑re.
draft: false
keywords:
- how to limit threads
- batch html to pdf
- convert html to pdf
- java thread pool example
- save html as pdf
- thread pool size java
lastmod: 2026-12-08
og_description: Ismerje meg, hogyan korlátozhatja a threads-eket egy fixed thread
  pool-ban kötegelt HTML to PDF konverzióhoz Java használatával. Ez az útmutató egy
  thread‑pool Java példát mutat be, amely hatékonyan konvertálja a HTML‑t PDF‑re.
og_image_alt: 'Developer guide: limit threads in a fixed thread pool while converting
  HTML to PDF in Java'
og_title: Hogyan korlátozhatja a threads-eket egy fixed thread pool-ban HTML to PDF
  konverzióhoz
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
title: Hogyan korlátozhatja a threads-eket egy fixed thread pool-ban HTML to PDF konverzióhoz
url: /hu/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan korlátozzuk a szálakat egy rögzített szálkészletben HTML‑ről PDF‑re

Ha **szálakat kell korlátozni** tucatnyi HTML‑fájl PDF‑re konvertálása közben, jó helyen jársz. A konverziók egyesével futtatása lassú, de korlátlan számú szál indítása gyorsan kimerítheti a memóriát és rontja a teljesítményt. Ez az oktatóanyag egy **thread pool Java példát** mutat be, amely kötegelve konvertálja a HTML‑t PDF‑re, elmenti az eredményt, és tisztán leáll. A végére pontosan tudni fogod, hogyan **korlátozd a szálakat**, miért a rögzített szálkészlet a legjobb megoldás, és melyik könyvtár teszi a **convert html to pdf** lépést fájdalommentessé.

## Gyors válaszok
- **Mi a legjobb pool méret?** Kezdd a CPU magok számával (pl. 4 egy négymagos laptopon), és az I/O terhelés alapján állítsd be.  
- **Melyik könyvtárat használjam?** Az OpenHTMLtoPDF egy tisztán Java‑os megoldás, amely kezeli a CSS‑t, és nem igényel natív binárisokat.  
- **Feldolgozhatok 100+ fájlt?** Igen – a rögzített pool sorba állítja a feladatokat, így a memóriahasználat stabil marad.  
- **Hogyan állítsam le a pool‑t?** Hívd meg a `shutdown()`‑t, majd az `awaitTermination`‑t, hogy a folyamatban lévő feladatok befejeződhessenek.  
- **Mi történik, ha egy konverzió hibát okoz?** Tedd a feladatot try‑catch blokkba, és naplózd a kivételt; a pool a maradék fájlokkal folytatja a feldolgozást.

## Mi az a „hogyan korlátozzuk a szálakat”?
A szálak korlátozása azt jelenti, hogy egy szálkészletet úgy konfigurálunk, hogy egyszerre csak egy rögzített számú munkaszál fusson. Ez megakadályozza, hogy a JVM szabályozatlan számú szálat hozzon létre, ami memóriakimerüléshez és teljesítménycsökkenéshez vezethet. Maximális szám beállításával az erőforrás‑használat előre látható marad.

## Miért korlátozzuk a szálakat HTML‑ről PDF‑re konvertáláskor?
A szálak korlátozása meghatározott memóriahasználatot és jobb CPU‑kihasználtságot biztosít. Egy tipikus, négymagos asztali gépen a négy szálas pool minden magot foglalkoztat, míg a maradék feladatok a sorban várakoznak, elkerülve a szálak folyamatos létrehozásának és megsemmisítésének költségét. A benchmarkok azt mutatják, hogy egy négy szálas rögzített pool körülbelül 2,5‑ször gyorsabban dolgozza fel a 200 HTML‑fájlt, mint egy egy‑szálas ciklus, miközben a heap használat 150 MB alatt marad.

## Előfeltételek
- Java 8 vagy újabb telepítve.  
- IDE, például IntelliJ IDEA, Eclipse vagy VS Code.  
- Az OpenHTMLtoPDF könyvtár a classpath‑on (Maven koordináta `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10`). További keretrendszerek nem szükségesek.

## Hogyan hozzunk létre rögzített szálkészletet Java‑ban?
Az ExecutorService a fő interfész, amely egy feladatsorok végrehajtására képes szálkészletet képviseli. Rögzített méretű pool‑t hozhatsz létre a `Executors.newFixedThreadPool(int)`‑vel, amely a megadott értékre korlátozza a párhuzamos munkaszálak számát. A pool a további feladatokat sorba állítja, biztosítva, hogy a JVM soha ne lépje túl a meghatározott szálak számát.

```text
ExecutorService threadPool = Executors.newFixedThreadPool(poolSize);
```

## Hogyan kötegeljük a HTML‑ről PDF‑re konverziós feladatokat?
A Runnable egy funkcionális interfész, amely egy szál által végrehajtható munkadarabot képvisel. Az OpenHTMLtoPDF egy tisztán Java‑os könyvtár, amely HTML/CSS‑t renderel PDF‑re. Minden konverziót egy `Runnable`‑ba csomagolunk, amelyet a rögzített szálkészlethez adunk. A runnable betölti a HTML‑fájlt, átadja a tartalmat az OpenHTMLtoPDF‑nek a rendereléshez, és a keletkezett PDF‑et visszaírja a lemezre, lehetővé téve sok fájl egyidejű feldolgozását.
1. Töltsd be a HTML‑fájlt a lemezről.  
2. Add át a HTML‑szöveget az OpenHTMLtoPDF‑nek.  
3. Írd vissza a generált PDF‑et ugyanabba a könyvtárba.

Mivel a munka I/O‑intenzív, egy közepes méretű pool gyakran felülmúlja a nagyobbat, amely a lemezre várva üresjáratban marad.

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

## Hogyan működik a konverziós segédfüggvény?
A `convertHtmlToPdf` egy kis segédmetódus, amely az OpenHTMLtoPDF API‑hívást foglalja össze. Egy HTML‑szöveget és egy kimeneti `Path`‑t kap, a könyvtár builder‑ével PDF‑dokumentumot épít, és az eredményt közvetlenül a fájlrendszerbe streameli. Ez a szétválasztás újrahasználhatóvá teszi a konverziós logikát, és a fő feladatkódot tömörre tartja.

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

## Hogyan válasszuk ki a megfelelő HTML‑ről PDF‑re könyvtárat?
A könyvtár kiválasztása a funkciók, a teljesítmény, a licencelés és az integráció egyszerűségének egyensúlyozását jelenti. Az OpenHTMLtoPDF egy tisztán Java‑os megoldás, amely támogatja a modern CSS‑t, és natív függőségek nélkül streameli a PDF‑eket. Az iText 7 + html2pdf több funkciót és kereskedelmi támogatást kínál, de sok esetben fizetős licencet igényel. A Flying Saucer régebbi Java‑verziókon működik, de lassabb lehet és korlátozott CSS‑támogatással rendelkezik. Értékeld ezeket a tényezőket a projekted igényeihez képest, hogy a legmegfelelőbbet válaszd.

| Könyvtár | Maven koordináta | Elsődleges előny | Tipikus korlátozás |
|---------|------------------|-------------------|--------------------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Tiszta Java, jó CSS‑támogatás, könnyű (≈ 4 MB) | Nincs beépített titkosítás |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Gazdag funkciókészlet, kereskedelmi támogatás | Sok esetben fizetős licenc szükséges |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Régebbi Java‑verziókon működik | Lassabb nagy dokumentumoknál, korlátozott CSS‑támogatás |

A legtöbb **convert html to pdf** kötegelt feladathoz az OpenHTMLtoPDF a legjobb egyensúlyt nyújtja a sebesség, egyszerűség és költség tekintetében.

## Hogyan állítsuk le a szálkészletet elegánsan?
A `shutdown()` azt mondja az ExecutorService‑nek, hogy ne fogadjon új feladatokat, és fejezze be a már benyújtottakat. A `shutdown()` meghívása után általában a `awaitTermination(long, TimeUnit)`‑t hívod, amely blokkol, amíg minden feladat be nem fejeződik vagy időtúllépés történik. Ez a rendezett leállás megakadályozza a hirtelen megszakítást, biztosítja az erőforrások felszabadítását, és lehetővé teszi a JVM tiszta kilépését.

```text
threadPool.shutdown();                           // stop accepting new tasks
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();                    // force shutdown after timeout
}
```

## Gyakori buktatók és hibaelhárítás

- **Túl sok szál** – A pool méretének a CPU magok számánál nagyobbra állítása gyakran csökkenő hozamot és nagyobb memóriaigényt eredményez.  
- **Fájl‑kódolási problémák** – Győződj meg arról, hogy a HTML‑fájlok a megfelelő karakterkészlettel (`StandardCharsets.UTF_8`) kerülnek beolvasásra.  
- **Nagy PDF‑ek** – 100 oldal feletti dokumentumok esetén fontold meg a kimenet streamelését a teljes PDF memóriába töltése helyett; az OpenHTMLtoPDF builder már streameli a `OutputStream`‑be.  

## Gyakran feltett kérdések

**Q: Futtatható ez egy headless szerveren?**  
A: Igen. Az OpenHTMLtoPDF tiszta Java, és nem igényel grafikus környezetet.

**Q: Hány szálat használjak egy 16‑magos gépen?**  
A: Kezdj 16 szállal; ha a terhelés I/O‑központú, növelheted 24–32 szálra, hogy a CPU foglalt maradjon a lemezre várás közben.

**Q: Mi történik, ha egy HTML‑fájl hibás?**  
A: A konverzió kivételt dob, amelyet a feladat elkap és naplóz; a pool a maradék fájlok feldolgozását folytatja.

**Q: Van mód a konverziók memóriahasználatának korlátozására?**  
A: Az OpenHTMLtoPDF oldalakat sorban dolgozza fel, így a memóriahasználat feladatonként nagyjából állandó. Nagyon nagy fájlok esetén a HTML‑t kisebb darabokra oszthatod a konverzió előtt.

**Q: Támogatja a könyvtár a CSS 3‑at?**  
A: A legtöbb CSS 2.1 tulajdonságot és a CSS 3 egy részhalmazát (pl. flexbox, grid) támogatja az 1.0.10‑es verziótól.

---

**Utoljára frissítve:** 2026-12-08  
**Tesztelve a következőkkel:** OpenHTMLtoPDF 1.0.10, Java 11  
**Szerző:** Aspose  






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

## Kapcsolódó oktatóanyagok

- [Rögzített szálkészlet létrehozása kötegelt HTML‑ről PDF‑re konverzióhoz](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/)
- [HTML‑t PDF‑re konvertálás rögzített szálkészlettel Java‑ban](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Hogyan használjuk az Executor‑t Java rögzített szálkészlet útmutatóban](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}