---
category: general
date: 2026-12-22
description: Utwórz PNG z HTML przy użyciu C# i GroupDocs.Viewer. Dowiedz się, jak
  renderować HTML do PNG, konwertować HTML na PNG i zapisywać HTML jako PNG w kilku
  linijkach kodu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: pl
lastmod: 2026-12-22
og_description: Utwórz PNG z HTML w C#. Ten tutorial pokazuje, jak renderować HTML
  do PNG, konwertować HTML na PNG oraz efektywnie zapisywać HTML jako PNG.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Tworzenie PNG z HTML w C# – szybki przewodnik krok po kroku
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render
    HTML to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
  headline: How to create PNG from HTML with C# and GroupDocs.Viewer
  type: TechArticle
- description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render
    HTML to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
  name: How to create PNG from HTML with C# and GroupDocs.Viewer
  steps:
  - name: Why these namespaces?
    text: '* `GroupDocs.Viewer` provides the `Viewer` class that parses HTML and other
      document types. * `GroupDocs.Viewer.Options` contains `ImageOptions`, which
      control how the PNG is generated (size, resolution, etc.).'
  - name: Initialize the viewer
    text: '```csharp var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath)
      }; using (var viewer = new Viewer(htmlPath, loadOptions)) ```'
  - name: Configure image rendering options
    text: '```csharp var options = new ImageOptions { // Width, Height, and Resolution
      can be set here. }; ```'
  - name: Render and save the PNG
    text: '```csharp using (var outStream = new FileStream(pngPath, FileMode.Create))
      { viewer.View(options, outStream); } ```'
  - name: What to explore next
    text: '* **Render HTML to JPEG** – change the output extension to `.jpeg` and
      adjust compression settings via `options.JpegQuality`. * **Batch conversion**
      – iterate over a directory of HTML files and call `ConvertHtmlToPng` for each
      file. * **ASP.NET Core endpoint** – return the PNG stream directly from a'
  type: HowTo
tags:
- C#
- GroupDocs.Viewer
- Image conversion
title: Jak utworzyć PNG z HTML przy użyciu C# i GroupDocs.Viewer
url: /pl/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak utworzyć PNG z HTML przy użyciu C# i GroupDocs.Viewer

Jeśli potrzebujesz **utworzyć PNG z HTML** w aplikacji .NET, ten przewodnik poprowadzi Cię krok po kroku. Zobaczysz, jak renderować HTML do PNG, konwertować HTML na PNG i zapisywać HTML jako PNG przy użyciu kilku linijek kodu C#.

Renderowanie HTML jako obrazu jest przydatne, gdy chcesz generować miniatury, osadzać treści internetowe w raportach lub archiwizować strony jako statyczne wizualizacje. Poniższy przykład wykorzystuje oficjalną bibliotekę GroupDocs.Viewer dla .NET, więc kod opiera się wyłącznie na rzeczywistych wywołaniach API.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* .NET 6.0 SDK lub nowszy zainstalowany  
* IDE kompatybilne z C# (Visual Studio, Rider, VS Code itp.)  
* Ważną licencję GroupDocs.Viewer dla .NET (bezpłatna wersja próbna działa do testów)  
* Plik HTML (`styled.html`), który chcesz przekonwertować  

## Krok 1: Zainstaluj pakiet NuGet GroupDocs.Viewer

Otwórz terminal w folderze projektu i uruchom:

```bash
dotnet add package GroupDocs.Viewer
```

Pakiet dodaje klasę `Viewer` oraz typ `ImageOptions`, które są potrzebne do **renderowania HTML do PNG**.

## Krok 2: Skonfiguruj projekt i zaimportuj przestrzenie nazw

Utwórz nową aplikację konsolową lub dodaj poniższy kod do istniejącego projektu:

```csharp
using System;
using System.IO;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

namespace HtmlToPngDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Convert the HTML file to a PNG image
            ConvertHtmlToPng(
                htmlPath: @"C:\Temp\styled.html",
                pngPath:  @"C:\Temp\styled.png");
        }

        /// <summary>
        /// Renders a local HTML file to a PNG image using GroupDocs.Viewer.
        /// </summary>
        private static void ConvertHtmlToPng(string htmlPath, string pngPath)
        {
            // Initialize the viewer with the HTML document.
            // The optional LoadOptions lets you set a base directory for external resources.
            var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
            using (var viewer = new Viewer(htmlPath, loadOptions))
            {
                // Configure image rendering options.
                var options = new ImageOptions
                {
                    // The output format is inferred from the file extension (.png).
                    // You can also set Width, Height, or Resolution for custom sizing.
                    // Example: options.Width = 1024;
                    // Example: options.Resolution = 300;
                };

                // Render the whole document to a PNG file.
                using (var outStream = new FileStream(pngPath, FileMode.Create))
                {
                    // The View method writes the rendered image to the provided stream.
                    viewer.View(options, outStream);
                }
            }
        }
    }
}
```

### Dlaczego te przestrzenie nazw?

* `GroupDocs.Viewer` udostępnia klasę `Viewer`, która analizuje HTML i inne typy dokumentów.  
* `GroupDocs.Viewer.Options` zawiera `ImageOptions`, które kontrolują sposób generowania PNG (rozmiar, rozdzielczość itp.).  

## Krok 3: Wyjaśnienie poszczególnych części kodu

### Inicjalizacja viewer’a

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*Konstruktor `Viewer` odczytuje plik HTML i buduje wewnętrzną reprezentację gotową do renderowania.*  
`LoadOptions.BasePath` informuje viewer, gdzie szukać powiązanych plików CSS, obrazów lub czcionek, zapobiegając błędom „resource not found”.

### Konfiguracja opcji renderowania obrazu

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` nie udostępnia właściwości `FontStyle`, ponieważ viewer automatycznie respektuje znaczniki `<b>`, `<i>` oraz deklaracje CSS `font-weight`/`font-style` występujące w źródłowym HTML. Nadal możesz kontrolować rozmiar wyjścia i DPI, co jest przydatne przy tworzeniu miniatur o wysokiej rozdzielczości.

### Renderowanie i zapis PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

Metoda `View` zapisuje wyrenderowany obraz bezpośrednio do podanego `Stream`. Rozszerzenie pliku (`.png`) określa format obrazu, więc możesz przełączyć się na `.jpeg`, zmieniając jedynie ścieżkę wyjściową.

## Krok 4: Uruchom program i zweryfikuj wynik

1. Zbuduj projekt: `dotnet build`  
2. Uruchom go: `dotnet run`  

Po zakończeniu programu otwórz `C:\Temp\styled.png`. Powinieneś zobaczyć wierne odwzorowanie `styled.html`.

![HTML rendered as PNG](rendered-html.png "Result of rendering styled.html to PNG")

*Tekst alternatywny obrazu powyżej: „HTML renderowany jako PNG przy użyciu GroupDocs.Viewer w C#”*  

## Typowe wariacje i przypadki brzegowe

| Sytuacja | Jak sobie radzić |
|-----------|-----------------|
| **Duże pliki HTML** | Iteruj po `viewer.PageCount` i wywołuj `viewer.View(options, stream)` dla każdej strony, aby wygenerować wiele plików PNG. |
| **Zewnętrzne zasoby (CSS, obrazy)** | Ustaw `LoadOptions.BasePath` na folder zawierający te zasoby (tak jak w kodzie). |
| **Wymagane przezroczyste tło** | Dodaj `options.BackgroundColor = System.Drawing.Color.Transparent;` – PNG obsługuje przezroczystość. |
| **Inne DPI** | Ustaw `options.Resolution = 300;` dla wyjścia w jakości druku. |
| **Tylko część strony** | Skorzystaj z `options.CropArea`, aby określić prostokąt, który ma zostać przechwycony. |

**Pro tip:** Przy konwertowaniu wielu plików HTML w partii, ponownie używaj jednej instancji `Viewer` na plik i niezwłocznie ją zwalniaj. To zmniejsza obciążenie pamięci w długotrwale działających usługach.

## Krok 5: Zwolnienie zasobów (opcjonalnie)

Klasa `Viewer` implementuje `IDisposable`. Umieszczenie jej w bloku `using`, jak pokazano wyżej, zapewnia zwolnienie niezarządzanych zasobów (biblioteki natywne, uchwyty plików) natychmiast po zakończeniu konwersji.

Jeśli wolisz jawne zwolnienie, możesz napisać:

```csharp
var viewer = new Viewer(htmlPath, loadOptions);
try
{
    viewer.View(options, outStream);
}
finally
{
    viewer.Dispose();
}
```

## Podsumowanie

Teraz wiesz, jak **utworzyć PNG z HTML** przy użyciu C# i GroupDocs.Viewer. Pełne rozwiązanie wczytuje plik HTML, konfiguruje opcje renderowania obrazu i zapisuje wynik jako plik PNG — wszystko w kilku zwięzłych linijkach kodu.

### Co warto zbadać dalej

* **Renderowanie HTML do JPEG** – zmień rozszerzenie wyjściowe na `.jpeg` i dostosuj ustawienia kompresji poprzez `options.JpegQuality`.  
* **Konwersja wsadowa** – iteruj po katalogu z plikami HTML i wywołuj `ConvertHtmlToPng` dla każdego z nich.  
* **Endpoint ASP.NET Core** – zwracaj strumień PNG bezpośrednio z akcji kontrolera, aby renderować w locie.  

Śmiało eksperymentuj z opcjami renderowania, aby dopasować je do wizualnych wymagań Twojego projektu. Powodzenia w kodowaniu!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki dotyczą ściśle powiązanych tematów, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz wyjaśnienia krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Create HTML Document C# – Render HTML to PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Create HTML Document C# – Render to PNG with High‑Quality Output](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Render HTML to PNG and Save to ZIP with C# – Complete Guide](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}