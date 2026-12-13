---
category: general
date: 2026-11-30
description: Convierte HTML a PDF usando Python con un script sencillo. También aprende
  cómo guardar HTML como PNG y generar PDF a partir de HTML rápidamente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: es
lastmod: 2026-11-30
og_description: Convierte HTML a PDF usando Python y también guarda HTML como PNG.
  Sigue este tutorial paso a paso para generar PDFs e imágenes a partir de HTML rápidamente.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Convertir HTML a PDF y guardar HTML como PNG – Guía de Python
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
title: Convertir HTML a PDF y guardar HTML como PNG en Python – guía completa
url: /es/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Convertir HTML a PDF y guardar HTML como PNG en Python – guía completa

Si necesitas **convertir HTML a PDF** sobre la marcha, este tutorial te muestra un script de Python listo‑para‑ejecutar que hace exactamente eso. Además, verás cómo **guardar HTML como PNG** para generar una imagen del mismo archivo fuente sin salir de tu base de código.

Recorrerás la instalación de un contenedor ligero, la configuración del motor subyacente y la escritura de unas pocas líneas de código que manejan tanto la salida PDF como PNG. Al final podrás **generar PDF desde HTML** y **generar imagen desde HTML** con una sola llamada a función.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

- Python 3.8 o superior instalado
- Familiaridad básica con la línea de comandos
- Un archivo HTML que quieras convertir (p. ej., `report.html`)

No se requieren servicios externos; todo se ejecuta localmente.

## Paso 1: Instalar las bibliotecas requeridas

Usaremos **pdfkit** para la salida PDF y **imgkit** para la salida PNG. Ambas son envolturas ligeras de Python alrededor de los binarios `wkhtmltopdf`/`wkhtmltoimage`, que renderizan HTML usando el motor WebKit.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **¿Por qué estas herramientas?**  
> `wkhtmltopdf` y `wkhtmltoimage` producen resultados píxel‑perfectos porque renderizan la página exactamente como lo haría un navegador. También admiten CSS, JavaScript y funciones modernas de HTML5, lo que las hace fiables para cargas de trabajo en producción.

## Paso 2: Verificar la ubicación de los binarios

Los contenedores necesitan saber dónde se encuentran los ejecutables `wkhtmltopdf` y `wkhtmltoimage`. En la mayoría de los sistemas los instaladores los colocan en el `PATH`, pero también puedes especificar una ruta explícita.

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

> **Consejo:** Si los binarios ya están en tu `PATH`, puedes omitir la ruta explícita y simplemente usar `pdfkit.configuration()` sin argumentos.

## Paso 3: Escribir una función de conversión reutilizable

A continuación tienes una función compacta que acepta la ruta de un archivo HTML y produce tanto un PDF como un PNG. Demuestra **guardar HTML como PDF** y **guardar HTML como PNG** en una única llamada.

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

### Explicación de las partes clave

- **Comprobación de existencia del archivo** – evita un fallo silencioso cuando la ruta del HTML es incorrecta.  
- **`enable-local-file-access`** – necesario cuando tu HTML hace referencia a CSS o imágenes locales.  
- **Diccionarios de opciones separados** – te dan control granular sobre la generación de PDF vs. PNG.  
- **Manejo de excepciones** – muestra mensajes de error claros, lo cual es esencial para depurar en pipelines de CI.

## Paso 4: Ejecutar el script de conversión

Crea un pequeño script conductor (o ejecútalo interactivamente) que apunte a tu archivo HTML y a las ubicaciones de salida deseadas.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Al ejecutar el script:

```bash
python convert_html.py
```

deberías ver:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Ambos archivos aparecerán en el directorio especificado, listos para procesamiento posterior (p. ej., adjuntos de correo, almacenamiento de archivo o servicio web).

## Paso 5: Verificar la salida (opcional)

Puedes confirmar rápidamente los resultados con algunas comprobaciones en Python:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Un tamaño distinto de cero indica una conversión exitosa. Abre el PDF en cualquier visor y el PNG en un editor de imágenes para asegurarte de que el diseño coincide con el HTML original.

## Casos límite y errores comunes

| Situación                                 | Solución                                                                                     |
|-------------------------------------------|----------------------------------------------------------------------------------------------|
| HTML usa URLs relativas para recursos    | Ejecuta el script desde el directorio que contiene el HTML, o establece `base_url` en las opciones. |
| Páginas grandes provocan picos de memoria | Añade las opciones `--javascript-delay` o `--zoom` para controlar el renderizado.            |
| Falta de fuentes en el servidor           | Instala los paquetes de fuentes requeridos o incrusta fuentes web mediante `<link>` en el HTML. |
| La conversión falla con “exit status 1”  | Asegúrate de que `enable-local-file-access` esté habilitado; también verifica que los binarios wkhtml sean ejecutables. |

## Consejo profesional: Conversión por lotes

Si necesitas **generar PDF desde HTML** para docenas de archivos, envuelve la llamada `convert_html` en un bucle:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Este patrón escala a miles de documentos con cambios mínimos en el código.

## Conclusión

Ahora dispones de un método fiable y multiplataforma para **convertir HTML a PDF** y **guardar HTML como PNG** usando Python. La única función `convert_html` demuestra tanto **guardar HTML como PDF** como **guardar HTML como PNG**, mientras que la configuración circundante explica **generar PDF desde HTML** y **generar imagen desde HTML** de forma clara y reproducible.

A partir de aquí puedes explorar temas avanzados como:

- Añadir encabezados/pies de página al PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Renderizar páginas con gráficos impulsados por JavaScript (`pdf_options["javascript-delay"]`)
- Paralelizar trabajos por lotes con `concurrent.futures`

Siéntete libre de experimentar con diferentes opciones, incrustar CSS personalizado o integrar el script en un servicio web que acepte cargas útiles HTML.

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}