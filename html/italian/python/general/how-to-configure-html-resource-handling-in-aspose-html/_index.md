---
category: general
date: 2026-12-30
description: Impara a configurare la gestione delle risorse HTML con Aspose.HTML.
  Limita la profondità delle risorse annidate e salva i documenti in modo efficiente
  utilizzando HtmlSaveOptions.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- configure HTML resource handling
- resource handling options
- HtmlSaveOptions
- nested resource depth
- HTMLDocument save
language: it
lastmod: 2026-12-30
og_description: Configura la gestione delle risorse HTML in Aspose.HTML per limitare
  la profondità delle risorse annidate. Segui questa guida completa per salvare HTML
  in modo efficiente.
og_image_alt: Code view illustrating how to configure HTML resource handling with
  Aspose.HTML
og_title: Configura la gestione delle risorse HTML – guida passo‑passo per Aspose.HTML
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  headline: How to configure HTML resource handling in Aspose.HTML
  type: TechArticle
- description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  name: How to configure HTML resource handling in Aspose.HTML
  steps:
  - name: Sets a depth limit of five levels for resource handling.
    text: Sets a depth limit of five levels for resource handling.
  - name: Embeds all allowed resources directly into the output HTML.
    text: Embeds all allowed resources directly into the output HTML.
  - name: Loads `big.html` from the specified directory.
    text: Loads `big.html` from the specified directory.
  - name: Saves the processed file as `out.html`, respecting the depth limit.
    text: Saves the processed file as `out.html`, respecting the depth limit.
  type: HowTo
tags:
- Aspose.HTML
- HTML processing
- .NET
title: Come configurare la gestione delle risorse HTML in Aspose.HTML
url: /it/python/general/how-to-configure-html-resource-handling-in-aspose-html/
---

# Come configurare la gestione delle risorse HTML in Aspose.HTML

Se hai bisogno di **configurare la gestione delle risorse HTML** per pagine web di grandi dimensioni, questa guida ti mostra i passaggi esatti. Limitando la profondità delle risorse annidate eviti download incontrollati e mantieni i file di output prevedibili.

In questo tutorial vedrai come utilizzare **ResourceHandlingOptions**, collegarli a **HtmlSaveOptions** e infine salvare un `HTMLDocument` con i limiti configurati. Non sono necessari strumenti esterni—basta la libreria Aspose.HTML per .NET.

## Prerequisites

Prima di iniziare, assicurati di avere:

* .NET 6.0 o versioni successive installate  
* Una licenza o una copia di valutazione gratuita di **Aspose.HTML for .NET**  
* Un IDE come Visual Studio 2022 (qualsiasi editor che supporta C# funziona)  

Gli snippet di codice presumono che tu abbia aggiunto il pacchetto NuGet `Aspose.Html` al tuo progetto:

```bash
dotnet add package Aspose.Html
```

## Passo 1: Creare e configurare **resource handling options**

La prima cosa da fare è istanziare un oggetto `ResourceHandlingOptions` e impostare `MaxHandlingDepth`. Questa proprietà indica al salvataggio quanti livelli di risorse collegate (immagini, CSS, script, ecc.) deve seguire prima di fermarsi.

```csharp
using Aspose.Html;
using Aspose.Html.Saving;

// Step 1 – configure resource handling
var handlingOptions = new ResourceHandlingOptions
{
    // Stop after 5 levels of nested resources.
    MaxHandlingDepth = 5
};
```

*Perché è importante:* Le pagine HTML di grandi dimensioni spesso fanno riferimento ad altre pagine, che a loro volta referenziano ulteriori risorse. Senza un limite di profondità il salvataggio potrebbe attraversare l'intero web, provocando errori di out‑of‑memory o file di output eccessivamente grandi. Impostare `MaxHandlingDepth` a un valore sensato, ad esempio **5**, bilancia la completezza con le prestazioni.

## Passo 2: Collegare le opzioni a **HtmlSaveOptions**

Successivamente, crea un'istanza di `HtmlSaveOptions` e assegna il `ResourceHandlingOptions` appena configurato. `HtmlSaveOptions` controlla come il documento viene scritto su disco, inclusa l'opzione di incorporare, salvare esternamente o ignorare le risorse.

```csharp
// Step 2 – attach the handling options to save options
var saveOptions = new HtmlSaveOptions
{
    ResourceHandlingOptions = handlingOptions,
    // Optional: embed all resources into the HTML file.
    EmbedResources = true
};
```

*Perché è importante:* Collegando il `ResourceHandlingOptions` a `HtmlSaveOptions`, garantisci che il limite di profondità sia rispettato durante l'operazione di salvataggio. Il flag `EmbedResources` è opzionale ma spesso utile quando è necessario un unico file HTML autonomo.

## Passo 3: Caricare il documento HTML di origine e salvarlo con le opzioni configurate

Ora carica il file HTML originale con `HTMLDocument` e chiama `Save`, passando `HtmlSaveOptions`. Il salvataggio rispetterà la profondità massima di gestione definita in precedenza.

```csharp
// Step 3 – load and save the document using the configured options
var sourcePath = @"YOUR_DIRECTORY\big.html";
var outputPath = @"YOUR_DIRECTORY\out.html";

var document = new HTMLDocument(sourcePath);
document.Save(outputPath, saveOptions);
```

*Perché è importante:* Questa singola chiamata esegue il lavoro pesante—analizza la sorgente, scarica le risorse collegate fino alla profondità definita e scrive l'HTML finale. Poiché hai **configurato la gestione delle risorse HTML**, l'operazione termina rapidamente e le dimensioni dell'output rimangono sotto controllo.

### Output previsto

Dopo aver eseguito il programma, `out.html` conterrà:

* Il markup originale da `big.html`  
* Tutte le risorse fino a cinque livelli di profondità (immagini, CSS, font, ecc.) incorporate direttamente se `EmbedResources` è `true`  
* Nessun riferimento a risorse oltre il quinto livello, evitando download interrotti o infiniti  

Apri `out.html` in un browser per verificare che la pagina venga renderizzata correttamente e che non vengano effettuate chiamate di rete esterne per risorse più profonde.

## Varianti comuni e casi limite

| Situazione | Come adattare il codice |
|------------|--------------------------|
| **Vuoi ignorare tutte le risorse esterne** | Imposta `saveOptions.EmbedResources = false` e opzionalmente `saveOptions.ResourceSavingMode = ResourceSavingMode.NoResources`. |
| **Profondità diversa necessaria per un progetto specifico** | Modifica `handlingOptions.MaxHandlingDepth` al numero richiesto (ad esempio `2` per salvataggi superficiali). |
| **Salvare su uno stream di memoria invece che su un file** | Sostituisci `document.Save(outputPath, saveOptions);` con `using var stream = new MemoryStream(); document.Save(stream, saveOptions);` |
| **Eseguire su .NET Core senza licenza** | Usa la modalità di valutazione gratuita; l'uso dell'API rimane lo stesso. |
| **Elaborare molti file HTML in batch** | Racchiudi la logica a tre passaggi in un ciclo `foreach` e riutilizza lo stesso oggetto `saveOptions` per evitare allocazioni ridondanti. |

**Suggerimento professionale:** Se noti immagini mancanti dopo il salvataggio, aumenta `MaxHandlingDepth` o ispeziona l'HTML di origine per `<iframe>` o dichiarazioni CSS `@import` annidate in profondità che potrebbero superare il limite.

## Esempio completo e eseguibile

Di seguito è riportata un'applicazione console completa che dimostra l'intero flusso di lavoro. Copia il codice in un nuovo `.csproj` ed eseguilo.

```csharp
using System;
using Aspose.Html;
using Aspose.Html.Saving;

namespace HtmlResourceHandlingDemo
{
    class Program
    {
        static void Main()
        {
            // Configure resource handling – stop after 5 levels.
            var handlingOptions = new ResourceHandlingOptions
            {
                MaxHandlingDepth = 5
            };

            // Prepare save options and attach the handling configuration.
            var saveOptions = new HtmlSaveOptions
            {
                ResourceHandlingOptions = handlingOptions,
                EmbedResources = true   // Produce a single self‑contained HTML file.
            };

            // Paths – modify to point to your actual files.
            string sourcePath = @"YOUR_DIRECTORY\big.html";
            string outputPath = @"YOUR_DIRECTORY\out.html";

            // Load the source document.
            var document = new HTMLDocument(sourcePath);

            // Save using the configured options.
            document.Save(outputPath, saveOptions);

            Console.WriteLine($"Document saved to {outputPath} with max handling depth {handlingOptions.MaxHandlingDepth}.");
        }
    }
}
```

**Cosa fa questo programma:**

1. Imposta un limite di profondità di cinque livelli per la gestione delle risorse.  
2. Incorpora tutte le risorse consentite direttamente nell'HTML di output.  
3. Carica `big.html` dalla directory specificata.  
4. Salva il file elaborato come `out.html`, rispettando il limite di profondità.  

Esegui il programma, quindi apri `out.html` in qualsiasi browser. Dovresti vedere la pagina renderizzata esattamente come l'originale, ma senza richieste di rete per risorse più profonde di cinque livelli.

## Conclusione

Ora sai come **configurare la gestione delle risorse HTML** in Aspose.HTML, limitare la profondità delle risorse annidate e salvare i documenti in modo efficiente. Creando un oggetto `ResourceHandlingOptions`, collegandolo a `HtmlSaveOptions` e utilizzando queste opzioni quando chiami `HTMLDocument.Save`, ottieni il pieno controllo su come vengono elaborate le risorse esterne.

Successivamente, potresti esplorare:

* **Regolare finemente le modalità di salvataggio delle risorse** (ad es., `ResourceSavingMode.External`)  
* **Comprimere le risorse incorporate** per ridurre la dimensione del file  
* **Elaborare in batch più file HTML** con parallelismo per migrazioni su larga scala  

Sperimenta con diversi valori di `MaxHandlingDepth` e strategie di incorporamento per trovare il punto ottimale per le esigenze di prestazioni e dimensioni del tuo progetto. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Gestore risorse personalizzato in Aspose HTML – Guida al salvataggio su stream](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Come limitare la profondità delle risorse annidate con Aspose.HTML in Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)
- [Creare opzioni di gestione delle risorse e caricare un documento HTML in Python](/html/english/python/general/create-resource-handling-options-and-load-an-html-document-i/)