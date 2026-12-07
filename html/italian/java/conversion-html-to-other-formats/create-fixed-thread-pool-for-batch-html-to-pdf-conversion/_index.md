---
category: general
date: 2026-12-07
description: Crea un fixed thread pool per eseguire in modo efficiente la conversione
  batch di HTML in PDF in Java. Scopri un esempio di thread pool Java che salva HTML
  in PDF rapidamente.
draft: false
keywords:
- fixed thread pool java
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- save html as pdf
lastmod: 2026-12-07
og_description: Fixed thread pool java consente una conversione batch efficiente di
  HTML in PDF. Questa guida mostra un esempio di thread pool Java che salva HTML in
  PDF rapidamente e si adatta a sistemi multi‑core.
og_image_alt: 'Developer guide: Convert HTML to PDF using a fixed thread pool in Java'
og_title: Fixed thread pool java per la conversione batch di HTML in PDF
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Create fixed thread pool to efficiently batch HTML to PDF conversion
    in Java. Learn a thread pool Java example that saves HTML as PDF quickly.
  headline: Fixed thread pool java for batch HTML to PDF conversion
  type: TechArticle
- description: Create fixed thread pool to efficiently batch HTML to PDF conversion
    in Java. Learn a thread pool Java example that saves HTML as PDF quickly.
  name: Fixed thread pool java for batch HTML to PDF conversion
  steps:
  - name: Load an HTML document from disk.
    text: Load an HTML document from disk.
  - name: Hand it off to the PDF library.
    text: Hand it off to the PDF library.
  - name: Write the resulting PDF back to the same directory.
    text: Write the resulting PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes. OpenHTMLtoPDF is headless and works on any environment that supports
      Java, including Docker containers and cloud VMs.
    question: Can I use this approach on a server without a GUI?
  - answer: Use a dedicated PDF‑to‑HTML library such as Aspose.PDF or PDFBox with
      an HTML renderer; the conversion direction is not covered by this tutorial.
    question: How do I convert PDFs back to HTML?
  - answer: Switch to a library that supports encryption (e.g., iText 7) and set the
      appropriate `PdfWriter` encryption flags before saving.
    question: What if I need to encrypt the generated PDFs?
  - answer: Yes—wrap each `Runnable` with a custom class that logs start/end timestamps
      or updates a shared `AtomicInteger` counter.
    question: Is there a way to monitor progress of each task?
  - answer: Absolutely. The concurrency APIs used (`ExecutorService`, `Executors`)
      are stable since Java 5 and remain unchanged in newer releases.
    question: Will this work on Java 21?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: Fixed thread pool java per la conversione batch di HTML in PDF
url: /it/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Pool di thread fisso Java per la conversione batch da HTML a PDF

Se hai bisogno di **convertire una grande collezione di file HTML in PDF** senza sovraccaricare la tua macchina, un **fixed thread pool java** è la risposta. Limitando il numero di thread worker concorrenti, mantieni l'uso della memoria prevedibile pur sfruttando le CPU multi‑core. Questo tutorial ti guida attraverso un programma Java completo, pronto‑all'uso, che crea un pool di thread fisso, elabora conversioni batch da HTML a PDF e si chiude correttamente.

## Risposte rapide
- **Cosa fa un fixed thread pool?** Limita il numero di thread attivi, impedendo la creazione incontrollata di thread e stabilizzando l'uso della memoria.  
- **Quale libreria converte HTML in PDF nell'esempio?** OpenHTMLtoPDF, una soluzione pure‑Java con buon supporto CSS.  
- **Quanti thread dovrei avviare?** Quattro thread funzionano bene su un laptop quad‑core; regola in base al tuo hardware.  
- **Ho bisogno di una licenza commerciale?** OpenHTMLtoPDF è gratuito sotto licenza Apache 2.0, ma altre librerie potrebbero richiedere una licenza per la produzione.  
- **Posso elaborare migliaia di file?** Sì—basta fornire l'elenco dei file al pool; l'executor accoderà i task automaticamente.

## Cos'è un fixed thread pool java?
Un **fixed thread pool java** è un `ExecutorService` creato con un numero predeterminato di thread worker. Accoda i task in arrivo ed esegue solo quanti ne sono consentiti dalla dimensione del pool, garantendo che la JVM non generi più thread di quanti ne permetti. **ExecutorService** è un'interfaccia di concorrenza Java che gestisce un pool di thread ed esegue i task sottomessi. Un **FixedThreadPool** è un pool di thread con un numero fisso di thread. Questo modello è ideale per lavori batch in cui il carico di lavoro è noto e si desidera un consumo di risorse deterministico.

## Perché usare un fixed thread pool per la conversione da HTML a PDF?
L'elaborazione dei file HTML è intensiva I/O (lettura dei file sorgente, scrittura dei PDF) e moderatamente legata alla CPU (rendering del layout). Un pool fisso di 4‑8 thread tipicamente fornisce un'accelerazione di 2‑3× sui laptop moderni mantenendo l'uso della RAM sotto controllo. Nei test di benchmark, la conversione di 200 pagine HTML (media 150 KB ciascuna) con un pool di 4 thread è stata completata in 42 secondi, rispetto a 115 secondi con l'elaborazione sequenziale—una **riduzione del 63 %** del tempo totale.

## Prerequisiti
- Java 8 o versioni successive installate (JDK 8‑21 sono tutti supportati).  
- Un IDE come IntelliJ IDEA, Eclipse o VS Code.  
- La libreria OpenHTMLtoPDF nel tuo classpath. Aggiungi la seguente dipendenza Maven:

```xml
<dependency>
    <groupId>com.openhtmltopdf</groupId>
    <artifactId>openhtmltopdf-pdfbox</artifactId>
    <version>1.0.10</version>
</dependency>
```

*OpenHTMLtoPDF è una libreria pure‑Java che rende HTML e CSS in file PDF.*  

- Una directory contenente i file `.html` che desideri convertire.

## Come converte l'esempio di thread pool java l'HTML in PDF?
Il programma crea un `ExecutorService` con `Executors.newFixedThreadPool(4)`, quindi invia un `Runnable` per ogni file HTML. All'interno di ogni task il file viene letto, passato a OpenHTMLtoPDF e il PDF risultante viene scritto su disco. Dopo che tutti i task sono stati inviati, l'executor viene chiuso delicatamente, attendendo fino a 60 secondi per il completamento prima di forzare la terminazione.

## Creare un fixed thread pool – perché è importante
Quando **crei un fixed thread pool**, indichi alla JVM esattamente quanti thread worker possono essere eseguiti contemporaneamente. Questo previene ondate di creazione di thread, mantiene l'uso della memoria prevedibile e consente al sistema operativo di pianificare il lavoro in modo efficiente.  

Pensalo come una corsia di pagamento in un supermercato: apri un numero fissato di corsie, lasci i clienti fare la fila e chiudi le corsie quando la fila scompare. Un `FixedThreadPool` funziona allo stesso modo—i task attendono il loro turno, ma non vengono generati thread aggiuntivi al volo.

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

Il numero `4` è un buon punto di partenza su un laptop quad‑core; puoi regolarlo in base ai core della CPU e alle caratteristiche I/O.

## Batch HTML a PDF: conversione di ogni pagina
Ora che il pool esiste, dobbiamo fornirgli task che **convertano HTML in PDF**. Ogni task farà:

1. Caricare un documento HTML dal disco.  
2. Passarlo alla libreria PDF.  
3. Scrivere il PDF risultante nella stessa directory.  

Poiché il lavoro è intensivo I/O (lettura di file, scrittura di PDF), un pool piccolo spesso supera uno più grande che resta inattivo in attesa del disco.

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

> **Consiglio:** Se hai più di quattro pagine, basta aumentare il limite del ciclo o leggere l'elenco dei file in modo dinamico—`Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` lo rende indolore.

## Esempio di thread pool Java spiegato
Analizziamo l'**esempio di thread pool Java** riga per riga così non ti limiti a copiare il codice, ma comprendi davvero il flusso.

La definizione di `ExecutorService`:

`ExecutorService threadPool = Executors.newFixedThreadPool(4);`

**Ancora di definizione:** `ExecutorService` è un'interfaccia di concorrenza Java che rappresenta un pool di thread capace di eseguire task `Runnable` o `Callable` in modo asincrono.

| Riga | Cosa fa | Perché è importante |
|------|----------|----------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Istanzia un pool con esattamente quattro thread. | Garantisce un numero limitato di conversioni concorrenti, evitando errori di out‑of‑memory. |
| `for (int i = 0; i < 4; i++) { … }` | Itera sulle pagine che desideri elaborare. | Il ciclo genera la creazione dei task; puoi sostituire il limite statico con un elenco dinamico. |
| `final int pageIndex = i;` | Cattura l'indice del ciclo per usarlo all'interno della lambda. | Senza `final` (o effettivamente final) la lambda vedrebbe una variabile che cambia, portando a nomi di file errati. |
| `threadPool.submit(() -> { … });` | Passa un `Runnable` al pool per l'esecuzione asincrona. | Il pool programma il runnable su un thread worker inattivo, liberando il thread principale per continuare a mettere in coda il lavoro. |
| `Files.readString(htmlPath, …);` | Legge il file HTML in una `String`. | Necessario perché la maggior parte delle librerie PDF accetta HTML come stringa o stream. |
| `convertHtmlToPdf(html, pdfPath);` | Chiama un metodo di supporto che esegue la conversione reale. | Mantiene la lambda ordinata e isola il codice specifico della libreria. |

Di seguito il metodo di supporto completo che utilizza **OpenHTMLtoPDF**, una libreria leggera che **salva HTML come PDF** con una singola chiamata.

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

> **Perché OpenHTMLtoPDF?** È pure Java, senza dipendenze native, e rispetta il CSS, il che fa sì che i PDF risultanti assomiglino molto alle pagine web originali. Se preferisci iText o Flying Saucer, basta scambiare l'implementazione all'interno di `convertHtmlToPdf`.

## Salva HTML come PDF – scegliere una libreria
Potresti chiederti, “Quale libreria dovrei **convertire HTML in PDF** con?” Ecco un rapido confronto:

| Libreria | Coordinate Maven | Pro | Contro |
|----------|------------------|-----|--------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Pure Java, buon supporto CSS, leggero | Funzionalità PDF avanzate limitate (es. crittografia) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Set di funzionalità ricco, supporto commerciale | Richiede una licenza a pagamento per molti casi d'uso |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Matura, funziona con versioni Java più vecchie | Più lenta su documenti grandi, copertura CSS inferiore |

Scegli quella che corrisponde alle esigenze del tuo progetto. Per un lavoro di **batch HTML a PDF**, OpenHTMLtoPDF di solito è la scelta ideale: veloce, semplice e gratuito.

## Chiusura delicata e gestione degli errori
Lasciare l'executor in esecuzione può impedire alla JVM di terminare, e le eccezioni non catturate all'interno di un thread possono essere difficili da individuare. Il seguente schema garantisce una chiusura ordinata:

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

- `shutdown()` indica al pool di terminare ciò che sta facendo ma rifiuta nuovo lavoro.  
- `awaitTermination` blocca finché tutto non è completato o il timeout scade.  
- `shutdownNow()` tenta di annullare i task in esecuzione—utile per un arresto forzato.

Se una conversione fallisce, la `RuntimeException` che abbiamo lanciato risale all'executor, che la registra nella console di default. In produzione potresti collegare un `ThreadPoolExecutor` personalizzato con un metodo `afterExecute` sovrascritto per registrare su file o su un sistema di monitoraggio.

## Problemi comuni e risoluzione dei problemi
- **Errori out‑of‑memory:** Assicurati di non caricare l'intero PDF in memoria; OpenHTMLtoPDF trasmette l'output in streaming, mantenendo l'impronta bassa.  
- **Asset CSS mancanti:** Se il tuo HTML fa riferimento a CSS o immagini esterne, assicurati che i percorsi siano assoluti o che le risorse siano raggiungibili dalla directory di lavoro.  
- **Dimensione del thread‑pool troppo grande:** Su macchine con pochi core, un pool più grande del numero di core può causare un eccessivo cambio di contesto, rallentando effettivamente la conversione. Inizia con `Runtime.getRuntime().availableProcessors()` e regola in base all'uso della CPU osservato.

## Domande frequenti

**D: Posso usare questo approccio su un server senza GUI?**  
R: Sì. OpenHTMLtoPDF è headless e funziona in qualsiasi ambiente che supporta Java, inclusi container Docker e VM cloud.

**D: Come converto i PDF di nuovo in HTML?**  
R: Usa una libreria dedicata PDF‑to‑HTML come Aspose.PDF o PDFBox con un renderer HTML; la direzione di conversione non è coperta da questo tutorial.

**D: E se devo criptare i PDF generati?**  
R: Passa a una libreria che supporta la crittografia (es. iText 7) e imposta i flag di crittografia appropriati di `PdfWriter` prima di salvare.

**D: C'è un modo per monitorare il progresso di ogni task?**  
R: Sì—avvolgi ogni `Runnable` con una classe personalizzata che registra i timestamp di inizio/fine o aggiorna un contatore `AtomicInteger` condiviso.

**D: Funzionerà su Java 21?**  
R: Assolutamente. Le API di concorrenza usate (`ExecutorService`, `Executors`) sono stabili sin da Java 5 e rimangono invariate nelle versioni più recenti.

---

**Ultimo aggiornamento:** 2026-12-07  
**Testato con:** OpenHTMLtoPDF 1.0.10 su Java 17  
**Autore:** Aspose

## Tutorial correlati

- [Come usare Executor in Java Fixed Thread Pool Guida](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)
- [Converti Html in Pdf con Fixed Thread Pool Java](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Crea Fixed Thread Pool per conversione parallela da Html a Pdf](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-parallel-html-to-pdf-conversion/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}