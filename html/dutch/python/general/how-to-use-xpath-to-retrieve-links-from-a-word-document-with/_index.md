---
category: general
date: 2026-12-03
description: Leer hoe je XPath in Python met Aspose.Words kunt gebruiken om elementen
  op klasse te selecteren en links uit een Word‑document op te halen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to use xpath
- select elements by class
- how to query word
- retrieve links from word
- select nodes with xpath
language: nl
lastmod: 2026-12-03
og_description: Hoe je XPath in Python met Aspose.Words gebruikt om elementen op class
  te selecteren en links uit een Word‑document op te halen. Volg het volledige voorbeeld.
og_image_alt: Diagram illustrating how to use XPath to select link elements in a Word
  document
og_title: Hoe XPath te gebruiken om links uit een Word‑document op te halen – stapsgewijze
  handleiding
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
title: Hoe XPath te gebruiken om links uit een Word‑document op te halen met Aspose.Words
url: /nl/python/general/how-to-use-xpath-to-retrieve-links-from-a-word-document-with/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe XPath te gebruiken om links uit een Word‑document op te halen met Aspose.Words

Als je **how to use xpath** moet gebruiken om specifieke gegevens uit een Word‑bestand te halen, laat deze gids je precies dat zien. Je ziet hoe je een .docx kunt queryen, elementen op klasse selecteert en links uit Word haalt zonder handmatig XML te schrijven.

Het voorbeeld gebruikt Aspose.Words for Python via .NET, maar de concepten—XPath‑syntaxis, op klasse gebaseerde selectie en knooppunt‑ophaling—zijn van toepassing op elke bibliotheek die de Word‑DOM blootlegt. Aan het einde van deze tutorial kun je:

* Een Word‑document programmatisch laden.  
* Een XPath‑expressie gebruiken om **select elements by class**.  
* Een CSS‑selector als alternatief gebruiken.  
* Over de resultset itereren en de hyperlink‑URL’s extraheren.

> **Prerequisite** – Je moet een geldige Aspose.Words for Python‑licentie hebben (of de gratis evaluatie gebruiken) en Python 3.8+ geïnstalleerd hebben.

---

## Hoe XPath te gebruiken met Aspose.Words

De eerste stap is het aanmaken van een `Document`‑object dat het .docx‑bestand vertegenwoordigt. Aspose.Words laadt het volledige Open XML‑pakket in het geheugen, waardoor een DOM‑achtige API beschikbaar is die je met XPath kunt queryen.

```python
# Step 1: Load the document you want to query
from aspose.words import Document

# Replace the path with your own .docx file
doc = Document("YOUR_DIRECTORY/input.docx")
```

**Waarom dit belangrijk is:** Het één keer laden van het document geeft je een enkele bron van waarheid. Alle daaropvolgende queries worden uitgevoerd tegen dit in‑memory model, wat snel en veilig is voor herhaaldelijk gebruik.

---

## Elementen selecteren op klasse met XPath

XPath kan knooppunten filteren op basis van attribuutwaarden, waardoor het perfect is voor “select elements by class” scenario’s. In een Word‑document worden hyperlinks opgeslagen als `<w:hyperlink>`‑elementen die in de HTML‑weergave renderen als `<a>`. Het `class`‑attribuut maakt geen deel uit van het native Word‑schema, maar als je aangepaste HTML hebt ingevoegd of content‑controls hebt gebruikt die naar een klasse mappen, zal het attribuut aanwezig zijn.

```python
# Step 2: Select all <a> elements with class="link" using an XPath expression
xpath_nodes = doc.select_nodes("//a[@class='link']")
```

**Explanation**

* `//a` – selecteert elk `<a>`‑element op welke diepte dan ook.  
* `[@class='link']` – beperkt de selectie tot knooppunten waarvan het `class`‑attribuut gelijk is aan **link**.  

Het resultaat, `xpath_nodes`, is een collectie van `Node`‑objecten waar je over kunt itereren.

---

## Links ophalen uit Word met een CSS‑selector

Aspose.Words ondersteunt ook CSS‑style selectors via de `query_selector_all`‑methode. Dit is handig wanneer je meer vertrouwd bent met CSS‑syntaxis of meerdere selectors moet combineren.

```python
# Step 3: Select the same elements using a CSS selector
css_nodes = doc.query_selector_all("a.link")
```

**Waarom CSS gebruiken?**  
CSS‑selectors zijn vaak korter en leesbaarder voor ontwikkelaars die aan web‑front‑ends werken. De selector `a.link` betekent “elk `<a>`‑element met een klasse *link*”, wat direct overeenkomt met dezelfde XPath‑expressie die we eerder gebruikten.

---

## Over de geselecteerde knooppunten itereren en URL’s extraheren

Zowel `xpath_nodes` als `css_nodes` bevatten hyperlink‑objecten. Je kunt het `href`‑attribuut (de daadwerkelijke URL) als volgt ophalen:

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

**Verwachte output**

```
Links found with XPath: ['https://example.com/page1', 'https://example.org/resource']
Links found with CSS selector: ['https://example.com/page1', 'https://example.org/resource']
```

Als het document geen overeenkomende `<a class="link">`‑elementen bevat, zullen beide lijsten leeg zijn.

---

## Knopen selecteren met XPath – geavanceerde tips

Hoewel de basisexpressie werkt voor één klasse, hebben echte Word‑bestanden vaak meerdere klassen of extra attributen. Hier zijn een paar patronen die je mogelijk nodig hebt:

| Doel | XPath‑expressie | Uitleg |
|------|------------------|-------------|
| Match any `<a>` that has **link** *or* **button** as a class | `//a[contains(@class, 'link') or contains(@class, 'button')]` | `contains()` controleert op een substring, handig wanneer het `class`‑attribuut meerdere door spaties gescheiden waarden bevat. |
| Select hyperlinks whose URL contains `example.com` | `//a[contains(@href, 'example.com')]` | Filtert direct op het `href`‑attribuut. |
| Retrieve links inside a specific paragraph style | `//p[@style='Heading1']//a[@class='link']` | Beperkt de zoekopdracht tot een specifiek gestileerd gebied. |

**Pro tip:** Bij het omgaan met meerdere klassen, vermijd valse positieven door volledige woorden te matchen:

```python
# Exact match for a single class among many
xpath_nodes = doc.select_nodes("//a[contains(concat(' ', normalize-space(@class), ' '), ' link ')]")
```

---

## Veelvoorkomende valkuilen en hoe ze te vermijden

| Probleem | Symptoom | Oplossing |
|-------|----------|-----|
| **Missing `class` attribute** – je hebt een hyperlink toegevoegd maar de class niet ingesteld. | `xpath_nodes` geeft 0 resultaten terug. | Zorg ervoor dat je de class instelt bij het invoegen van de hyperlink, bijv. `doc.insert_hyperlink(..., class_name='link')`. |
| **Namespace confusion** – Word XML gebruikt namespaces (`w:`) die eenvoudige XPath kunnen breken. | XPath geeft “Invalid expression” fouten. | Gebruik de `select_nodes`‑overload die een `NamespaceManager` accepteert, of vertrouw op de vereenvoudigde HTML‑weergave die Aspose.Words biedt (zoals hierboven getoond). |
| **Case sensitivity** – XPath is hoofdlettergevoelig. | Zoeken naar `//A[@class='link']` levert niets op. | Match altijd de exacte hoofdlettercase van de elementnaam (`a`). |
| **Large documents** – Het queryen van een Word‑bestand van 100 pagina's kan traag zijn. | De prestaties lijken traag. | Laad het document één keer, hergebruik hetzelfde `Document`‑object, en beperk de XPath‑scope tot een kleinere subtree indien mogelijk (bijv. `//body//a[@class='link']`). |

---

## Volledig, uitvoerbaar voorbeeld

Hieronder staat een zelfstandige script die je kunt kopiëren, het bestandspad aanpassen en direct kunt uitvoeren.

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

Het uitvoeren van het script print twee identieke lijsten—een gegenereerd door **how to use xpath**, de andere door de CSS‑alternatief. Dit toont aan dat beide query‑stijlen uitwisselbaar zijn voor het “select elements by class”‑geval.

---

## Conclusie

Je weet nu **how to use xpath** met Aspose.Words om **select elements by class** te doen, **links uit Word** op te halen, en zelfs **select nodes with xpath** te gebruiken met meer geavanceerde patronen. Dezelfde technieken laten je **how to query word** documenten raadplegen voor elke op attributen gebaseerde data, waardoor je fijne controle krijgt over Word‑automatiseringstaken.

Volgende stappen die je kunt verkennen:

* Combineer XPath met Word‑content‑controls om formulierdata te extraheren.  
* Gebruik de CSS‑selector voor dynamische queries wanneer de klassenaam wordt opgegeven door gebruikersinvoer.  
* Exporteer de geëxtraheerde URL’s naar CSV of een database voor verdere verwerking.

Voel je vrij om met de bovenstaande patronen te experimenteren en ze aan te passen aan je eigen documentstructuren. Veel plezier met coderen!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe Aspose te gebruiken – HTML naar Markdown converteren en links extraheren](/html/english/python/general/how-to-use-aspose-convert-html-to-markdown-and-extract-links/)
- [Hoe links te exporteren: HTML naar Markdown converteren met Aspose.Words](/html/english/python/general/how-to-export-links-convert-html-to-markdown-with-aspose-wor/)
- [Hoe resource‑opties te gebruiken met Aspose.HTML voor Python](/html/english/python/general/how-to-use-resource-options-with-aspose-html-for-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}