---
category: general
date: 2026-12-19
description: Aprende a cargar un archivo HTML y ejecutar JavaScript en Java, ejecutando
  código después de que la página esté lista con un simple retraso.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: es
lastmod: 2026-12-19
og_description: Cargue un archivo HTML y ejecute JavaScript en Java con esta guía.
  Ejecute código después de que la página se cargue usando HtmlUnit y setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Cargar archivo HTML y ejecutar JavaScript en Java – guía paso a paso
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
title: Cómo cargar un archivo HTML y ejecutar JavaScript en Java
url: /es/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cómo cargar un archivo HTML y ejecutar JavaScript en Java

Si necesitas **cargar un archivo HTML** y ejecutar un script después de que la página termine de cargarse, esta guía te muestra exactamente cómo hacerlo en Java. Verás un ejemplo completo y ejecutable que carga un documento HTML local, programa un fragmento de JavaScript y muestra una confirmación una vez que el script se ejecuta.

Ejecutar código después de que una página se cargue es un requisito común cuando integras un navegador sin cabeza o necesitas extraer contenido dinámico. En los pasos siguientes también cubrimos cómo **ejecutar código después de la página** al renderizar, cómo **ejecutar cuando el documento está listo**, y cómo **ejecutar JavaScript en Java** con una técnica configurable de **retraso de ejecución de script Java**.

## Lo que lograrás

- Cargar un archivo HTML local usando la biblioteca HtmlUnit.
- Usar `setTimeout` para **retrasar la ejecución del script Java** hasta que el DOM esté listo.
- Imprimir un mensaje del bloque JavaScript en la consola de Java.
- Entender enfoques alternativos y errores comunes.

## Requisitos previos

- JDK 17 o superior instalado.
- Conocimientos básicos de Java y Maven (o Gradle) para la gestión de dependencias.
- Un archivo HTML simple llamado `dynamic.html` ubicado en una carpeta que puedas referenciar (p.ej., `src/main/resources`).

---

## Paso 1: Añadir HtmlUnit a tu proyecto

HtmlUnit proporciona un navegador sin cabeza que soporta completamente JavaScript. Añade la siguiente dependencia Maven (o la entrada equivalente en Gradle) a tu proyecto:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Consejo profesional:** Usa la versión estable más reciente de HtmlUnit para beneficiarte de parches de seguridad y un mejor soporte de JavaScript.

## Paso 2: Cargar el archivo HTML

Crea una clase Java con un método `main`. El primer paso es **cargar el archivo HTML** en un objeto `HtmlPage`. HtmlUnit trata el archivo como una página web normal, por lo que todos los scripts dentro de él están disponibles para su ejecución.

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

El `WebClient` actúa como un navegador, y `getPage` **carga el archivo HTML** mientras analiza automáticamente el DOM.

## Paso 3: Programar un script para ejecutar después de que la página esté lista

Para **ejecutar código después de la página** al cargarse, usamos la función `window.setTimeout` del navegador. Esto imita el patrón clásico de “ejecutar cuando el documento está listo” usado en desarrollo web.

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

**¿Por qué usar `setTimeout`?**  
`setTimeout` con un retraso de `0` envía la devolución de llamada al final de la cola de eventos de JavaScript, asegurando que el DOM esté completamente construido. Esta es la forma más fiable de **ejecutar cuando el documento está listo** en un entorno sin cabeza.

## Paso 4: Capturar el resultado en Java

HtmlUnit reenvía las llamadas a `alert` a un `AlertHandler` de Java. Al instalar un manejador personalizado, puedes capturar el mensaje impreso desde el bloque JavaScript.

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

Al ejecutar el programa, deberías ver:

```
Alert from JavaScript: JavaScript has finished.
```

El mensaje en la consola confirma que el paso de **ejecutar JavaScript en Java** tuvo éxito, y el script se ejecutó **después de la página** una vez que terminó de cargarse.

## Alternativa: Usar JavaFX WebView para scripts basados en UI

Si necesitas un navegador gráfico en lugar de uno sin cabeza, `WebView` de JavaFX también soporta callbacks `setOnSucceeded` que te permiten **ejecutar código después de la página** al renderizar. El principio es el mismo: escuchar el evento `Worker.State.SUCCEEDED` y luego inyectar JavaScript con `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

Este enfoque es útil cuando necesitas verificación visual o interacción del usuario.

## Casos límite y errores comunes

| Situación | Qué observar | Solución recomendada |
|-----------|--------------|----------------------|
| **JavaScript deshabilitado** | HtmlUnit tiene JavaScript habilitado por defecto, pero un `WebClient` personalizado puede desactivarlo. | Asegúrate de `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Retrasos grandes en scripts** | Usar un tiempo de espera grande (p.ej., `setTimeout(..., 5000)`) puede hacer que las pruebas sean inestables. | Mantén el retraso al mínimo; confía en `waitForBackgroundJavaScript` para sincronizar. |
| **Archivo no encontrado** | Las rutas relativas pueden diferir entre el IDE y la línea de comandos. | Usa `File.toURI().toURL()` como se muestra para generar una URL `file:` absoluta. |
| **Supresión de alertas** | HtmlUnit puede suprimir alertas si no se establece un manejador. | Registra un `AlertHandler` antes de cargar la página. |

## Ejemplo completo y ejecutable

A continuación se muestra la clase Java completa que puedes copiar en un proyecto Maven. Incluye todas las importaciones, la nota de dependencia de HtmlUnit y los pasos descritos arriba.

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


## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Ejecutar JavaScript en Java – Ejecutar JS desde HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Ejecutar JavaScript en Java y actualizar HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Renderizar HTML en Java – Guía completa para esperar la carga de la página y selector de consultas](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}