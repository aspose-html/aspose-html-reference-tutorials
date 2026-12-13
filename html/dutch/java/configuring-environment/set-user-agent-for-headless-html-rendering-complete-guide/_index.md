---
category: general
date: 2026-12-13
description: Gebruik een java headless browser om een user‑agent in te stellen, device
  DPI te configureren en page titles te extraheren met Aspose.HTML in Java.
draft: false
keywords:
- java headless browser
- extract page title
- set device dpi
- how to set user-agent
- custom user-agent selenium
lastmod: 2026-12-13
og_description: Gebruik een java headless browser om een user‑agent in te stellen,
  device DPI te configureren voor CSS rendering, en page titles uit dynamic HTML te
  extraheren met Aspose.HTML voor Java.
og_image_alt: Screenshot showing Java headless browser sandbox configuration with
  user-agent and DPI settings
og_title: Hoe gebruik je java headless browser om user agent in te stellen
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
title: Hoe gebruik je java headless browser om user agent in te stellen
url: /nl/java/configuring-environment/set-user-agent-for-headless-html-rendering-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Stel gebruikersagent in voor headless HTML-rendering – Complete gids

Heb je ooit **een gebruikersagent moeten instellen** tijdens het scrapen van een site, maar wist je niet hoe dit de gerenderde pagina beïnvloedt? Je bent niet de enige. In veel headless‑scenario's bepaalt de server welke HTML te sturen op basis van de UA‑string, dus het correct instellen kan het verschil maken tussen een lege pagina en de inhoud die je echt nodig hebt.  

In deze tutorial lopen we door het configureren van een sandbox, **een sandbox‑instantie maken**, het aanpassen van de **apparaat‑DPI**, en uiteindelijk **het extraheren van de paginatitel** uit een **headless HTML‑rendering**‑sessie. Geen poespas—alleen een uitvoerbaar Java‑voorbeeld dat je vandaag in je project kunt plaatsen.

> **Pro tip:** Als je al Aspose.HTML (of een vergelijkbare bibliotheek) gebruikt, komen de onderstaande stappen één‑op‑één overeen met de API. Als je een andere stack gebruikt, beschouw de sandbox dan als elke headless‑browser‑context (Playwright, Selenium, etc.).

## Snelle antwoorden
- **Wat bereikt een aangepaste user‑agent?** Het overtuigt de server om dezelfde markup te leveren als een echte browser, waardoor bot‑only pagina's worden vermeden.  
- **Hoeveel DPI‑opties zijn praktisch?** Typische schermen gebruiken 96 DPI; hoge‑resolutie (retina) displays gebruiken 144 DPI of 192 DPI.  
- **Kan ik titels extraheren van door JavaScript gegenereerde pagina's?** Ja—schakel scripting in (standaard aan) en de sandbox voert het script uit voordat de titel wordt gelezen.  
- **Heb ik extra bibliotheken nodig voor screenshots?** Nee, Aspose.HTML kan het gerenderde document direct opslaan als PNG, JPEG of PDF.  
- **Is de sandbox thread‑safe?** Elke `Sandbox`‑instantie is geïsoleerd; maak een nieuwe sandbox per thread voor parallelle verwerking.

## Wat is een java headless browser?
Een **java headless browser** is een op Java gebaseerd engine die webpagina's laadt, rendert en uitvoert zonder een grafisch venster te openen. Het gedraagt zich als Chrome of Firefox, maar draait volledig in het geheugen, waardoor het ideaal is voor geautomatiseerd scrapen, testen of PDF‑generatie.

## Waarom een java headless browser gebruiken voor scrapen?
Het gebruik van een java headless browser geeft je **100 % renderingsgetrouwheid**—CSS, lettertypen en JavaScript draaien precies zoals in een echte browser. Geciteerde cijfers: Aspose.HTML ondersteunt **meer dan 50 invoer‑ en uitvoerformaten** en kan **300‑pagina documenten renderen in minder dan 2 seconden** op een standaard VM, terwijl het geheugenverbruik onder **150 MB** blijft.

## Vereisten
- Java 8 of nieuwer geïnstalleerd.  
- Aspose.HTML for Java JAR op je classpath (download van de Aspose‑website).  
- Basiskennis van Maven of Gradle voor afhankelijkheidsbeheer (optioneel).

## Hoe stel je een aangepaste user‑agent in de sandbox in?
SandboxConfiguration is een klasse die instellingen bevat voor de headless‑browser‑sandbox, zoals schermgrootte, DPI en de user‑agent‑string. Door een aangepaste user‑agent te geven, vertel je de externe server dat het verzoek afkomstig is van een specifieke browser, wat invloed heeft op de geretourneerde HTML. Het correct instellen zorgt ervoor dat de pagina rendert met dezelfde lay-out en inhoud als een echte gebruiker zou zien, waardoor bot‑only versies worden vermeden.

De methode `SandboxConfiguration#setUserAgent` past de aangepaste string toe op het verzoek.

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

Waarom is dit belangrijk? Veel sites leveren een vereenvoudigde lay-out aan onbekende agents (denk aan “bot”) en verbergen de gegevens die je echt nodig hebt. Door een echte browser na te bootsen, lok je de server om de volledige pagina terug te sturen.

![instelling gebruikersagent configuratie](/images/set-user-agent.png "Illustratie van het instellen van de gebruikersagent in sandbox‑configuratie")
[instelling gebruikersagent configuratie](/images/set-user-agent.png "Illustratie van het instellen van de gebruikersagent in sandbox‑configuratie")

## Hoe maak je een sandbox‑instantie voor headless HTML-rendering?
Sandbox is een klasse die een geïsoleerde headless‑browser‑omgeving creëert waarin HTML, CSS en JavaScript worden uitgevoerd zonder grafische interface. Na het configureren van de sandbox instantiateer je deze om een lichtgewicht, in‑memory browser te starten die pagina's laadt, scripts uitvoert en inhoud rendert. Het gebruik van het try‑with‑resources‑patroon zorgt ervoor dat de sandbox automatisch wordt gesloten, waardoor native resources worden vrijgegeven en geheugenlekken worden voorkomen.

Zodra de configuratie klaar is, start je de sandbox. Beschouw het als het lanceren van een headless Chrome die alleen in het geheugen leeft.

```java
/* Step 2: Create the sandbox using the configuration */
try (Sandbox sandboxInstance = new Sandbox(sandboxConfig)) {
    // The sandbox is now ready for rendering tasks.
    // Anything you do inside this block runs headlessly.
}
```

Het gebruik van het try‑with‑resources‑patroon garandeert dat de sandbox correct wordt vrijgegeven, waardoor native resources worden vrijgemaakt. Als je vergeet deze te sluiten, kun je geheugen of bestands‑handles lekken—iets wat ik vaak bij nieuwkomers zie.

## Hoe stel je apparaat‑DPI in voor nauwkeurige CSS‑rendering?
De methode setDeviceDPI definieert de logische dots‑per‑inch die de renderengine gebruikt bij het omzetten van fysieke CSS‑eenheden zoals points, millimeters of inches naar pixelwaarden. Het aanpassen van deze waarde laat je de pixeldichtheid van verschillende schermen nabootsen, zodat lay-outs ontworpen voor hoge‑resolutie schermen correct worden gerenderd. Voor typische desktop‑monitoren gebruik je 96 DPI; voor retina‑ of print‑kwaliteit verhoog je naar 144 of 192 DPI.

De aanroep `setDeviceDPI` is niet alleen een bijkomstigheid; het beïnvloedt direct hoe CSS‑eenheden zoals `pt` of `mm` worden berekend. Als je facturen, PDF’s of een lay‑out‑gevoelige pagina rendert, zorgt het afstemmen op de doel‑DPI ervoor dat je screenshots of geëxtraheerde gegevens er precies uitzien als op een echt scherm.

Je hebt de aanroep al gezien in het configuratiesnippet, maar hier is een snelle sanity‑check:

```java
int dpi = sandboxConfig.getDeviceDPI(); // should return 96
System.out.println("Sandbox DPI set to: " + dpi);
```

Als je een hogere resolutie nodig hebt (bijv. voor retina‑stijl assets), verhoog je de waarde naar `144` of `192`. Vergeet niet de schermgrootte proportioneel te houden; anders kan de lay-out overlopen.

## Hoe extraheren we de paginatitel uit het gerenderde document?
HTMLDocument vertegenwoordigt de geladen webpagina en biedt toegang tot de DOM, waardoor je elementen kunt opvragen, attributen kunt lezen en gerenderde inhoud kunt ophalen. Nadat de sandbox het laden en uitvoeren van eventuele JavaScript heeft voltooid, geeft het aanroepen van de getTitle‑methode de tekst binnen de `<title>`‑tag terug, inclusief eventuele dynamische wijzigingen door scripts. Dit geeft je de uiteindelijke paginatitel zoals een echte gebruiker die ziet.

`HTMLDocument#getTitle` is een methode die de titeltekst van de pagina retourneert.

Nu de sandbox draait, laad een pagina en haal de titel op. De methode `HTMLDocument#getTitle` leest de `<title>`‑tag *nadat* de DOM van de pagina volledig is geparseerd.

```java
/* Step 3: Load a web page inside the sandboxed environment */
HTMLDocument htmlDoc = new HTMLDocument(sandboxInstance, "https://example.com");

/* Step 4: Work with the rendered document – extract its title */
String pageTitle = htmlDoc.getTitle();
System.out.println("Title: " + pageTitle);
```

Het uitvoeren van het bovenstaande tegen `https://example.com` geeft het volgende weer:

```
Title: Example Domain
```

Dat is de **extract page title** stap in actie. Als de site JavaScript gebruikt om de titel dynamisch in te stellen, zal de sandbox het script uitvoeren (mits je scripting hebt ingeschakeld, wat standaard aan staat). Als je ooit een lege string ziet, controleer dan of de pagina daadwerkelijk een `<title>`‑element bevat nadat scripts zijn uitgevoerd.

## Volledig werkend voorbeeld

Alles samenvoegend, hier is een volledige, kant‑klaar te‑runnen klasse. Voel je vrij om te copy‑pasten in `Main.java` en uit te voeren `javac Main.java && java Main`.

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

### Verwachte output

```
Title: Example Domain
```

Als je `https://example.com` vervangt door een andere URL, zie je de titel van die pagina—mits de site geen headless agents blokkeert. Dat is de volledige **headless HTML‑rendering**‑pipeline in minder dan 30 regels Java.

## Veelgestelde vragen & randgevallen

| Vraag | Antwoord |
|----------|--------|
| *Wat als de site onbekende UAs blokkeert?* | Gebruik een veelvoorkomende browser‑string, bijv. `"Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/119.0 Safari/537.36"`. De sandbox laat je elke willekeurige UA instellen. |
| *Moet ik JavaScript inschakelen?* | Het staat standaard aan. Als je het eerder had uitgeschakeld, roep dan `config.setEnableJavaScript(true)` aan. |
| *Hoe maak ik een screenshot in plaats van alleen de titel?* | Na het laden van het document, roep `htmlDoc.save("page.png", SaveFormat.PNG)` aan. De DPI die je eerder hebt ingesteld, beïnvloedt de afbeeldingsgrootte. |
| *Kan ik meerdere pagina's renderen in één sandbox?* | Ja. Hergebruik hetzelfde `Sandbox`‑object; maak gewoon nieuwe `HTMLDocument`‑objecten aan voor elke URL. |
| *Wat betreft HTTPS‑certificaten?* | De sandbox vertrouwt op de standaard Java‑keystore. Voor zelf‑ondertekende certificaten, importeer ze in de JVM‑truststore of schakel verificatie uit via `config.setIgnoreCertificateErrors(true)`. |

## Tips voor productie‑klaar scrapen

1. **Roteer gebruikersagents** – Houd een lijst met populaire UA‑strings bij en kies er willekeurig één per verzoek. Dit verkleint de kans op een blokkering.  
2. **Respecteer robots.txt** – Ook al ben je headless, ethisch scrapen betekent het respecteren van het crawl‑beleid van de site.  
3. **Beperk het aantal verzoeken** – Voeg een `Thread.sleep(500)` toe tussen oproepen om de server niet te overbelasten.  
4. **Cache gerenderde HTML** – Als je dezelfde pagina herhaaldelijk nodig hebt, sla de HTML op schijf op en hergebruik deze; renderen is CPU‑intensief.  
5. **Monitor geheugen** – De sandbox houdt native resources vast. In langdurige taken, roep periodiek `System.gc()` aan of herstart de sandbox na een batch URL's.

## Veelgestelde vragen

**V: Kan ik deze aanpak gebruiken met Selenium in plaats van Aspose.HTML?**  
A: Ja. Selenium’s `ChromeOptions` laat je de user‑agent en device‑scale‑factor instellen, maar Aspose.HTML biedt een lichtere, pure‑Java‑alternatief zonder een volledige browser‑binary.

**V: Hoe ga ik om met sites die een login vereisen?**  
A: Laad eerst de login‑pagina, verzend de inloggegevens via formulier‑automatisering, en navigeer vervolgens naar de doelpagina binnen dezelfde sandbox‑sessie.

**V: Wat als de paginatitel wordt ingesteld na een AJAX‑aanroep?**  
A: Zorg ervoor dat je wacht op de netwerkinactieve toestand of gebruik `htmlDoc.waitForNavigation()` (indien ondersteund) voordat je `getTitle()` aanroept.

**V: Verhoogt het instellen van een hoge DPI het geheugenverbruik?**  
A: Ja, een hogere DPI creëert grotere raster‑buffers. Een sprong van 96 DPI naar 192 DPI kan het geheugenverbruik ongeveer verdubbelen, dus balanceer kwaliteit met resource‑limieten.

**V: Is de sandbox thread‑safe?**  
A: Elke `Sandbox`‑instantie is geïsoleerd. Voor parallelle verwerking, maak een aparte sandbox per thread om contention te vermijden.

## Gerelateerde tutorials

- [Aangepaste user agent en schermdimensies instellen in Aspose Html F](/html/java/configuring-environment/set-custom-user-agent-and-screen-dimensions-in-aspose-html-f/)
- [Apparaat‑DPI instellen Aspose in Java – Complete Sandbox Guide](/html/java/advanced-usage/set-device-dpi-aspose-in-java-complete-sandbox-guide/)
- [Paginatitel extraheren met Java – volledige gids met Aspose Html](/html/java/creating-managing-html-documents/extract-page-title-with-java-full-guide-using-aspose-html/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}