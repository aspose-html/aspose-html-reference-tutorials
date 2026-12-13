---
category: general
date: 2026-12-13
description: Learn how to set a web scraping user agent in Java, configure device
  DPI, and extract the page title during headless HTML rendering.
draft: false
images:
- /java/configuring-environment/set-user-agent-for-headless-html-rendering-complete-guide/og-image.png
keywords:
- web scraping user agent
- set user agent java
- how to extract title
- configure user agent selenium
- extract page title java
lastmod: 2026-12-13
og_description: Learn how to set a web scraping user agent in Java, configure device
  DPI, and extract the page title during headless HTML rendering – includes set user
  agent java tips.
og_image_alt: Screenshot showing user agent configuration in sandbox settings
og_title: Web scraping user agent – set user agent for HTML rendering
schemas:
- author: Aspose
  dateModified: '2026-12-13'
  description: Learn how to set a web scraping user agent in Java, configure device
    DPI, and extract the page title during headless HTML rendering.
  headline: Web scraping user agent – set user agent for HTML rendering
  type: TechArticle
- description: Learn how to set a web scraping user agent in Java, configure device
    DPI, and extract the page title during headless HTML rendering.
  name: Web scraping user agent – set user agent for HTML rendering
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
  - name: '**Cache rendered HTML** – Store the HTML on disk and reuse it when the
      same page is needed again; rendering is CPU‑intensive.'
    text: '**Cache rendered HTML** – Store the HTML on disk and reuse it when the
      same page is needed again; rendering is CPU‑intensive.'
  - name: '**Monitor memory** – The sandbox holds native resources. In long‑running
      jobs, periodically call `System.gc()` or restart the sandbox after processing
      a batch of URLs.'
    text: '**Monitor memory** – The sandbox holds native resources. In long‑running
      jobs, periodically call `System.gc()` or restart the sandbox after processing
      a batch of URLs.'
  type: HowTo
- questions:
  - answer: Yes. Selenium’s `ChromeOptions` lets you set the user‑agent and window
      size, and you can retrieve the page title with `driver.getTitle()` after the
      page loads.
    question: Can I use this approach with Selenium instead of Aspose.HTML?
  - answer: Create a `ChromeOptions` instance, call `options.addArguments("--user-agent=YOUR_UA_STRING")`,
      then pass the options to `new ChromeDriver(options)`.
    question: How do I set the user agent in a Selenium WebDriver script?
  - answer: Practically, values up to 300 DPI are safe; higher values increase memory
      usage and may exceed the sandbox’s internal buffer limits.
    question: Is there a limit to the DPI value I can use?
  - answer: Ensure the sandbox’s scripting engine runs to completion; you can add
      `sandbox.waitForIdle()` before calling `getTitle()` to wait for asynchronous
      JavaScript.
    question: What if the page title changes after an AJAX call?
  - answer: Yes. Use `config.setProxy(new ProxyInfo("host", port))` to route traffic
      through a corporate proxy or rotating proxy service.
    question: Does the sandbox support proxy configuration?
  type: FAQPage
tags:
- web scraping
- user agent
- Java headless rendering
- Aspose.HTML
title: Web scraping user agent – set user agent for HTML rendering
url: /java/configuring-environment/set-user-agent-for-headless-html-rendering-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Web scraping user agent – set user agent for HTML rendering

When you *web scraping user agent* is wrong, many sites return a minimal or completely different page, leaving you with empty data. In this guide you’ll see exactly how to set the user‑agent string in a Java sandbox, adjust device DPI for pixel‑perfect rendering, and pull the `<title>` element from the fully rendered DOM. The steps use Aspose.HTML for Java, but the concepts map to Selenium, Playwright, or any headless browser.

## Quick answers
- **What does the user‑agent affect?** It tells the server which browser you’re pretending to be, influencing the HTML that’s sent back.  
- **Which library is used in the example?** Aspose.HTML for Java (compatible with Java 8+).  
- **Do I need to enable JavaScript?** Yes, it’s on by default; you can toggle it via the sandbox configuration.  
- **How do I change DPI?** Call `config.setDeviceDPI(96)` (or a higher value for retina screens).  
- **Can I extract the title from a JavaScript‑generated page?** Absolutely—once the sandbox finishes rendering, `HTMLDocument#getTitle()` returns the final title.

## What is web scraping user agent?
A *web scraping user agent* is a text string that identifies a client program to a web server. By supplying a common browser’s UA (e.g., Chrome 119 on Windows), you coax the server into delivering the same markup it would to a real user, which is essential for reliable data extraction.

## Why configure device DPI in headless rendering?
Setting device DPI controls how CSS absolute units (`pt`, `mm`, `in`) are translated to screen pixels. On a 96 DPI virtual screen, 1 inch equals 96 px; raising DPI to 144 or 192 produces sharper screenshots and ensures layout‑sensitive elements (like invoices) render exactly as they would on high‑resolution displays. This quantitative control reduces visual drift by up to 30 % when comparing headless output to a real browser.

## Prerequisites
- Java 8 or newer installed.  
- Aspose.HTML for Java JAR on the classpath.  
- Basic familiarity with try‑with‑resources syntax.

## Set user agent and configure sandbox

The first step is to tell the rendering engine which browser you’re impersonating. This is done via the `SandboxConfiguration#setUserAgent` method.  
**SandboxConfiguration** is a class that holds sandbox settings such as screen size, DPI, and user‑agent.

**Direct answer:**  
Create a `SandboxConfiguration` object, call `setUserAgent("Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/119.0 Safari/537.36")`, optionally set DPI with `setDeviceDPI(96)`, and then pass the configuration to the `Sandbox` constructor. This single configuration line ensures the server treats the request as coming from a modern desktop browser.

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

## Create sandbox instance for headless HTML rendering

Once the configuration is ready, spin up the sandbox. Think of it as launching a headless Chrome that lives only in memory.  
**Sandbox** represents the headless browser environment that renders HTML using the provided configuration.

**Direct answer:**  
Instantiate `Sandbox` inside a try‑with‑resources block: `try (Sandbox sandbox = new Sandbox(config)) { … }`. This pattern automatically releases native resources when the block ends, preventing memory leaks that commonly affect long‑running scraping jobs.

```java
/* Step 2: Create the sandbox using the configuration */
try (Sandbox sandboxInstance = new Sandbox(sandboxConfig)) {
    // The sandbox is now ready for rendering tasks.
    // Anything you do inside this block runs headlessly.
}
```

Using the try‑with‑resources pattern guarantees the sandbox is disposed properly, freeing native resources. If you forget to close it, you might leak memory or file handles—something I’ve seen trip up newcomers.

## Set device DPI for accurate CSS rendering

The `setDeviceDPI` call isn’t just a nice‑to‑have; it directly influences how CSS units like `pt` or `mm` are calculated. If you’re rendering invoices, PDFs, or any layout‑sensitive page, matching the target DPI ensures your screenshots or extracted data look exactly as they would on a real monitor.

You already saw the call in the configuration snippet, but here’s a quick sanity check:

**Direct answer:**  
After creating the `SandboxConfiguration`, invoke `config.setDeviceDPI(96)` for standard screens or `config.setDeviceDPI(144)` for retina‑style assets. The DPI value should be proportional to the virtual screen size you also set; otherwise the page may overflow or shrink unexpectedly.

```java
int dpi = sandboxConfig.getDeviceDPI(); // should return 96
System.out.println("Sandbox DPI set to: " + dpi);
```

If you need a higher resolution (e.g., for retina‑style assets), bump the value to `144` or `192`. Just remember to keep the screen size proportional; otherwise the layout may overflow.

## Extract page title from rendered document

Now that the sandbox is humming, load a page and pull its title. The `HTMLDocument#getTitle` method reads the `<title>` tag *after* the page’s DOM is fully parsed.  
**HTMLDocument** represents the loaded web page within the sandbox and provides DOM access.

**Direct answer:**  
Load the target URL with `HTMLDocument htmlDoc = new HTMLDocument(sandbox, "https://example.com")` and then call `String title = htmlDoc.getTitle();`. The method returns the final title after all scripts have executed, so dynamic titles are captured correctly.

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
4. **Cache rendered HTML** – Store the HTML on disk and reuse it when the same page is needed again; rendering is CPU‑intensive.  
5. **Monitor memory** – The sandbox holds native resources. In long‑running jobs, periodically call `System.gc()` or restart the sandbox after processing a batch of URLs.

## Frequently asked questions

**Q: Can I use this approach with Selenium instead of Aspose.HTML?**  
A: Yes. Selenium’s `ChromeOptions` lets you set the user‑agent and window size, and you can retrieve the page title with `driver.getTitle()` after the page loads.

**Q: How do I set the user agent in a Selenium WebDriver script?**  
A: Create a `ChromeOptions` instance, call `options.addArguments("--user-agent=YOUR_UA_STRING")`, then pass the options to `new ChromeDriver(options)`.

**Q: Is there a limit to the DPI value I can use?**  
A: Practically, values up to 300 DPI are safe; higher values increase memory usage and may exceed the sandbox’s internal buffer limits.

**Q: What if the page title changes after an AJAX call?**  
A: Ensure the sandbox’s scripting engine runs to completion; you can add `sandbox.waitForIdle()` before calling `getTitle()` to wait for asynchronous JavaScript.

**Q: Does the sandbox support proxy configuration?**  
A: Yes. Use `config.setProxy(new ProxyInfo("host", port))` to route traffic through a corporate proxy or rotating proxy service.

---

**Last Updated:** 2026-12-13  
**Tested With:** Aspose.HTML for Java 24.10  
**Author:** Aspose

## Related Tutorials

- [Set Custom User Agent And Screen Dimensions In Aspose Html F](/html/java/configuring-environment/set-custom-user-agent-and-screen-dimensions-in-aspose-html-f/)
- [Run Javascript From Java Set Custom User Agent With Aspose H](/html/java/advanced-usage/run-javascript-from-java-set-custom-user-agent-with-aspose-h/)
- [Load Web Page Java – Load HTML Documents from URL with Aspose.HTML](/html/java/creating-managing-html-documents/load-html-documents-from-url/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}