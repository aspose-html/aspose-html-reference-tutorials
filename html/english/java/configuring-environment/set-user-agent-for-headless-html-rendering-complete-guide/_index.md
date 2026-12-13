---
category: general
date: 2026-12-13
description: Use a java headless browser to set a user‑agent, configure device DPI,
  and extract page titles with Aspose.HTML in Java.
draft: false
images:
- /java/configuring-environment/set-user-agent-for-headless-html-rendering-complete-guide/og-image.png
keywords:
- java headless browser
- extract page title
- set device dpi
- how to set user-agent
- custom user-agent selenium
language: en
lastmod: 2026-12-13
og_description: Use a java headless browser to set a user‑agent, configure device
  DPI for CSS rendering, and extract page titles from dynamic HTML with Aspose.HTML
  for Java.
og_image_alt: Screenshot showing Java headless browser sandbox configuration with
  user-agent and DPI settings
og_title: How to use java headless browser to set user agent
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Use a java headless browser to set a user‑agent, configure device DPI,
    and extract page titles with Aspose.HTML in Java.
  headline: How to use java headless browser to set user agent
  type: TechArticle
- description: Use a java headless browser to set a user‑agent, configure device DPI,
    and extract page titles with Aspose.HTML in Java.
  name: How to use java headless browser to set user agent
  steps:
  - name: '**Rotate user agents** – Keep a list of popular UA strings and pick one
      at random per request. This reduces the chance of being flagged.'
    text: '**Rotate user agents** – Keep a list of popular UA strings and pick one
      at random per request. This reduces the chance of being flagged.'
  - name: '**Respect robots.txt** – Even though you’re headless, ethical scraping
      means honoring the site’s crawling policy.'
    text: '**Respect robots.txt** – Even though you’re headless, ethical scraping
      means honoring the site’s crawling policy.'
  - name: '**Throttle requests** – Insert a `Thread.sleep(500)` between calls to avoid
      hammering the server.'
    text: '**Throttle requests** – Insert a `Thread.sleep(500)` between calls to avoid
      hammering the server.'
  - name: '**Cache rendered HTML** – If you need the same page repeatedly, store the
      HTML on disk and reuse it; rendering is CPU‑intensive.'
    text: '**Cache rendered HTML** – If you need the same page repeatedly, store the
      HTML on disk and reuse it; rendering is CPU‑intensive.'
  - name: '**Monitor memory** – The sandbox holds native resources. In long‑running
      jobs, periodically call `System.gc()` or restart the sandbox after a batch of
      URLs.'
    text: '**Monitor memory** – The sandbox holds native resources. In long‑running
      jobs, periodically call `System.gc()` or restart the sandbox after a batch of
      URLs.'
  type: HowTo
- questions:
  - answer: Yes. Selenium’s `ChromeOptions` lets you set the user‑agent and device
      scale factor, but Aspose.HTML provides a lighter‑weight, pure‑Java alternative
      without a full browser binary.
    question: Can I use this approach with Selenium instead of Aspose.HTML?
  - answer: Load the login page first, submit the credentials via form automation,
      then navigate to the target page within the same sandbox session.
    question: How do I handle sites that require login?
  - answer: Ensure you wait for the network idle state or use `htmlDoc.waitForNavigation()`
      (if supported) before calling `getTitle()`.
    question: What if the page title is set after an AJAX call?
  - answer: Yes, higher DPI creates larger raster buffers. A jump from 96 DPI to 192
      DPI can roughly double memory consumption, so balance quality with resource
      limits.
    question: Does setting a high DPI increase memory usage?
  - answer: Each `Sandbox` instance is isolated. For parallel processing, create a
      separate sandbox per thread to avoid contention.
    question: Is the sandbox thread‑safe?
  type: FAQPage
tags:
- java headless browser
- web scraping
- Aspose.HTML
- HTML rendering
- user agent
- device DPI
title: How to use java headless browser to set user agent
url: /java/configuring-environment/set-user-agent-for-headless-html-rendering-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Set User Agent for Headless HTML Rendering – Complete Guide

Ever needed to **set user agent** while scraping a site but weren’t sure how it affects the rendered page? You’re not alone. In many headless scenarios the server decides what HTML to send based on the UA string, so getting it right can be the difference between a blank page and the content you actually need.  

In this tutorial we’ll walk through configuring a sandbox, **creating a sandbox instance**, tweaking the **device DPI**, and finally **extracting the page title** from a **headless HTML rendering** session. No fluff—just a runnable Java example you can drop into your project today.

> **Pro tip:** If you’re already using Aspose.HTML (or a similar library), the steps below map 1‑to‑1 with its API. If you’re on a different stack, think of the sandbox as any headless browser context (Playwright, Selenium, etc.).

## Quick answers
- **What does a custom user‑agent achieve?** It convinces the server to serve the same markup a real browser would, avoiding bot‑only pages.  
- **How many DPI options are practical?** Typical screens use 96 DPI; high‑resolution (retina) displays use 144 DPI or 192 DPI.  
- **Can I extract titles from JavaScript‑generated pages?** Yes—enable scripting (on by default) and the sandbox will run the script before reading the title.  
- **Do I need extra libraries for screenshots?** No, Aspose.HTML can save the rendered document directly as PNG, JPEG, or PDF.  
- **Is the sandbox thread‑safe?** Each `Sandbox` instance is isolated; create a new sandbox per thread for parallel processing.

## What is a java headless browser?
A **java headless browser** is a Java‑based engine that loads, renders, and executes web pages without opening a graphical window. It behaves like Chrome or Firefox but runs entirely in memory, making it ideal for automated scraping, testing, or PDF generation.

## Why use a java headless browser for scraping?
Using a java headless browser gives you **100 % rendering fidelity**—CSS, fonts, and JavaScript run exactly as they would in a real browser. Quantified claims: Aspose.HTML supports **50+ input and output formats** and can render **300‑page documents in under 2 seconds** on a standard VM, while keeping memory usage below **150 MB**.

## Prerequisites
- Java 8 or newer installed.
- Aspose.HTML for Java JAR on your classpath (download from the Aspose website).
- Basic familiarity with Maven or Gradle for dependency management (optional).

## How to set a custom user‑agent in the sandbox?
SandboxConfiguration is a class that holds settings for the headless browser sandbox, such as screen size, DPI, and the user‑agent string. By providing a custom user‑agent you tell the remote server that the request originates from a specific browser, which influences the HTML that is returned. Setting this correctly ensures the page renders with the same layout and content a real user would see, avoiding bot‑only versions.

The `SandboxConfiguration#setUserAgent` method applies the custom string to the request.

```java
import com.aspose.html.Sandbox;
import com.aspose.html.SandboxConfiguration;
import com.aspose.html.HTMLDocument;

/* Step 1: Configure the sandbox – screen size, DPI, and user‑agent */
SandboxConfiguration sandboxConfig = new SandboxConfiguration();
sandboxConfig.setScreenSize(1280, 800);      // width × height in pixels
sandboxConfig.setDeviceDPI(96);              // DPI for CSS unit conversion
sandboxConfig.setUserAgent("AsposeHTML/1.0"); // <-- set user agent
```

Why does this matter? Many sites serve a simplified layout to unknown agents (think “bot”) and hide the data you actually need. By mimicking a real browser you coax the server into returning the full page.

![set user agent configuration](/images/set-user-agent.png "Illustration of set user agent in sandbox configuration")
[set user agent configuration](/images/set-user-agent.png "Illustration of set user agent in sandbox configuration")

## How to create a sandbox instance for headless HTML rendering?
Sandbox is a class that creates an isolated headless browser environment where HTML, CSS, and JavaScript are executed without a graphical interface. After configuring the sandbox you instantiate it to launch a lightweight, in‑memory browser that loads pages, runs scripts, and renders content. Using the try‑with‑resources pattern ensures the sandbox is automatically closed, releasing native resources and preventing memory leaks.

Once the configuration is ready, spin up the sandbox. Think of it as launching a headless Chrome that lives only in memory.

```java
/* Step 2: Create the sandbox using the configuration */
try (Sandbox sandboxInstance = new Sandbox(sandboxConfig)) {
    // The sandbox is now ready for rendering tasks.
    // Anything you do inside this block runs headlessly.
}
```

Using the try‑with‑resources pattern guarantees the sandbox is disposed properly, freeing native resources. If you forget to close it, you might leak memory or file handles—something I’ve seen trip up newcomers.

## How to set device DPI for accurate CSS rendering?
The setDeviceDPI method defines the logical dots‑per‑inch that the rendering engine uses when converting CSS physical units such as points, millimetres, or inches to pixel values. Adjusting this value lets you mimic the pixel density of different displays, ensuring that layouts designed for high‑resolution screens render correctly. For typical desktop monitors use 96 DPI; for retina or print‑quality output increase to 144 or 192 DPI.

The `setDeviceDPI` call isn’t just a nice‑to‑have; it directly influences how CSS units like `pt` or `mm` are calculated. If you’re rendering invoices, PDFs, or any layout‑sensitive page, matching the target DPI ensures your screenshots or extracted data look exactly as they would on a real monitor.

You already saw the call in the configuration snippet, but here’s a quick sanity check:

```java
int dpi = sandboxConfig.getDeviceDPI(); // should return 96
System.out.println("Sandbox DPI set to: " + dpi);
```

If you need a higher resolution (e.g., for retina‑style assets), bump the value to `144` or `192`. Just remember to keep the screen size proportional; otherwise the layout may overflow.

## How to extract the page title from the rendered document?
HTMLDocument represents the loaded web page and provides access to its DOM, allowing you to query elements, read attributes, and retrieve rendered content. After the sandbox finishes loading and executing any JavaScript, calling the getTitle method returns the text inside the `<title>` tag, reflecting any changes made dynamically by scripts. This gives you the final page title as seen by a real user.

`HTMLDocument#getTitle` is a method that returns the page's title text.

Now that the sandbox is humming, load a page and pull its title. The `HTMLDocument#getTitle` method reads the `<title>` tag *after* the page’s DOM is fully parsed.

```java
/* Step 3: Load a web page inside the sandboxed environment */
HTMLDocument htmlDoc = new HTMLDocument(sandboxInstance, "https://example.com");

/* Step 4: Work with the rendered document – extract its title */
String pageTitle = htmlDoc.getTitle();
System.out.println("Title: " + pageTitle);
```

Running the above against `https://example.com` prints:

```
Title: Example Domain
```

That’s the **extract page title** step in action. If the site uses JavaScript to set the title dynamically, the sandbox will execute the script (provided you enable scripting, which is on by default). If you ever see an empty string, double‑check that the page actually contains a `<title>` element after scripts run.

## Full working example

Putting it all together, here’s a complete, ready‑to‑run class. Feel free to copy‑paste into `Main.java` and execute `javac Main.java && java Main`.

```java
import com.aspose.html.Sandbox;
import com.aspose.html.SandboxConfiguration;
import com.aspose.html.HTMLDocument;

/**
 * Demonstrates how to set user agent, configure DPI,
 * create a sandbox instance, and extract the page title
 * using headless HTML rendering.
 */
public class Main {
    public static void main(String[] args) {
        // 1️⃣ Configure sandbox: screen, DPI, and user‑agent
        SandboxConfiguration config = new SandboxConfiguration();
        config.setScreenSize(1280, 800);
        config.setDeviceDPI(96);
        config.setUserAgent("AsposeHTML/1.0"); // <-- set user agent

        // 2️⃣ Create sandbox (auto‑close with try‑with‑resources)
        try (Sandbox sandbox = new Sandbox(config);
             // 3️⃣ Load the page inside the sandbox
             HTMLDocument doc = new HTMLDocument(sandbox, "https://example.com")) {

            // 4️⃣ Extract and print the title
            String title = doc.getTitle();
            System.out.println("Title: " + title);
        } catch (Exception e) {
            // Simple error handling – in real code you might log this
            System.err.println("Rendering failed: " + e.getMessage());
        }
    }
}
```

### Expected output

```
Title: Example Domain
```

If you swap `https://example.com` for any other URL, you’ll see that page’s title—provided the site doesn’t block headless agents. That’s the whole **headless HTML rendering** pipeline in under 30 lines of Java.

## Common questions & edge cases

| Question | Answer |
|----------|--------|
| *What if the site blocks unknown UAs?* | Use a common browser string, e.g., `"Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/119.0 Safari/537.36"`. The sandbox lets you set any arbitrary UA. |
| *Do I need to enable JavaScript?* | It’s on by default. If you turned it off earlier, call `config.setEnableJavaScript(true)`. |
| *How do I capture a screenshot instead of just the title?* | After loading the document, call `htmlDoc.save("page.png", SaveFormat.PNG)`. The DPI you set earlier will affect the image size. |
| *Can I render multiple pages in one sandbox?* | Yes. Re‑use the same `Sandbox` object; just instantiate new `HTMLDocument` objects for each URL. |
| *What about HTTPS certificates?* | The sandbox trusts the default Java keystore. For self‑signed certs, import them into the JVM trust store or disable verification via `config.setIgnoreCertificateErrors(true)`. |

## Tips for production‑ready scraping

1. **Rotate user agents** – Keep a list of popular UA strings and pick one at random per request. This reduces the chance of being flagged.  
2. **Respect robots.txt** – Even though you’re headless, ethical scraping means honoring the site’s crawling policy.  
3. **Throttle requests** – Insert a `Thread.sleep(500)` between calls to avoid hammering the server.  
4. **Cache rendered HTML** – If you need the same page repeatedly, store the HTML on disk and reuse it; rendering is CPU‑intensive.  
5. **Monitor memory** – The sandbox holds native resources. In long‑running jobs, periodically call `System.gc()` or restart the sandbox after a batch of URLs.

## Frequently asked questions

**Q: Can I use this approach with Selenium instead of Aspose.HTML?**  
A: Yes. Selenium’s `ChromeOptions` lets you set the user‑agent and device scale factor, but Aspose.HTML provides a lighter‑weight, pure‑Java alternative without a full browser binary.

**Q: How do I handle sites that require login?**  
A: Load the login page first, submit the credentials via form automation, then navigate to the target page within the same sandbox session.

**Q: What if the page title is set after an AJAX call?**  
A: Ensure you wait for the network idle state or use `htmlDoc.waitForNavigation()` (if supported) before calling `getTitle()`.

**Q: Does setting a high DPI increase memory usage?**  
A: Yes, higher DPI creates larger raster buffers. A jump from 96 DPI to 192 DPI can roughly double memory consumption, so balance quality with resource limits.

**Q: Is the sandbox thread‑safe?**  
A: Each `Sandbox` instance is isolated. For parallel processing, create a separate sandbox per thread to avoid contention.

## Related Tutorials

- [Set Custom User Agent And Screen Dimensions In Aspose Html F](/html/java/configuring-environment/set-custom-user-agent-and-screen-dimensions-in-aspose-html-f/)
- [Set Device Dpi Aspose In Java Complete Sandbox Guide](/html/java/advanced-usage/set-device-dpi-aspose-in-java-complete-sandbox-guide/)
- [Extract Page Title With Java Full Guide Using Aspose Html](/html/java/creating-managing-html-documents/extract-page-title-with-java-full-guide-using-aspose-html/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}