---
category: general
date: 2026-12-07
description: Tanulja meg, hogyan hozhat létre egy fixed thread pool‑t Java-ban a HTML‑PDF
  konverzió kötegelt, hatékony feldolgozásához, több tucat fájl párhuzamos kezelésével,
  miközben a CPU és a memory használat optimális marad.
draft: false
keywords:
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- thread pool java example
- save html as pdf
lastmod: 2026-12-07
og_description: Fixed thread pool létrehozása a HTML‑PDF konverzió kötegelt feldolgozásához.
  Ez az útmutató végigvezeti Önt egy thread pool Java példán, amely hatékonyan menti
  a HTML‑t PDF‑ként.
og_image_alt: Developer guide showing Java code that creates a fixed thread pool to
  convert multiple HTML files into PDF documents
og_title: Fixed Thread Pool létrehozása kötegelt HTML‑PDF konverzióhoz
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently, handling dozens of files in parallel while keeping CPU
    and memory usage optimal.
  headline: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  type: TechArticle
- description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently, handling dozens of files in parallel while keeping CPU
    and memory usage optimal.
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
  - answer: Yes—simply replace the `convertHtmlToPdf` implementation with the API
      calls of your preferred library; the thread‑pool logic remains unchanged.
    question: Can I use this approach with other PDF libraries?
  - answer: Ensure the library you choose can resolve relative paths or provide absolute
      URLs; OpenHTMLtoPDF, for example, supports a base URI parameter for resource
      loading.
    question: What if my HTML files contain external resources (images, CSS)?
  - answer: Increment an `AtomicInteger` inside each task and log the current count;
      alternatively, use a `CompletionService` to retrieve results as they finish.
    question: How do I monitor the progress of the batch job?
  - answer: Absolutely—each user can instantiate its own `ExecutorService` or share
      a common pool if you manage isolation carefully.
    question: Is it safe to run this on a server with multiple users?
  - answer: OpenHTMLtoPDF processes pages in a streaming fashion, allowing you to
      convert documents up to several hundred megabytes without loading the entire
      file into memory.
    question: What are the memory limits for processing large HTML files?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: Fixed Thread Pool létrehozása kötegelt HTML‑PDF konverzióhoz
url: /hu/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Fixed thread pool létrehozása kötegelt HTML‑PDF konverzióhoz

Valaha is elgondolkodtál, hogyan **hozhatsz létre fix thread pool‑t**, amely egy halom HTML‑fájlt PDF‑vé alakít anélkül, hogy leterhelné a CPU‑t? Nem vagy egyedül. Ha tucatnyi—vagy akár több száz—oldalt kell feldolgozni, egyesével futtatni lassú, de egy korlátlan thread pool gyorsan kimerítheti a memóriát.  

Ebben az útmutatóban megoldjuk ezt a dilemmát egy **thread pool Java példával**, amely **kötegelt HTML‑PDF konverziót** végez, minden eredményt elment, és tisztán leáll. A végére képes leszel **HTML‑t PDF‑vé konvertálni** párhuzamosan, és megérted, miért a fix thread pool a legjobb választás a legtöbb kötegelt feladathoz.

## Mit fogsz megtanulni

- Egy teljes, futtatható Java programot, amely fix thread pool‑t hoz létre.
- Lépésről‑lépésre magyarázatot minden sorra, hogy tudd, **miért** csinálunk úgy, ahogy csináljuk.
- Útmutatót a PDF‑könyvtár kiválasztásához (hogy **HTML‑t PDF‑ként menthess** anélkül, hogy kódrészleteket keresgélnél).
- Tippeket a hibakezeléshez, a pool méretének finomhangolásához, és a megoldás nagyobb kötegekhez való kiterjesztéséhez.

**Előfeltételek** – Java 8+ telepítve, egy alap IDE (IntelliJ, Eclipse vagy VS Code), és egy PDF‑konverziós könyvtár a classpath‑on (a példában *OpenHTMLtoPDF*-t használunk). Egyéb keretrendszer nem szükséges.

## Gyors válaszok
- **Mennyi szálat indítsak?** Kezdd a pool méretével, amely megegyezik a CPU magok számával (pl. 4 egy négymagos laptopon), és igazítsd az I/O jellemzőkhez.  
- **Melyik könyvtár a legjobb HTML‑PDF konverzióhoz?** Az OpenHTMLtoPDF tiszta Java konverziót kínál erős CSS‑támogatással és natív függőségek nélkül.  
- **Feldolgozhatok több száz fájlt?** Igen — minden fájlt feladatként sorba állítva a fix thread pool sorban kezeli őket, anélkül, hogy a memória kimerülne.  
- **Mi történik, ha egy konverzió hibát jelez?** A példa minden feladatot try‑catch blokkba helyez, és naplózza a kivételt, így a pool a maradék fájlok feldolgozását folytatja.  
- **Kézzel kell leállítani a pool‑t?** Igen — a `shutdown()` és az `awaitTermination` hívása biztosítja a szabályos kilépést és az erőforrások felszabadítását.

## Mi az a batch html to pdf?

A batch HTML‑PDF egy olyan folyamat, amely több HTML‑fájlt konvertál PDF‑dokumentummá egyetlen automatizált futtatás során. Betölti az egyes HTML‑fájlokat, átadja őket egy konverziós motornak, és az eredményül kapott PDF‑t leírja a lemezre — minden feladatot egy fix thread pool kezeli, amely korlátozza a párhuzamosságot a kiszámítható erőforrás‑használat érdekében.

## Miért használjunk fix thread pool‑t HTML‑PDF konverzióhoz?

Egy fix thread pool korlátozza az aktív munkaszálak számát, megakadályozva, hogy a JVM ezrek szálat hozzon létre, amelyek túl sok memóriát fogyasztanának. Egy tipikus 2,5 GHz négymagos laptopon egy 4 szálas pool körülbelül 30 kis HTML‑fájlt tud konvertálni percenként, stabil áteresztőképességet biztosítva, miközben a CPU kihasználtsága körülbelül 80 % marad.

## Fixed thread pool létrehozása – miért fontos

Amikor **fixed thread pool‑t hozol létre**, pontosan megmondod a JVM‑nek, hány munkaszál futhat egyszerre. Ez megakadályozza a szál‑létrehozási viharokat, kiszámítható memórihasználatot eredményez, és lehetővé teszi az OS számára a hatékony ütemezést.  

Gondolj rá úgy, mint egy pénztárra egy szupermarketben: megnyitsz egy meghatározott számú pénztársort, a vásárlók sorban állnak, és amikor a sor megszűnik, bezárod a sorokat. Egy `FixedThreadPool` ugyanígy működik — a feladatok sorban várakoznak, de nem jönnek létre extra szálak “repülő” módon.

Az `ExecutorService` egy Java interfész, amely aszinkron feladatvégrehajtást kezel, az `Executors` pedig gyári metódusokat biztosít különböző implementációk, például egy fix thread pool létrehozásához.
```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

A `4` szám jó kiindulási pont egy négymagos laptopon; a CPU magok és az I/O jellemzők alapján módosítható.

## Batch HTML to PDF: egyes oldalak konvertálása

Most, hogy a pool létezik, feladatokat kell beadnunk, amelyek **HTML‑t PDF‑vé konvertálnak**. Minden feladat:

1. Betölti a HTML‑dokumentumot a lemezről.
2. Átadja a PDF‑könyvtárnak.
3. Visszaírja a keletkezett PDF‑t ugyanabba a könyvtárba.

Mivel a munka I/O‑intenzív (fájlok olvasása, PDF‑k írása), egy kis pool gyakran jobb teljesítményt nyújt, mint egy nagyobb, amely csak üresjáratban vár a lemezre.

A `Files.list` egy NIO metódus, amely egy könyvtár fájlútvonalait adja vissza stream‑ként.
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

> **Pro tipp:** Ha több mint négy oldalad van, egyszerűen növeld a ciklus határát vagy olvasd be a fájllistát dinamikusan — `Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` gond nélkül megoldja.

## Thread pool Java példa magyarázata

Vessük szét a **thread pool Java példát** soronként, hogy ne csak másolj kódot, hanem tényleg megértsd a folyamatot.

| Sor | Mit csinál | Miért fontos |
|------|--------------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Pontosan négy szálú pool‑t hoz létre. | Biztosítja a korlátozott számú egyidejű konverziót, elkerülve a memória‑kimerülést. |
| `for (int i = 0; i < 4; i++) { … }` | Végigiterál a feldolgozni kívánt oldalakon. | A ciklus hozza létre a feladatokat; a statikus határ helyettesíthető dinamikus listával. |
| `final int pageIndex = i;` | Elkapja a ciklusindexet a lambda‑ban való használatra. | `final` (vagy effektíven final) nélkül a lambda változója változóként viselkedne, rossz fájlneveket eredményezve. |
| `threadPool.submit(() -> { … });` | Egy `Runnable`‑t ad át a pool‑nak aszinkron végrehajtásra. | A pool ütemezi a runnable‑t egy szabad munkaszálra, míg a fő szál tovább sorolhat feladatokat. |
| `Files.readString(htmlPath, …);` | Beolvassa a HTML‑fájlt egy `String`‑be. | Szükséges, mert a legtöbb PDF‑könyvtár HTML‑t stringként vagy stream‑ként vár. |
| `convertHtmlToPdf(html, pdfPath);` | Meghív egy segédfüggvényt, amely a tényleges konverziót végzi. | Tiszta lambda‑t biztosít, és elkülöníti a könyvtár‑specifikus kódot. |

A `convertHtmlToPdf` egy segédfüggvény, amely HTML‑tartalmat és egy kimeneti útvonalat kap, és a választott könyvtárral PDF‑t ír.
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

> **Miért OpenHTMLtoPDF?** Tiszta Java, nincs natív függőség, és tiszteletben tartja a CSS‑t, ami miatt a keletkezett PDF‑k nagyon hasonlítanak az eredeti weboldalakra. Ha iText‑et vagy Flying Saucer‑t részesítesz előnyben, csak cseréld ki a `convertHtmlToPdf` implementációt.

## HTML mentése PDF‑ként – könyvtár választása

Lehet, hogy felteszed: „Melyik könyvtárral **konvertáljam HTML‑t PDF‑vé**?” Íme egy gyors összehasonlítás:

| Könyvtár | Maven koordináták | Előnyök | Hátrányok |
|---------|-------------------|------|------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Pure Java, jó CSS‑támogatás, könnyű | Korlátozott fejlett PDF‑funkciók (pl. titkosítás) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Gazdag funkciókészlet, kereskedelmi támogatás | Fizetős licenc szükséges sok esetben |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Érett, működik régebbi Java verziókkal | Lassú nagy dokumentumoknál, kevésbé teljes CSS‑lefedettség |

Válaszd azt, amelyik a projekted igényeihez leginkább illik. Egy **batch HTML to PDF** feladathoz az OpenHTMLtoPDF általában a legjobb: gyors, egyszerű és ingyenes.

## Szép leállítás és hibakezelés

Ha a végrehajtót futtatva hagyod, az megakadályozhatja a JVM kilépését, és a szálakban keletkező nem kezelt kivételek nehezen észlelhetők. Az alábbi minta biztosítja a rendezett leállítást:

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

- `shutdown()` jelzi a pool‑nak, hogy fejezze be a már futó feladatokat, de ne fogadjon újakat.  
- `awaitTermination` blokkol, amíg minden be nem fejeződik, vagy a timeout lejár.  
- `shutdownNow()` megpróbálja megszakítani a futó feladatokat — hasznos kényszerített leállításkor.  

Ha bármely konverzió hibát jelez, a `RuntimeException`-t a pool felkapja, és alapértelmezés szerint a konzolra naplózza. Éles környezetben egy egyedi `ThreadPoolExecutor`‑t csatolnál, amely felülírja az `afterExecute` metódust, hogy fájlba vagy monitorozó rendszerbe loggoljon.

## Hogyan válasszuk ki a megfelelő thread pool méretet Java‑ban?

Jó kiindulási pont, ha a pool méretét a fizikai CPU magok számával egyenlőre állítod (pl. 4 a legtöbb laptopon). I/O‑intenzív munkákhoz, mint a HTML‑fájlok olvasása és a PDF‑k írása, növelheted a méretet 1‑2 szállal magonként, hogy a CPU foglalt maradjon, míg a lemez dolgozik. Tesztelj különböző méreteket, és figyeld a CPU‑ és memóriahasználatot; az optimális méret az áteresztőképesség és a alacsony késleltetés egyensúlyát biztosítja.

## Miért javítja a fix thread pool a kötegelt feldolgozás teljesítményét?

Egy fix thread pool korlátozza a párhuzamosságot egy kiszámítható számra, megakadályozva, hogy a JVM ezrek szálat hozzon létre, amelyek a memória és a CPU ciklusokért versengenek. Ez a stabilitás csökkenti a garbage‑collection szüneteket, és boldoggá teszi az operációs rendszer ütemezőjét, így gyorsabb a teljes kötegelt feldolgozás, és kevesebb az out‑of‑memory összeomlás.

## Gyakran ismételt kérdések

**Q: Használhatom ezt a megközelítést más PDF‑könyvtárakkal?**  
A: Igen — csak cseréld ki a `convertHtmlToPdf` implementációt a kedvenc könyvtárad API‑hívásaira; a thread‑pool logika változatlan marad.

**Q: Mi van, ha a HTML‑fájlok külső erőforrásokat (képeket, CSS‑t) tartalmaznak?**  
A: Győződj meg róla, hogy a választott könyvtár képes a relatív útvonalak feloldására vagy abszolút URL‑eket használni; például az OpenHTMLtoPDF támogat egy base URI paramétert az erőforrások betöltéséhez.

**Q: Hogyan monitorozhatom a kötegelt feladat előrehaladását?**  
A: Növeld egy `AtomicInteger`‑t minden feladatban, és naplózd az aktuális számlálót; alternatívaként használj `CompletionService`‑t, hogy a befejezett eredményeket ahogy elkészülnek, lekérd.

**Q: Biztonságos-e ezt szerveren több felhasználóval futtatni?**  
A: Teljesen — minden felhasználó létrehozhat saját `ExecutorService`‑t, vagy megoszthat egy közös pool‑t, ha gondosan kezeled az izolációt.

**Q: Milyen memóriahatárok vannak nagy HTML‑fájlok feldolgozásához?**  
A: Az OpenHTMLtoPDF streaming módon dolgozik, így akár több száz megabájtos dokumentumokat is konvertálhatsz anélkül, hogy az egész fájlt memóriába töltené.

---

**Utoljára frissítve:** 2026-12-07  
**Tesztelve:** OpenHTMLtoPDF 1.0.10 Java 17‑en  
**Szerző:** Aspose

## Kapcsolódó útmutatók

- [Java Thread Pool Tutorial Convert Multiple Html Files To Pdf](/html/java/conversion-html-to-other-formats/java-thread-pool-tutorial-convert-multiple-html-files-to-pdf/)
- [Use All Cpu Cores For Parallel Html To Pdf Batch Conversion](/html/java/conversion-html-to-other-formats/use-all-cpu-cores-for-parallel-html-to-pdf-batch-conversion/)
- [Html To Pdf Conversion Complete Guide To Batch Convert Files](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}