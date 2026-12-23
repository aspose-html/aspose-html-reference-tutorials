---
category: general
date: 2026-12-22
description: Converta docx para png em C# usando GroupDocs.Viewer com antialiasing.
  Aprenda como exportar um documento Word como PNG de forma rápida e confiável.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert docx to png
- export word document as png
- how to export word to image format
- GroupDocs Viewer C#
- image rendering options
language: pt
lastmod: 2026-12-22
og_description: Converta docx para png em C# com um exemplo de código completo. Este
  tutorial mostra como exportar um documento Word como PNG usando antialiasing para
  resultados nítidos.
og_image_alt: Screenshot of a Word page rendered as a PNG image after conversion
og_title: Converter docx para png em C# – guia passo a passo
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
title: Converter docx para png em C# – guia completo de programação
url: /pt/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-complete-programming-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Converter docx para png em C# – guia completo de programação

Se você precisa **converter docx para png**, este guia mostra exatamente como fazer isso. Você aprenderá uma maneira confiável de **exportar documento Word como png** mantendo as bordas suaves em todas as plataformas.

Percorreremos cada passo necessário, desde a instalação do pacote NuGet até o tratamento de armadilhas comuns, como arquivos ausentes ou peculiaridades de renderização específicas de cada plataforma. Ao final do tutorial você terá um aplicativo console autônomo que produz imagens PNG de alta qualidade a partir de qualquer arquivo DOCX.

## O que você aprenderá

* Como carregar um arquivo `.docx` com a biblioteca **GroupDocs.Viewer** para .NET.  
* Como configurar `ImageViewOptions` para antialiasing.  
* Como renderizar e salvar cada página como um arquivo PNG.  
* Dicas para solução de problemas e extensão da solução para documentos de várias páginas.  

## Pré‑requisitos

| Requisito | Motivo |
|-------------|--------|
| .NET 6.0 SDK ou posterior | O exemplo tem como alvo o .NET 6, mas qualquer runtime .NET 5+ funciona. |
| Visual Studio 2022 (ou qualquer IDE) | Fornece IntelliSense e criação fácil de projetos. |
| GroupDocs.Viewer para .NET (NuGet) | Fornece as classes `Viewer` e `ImageViewOptions` usadas no código. |
| Um arquivo DOCX para teste | O documento fonte que você deseja converter. |

> **Dica profissional:** Se você preferir uma biblioteca diferente (por exemplo, Aspose.Words), o fluxo geral é o mesmo — carregar, configurar e então renderizar. Os trechos de código abaixo são específicos para GroupDocs.Viewer porque seu `ImageViewOptions` expõe antialiasing pronto para uso.

## Etapa 1: Instalar o pacote NuGet GroupDocs.Viewer

Abra um terminal na pasta do seu projeto e execute:

```bash
dotnet add package GroupDocs.Viewer
```

O pacote adiciona o namespace `GroupDocs.Viewer`, que contém a classe `Viewer` usada para renderização.

## Etapa 2: Criar um projeto console e adicionar as diretivas using

```csharp
using System;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;
```

Essas diretivas dão acesso à API central de renderização e às opções específicas de imagem que precisaremos.

## Etapa 3: Validar o arquivo de entrada e instanciar o viewer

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

*Por que este passo importa*: `Viewer` abstrai o formato Word e o prepara para renderização. Verificar a existência do arquivo impede uma `FileNotFoundException` em tempo de execução.

## Etapa 4: Configurar `ImageViewOptions` para antialiasing

Antialiasing suaviza bordas no Linux, macOS e em telas de baixa resolução. Sem ele, texto e gráficos vetoriais podem aparecer serrilhados.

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

> **Nota:** `ImageViewOptions` funciona para PNG, JPEG e BMP. O sinalizador `UseAntialiasing` é a única propriedade necessária para uma saída PNG nítida.

## Etapa 5: Renderizar o documento – cenários de página única e múltiplas páginas

### 5‑a. Renderizar uma única página (ou apenas a primeira)

```csharp
// Render only the first page
viewOptions.PageNumber = 1;
viewer.View(viewOptions);
Console.WriteLine("Page 1 rendered as PNG.");
```

### 5‑b. Renderizar todas as páginas em um DOCX de várias páginas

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

`Viewer.GetPagesCount()` retorna o número total de páginas, eliminando a necessidade de uma propriedade inexistente `Pages.Count`.

## Etapa 6: Verificar a saída

Abra os arquivos PNG gerados com qualquer visualizador de imagens. Você deverá ver uma representação pixel‑perfect das páginas Word originais, com texto e arte de linha suaves graças ao antialiasing.

Se as imagens parecerem borradas, aumente os valores `DpiX` e `DpiY` em `ImageViewOptions`. Um DPI mais alto gera mais pixels por polegada, melhorando a clareza ao custo de um tamanho de arquivo maior.

## Exemplo completo, executável

A seguir está um `Program.cs` completo que você pode copiar para um novo projeto console.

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

### Como executar

1. Substitua `YOUR_DIRECTORY` por um caminho absoluto ou relativo na sua máquina.  
2. Compile o projeto: `dotnet build`.  
3. Execute: `dotnet run`.  

Você deverá ver uma mensagem de sucesso seguida de um arquivo PNG por página na pasta de destino.

## Armadilhas comuns e como evitá‑las

| Sintoma | Causa | Correção |
|---------|-------|----------|
| `System.TypeInitializationException` | Dependências nativas ausentes no Linux | Instale `libgdiplus` (`sudo apt-get install libgdiplus`). |
| Saída PNG em branco | Arquivo de entrada está protegido por senha ou corrompido | Forneça uma senha via `LoadOptions` ao criar o `Viewer`. |
| Arquivos PNG muito grandes | DPI deixado em valor alto para documentos simples | Use o DPI padrão de 96 DPI ou defina um valor modesto (150–300) somente quando necessário. |
| Múltiplos arquivos PNG com nomes inesperados | `OutputFilePath` não atualizado por iteração | Garanta que o caminho do arquivo inclua o índice da página, como mostrado no loop acima. |

## Expandindo a solução

* **Exportar para JPEG** – Altere `ImageFormat = ImageFileType.Jpeg` e ajuste a extensão do arquivo em `OutputFilePath`.  
* **Conversão em lote** – Envolva a lógica de renderização em um loop `foreach` que itere sobre todos os arquivos `.docx` em um diretório.  
* **Integração com ASP.NET Core** – Retorne o PNG como um `FileResult` de uma ação de controlador para conversão sob demanda.  

## Conclusão

Agora você sabe como **converter docx para png** em C# usando GroupDocs.Viewer, completo com antialiasing para resultados nítidos. O tutorial cobriu tudo, desde a instalação da biblioteca até o tratamento de documentos de várias páginas

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [How to Enable Antialiasing When Converting DOCX to PNG/JPG](/html/english/net/generate-jpg-and-png-images/how-to-enable-antialiasing-when-converting-docx-to-png-jpg/)
- [Convert docx to png in C# – Full Step‑by‑Step Guide](/html/english/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-full-step-by-step-guide/)
- [Export docx as png – Complete C# Guide](/html/english/net/generate-jpg-and-png-images/export-docx-as-png-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}