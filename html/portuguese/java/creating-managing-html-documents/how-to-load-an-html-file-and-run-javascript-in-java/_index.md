---
category: general
date: 2026-12-19
description: Aprenda a carregar um arquivo HTML e executar JavaScript em Java, executando
  o código após a página estar pronta com um simples atraso.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: pt
lastmod: 2026-12-19
og_description: Carregue o arquivo HTML e execute JavaScript em Java com este guia.
  Execute o código após o carregamento da página usando HtmlUnit e setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Carregue o arquivo HTML e execute JavaScript em Java – guia passo a passo
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to load an HTML file and run JavaScript in Java, executing
    code after the page is ready with a simple delay.
  headline: How to load an HTML file and run JavaScript in Java
  type: TechArticle
tags:
- HTML parsing
- Java
- JavaScript integration
title: Como carregar um arquivo HTML e executar JavaScript em Java
url: /pt/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como carregar um arquivo HTML e executar JavaScript em Java

Se você precisa **carregar um arquivo HTML** e executar um script depois que a página termina de carregar, este guia mostra exatamente como fazer isso em Java. Você verá um exemplo completo e executável que carrega um documento HTML local, agenda um trecho de JavaScript e imprime uma confirmação quando o script é executado.

Executar código após o carregamento de uma página é uma necessidade comum ao incorporar um navegador headless ou ao precisar extrair conteúdo dinâmico. Nos passos abaixo também abordamos como **executar código após a renderização da página**, como **executar quando o documento está pronto** e como **executar JavaScript em Java** com uma técnica configurável de **delay script execution Java**.

## O que você vai alcançar

- Carregar um arquivo HTML local usando a biblioteca HtmlUnit.  
- Usar `setTimeout` para **delay script execution Java** até que o DOM esteja pronto.  
- Imprimir uma mensagem do bloco JavaScript no console Java.  
- Entender abordagens alternativas e armadilhas comuns.

## Pré‑requisitos

- JDK 17 ou superior instalado.  
- Conhecimento básico de Java e Maven (ou Gradle) para gerenciamento de dependências.  
- Um arquivo HTML simples chamado `dynamic.html` colocado em uma pasta que você possa referenciar (por exemplo, `src/main/resources`).

---

## Etapa 1: Adicionar HtmlUnit ao seu projeto

HtmlUnit fornece um navegador headless que suporta totalmente JavaScript. Adicione a dependência Maven a seguir (ou a entrada equivalente no Gradle) ao seu projeto:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Dica:** Use a versão estável mais recente do HtmlUnit para se beneficiar de correções de segurança e suporte aprimorado a JavaScript.

## Etapa 2: Carregar o arquivo HTML

Crie uma classe Java com um método `main`. O primeiro passo é **carregar o arquivo HTML** em um objeto `HtmlPage`. HtmlUnit trata o arquivo como uma página web normal, portanto todos os scripts dentro dele ficam disponíveis para execução.

```java
import com.gargoylesoftware.htmlunit.*;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
import java.io.File;

public class HtmlLoader {
    public static void main(String[] args) {
        // Initialize the WebClient with JavaScript enabled
        try (WebClient webClient = new WebClient(BrowserVersion.CHROME)) {
            webClient.getOptions().setJavaScriptEnabled(true);
            webClient.getOptions().setThrowExceptionOnScriptError(false);

            // Step 2: Load the HTML file from the local file system
            File htmlFile = new File("src/main/resources/dynamic.html");
            String url = htmlFile.toURI().toURL().toString();
            HtmlPage page = webClient.getPage(url);

            // Wait for background JavaScript (e.g., AJAX) to finish
            webClient.waitForBackgroundJavaScriptStartingBefore(1000);
```

O `WebClient` age como um navegador, e `getPage` **carrega o arquivo HTML** enquanto analisa automaticamente o DOM.

## Etapa 3: Agendar um script para executar após a página estar pronta

Para **executar código após a página** carregar, usamos a função `window.setTimeout` do navegador. Isso imita o padrão clássico “execute quando o documento está pronto” usado no desenvolvimento web.

```java
            // Step 3: Run JavaScript after the document is ready
            String script = """
                // Your JavaScript code goes here
                console.log('Page loaded – script executed.');
                // Communicate back to Java via a custom alert
                alert('JavaScript has finished.');
                """;

            // Schedule the script with a zero‑delay (runs after current call stack)
            page.getEnclosingWindow().setTimeout(script, 0);

            // Allow the scheduled script to run
            webClient.waitForBackgroundJavaScript(1000);
```

**Por que usar `setTimeout`?**  
`setTimeout` com atraso `0` empurra o callback para o final da fila de eventos JavaScript, garantindo que o DOM esteja totalmente construído. Esta é a forma mais confiável de **execute when document ready** em um ambiente headless.

## Etapa 4: Capturar o resultado em Java

HtmlUnit encaminha chamadas `alert` para um `AlertHandler` Java. Ao instalar um handler personalizado, você pode capturar a mensagem impressa pelo bloco JavaScript.

```java
            // Step 4: Capture JavaScript alerts in Java
            webClient.setAlertHandler((page1, message) ->
                System.out.println("Alert from JavaScript: " + message)
            );

            // Give the alert a moment to fire
            Thread.sleep(500);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

Ao executar o programa, você deverá ver:

```
Alert from JavaScript: JavaScript has finished.
```

A mensagem no console confirma que a etapa **run JavaScript in Java** foi bem‑sucedida, e o script foi executado **após a página** terminar de carregar.

## Alternativa: Usar JavaFX WebView para scripts baseados em UI

Se você precisar de um navegador gráfico em vez de um headless, o `WebView` do JavaFX também suporta callbacks `setOnSucceeded` que permitem **executar código após a renderização da página**. O princípio é o mesmo — escutar o evento `Worker.State.SUCCEEDED` e então injetar JavaScript com `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

Essa abordagem é útil quando você precisa de verificação visual ou interação do usuário.

## Casos extremos e armadilhas comuns

| Situação | O que observar | Correção recomendada |
|-----------|-------------------|-----------------|
| **JavaScript desativado** | HtmlUnit tem JavaScript habilitado por padrão, mas um `WebClient` customizado pode desativá‑lo. | Garanta `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Atrasos longos em scripts** | Usar um timeout grande (ex.: `setTimeout(..., 5000)`) pode tornar os testes instáveis. | Mantenha o atraso mínimo; confie em `waitForBackgroundJavaScript` para sincronizar. |
| **Arquivo não encontrado** | Caminhos relativos podem variar entre IDE e linha de comando. | Use `File.toURI().toURL()` como mostrado para gerar um URL absoluto `file:`. |
| **Supressão de alertas** | HtmlUnit pode ignorar alerts se nenhum handler for definido. | Registre um `AlertHandler` antes de carregar a página. |

## Exemplo completo e executável

Abaixo está a classe Java completa que você pode copiar para um projeto Maven. Ela inclui todas as importações, a nota sobre a dependência HtmlUnit e os passos descritos acima.

```java
package com.example.htmlloader;

import com.gargoylesoftware.htmlunit.*;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
import java.io.File;

/**
 * Demonstrates how to load an HTML file and run JavaScript in Java.
 * The script is scheduled with setTimeout to ensure it runs after the document is ready.
 */
public class HtmlLoader {
    public static void main(String[] args) {
        // Create a WebClient that simulates Chrome
        try (WebClient webClient = new WebClient(BrowserVersion.CHROME)) {
            // Enable JavaScript and disable CSS for speed
            webClient.getOptions().setJavaScriptEnabled(true);
            webClient.getOptions().setCssEnabled(false);
            webClient.getOptions().setThrowExceptionOnScriptError(false);

            // Register an alert handler to capture JavaScript alerts
            webClient.setAlertHandler((page, message) ->
                System.out.println("Alert from JavaScript: " + message)
            );

            // Load the local HTML file
            File htmlFile = new File("src/main/resources/dynamic.html");
            String url = htmlFile.toURI().toURL().toString();
            HtmlPage page = webClient.getPage(url);

            // Wait for any background JavaScript (e.g., timers) to start
            webClient.waitForBackgroundJavaScriptStartingBefore(1000);

            // JavaScript to be executed


## O que você deve aprender a seguir?


Os tutoriais a seguir abordam tópicos intimamente relacionados que expandem as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Execute JavaScript in Java – Run JS from HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Run JavaScript in Java and Update HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Render HTML in Java – Complete Guide to Waiting for Page Load & Query Selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}