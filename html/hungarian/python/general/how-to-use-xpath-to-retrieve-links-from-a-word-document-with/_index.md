---
category: general
date: 2026-12-03
description: Tanulja meg, hogyan használja az XPath-et Pythonban az Aspose.Words segítségével,
  hogy osztály szerint válasszon ki elemeket, és linkeket nyerjen ki egy Word-dokumentumból.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to use xpath
- select elements by class
- how to query word
- retrieve links from word
- select nodes with xpath
language: hu
lastmod: 2026-12-03
og_description: Hogyan használjunk XPath-et Pythonban az Aspose.Words segítségével,
  hogy osztály alapján válasszunk ki elemeket, és linkeket nyerjünk ki egy Word dokumentumból.
  Kövesse a teljes példát.
og_image_alt: Diagram illustrating how to use XPath to select link elements in a Word
  document
og_title: Hogyan használjuk az XPath-et a Word-dokumentumban lévő linkek lekéréséhez
  – lépésről‑lépésre útmutató
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Learn how to use XPath in Python with Aspose.Words to select elements
    by class and retrieve links from a Word document.
  headline: How to use XPath to retrieve links from a Word document with Aspose.Words
  type: TechArticle
tags:
- Aspose.Words
- Python
- XPath
- Word automation
title: Hogyan használjuk az XPath-et a hivatkozások lekérésére egy Word-dokumentumból
  az Aspose.Words segítségével
url: /hu/python/general/how-to-use-xpath-to-retrieve-links-from-a-word-document-with/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan használjuk az XPath-et a hivatkozások lekérésére egy Word dokumentumból az Aspose.Words segítségével

Ha **hogyan használjuk az xpath-et** arra, hogy konkrét adatokat nyerj ki egy Word fájlból, ez az útmutató pontosan ezt mutatja be. Meg fogod látni, hogyan lehet lekérdezni egy .docx-et, elemeket kiválasztani osztály alapján, és hivatkozásokat lekérni a Wordből anélkül, hogy kézzel XML-t írnál.

A példa az Aspose.Words for Python via .NET-et használja, de a koncepciók — az XPath szintaxis, az osztály‑alapú kiválasztás és a csomópontok lekérése — bármely olyan könyvtárra alkalmazhatók, amely a Word DOM-ot teszi elérhetővé. A tutorial végére képes leszel:

* Programozott módon betölteni egy Word dokumentumot.  
* XPath kifejezést használni **elemek kiválasztására osztály alapján**.  
* CSS szelektort használni alternatívaként.  
* Végig iterálni az eredménykészleten és kinyerni a hiperhivatkozás URL-eket.

> **Előfeltétel** – Érvényes Aspose.Words for Python licenccel kell rendelkezned (vagy a ingyenes értékelést használhatod), és telepítve kell legyen a Python 3.8+.

---

## Hogyan használjuk az XPath-et az Aspose.Words-szel

Az első lépés egy `Document` objektum létrehozása, amely a .docx fájlt képviseli. Az Aspose.Words betölti a teljes Open XML csomagot a memóriába, egy DOM‑szerű API-t biztosítva, amelyet XPath-szel lekérdezhetsz.

```python
# Step 1: Load the document you want to query
from aspose.words import Document

# Replace the path with your own .docx file
doc = Document("YOUR_DIRECTORY/input.docx")
```

**Miért fontos:** A dokumentum egyszeri betöltése egyetlen igazságforrást biztosít. Minden további lekérdezés ezen a memóriában lévő modellen fut, ami gyors és biztonságos a többszöri hozzáféréshez.

---

## Elemek kiválasztása osztály alapján XPath használatával

Az XPath képes szűrni a csomópontokat attribútumértékek alapján, így tökéletes a „elemek kiválasztása osztály alapján” forgatókönyvekhez. Egy Word dokumentumban a hiperhivatkozások `<w:hyperlink>` elemekként tárolódnak, amelyek HTML nézetben `<a>`-ként jelennek meg. A `class` attribútum nem része a natív Word sémának, de ha egyedi HTML-t illesztettél be vagy olyan tartalomvezérlőket használtál, amelyek egy osztályra mutatnak, akkor ez az attribútum jelen lesz.

```python
# Step 2: Select all <a> elements with class="link" using an XPath expression
xpath_nodes = doc.select_nodes("//a[@class='link']")
```

**Magyarázat**

* `//a` – bármely `<a>` elemet kiválaszt bármilyen mélységben.  
* `[@class='link']` – korlátozza a kiválasztást olyan csomópontokra, amelyek `class` attribútuma **link** értékkel egyenlő.  

Az eredmény, `xpath_nodes`, egy `Node` objektumok gyűjteménye, amelyen iterálhatsz.

---

## Hivatkozások lekérése Wordből CSS szelektor használatával

Az Aspose.Words támogatja a CSS‑stílusú szelektorokat is a `query_selector_all` metóduson keresztül. Ez akkor hasznos, ha a CSS szintaxist jobban ismered, vagy több szelektort kell kombinálnod.

```python
# Step 3: Select the same elements using a CSS selector
css_nodes = doc.query_selector_all("a.link")
```

**Miért használjunk CSS-t?**  
A CSS szelektorok gyakran rövidebbek és olvashatóbbak a webes front‑end fejlesztők számára. Az `a.link` szelektor azt jelenti, hogy „bármely `<a>` elem, amelynek *link* osztálya van”, ami közvetlenül a korábban használt XPath kifejezésnek felel meg.

---

## Iterálás a kiválasztott csomópontokon és URL-ek kinyerése

Mind a `xpath_nodes`, mind a `css_nodes` hiperhivatkozás objektumokat tartalmaz. A `href` attribútumot (a tényleges URL-t) így nyerheted ki:

```python
def extract_hyperlinks(node_collection):
    links = []
    for node in node_collection:
        # The node represents a hyperlink; its "href" attribute holds the URL.
        href = node.get_attribute("href")
        if href:
            links.append(href)
    return links

# Using XPath result
xpath_links = extract_hyperlinks(xpath_nodes)
print("Links found with XPath:", xpath_links)

# Using CSS selector result
css_links = extract_hyperlinks(css_nodes)
print("Links found with CSS selector:", css_links)
```

**Várható kimenet**

```
Links found with XPath: ['https://example.com/page1', 'https://example.org/resource']
Links found with CSS selector: ['https://example.com/page1', 'https://example.org/resource']
```

Ha a dokumentum nem tartalmaz egyező `<a class="link">` elemet, mindkét lista üres lesz.

---

## Csomópontok kiválasztása XPath-szel – haladó tippek

Miközben az alap kifejezés egyetlen osztályra működik, a valós Word fájlok gyakran több osztályt vagy további attribútumokat tartalmaznak. Íme néhány minta, amire szükséged lehet:

| Cél | XPath kifejezés | Magyarázat |
|------|------------------|-------------|
| Bármely `<a>` egyezése, amelynek **link** *vagy* **button** osztálya van | `//a[contains(@class, 'link') or contains(@class, 'button')]` | A `contains()` egy részkarakterláncot ellenőriz, ami hasznos, ha a `class` attribútum több szóközzel elválasztott értéket tartalmaz. |
| Hiperhivatkozások kiválasztása, amelyek URL-je tartalmazza az `example.com`-ot | `//a[contains(@href, 'example.com')]` | Közvetlenül szűri a `href` attribútumot. |
| Hivatkozások lekérése egy adott bekezdésstíluson belül | `//p[@style='Heading1']//a[@class='link']` | Korlátozza a keresést egy meghatározott stílusú területre. |

**Pro tipp:** Több osztállyal dolgozva kerüld el a hamis pozitív találatokat, ha egész szavakat egyeztetsz:

```python
# Exact match for a single class among many
xpath_nodes = doc.select_nodes("//a[contains(concat(' ', normalize-space(@class), ' '), ' link ')]")
```

---

## Gyakori buktatók és hogyan kerüld el őket

| Probléma | Tünet | Megoldás |
|-------|----------|-----|
| **Hiányzó `class` attribútum** – hozzáadtál egy hiperhivatkozást, de nem állítottad be az osztályt. | `xpath_nodes` 0 eredményt ad. | Győződj meg róla, hogy a hiperhivatkozás beillesztésekor beállítod az osztályt, pl. `doc.insert_hyperlink(..., class_name='link')`. |
| **Névtér zavar** – a Word XML névtereket (`w:`) használ, amelyek egyszerű XPath-et megtörhetnek. | XPath „Invalid expression” hibát dob. | Használd a `select_nodes` túlterhelést, amely `NamespaceManager`-t fogad, vagy támaszkodj az Aspose.Words által biztosított egyszerűsített HTML nézetre (ahogy fent is láttad). |
| **Kis- és nagybetű érzékenység** – az XPath kis- és nagybetűkre érzékeny. | A `//A[@class='link']` keresés semmit sem ad. | Mindig egyeztesd az elem nevét pontosan (`a`). |
| **Nagy dokumentumok** – egy 100 oldalas Word fájl lekérdezése lassú lehet. | A teljesítmény lassúnak tűnik. | Töltsd be a dokumentumot egyszer, használd újra ugyanazt a `Document` objektumot, és ha lehetséges, korlátozd az XPath hatókörét egy kisebb al-fához (pl. `//body//a[@class='link']`). |

---

## Teljes, futtatható példa

Az alábbi önálló szkriptet másolhatod, módosíthatod a fájl útvonalát, és közvetlenül futtathatod.

```python
# ------------------------------------------------------------
# Full example: retrieve all hyperlinks with class="link"
# from a Word document using Aspose.Words for Python.
# ------------------------------------------------------------
from aspose.words import Document

def load_document(path: str) -> Document:
    """Loads a .docx file and returns the Document object."""
    return Document(path)

def select_by_xpath(doc: Document):
    """Selects <a> elements with class='link' using XPath."""
    return doc.select_nodes("//a[@class='link']")

def select_by_css(doc: Document):
    """Selects the same elements using a CSS selector."""
    return doc.query_selector_all("a.link")

def extract_hyperlinks(nodes):
    """Extracts the href attribute from a collection of nodes."""
    links = []
    for node in nodes:
        href = node.get_attribute("href")
        if href:
            links.append(href)
    return links

def main():
    # Adjust this path to point at your .docx file
    doc_path = "YOUR_DIRECTORY/input.docx"
    doc = load_document(doc_path)

    xpath_nodes = select_by_xpath(doc)
    css_nodes   = select_by_css(doc)

    xpath_links = extract_hyperlinks(xpath_nodes)
    css_links   = extract_hyperlinks(css_nodes)

    print("Links found with XPath:", xpath_links)
    print("Links found with CSS selector:", css_links)

if __name__ == "__main__":
    main()
```

A szkript futtatása két azonos listát nyomtat—az egyik a **how to use xpath** által előállított, a másik a CSS alternatívával. Ez azt mutatja, hogy mindkét lekérdezési stílus felcserélhető a „elemek kiválasztása osztály alapján” esetben.

---

## Következtetés

Most már tudod, hogyan kell **használni az xpath-et** az Aspose.Words-szel **elemek kiválasztására osztály alapján**, **hivatkozások lekérésére Wordből**, és még **csomópontok kiválasztására xpath-szel** fejlettebb minták használatával. Ugyanazok a technikák lehetővé teszik, hogy **hogyan kérdezz le word** dokumentumokat bármilyen attribútum‑alapú adatért, finomhangolt vezérlést biztosítva a Word automatizálási feladatokhoz.

A következő lépések, amelyeket érdemes felfedezni:

* Az XPath kombinálása Word tartalomvezérlőkkel űrlapadatok kinyeréséhez.  
* CSS szelektor használata dinamikus lekérdezésekhez, amikor az osztálynevet felhasználói bemenet adja.  
* A kinyert URL-ek exportálása CSV-be vagy adatbázisba további feldolgozás céljából.

Nyugodtan kísérletezz a fenti mintákkal, és igazítsd őket a saját dokumentumstruktúráidhoz. Boldog kódolást!

## Mit érdemes legközelebb megtanulni?

A következő útmutatók szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljes, működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [How to Use Aspose – Convert HTML to Markdown and Extract Links](/html/english/python/general/how-to-use-aspose-convert-html-to-markdown-and-extract-links/)
- [How to Export Links: Convert HTML to Markdown with Aspose.Words](/html/english/python/general/how-to-export-links-convert-html-to-markdown-with-aspose-wor/)
- [How to use resource options with Aspose.HTML for Python](/html/english/python/general/how-to-use-resource-options-with-aspose-html-for-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}