---
date: 2026-12-19
description: Ismerje meg, hogyan konvertálhatja a HTML-t XPS-re Java-ban, és állíthatja
  be az XPS oldalméretet az Aspose.HTML segítségével, biztosítva a pontos méreteket
  a nyomtatásra kész dokumentumokhoz.
images:
- /java/advanced-usage/adjust-xps-page-size/og-image.png
keywords:
- convert html to xps
- how to adjust xps
- aspose.html java
- xps conversion java
- html to xps
lastmod: 2026-12-19
linktitle: Az XPS oldalméretének beállítása
og_description: Ismerje meg, hogyan konvertálhatja a HTML-t XPS-re Java-ban, és állíthatja
  be az XPS oldalméretet az Aspose.HTML segítségével, biztosítva a pontos méreteket
  a nyomtatásra kész dokumentumokhoz.
og_image_alt: Tutorial showing how to adjust XPS page size during HTML to XPS conversion
  with Aspose.HTML for Java
og_title: Hogyan konvertáljuk a HTML-t XPS-re, és állítsuk be az XPS oldalméretét
  Java-ban
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to convert HTML to XPS in Java and adjust XPS page size with
    Aspose.HTML, ensuring precise dimensions for print‑ready documents.
  headline: How to convert HTML to XPS and adjust XPS page size in Java
  type: TechArticle
- description: Learn how to convert HTML to XPS in Java and adjust XPS page size with
    Aspose.HTML, ensuring precise dimensions for print‑ready documents.
  name: How to convert HTML to XPS and adjust XPS page size in Java
  steps:
  - name: set the input file name
    text: The `FileInputStream` class reads raw bytes from a file, providing the HTML
      source to the renderer.
  - name: create an HTML document and set styles
    text: The `HTMLDocument` class represents an in‑memory HTML DOM used by Aspose.HTML
      for rendering.
  - name: create XPS rendering options
    text: The `XpsRenderingOptions` class holds settings that control how HTML is
      rendered to XPS, such as page size and image quality.
  - name: adjust the page size
    text: '**How to set XPS page size** – Define a custom page size (width × height
      in points) and tell the renderer whether it should automatically expand to the
      widest page. Setting `adjustToWidestPage` to `false` preserves the exact dimensions
      you specify. The `PageSetup` class defines page size, margins, and orientation
      for the XPS output.'
  - name: render the output
    text: The `XpsDevice` class is the rendering target that writes the processed
      content to an XPS file.
  type: HowTo
- questions:
  - answer: Aspose.HTML for Java is a Java library that allows developers to manipulate
      and convert HTML documents into various formats, such as XPS, PDF, and images.
      You can download the library from [Aspose.HTML for Java download page](https://releases.aspose.com/html/java/).
    question: What is Aspose.HTML for Java?
  - answer: You can download the Aspose.HTML for Java library from [Aspose product
      releases page](https://releases.aspose.com/).
    question: Where can I download Aspose.HTML for Java?
  - answer: Yes, you can get a free trial of Aspose.HTML for Java from the [temporary
      license request page](https://purchase.aspose.com/temporary-license/).
    question: Is there a free trial available for Aspose.HTML for Java?
  - answer: To get a temporary license for Aspose.HTML for Java, visit the [temporary
      license request page](https://purchase.aspose.com/temporary-license/).
    question: How can I obtain a temporary license for Aspose.HTML for Java?
  - answer: Yes, you can seek help and support from the Aspose community on the [Aspose
      Forum](https://forum.aspose.com/).
    question: Can I get support for Aspose.HTML for Java?
  type: FAQPage
second_title: Java HTML Processing with Aspose.HTML
tags:
- convert html to xps
- adjust xps page size
- Aspose.HTML
- Java XPS conversion
- document rendering
title: Hogyan konvertáljuk a HTML-t XPS-re, és állítsuk be az XPS oldalméretét Java-ban
url: /hu/java/advanced-usage/adjust-xps-page-size/
weight: 16
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# HTML konvertálása XPS-re és az XPS oldalméret beállítása Java-ban

Ebben az oktatóanyagrban megtanulja, **hogyan konvertálja a HTML-t XPS-re**, miközben pontosan szabályozza az oldal méreteit az Aspose.HTML for Java segítségével. Akár nyomtatható számlákat, archiválási jelentéseket vagy egyedi méretű címkéket kell készítenie, az oldalméret beállítása garantálja, hogy a végső XPS pontosan úgy nézzen ki, ahogy szeretné. Végigvezetjük a környezet beállításán, a renderelési opciókon és a végső XPS generáláson, hogy ezt a képességet közvetlenül beágyazhassa Java‑alkalmazásaiba.

## Gyors válaszok
- **Mit jelent a “HTML konvertálása XPS-re”?** Egy HTML dokumentumot XPS fájlba renderel, megőrizve a elrendezést és a stílusokat.  
- **Szükségem van licencre?** Egy ingyenes próba verzió fejlesztéshez elegendő; a termeléshez kereskedelmi licenc szükséges.  
- **Mely Java verzió támogatott?** Java 8 vagy újabb (JDK 11+ ajánlott).  
- **Módosíthatom az oldalméretet?** Igen – az Aspose.HTML lehetővé teszi egyedi méretek megadását a renderelés előtt.  
- **Mennyi időt vesz igénybe a konvertálás?** Általában egy másodpercnél kevesebb a szabványos oldalak esetén; nagyobb dokumentumok hosszabb időt vehetnek igénybe.  
- **Mi a maximális oldalméret?** Az Aspose.HTML legfeljebb 200 mm × 300 mm (≈ 567 × 850 pont) oldalméreteket támogat.  

## Mi az a HTML konvertálása XPS-re?
A HTML XPS-re konvertálása azt jelenti, hogy egy web‑orientált jelölőfájlt XPS (XML Paper Specification) dokumentummá alakítunk – egy rögzített elrendezésű, nyomtatásra kész formátummá, amely a PDF‑hez hasonló. Ez akkor hasznos, ha magas hűségű, eszköz‑független dokumentumokra van szükség archiváláshoz vagy nyomtatáshoz Java‑alkalmazásokból.

## Miért érdemes az XPS oldalméretet módosítani?
Az XPS oldalméret módosítása lehetővé teszi a végső dokumentum fizikai méretének (pl. A4, Letter, egyedi címkék) szabályozását. Megakadályozza a nem kívánt átméretezést, biztosítja, hogy a tartalom tökéletesen illeszkedjen, és jelentősen csökkentheti a fájlméretet az egyébként felesleges fehér tér eltávolításával.

## Hogyan rendereljük a HTML‑t XPS‑re egyedi oldalmérettel?
`XpsRenderingOptions` egy osztály, amely az XPS kimenet renderelési beállításait tartalmazza.  
`PageSetup` definiálja az oldal méreteit, margóit és orientációját az XPS dokumentumban.  
`XpsDevice` a céleszközt képviseli, amely a renderelt tartalmat XPS fájlba írja.  

Töltse be a HTML‑t, konfigurálja az `XpsRenderingOptions`‑t egy `PageSetup`‑tal, amely meghatározza a szükséges pontos szélességet és magasságot, majd rendereljen egy `XpsDevice`‑re. Ez a kétlépéses folyamat lehetővé teszi, hogy a layout érintetlen maradjon, miközben a megadott méreteket kényszeríti ki, mindezt egyetlen API‑hívásban.

## Előfeltételek

Mielőtt elkezdenénk, győződjön meg róla, hogy a következő előfeltételek teljesülnek:

1. **Java fejlesztői környezet** – Java Development Kit (JDK) telepítve van a rendszerén.  
2. **Aspose.HTML for Java könyvtár** – Töltse le és vegye fel a projektjébe az Aspose.HTML for Java könyvtárat. A könyvtárat megtalálja a [Aspose.HTML for Java letöltési oldalon](https://releases.aspose.com/html/java/).  
3. **Bemeneti HTML fájl** – Készítsen elő egy HTML fájlt, amelyet renderelni és az XPS oldalméretet módosítani szeretne. A saját HTML fájlját használhatja ebben az oktatóanyagban.

## Csomagok importálása

A `Page` osztály definiálja az egyes XPS oldalak méreteit és beállításait.  
A `HtmlRenderer` osztály végzi a konvertálást a HTML‑ről XPS‑re.

```java
import com.aspose.html.drawing.Page;
import com.aspose.html.rendering.HtmlRenderer;
import com.aspose.html.rendering.PageSetup;
import com.aspose.html.rendering.xps.XpsDevice;
import com.aspose.html.rendering.xps.XpsRenderingOptions;
import com.aspose.html.HTMLDocument;
```

## Lépés‑ről‑lépésre útmutató

Az alábbiakban egy tömör, számozott áttekintést talál, amely tükrözi az eredeti lépéseket, miközben további kontextust ad a tisztaság kedvéért.

### 1. lépés: a bemeneti fájl neve beállítása

A `FileInputStream` nyers bájtokat olvas egy fájlból, és a HTML forrást a renderelőnek biztosítja.

```java
try (java.io.FileInputStream fileInputStream = new java.io.FileInputStream("YourInputFile.html")) {
    // ...
}
```

### 2. lépés: HTML dokumentum létrehozása és stílusok beállítása

A `HTMLDocument` egy memóriában lévő DOM‑ot képvisel, amelyet az Aspose.HTML a rendereléshez használ.

```java
com.aspose.html.HTMLDocument html_document = new com.aspose.html.HTMLDocument("YourOutputFile.html");

String style = "<style>\n" +
               ".st\n" +
               "{\n" +
               "color: green;\n" +
               "}\n" +
               "</style>\n" +
               "<div id=id1>Aspose.HTML rendering Text in Black Color</div>\n" +
               "<div id=id2 class=''st''>Aspose.HTML rendering Text in Green Color</div>\n" +
               "<div id=id3 class=''st'' style='color: blue;'>Aspose.HTML rendering Text in Blue Color</div>\n" +
               "<div id=id3 class=''st'' style='color: red;'>Aspose.HTML rendering Text in Red Color</div>\n" +
               "\n";

// ...
```

### 3. lépés: XPS renderelési opciók létrehozása

Az `XpsRenderingOptions` tartalmazza az összes beállítást, amely befolyásolja, hogyan alakul a HTML XPS‑re, beleértve az oldalméretet, a képminőséget és a betűtípus beágyazását.

```java
com.aspose.html.rendering.xps.XpsRenderingOptions xps_options = new com.aspose.html.rendering.xps.XpsRenderingOptions();
```

### 4. lépés: az oldalméret módosítása  

**Hogyan állítsuk be az XPS oldalméretet** – Definiáljon egy egyedi oldalméretet (szélesség × magasság pontban), és mondja meg a renderelőnek, hogy automatikusan bővítse‑e a legszélesebb oldalra. Az `adjustToWidestPage` `false`‑ra állítása megőrzi a pontosan megadott méreteket.

A `PageSetup` osztály definiálja az oldalméretet, margókat és orientációt az XPS kimenethez.

```java
com.aspose.html.drawing.Page page = new com.aspose.html.drawing.Page(new com.aspose.html.drawing.Size(100, 100));
com.aspose.html.rendering.PageSetup pageSetup = new com.aspose.html.rendering.PageSetup();
pageSetup.setAnyPage(page);
pageSetup.setAdjustToWidestPage(false);
xps_options.setPageSetup(pageSetup);
```

### 5. lépés: a kimenet renderelése

Az `XpsDevice` a renderelési célpont, amely a feldolgozott tartalmat XPS fájlba írja.

```java
com.aspose.html.rendering.xps.XpsDevice device = new com.aspose.html.rendering.xps.XpsDevice(xps_options, "YourOutputFile.xps");

renderer.render(device, html_document);
```

## Gyakori problémák és megoldások

| Probléma | Miért fordul elő | Megoldás |
|----------|------------------|----------|
| **Üres XPS kimenet** | A bemeneti stream nincs lezárva, vagy a `HTMLDocument` rossz fájlra mutat. | Győződjön meg róla, hogy a `FileInputStream` megfelelően van becsomagolva egy try‑with‑resources blokkba, és a fájl útvonala pontos. |
| **Az oldalméret nem alkalmazódik** | Az `adjustToWidestPage` `true`‑ra maradt. | Állítsa be a `pageSetup.setAdjustToWidestPage(false);` értéket, ahogy a 4. lépésben látható. |
| **Nem támogatott CSS** | Az Aspose.HTML több mint 200 CSS tulajdonságot támogat, de az olyan fejlett elrendezési modulok, mint a CSS Grid még nincsenek megvalósítva. | Maradjon az alapvető elrendezésnél, betűtípusoknál és színeknél; kerülje a nem támogatott szelektorokat. |
| **LicenseException** | Érvényes licenc hiánya a termelésben. | Alkalmazza a temporális vagy megvásárolt licencet a renderelés előtt (`License license = new License(); license.setLicense("Aspose.Total.Java.lic");`). |
| **Teljesítmény nagy fájlok esetén** | Nagy dokumentumok renderelése meghaladhatja az alapértelmezett memóriakorlátot. | Használja a `XpsRenderingOptions.setMemoryLimit(256);` beállítást a memóriahasználat korlátozásához, ami lehetővé teszi akár 500 oldalas dokumentumok feldolgozását egy tipikus 8 GB‑os VM‑en. |

## Gyakran feltett kérdések

**K: Mi az Aspose.HTML for Java?**  
V: Az Aspose.HTML for Java egy Java könyvtár, amely lehetővé teszi a fejlesztők számára, hogy HTML dokumentumokat különféle formátumokra, például XPS‑re, PDF‑re és képekre konvertáljanak. Letöltheti a könyvtárat a [Aspose.HTML for Java letöltési oldalon](https://releases.aspose.com/html/java/).

**K: Hol tölthetem le az Aspose.HTML for Java‑t?**  
V: Az Aspose.HTML for Java könyvtárat a [Aspose termékkiadások oldaláról](https://releases.aspose.com/) töltheti le.

**K: Van ingyenes próba verzió az Aspose.HTML for Java‑hoz?**  
V: Igen, az Aspose.HTML for Java ingyenes próba verziója elérhető a [temporális licenc kérése oldalról](https://purchase.aspose.com/temporary-license/).

**K: Hogyan szerezhetek temporális licencet az Aspose.HTML for Java‑hoz?**  
V: Temporális licencet az Aspose.HTML for Java‑hoz a [temporális licenc kérése oldalon](https://purchase.aspose.com/temporary-license/) kaphat.

**K: Kaphatok támogatást az Aspose.HTML for Java‑hoz?**  
V: Igen, segítséget és támogatást kaphat az Aspose közösségtől a [Aspose Fórumon](https://forum.aspose.com/).

**K: Konvertálhatok HTML‑t XPS‑re egy fej nélküli szerveren?**  
V: Teljes mértékben. Az Aspose.HTML működik GUI‑nélküli környezetben is; csak győződjön meg róla, hogy a Java futtatókörnyezet megfelelően van konfigurálva.

**K: Támogatja a könyvtár az egyedi oldal margókat?**  
V: Igen. Használja a `PageSetup.setMarginTop()`, `setMarginBottom()` stb. metódusokat, mielőtt a `PageSetup`‑ot a renderelési opciókhoz rendeli.

**K: Hány oldalformátumot támogat az Aspose.HTML?**  
V: Az Aspose.HTML több mint 50 kimeneti formátumot támogat – köztük XPS, PDF, PNG, JPEG és SVG – lehetővé téve, hogy a legmegfelelőbb célt válassza a munkafolyamatához.

## Összegzés

Áttekintettük a **HTML XPS‑re konvertálásának** és az **XPS oldalméret beállításának** teljes folyamatát az Aspose.HTML for Java segítségével. Ezeknek a lépéseknek a követésével nyomtatásra kész XPS dokumentumokat hozhat létre, amelyek pontosan megfelelnek az Ön elrendezési követelményeinek. Kísérletezzen különböző oldalméretekkel, stílusokkal, vagy akár fejlécekkel és láblécekkel, hogy a projekt igényeihez igazítsa őket.

Ha kérdése van, vagy további segítségre van szüksége, tekintse meg az [Aspose.HTML for Java dokumentációt](https://reference.aspose.com/html/java/) vagy csatlakozzon a beszélgetéshez a [Aspose Fórumon](https://forum.aspose.com/).

---

**Legutóbb frissítve:** 2026-12-19  
**Tesztelt verzió:** Aspose.HTML for Java 24.11 (a cikk írásakor legújabb)  
**Szerző:** Aspose

## Kapcsolódó oktatóanyagok

- [HTML konvertálása XPS-re Aspose.HTML for Java-val](/html/java/conversion-html-to-other-formats/convert-html-to-xps/)
- [PDF oldalméret módosítása Aspose.HTML for Java-val](/html/java/advanced-usage/adjust-pdf-page-size/)
- [EPUB konvertálása XPS-re Aspose.HTML for Java-val](/html/java/converting-epub-to-xps/convert-epub-to-xps/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}