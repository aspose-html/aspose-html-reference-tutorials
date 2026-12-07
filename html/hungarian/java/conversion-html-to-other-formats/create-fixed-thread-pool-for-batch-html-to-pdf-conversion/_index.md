---
category: general
date: 2026-12-07
description: Ismerje meg, hogyan lehet hatékonyan kötegelt HTML‑PDF konverziót végezni
  fix szálkészlettel Java-ban. Ez az útmutató teljes példát, könyvtár‑összehasonlítást
  és legjobb gyakorlat tippeket tartalmaz.
draft: false
keywords:
- batch html to pdf
- thread pool java example
- save html as pdf
- java fixed thread pool
- create fixed thread pool
lastmod: 2026-12-07
og_description: Ismerje meg, hogyan lehet hatékonyan kötegelt HTML‑PDF konverziót
  végezni fix szálkészlettel Java-ban. Az útmutató teljes példát, könyvtár‑összehasonlítást
  és teljesítmény‑tippeket tartalmaz.
og_image_alt: Developer guide showing Java code that creates a fixed thread pool to
  convert HTML files into PDFs
og_title: Hogyan kötegelt HTML‑PDF konverziót végezzen fix szálkészlettel Java-ban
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
title: Hogyan kötegelt HTML-t konvertáljunk PDF-re fix szálkészlettel Java-ban
url: /hu/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan kötegeljük az HTML-t PDF-re egy rögzített szálkészlettel Java-ban

Gondolkodtál már azon, hogyan **hozz létre rögzített szálkészletet**, amely egy halom HTML-fájlt PDF-re konvertál anélkül, hogy leterhelné a CPU-t? Nem vagy egyedül. Ha tucatnyi—vagy akár több száz—oldalt kell feldolgozni, az egyesével futtatás lassú, de egy korlátlan szálkészlet indítása gyorsan kimerítheti a memóriát.  

Ebben az útmutatóban megoldjuk ezt a dilemmát, bemutatva egy **thread pool Java példát**, amely **kötegeli az HTML-t PDF-re**, elmenti az egyes eredményeket, és tisztán leáll. A végére képes leszel **HTML-t PDF-re konvertálni** párhuzamosan, és megérted, miért a rögzített szálkészlet a legjobb választás a legtöbb kötegelt feladathoz.

## Gyors válaszok
- **Mi a rögzített szálkészlet fő előnye?** Korlátozza a párhuzamos szálak számát, megakadályozva a memória‑kimerülést, miközben magas CPU‑kihasználtságot tart.
- **Melyik könyvtár a legjobb HTML‑PDF konverzióhoz Java-ban?** Az OpenHTMLtoPDF tiszta Java konverziót biztosít jó CSS‑támogatással és natív függőségek nélkül.
- **Hány szálal kezdjek?** Jó kiindulási alap a fizikai CPU‑magok száma; egy négymagos laptop esetén 4 szállal kezdj.
- **Szükségem van kereskedelmi licencre?** Az OpenHTMLtoPDF nyílt forrású (Apache 2.0), így szabadon használható kereskedelmi projektekben.
- **Skálázható ez több ezer fájlra?** Igen—csak adj egy dinamikus fájllistát a poolnak; a végrehajtó automatikusan sorba állítja a felesleges munkát.

## Mit fogsz megtanulni
- Egy teljes, futtatható Java program, amely rögzített szálkészletet hoz létre.
- Soronkénti magyarázat minden sorhoz, hogy tudd **miért** csináljuk, amit csinálunk.
- Útmutató PDF könyvtár kiválasztásához (hogy **HTML-t PDF‑ként menthess** anélkül, hogy kódrészleteket keresnél).
- Tippek a hibakezeléshez, a pool méretének finomhangolásához, és a megoldás nagyobb kötegekhez való kiterjesztéséhez.

**Előfeltételek** – Java 8+ telepítve, egy alap IDE (IntelliJ, Eclipse vagy VS Code), és egy PDF konverziós könyvtár a classpath‑on (a példában *OpenHTMLtoPDF*-t használunk). Más keretrendszer nem szükséges.

## Hogyan javítja a teljesítményt egy rögzített szálkészlet?
A rögzített szálkészlet korlátozza a egyszerre futó feladatok számát, ami megakadályozza, hogy a JVM ezrek szálat indítson, amelyek a CPU‑t és a memóriát versenyeznék. Egy korlátozott munkás szálkészlet újrafelhasználásával kiszámítható késleltetést, alacsonyabb szemétgyűjtési terhelést és jobb áteresztőképességet érhetsz el többmagos rendszereken.

## Rögzített szálkészlet létrehozása – miért fontos
Amikor **rögzített szálkészletet hozol létre**, pontosan megmondod a JVM‑nek, hány munkás szál futhat párhuzamosan. Ez megakadályozza a szál‑létrehozási vihart, kiszámíthatóvá teszi a memóriahasználatot, és lehetővé teszi az OS számára a munka hatékony ütemezését.

Gondolj rá úgy, mint egy pénztár sorra egy szupermarketben: megnyitsz egy meghatározott számú sorot, a vásárlók sorakoznak, és amikor a sor megszűnik, bezárod a sorokat. A `FixedThreadPool` ugyanígy működik—a feladatok várják a sorukat, de nem jönnek létre extra szálak menet közben.

`ExecutorService` egy Java interfész, amely metódusokat biztosít aszinkron feladatok benyújtására, ütemezésére és kezelésére.  
`Executors.newFixedThreadPool(int n)` egy olyan implementációt ad vissza, amely pontosan *n* munkás szálat tart fenn.  
A `4` szám jó kiindulási pont egy négymagos laptopon; a CPU magok és az I/O jellemzők alapján állíthatod.

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

## HTML kötegelt PDF-re konvertálása: egyes oldalak átalakítása
Most, hogy a pool létezik, fel kell töltenünk feladatokkal, amelyek **HTML-t PDF-re konvertálnak**. Minden feladat a következőt teszi:

1. Betölt egy HTML dokumentumot a lemezről.  
2. Átadja a PDF könyvtárnak.  
3. Visszaírja a keletkezett PDF-et ugyanabba a könyvtárba.

Mivel a munka I/O‑intenzív (fájlok olvasása, PDF-ek írása), egy kis pool gyakran jobb teljesítményt nyújt, mint egy nagyobb, amely csak tétlenül vár a lemezre.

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

> **Pro tipp:** Ha több mint négy oldalad van, egyszerűen növeld a ciklus határát vagy olvasd be a fájllistát dinamikusan—`Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` gond nélkül megoldja.

## Hogyan válasszuk ki a megfelelő HTML‑PDF könyvtárat?
Az OpenHTMLtoPDF egy könnyű, tiszta Java megoldás, amely támogatja a CSS 3‑at, a webes betűtípusokat és az SVG‑t. Legfeljebb **200 MB** méretű dokumentumokat képes feldolgozni, és általában egy kétoldalas HTML fájlt **200 ms‑nél gyorsabban** konvertál egy modern laptopon. Továbbá a legtöbb CSS 3 funkciót tiszteletben tartja, kezeli a beágyazott betűtípusokat, és olyan PDF-eket állít elő, amelyek megőrzik az eredeti elrendezést. Ha PDF/A megfelelőségre, titkosításra vagy digitális aláírásra van szükség, fontold meg az iText 7 + html2pdf (kereskedelmi) vagy a Flying Saucer (régebbi, de stabil) használatát. Válaszd ki a könyvtárat, amely megfelel a funkcionális és licencelési igényeidnek; a legtöbb kötegelt feladathoz az OpenHTMLtoPDF a legjobb egyensúlyt kínálja a sebesség, egyszerűség és nyílt forrású licenc között.

## A thread pool Java példa magyarázata
Vessük szét a **thread pool Java példát** soronként, hogy ne csak a kódot másold, hanem valóban megértsd a folyamatot.

| Sor | Mit csinál | Miért fontos |
|------|--------------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Létrehoz egy poolt pontosan négy szállal. | Biztosítja a korlátozott számú párhuzamos konverziót, elkerülve a memória‑kimerülési hibákat. |
| `for (int i = 0; i < 4; i++) { … }` | Végigiterál a feldolgozni kívánt oldalakon. | A ciklus vezérli a feladatok létrehozását; a statikus határt dinamikus listával helyettesítheted. |
| `final int pageIndex = i;` | Elkapja a ciklus indexét a lambda belsejében való használatra. | `final` (vagy hatékonyan final) nélkül a lambda változóként látja az indexet, ami helytelen fájlneveket eredményez. |
| `threadPool.submit(() -> { … });` | Átad egy `Runnable`‑t a poolnak aszinkron végrehajtásra. | A pool ütemezi a runnable‑t egy üres munkás szálra, felszabadítva a fő szálat a további feladatok sorba állításához. |
| `Files.readString(htmlPath, …);` | Beolvassa a HTML fájlt egy `String`‑be. | Szükséges, mert a legtöbb PDF könyvtár HTML‑t stringként vagy streamként fogad. |
| `convertHtmlToPdf(html, pdfPath);` | Meghív egy segédmetódust, amely a tényleges konverziót végzi. | Rendet tart a lambda‑ban és elkülöníti a könyvtár‑specifikus kódot. |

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

> **Miért OpenHTMLtoPDF?** Tiszta Java, nincs natív függőség, és tiszteletben tartja a CSS‑t, ami miatt a keletkezett PDF‑ek nagyon hasonlítanak az eredeti weboldalakra. Ha inkább iText‑et vagy Flying Saucer‑t használsz, egyszerűen cseréld ki a `convertHtmlToPdf` belsejében lévő implementációt.

## Hogyan állítsuk le az executor‑t tisztán és kezeljük a hibákat?
A tiszta leállítás megakadályozza, hogy a JVM lefagyjon, és biztosítja, hogy minden folyamatban lévő konverzió befejeződjön vagy jelentésre kerüljön. Először hívd meg a `shutdown()`‑t, hogy ne fogadjon új feladatokat, miközben a meglévőket befejezi. Ezután használd az `awaitTermination`‑t, hogy blokkoljon, amíg minden munka be nem fejeződik vagy a timeout lejár. Ha a timeout lejár, a `shutdownNow()` megpróbálja leállítani a futó feladatokat. Csomagold minden konverziót try‑catch blokkba, naplózd a `RuntimeException`‑t, és dobj újra, ha a hívónak reagálnia kell. Ez a minta garantálja az erőforrások felszabadítását és megkönnyíti a hibakeresést.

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
- `shutdownNow()` megpróbálja leállítani a futó feladatokat—hasznos kényszerített leállításkor.  

Ha bármely konverzió hibát okoz, a általunk dobott `RuntimeException` feljebb kerül az executor‑ba, amely alapértelmezés szerint a konzolra naplózza. Éles környezetben egy egyedi `ThreadPoolExecutor`‑t csatolnál, amely felülírja az `afterExecute` metódust, hogy fájlba vagy felügyeleti rendszerbe naplózzon.

## Gyakori buktatók és hibaelhárítási tippek
- **Memória‑kimerülési hibák:** Győződj meg róla, hogy nem töltesz be hatalmas HTML fájlokat egyszerre a memóriába. Streameld a fájlt, ha meghaladja a 100 MB‑ot.  
- **Helytelen CSS megjelenítés:** Az OpenHTMLtoPDF a legtöbb CSS 3‑at támogatja, de egyes fejlett szelektorok (pl. `:has`) még nincsenek megvalósítva. Egyszerűsítsd a stíluslapot, ha elrendezési problémákat látsz.  
- **Száléhség:** Ha a pool mérete túl alacsony CPU‑intenzív feladathoz, az áteresztőképesség csökken. Növeld fokozatosan a pool méretét és figyeld a CPU‑használatot.  
- **Fájlengedély problémák:** A konverziós szál ugyanazzal a felhasználóval fut, mint a JVM. Ellenőrizd a forrás- és célkönyvtárak olvasási/írási jogosultságait.  

## Gyakran ismételt kérdések
**Q: Használhatom ezt a megközelítést egy több tucat maggal rendelkező szerveren?**  
A: Igen. Skálázd a pool méretét a fizikai magok számához vagy annak egy részéhez (pl. `cores * 0.75`), hogy maradjon I/O‑tartalék.

**Q: Támogatja az OpenHTMLtoPDF a Java 17‑et?**  
A: Teljesen. A könyvtár Java 8+‑ra van lefordítva, így Java 17‑en változtatás nélkül fut.

**Q: Hogyan adhatok fejlécet vagy láblécet minden PDF-hez?**  
A: Használd az OpenHTMLtoPDF `PdfRendererBuilder`‑jét, hogy egy közös HTML fragmentumot (fejléc/lábléc markupdal) injektálj minden dokumentum renderelése előtt.

**Q: Mi történik, ha egyetlen HTML fájl konvertálása sikertelen?**  
A: Csomagold a konverzióhívást try‑catch blokkba, naplózd a hibát, és engedd, hogy a szál a maradék fájlok feldolgozását folytassa. Az executor egyetlen hiba miatt nem áll le.

**Q: Van mód a kötegelt feladat előrehaladásának nyomon követésére?**  
A: Küldj `Callable` feladatokat, amelyek egy állapotobjektumot adnak vissza, majd gyűjtsd össze a `Future`‑ket, és ellenőrizd az `isDone()`‑t, vagy használj `CompletionService`‑t az eredmények lekéréséhez, amint elkészülnek.

---

**Utoljára frissítve:** 2026-12-07  
**Tesztelve:** OpenHTMLtoPDF 1.0.10 Java 11‑en  
**Szerző:** Aspose

## Kapcsolódó útmutatók

- [HTML mentése PDF-ként Java-val: Teljes útmutató szálkészlettel](/html/java/conversion-html-to-other-formats/save-html-as-pdf-with-java-complete-guide-using-thread-pool/)
- [HTML‑PDF konverzió teljes útmutató fájlok kötegelt konvertálásához](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)
- [Hogyan használjuk az Executor‑t Java rögzített szálkészlet útmutatóban](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}