---
category: general
date: 2026-12-19
description: Dowiedz się, jak ograniczyć głębokość przy konwertowaniu HTML przy użyciu
  Aspose.HTML w Pythonie. Ten przewodnik pokazuje, jak konfigurować ResourceHandlingOptions
  dla bezpiecznych konwersji.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to limit depth
- resource handling options
- Aspose.HTML Python
- max handling depth
- save options configuration
language: pl
lastmod: 2026-12-19
og_description: Jak ograniczyć głębokość przy konwertowaniu HTML przy użyciu Aspose.HTML
  w Pythonie. Skonfiguruj ResourceHandlingOptions, aby kontrolować przetwarzanie zagnieżdżonych
  zasobów.
og_image_alt: Screenshot showing Python code that limits depth for resource handling
og_title: Jak ograniczyć głębokość obsługi zasobów przy użyciu Aspose.HTML w Pythonie
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to limit depth when converting HTML using Aspose.HTML in
    Python. This guide shows configuring ResourceHandlingOptions for safe conversions.
  headline: How to limit depth for resource handling with Aspose.HTML in Python
  type: TechArticle
- description: Learn how to limit depth when converting HTML using Aspose.HTML in
    Python. This guide shows configuring ResourceHandlingOptions for safe conversions.
  name: How to limit depth for resource handling with Aspose.HTML in Python
  steps:
  - name: Import the required classes
    text: '```python from aspose.html import HTMLDocument from aspose.html import
      PdfSaveOptions from aspose.html import ResourceHandlingOptions ```'
  - name: Create and configure ResourceHandlingOptions
    text: '```python # Create an instance of the options resource_opts = ResourceHandlingOptions()'
  - name: Attach the options to your save options
    text: '```python # Set up PDF save options save_opts = PdfSaveOptions()'
  - name: Load the HTML document and perform the conversion
    text: '```python def convert_html_to_pdf(input_path: str, output_path: str, max_depth:
      int = 5) -> None: """ Convert an HTML file to PDF while limiting resource handling
      depth. """ # Load the HTML file doc = HTMLDocument(input_path)'
  - name: Verify the result
    text: 'Open the generated PDF and confirm that:'
  - name: Edge cases and best‑practice tips
    text: '| Situation | Recommended setting | |-----------|----------------------|
      | Document contains no external resources | Set `max_handling_depth` to `0`
      to skip resource handling entirely. | | Depth value is negative | Aspose.HTML
      raises `ArgumentException`. Validate user input before passing it to the '
  type: HowTo
tags:
- Aspose.HTML
- Python
- HTML conversion
- Resource handling
title: Jak ograniczyć głębokość obsługi zasobów w Aspose.HTML w Pythonie
url: /pl/python/general/how-to-limit-depth-for-resource-handling-with-aspose-html-in/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak ograniczyć głębokość obsługi zasobów przy użyciu Aspose.HTML w Pythonie

Jeśli potrzebujesz **jak ograniczyć głębokość** podczas konwertowania dokumentów HTML, ten przewodnik zapewnia gotowe do uruchomienia rozwiązanie. Konfigurując `ResourceHandlingOptions` kontrolujesz, ile zagnieżdżonych zasobów przetwarza Aspose.HTML, co zapobiega niekontrolowanej rekurencji i zmniejsza obciążenie pamięci.

Poniższy przykład obejmuje pełną konwersję od HTML do PDF, demonstruje klasę **resource handling options** oraz wyjaśnia, dlaczego ustawienie **max handling depth** ma znaczenie w rzeczywistych projektach.

## Czego będziesz potrzebować

- Python 3.8 lub nowszy  
- Aspose.HTML dla Pythona poprzez `pip install aspose-html`  
- Plik HTML odwołujący się do zewnętrznych zasobów (obrazki, CSS, iframe’y itp.)

Nie są wymagane dodatkowe biblioteki.

## Jak ograniczyć głębokość przy konwertowaniu HTML przy użyciu Aspose.HTML

Poniższe kroki przeprowadzą Cię przez cały proces. Każdy krok zawiera fragment kodu, krótkie wyjaśnienie oraz wskazówkę, która pomaga uniknąć typowych pułapek.

### Krok 1: Importuj wymagane klasy

```python
from aspose.html import HTMLDocument
from aspose.html import PdfSaveOptions
from aspose.html import ResourceHandlingOptions
```

`HTMLDocument` ładuje plik źródłowy, `PdfSaveOptions` instruuje Aspose.HTML, aby wygenerował PDF, a `ResourceHandlingOptions` to miejsce, w którym ustawiasz limit głębokości.

### Krok 2: Utwórz i skonfiguruj ResourceHandlingOptions

```python
# Create an instance of the options
resource_opts = ResourceHandlingOptions()

# Limit the depth of nested resource handling (e.g., stop after 5 levels)
resource_opts.max_handling_depth = 5
```

`max_handling_depth` określa, ile poziomów zagnieżdżonych zasobów Aspose.HTML podąża. Głębokość 5 działa dla większości stron internetowych; zwiększaj ją tylko wtedy, gdy wiesz, że dokument zawiera głębsze zagnieżdżenie.

**Dlaczego to ważne** – Bez limitu strona, która osadza iframe ładujący inną stronę zawierającą kolejny iframe, może spowodować nieskończoną pętlę, wyczerpać pamięć i spowodować awarię konwersji.

### Krok 3: Dołącz opcje do opcji zapisu

```python
# Set up PDF save options
save_opts = PdfSaveOptions()

# Pass the configured options to the save options you use for conversion
save_opts.resource_handling_options = resource_opts
```

Konfiguracja **save options** łączy limit głębokości z procesem konwersji. Jeśli pominiesz ten krok, Aspose.HTML użyje domyślnej nieograniczonej głębokości, co podważa cel ograniczania głębokości.

### Krok 4: Załaduj dokument HTML i wykonaj konwersję

```python
def convert_html_to_pdf(input_path: str, output_path: str, max_depth: int = 5) -> None:
    """
    Convert an HTML file to PDF while limiting resource handling depth.
    """
    # Load the HTML file
    doc = HTMLDocument(input_path)

    # Apply the depth limit
    resource_opts = ResourceHandlingOptions()
    resource_opts.max_handling_depth = max_depth

    # Configure save options
    save_opts = PdfSaveOptions()
    save_opts.resource_handling_options = resource_opts

    # Save the result as PDF
    doc.save(output_path, save_opts)


if __name__ == "__main__":
    # Example usage – change the paths to match your environment
    convert_html_to_pdf("sample.html", "sample.pdf", max_depth=5)
```

Uruchomienie tego skryptu tworzy `sample.pdf` w tym samym folderze. Konwersja respektuje ustawione **max handling depth**, pomijając wszystkie zasoby przekraczające limit.

### Krok 5: Zweryfikuj wynik

Otwórz wygenerowany PDF i potwierdź, że:

- Obrazki, CSS i skrypty znajdujące się w pięciu poziomach zagnieżdżenia wyświetlają się poprawnie.  
- Zasoby głębiej niż pięć poziomów są pomijane bez podnoszenia wyjątku.

Jeśli zauważysz brakujące zasoby, które chciałeś zachować, zwiększ wartość głębokości i ponownie uruchom skrypt.

![Kod Pythona ograniczający głębokość obsługi zasobów](placeholder.png "jak ograniczyć głębokość obsługi zasobów przy użyciu Aspose.HTML w Pythonie")

*Tekst alternatywny obrazu: jak ograniczyć głębokość obsługi zasobów przy użyciu Aspose.HTML w Pythonie*

## Dlaczego warto ograniczać głębokość w pipeline'ach produkcyjnych

- **Performance** – Mniej wywołań sieciowych i mniejsze zużycie pamięci przyspieszają konwersje wsadowe.  
- **Security** – Zapobiega przypadkowemu pobieraniu zewnętrznych treści, które mogą zawierać złośliwy kod.  
- **Predictability** – Gwarantuje, że każda konwersja zakończy się w określonym przedziale czasu, co jest kluczowe w środowiskach serverless lub CI.

### Przypadki brzegowe i wskazówki najlepszych praktyk

| Situation | Recommended setting |
|-----------|----------------------|
| Dokument nie zawiera zewnętrznych zasobów | Ustaw `max_handling_depth` na `0`, aby całkowicie pominąć obsługę zasobów. |
| Wartość głębokości jest ujemna | Aspose.HTML zgłasza `ArgumentException`. Zweryfikuj dane wejściowe użytkownika przed przekazaniem ich do API. |
| Bardzo głębokie zagnieżdżenie (np. portale dokumentacyjne) | Rozpocznij od `max_handling_depth = 10` i profiluj zużycie pamięci; zmniejsz wartość, jeśli napotkasz limity. |
| Potrzebujesz debugować, które zasoby zostały pominięte | Włącz logowanie w `ResourceHandlingOptions`, ustawiając `resource_opts.enable_logging = True` (dostępne w nowszych wersjach SDK). |

## Podsumowanie

Teraz wiesz **jak ograniczyć głębokość** obsługi zasobów przy konwertowaniu HTML przy użyciu Aspose.HTML w Pythonie. Tworząc instancję `ResourceHandlingOptions`, ustawiając `max_handling_depth` i dołączając ją do `PdfSaveOptions`, uzyskasz precyzyjną kontrolę nad przetwarzaniem zagnieżdżonych zasobów.

## Kolejne kroki

- Eksperymentuj z różnymi wartościami głębokości na złożonych stronach wykorzystujących zagnieżdżone iframe’y.  
- Połącz limit głębokości z **resource handling options**, takimi jak `max_resource_size`, aby jeszcze bardziej ograniczyć zużycie zasobów.  
- Zbadaj inne formaty zapisu (np. DOCX, PNG), zamieniając `PdfSaveOptions` na odpowiednią klasę, jednocześnie ponownie używając tej samej logiki ograniczania głębokości.

Śmiało dostosuj skrypt do przetwarzania wsadowego lub zintegrować go z usługą internetową oferującą konwersję HTML‑do‑PDF w locie. Ograniczanie głębokości zapewnia, że Twoja usługa jest niezawodna, szybka i bezpieczna.

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak ustawić max_handling_depth w Aspose.HTML Python – Kompletny przewodnik](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [Jak ograniczyć zasoby przy konwertowaniu HTML do PDF w Pythonie](/html/english/python/general/how-to-limit-resources-when-converting-html-to-pdf-in-python/)
- [Jak zapisać HTML z kontrolowaną głębokością – Przewodnik Python krok po kroku](/html/english/python/general/how-to-save-html-with-controlled-depth-step-by-step-python-g/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}