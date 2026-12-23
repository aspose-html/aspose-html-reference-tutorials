---
category: general
date: 2026-12-22
description: Convertir docx a png en C# usando GroupDocs.Viewer con antialiasing.
  Aprende cómo exportar un documento de Word como PNG de forma rápida y fiable.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert docx to png
- export word document as png
- how to export word to image format
- GroupDocs Viewer C#
- image rendering options
language: es
lastmod: 2026-12-22
og_description: Convierte docx a png en C# con un ejemplo de código completo. Este
  tutorial muestra cómo exportar un documento de Word como PNG usando antialiasing
  para obtener resultados nítidos.
og_image_alt: Screenshot of a Word page rendered as a PNG image after conversion
og_title: Convertir docx a png en C# – guía paso a paso
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Convert docx to png in C# using GroupDocs.Viewer with antialiasing.
    Learn how to export a Word document as PNG quickly and reliably.
  headline: Convert docx to png in C# – complete programming guide
  type: TechArticle
- description: Convert docx to png in C# using GroupDocs.Viewer with antialiasing.
    Learn how to export a Word document as PNG quickly and reliably.
  name: Convert docx to png in C# – complete programming guide
  steps:
  - name: 5‑a. Render a single page (or the first page only)
    text: '```csharp // Render only the first page viewOptions.PageNumber = 1; viewer.View(viewOptions);
      Console.WriteLine("Page 1 rendered as PNG."); ```'
  - name: 5‑b. Render every page in a multi‑page DOCX
    text: '```csharp int pageCount = viewer.GetPagesCount();'
  - name: How to run
    text: '1. Replace `YOUR_DIRECTORY` with an absolute or relative path on your machine.
      2. Build the project: `dotnet build`. 3. Execute: `dotnet run`.'
  type: HowTo
tags:
- C#
- Word
- Image conversion
title: Convertir docx a png en C# – guía completa de programación
url: /es/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-complete-programming-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Convertir docx a png en C# – guía completa de programación

Si necesitas **convertir docx a png**, esta guía te muestra exactamente cómo hacerlo. Aprenderás una forma fiable de **exportar documentos Word como png** manteniendo los bordes suaves en todas las plataformas.

Recorreremos cada paso necesario, desde la instalación del paquete NuGet hasta la gestión de problemas comunes como archivos faltantes o peculiaridades de renderizado específicas de cada plataforma. Al final del tutorial tendrás una aplicación de consola autónoma que produce imágenes PNG de alta calidad a partir de cualquier archivo DOCX.

## Lo que aprenderás

* Cómo cargar un archivo `.docx` con la biblioteca **GroupDocs.Viewer** para .NET.  
* Cómo configurar `ImageViewOptions` para antialiasing.  
* Cómo renderizar y guardar cada página como un archivo PNG.  
* Consejos para solucionar problemas y ampliar la solución a documentos de varias páginas.  

## Requisitos previos

| Requisito | Motivo |
|-------------|--------|
| .NET 6.0 SDK o posterior | El ejemplo está dirigido a .NET 6, pero cualquier runtime .NET 5+ funciona. |
| Visual Studio 2022 (o cualquier IDE) | Proporciona IntelliSense y facilita la creación del proyecto. |
| GroupDocs.Viewer for .NET (NuGet) | Suministra las clases `Viewer` y `ImageViewOptions` usadas en el código. |
| Un archivo DOCX para probar | El documento fuente que deseas convertir. |

> **Consejo profesional:** Si prefieres otra biblioteca (p. ej., Aspose.Words), el flujo general es el mismo: cargar, configurar y luego renderizar. Los fragmentos de código a continuación son específicos de GroupDocs.Viewer porque su `ImageViewOptions` expone antialiasing de forma nativa.

## Paso 1: Instalar el paquete NuGet GroupDocs.Viewer

Abre una terminal en la carpeta de tu proyecto y ejecuta:

```bash
dotnet add package GroupDocs.Viewer
```

El paquete agrega el espacio de nombres `GroupDocs.Viewer`, que contiene la clase `Viewer` utilizada para el renderizado.

## Paso 2: Crear un proyecto de consola y añadir las directivas using

```csharp
using System;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;
```

Estas directivas te dan acceso a la API central de renderizado y a las opciones específicas de imagen que necesitaremos.

## Paso 3: Validar el archivo de entrada e instanciar el visor

```csharp
// Replace with the actual path to your .docx file
string inputPath = @"YOUR_DIRECTORY/input.docx";

if (!System.IO.File.Exists(inputPath))
{
    Console.WriteLine($"Error: The file '{inputPath}' does not exist.");
    return;
}

// The Viewer class represents the Word file you want to render
Viewer viewer = new Viewer(inputPath);
```

*Por qué es importante este paso*: `Viewer` abstrae el formato Word y lo prepara para el renderizado. Verificar la existencia del archivo evita una `FileNotFoundException` en tiempo de ejecución.

## Paso 4: Configurar `ImageViewOptions` para antialiasing

El antialiasing suaviza los bordes en Linux, macOS y pantallas de baja resolución. Sin él, el texto y los gráficos vectoriales pueden aparecer dentados.

```csharp
ImageViewOptions viewOptions = new ImageViewOptions(Path.Combine(@"YOUR_DIRECTORY", "page_{0}.png"))
{
    // Render each page as a PNG image
    ImageFormat = ImageFileType.Png,

    // Enable antialiasing for smoother edges
    UseAntialiasing = true,

    // Optional: set the DPI to control image size and quality (default is 96)
    // DpiX = 150,
    // DpiY = 150
};
```

> **Nota:** `ImageViewOptions` funciona para PNG, JPEG y BMP. La bandera `UseAntialiasing` es la única propiedad requerida para obtener una salida PNG nítida.

## Paso 5: Renderizar el documento – escenarios de una sola página y de varias páginas

### 5‑a. Renderizar una sola página (o solo la primera)

```csharp
// Render only the first page
viewOptions.PageNumber = 1;
viewer.View(viewOptions);
Console.WriteLine("Page 1 rendered as PNG.");
```

### 5‑b. Renderizar cada página en un DOCX multipágina

```csharp
int pageCount = viewer.GetPagesCount();

for (int i = 1; i <= pageCount; i++)
{
    viewOptions.PageNumber = i;                     // Set the current page
    viewOptions.OutputFilePath = 
        string.Format(@"YOUR_DIRECTORY\page_{0}.png", i); // Unique file name per page

    viewer.View(viewOptions);
    Console.WriteLine($"Page {i} saved as PNG.");
}
```

`Viewer.GetPagesCount()` devuelve el número total de páginas, eliminando la necesidad de una propiedad inexistente `Pages.Count`.

## Paso 6: Verificar la salida

Abre los archivos PNG generados con cualquier visor de imágenes. Deberías ver una representación pixel‑perfecta de las páginas originales de Word, con texto y arte lineal suaves gracias al antialiasing.

Si las imágenes se ven borrosas, incrementa los valores `DpiX` y `DpiY` en `ImageViewOptions`. Un DPI más alto genera más píxeles por pulgada, mejorando la claridad a costa de un mayor tamaño de archivo.

## Ejemplo completo y ejecutable

A continuación tienes un `Program.cs` completo que puedes copiar en un nuevo proyecto de consola.

```csharp
using System;
using System.IO;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

namespace DocxToPngDemo
{
    internal class Program
    {
        private static void Main(string[] args)
        {
            // -------------------------------------------------
            // 1️⃣ Define input and output folder
            // -------------------------------------------------
            string inputPath = @"YOUR_DIRECTORY/input.docx";
            string outputFolder = @"YOUR_DIRECTORY";

            // -------------------------------------------------
            // 2️⃣ Validate the source file
            // -------------------------------------------------
            if (!File.Exists(inputPath))
            {
                Console.WriteLine($"Error: File not found – {inputPath}");
                return;
            }

            // -------------------------------------------------
            // 3️⃣ Create the Viewer instance
            // -------------------------------------------------
            Viewer viewer = new Viewer(inputPath);

            // -------------------------------------------------
            // 4️⃣ Prepare rendering options (antialiasing enabled)
            // -------------------------------------------------
            ImageViewOptions viewOptions = new ImageViewOptions(Path.Combine(outputFolder, "page_{0}.png"))
            {
                ImageFormat = ImageFileType.Png,
                UseAntialiasing = true,
                // DpiX = 150,
                // DpiY = 150
            };

            // -------------------------------------------------
            // 5️⃣ Render each page as a separate PNG
            // -------------------------------------------------
            int pageCount = viewer.GetPagesCount();

            for (int i = 1; i <= pageCount; i++)
            {
                viewOptions.PageNumber = i;
                viewOptions.OutputFilePath = string.Format(Path.Combine(outputFolder, "page_{0}.png"), i);
                viewer.View(viewOptions);
                Console.WriteLine($"Page {i} saved to {viewOptions.OutputFilePath}");
            }

            Console.WriteLine("Document conversion completed successfully.");
        }
    }
}
```

### Cómo ejecutar

1. Reemplaza `YOUR_DIRECTORY` con una ruta absoluta o relativa en tu máquina.  
2. Compila el proyecto: `dotnet build`.  
3. Ejecuta: `dotnet run`.  

Deberías ver un mensaje de éxito seguido de un archivo PNG por página en la carpeta de destino.

## Problemas comunes y cómo evitarlos

| Síntoma | Causa | Solución |
|---------|-------|----------|
| `System.TypeInitializationException` | Dependencias nativas faltantes en Linux | Instala `libgdiplus` (`sudo apt-get install libgdiplus`). |
| Salida PNG en blanco | El archivo de entrada está protegido con contraseña o está corrupto | Proporciona una contraseña mediante `LoadOptions` al crear el `Viewer`. |
| Archivos PNG muy grandes | DPI configurado a un valor alto para documentos simples | Usa el DPI predeterminado de 96 DPI o establece un valor moderado (150–300) solo cuando sea necesario. |
| Múltiples archivos PNG con nombres inesperados | `OutputFilePath` no se actualiza en cada iteración | Asegúrate de que la ruta del archivo incluya el índice de página, como se muestra en el bucle anterior. |

## Extender la solución

* **Exportar a JPEG** – Cambia `ImageFormat = ImageFileType.Jpeg` y ajusta la extensión del archivo en `OutputFilePath`.  
* **Conversión por lotes** – Envuelve la lógica de renderizado en un bucle `foreach` que recorra todos los archivos `.docx` de un directorio.  
* **Integración con ASP.NET Core** – Devuelve el PNG como un `FileResult` desde una acción de controlador para conversiones bajo demanda.  

## Conclusión

Ahora sabes cómo **convertir docx a png** en C# usando GroupDocs.Viewer, con antialiasing incluido para obtener resultados nítidos. El tutorial cubrió todo, desde la instalación de la biblioteca hasta el manejo de documentos multipágina

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo habilitar antialiasing al convertir DOCX a PNG/JPG](/html/english/net/generate-jpg-and-png-images/how-to-enable-antialiasing-when-converting-docx-to-png-jpg/)
- [Convertir docx a png en C# – Guía completa paso a paso](/html/english/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-full-step-by-step-guide/)
- [Exportar docx como png – Guía completa en C#](/html/english/net/generate-jpg-and-png-images/export-docx-as-png-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}