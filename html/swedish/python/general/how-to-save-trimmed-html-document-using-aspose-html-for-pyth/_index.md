---
category: general
date: 2026-12-30
description: Lär dig hur du sparar ett trimmat HTML‑dokument med Aspose.HTML för Python.
  Konfigurera resurshanteringsdjupet och generera ren utdata på några minuter.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save trimmed html document
- Aspose.HTML for Python
- HTMLDocument class
- HtmlSaveOptions
- resource handling depth
- trim HTML resources
language: sv
lastmod: 2026-12-30
og_description: Spara trimmat HTML-dokument med Aspose.HTML för Python. Följ den här
  guiden för att konfigurera resurshanteringsdjupet och producera ren HTML-utdata.
og_image_alt: Screenshot of Python code using Aspose.HTML to save a trimmed HTML document
og_title: Spara trimmat HTML-dokument med Aspose.HTML för Python – steg‑för‑steg‑guide
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  headline: How to save trimmed HTML document using Aspose.HTML for Python
  type: TechArticle
- description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  name: How to save trimmed HTML document using Aspose.HTML for Python
  steps:
  - name: Understanding “resource handling depth”
    text: '- **Depth 0** – No external resources are saved; only the original HTML
      remains. - **Depth 1** – Directly linked resources (images, CSS, JS) are saved.
      - **Depth 2‑4** – Nested resources (e.g., CSS importing other CSS) are also
      saved. - **Depth > 4** – Rarely needed; may increase processing time.'
  - name: 1. Missing resources
    text: 'If a linked resource does not exist on disk or cannot be downloaded, Aspose.HTML
      skips it silently. To detect missing assets, enable logging:'
  - name: 2. Large CSS files with many imports
    text: Deep CSS import chains can exceed the default depth. Increase `max_handling_depth`
      cautiously, as higher values may increase memory consumption.
  - name: 3. Preserving specific resources
    text: 'If you need to keep a particular script or stylesheet regardless of depth,
      add it manually after saving:'
  - name: 4. Encoding issues
    text: 'Aspose.HTML respects the original document’s encoding. For UTF‑8 source
      files, no extra steps are required. For other encodings, specify the charset
      when loading:'
  type: HowTo
- questions:
  - answer: Yes. Inline `style` attributes are part of the HTML markup and are preserved
      regardless of depth.
    question: Does the trimmed document retain inline styles?
  - answer: Set `save_options.resource_handling_options.resource_type = ResourceType.CSS`
      to limit handling to CSS only.
    question: Can I exclude JavaScript while keeping CSS?
  - answer: 'Fonts referenced via `@font-face` are treated as resources. Their inclusion
      depends on the configured depth and the `resource_type` filter. ## Conclusion
      You now know how to **save trimmed HTML document** using Aspose.HTML for Python,
      configure `resource handling depth`, and verify the clean output.'
    question: Will external fonts be downloaded?
  type: FAQPage
tags:
- Aspose.HTML
- Python
- HTML processing
- resource handling
title: Hur man sparar trimmat HTML-dokument med Aspose.HTML för Python
url: /sv/python/general/how-to-save-trimmed-html-document-using-aspose-html-for-pyth/
---

# Hur man sparar ett trimmat HTML‑dokument med Aspose.HTML för Python

Om du behöver **spara ett trimmat HTML‑dokument** efter att ha tagit bort onödiga resurser, visar den här guiden de exakta stegen. Du kommer att se hur du laddar en HTML‑fil, konfigurerar djupet för resurshantering och skriver en ren utdatafil med Aspose.HTML för Python.

Att trimma HTML minskar sidans storlek, förbättrar laddningstiden och eliminerar brutna länkar. Handledningen täcker hela arbetsflödet, från förutsättningar till verifiering, och svarar på vanliga “vad händer om”‑scenarier såsom hantering av djupa resurs‑träd eller bevarande av specifika tillgångar.

## Förutsättningar

Innan du börjar, se till att du har:

- Python 3.8 eller nyare installerat.
- En aktiv Aspose.HTML för Python‑licens (eller en tillfällig utvärderingsnyckel).
- Paketet `aspose-html` installerat via `pip install aspose-html`.
- En käll‑HTML‑fil (`input.html`) placerad i en känd katalog.

Dessa saker säkerställer att koden körs utan ytterligare konfiguration.

## Steg 1: Ladda HTML‑dokumentet med HTMLDocument‑klassen

`HTMLDocument`‑klassen representerar källfilen i minnet. Att ladda filen är det första kravet för all vidare bearbetning.

```python
from aspose.html import HTMLDocument

# Load the source HTML document
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html")
```

*Varför detta är viktigt*: Att instansiera `HTMLDocument` analyserar markupen, bygger ett DOM‑träd och förbereder dokumentet för manipulation. Utan att ladda dokumentet har efterföljande sparalternativ ingen kontext.

## Steg 2: Skapa HtmlSaveOptions och ange djup för resurshantering

`HtmlSaveOptions` låter dig styra hur resurser (bilder, CSS, skript) behandlas under sparoperationen. Genom att justera `resource_handling_options.max_handling_depth` definierar du hur många nivåer av länkade resurser biblioteket kommer att följa.

```python
from aspose.html import HtmlSaveOptions, ResourceHandlingOptions

# Create save options and configure resource handling depth
save_options = HtmlSaveOptions()
save_options.resource_handling_options = ResourceHandlingOptions()
save_options.resource_handling_options.max_handling_depth = 4
```

*Varför detta är viktigt*: Ett djup på `4` talar om för Aspose.HTML att följa upp till fyra lager av länkade resurser (t.ex. en CSS‑fil som importerar en annan CSS‑fil). Att sätta djupet förhindrar oändlig rekursion och trimmar utdata till de mest relevanta tillgångarna.

### Förståelse av “resource handling depth”

- **Depth 0** – Inga externa resurser sparas; endast den ursprungliga HTML:n kvarstår.  
- **Depth 1** – Direkt länkade resurser (bilder, CSS, JS) sparas.  
- **Depth 2‑4** – Inbäddade resurser (t.ex. CSS som importerar annan CSS) sparas också.  
- **Depth > 4** – Sällan behövs; kan öka bearbetningstiden.

Välj ett djup som matchar ditt projekts krav. För de flesta uppgifter som innebär trimning av webbsidor ger ett djup på 3‑4 en bra balans mellan fullständighet och prestanda.

## Steg 3: Spara det trimmade HTML‑dokumentet

Med alternativen konfigurerade, anropa `save`‑metoden för att skriva den rensade filen. Denna operation respekterar djupinställningen och tar bort alla resurser utanför den konfigurerade gränsen.

```python
# Save the trimmed document using the configured options
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

*Varför detta är viktigt*: `save`‑metoden skriver en ny HTML‑fil som bara innehåller resurserna upp till det angivna djupet. Resultatet är ett **trimmat HTML‑dokument** som laddas snabbare och är enklare att arkivera.

## Steg 4: Verifiera utdata (valfritt men rekommenderat)

Efter sparandet, öppna `output.html` i en webbläsare eller analysera den med ett verktyg som BeautifulSoup för att säkerställa att oönskade resurser har försvunnit.

```python
from bs4 import BeautifulSoup

with open("YOUR_DIRECTORY/output.html", "r", encoding="utf-8") as f:
    soup = BeautifulSoup(f, "html.parser")

# Count <img> tags to verify image trimming
img_count = len(soup.find_all("img"))
print(f"Number of images in trimmed document: {img_count}")
```

Det utskrivna antalet bör bara återspegla de bilder som låg inom hanteringsdjupet. Om siffran är högre än förväntat, gå tillbaka och justera värdet för `max_handling_depth`.

## Hantera vanliga kantfall

### 1. Saknade resurser

Om en länkad resurs inte finns på disken eller inte kan hämtas, hoppar Aspose.HTML över den tyst. För att upptäcka saknade tillgångar, aktivera loggning:

```python
save_options.logging = True  # Enable detailed logs
```

Kontrollera konsolutdata för varningar om otillgängliga filer.

### 2. Stora CSS‑filer med många import

Djupa CSS‑importkedjor kan överstiga standarddjupet. Öka `max_handling_depth` försiktigt, eftersom högre värden kan öka minnesförbrukningen.

### 3. Bevara specifika resurser

Om du behöver behålla ett specifikt skript eller en stilfil oavsett djup, lägg till den manuellt efter sparandet:

```python
# Append a custom script tag after trimming
script_tag = html_doc.create_element("script")
script_tag.set_attribute("src", "essential.js")
html_doc.body.append_child(script_tag)
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

### 4. Kodningsproblem

Aspose.HTML respekterar den ursprungliga dokumentets kodning. För UTF‑8‑källfiler krävs inga extra steg. För andra kodningar, ange teckenuppsättningen när du laddar:

```python
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html", encoding="iso-8859-1")
```

## Proffstips för optimal trimning

- **Återanvänd sparalternativ**: Skapa en enda `HtmlSaveOptions`‑instans om du bearbetar många filer i en loop; detta minskar overhead för objekt‑skapande.  
- **Batchbearbetning**: Kombinera laddning, konfiguration och sparning i en `for`‑loop för att automatiskt trimma en hel katalog.  
- **Profilera prestanda**: Använd Pythons `time`‑modul för att mäta hur olika djupvärden påverkar bearbetningstiden, särskilt för stora webbplatser.

```python
import time, os

def trim_html(file_path, out_path, depth=4):
    start = time.time()
    doc = HTMLDocument(file_path)
    opts = HtmlSaveOptions()
    opts.resource_handling_options = ResourceHandlingOptions()
    opts.resource_handling_options.max_handling_depth = depth
    doc.save(out_path, opts)
    print(f"Trimmed {os.path.basename(file_path)} in {time.time() - start:.2f}s")

# Example batch call
for file in os.listdir("YOUR_DIRECTORY"):
    if file.endswith(".html"):
        trim_html(f"YOUR_DIRECTORY/{file}", f"YOUR_DIRECTORY/trimmed/{file}")
```

## Vanliga frågor

**Q: Behåller det trimmade dokumentet inline‑stilar?**  
A: Ja. Inline‑`style`‑attribut är en del av HTML‑markupen och bevaras oavsett djup.

**Q: Kan jag exkludera JavaScript samtidigt som jag behåller CSS?**  
A: Sätt `save_options.resource_handling_options.resource_type = ResourceType.CSS` för att begränsa hanteringen till enbart CSS.

**Q: Kommer externa teckensnitt att hämtas?**  
A: Teckensnitt som refereras via `@font-face` behandlas som resurser. Deras inkludering beror på det konfigurerade djupet och filtret `resource_type`.

## Slutsats

Du vet nu hur du **sparar ett trimmat HTML‑dokument** med Aspose.HTML för Python, konfigurerar `resource handling depth` och verifierar den rena utdata. Handledningen gick igenom hur man laddar HTMLDocument‑klassen, ställer in HtmlSaveOptions, hanterar kantfall och optimerar batch‑operationer.

Nästa steg är att utforska relaterade ämnen såsom **konvertera HTML till PDF med Aspose.HTML**, **bädda teckensnitt i trimmade sidor** eller **integrera trimningsprocessen i en CI‑pipeline**. Experimentera med olika djupvärden och resursfilter för att anpassa utdata efter ditt projekts prestandamål.

---  
## Vad bör du lära dig härnäst?

De följande handledningarna täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to configure HTML resource handling in Python and load an HTML document](/html/english/python/general/how-to-configure-html-resource-handling-in-python-and-load-a/)
- [How to Set max_handling_depth in Aspose.HTML Python – Complete Guide](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [How to limit nested resource depth with Aspose.HTML in Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)