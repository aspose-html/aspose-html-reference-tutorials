---
category: general
date: 2026-12-30
description: Scopri come salvare un documento HTML ottimizzato con Aspose.HTML per
  Python. Configura la profondità di gestione delle risorse e genera un output pulito
  in pochi minuti.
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
language: it
lastmod: 2026-12-30
og_description: Salva documento HTML ridotto con Aspose.HTML per Python. Segui questa
  guida per configurare la profondità di gestione delle risorse e produrre un output
  HTML pulito.
og_image_alt: Screenshot of Python code using Aspose.HTML to save a trimmed HTML document
og_title: Salva documento HTML ritagliato con Aspose.HTML per Python – guida passo
  passo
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
title: Come salvare un documento HTML ridotto usando Aspose.HTML per Python
url: /it/python/general/how-to-save-trimmed-html-document-using-aspose-html-for-pyth/
---

# Come salvare un documento HTML ridotto usando Aspose.HTML per Python

Se hai bisogno di **salvare un documento HTML ridotto** dopo aver rimosso risorse non necessarie, questa guida mostra i passaggi esatti. Vedrai come caricare un file HTML, configurare la profondità di gestione delle risorse e scrivere un file di output pulito con Aspose.HTML per Python.

Ridurre l'HTML diminuisce la dimensione della pagina, migliora i tempi di caricamento ed elimina i collegamenti interrotti. Il tutorial copre l'intero flusso di lavoro, dai prerequisiti alla verifica, e risponde a scenari “cosa succede se” comuni, come la gestione di alberi di risorse profondi o la conservazione di asset specifici.

## Prerequisiti

Prima di iniziare, assicurati di avere:

- Python 3.8 o versioni successive installate.  
- Una licenza attiva di Aspose.HTML per Python (o una chiave di valutazione temporanea).  
- Il pacchetto `aspose-html` installato tramite `pip install aspose-html`.  
- Un file HTML di origine (`input.html`) collocato in una directory nota.  

Questi elementi garantiscono che il codice venga eseguito senza configurazioni aggiuntive.

## Passo 1: Caricare il documento HTML con la classe HTMLDocument

La classe `HTMLDocument` rappresenta il file di origine in memoria. Il caricamento del file è il primo requisito per qualsiasi ulteriore elaborazione.

```python
from aspose.html import HTMLDocument

# Load the source HTML document
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html")
```

*Perché è importante*: l'istanza di `HTMLDocument` analizza il markup, costruisce un albero DOM e prepara il documento per la manipolazione. Senza caricare il documento, le successive opzioni di salvataggio non hanno contesto.

## Passo 2: Creare HtmlSaveOptions e impostare la profondità di gestione delle risorse

`HtmlSaveOptions` consente di controllare come le risorse (immagini, CSS, script) vengono trattate durante l'operazione di salvataggio. Modificando `resource_handling_options.max_handling_depth` si definisce quante livelli di risorse collegate la libreria seguirà.

```python
from aspose.html import HtmlSaveOptions, ResourceHandlingOptions

# Create save options and configure resource handling depth
save_options = HtmlSaveOptions()
save_options.resource_handling_options = ResourceHandlingOptions()
save_options.resource_handling_options.max_handling_depth = 4
```

*Perché è importante*: una profondità di `4` indica ad Aspose.HTML di seguire fino a quattro livelli di risorse collegate (ad esempio, un file CSS che importa un altro CSS). Impostare la profondità evita ricorsioni infinite e riduce l'output alle risorse più pertinenti.

### Comprendere la “profondità di gestione delle risorse”

- **Depth 0** – Nessuna risorsa esterna viene salvata; rimane solo l'HTML originale.  
- **Depth 1** – Vengono salvate le risorse direttamente collegate (immagini, CSS, JS).  
- **Depth 2‑4** – Vengono salvate anche le risorse nidificate (ad es. CSS che importa altri CSS).  
- **Depth > 4** – Raramente necessario; può aumentare i tempi di elaborazione.  

Scegli una profondità che corrisponda ai requisiti del tuo progetto. Per la maggior parte delle attività di riduzione di pagine web, una profondità di 3‑4 bilancia completezza e prestazioni.

## Passo 3: Salvare il documento HTML ridotto

Con le opzioni configurate, chiama il metodo `save` per scrivere il file pulito. Questa operazione rispetta l'impostazione di profondità e rimuove tutte le risorse oltre il limite configurato.

```python
# Save the trimmed document using the configured options
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

*Perché è importante*: il metodo `save` scrive un nuovo file HTML che contiene solo le risorse fino alla profondità specificata. Il risultato è un **documento HTML ridotto** che si carica più velocemente ed è più facile da archiviare.

## Passo 4: Verificare l'output (opzionale ma consigliato)

Dopo il salvataggio, apri `output.html` in un browser o analizzalo con uno strumento come BeautifulSoup per assicurarti che le risorse indesiderate siano state rimosse.

```python
from bs4 import BeautifulSoup

with open("YOUR_DIRECTORY/output.html", "r", encoding="utf-8") as f:
    soup = BeautifulSoup(f, "html.parser")

# Count <img> tags to verify image trimming
img_count = len(soup.find_all("img"))
print(f"Number of images in trimmed document: {img_count}")
```

Il conteggio stampato dovrebbe riflettere solo le immagini che rientrano nella profondità di gestione. Se il numero è superiore a quanto previsto, rivedi il valore di `max_handling_depth`.

## Gestione dei casi limite più comuni

### 1. Risorse mancanti

Se una risorsa collegata non esiste sul disco o non può essere scaricata, Aspose.HTML la ignora silenziosamente. Per rilevare asset mancanti, abilita il logging:

```python
save_options.logging = True  # Enable detailed logs
```

Controlla l'output della console per avvisi su file non disponibili.

### 2. File CSS di grandi dimensioni con molti import

Catene di import CSS profonde possono superare la profondità predefinita. Incrementa `max_handling_depth` con cautela, poiché valori più alti possono aumentare il consumo di memoria.

### 3. Conservare risorse specifiche

Se devi mantenere uno script o un foglio di stile particolare indipendentemente dalla profondità, aggiungilo manualmente dopo il salvataggio:

```python
# Append a custom script tag after trimming
script_tag = html_doc.create_element("script")
script_tag.set_attribute("src", "essential.js")
html_doc.body.append_child(script_tag)
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

### 4. Problemi di codifica

Aspose.HTML rispetta la codifica originale del documento. Per file sorgente UTF‑8, non sono necessari passaggi aggiuntivi. Per altre codifiche, specifica il charset durante il caricamento:

```python
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html", encoding="iso-8859-1")
```

## Suggerimenti professionali per una riduzione ottimale

- **Riutilizza le opzioni di salvataggio**: crea un'unica istanza di `HtmlSaveOptions` se elabori molti file in un ciclo; questo riduce l'overhead di creazione degli oggetti.  
- **Elaborazione batch**: combina caricamento, configurazione e salvataggio all'interno di un `for` loop per automatizzare la riduzione di un'intera directory.  
- **Profilo delle prestazioni**: usa il modulo `time` di Python per misurare come valori di profondità diversi influenzano i tempi di elaborazione, soprattutto per siti di grandi dimensioni.  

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

## Domande frequenti

**D: Il documento ridotto conserva gli stili inline?**  
R: Sì. Gli attributi `style` inline fanno parte del markup HTML e vengono preservati indipendentemente dalla profondità.

**D: Posso escludere JavaScript mantenendo CSS?**  
R: Imposta `save_options.resource_handling_options.resource_type = ResourceType.CSS` per limitare la gestione solo al CSS.

**D: I font esterni verranno scaricati?**  
R: I font referenziati tramite `@font-face` sono trattati come risorse. La loro inclusione dipende dalla profondità configurata e dal filtro `resource_type`.

## Conclusione

Ora sai come **salvare un documento HTML ridotto** usando Aspose.HTML per Python, configurare la **profondità di gestione delle risorse** e verificare l'output pulito. La guida ha coperto il caricamento della classe HTMLDocument, l'impostazione di HtmlSaveOptions, la gestione dei casi limite e l'ottimizzazione delle operazioni batch.

Successivamente, esplora argomenti correlati come **convertire HTML in PDF con Aspose.HTML**, **incorporare font in pagine ridotte**, o **integrare il processo di riduzione in una pipeline CI**. Sperimenta con valori di profondità e filtri delle risorse per adattare l'output agli obiettivi di prestazione del tuo progetto.

---  
## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to configure HTML resource handling in Python and load an HTML document](/html/english/python/general/how-to-configure-html-resource-handling-in-python-and-load-a/)
- [How to Set max_handling_depth in Aspose.HTML Python – Complete Guide](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [How to limit nested resource depth with Aspose.HTML in Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)