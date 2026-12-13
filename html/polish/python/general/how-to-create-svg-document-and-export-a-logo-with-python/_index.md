---
category: general
date: 2026-11-30
description: Dowiedz się, jak stworzyć dokument SVG, ustawić kolor wypełnienia w SVG
  i zapisać plik SVG w Pythonie, aby wyeksportować logo jako SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: pl
lastmod: 2026-11-30
og_description: Utwórz dokument SVG w Pythonie, ustaw kolor wypełnienia SVG i zapisz
  plik SVG, aby wyeksportować logo jako SVG w kilku prostych krokach.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Tworzenie dokumentu SVG w Pythonie – przewodnik krok po kroku
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create SVG document, set fill color SVG, and save SVG
    file in Python to export a logo as SVG.
  headline: How to create SVG document and export a logo with Python
  type: TechArticle
tags:
- SVG
- Python
- graphics
title: Jak stworzyć dokument SVG i wyeksportować logo w Pythonie
url: /pl/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak stworzyć dokument SVG i wyeksportować logo przy użyciu Pythona

Jeśli potrzebujesz **tworzyć dokument SVG** programowo, ten przewodnik pokaże Ci dokładnie, jak to zrobić. Zobaczysz, jak **ustawić kolor wypełnienia SVG**, dodać podstawowe kształty oraz **zapisać plik SVG**, aby **wyeksportować logo jako SVG** do użytku w sieci lub druku.

Generowanie grafiki wektorowej w locie eliminuje potrzebę ręcznych narzędzi projektowych. Po zakończeniu tego tutorialu będziesz mieć wielokrotnego użytku funkcję w Pythonie, która tworzy czyste logo SVG w dowolnym rozmiarze.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* Python 3.8+ zainstalowany  
* Bibliotekę `svgwrite` (`pip install svgwrite`) – lekką bibliotekę do generowania SVG  
* Podstawową znajomość funkcji Pythona i ścieżek plików  

Nie są wymagane dodatkowe zależności systemowe.

## Krok 1: Utwórz dokument SVG przy użyciu svgwrite

Pierwszym krokiem jest utworzenie obiektu `svgwrite.Drawing`. Obiekt ten reprezentuje cały plik SVG i udostępnia metody do dodawania kształtów, tekstu i innych elementów wektorowych.

```python
import svgwrite
from pathlib import Path

def create_svg_document(filename: str, size: tuple[int, int] = (200, 200)) -> svgwrite.Drawing:
    """
    Returns a new SVG document ready for drawing.

    Args:
        filename: Path where the SVG will be saved.
        size: Width and height of the canvas in pixels.

    Returns:
        An svgwrite.Drawing instance.
    """
    # The `profile='tiny'` flag keeps the output lightweight for logos.
    dwg = svgwrite.Drawing(filename=filename, size=size, profile='tiny')
    return dwg
```

*Dlaczego to ważne*: Inicjalizacja dokumentu izoluje kontekst rysowania, co pozwala używać tej samej funkcji dla wielu logo lub ikon bez ponownego definiowania kodu szablonowego.

## Krok 2: Ustaw kolor wypełnienia SVG i dodaj kształty

Logo zazwyczaj składa się z prostych geometrycznych kształtów. Poniżej rysujemy niebieskie koło i biały prostokąt, demonstrując **ustawianie koloru wypełnienia SVG** dla każdego elementu.

```python
def add_logo_elements(dwg: svgwrite.Drawing) -> None:
    """
    Draws a sample logo consisting of a circle and a rectangle.

    The circle uses a custom fill color, while the rectangle uses the default (none).
    """
    # Center the circle in the canvas
    circle = dwg.circle(center=('50%', '50%'), r=60)
    # set fill color SVG – blue with 80% opacity
    circle.fill(color='#1E90FF', opacity=0.8)
    dwg.add(circle)

    # Add a white rectangle on top of the circle
    rect = dwg.rect(insert=('30%', '30%'), size=('40%', '40%'))
    rect.fill(color='white')
    dwg.add(rect)
```

*Dlaczego to ważne*: Jawne ustawienie koloru wypełnienia zapewnia spójne renderowanie w przeglądarkach i edytorach wektorowych. Metoda `fill` przyjmuje dowolny ciąg znaków CSS, co pozwala precyzyjnie dopasować paletę marki.

## Krok 3: Zapisz plik SVG na dysku

Po zbudowaniu grafiki musisz **zapisać plik SVG**, aby mógł być używany przez przeglądarki, narzędzia projektowe lub potoki CI.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

Metoda `svgwrite.Drawing.save()` zapisuje plik `.svg` zakodowany w UTF‑8. Ponieważ nazwa pliku została podana przy tworzeniu dokumentu, miejsce wyjściowe jest deterministyczne.

## Pełny przykład: Eksport logo jako SVG

Połączenie wszystkich elementów daje jedną wywoływalną funkcję, która **eksportuje logo jako SVG** jednym wierszem kodu.

```python
def export_logo_as_svg(output_dir: Path, filename: str = "logo.svg") -> Path:
    """
    Generates a simple logo and saves it as an SVG file.

    Returns the path to the created file.
    """
    output_path = output_dir / filename
    dwg = create_svg_document(str(output_path))
    add_logo_elements(dwg)
    save_svg(dwg)
    return output_path

# ------------------------------------------------------------------
# Usage example
if __name__ == "__main__":
    # Choose a directory where you have write permission
    target_dir = Path.cwd() / "generated_svgs"
    target_dir.mkdir(parents=True, exist_ok=True)

    svg_path = export_logo_as_svg(target_dir)
    print(f"✅ SVG logo created at: {svg_path.resolve()}")
```

### Oczekiwany wynik

Uruchomienie skryptu tworzy plik `generated_svgs/logo.svg` o zawartości podobnej do:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Otwarcie pliku w przeglądarce wyświetla niebieskie koło z białym kwadratem nałożonym na nie — dokładnie takie logo, jakie zostało zakodowane.

![Diagram pokazujący utworzony dokument SVG z logo](logo-preview.svg){alt="Diagram pokazujący utworzony dokument SVG z logo"}

## Typowe warianty i przypadki brzegowe

| Sytuacja | Jak dostosować kod |
|-----------|-----------------------|
| **Inny rozmiar płótna** | Przekaż własną krotkę `size` do `create_svg_document`, np. `(400, 400)`. |
| **Wiele kolorów** | Wywołaj `element.fill(color='…')` dla każdego kształtu; możesz także używać gradientów poprzez `svgwrite.gradients`. |
| **Przezroczyste tło** | Pomiń `fill` na głównym elemencie `<svg>`; domyślnie jest przezroczyste. |
| **Osadzanie tekstu** | Użyj `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Generowanie wsadowe** | Iteruj po liście nazw plików i wywołuj `export_logo_as_svg` dla każdego, ponownie wykorzystując tę samą logikę rysowania. |

**Wskazówka:** Przy generowaniu wielu SVG w potoku CI, ustaw `profile='tiny'`, aby utrzymać rozmiar pliku poniżej 5 KB, co przyspiesza dalsze przetwarzanie.

## Zakończenie

Teraz wiesz, jak **tworzyć dokument SVG**, **ustawiać kolor wypełnienia SVG** i **zapisywać plik SVG**, aby **eksportować logo jako SVG** przy użyciu biblioteki `svgwrite` w Pythonie. Pełne rozwiązanie jest zamknięte w wielokrotnie używalnych funkcjach, co ułatwia integrację z usługami webowymi, skryptami budującymi lub aplikacjami desktopowymi.

Następnie możesz zbadać:

* Dodawanie **jak generować animacje SVG** przy użyciu elementów `<animate>`  
* Konwertowanie SVG na PNG w locie przy pomocy `cairosvg`  
* Osadzanie wygenerowanego SVG bezpośrednio w szablonach HTML dla dynamicznego brandingu  

Śmiało eksperymentuj z różnymi kształtami, kolorami i rozmiarami — grafika wektorowa daje nieskończoną skalowalność bez utraty jakości. Powodzenia w kodowaniu!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz wyjaśnienia krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Utwórz dokument SVG – Dodaj koło i zapisz jako SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Utwórz dokument SVG w Pythonie – Przewodnik konwersji SVG do PNG](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Wczytaj plik SVG w Pythonie – Kompletny przewodnik po eksporcie, osadzaniu i konwersji](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}