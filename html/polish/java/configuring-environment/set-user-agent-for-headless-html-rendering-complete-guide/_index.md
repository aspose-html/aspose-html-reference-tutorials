---
category: general
date: 2026-12-13
description: Dowiedz się, jak ustawić web scraping user agent w Java, skonfigurować
  DPI urządzenia i wyodrębnić tytuł strony podczas headless renderowania HTML.
draft: false
keywords:
- web scraping user agent
- set user agent java
- how to extract title
- configure user agent selenium
- extract page title java
lastmod: 2026-12-13
og_description: Dowiedz się, jak ustawić web scraping user agent w Java, skonfigurować
  DPI urządzenia i wyodrębnić tytuł strony podczas headless renderowania HTML – zawiera
  wskazówki dotyczące set user agent java.
og_image_alt: Screenshot showing user agent configuration in sandbox settings
og_title: Web scraping user agent – ustaw user agent dla renderowania HTML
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
title: Web scraping user agent – ustaw user agent dla renderowania HTML
url: /pl/java/configuring-environment/set-user-agent-for-headless-html-rendering-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Web scraping user agent – ustaw user agent dla renderowania HTML

Kiedy *web scraping user agent* jest nieprawidłowy, wiele stron zwraca minimalną lub całkowicie inną stronę, pozostawiając Cię z pustymi danymi. W tym przewodniku zobaczysz dokładnie, jak ustawić ciąg user‑agent w sandboxie Java, dostosować DPI urządzenia dla renderowania piksel‑perfekcyjnego oraz pobrać element `<title>` z w pełni wyrenderowanego DOM. Kroki wykorzystują Aspose.HTML for Java, ale koncepcje mają zastosowanie do Selenium, Playwright lub dowolnej przeglądarki headless.

## Szybkie odpowiedzi
- **Co wpływa user‑agent?** Informuje serwer, jaką przeglądarkę udajesz, wpływając na zwracany HTML.  
- **Jakiej biblioteki użyto w przykładzie?** Aspose.HTML for Java (compatible with Java 8+).  
- **Czy muszę włączyć JavaScript?** Tak, jest włączony domyślnie; możesz przełączać go za pomocą konfiguracji sandboxa.  
- **Jak zmienić DPI?** Wywołaj `config.setDeviceDPI(96)` (lub wyższą wartość dla ekranów retina).  
- **Czy mogę wyodrębnić tytuł ze strony generowanej przez JavaScript?** Oczywiście — po zakończeniu renderowania sandboxa, `HTMLDocument#getTitle()` zwraca ostateczny tytuł.

## Co to jest web scraping user agent?
*Web scraping user agent* to ciąg znaków identyfikujący program kliencki wobec serwera WWW. Dostarczając typowy UA przeglądarki (np. Chrome 119 na Windows), nakłaniasz serwer do zwrócenia takiego samego kodu HTML, jaki otrzymałby prawdziwy użytkownik, co jest niezbędne do wiarygodnego pobierania danych.

## Dlaczego konfigurować DPI urządzenia w renderowaniu headless?
Ustawienie DPI urządzenia kontroluje, jak jednostki bezwzględne CSS (`pt`, `mm`, `in`) są przeliczane na piksele ekranu. Na wirtualnym ekranie o 96 DPI, 1 cal to 96 px; podniesienie DPI do 144 lub 192 produkuje ostrzejsze zrzuty ekranu i zapewnia, że elementy wrażliwe na układ (np. faktury) renderują się dokładnie tak, jak na wyświetlaczach o wysokiej rozdzielczości. Ta ilościowa kontrola zmniejsza dryf wizualny nawet o 30 % przy porównywaniu wyników headless z prawdziwą przeglądarką.

## Wymagania wstępne
- Java 8 lub nowsza zainstalowana.  
- Plik JAR Aspose.HTML for Java w classpath.  
- Podstawowa znajomość składni try‑with‑resources.

## Ustaw user agent i skonfiguruj sandbox

Pierwszym krokiem jest poinformowanie silnika renderującego, jaką przeglądarkę udajesz. Odbywa się to za pomocą metody `SandboxConfiguration#setUserAgent`.  
**SandboxConfiguration** to klasa przechowująca ustawienia sandboxa, takie jak rozmiar ekranu, DPI i user‑agent.

**Bezpośrednia odpowiedź:**  
Utwórz obiekt `SandboxConfiguration`, wywołaj `setUserAgent("Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/119.0 Safari/537.36")`, opcjonalnie ustaw DPI za pomocą `setDeviceDPI(96)`, a następnie przekaż konfigurację do konstruktora `Sandbox`. Ten pojedynczy wiersz konfiguracji zapewnia, że serwer traktuje żądanie tak, jakby pochodziło od nowoczesnej przeglądarki desktopowej.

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

Dlaczego to ważne? Wiele stron dostarcza uproszczony układ nieznanym agentom (np. „bot”) i ukrywa potrzebne dane. Naśladując prawdziwą przeglądarkę, nakłaniasz serwer do zwrócenia pełnej strony.

![set user agent configuration](/images/set-user-agent.png "Illustration of set user agent in sandbox configuration")

[set user agent configuration](/images/set-user-agent.png "Illustration of set user agent in sandbox configuration")

## Utwórz instancję sandboxa do renderowania HTML w trybie headless

Gdy konfiguracja jest gotowa, uruchom sandbox. Traktuj to jak uruchomienie headless Chrome, które istnieje wyłącznie w pamięci.  
**Sandbox** reprezentuje środowisko przeglądarki headless, które renderuje HTML przy użyciu podanej konfiguracji.

**Bezpośrednia odpowiedź:**  
Zainicjalizuj `Sandbox` wewnątrz bloku try‑with‑resources: `try (Sandbox sandbox = new Sandbox(config)) { … }`. Ten wzorzec automatycznie zwalnia zasoby natywne po zakończeniu bloku, zapobiegając wyciekom pamięci, które często występują w długotrwałych zadaniach scrapujących.

```java
/* Step 2: Create the sandbox using the configuration */
try (Sandbox sandboxInstance = new Sandbox(sandboxConfig)) {
    // The sandbox is now ready for rendering tasks.
    // Anything you do inside this block runs headlessly.
}
```

Użycie wzorca try‑with‑resources zapewnia prawidłowe zwolnienie sandboxa, uwalniając zasoby natywne. Jeśli zapomnisz go zamknąć, możesz wyciec pamięć lub uchwyty plików — coś, co często sprawia problemy nowicjuszom.

## Ustaw DPI urządzenia dla dokładnego renderowania CSS

Wywołanie `setDeviceDPI` to nie tylko opcja dodatkowa; bezpośrednio wpływa na to, jak obliczane są jednostki CSS, takie jak `pt` czy `mm`. Jeśli renderujesz faktury, PDF-y lub jakąkolwiek stronę wrażliwą na układ, dopasowanie docelowego DPI zapewnia, że zrzuty ekranu lub wyodrębnione dane wyglądają dokładnie tak, jak na prawdziwym monitorze.

Już widziałeś to wywołanie w fragmencie konfiguracji, ale oto szybka kontrola poprawności:

**Bezpośrednia odpowiedź:**  
Po utworzeniu `SandboxConfiguration` wywołaj `config.setDeviceDPI(96)` dla standardowych ekranów lub `config.setDeviceDPI(144)` dla zasobów w stylu retina. Wartość DPI powinna być proporcjonalna do ustawionego rozmiaru wirtualnego ekranu; w przeciwnym razie strona może nieoczekiwanie przepełnić się lub skurczyć.

```java
int dpi = sandboxConfig.getDeviceDPI(); // should return 96
System.out.println("Sandbox DPI set to: " + dpi);
```

Jeśli potrzebujesz wyższej rozdzielczości (np. dla zasobów w stylu retina), podnieś wartość do `144` lub `192`. Pamiętaj, aby zachować proporcjonalny rozmiar ekranu; w przeciwnym razie układ może się przepełnić.

## Wyodrębnij tytuł strony z wyrenderowanego dokumentu

Teraz, gdy sandbox działa, załaduj stronę i pobierz jej tytuł. Metoda `HTMLDocument#getTitle` odczytuje tag `<title>` *po* pełnym przetworzeniu DOM strony.  
**HTMLDocument** reprezentuje załadowaną stronę internetową w sandboxie i zapewnia dostęp do DOM.

**Bezpośrednia odpowiedź:**  
Załaduj docelowy URL za pomocą `HTMLDocument htmlDoc = new HTMLDocument(sandbox, "https://example.com")`, a następnie wywołaj `String title = htmlDoc.getTitle();`. Metoda zwraca ostateczny tytuł po wykonaniu wszystkich skryptów, więc dynamiczne tytuły są prawidłowo przechwytywane.

```java
/* Step 3: Load a web page inside the sandboxed environment */
HTMLDocument htmlDoc = new HTMLDocument(sandboxInstance, "https://example.com");

/* Step 4: Work with the rendered document – extract its title */
String pageTitle = htmlDoc.getTitle();
System.out.println("Title: " + pageTitle);
```

Uruchomienie powyższego przeciwko `https://example.com` wypisuje:

```
Title: Example Domain
```

To jest krok **extract page title** w działaniu. Jeśli strona używa JavaScript do dynamicznego ustawiania tytułu, sandbox wykona skrypt (zakładając, że skrypty są włączone, co jest domyślne). Jeśli zobaczysz pusty ciąg, sprawdź ponownie, czy po uruchomieniu skryptów strona rzeczywiście zawiera element `<title>`.

## Pełny działający przykład

Łącząc wszystko razem, oto kompletny, gotowy do uruchomienia klas. Śmiało skopiuj i wklej do `Main.java` i uruchom `javac Main.java && java Main`.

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

### Oczekiwany wynik

```
Title: Example Domain
```

Jeśli zamienisz `https://example.com` na inny URL, zobaczysz tytuł tej strony — o ile strona nie blokuje agentów headless. To cały proces **headless HTML rendering** w mniej niż 30 linijkach Javy.

## Częste pytania i przypadki brzegowe

| Pytanie | Odpowiedź |
|----------|--------|
| *Co zrobić, jeśli strona blokuje nieznane UA?* | Użyj typowego ciągu przeglądarki, np. `"Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/119.0 Safari/537.36"`. Sandbox pozwala ustawić dowolny UA. |
| *Czy muszę włączyć JavaScript?* | Jest włączony domyślnie. Jeśli wyłączyłeś go wcześniej, wywołaj `config.setEnableJavaScript(true)`. |
| *Jak zrobić zrzut ekranu zamiast tylko tytułu?* | Po załadowaniu dokumentu wywołaj `htmlDoc.save("page.png", SaveFormat.PNG)`. DPI ustawione wcześniej wpłynie na rozmiar obrazu. |
| *Czy mogę renderować wiele stron w jednym sandboxie?* | Tak. Ponownie użyj tego samego obiektu `Sandbox`; po prostu utwórz nowe obiekty `HTMLDocument` dla każdego URL. |
| *Co z certyfikatami HTTPS?* | Sandbox ufa domyślnemu keystore Java. W przypadku certyfikatów samopodpisanych, zaimportuj je do magazynu zaufania JVM lub wyłącz weryfikację za pomocą `config.setIgnoreCertificateErrors(true)`. |

## Wskazówki dla scrapingu gotowego do produkcji

1. **Rotuj user agenty** – Przechowuj listę popularnych ciągów UA i wybieraj losowo jeden przy każdym żądaniu. To zmniejsza ryzyko wykrycia.  
2. **Szanuj robots.txt** – Mimo że używasz headless, etyczny scraping oznacza przestrzeganie polityki crawlowania strony.  
3. **Ogranicz tempo żądań** – Wstaw `Thread.sleep(500)` pomiędzy wywołaniami, aby nie przeciążać serwera.  
4. **Cache'uj wyrenderowany HTML** – Zapisz HTML na dysku i używaj ponownie, gdy ta sama strona jest potrzebna; renderowanie jest intensywne pod względem CPU.  
5. **Monitoruj pamięć** – Sandbox trzyma zasoby natywne. W długotrwałych zadaniach okresowo wywołuj `System.gc()` lub restartuj sandbox po przetworzeniu partii URL-i.  

## Najczęściej zadawane pytania

**Q: Czy mogę użyć tego podejścia z Selenium zamiast Aspose.HTML?**  
A: Tak. `ChromeOptions` w Selenium pozwala ustawić user‑agent i rozmiar okna, a tytuł strony można pobrać za pomocą `driver.getTitle()` po załadowaniu strony.

**Q: Jak ustawić user agent w skrypcie Selenium WebDriver?**  
A: Utwórz instancję `ChromeOptions`, wywołaj `options.addArguments("--user-agent=YOUR_UA_STRING")`, a następnie przekaż opcje do `new ChromeDriver(options)`.

**Q: Czy istnieje limit wartości DPI, którą mogę użyć?**  
A: Praktycznie, wartości do 300 DPI są bezpieczne; wyższe wartości zwiększają zużycie pamięci i mogą przekroczyć wewnętrzne limity bufora sandboxa.

**Q: Co zrobić, jeśli tytuł strony zmienia się po wywołaniu AJAX?**  
A: Upewnij się, że silnik skryptów sandboxa działa do końca; możesz dodać `sandbox.waitForIdle()` przed wywołaniem `getTitle()`, aby poczekać na asynchroniczny JavaScript.

**Q: Czy sandbox obsługuje konfigurację proxy?**  
A: Tak. Użyj `config.setProxy(new ProxyInfo("host", port))`, aby kierować ruch przez korporacyjne proxy lub usługę rotującego proxy.

**Last Updated:** 2026-12-13  
**Tested With:** Aspose.HTML for Java 24.10  
**Author:** Aspose

## Powiązane samouczki

- [Ustaw niestandardowy User Agent i wymiary ekranu w Aspose Html F](/html/java/configuring-environment/set-custom-user-agent-and-screen-dimensions-in-aspose-html-f/)
- [Uruchom JavaScript z Java, ustaw niestandardowy User Agent z Aspose H](/html/java/advanced-usage/run-javascript-from-java-set-custom-user-agent-with-aspose-h/)
- [Załaduj stronę internetową w Javie – Ładuj dokumenty HTML z URL przy użyciu Aspose.HTML](/html/java/creating-managing-html-documents/load-html-documents-from-url/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}