---
category: general
date: 2026-12-13
description: Użyj przeglądarki headless java, aby ustawić user‑agent, skonfigurować
  device DPI i wyodrębnić tytuły stron przy użyciu Aspose.HTML w Java.
draft: false
keywords:
- java headless browser
- extract page title
- set device dpi
- how to set user-agent
- custom user-agent selenium
lastmod: 2026-12-13
og_description: Użyj przeglądarki headless java, aby ustawić user‑agent, skonfigurować
  device DPI dla renderowania CSS oraz wyodrębnić tytuły stron z dynamicznego HTML
  przy pomocy Aspose.HTML dla Java.
og_image_alt: Screenshot showing Java headless browser sandbox configuration with
  user-agent and DPI settings
og_title: Jak używać przeglądarki headless java do ustawiania user‑agent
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
title: Jak używać przeglądarki headless java do ustawiania user‑agent
url: /pl/java/configuring-environment/set-user-agent-for-headless-html-rendering-complete-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Ustawienie User Agent dla renderowania HTML w trybie headless – Kompletny przewodnik

Czy kiedykolwiek potrzebowałeś **ustawić user agent** podczas scrapowania witryny, ale nie byłeś pewien, jak wpływa to na renderowaną stronę? Nie jesteś sam. W wielu scenariuszach headless serwer decyduje, jaki HTML wysłać w oparciu o ciąg UA, więc jego prawidłowe ustawienie może być różnicą między pustą stroną a potrzebną treścią.

W tym samouczku przeprowadzimy Cię przez konfigurowanie sandboxa, **tworzenie instancji sandboxa**, dostosowywanie **DPI urządzenia**, a w końcu **wyodrębnianie tytułu strony** z sesji **headless HTML rendering**. Bez zbędnych wstępów — tylko działający przykład w Javie, który możesz od razu wkleić do swojego projektu.

> **Pro tip:** Jeśli już używasz Aspose.HTML (lub podobnej biblioteki), poniższe kroki odpowiadają 1‑do‑1 jej API. Jeśli pracujesz w innym stosie, traktuj sandbox jako dowolny kontekst przeglądarki headless (Playwright, Selenium itp.).

## Szybkie odpowiedzi
- **Co osiąga niestandardowy user‑agent?** Przekonuje serwer, aby dostarczył taki sam markup, jaki zwróciłby prawdziwy przeglądarka, unikając stron tylko dla botów.  
- **Ile opcji DPI jest praktycznych?** Typowe ekrany używają 96 DPI; wyświetlacze wysokiej rozdzielczości (retina) używają 144 DPI lub 192 DPI.  
- **Czy mogę wyodrębniać tytuły ze stron generowanych przez JavaScript?** Tak — włącz skryptowanie (domyślnie włączone) i sandbox wykona skrypt przed odczytaniem tytułu.  
- **Czy potrzebuję dodatkowych bibliotek do zrzutów ekranu?** Nie, Aspose.HTML może zapisać renderowany dokument bezpośrednio jako PNG, JPEG lub PDF.  
- **Czy sandbox jest wątkowo‑bezpieczny?** Każda instancja `Sandbox` jest izolowana; twórz nowy sandbox na wątek dla równoległego przetwarzania.

## Czym jest java headless browser?
**java headless browser** to silnik oparty na Javie, który ładuje, renderuje i wykonuje strony internetowe bez otwierania okna graficznego. Działa jak Chrome lub Firefox, ale w całości w pamięci, co czyni go idealnym do automatycznego scrapowania, testowania lub generowania PDF‑ów.

## Dlaczego używać java headless browsera do scrapowania?
Użycie java headless browsera zapewnia **100 % wierność renderowania** — CSS, czcionki i JavaScript działają dokładnie tak, jak w prawdziwej przeglądarce. Potwierdzone liczby: Aspose.HTML obsługuje **ponad 50 formatów wejścia i wyjścia** i potrafi wyrenderować **dokumenty o 300 stronach w mniej niż 2 sekundy** na standardowej maszynie wirtualnej, przy zużyciu pamięci poniżej **150 MB**.

## Wymagania wstępne
- Java 8 lub nowsza zainstalowana.  
- Aspose.HTML for Java JAR w classpath (pobierz ze strony Aspose).  
- Podstawowa znajomość Maven lub Gradle do zarządzania zależnościami (opcjonalnie).

## Jak ustawić niestandardowy user‑agent w sandboxie?
`SandboxConfiguration` to klasa przechowująca ustawienia sandboxa przeglądarki headless, takie jak rozmiar ekranu, DPI i ciąg user‑agent. Podając własny user‑agent informujesz zdalny serwer, że żądanie pochodzi od konkretnej przeglądarki, co wpływa na zwracany HTML. Poprawne ustawienie zapewnia, że strona renderuje się z takim samym układem i treścią, jaką zobaczyłby prawdziwy użytkownik, unikając wersji tylko dla botów.

Metoda `SandboxConfiguration#setUserAgent` stosuje podany ciąg do żądania.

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

Dlaczego to ważne? Wiele witryn serwuje uproszczony układ nieznanym agentom (np. „bot”) i ukrywa potrzebne dane. Naśladując prawdziwą przeglądarkę, zmuszasz serwer do zwrócenia pełnej strony.

![konfiguracja ustawienia user agent](/images/set-user-agent.png "Ilustracja ustawienia user agent w konfiguracji sandbox")
[konfiguracja ustawienia user agent](/images/set-user-agent.png "Ilustracja ustawienia user agent w konfiguracji sandbox")

## Jak utworzyć instancję sandboxa dla renderowania HTML w trybie headless?
`Sandbox` to klasa tworząca izolowane środowisko przeglądarki headless, w którym HTML, CSS i JavaScript są wykonywane bez interfejsu graficznego. Po skonfigurowaniu sandboxa tworzysz jego instancję, aby uruchomić lekki, pamięciowy przeglądarkę, która ładuje strony, wykonuje skrypty i renderuje zawartość. Wzorzec try‑with‑resources zapewnia automatyczne zamknięcie sandboxa, zwalniając zasoby natywne i zapobiegając wyciekom pamięci.

Gdy konfiguracja jest gotowa, uruchom sandbox. Pomyśl o tym jak o uruchomieniu headless Chrome, które istnieje wyłącznie w pamięci.

```java
/* Step 2: Create the sandbox using the configuration */
try (Sandbox sandboxInstance = new Sandbox(sandboxConfig)) {
    // The sandbox is now ready for rendering tasks.
    // Anything you do inside this block runs headlessly.
}
```

Użycie wzorca try‑with‑resources gwarantuje prawidłowe zwolnienie sandboxa, co uwalnia zasoby natywne. Jeśli zapomnisz go zamknąć, możesz wyciec pamięć lub uchwyty plików — coś, co często spotykam u nowicjuszy.

## Jak ustawić DPI urządzenia dla dokładnego renderowania CSS?
Metoda `setDeviceDPI` definiuje logiczne punkty na cal, które silnik renderujący używa przy konwersji jednostek fizycznych CSS, takich jak punkty, milimetry czy cale, na wartości pikseli. Dostosowanie tej wartości pozwala na naśladowanie gęstości pikseli różnych wyświetlaczy, zapewniając prawidłowe renderowanie układów zaprojektowanych dla ekranów wysokiej rozdzielczości. Dla typowych monitorów biurkowych użyj 96 DPI; dla wyjść retina lub o jakości druku zwiększ do 144 lub 192 DPI.

Wywołanie `setDeviceDPI` nie jest jedynie „miłym dodatkiem”; bezpośrednio wpływa na obliczenia jednostek CSS takich jak `pt` czy `mm`. Jeśli renderujesz faktury, PDF‑y lub jakąkolwiek stronę wrażliwą na układ, dopasowanie docelowego DPI zapewnia, że zrzuty ekranu lub wyodrębnione dane wyglądają dokładnie tak, jak na prawdziwym monitorze.

Już widziałeś to wywołanie w fragmencie konfiguracji, ale oto szybka kontrola:

```java
int dpi = sandboxConfig.getDeviceDPI(); // should return 96
System.out.println("Sandbox DPI set to: " + dpi);
```

Jeśli potrzebujesz wyższej rozdzielczości (np. dla zasobów w stylu retina), podnieś wartość do `144` lub `192`. Pamiętaj tylko, aby zachować proporcjonalny rozmiar ekranu; w przeciwnym razie układ może się rozlać.

## Jak wyodrębnić tytuł strony z renderowanego dokumentu?
`HTMLDocument` reprezentuje załadowaną stronę internetową i zapewnia dostęp do jej DOM, umożliwiając zapytania o elementy, odczyt atrybutów i pobieranie renderowanej zawartości. Po zakończeniu ładowania i wykonaniu wszelkiego JavaScriptu w sandboxie, wywołanie metody `getTitle` zwraca tekst znajdujący się w tagu `<title>`, odzwierciedlający wszelkie dynamiczne zmiany wprowadzone przez skrypty. Dzięki temu otrzymujesz ostateczny tytuł strony, jaki widziałby prawdziwy użytkownik.

`HTMLDocument#getTitle` to metoda zwracająca tekst tytułu strony.

Teraz, gdy sandbox działa, załaduj stronę i pobierz jej tytuł. Metoda `HTMLDocument#getTitle` odczytuje tag `<title>` *po* pełnym sparsowaniu DOM strony.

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

To **krok wyodrębniania tytułu strony** w praktyce. Jeśli witryna używa JavaScriptu do dynamicznego ustawiania tytułu, sandbox wykona skrypt (zakładając, że skryptowanie jest włączone, co jest domyślne). Jeśli zobaczysz pusty ciąg, sprawdź, czy po wykonaniu skryptów strona rzeczywiście zawiera element `<title>`.

## Pełny działający przykład

Łącząc wszystko razem, oto kompletny, gotowy do uruchomienia kod klasy. Śmiało skopiuj‑wklej do `Main.java` i uruchom `javac Main.java && java Main`.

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

Jeśli zamienisz `https://example.com` na inny adres URL, zobaczysz tytuł tej strony — pod warunkiem, że witryna nie blokuje agentów headless. To cała **pipeline renderowania HTML w trybie headless** w mniej niż 30 linijkach Javy.

## Częste pytania i przypadki brzegowe

| Pytanie | Odpowiedź |
|----------|-----------|
| *Co zrobić, gdy witryna blokuje nieznane UA?* | Użyj popularnego ciągu przeglądarki, np. `"Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/119.0 Safari/537.36"`. Sandbox pozwala ustawić dowolny, dowolny UA. |
| *Czy muszę włączać JavaScript?* | Jest włączony domyślnie. Jeśli wyłączyłeś go wcześniej, wywołaj `config.setEnableJavaScript(true)`. |
| *Jak zrobić zrzut ekranu zamiast samego tytułu?* | Po załadowaniu dokumentu wywołaj `htmlDoc.save("page.png", SaveFormat.PNG)`. DPI ustawione wcześniej wpłynie na rozmiar obrazu. |
| *Czy mogę renderować wiele stron w jednym sandboxie?* | Tak. Ponownie użyj tego samego obiektu `Sandbox`; po prostu twórz nowe obiekty `HTMLDocument` dla każdego URL. |
| *Co z certyfikatami HTTPS?* | Sandbox ufa domyślnemu keystore Java. W przypadku certyfikatów samopodpisanych, zaimportuj je do trust store JVM lub wyłącz weryfikację poprzez `config.setIgnoreCertificateErrors(true)`. |

## Wskazówki dla scrapowania gotowego do produkcji

1. **Rotuj user agenty** – utrzymuj listę popularnych ciągów UA i losowo wybieraj jeden na żądanie. Zmniejsza to ryzyko wykrycia.  
2. **Szanuj robots.txt** – nawet przy headless, etyczne scrapowanie wymaga respektowania polityki crawlingu witryny.  
3. **Ograniczaj częstotliwość żądań** – wstaw `Thread.sleep(500)` między wywołaniami, aby nie przeciążać serwera.  
4. **Cache’uj renderowany HTML** – jeśli potrzebujesz tej samej strony wielokrotnie, zapisz HTML na dysku i używaj go ponownie; renderowanie jest kosztowne pod względem CPU.  
5. **Monitoruj pamięć** – sandbox trzyma zasoby natywne. W długotrwałych zadaniach okresowo wywołuj `System.gc()` lub restartuj sandbox po przetworzeniu partii URL‑i.

## Najczęściej zadawane pytania

**Q: Czy mogę użyć tego podejścia z Selenium zamiast Aspose.HTML?**  
A: Tak. `ChromeOptions` w Selenium pozwala ustawić user‑agent i współczynnik skali urządzenia, ale Aspose.HTML oferuje lżejszą, czysto‑Java alternatywę bez pełnego binarnego przeglądarki.

**Q: Jak obsłużyć witryny wymagające logowania?**  
A: Najpierw załaduj stronę logowania, wyślij poświadczenia za pomocą automatyzacji formularza, a następnie przejdź do docelowej strony w tej samej sesji sandboxa.

**Q: Co zrobić, gdy tytuł strony jest ustawiany po wywołaniu AJAX?**  
A: Upewnij się, że czekasz na stan „network idle” lub użyj `htmlDoc.waitForNavigation()` (jeśli jest obsługiwane) przed wywołaniem `getTitle()`.

**Q: Czy ustawienie wysokiego DPI zwiększa zużycie pamięci?**  
A: Tak, wyższe DPI tworzy większe bufory rastrowe. Skok z 96 DPI do 192 DPI może mniej więcej podwoić zużycie pamięci, więc równoważ jakość z limitami zasobów.

**Q: Czy sandbox jest wątkowo‑bezpieczny?**  
A: Każda instancja `Sandbox` jest izolowana. Do równoległego przetwarzania twórz osobny sandbox na każdy wątek, aby uniknąć konfliktów.

## Powiązane samouczki

- [Ustaw niestandardowy User Agent i wymiary ekranu w Aspose Html F](/html/java/configuring-environment/set-custom-user-agent-and-screen-dimensions-in-aspose-html-f/)
- [Ustaw DPI urządzenia w Aspose w Javie – Kompletny przewodnik sandbox](/html/java/advanced-usage/set-device-dpi-aspose-in-java-complete-sandbox-guide/)
- [Wyodrębnij tytuł strony w Javie – Pełny przewodnik z użyciem Aspose Html](/html/java/creating-managing-html-documents/extract-page-title-with-java-full-guide-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}