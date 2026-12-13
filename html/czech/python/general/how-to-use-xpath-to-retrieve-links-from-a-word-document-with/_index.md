---
category: general
date: 2026-12-03
description: Naučte se, jak v Pythonu s Aspose.Words používat XPath k výběru prvků
  podle třídy a získávání odkazů z dokumentu Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to use xpath
- select elements by class
- how to query word
- retrieve links from word
- select nodes with xpath
language: cs
lastmod: 2026-12-03
og_description: Jak použít XPath v Pythonu s Aspose.Words k výběru prvků podle třídy
  a získání odkazů z dokumentu Word. Sledujte kompletní příklad.
og_image_alt: Diagram illustrating how to use XPath to select link elements in a Word
  document
og_title: Jak použít XPath k získání odkazů z dokumentu Word – průvodce krok za krokem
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
title: Jak použít XPath k získání odkazů z dokumentu Word pomocí Aspose.Words
url: /cs/python/general/how-to-use-xpath-to-retrieve-links-from-a-word-document-with/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak použít XPath k získání odkazů z dokumentu Word pomocí Aspose.Words

Pokud potřebujete **how to use xpath** k získání konkrétních dat z Word souboru, tento průvodce vám přesně ukáže, jak na to. Uvidíte, jak dotazovat .docx, vybírat elementy podle třídy a získávat odkazy z Wordu bez ručního psaní XML.

Příklad používá Aspose.Words pro Python přes .NET, ale koncepty — syntaxe XPath, výběr podle třídy a získávání uzlů — platí pro libovolnou knihovnu, která vystavuje Word DOM. Na konci tohoto tutoriálu budete schopni:

* Načíst Word dokument programově.  
* Použít XPath výraz k **výběru elementů podle třídy**.  
* Použít CSS selektor jako alternativu.  
* Procházet výsledek a extrahovat URL hypertextových odkazů.

> **Předpoklad** – Měli byste mít platnou licenci Aspose.Words pro Python (nebo použít bezplatnou zkušební verzi) a nainstalovaný Python 3.8+.

---

## Jak použít XPath s Aspose.Words

Prvním krokem je vytvořit objekt `Document`, který představuje soubor .docx. Aspose.Words načte celý Open XML balíček do paměti a poskytne API podobné DOM, které můžete dotazovat pomocí XPath.

```python
# Step 1: Load the document you want to query
from aspose.words import Document

# Replace the path with your own .docx file
doc = Document("YOUR_DIRECTORY/input.docx")
```

**Proč je to důležité:** Načtení dokumentu jednou vám poskytne jediný zdroj pravdy. Všechny následující dotazy běží proti tomuto modelu v paměti, což je rychlé a bezpečné při opakovaném přístupu.

---

## Výběr elementů podle třídy pomocí XPath

XPath může filtrovat uzly na základě hodnot atributů, což ho činí ideálním pro scénáře „výběr elementů podle třídy“. V dokumentu Word jsou hypertextové odkazy uloženy jako elementy `<w:hyperlink>`, které se v HTML pohledu zobrazují jako `<a>`. Atribut `class` není součástí nativního schématu Wordu, ale pokud jste vložili vlastní HTML nebo použili obsahové ovládací prvky, které mapují na třídu, atribut bude přítomen.

```python
# Step 2: Select all <a> elements with class="link" using an XPath expression
xpath_nodes = doc.select_nodes("//a[@class='link']")
```

**Vysvětlení**

* `//a` – vybírá libovolný element `<a>` v libovolné hloubce.  
* `[@class='link']` – omezuje výběr na uzly, jejichž atribut `class` má hodnotu **link**.  

Výsledek, `xpath_nodes`, je kolekce objektů `Node`, přes které můžete iterovat.

---

## Získání odkazů z Wordu pomocí CSS selektoru

Aspose.Words také podporuje CSS‑stylové selektory prostřednictvím metody `query_selector_all`. To je užitečné, pokud vám více vyhovuje syntaxe CSS nebo potřebujete kombinovat více selektorů.

```python
# Step 3: Select the same elements using a CSS selector
css_nodes = doc.query_selector_all("a.link")
```

**Proč použít CSS?**  
CSS selektory jsou často kratší a čitelnější pro vývojáře pracující na webových front‑endech. Selektor `a.link` znamená „libovolný `<a>` element s třídou *link*“, což odpovídá stejnému XPath výrazu, který jsme použili dříve.

---

## Procházení vybraných uzlů a extrakce URL

Jak `xpath_nodes`, tak `css_nodes` obsahují objekty hypertextových odkazů. Hodnotu atributu `href` (skutečnou URL) můžete získat takto:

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

**Očekávaný výstup**

```
Links found with XPath: ['https://example.com/page1', 'https://example.org/resource']
Links found with CSS selector: ['https://example.com/page1', 'https://example.org/resource']
```

Pokud dokument neobsahuje žádné odpovídající elementy `<a class="link">`, budou oba seznamy prázdné.

---

## Výběr uzlů pomocí XPath – pokročilé tipy

Zatímco základní výraz funguje pro jednu třídu, reálné Word soubory často mají více tříd nebo další atributy. Zde je několik vzorů, které můžete potřebovat:

| Cíl | XPath výraz | Vysvětlení |
|------|------------------|-------------|
| Vybrat jakýkoli `<a>`, který má **link** *nebo* **button** jako třídu | `//a[contains(@class, 'link') or contains(@class, 'button')]` | `contains()` kontroluje podřetězec, užitečné, když atribut `class` obsahuje několik hodnot oddělených mezerou. |
| Vybrat hypertextové odkazy, jejichž URL obsahuje `example.com` | `//a[contains(@href, 'example.com')]` | Přímo filtruje podle atributu `href`. |
| Získat odkazy uvnitř konkrétního stylu odstavce | `//p[@style='Heading1']//a[@class='link']` | Omezuje hledání na oblast s daným stylem. |

**Pro tip:** Při práci s více třídami se vyhněte falešným pozitivům tím, že budete porovnávat celá slova:

```python
# Exact match for a single class among many
xpath_nodes = doc.select_nodes("//a[contains(concat(' ', normalize-space(@class), ' '), ' link ')]")
```

---

## Časté úskalí a jak se jim vyhnout

| Problém | Příznak | Řešení |
|-------|----------|-----|
| **Chybějící atribut `class`** – přidali jste odkaz, ale nenastavili třídu. | `xpath_nodes` vrací 0 výsledků. | Ujistěte se, že při vkládání odkazu nastavíte třídu, např. `doc.insert_hyperlink(..., class_name='link')`. |
| **Záměna jmenných prostorů** – Word XML používá jmenné prostory (`w:`), které mohou zlomit jednoduchý XPath. | XPath hází chybu „Invalid expression“. | Použijte přetížení `select_nodes`, které přijímá `NamespaceManager`, nebo se spolehněte na zjednodušený HTML pohled, který Aspose.Words poskytuje (jak je ukázáno výše). |
| **Rozlišování velikosti písmen** – XPath rozlišuje velká a malá písmena. | Hledání `//A[@class='link']` nic nenajde. | Vždy odpovídejte přesnému zápisu názvu elementu (`a`). |
| **Velké dokumenty** – Dotazování 100‑stránkového Word souboru může být pomalé. | Výkon se zdá být pomalý. | Načtěte dokument jednou, znovu použijte stejný objekt `Document` a omezte rozsah XPath na menší podstrom, pokud je to možné (např. `//body//a[@class='link']`). |

---

## Kompletní, spustitelný příklad

Níže je samostatný skript, který můžete zkopírovat, upravit cestu k souboru a spustit přímo.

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

Spuštěním skriptu se vytisknou dva identické seznamy — jeden vytvořený pomocí **how to use xpath**, druhý pomocí CSS alternativy. To ukazuje, že oba styly dotazování jsou zaměnitelné pro případ „výběr elementů podle třídy“.

---

## Závěr

Nyní víte, **how to use xpath** s Aspose.Words k **výběru elementů podle třídy**, **získání odkazů z Wordu** a dokonce **výběru uzlů pomocí xpath** s pokročilejšími vzory. Stejné techniky vám umožní **how to query word** dokumenty pro jakákoli data založená na atributech, což vám poskytne detailní kontrolu nad automatizačními úkoly ve Wordu.

Další kroky, které můžete prozkoumat:

* Kombinovat XPath s obsahovými ovládacími prvky Wordu pro extrakci dat z formulářů.  
* Použít CSS selektor pro dynamické dotazy, když je název třídy zadán uživatelem.  
* Exportovat získané URL do CSV nebo databáze pro další zpracování.  

Neváhejte experimentovat s výše uvedenými vzory a přizpůsobit je vlastní struktuře dokumentů. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy ve vlastních projektech.

- [Jak použít Aspose – převést HTML na Markdown a extrahovat odkazy](/html/english/python/general/how-to-use-aspose-convert-html-to-markdown-and-extract-links/)
- [Jak exportovat odkazy: převést HTML na Markdown s Aspose.Words](/html/english/python/general/how-to-export-links-convert-html-to-markdown-with-aspose-wor/)
- [Jak použít možnosti zdrojů s Aspose.HTML pro Python](/html/english/python/general/how-to-use-resource-options-with-aspose-html-for-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}