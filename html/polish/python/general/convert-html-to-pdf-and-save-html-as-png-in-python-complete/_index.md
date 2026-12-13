---
category: general
date: 2026-11-30
description: Konwertuj HTML na PDF przy użyciu Pythona za pomocą prostego skryptu.
  Dowiedz się także, jak zapisać HTML jako PNG i szybko wygenerować PDF z HTML.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: pl
lastmod: 2026-11-30
og_description: Konwertuj HTML na PDF przy użyciu Pythona i także zapisz HTML jako
  PNG. Skorzystaj z tego krok po kroku poradnika, aby szybko generować pliki PDF i
  obrazy z HTML.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Konwertuj HTML na PDF i zapisz HTML jako PNG – przewodnik Pythona
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Convert HTML to PDF using Python with a simple script. Also learn how
    to save HTML as PNG and generate PDF from HTML quickly.
  headline: Convert HTML to PDF and save HTML as PNG in Python – complete guide
  type: TechArticle
tags:
- html conversion
- pdf generation
- image generation
title: Konwertuj HTML do PDF i zapisz HTML jako PNG w Pythonie – kompletny przewodnik
url: /pl/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Konwertuj HTML do PDF i zapisz HTML jako PNG w Pythonie – kompletny przewodnik

Jeśli potrzebujesz **konwertować HTML do PDF** w locie, ten tutorial pokazuje gotowy do uruchomienia skrypt w Pythonie, który robi dokładnie to. Dodatkowo zobaczysz, jak **zapisać HTML jako PNG**, aby wygenerować obraz z tego samego pliku źródłowego bez opuszczania swojego kodu.

Przejdziesz przez instalację lekkiego wrappera, konfigurację podstawowego silnika oraz napisanie kilku linii kodu obsługujących zarówno wyjście PDF, jak i PNG. Po zakończeniu będziesz w stanie **generować PDF z HTML** oraz **generować obraz z HTML** jednym wywołaniem funkcji.

## Prerequisites

- Zainstalowany Python 3.8 lub nowszy
- Podstawowa znajomość wiersza poleceń
- Plik HTML, który chcesz przekonwertować (np. `report.html`)

Żadne zewnętrzne usługi nie są wymagane; wszystko działa lokalnie.

## Step 1: Install the required libraries

Użyjemy **pdfkit** do wyjścia PDF i **imgkit** do wyjścia PNG. Oba są cienkimi wrapperami Pythona wokół binarek `wkhtmltopdf`/`wkhtmltoimage`, które renderują HTML przy użyciu silnika WebKit.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Dlaczego te narzędzia?**  
> `wkhtmltopdf` i `wkhtmltoimage` generują wyniki piksel‑perfekcyjne, ponieważ renderują stronę dokładnie tak, jak przeglądarka. Obsługują również CSS, JavaScript i nowoczesne funkcje HTML5, co czyni je niezawodnymi w środowiskach produkcyjnych.

## Step 2: Verify the binary locations

Wrappery muszą wiedzieć, gdzie znajdują się wykonywalne pliki `wkhtmltopdf` i `wkhtmltoimage`. Na większości systemów instalatory umieszczają je w `PATH`, ale możesz także podać explicite ścieżkę.

```python
import pdfkit
import imgkit
import os

# Detect the platform‑specific binary locations
if os.name == "nt":  # Windows
    WKHTMLTOPDF_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe"
    WKHTMLTOIMAGE_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltoimage.exe"
else:  # macOS / Linux
    WKHTMLTOPDF_PATH = "/usr/local/bin/wkhtmltopdf"
    WKHTMLTOIMAGE_PATH = "/usr/local/bin/wkhtmltoimage"

# Create configuration objects for pdfkit and imgkit
pdf_config = pdfkit.configuration(wkhtmltopdf=WKHTMLTOPDF_PATH)
img_config = imgkit.config(wkhtmltoimage=WKHTMLTOIMAGE_PATH)
```

> **Wskazówka:** Jeśli binarki są już w twoim `PATH`, możesz pominąć explicite ścieżkę i po prostu użyć `pdfkit.configuration()` bez argumentów.

## Step 3: Write a reusable conversion function

Poniżej znajduje się kompaktowa funkcja, która przyjmuje ścieżkę do pliku HTML i generuje zarówno PDF, jak i PNG. Demonstracja **zapisz HTML jako PDF** i **zapisz HTML jako PNG** w jednym wywołaniu.

```python
def convert_html(input_html: str, output_pdf: str, output_png: str) -> None:
    """
    Convert an HTML document to PDF and PNG.

    Args:
        input_html: Path to the source HTML file.
        output_pdf: Desired path for the generated PDF.
        output_png: Desired path for the generated PNG image.

    Raises:
        FileNotFoundError: If ``input_html`` does not exist.
        RuntimeError: If the conversion tools return a non‑zero exit code.
    """
    if not os.path.isfile(input_html):
        raise FileNotFoundError(f"HTML source not found: {input_html}")

    # 1️⃣ Save HTML as PDF
    pdf_options = {
        "enable-local-file-access": None,  # allow loading local CSS/JS
        "quiet": ""                         # suppress console output
    }
    try:
        pdfkit.from_file(input_html, output_pdf, options=pdf_options, configuration=pdf_config)
        print(f"✅ PDF saved to {output_pdf}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PDF: {e}")

    # 2️⃣ Save HTML as PNG
    png_options = {
        "format": "png",
        "quality": "100",
        "enable-local-file-access": None,
        "quiet": ""
    }
    try:
        imgkit.from_file(input_html, output_png, options=png_options, config=img_config)
        print(f"✅ PNG saved to {output_png}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PNG: {e}")
```

### Wyjaśnienie kluczowych części

- **Sprawdzenie istnienia pliku** – zapobiega cichej awarii, gdy ścieżka do HTML jest nieprawidłowa.
- `enable-local-file-access` – wymagane, gdy Twój HTML odwołuje się do lokalnych CSS lub obrazów.
- **Oddzielne słowniki opcji** – dają precyzyjną kontrolę nad generowaniem PDF vs. PNG.
- **Obsługa wyjątków** – wyświetla czytelne komunikaty o błędach, co jest niezbędne przy debugowaniu w pipeline'ach CI.

## Step 4: Run the conversion script

Utwórz mały skrypt sterujący (lub uruchom interaktywnie), który wskazuje na Twój plik HTML oraz żądane miejsca wyjściowe.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Gdy uruchomisz skrypt:

```bash
python convert_html.py
```

powinieneś zobaczyć:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Oba pliki pojawią się w określonym katalogu, gotowe do dalszego przetwarzania (np. załączniki e‑mail, archiwizacja, lub serwowanie w sieci).

## Step 5: Verify the output (optional)

Możesz szybko potwierdzić wyniki kilkoma sprawdzeniami w Pythonie:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Rozmiar różny od zera wskazuje na udaną konwersję. Otwórz PDF w dowolnym przeglądarce i PNG w edytorze obrazów, aby upewnić się, że układ odpowiada oryginalnemu HTML.

## Edge Cases & Common Pitfalls

| Situation                               | Solution                                                                                     |
|---------------------------------------- |----------------------------------------------------------------------------------------------|
| HTML używa względnych URL‑ów do zasobów      | Uruchom skrypt z katalogu zawierającego HTML lub ustaw `base_url` w opcjach.               |
| Duże strony powodują skoki pamięci         | Dodaj opcje `--javascript-delay` lub `--zoom`, aby kontrolować renderowanie.                |
| Brak czcionek na serwerze                 | Zainstaluj wymagane pakiety czcionek lub osadź czcionki internetowe poprzez `<link>` w HTML.|
| Konwersja nie powiodła się z komunikatem „exit status 1”   | Upewnij się, że `enable-local-file-access` jest ustawione; sprawdź także, czy binarki wkhtml są wykonywalne. |

## Pro tip: Batch conversion

Jeśli potrzebujesz **generować PDF z HTML** dla dziesiątek plików, otocz wywołanie `convert_html` pętlą:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Ten wzorzec skaluje się do tysięcy dokumentów przy minimalnych zmianach kodu.

## Conclusion

Masz teraz niezawodną, wieloplatformową metodę do **konwertowania HTML do PDF** i **zapisywania HTML jako PNG** przy użyciu Pythona. Jedna funkcja `convert_html` demonstruje zarówno **zapisz HTML jako PDF**, jak i **zapisz HTML jako PNG**, a otaczająca konfiguracja wyjaśnia **generowanie PDF z HTML** oraz **generowanie obrazu z HTML** w sposób jasny i powtarzalny.

Od tego miejsca możesz zgłębiać zaawansowane tematy, takie jak:

- Dodawanie nagłówków/stopki do PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Renderowanie stron z wykresami sterowanymi JavaScript (`pdf_options["javascript-delay"]`)
- Równoległe przetwarzanie zadań wsadowych przy użyciu `concurrent.futures`

Śmiało eksperymentuj z różnymi opcjami, osadzaj własny CSS lub integruj skrypt z usługą webową przyjmującą ładunki HTML

## What Should You Learn Next?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Konwertuj HTML do PDF w Pythonie – Kompletny przewodnik krok po kroku](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [Jak zapisać HTML jako PDF w Pythonie przy użyciu Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [Jak konwertować HTML do PDF w Pythonie przy użyciu Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}