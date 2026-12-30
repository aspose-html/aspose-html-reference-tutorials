---
category: document-processing
date: 2026-12-30
description: Salve HTML com imagens usando um manipulador de recursos personalizado
  no Aspose.HTML e agrupe tudo em um arquivo ZIP. Siga este tutorial passo a passo
  em C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: pt
lastmod: 2026-12-30
og_description: Salve HTML com imagens usando um manipulador de recursos personalizado
  no Aspose.HTML e agrupe o markup e os recursos em um arquivo ZIP. Aprenda a implementação
  completa em C#.
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: Salvar HTML com imagens usando um manipulador de recursos personalizado
  – tutorial C#
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Save HTML with images using a custom resource handler in Aspose.HTML
    and bundle everything into a ZIP archive. Follow this step‑by‑step C# tutorial.
  headline: Save HTML with images using a custom resource handler – complete C# guide
  type: TechArticle
- description: Save HTML with images using a custom resource handler in Aspose.HTML
    and bundle everything into a ZIP archive. Follow this step‑by‑step C# tutorial.
  name: Save HTML with images using a custom resource handler – complete C# guide
  steps:
  - name: Use a file‑based stream instead of `MemoryStream`
    text: '`MemoryStream` works for small images, but it can exhaust memory with large
      assets. Replace it with a `FileStream` that writes directly to the temporary
      folder:'
  - name: Preserve folder hierarchy
    text: 'If you need resources to appear in subfolders (e.g., `images/logo.png`),
      set the `RelativePath` property on the `Resource` object before returning the
      stream:'
  - name: Handling CSS and fonts
    text: The same handler captures CSS files and font files referenced by the HTML.
      No extra code is required; just ensure the markup points to those resources
      correctly.
  type: HowTo
tags:
- Aspose.HTML
- C#
- ZIP
title: Salvar HTML com imagens usando um manipulador de recursos personalizado – guia
  completo de C#
url: /pt/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# Salvar HTML com imagens usando um manipulador de recursos personalizado – guia completo em C#

Se você precisa **salvar HTML com imagens usando um manipulador de recursos personalizado**, este tutorial mostra exatamente como fazer isso com Aspose.HTML para .NET. Ao anexar um manipulador que captura cada recurso externo, você pode agrupar o markup e suas imagens em um único arquivo ZIP que funciona offline.

Você aprenderá a:

* Implementar um `ResourceHandler` personalizado que recebe cada solicitação de imagem.  
* Carregar uma string HTML que referencia arquivos externos.  
* Configurar `SaveOptions` para usar o manipulador.  
* **Criar ZIP a partir do HTML** para que a saída contenha tanto o markup quanto seus recursos.

Nenhuma ferramenta de terceiros é necessária — apenas Aspose.HTML e algumas linhas de C#.

## Pré-requisitos

* .NET 6.0 ou posterior (o código também funciona no .NET Framework 4.7+).  
* Pacote NuGet Aspose.HTML for .NET (`Aspose.Html`).  
* Familiaridade básica com C# e streams.

## Etapa 1: Implementar o manipulador de recursos personalizado

Crie uma classe que herda de `ResourceHandler` e substitui `HandleResource`. O método recebe um objeto `Resource` que descreve o recurso solicitado (por exemplo, um arquivo de imagem). Retorne um `Stream` gravável onde o Aspose.HTML escreverá o conteúdo.

```csharp
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

/// <summary>
/// Captures external resources (images, CSS, fonts) during the save process.
/// </summary>
class MyResourceHandler : ResourceHandler
{
    public override Stream HandleResource(Resource resource)
    {
        // For small assets a MemoryStream is sufficient.
        // For large files you could return a FileStream instead.
        return new MemoryStream();
    }
}
```

**Por que isso é importante:** Sem um manipulador, o Aspose.HTML ignoraria referências externas ao salvar em ZIP, resultando em imagens quebradas. O manipulador garante que cada arquivo vinculado seja armazenado junto ao HTML.

## Etapa 2: Carregar o conteúdo HTML

Você pode carregar HTML a partir de uma string, de um arquivo ou de uma URL. Neste exemplo o markup contém uma tag `<img>` que aponta para `logo.png`. Quando o documento for salvo, o Aspose.HTML solicitará ao manipulador o `logo.png`.

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **Dica:** Se a imagem estiver no disco, coloque-a na mesma pasta do ZIP de saída ou ajuste o atributo `src` para um caminho relativo que o manipulador possa resolver.

## Etapa 3: Anexar o manipulador ao `SaveOptions`

`SaveOptions` permite especificar o `ResourceHandler`. Quando você chamar `Save` posteriormente, o Aspose.HTML invocará o manipulador para cada recurso externo.

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## Etapa 4: Salvar o documento como um arquivo ZIP

Chamar `Save` com `SaveFormat.ZIP` cria um único arquivo que contém o HTML e todos os recursos capturados. O arquivo resultante pode ser aberto em qualquer navegador sem imagens ausentes.

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**Saída esperada:**  

`output.zip` contém:

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

Abra `output.html` a partir do ZIP em um navegador e você verá a imagem exibida corretamente.

## Considerações adicionais para recursos grandes

### Use um stream baseado em arquivo em vez de `MemoryStream`

`MemoryStream` funciona para imagens pequenas, mas pode esgotar a memória com recursos grandes. Substitua-o por um `FileStream` que grava diretamente na pasta temporária:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Build a unique temporary file name that preserves the original extension.
    string tempFile = Path.Combine(
        Path.GetTempPath(),
        Guid.NewGuid().ToString() + Path.GetExtension(resource.Uri));

    return new FileStream(tempFile, FileMode.Create, FileAccess.Write);
}
```

O Aspose.HTML inclui automaticamente os arquivos temporários no ZIP e os exclui após a operação de salvamento.

### Preservar a hierarquia de pastas

Se precisar que os recursos apareçam em subpastas (por exemplo, `images/logo.png`), defina a propriedade `RelativePath` no objeto `Resource` antes de retornar o stream:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### Manipulação de CSS e fontes

O mesmo manipulador captura arquivos CSS e fontes referenciados pelo HTML. Nenhum código extra é necessário; apenas certifique-se de que o markup aponta corretamente para esses recursos.

## Exemplo completo em funcionamento

Abaixo está o programa completo, pronto para ser executado. Substitua o valor de `outputDir` por uma pasta existente em sua máquina.

```csharp
using System;
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

class MyResourceHandler : ResourceHandler
{
    public override Stream HandleResource(Resource resource)
    {
        // Use a memory stream for demonstration purposes.
        return new MemoryStream();
    }
}

class Program
{
    static void Main()
    {
        // 1️⃣ Load HTML that references an external image.
        string html = @"<html>
<head><title>Demo</title></head>
<body>
    <h2>Hello, Aspose.HTML!</h2>
    <img src='logo.png' alt='Logo'>
</body>
</html>";

        HTMLDocument doc = new HTMLDocument(html);

        // 2️⃣ Configure save options with the custom handler.
        SaveOptions opts = new SaveOptions();
        opts.ResourceHandler = new MyResourceHandler();

        // 3️⃣ Define the output ZIP path.
        string outputDir = @"C:\Temp\AsposeDemo";
        Directory.CreateDirectory(outputDir);
        string zipPath = Path.Combine(outputDir, "output.zip");

        // 4️⃣ Save as ZIP – this bundles the HTML and the captured image.
        doc.Save(zipPath, SaveFormat.ZIP, opts);

        Console.WriteLine($"ZIP archive created at: {zipPath}");
    }
}
```

Executar o programa gera `output.zip` em `C:\Temp\AsposeDemo`. Extraia o arquivo e abra `output.html`; a imagem aparecerá exatamente como no markup original.

## Perguntas frequentes e casos de borda

| Pergunta | Resposta |
|----------|----------|
| **E se o arquivo de imagem estiver ausente no disco?** | O manipulador recebe uma solicitação para `logo.png`. Se o arquivo não puder ser aberto, o Aspose.HTML grava um stream vazio, resultando em uma referência de imagem quebrada. Adicione tratamento de erro dentro de `HandleResource` para registrar arquivos ausentes ou fornecer uma imagem de substituição. |
| **Posso controlar o nível de compressão do ZIP?** | `SaveFormat.ZIP` já aplica a compressão padrão ZIP. O Aspose.HTML não expõe uma configuração de nível de compressão; você precisaria pós‑processar o arquivo com uma biblioteca ZIP personalizada caso tenha requisitos especiais. |
| **É possível salvar diretamente em um stream em vez de um arquivo?** | Sim. Crie um `MemoryStream zipStream = new MemoryStream();` e chame `doc.Save(zipStream, SaveFormat.ZIP, opts);`. Em seguida, escreva `zipStream` em um banco de dados, em uma resposta HTTP ou em armazenamento na nuvem. |
| **Isso funciona no .NET Core / .NET 5+?** | Absolutamente. O Aspose.HTML tem como alvo o .NET Standard 2.0, portanto o mesmo código roda no .NET Core, .NET 5, .NET 6 e versões posteriores. |

## Conclusão

Agora você sabe como **salvar HTML com imagens usando um manipulador de recursos personalizado** e o recurso **criar ZIP a partir do HTML** do Aspose.HTML. A solução captura cada recurso externo, preserva a estrutura de pastas e funciona em todas as runtimes .NET suportadas.

A partir daqui você pode:

* **Agrupar recursos HTML** para modelos de e‑mail, documentação offline ou geradores de sites estáticos.  
* Estender o manipulador para gravar recursos em armazenamento na nuvem (Azure Blob, AWS S

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [save html as zip with a custom resource handler – step‑by‑step guide](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [Custom Resource Handler in Aspose HTML – Save to Stream Guide](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Create HTML Document C# – Complete Guide with Custom Resource Handler](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)