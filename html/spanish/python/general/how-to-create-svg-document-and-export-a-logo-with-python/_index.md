---
category: general
date: 2026-11-30
description: Aprende cómo crear un documento SVG, establecer el color de relleno en
  SVG y guardar el archivo SVG en Python para exportar un logotipo como SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: es
lastmod: 2026-11-30
og_description: Crea un documento SVG con Python, establece el color de relleno del
  SVG y guarda el archivo SVG para exportar el logotipo como SVG en unos pocos pasos
  fáciles.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Crear documento SVG en Python – guía paso a paso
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
title: Cómo crear un documento SVG y exportar un logotipo con Python
url: /es/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo crear un documento SVG y exportar un logotipo con Python

Si necesitas **crear un documento SVG** de forma programática, esta guía te muestra exactamente cómo. Verás cómo **establecer el color de relleno SVG**, añadir formas básicas y **guardar el archivo SVG** para que puedas **exportar el logotipo como SVG** para uso web o impresión.

Generar gráficos vectoriales al vuelo elimina la necesidad de herramientas de diseño manuales. Al final de este tutorial tendrás una función reutilizable en Python que produce un logotipo SVG limpio en cualquier tamaño que elijas.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* Python 3.8+ instalado  
* La biblioteca `svgwrite` (`pip install svgwrite`) – una biblioteca ligera para generación de SVG  
* Familiaridad básica con funciones de Python y rutas de archivos  

No se requieren dependencias del sistema adicionales.

## Paso 1: Crear documento SVG con svgwrite

El primer paso es instanciar un objeto `svgwrite.Drawing`. Este objeto representa todo el archivo SVG y te brinda métodos para añadir formas, texto y otros elementos vectoriales.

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

*Por qué es importante*: Inicializar el documento aísla el contexto de dibujo, permitiéndote reutilizar la misma función para varios logotipos o íconos sin redefinir código repetitivo.

## Paso 2: Establecer color de relleno SVG y añadir formas

Un logotipo suele consistir en formas geométricas simples. A continuación dibujamos un círculo azul y un rectángulo blanco, demostrando **establecer color de relleno SVG** para cada elemento.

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

*Por qué es importante*: Definir explícitamente el color de relleno garantiza una renderización consistente en navegadores y editores vectoriales. El método `fill` acepta cualquier cadena de color CSS, permitiéndote coincidir con las paletas de marca con precisión.

## Paso 3: Guardar archivo SVG en disco

Después de construir el gráfico, necesitas **guardar el archivo SVG** para que pueda ser usado por navegadores, herramientas de diseño o pipelines de CI.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

El método `svgwrite.Drawing.save()` escribe un archivo `.svg` codificado en UTF‑8. Como el nombre del archivo se suministró al crear el documento, la ubicación de salida es determinista.

## Ejemplo completo: Exportar logotipo como SVG

Unir todas las piezas te brinda una rutina única que **exporta el logotipo como SVG** con una sola línea de código.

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

### Salida esperada

Ejecutar el script produce un archivo `generated_svgs/logo.svg` con contenido similar a:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Abrir el archivo en un navegador muestra un círculo azul con un cuadrado blanco superpuesto—exactamente el logotipo que programamos.

![Diagrama que muestra un documento SVG creado con un logotipo](logo-preview.svg){alt="Diagrama que muestra un documento SVG creado con un logotipo"}

## Variaciones comunes y casos límite

| Situación | Cómo adaptar el código |
|-----------|------------------------|
| **Tamaño de lienzo diferente** | Pasa una tupla `size` personalizada a `create_svg_document`, por ejemplo, `(400, 400)`. |
| **Múltiples colores** | Llama a `element.fill(color='…')` para cada forma; también puedes usar degradados mediante `svgwrite.gradients`. |
| **Fondo transparente** | Omite cualquier `fill` en el elemento raíz `<svg>`; el valor predeterminado es transparente. |
| **Incorporar texto** | Usa `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Generación por lotes** | Recorre una lista de nombres de archivo y llama a `export_logo_as_svg` para cada uno, reutilizando la misma lógica de dibujo. |

**Consejo profesional:** Al generar muchos SVGs en una pipeline de CI, establece `profile='tiny'` para mantener el tamaño del archivo por debajo de 5 KB, lo que acelera el procesamiento posterior.

## Conclusión

Ahora sabes cómo **crear un documento SVG**, **establecer color de relleno SVG** y **guardar el archivo SVG** para **exportar el logotipo como SVG** usando la biblioteca `svgwrite` de Python. La solución completa está encapsulada en funciones reutilizables, lo que facilita su integración en servicios web, scripts de compilación automatizados o utilidades de escritorio.

A continuación, podrías explorar:

* Añadir **cómo generar animaciones SVG** con elementos `<animate>`  
* Convertir el SVG a PNG al vuelo usando `cairosvg`  
* Incrustar el SVG generado directamente en plantillas HTML para branding dinámico  

Siéntete libre de experimentar con diferentes formas, colores y tamaños—los gráficos vectoriales te brindan escalabilidad infinita sin pérdida de calidad. ¡Feliz programación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}