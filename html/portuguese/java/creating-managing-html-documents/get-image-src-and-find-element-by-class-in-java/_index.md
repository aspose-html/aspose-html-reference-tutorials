---
category: general
date: 2026-12-19
description: Obtenha o src da imagem em Java lendo um arquivo HTML, analisando com
  XPath e selecionando o elemento por classe. Siga um guia completo passo a passo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: pt
lastmod: 2026-12-19
og_description: Obtenha o src da imagem em Java rapidamente. Este tutorial mostra
  como ler um arquivo HTML, analisá‑lo com XPath e encontrar elementos por classe.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Obtenha o src da imagem em Java – guia completo para analisar HTML e selecionar
  elementos
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  headline: Get image src and find element by class in Java
  type: TechArticle
- description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  name: Get image src and find element by class in Java
  steps:
  - name: '**Reading the HTML file** (`read html file java`).'
    text: '**Reading the HTML file** (`read html file java`).'
  - name: '**Parsing the DOM with XPath** (`parse html with xpath`).'
    text: '**Parsing the DOM with XPath** (`parse html with xpath`).'
  - name: '**Selecting nodes via CSS selectors** (`select element xpath` when'
    text: '**Selecting nodes via CSS selectors** (`select element xpath` when'
  type: HowTo
tags:
- Java
- HTML parsing
- XPath
- DOM manipulation
title: Obter o src da imagem e encontrar elemento por classe em Java
url: /pt/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Obter src da imagem e encontrar elemento por classe em Java

Se você precisa **obter src da imagem** de uma página HTML enquanto trabalha em Java, este tutorial mostra exatamente como fazer isso. Ao final do guia você será capaz de ler um arquivo HTML, analisá‑lo com XPath e localizar elementos pela sua classe CSS — sem ferramentas externas.

Muitos desenvolvedores começam raspando um elemento de preço ou uma miniatura, mas frequentemente se deparam com dificuldades ao combinar I/O de arquivos, consultas XPath e seletores no estilo CSS em um fluxo de trabalho único e limpo. Este artigo percorre cada passo, explica por que cada chamada de API é importante e fornece um exemplo completo e executável que você pode copiar‑colar no seu projeto.

## O que você vai aprender

* Como **read html file java** usando um analisador moderno.  
* Como **parse html with xpath** para localizar qualquer nó.  
* Como **find element by class** com um seletor semelhante a CSS.  
* Como **select element xpath** e extrair com segurança o atributo `src`.  
* Armadilhas comuns como namespaces ausentes, nós nulos e problemas de codificação.

Você só precisa de Java 17 ou superior e da biblioteca [HtmlUnit](https://htmlunit.sourceforge.io/) (ou qualquer implementação DOM compatível). Os conceitos se aplicam igualmente ao Jsoup, Selenium ou às APIs nativas `javax.xml`.

## Pré‑requisitos

| Requisito | Por que importa |
|-----------|-----------------|
| Java 17+  | Fornece `var` e tratamento aprimorado de `Path`. |
| HtmlUnit 2.70+ (ou similar) | Disponibiliza `HtmlDocument`, `HtmlNode`, XPath e suporte a seletores CSS em um único pacote. |
| Conhecimento básico de estrutura HTML | Ajuda a criar consultas XPath ou CSS precisas. |

Se preferir Jsoup, substitua as chamadas `HtmlDocument`/`HtmlNode` por `Jsoup.parse(...)` e ajuste a sintaxe do seletor de acordo — as ideias centrais permanecem as mesmas.

## Etapa 1: Ler o arquivo HTML em Java

Antes de consultar qualquer coisa, você deve carregar o arquivo em um objeto DOM. O código a seguir cria um `HtmlDocument` a partir de um caminho de arquivo local.

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import java.nio.file.Files;
import java.nio.file.Path;

// Step 1: Load the HTML document from disk
Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");

// HtmlUnit can parse a raw string; we read the file as UTF‑8.
String htmlContent = Files.readString(htmlPath);
HtmlDocument doc = new HtmlDocument(htmlContent);
```

**Por que isso importa:**  
Ler o arquivo como string preserva a codificação original e permite que o analisador trabalhe com uma representação em memória. Usar `Files.readString` (disponível desde Java 11) evita o boiler‑plate de `InputStreamReader`.

> **Dica profissional:** Se o HTML contém um charset declarado diferente de UTF‑8, leia os bytes primeiro e deixe o analisador detectar a codificação:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Etapa 2: Analisar HTML com XPath para localizar o preço

XPath se destaca na navegação de estruturas hierárquicas. Para extrair um preço envolto em `<div class="price">…</div>`, use a consulta a seguir.

```java
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

// Step 2: Find the price element using an XPath query
XPath xpath = new XPath("//div[@class='price']");
HtmlNode priceNode = (HtmlNode) xpath.evaluate(doc).item(0);

if (priceNode == null) {
    System.err.println("Price element not found – check the class name or HTML structure.");
} else {
    System.out.println("Price: " + priceNode.getTextContent().trim());
}
```

**Explicação:**  
* `//div[@class='price']` seleciona qualquer `<div>` cujo atributo `class` seja exatamente `"price"`.  
* `evaluate(doc)` devolve um `NodeList`; pegamos o primeiro item porque esperamos um único preço por página.  
* `getTextContent()` devolve o texto bruto dentro do `<div>`, que nós fazemos `trim` para remover espaços em branco.

### Caso especial: múltiplas classes

Se o elemento possui várias classes, por exemplo `<div class="price highlighted">`, a correspondência exata falha. Use a função `contains` em vez disso:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Etapa 3: Encontrar a imagem miniatura usando um seletor no estilo CSS

Quando você precisa **find element by class** e também recuperar a URL da imagem, um seletor CSS costuma ser mais conciso que XPath. O `querySelector` do HtmlUnit funciona como o `document.querySelector` do navegador.

```java
// Step 3: Find the thumbnail image using a CSS selector query
HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");

if (thumbnailImg == null) {
    System.err.println("Thumbnail image not found – verify the selector.");
} else {
    // Step 4: Get the image src attribute (the core “get image src” operation)
    String imgSrc = thumbnailImg.getAttribute("src");
    System.out.println("Thumbnail src: " + imgSrc);
}
```

**Por que isso funciona:**  
* `"img.thumbnail"` corresponde a um elemento `<img>` que possui a classe `"thumbnail"`.  
* `getAttribute("src")` devolve o valor exato do atributo `src`, que é a resposta ao problema de **get image src**.

### Quando o `src` é relativo

Se o atributo `src` for uma URL relativa (`/images/thumb.jpg`), provavelmente você desejará uma URL absoluta para processamento posterior:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Etapa 4: Combinar seletores XPath e CSS em um fluxo único

Às vezes você precisa **select element xpath** para um nó que não é facilmente expresso com CSS, e então mudar para CSS para um elemento filho. O padrão a seguir demonstra essa abordagem híbrida.

```java
// Locate a product container with XPath
XPath productXPath = new XPath("//div[contains(@class, 'product')]");
HtmlNode productNode = (HtmlNode) productXPath.evaluate(doc).item(0);

if (productNode != null) {
    // Within the product container, use CSS to find the thumbnail
    HtmlNode img = productNode.querySelector("img.thumbnail");
    if (img != null) {
        String src = img.getAttribute("src");
        System.out.println("Product thumbnail src: " + src);
    }
}
```

**Ponto principal:**  
*XPath* oferece direcionamento hierárquico poderoso, enquanto *seletores CSS* são excelentes para buscas rápidas baseadas em classes. Misturá‑los permite escrever código conciso e legível sem sacrificar flexibilidade.

## Armadilhas comuns e como evitá‑las

| Problema | Sintomas | Solução |
|----------|----------|---------|
| Nó nulo retornado | `priceNode` ou `thumbnailImg` é `null` | Verifique se o HTML realmente contém a classe/atributo. Use `contains(@class, '…')` para valores com múltiplas classes. |
| Codificação errada | Caracteres estranhos em `priceNode.getTextContent()` | Leia o arquivo com o charset correto ou deixe o HtmlUnit detectar automaticamente. |
| `src` relativo | Saída mostra `/images/pic.jpg` em vez de URL completa | Resolva contra a URL base do documento com `new URL(base, relative)`. |
| Conflitos de namespace (HTML baseado em XML) | XPath lança `XPathExpressionException` | Registre o namespace HTML ou use consultas no estilo `//*[local-name()='div']`. |

## Exemplo completo e executável

Abaixo está um programa autônomo que você pode compilar e executar com `javac`/`java`. Ele demonstra **read html file java**, **parse html with xpath**, **find element by class** e **get image src** — tudo em um único fluxo.

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCharsets;

public class HtmlExtractor {

    public static void main(String[] args) throws Exception {
        // ----- Step 1: Load the HTML file -----
        Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");
        String html = Files.readString(htmlPath, StandardCharsets.UTF_8);
        HtmlDocument doc = new HtmlDocument(html);

        // ----- Step 2: Extract price with XPath -----
        XPath priceXPath = new XPath("//div[contains(@class, 'price')]");
        HtmlNode priceNode = (HtmlNode) priceXPath.evaluate(doc).item(0);
        if (priceNode != null) {
            System.out.println("Price: " + priceNode.getTextContent().trim());
        } else {
            System.err.println("Price element not found.");
        }

        // ----- Step 3: Find thumbnail image with CSS selector -----
        HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");
        if (thumbnailImg != null) {
            String src = thumbnailImg.getAttribute("src");
            // Resolve relative URLs if needed
            String base = doc.getUrl().toString(); // may be null for local files
            if (base != null && !src.startsWith("http")) {
                src = new java.net.URL(new java.net.URL(base), src).toString();
            }
            System.out.println("Thumbnail src: " + src);
        } else {
            System.err.println("Thumbnail image not found.");
        }
    }
}
```

**Saída esperada (supondo que o HTML de exemplo contenha os nós relevantes):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Se algum nó estiver ausente, o programa imprime uma mensagem de erro em `stderr`, facilitando a depuração.

## Conclusão

Agora você sabe como **get image src** e **find element by class** em Java ao:

1. **Ler o arquivo HTML** (`read html file java`).  
2. **Analisar o DOM com XPath** (`parse html with xpath`).  
3. **Selecionar nós via seletores CSS** (`select element xpath` quando  

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}