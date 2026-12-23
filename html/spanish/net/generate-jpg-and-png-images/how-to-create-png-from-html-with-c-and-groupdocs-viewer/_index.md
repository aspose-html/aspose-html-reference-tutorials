---
category: general
date: 2026-12-22
description: Crear PNG a partir de HTML usando C# y GroupDocs.Viewer. Aprende a renderizar
  HTML a PNG, convertir HTML a PNG y guardar HTML como PNG en unas pocas líneas de
  código.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: es
lastmod: 2026-12-22
og_description: Crear PNG a partir de HTML en C#. Este tutorial muestra cómo renderizar
  HTML a PNG, convertir HTML a PNG y guardar HTML como PNG de manera eficiente.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Crear PNG a partir de HTML con C# – guía rápida paso a paso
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
title: Cómo crear PNG a partir de HTML con C# y GroupDocs.Viewer
url: /es/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo crear PNG a partir de HTML con C# y GroupDocs.Viewer

Si necesitas **crear PNG a partir de HTML** en una aplicación .NET, esta guía te lleva paso a paso. Verás cómo renderizar HTML a PNG, convertir HTML a PNG y guardar HTML como PNG usando solo unas pocas líneas de código C#.

Renderizar HTML como una imagen es útil cuando deseas generar miniaturas, incrustar contenido web en informes o archivar páginas como visuales estáticas. El ejemplo a continuación usa la biblioteca oficial GroupDocs.Viewer for .NET, por lo que el código depende únicamente de llamadas reales a la API.

## Requisitos previos

* SDK de .NET 6.0 o posterior instalado  
* Un IDE compatible con C# (Visual Studio, Rider, VS Code, etc.)  
* Una licencia válida de GroupDocs.Viewer for .NET (la prueba gratuita funciona para pruebas)  
* Un archivo HTML (`styled.html`) que deseas convertir  

## Paso 1: Instalar el paquete NuGet GroupDocs.Viewer

Abre una terminal en la carpeta de tu proyecto y ejecuta:

```bash
dotnet add package GroupDocs.Viewer
```

El paquete agrega la clase `Viewer` y el tipo `ImageOptions` que necesitas para **renderizar HTML a PNG**.

## Paso 2: Configurar el proyecto e importar espacios de nombres

Crea una nueva aplicación de consola o agrega el siguiente código a un proyecto existente:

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

### ¿Por qué estos espacios de nombres?

* `GroupDocs.Viewer` proporciona la clase `Viewer` que analiza HTML y otros tipos de documentos.  
* `GroupDocs.Viewer.Options` contiene `ImageOptions`, que controla cómo se genera el PNG (tamaño, resolución, etc.).  

## Paso 3: Explicar cada parte del código

### Inicializar el visor

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*El constructor `Viewer` lee el archivo HTML y construye una representación interna lista para renderizar.*  
`LoadOptions.BasePath` indica al visor dónde buscar archivos CSS, imágenes o fuentes vinculadas, evitando errores de “recurso no encontrado”.

### Configurar opciones de renderizado de imagen

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` no expone una propiedad `FontStyle` porque el visor respeta automáticamente las etiquetas `<b>`, `<i>` y las declaraciones CSS de font‑weight/‑style encontradas en el HTML de origen. Aún puedes controlar el tamaño de salida y DPI, lo cual es útil para miniaturas de alta resolución.

### Renderizar y guardar el PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

El método `View` escribe la imagen renderizada directamente al `Stream` proporcionado. La extensión del archivo (`.png`) determina el formato de la imagen, por lo que podrías cambiar a `.jpeg` simplemente modificando la ruta de salida.

## Paso 4: Ejecutar el programa y verificar la salida

1. Compila el proyecto: `dotnet build`  
2. Ejecútalo: `dotnet run`  

Después de que el programa termine, abre `C:\Temp\styled.png`. Deberías ver una renderización pixel‑perfecta de `styled.html`.

![HTML renderizado como PNG](rendered-html.png "Resultado de renderizar styled.html a PNG")

*Texto alternativo para la imagen anterior: “HTML renderizado como PNG usando GroupDocs.Viewer en C#”*  

## Variaciones comunes y casos límite

| Situación | Cómo manejarlo |
|-----------|-----------------|
| **Archivos HTML grandes** | Itera sobre `viewer.PageCount` y llama a `viewer.View(options, stream)` para cada página para generar varios archivos PNG. |
| **Recursos externos (CSS, imágenes)** | Establece `LoadOptions.BasePath` a la carpeta que contiene esos recursos (como se muestra en el código). |
| **Se necesita fondo transparente** | Agrega `options.BackgroundColor = System.Drawing.Color.Transparent;` – PNG admite transparencia. |
| **DPI diferente** | Establece `options.Resolution = 300;` para una salida de calidad de impresión. |
| **Solo una parte de la página** | Utiliza `options.CropArea` para definir un rectángulo que debe capturarse. |

**Consejo profesional:** Al convertir muchos archivos HTML en lote, reutiliza una única instancia de `Viewer` por archivo y dispónla rápidamente. Esto reduce la presión de memoria en servicios de larga duración.

## Paso 5: Liberar recursos (opcional)

La clase `Viewer` implementa `IDisposable`. Envolverla en un bloque `using`, como se muestra arriba, garantiza que los recursos no administrados (bibliotecas nativas, manejadores de archivos) se liberen tan pronto como finalice la conversión.

Si prefieres la eliminación explícita, puedes escribir:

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

## Conclusión

Ahora sabes cómo **crear PNG a partir de HTML** usando C# y GroupDocs.Viewer. La solución completa carga un archivo HTML, configura las opciones de renderizado de imagen y guarda el resultado como una imagen PNG, todo en unas pocas líneas concisas de código.

### Qué explorar a continuación

* **Renderizar HTML a JPEG** – cambia la extensión de salida a `.jpeg` y ajusta la configuración de compresión mediante `options.JpegQuality`.  
* **Conversión por lotes** – itera sobre un directorio de archivos HTML y llama a `ConvertHtmlToPng` para cada archivo.  
* **Endpoint ASP.NET Core** – devuelve el flujo PNG directamente desde una acción de controlador para renderizado en tiempo real.  

¡Siéntete libre de experimentar con las opciones de renderizado para que coincidan con los requisitos visuales de tu proyecto. ¡Feliz codificación!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Crear documento HTML C# – Renderizar HTML a PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Crear documento HTML C# – Renderizar a PNG con salida de alta calidad](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Renderizar HTML a PNG y guardar en ZIP con C# – Guía completa](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}