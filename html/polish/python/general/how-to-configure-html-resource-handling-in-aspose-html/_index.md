---
category: general
date: 2026-12-30
description: Naucz się konfigurować obsługę zasobów HTML za pomocą Aspose.HTML. Ogranicz
  głębokość zagnieżdżonych zasobów i efektywnie zapisuj dokumenty przy użyciu HtmlSaveOptions.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- configure HTML resource handling
- resource handling options
- HtmlSaveOptions
- nested resource depth
- HTMLDocument save
language: pl
lastmod: 2026-12-30
og_description: Skonfiguruj obsługę zasobów HTML w Aspose.HTML, aby ograniczyć głębokość
  zagnieżdżonych zasobów. Postępuj zgodnie z tym kompletnym przewodnikiem, aby efektywnie
  zapisywać HTML.
og_image_alt: Code view illustrating how to configure HTML resource handling with
  Aspose.HTML
og_title: Skonfiguruj obsługę zasobów HTML – przewodnik krok po kroku dla Aspose.HTML
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  headline: How to configure HTML resource handling in Aspose.HTML
  type: TechArticle
- description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  name: How to configure HTML resource handling in Aspose.HTML
  steps:
  - name: Sets a depth limit of five levels for resource handling.
    text: Sets a depth limit of five levels for resource handling.
  - name: Embeds all allowed resources directly into the output HTML.
    text: Embeds all allowed resources directly into the output HTML.
  - name: Loads `big.html` from the specified directory.
    text: Loads `big.html` from the specified directory.
  - name: Saves the processed file as `out.html`, respecting the depth limit.
    text: Saves the processed file as `out.html`, respecting the depth limit.
  type: HowTo
tags:
- Aspose.HTML
- HTML processing
- .NET
title: Jak skonfigurować obsługę zasobów HTML w Aspose.HTML
url: /pl/python/general/how-to-configure-html-resource-handling-in-aspose-html/
---

# Jak skonfigurować obsługę zasobów HTML w Aspose.HTML

Jeśli potrzebujesz **skonfigurować obsługę zasobów HTML** dla dużych stron internetowych, ten przewodnik pokaże Ci dokładne kroki. Ograniczając głębokość zagnieżdżonych zasobów, zapobiegasz niekontrolowanym pobraniom i utrzymujesz pliki wyjściowe w przewidywalnym rozmiarze.

W tym samouczku zobaczysz, jak używać **ResourceHandlingOptions**, podłączyć je do **HtmlSaveOptions**, a na końcu zapisać `HTMLDocument` z skonfigurowanymi limitami. Nie są wymagane żadne zewnętrzne narzędzia — wystarczy biblioteka Aspose.HTML for .NET.

## Wymagania wstępne

* .NET 6.0 lub nowszy zainstalowany  
* Licencja lub darmowa wersja ewaluacyjna **Aspose.HTML for .NET**  
* IDE, takie jak Visual Studio 2022 (dowolny edytor obsługujący C#)

Fragmenty kodu zakładają, że dodałeś pakiet NuGet `Aspose.Html` do swojego projektu:

```bash
dotnet add package Aspose.Html
```

## Krok 1: Utwórz i skonfiguruj **resource handling options**

Pierwszym krokiem jest utworzenie obiektu `ResourceHandlingOptions` i ustawienie właściwości `MaxHandlingDepth`. Ta właściwość informuje zapisywacz, ile poziomów powiązanych zasobów (obrazki, CSS, skrypty itp.) ma śledzić przed zatrzymaniem.

```csharp
using Aspose.Html;
using Aspose.Html.Saving;

// Step 1 – configure resource handling
var handlingOptions = new ResourceHandlingOptions
{
    // Stop after 5 levels of nested resources.
    MaxHandlingDepth = 5
};
```

*Dlaczego to ważne:* Duże strony HTML często odwołują się do innych stron, które z kolei odwołują się do kolejnych zasobów. Bez limitu głębokości zapisywacz może przeszukiwać całą sieć, co prowadzi do błędów braku pamięci lub nadmiernie dużych plików wyjściowych. Ustawienie `MaxHandlingDepth` na rozsądną liczbę, np. **5**, zapewnia równowagę między kompletnością a wydajnością.

## Krok 2: Dołącz opcje do **HtmlSaveOptions**

Następnie utwórz instancję `HtmlSaveOptions` i przypisz do niej `ResourceHandlingOptions`, które właśnie skonfigurowałeś. `HtmlSaveOptions` kontroluje sposób zapisu dokumentu na dysk, w tym czy zasoby są osadzone, zapisywane zewnętrznie czy pomijane.

```csharp
// Step 2 – attach the handling options to save options
var saveOptions = new HtmlSaveOptions
{
    ResourceHandlingOptions = handlingOptions,
    // Optional: embed all resources into the HTML file.
    EmbedResources = true
};
```

*Dlaczego to ważne:* Łącząc `ResourceHandlingOptions` z `HtmlSaveOptions`, zapewniasz, że limit głębokości jest respektowany podczas operacji zapisu. Flaga `EmbedResources` jest opcjonalna, ale często przydatna, gdy potrzebny jest pojedynczy, samodzielny plik HTML.

## Krok 3: Załaduj źródłowy dokument HTML i zapisz go z skonfigurowanymi opcjami

Teraz załaduj oryginalny plik HTML przy użyciu `HTMLDocument` i wywołaj `Save`, przekazując `HtmlSaveOptions`. Zapisywacz będzie respektował maksymalną głębokość obsługi, którą zdefiniowałeś wcześniej.

```csharp
// Step 3 – load and save the document using the configured options
var sourcePath = @"YOUR_DIRECTORY\big.html";
var outputPath = @"YOUR_DIRECTORY\out.html";

var document = new HTMLDocument(sourcePath);
document.Save(outputPath, saveOptions);
```

*Dlaczego to ważne:* To pojedyncze wywołanie wykonuje najcięższą pracę — parsowanie źródła, pobieranie powiązanych zasobów do określonej głębokości i zapisywanie finalnego HTML. Ponieważ **skonfigurowałeś obsługę zasobów HTML**, operacja kończy się szybko, a rozmiar wyjścia pozostaje pod kontrolą.

### Oczekiwany wynik

Po uruchomieniu programu, `out.html` będzie zawierać:

* Oryginalny znacznik z `big.html`  
* Wszystkie zasoby do pięciu poziomów głębokości (obrazki, CSS, czcionki itp.) osadzone bezpośrednio, jeśli `EmbedResources` jest `true`  
* Brak odwołań do zasobów poza piątym poziomem, co zapobiega uszkodzonym lub niekończącym się pobraniom  

Otwórz `out.html` w przeglądarce, aby zweryfikować, że strona renderuje się poprawnie i że nie są wykonywane żadne zewnętrzne wywołania sieciowe dla głębszych zasobów.

## Typowe warianty i przypadki brzegowe

| Sytuacja | Jak dostosować kod |
|-----------|-----------------------|
| **Chcesz zignorować wszystkie zewnętrzne zasoby** | Set `saveOptions.EmbedResources = false` and optionally `saveOptions.ResourceSavingMode = ResourceSavingMode.NoResources`. |
| **Inna głębokość wymagana dla konkretnego projektu** | Change `handlingOptions.MaxHandlingDepth` to the required number (e.g., `2` for shallow saves). |
| **Zapisywanie do strumienia pamięci zamiast do pliku** | Replace `document.Save(outputPath, saveOptions);` with `using var stream = new MemoryStream(); document.Save(stream, saveOptions);` |
| **Uruchamianie na .NET Core bez licencji** | Use the free evaluation mode; the API usage stays the same. |
| **Przetwarzanie wielu plików HTML w partii** | Wrap the three‑step logic in a `foreach` loop and reuse the same `saveOptions` object to avoid redundant allocations. |

**Wskazówka:** Jeśli po zapisaniu zauważysz brakujące obrazy, zwiększ `MaxHandlingDepth` lub sprawdź źródłowy HTML pod kątem głęboko zagnieżdżonych `<iframe>` lub instrukcji CSS `@import`, które mogą przekraczać limit.

## Pełny, działający przykład

Poniżej znajduje się kompletny program konsolowy, który demonstruje cały przepływ pracy. Skopiuj kod do nowego projektu `.csproj` i uruchom go.

```csharp
using System;
using Aspose.Html;
using Aspose.Html.Saving;

namespace HtmlResourceHandlingDemo
{
    class Program
    {
        static void Main()
        {
            // Configure resource handling – stop after 5 levels.
            var handlingOptions = new ResourceHandlingOptions
            {
                MaxHandlingDepth = 5
            };

            // Prepare save options and attach the handling configuration.
            var saveOptions = new HtmlSaveOptions
            {
                ResourceHandlingOptions = handlingOptions,
                EmbedResources = true   // Produce a single self‑contained HTML file.
            };

            // Paths – modify to point to your actual files.
            string sourcePath = @"YOUR_DIRECTORY\big.html";
            string outputPath = @"YOUR_DIRECTORY\out.html";

            // Load the source document.
            var document = new HTMLDocument(sourcePath);

            // Save using the configured options.
            document.Save(outputPath, saveOptions);

            Console.WriteLine($"Document saved to {outputPath} with max handling depth {handlingOptions.MaxHandlingDepth}.");
        }
    }
}
```

**Co robi ten program:**

1. Ustawia limit głębokości na pięć poziomów dla obsługi zasobów.  
2. Osadza wszystkie dozwolone zasoby bezpośrednio w wyjściowym HTML.  
3. Ładuje `big.html` z określonego katalogu.  
4. Zapisuje przetworzony plik jako `out.html`, respektując limit głębokości.  

Uruchom program, a następnie otwórz `out.html` w dowolnej przeglądarce. Powinieneś zobaczyć stronę renderowaną dokładnie tak jak oryginał, ale bez żadnych żądań sieciowych dla zasobów głębszych niż pięć poziomów.

## Zakończenie

Teraz wiesz, jak **skonfigurować obsługę zasobów HTML** w Aspose.HTML, ograniczyć głębokość zagnieżdżonych zasobów i efektywnie zapisywać dokumenty. Tworząc obiekt `ResourceHandlingOptions`, podłączając go do `HtmlSaveOptions` i używając tych opcji przy wywoływaniu `HTMLDocument.Save`, uzyskujesz pełną kontrolę nad przetwarzaniem zewnętrznych zasobów.

Następnie możesz zbadać:

* **Dostosowywanie trybów zapisywania zasobów** (np. `ResourceSavingMode.External`)  
* **Kompresowanie osadzonych zasobów** w celu zmniejszenia rozmiaru pliku  
* **Przetwarzanie wsadowe wielu plików HTML** z równoległością dla migracji na dużą skalę  

Eksperymentuj z różnymi wartościami `MaxHandlingDepth` i strategiami osadzania, aby znaleźć optymalne rozwiązanie dla wymagań wydajnościowych i rozmiarowych Twojego projektu. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z krok po kroku wyjaśnieniami, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Niestandardowy obsługiwacz zasobów w Aspose HTML – Przewodnik zapisu do strumienia](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Jak ograniczyć głębokość zagnieżdżonych zasobów w Aspose.HTML w Pythonie](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)
- [Utwórz opcje obsługi zasobów i załaduj dokument HTML w Pythonie](/html/english/python/general/create-resource-handling-options-and-load-an-html-document-i/)