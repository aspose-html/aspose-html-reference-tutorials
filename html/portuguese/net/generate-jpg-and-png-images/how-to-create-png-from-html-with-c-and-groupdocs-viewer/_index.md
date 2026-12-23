---
category: general
date: 2026-12-22
description: Crie PNG a partir de HTML usando C# e GroupDocs.Viewer. Aprenda a renderizar
  HTML para PNG, converter HTML em PNG e salvar HTML como PNG em poucas linhas de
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
language: pt
lastmod: 2026-12-22
og_description: Crie PNG a partir de HTML em C#. Este tutorial mostra como renderizar
  HTML para PNG, converter HTML em PNG e salvar HTML como PNG de forma eficiente.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Crie PNG a partir de HTML com C# – guia rápido passo a passo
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
title: Como criar PNG a partir de HTML com C# e GroupDocs.Viewer
url: /pt/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar PNG a partir de HTML com C# e GroupDocs.Viewer

Se você precisa **criar PNG a partir de HTML** em uma aplicação .NET, este guia o conduz passo a passo. Você verá como renderizar HTML para PNG, converter HTML para PNG e salvar HTML como PNG usando apenas algumas linhas de código C#.

Renderizar HTML como imagem é útil quando você deseja gerar miniaturas, incorporar conteúdo web em relatórios ou arquivar páginas como visuais estáticos. O exemplo abaixo usa a biblioteca oficial GroupDocs.Viewer for .NET, portanto o código depende apenas de chamadas reais da API.

## Pré-requisitos

* .NET 6.0 SDK ou posterior instalado  
* Uma IDE compatível com C# (Visual Studio, Rider, VS Code, etc.)  
* Uma licença válida do GroupDocs.Viewer for .NET (o teste gratuito funciona para experimentação)  
* Um arquivo HTML (`styled.html`) que você deseja converter  

## Etapa 1: Instalar o pacote NuGet GroupDocs.Viewer

Abra um terminal na pasta do seu projeto e execute:

```bash
dotnet add package GroupDocs.Viewer
```

O pacote adiciona a classe `Viewer` e o tipo `ImageOptions` que você precisa para **renderizar HTML para PNG**.

## Etapa 2: Configurar o projeto e importar namespaces

Crie uma nova aplicação console ou adicione o código a seguir a um projeto existente:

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

### Por que esses namespaces?

* `GroupDocs.Viewer` fornece a classe `Viewer` que analisa HTML e outros tipos de documento.  
* `GroupDocs.Viewer.Options` contém `ImageOptions`, que controla como o PNG é gerado (tamanho, resolução, etc.).  

## Etapa 3: Explicar cada parte do código

### Inicializar o visualizador

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*O construtor `Viewer` lê o arquivo HTML e constrói uma representação interna pronta para renderização.*  
`LoadOptions.BasePath` informa ao visualizador onde procurar arquivos CSS, imagens ou fontes vinculados, evitando erros de “recurso não encontrado”.

### Configurar opções de renderização de imagem

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` não expõe a propriedade `FontStyle` porque o visualizador respeita automaticamente `<b>`, `<i>` e declarações CSS de font‑weight/font‑style encontradas no HTML de origem. Você ainda pode controlar o tamanho de saída e DPI, o que é útil para miniaturas de alta resolução.

### Renderizar e salvar o PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

O método `View` grava a imagem renderizada diretamente no `Stream` fornecido. A extensão do arquivo (`.png`) determina o formato da imagem, portanto você pode mudar para `.jpeg` simplesmente alterando o caminho de saída.

## Etapa 4: Executar o programa e verificar a saída

1. Compile o projeto: `dotnet build`  
2. Execute-o: `dotnet run`  

Após a conclusão do programa, abra `C:\Temp\styled.png`. Você deverá ver uma renderização pixel‑perfect de `styled.html`.

![HTML renderizado como PNG](rendered-html.png "Resultado da renderização de styled.html para PNG")

*Texto alternativo da imagem acima: “HTML renderizado como PNG usando GroupDocs.Viewer em C#”*  

## Variações comuns e casos de borda

| Situação | Como lidar |
|-----------|-----------------|
| **Arquivos HTML grandes** | Percorra `viewer.PageCount` e chame `viewer.View(options, stream)` para cada página a fim de gerar vários arquivos PNG. |
| **Recursos externos (CSS, imagens)** | Defina `LoadOptions.BasePath` para a pasta que contém esses recursos (conforme mostrado no código). |
| **Necessário fundo transparente** | Adicione `options.BackgroundColor = System.Drawing.Color.Transparent;` – PNG suporta transparência. |
| **DPI diferente** | Defina `options.Resolution = 300;` para saída com qualidade de impressão. |
| **Apenas uma parte da página** | Use `options.CropArea` para definir um retângulo que deve ser capturado. |

**Dica profissional:** Ao converter muitos arquivos HTML em lote, reutilize uma única instância `Viewer` por arquivo e descarte-a prontamente. Isso reduz a pressão de memória em serviços de longa duração.

## Etapa 5: Limpar recursos (opcional)

A classe `Viewer` implementa `IDisposable`. Envolvê‑la em um bloco `using`, como mostrado acima, garante que recursos não gerenciados (bibliotecas nativas, manipuladores de arquivos) sejam liberados assim que a conversão terminar.

Se preferir descarte explícito, você pode escrever:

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

## Conclusão

Agora você sabe como **criar PNG a partir de HTML** usando C# e GroupDocs.Viewer. A solução completa carrega um arquivo HTML, configura opções de renderização de imagem e salva o resultado como uma imagem PNG — tudo em poucas linhas concisas de código.

### O que explorar a seguir

* **Renderizar HTML para JPEG** – altere a extensão de saída para `.jpeg` e ajuste as configurações de compressão via `options.JpegQuality`.  
* **Conversão em lote** – itere sobre um diretório de arquivos HTML e chame `ConvertHtmlToPng` para cada arquivo.  
* **Endpoint ASP.NET Core** – retorne o fluxo PNG diretamente de uma ação de controlador para renderização sob demanda.  

Sinta‑se à vontade para experimentar as opções de renderização e adequá‑las aos requisitos visuais do seu projeto. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Criar documento HTML C# – Renderizar HTML para PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Criar documento HTML C# – Renderizar para PNG com saída de alta qualidade](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Renderizar HTML para PNG e salvar em ZIP com C# – Guia completo](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}