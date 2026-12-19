---
category: general
date: 2026-12-19
description: Learn how to load an HTML file and run JavaScript in Java, executing
  code after the page is ready with a simple delay.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: en
lastmod: 2026-12-19
og_description: Load HTML file and run JavaScript in Java with this guide. Execute
  code after the page loads using HtmlUnit and setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Load HTML file and run JavaScript in Java – step‑by‑step guide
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
title: How to load an HTML file and run JavaScript in Java
url: /java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# How to load an HTML file and run JavaScript in Java

If you need to **load HTML file** and run a script after the page finishes loading, this guide shows you exactly how to do it in Java. You’ll see a complete, runnable example that loads a local HTML document, schedules a JavaScript snippet, and prints a confirmation once the script executes.

Running code after a page loads is a common requirement when you embed a headless browser or need to scrape dynamic content. In the steps below we also cover how to **run code after page** rendering, how to **execute when document ready**, and how to **run JavaScript in Java** with a configurable **delay script execution Java** technique.

## What you’ll achieve

- Load a local HTML file using the HtmlUnit library.
- Use `setTimeout` to **delay script execution Java** until the DOM is ready.
- Print a message from the JavaScript block to the Java console.
- Understand alternative approaches and common pitfalls.

## Prerequisites

- JDK 17 or newer installed.
- Basic knowledge of Java and Maven (or Gradle) for dependency management.
- A simple HTML file named `dynamic.html` placed in a folder you can reference (e.g., `src/main/resources`).

---

## Step 1: Add HtmlUnit to your project

HtmlUnit provides a headless browser that fully supports JavaScript. Add the following Maven dependency (or the equivalent Gradle entry) to your project:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Pro tip:** Use the latest stable version of HtmlUnit to benefit from security patches and improved JavaScript support.

## Step 2: Load the HTML file

Create a Java class with a `main` method. The first step is to **load HTML file** into an `HtmlPage` object. HtmlUnit treats the file as a regular web page, so all scripts inside it are available for execution.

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

The `WebClient` acts like a browser, and `getPage` **loads the HTML file** while automatically parsing the DOM.

## Step 3: Schedule a script to run after the page is ready

To **run code after page** load, we use the browser’s `window.setTimeout` function. This mimics the classic “execute when document ready” pattern used in web development.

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

**Why use `setTimeout`?**  
`setTimeout` with a delay of `0` pushes the callback to the end of the JavaScript event queue, ensuring the DOM is fully constructed. This is the most reliable way to **execute when document ready** in a headless environment.

## Step 4: Capture the result in Java

HtmlUnit forwards `alert` calls to a Java `AlertHandler`. By installing a custom handler, you can capture the message printed from the JavaScript block.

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

When you run the program, you should see:

```
Alert from JavaScript: JavaScript has finished.
```

The console message confirms that the **run JavaScript in Java** step succeeded, and the script was executed **after the page** finished loading.

## Alternative: Using JavaFX WebView for UI‑based scripts

If you need a graphical browser instead of a headless one, JavaFX’s `WebView` also supports `setOnSucceeded` callbacks that let you **run code after page** rendering. The principle is the same—listen for the `Worker.State.SUCCEEDED` event and then inject JavaScript with `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

This approach is useful when you need visual verification or user interaction.

## Edge cases and common pitfalls

| Situation | What to watch for | Recommended fix |
|-----------|-------------------|-----------------|
| **JavaScript disabled** | HtmlUnit defaults to JavaScript enabled, but a custom `WebClient` may turn it off. | Ensure `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Large script delays** | Using a large timeout (e.g., `setTimeout(..., 5000)`) can make tests flaky. | Keep the delay minimal; rely on `waitForBackgroundJavaScript` to synchronize. |
| **File not found** | Relative paths may differ between IDE and command line. | Use `File.toURI().toURL()` as shown to generate an absolute `file:` URL. |
| **Alert suppression** | HtmlUnit may swallow alerts if no handler is set. | Register an `AlertHandler` before loading the page. |

## Full, runnable example

Below is the complete Java class you can copy into a Maven project. It includes all imports, the HtmlUnit dependency note, and the steps described above.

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


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Execute JavaScript in Java – Run JS from HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Run JavaScript in Java and Update HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Render HTML in Java – Complete Guide to Waiting for Page Load & Query Selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}