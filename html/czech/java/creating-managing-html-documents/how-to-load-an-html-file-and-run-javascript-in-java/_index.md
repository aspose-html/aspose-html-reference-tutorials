---
category: general
date: 2026-12-19
description: Naučte se, jak načíst HTML soubor a spustit JavaScript v Javě, a spouštět
  kód po načtení stránky s jednoduchým zpožděním.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: cs
lastmod: 2026-12-19
og_description: Načtěte HTML soubor a spusťte JavaScript v Javě s tímto průvodcem.
  Proveďte kód po načtení stránky pomocí HtmlUnit a setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Načtěte HTML soubor a spusťte JavaScript v Javě – krok za krokem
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
title: Jak načíst HTML soubor a spustit JavaScript v Javě
url: /cs/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak načíst HTML soubor a spustit JavaScript v Javě

Pokud potřebujete **načíst HTML soubor** a spustit skript po načtení stránky, tento návod vám přesně ukáže, jak to provést v Javě. Uvidíte kompletní, spustitelný příklad, který načte lokální HTML dokument, naplánuje úryvek JavaScriptu a vypíše potvrzení, jakmile je skript proveden.

Spouštění kódu po načtení stránky je častý požadavek, když vkládáte headless prohlížeč nebo potřebujete získávat dynamický obsah. V následujících krocích také popisujeme, jak **spustit kód po načtení stránky**, jak **spustit při připravenosti dokumentu** a jak **spustit JavaScript v Javě** pomocí konfigurovatelné techniky **zpožděného spouštění skriptu v Javě**.

## Co dosáhnete

- Načíst lokální HTML soubor pomocí knihovny HtmlUnit.
- Použít `setTimeout` k **zpoždění spuštění skriptu v Javě**, dokud není DOM připraven.
- Vytisknout zprávu z JavaScript bloku do Java konzole.
- Pochopit alternativní přístupy a běžné úskalí.

## Požadavky

- Nainstalovaný JDK 17 nebo novější.
- Základní znalost Javy a Maven (nebo Gradle) pro správu závislostí.
- Jednoduchý HTML soubor pojmenovaný `dynamic.html` umístěný ve složce, na kterou můžete odkazovat (např. `src/main/resources`).

---

## Krok 1: Přidejte HtmlUnit do svého projektu

HtmlUnit poskytuje headless prohlížeč, který plně podporuje JavaScript. Přidejte následující Maven závislost (nebo ekvivalentní Gradle zápis) do svého projektu:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Tip:** Používejte nejnovější stabilní verzi HtmlUnit, abyste získali bezpečnostní opravy a vylepšenou podporu JavaScriptu.

## Krok 2: Načtěte HTML soubor

Vytvořte třídu v Javě s metodou `main`. Prvním krokem je **načíst HTML soubor** do objektu `HtmlPage`. HtmlUnit zachází se souborem jako s běžnou webovou stránkou, takže všechny skripty uvnitř jsou k dispozici pro spuštění.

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

`WebClient` funguje jako prohlížeč a `getPage` **načte HTML soubor** a automaticky parsuje DOM.

## Krok 3: Naplánujte skript, který se spustí po připravenosti stránky

Pro **spuštění kódu po načtení stránky** používáme funkci `window.setTimeout` prohlížeče. To napodobuje klasický vzor „spustit, když je dokument připraven“ používaný ve webovém vývoji.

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

**Proč použít `setTimeout`?**  
`setTimeout` s prodlevou `0` posune zpětné volání na konec fronty událostí JavaScriptu, čímž zajistí, že DOM je plně vytvořen. To je nejspolehlivější způsob, jak **spustit při připravenosti dokumentu** v headless prostředí.

## Krok 4: Zachyťte výsledek v Javě

HtmlUnit přeposílá volání `alert` do Java `AlertHandler`. Instalací vlastního handleru můžete zachytit zprávu vytištěnou z JavaScript bloku.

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

Po spuštění programu byste měli vidět:

```
Alert from JavaScript: JavaScript has finished.
```

Zpráva v konzoli potvrzuje, že krok **spustit JavaScript v Javě** byl úspěšný a skript byl proveden **po načtení stránky**.

## Alternativa: Použití JavaFX WebView pro skripty s UI

Pokud potřebujete grafický prohlížeč místo headless, `WebView` z JavaFX také podporuje zpětná volání `setOnSucceeded`, která vám umožní **spustit kód po vykreslení stránky**. Princip je stejný – poslouchejte událost `Worker.State.SUCCEEDED` a poté injektujte JavaScript pomocí `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

Tento přístup je užitečný, když potřebujete vizuální ověření nebo interakci s uživatelem.

## Okrajové případy a běžná úskalí

| Situace | Na co si dát pozor | Doporučené řešení |
|-----------|-------------------|-----------------|
| **JavaScript zakázán** | HtmlUnit má ve výchozím nastavení povolený JavaScript, ale vlastní `WebClient` jej může vypnout. | Zajistěte `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Velké zpoždění skriptu** | Použití velkého timeoutu (např. `setTimeout(..., 5000)`) může způsobit nestabilní testy. | Udržujte zpoždění na minimu; spoléhejte se na `waitForBackgroundJavaScript` pro synchronizaci. |
| **Soubor nenalezen** | Relativní cesty se mohou lišit mezi IDE a příkazovou řádkou. | Použijte `File.toURI().toURL()` jak je ukázáno pro vytvoření absolutní `file:` URL. |
| **Potlačení alertu** | HtmlUnit může potlačit alerty, pokud není nastaven žádný handler. | Zaregistrujte `AlertHandler` před načtením stránky. |

## Kompletní, spustitelný příklad

Níže je kompletní třída v Javě, kterou můžete zkopírovat do Maven projektu. Obsahuje všechny importy, poznámku o závislosti HtmlUnit a kroky popsané výše.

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


## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto návodu. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Spustit JavaScript v Javě – Spustit JS z HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Spustit JavaScript v Javě a aktualizovat HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Renderovat HTML v Javě – Kompletní průvodce čekáním na načtení stránky a výběrem pomocí query selectoru](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}