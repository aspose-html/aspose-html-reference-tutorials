---
category: general
date: 2026-12-19
description: Lär dig hur du laddar en HTML‑fil och kör JavaScript i Java, och kör
  kod efter att sidan är klar med en enkel fördröjning.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: sv
lastmod: 2026-12-19
og_description: Läs in HTML-filen och kör JavaScript i Java med den här guiden. Kör
  kod efter att sidan har laddats med HtmlUnit och setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Läs in HTML-fil och kör JavaScript i Java – steg‑för‑steg‑guide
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
title: Hur man laddar en HTML‑fil och kör JavaScript i Java
url: /sv/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Så laddar du en HTML-fil och kör JavaScript i Java

Om du behöver **ladda HTML-fil** och köra ett skript efter att sidan har laddats färdigt, visar den här guiden exakt hur du gör det i Java. Du får se ett komplett, körbart exempel som laddar ett lokalt HTML-dokument, schemalägger ett JavaScript‑snutt, och skriver ut en bekräftelse när skriptet körs.

Att köra kod efter att en sida har laddats är ett vanligt krav när du bäddar in en huvudlös webbläsare eller behöver skrapa dynamiskt innehåll. I stegen nedan täcker vi också hur du **kör kod efter sid** rendering, hur du **utför när dokumentet är redo**, och hur du **kör JavaScript i Java** med en konfigurerbar **fördröjning av skriptkörning Java**‑teknik.

## Vad du kommer att uppnå

- Ladda en lokal HTML-fil med HtmlUnit‑biblioteket.
- Använd `setTimeout` för att **fördröja skriptkörning Java** tills DOM är klar.
- Skriv ut ett meddelande från JavaScript‑blocket till Java‑konsolen.
- Förstå alternativa tillvägagångssätt och vanliga fallgropar.

## Förutsättningar

- JDK 17 eller nyare installerat.
- Grundläggande kunskap om Java och Maven (eller Gradle) för beroendehantering.
- En enkel HTML-fil med namnet `dynamic.html` placerad i en mapp du kan referera till (t.ex. `src/main/resources`).

---

## Steg 1: Lägg till HtmlUnit i ditt projekt

HtmlUnit tillhandahåller en huvudlös webbläsare som fullt stödjer JavaScript. Lägg till följande Maven‑beroende (eller motsvarande Gradle‑post) i ditt projekt:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Proffstips:** Använd den senaste stabila versionen av HtmlUnit för att dra nytta av säkerhetsuppdateringar och förbättrat JavaScript‑stöd.

## Steg 2: Ladda HTML-filen

Skapa en Java‑klass med en `main`‑metod. Det första steget är att **ladda HTML-fil** i ett `HtmlPage`‑objekt. HtmlUnit behandlar filen som en vanlig webbsida, så alla skript i den är tillgängliga för körning.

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

`WebClient` fungerar som en webbläsare, och `getPage` **laddar HTML-filen** samtidigt som DOM‑trädet parsas automatiskt.

## Steg 3: Schemalägg ett skript att köras när sidan är klar

För att **köra kod efter sid** laddning använder vi webbläsarens `window.setTimeout`‑funktion. Detta efterliknar det klassiska “utför när dokumentet är redo”‑mönstret som används i webbutveckling.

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

**Varför använda `setTimeout`?**  
`setTimeout` med en fördröjning på `0` skjuter tillbaka anropet till slutet av JavaScript‑händelsekön, vilket säkerställer att DOM är helt konstruerad. Detta är det mest pålitliga sättet att **utföra när dokumentet är redo** i en huvudlös miljö.

## Steg 4: Fånga resultatet i Java

HtmlUnit vidarebefordrar `alert`‑anrop till en Java‑`AlertHandler`. Genom att installera en anpassad hanterare kan du fånga meddelandet som skrivs ut från JavaScript‑blocket.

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

När du kör programmet bör du se:

```
Alert from JavaScript: JavaScript has finished.
```

Konsolmeddelandet bekräftar att steget **kör JavaScript i Java** lyckades, och skriptet kördes **efter att sidan** hade laddats färdigt.

## Alternativ: Använda JavaFX WebView för UI‑baserade skript

Om du behöver en grafisk webbläsare istället för en huvudlös, stödjer JavaFX:s `WebView` också `setOnSucceeded`‑återuppringningar som låter dig **köra kod efter sid** rendering. Principen är densamma—lyssna på `Worker.State.SUCCEEDED`‑händelsen och injicera sedan JavaScript med `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

Denna metod är användbar när du behöver visuell verifiering eller användarinteraktion.

## Edge‑fall och vanliga fallgropar

| Situation | Vad du bör se upp för | Rekommenderad åtgärd |
|-----------|-----------------------|----------------------|
| **JavaScript inaktiverat** | HtmlUnit har som standard JavaScript aktiverat, men en anpassad `WebClient` kan stänga av det. | Säkerställ `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Stora skriptfördröjningar** | Att använda en stor timeout (t.ex. `setTimeout(..., 5000)`) kan göra tester ostabila. | Håll fördröjningen minimal; förlita dig på `waitForBackgroundJavaScript` för synkronisering. |
| **Fil ej hittad** | Relativa sökvägar kan skilja sig åt mellan IDE och kommandorad. | Använd `File.toURI().toURL()` som visat för att generera en absolut `file:`‑URL. |
| **Alert‑undertryckning** | HtmlUnit kan svälja alerts om ingen hanterare är inställd. | Registrera en `AlertHandler` innan sidan laddas. |

## Fullt, körbart exempel

Nedan är den kompletta Java‑klassen som du kan kopiera in i ett Maven‑projekt. Den innehåller alla importeringar, noteringen om HtmlUnit‑beroendet och stegen som beskrivits ovan.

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


## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Kör JavaScript i Java – Kör JS från HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Kör JavaScript i Java och uppdatera HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Rendera HTML i Java – Komplett guide för att vänta på sidladdning & query selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}