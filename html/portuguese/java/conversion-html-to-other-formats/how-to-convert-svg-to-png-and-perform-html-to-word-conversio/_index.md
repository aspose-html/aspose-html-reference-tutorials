---
category: general
date: 2026-12-19
description: Aprenda como converter SVG para PNG e realize a conversão de HTML para
  Word com um guia completo em C# usando o GroupDocs.Conversion.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert svg to png
- html to word conversion
- vector to raster conversion
- how to convert xhtml
- how to convert svg
language: pt
lastmod: 2026-12-19
og_description: Converta SVG para PNG e HTML para Word em C#. Siga este guia completo
  para lidar com a conversão de vetor para raster e documentos XHTML.
og_image_alt: Screenshot showing C# code that converts SVG to PNG and XHTML to DOCX
og_title: Converter SVG para PNG e HTML para Word em C# – guia passo a passo
schemas:
- author: GroupDocs
  dateModified: '2026-12-19'
  description: Learn how to convert svg to png and achieve html to word conversion
    with a complete C# guide using GroupDocs.Conversion.
  headline: How to convert svg to png and perform html to word conversion in C#
  type: TechArticle
tags:
- C#
- file conversion
- GroupDocs
- SVG
- DOCX
title: Como converter SVG para PNG e realizar conversão de HTML para Word em C#
url: /pt/java/conversion-html-to-other-formats/how-to-convert-svg-to-png-and-perform-html-to-word-conversio/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como converter svg para png e realizar conversão de html para word em C#

Se você precisa **converter svg para png** rapidamente, este guia mostra uma solução pronta‑para‑usar. Ele também aborda **conversão de html para word**, para que você possa transformar arquivos XHTML em documentos DOCX no mesmo projeto. Você verá por que usar uma única biblioteca simplifica tanto a *conversão de vetor para raster* quanto a *conversão de HTML para Word*.

Neste tutorial você vai:

* Configurar um aplicativo console .NET com o pacote NuGet necessário.  
* Converter uma imagem SVG para um arquivo PNG (a clássica *conversão de vetor para raster*).  
* Converter um arquivo XHTML para um documento DOCX (a típica *conversão de html para word*).  
* Executar o programa e verificar a saída.

O único pré‑requisito é um SDK .NET recente (6.0 ou superior) e o Visual Studio 2022 ou qualquer IDE de sua preferência.

## Prerequisites

| Requisito | Por que é importante |
|-------------|----------------|
| .NET 6.0 SDK ou mais recente | Fornece o runtime para o aplicativo console C#. |
| GroupDocs.Conversion for .NET (`GroupDocs.Conversion`) | Lida com as conversões SVG → PNG e XHTML → DOCX usando uma API unificada. |
| Conhecimento básico de C# | Permite que você entenda e modifique o código de exemplo. |

> **Dica profissional:** O nível gratuito do GroupDocs.Conversion é suficiente para desenvolvimento e testes. Para cargas de trabalho em produção pode ser necessário uma licença comercial.

## Step 1: Create the project and add the conversion library

Abra um terminal e execute:

```bash
dotnet new console -n FileConversionDemo
cd FileConversionDemo
dotnet add package GroupDocs.Conversion --version 23.10
```

O comando `dotnet add package` baixa a biblioteca **GroupDocs.Conversion**, que implementa os recursos *como converter svg* e *como converter xhtml* que precisamos.

## Step 2: Write the conversion code

Substitua o conteúdo de `Program.cs` pelo programa completo a seguir. Ele contém dois métodos independentes — um para **convert svg to png** e outro para **html to word conversion**.

```csharp
using System;
using GroupDocs.Conversion;
using GroupDocs.Conversion.Options.Convert;

namespace FileConversionDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Define input and output folders (adjust to your environment)
            string basePath = @"YOUR_DIRECTORY";
            string svgInput  = System.IO.Path.Combine(basePath, "input.svg");
            string pngOutput = System.IO.Path.Combine(basePath, "output.png");
            string xhtmlInput  = System.IO.Path.Combine(basePath, "input.xhtml");
            string docxOutput = System.IO.Path.Combine(basePath, "output.docx");

            try
            {
                // 1️⃣ Convert SVG to PNG (vector to raster conversion)
                ConvertSvgToPng(svgInput, pngOutput);
                Console.WriteLine($"✅ SVG converted to PNG: {pngOutput}");

                // 2️⃣ Convert XHTML to DOCX (html to word conversion)
                ConvertXhtmlToDocx(xhtmlInput, docxOutput);
                Console.WriteLine($"✅ XHTML converted to DOCX: {docxOutput}");
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"❌ Conversion failed: {ex.Message}");
            }
        }

        /// <summary>
        /// Converts an SVG image to a PNG file.
        /// This method demonstrates the recommended way to **convert svg to png** using GroupDocs.
        /// </summary>
        static void ConvertSvgToPng(string inputPath, string outputPath)
        {
            // Load the source SVG file
            using var converter = new Converter(inputPath);

            // Set PNG as the target format
            var pngOptions = new PngConvertOptions();

            // Execute the conversion
            converter.Convert(outputPath, pngOptions);
        }

        /// <summary>
        /// Converts an XHTML document to a DOCX file.
        /// This fulfills the typical **html to word conversion** scenario.
        /// </summary>
        static void ConvertXhtmlToDocx(string inputPath, string outputPath)
        {
            // Load the source XHTML file
            using var converter = new Converter(inputPath);

            // DOCX is the desired output format
            var docxOptions = new DocxConvertOptions();

            // Perform the conversion
            converter.Convert(outputPath, docxOptions);
        }
    }
}
```

### Why this code works

* `Converter` é uma única classe que abstrai a detecção do formato de arquivo.  
* `PngConvertOptions` indica à biblioteca que o SVG deve ser renderizado como imagem raster — exatamente a *conversão de vetor para raster* que você solicitou.  
* `DocxConvertOptions` instrui o motor a gerar um documento Word, tratando a *html to word conversion* automaticamente.  
* O uso de declarações `using` garante que recursos não gerenciados (por exemplo, streams) sejam liberados prontamente.

## Step 3: Prepare sample input files

Coloque dois arquivos em `YOUR_DIRECTORY`:

1. **input.svg** – qualquer marcação SVG válida (por exemplo, um círculo simples).  
2. **input.xhtml** – um documento XHTML que esteja em conformidade com a especificação W3C XHTML 1.0.

Exemplo de `input.svg`:

```xml
<svg width="200" height="200" xmlns="http://www.w3.org/2000/svg">
  <rect width="200" height="200" fill="#4CAF50"/>
  <text x="100" y="115" font-size="30" text-anchor="middle" fill="white">SVG</text>
</svg>
```

Exemplo de `input.xhtml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
  "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
  <head><title>Sample XHTML</title></head>
  <body>
    <h1>Hello, Word!</h1>
    <p>This paragraph will appear in the generated DOCX file.</p>
  </body>
</html>
```

## Step 4: Run the application

```bash
dotnet run
```

Você deverá ver uma saída no console semelhante a:

```
✅ SVG converted to PNG: YOUR_DIRECTORY\output.png
✅ XHTML converted to DOCX: YOUR_DIRECTORY\output.docx
```

### Expected results

* **output.png** – uma imagem raster que tem exatamente a mesma aparência do SVG original (a operação *convert svg to png* foi bem‑sucedida).  
* **output.docx** – um documento Word que preserva os títulos e a estrutura de parágrafos do fonte XHTML (a *html to word conversion* foi bem‑sucedida).

Abra o PNG em qualquer visualizador de imagens e o DOCX no Microsoft Word ou LibreOffice Writer para verificar que a conversão manteve a fidelidade visual.

## Common questions and edge cases

| Pergunta | Resposta |
|----------|----------|
| *Posso controlar a resolução do PNG?* | Sim. Defina `pngOptions.Width` e `pngOptions.Height` antes de chamar `Convert`. |
| *E se o SVG contiver fontes externas?* | Incorpore as fontes no SVG ou forneça um `FontResolver` personalizado ao conversor. |
| *O conversor lida com CSS no XHTML?* | O GroupDocs respeita estilos inline e blocos `<style>` incorporados. Arquivos CSS externos precisam ser incorporados previamente. |
| *Como converter um lote de arquivos SVG?* | Envolva `ConvertSvgToPng` em um laço `foreach (var file in Directory.GetFiles(..., "*.svg"))`. |
| *Existe uma forma de converter SVG para JPEG em vez de PNG?* | Use `JpegConvertOptions` em vez de `PngConvertOptions`. |

## Step 5: Extending the solution (optional)

Se você precisar **convert svg to png** para muitas imagens, considere:

* Paralelizar a conversão com `Parallel.ForEach`.  
* Cachear a instância do conversor para uso repetido (o construtor é leve).  

Para cenários mais avançados de *html to word conversion*, explore:

* `DocxConvertOptions.PreserveFormatting` para manter estilos CSS.  
* Adicionar um `IImageHandler` personalizado para substituir imagens ausentes durante a conversão.

## Conclusion

Agora você tem um exemplo completo e pronto para produção que **convert svg to png** e realiza **html to word conversion** usando uma única biblioteca .NET. O guia abordou a configuração do projeto, o código-fonte completo, a preparação de entrada, a execução e os passos de verificação.  

A partir daqui você pode experimentar outros formatos suportados pelo GroupDocs (por exemplo, SVG → JPEG, HTML → PDF) ou integrar a lógica de conversão em uma API web para processamento sob demanda.  

Boa codificação, e sinta‑se à vontade para explorar os próximos passos, como **vector to raster conversion** para pipelines de imagens em lote ou estender **how to convert xhtml** para outros formatos Office.

## What Should You Learn Next?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Converter SVG para PNG em Java – Guia de Conversão em Lote](/html/english/java/conversion-html-to-various-image-formats/convert-svg-to-png-in-java-batch-conversion-guide/)
- [Converter SVG para PNG em Python – Guia Completo Passo a Passo](/html/english/python/general/convert-svg-to-png-in-python-complete-step-by-step-guide/)
- [Como converter arquivo HTML para documento Word e imagens PNG com Python](/html/english/python/general/how-to-convert-html-file-to-word-document-and-png-images-wit/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}