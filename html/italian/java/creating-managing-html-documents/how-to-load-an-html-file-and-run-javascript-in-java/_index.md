---
category: general
date: 2026-12-19
description: Scopri come caricare un file HTML ed eseguire JavaScript in Java, eseguendo
  il codice dopo che la pagina è pronta con un semplice ritardo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: it
lastmod: 2026-12-19
og_description: Carica il file HTML ed esegui JavaScript in Java con questa guida.
  Esegui il codice dopo il caricamento della pagina usando HtmlUnit e setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Carica file HTML ed esegui JavaScript in Java – guida passo passo
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to load an HTML file and run JavaScript in Java, executing
    code after the page is ready with a simple delay.
  headline: How to load an HTML file and run JavaScript in Java
  type: TechArticle
tags:
- HTML parsing
- Java
- JavaScript integration
title: Come caricare un file HTML ed eseguire JavaScript in Java
url: /it/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come caricare un file HTML ed eseguire JavaScript in Java

Se hai bisogno di **caricare un file HTML** ed eseguire uno script dopo che la pagina ha terminato il caricamento, questa guida ti mostra esattamente come farlo in Java. Vedrai un esempio completo e eseguibile che carica un documento HTML locale, programma un frammento JavaScript e stampa una conferma una volta che lo script è stato eseguito.

Eseguire codice dopo il caricamento di una pagina è una necessità comune quando si incorpora un browser headless o si deve estrarre contenuto dinamico. Nei passaggi seguenti copriamo anche come **eseguire codice dopo il rendering della pagina**, come **eseguire quando il documento è pronto**, e come **eseguire JavaScript in Java** con una tecnica configurabile di **ritardo nell'esecuzione dello script Java**.

## Cosa otterrai

- Caricare un file HTML locale usando la libreria HtmlUnit.
- Usare `setTimeout` per **ritardare l'esecuzione dello script Java** finché il DOM non è pronto.
- Stampare un messaggio dal blocco JavaScript sulla console Java.
- Comprendere approcci alternativi e le insidie comuni.

## Prerequisiti

- JDK 17 o versioni successive installate.
- Conoscenze di base di Java e Maven (o Gradle) per la gestione delle dipendenze.
- Un semplice file HTML chiamato `dynamic.html` posizionato in una cartella a cui puoi fare riferimento (ad es., `src/main/resources`).

---

## Passo 1: Aggiungi HtmlUnit al tuo progetto

HtmlUnit fornisce un browser headless che supporta pienamente JavaScript. Aggiungi la seguente dipendenza Maven (o l'equivalente entry Gradle) al tuo progetto:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Suggerimento:** Usa l'ultima versione stabile di HtmlUnit per beneficiare delle patch di sicurezza e del miglior supporto JavaScript.

## Passo 2: Carica il file HTML

Crea una classe Java con un metodo `main`. Il primo passo è **caricare il file HTML** in un oggetto `HtmlPage`. HtmlUnit tratta il file come una normale pagina web, quindi tutti gli script al suo interno sono disponibili per l'esecuzione.

```java
import com.gargoylesoftware.htmlunit.*;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
import java.io.File;

public class HtmlLoader {
    public static void main(String[] args) {
        // Initialize the WebClient with JavaScript enabled
        try (WebClient webClient = new WebClient(BrowserVersion.CHROME)) {
            webClient.getOptions().setJavaScriptEnabled(true);
            webClient.getOptions().setThrowExceptionOnScriptError(false);

            // Step 2: Load the HTML file from the local file system
            File htmlFile = new File("src/main/resources/dynamic.html");
            String url = htmlFile.toURI().toURL().toString();
            HtmlPage page = webClient.getPage(url);

            // Wait for background JavaScript (e.g., AJAX) to finish
            webClient.waitForBackgroundJavaScriptStartingBefore(1000);
```

Il `WebClient` agisce come un browser, e `getPage` **carica il file HTML** analizzando automaticamente il DOM.

## Passo 3: Pianifica l'esecuzione di uno script dopo che la pagina è pronta

Per **eseguire codice dopo il caricamento della pagina**, utilizziamo la funzione `window.setTimeout` del browser. Questo imita il classico modello “esegui quando il documento è pronto” usato nello sviluppo web.

```java
            // Step 3: Run JavaScript after the document is ready
            String script = """
                // Your JavaScript code goes here
                console.log('Page loaded – script executed.');
                // Communicate back to Java via a custom alert
                alert('JavaScript has finished.');
                """;

            // Schedule the script with a zero‑delay (runs after current call stack)
            page.getEnclosingWindow().setTimeout(script, 0);

            // Allow the scheduled script to run
            webClient.waitForBackgroundJavaScript(1000);
```

**Perché usare `setTimeout`?**  
`setTimeout` con un ritardo di `0` sposta la callback alla fine della coda degli eventi JavaScript, garantendo che il DOM sia completamente costruito. Questo è il modo più affidabile per **eseguire quando il documento è pronto** in un ambiente headless.

## Passo 4: Cattura il risultato in Java

HtmlUnit inoltra le chiamate `alert` a un `AlertHandler` Java. Installando un handler personalizzato, puoi catturare il messaggio stampato dal blocco JavaScript.

```java
            // Step 4: Capture JavaScript alerts in Java
            webClient.setAlertHandler((page1, message) ->
                System.out.println("Alert from JavaScript: " + message)
            );

            // Give the alert a moment to fire
            Thread.sleep(500);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

Quando esegui il programma, dovresti vedere:

```
Alert from JavaScript: JavaScript has finished.
```

Il messaggio nella console conferma che il passo **esegui JavaScript in Java** è riuscito, e lo script è stato eseguito **dopo che la pagina** ha terminato il caricamento.

## Alternativa: Usare JavaFX WebView per script basati su UI

Se ti serve un browser grafico invece di uno headless, il `WebView` di JavaFX supporta anche i callback `setOnSucceeded` che ti permettono di **eseguire codice dopo il rendering della pagina**. Il principio è lo stesso—ascoltare l'evento `Worker.State.SUCCEEDED` e poi iniettare JavaScript con `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

Questo approccio è utile quando hai bisogno di verifica visiva o interazione dell'utente.

## Casi limite e insidie comuni

| Situazione | Cosa controllare | Correzione consigliata |
|-----------|-------------------|-----------------|
| **JavaScript disabilitato** | HtmlUnit è abilitato di default per JavaScript, ma un `WebClient` personalizzato potrebbe disattivarlo. | Assicurati che `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Lunghe attese nello script** | Usare un timeout elevato (es., `setTimeout(..., 5000)`) può rendere i test instabili. | Mantieni il ritardo al minimo; affidati a `waitForBackgroundJavaScript` per la sincronizzazione. |
| **File non trovato** | I percorsi relativi possono differire tra IDE e linea di comando. | Usa `File.toURI().toURL()` come mostrato per generare un URL `file:` assoluto. |
| **Soppressione degli alert** | HtmlUnit può ignorare gli alert se non è impostato alcun handler. | Registra un `AlertHandler` prima di caricare la pagina. |

## Esempio completo e eseguibile

Di seguito trovi la classe Java completa che puoi copiare in un progetto Maven. Include tutti gli import, la nota sulla dipendenza HtmlUnit e i passaggi descritti sopra.

```java
package com.example.htmlloader;

import com.gargoylesoftware.htmlunit.*;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
import java.io.File;

/**
 * Demonstrates how to load an HTML file and run JavaScript in Java.
 * The script is scheduled with setTimeout to ensure it runs after the document is ready.
 */
public class HtmlLoader {
    public static void main(String[] args) {
        // Create a WebClient that simulates Chrome
        try (WebClient webClient = new WebClient(BrowserVersion.CHROME)) {
            // Enable JavaScript and disable CSS for speed
            webClient.getOptions().setJavaScriptEnabled(true);
            webClient.getOptions().setCssEnabled(false);
            webClient.getOptions().setThrowExceptionOnScriptError(false);

            // Register an alert handler to capture JavaScript alerts
            webClient.setAlertHandler((page, message) ->
                System.out.println("Alert from JavaScript: " + message)
            );

            // Load the local HTML file
            File htmlFile = new File("src/main/resources/dynamic.html");
            String url = htmlFile.toURI().toURL().toString();
            HtmlPage page = webClient.getPage(url);

            // Wait for any background JavaScript (e.g., timers) to start
            webClient.waitForBackgroundJavaScriptStartingBefore(1000);

            // JavaScript to be executed


## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare ulteriori funzionalità dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Eseguire JavaScript in Java – Esegui JS da HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Esegui JavaScript in Java e Aggiorna HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Render HTML in Java – Guida completa per attendere il caricamento della pagina e Query Selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}