---
category: general
date: 2026-12-19
description: Obtener la ruta src de la imagen en Java leyendo un archivo HTML, analizando
  con XPath y seleccionando el elemento por clase. Sigue una guía completa paso a
  paso.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: es
lastmod: 2026-12-19
og_description: Obtén el src de la imagen en Java rápidamente. Este tutorial muestra
  cómo leer un archivo HTML, analizarlo con XPath y encontrar elementos por clase.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Obtener src de imagen en Java – guía completa para analizar HTML y seleccionar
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
title: Obtener src de la imagen y encontrar elemento por clase en Java
url: /es/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Obtener src de imagen y encontrar elemento por clase en Java

Si necesitas **obtener src de imagen** de una página HTML mientras trabajas en Java, este tutorial te muestra exactamente cómo hacerlo. Al final de la guía podrás leer un archivo HTML, analizarlo con XPath y localizar elementos por su clase CSS, sin necesidad de herramientas externas.

Muchos desarrolladores comienzan extrayendo un elemento de precio o una miniatura, pero a menudo se tropiezan con la forma de combinar I/O de archivos, consultas XPath y selectores al estilo CSS en un único flujo de trabajo limpio. Este artículo recorre cada paso, explica por qué cada llamada a la API es importante y proporciona un ejemplo completo y ejecutable que puedes copiar y pegar en tu proyecto.

## Lo que aprenderás

* Cómo **read html file java** usando un analizador moderno.  
* Cómo **parse html with xpath** para localizar cualquier nodo.  
* Cómo **find element by class** con un selector tipo CSS.  
* Cómo **select element xpath** y extraer de forma segura el atributo `src`.  
* Problemas comunes como espacios de nombres ausentes, nodos nulos y cuestiones de codificación.

Solo necesitas Java 17 o superior y la biblioteca [HtmlUnit](https://htmlunit.sourceforge.io/) (o cualquier implementación DOM compatible). Los conceptos se aplican igualmente a Jsoup, Selenium o las APIs integradas `javax.xml`.

## Requisitos previos

| Requisito | Por qué es importante |
|-----------|-----------------------|
| Java 17+  | Proporciona `var` y un manejo mejorado de `Path`. |
| HtmlUnit 2.70+ (o similar) | Ofrece `HtmlDocument`, `HtmlNode`, XPath y soporte de selectores CSS en un solo paquete. |
| Conocimientos básicos de la estructura HTML | Te ayuda a crear consultas XPath o CSS precisas. |

Si prefieres Jsoup, reemplaza las llamadas `HtmlDocument`/`HtmlNode` por `Jsoup.parse(...)` y ajusta la sintaxis del selector en consecuencia; las ideas principales siguen siendo las mismas.

## Paso 1: Leer el archivo HTML en Java

Antes de poder consultar cualquier cosa, debes cargar el archivo en un objeto DOM. El siguiente código crea un `HtmlDocument` a partir de una ruta de archivo local.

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

**Por qué es importante:**  
Leer el archivo como cadena conserva la codificación original y permite que el analizador trabaje con una representación en memoria. Usar `Files.readString` (disponible desde Java 11) evita el código boiler‑plate de `InputStreamReader`.

> **Consejo profesional:** Si el HTML contiene un charset declarado diferente de UTF‑8, lee primero los bytes y permite que el analizador detecte la codificación:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Paso 2: Analizar HTML con XPath para localizar el precio

XPath sobresale en la navegación de estructuras jerárquicas. Para extraer un precio envuelto en `<div class="price">…</div>`, usa la siguiente consulta.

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

**Explicación:**  
* `//div[@class='price']` selecciona cualquier `<div>` cuyo atributo `class` sea igual a `"price"`.  
* `evaluate(doc)` devuelve un `NodeList`; tomamos el primer elemento porque esperamos un solo precio por página.  
* `getTextContent()` devuelve el texto bruto dentro del `<div>`, al que recortamos los espacios en blanco.

### Caso límite: múltiples clases

Si el elemento tiene varias clases, por ejemplo `<div class="price highlighted">`, la coincidencia exacta falla. Usa la función `contains` en su lugar:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Paso 3: Encontrar la imagen miniatura usando un selector estilo CSS

Cuando necesitas **find element by class** y también obtener la URL de la imagen, un selector CSS suele ser más conciso que XPath. `querySelector` de HtmlUnit funciona como el `document.querySelector` del navegador.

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

**Por qué funciona:**  
* `"img.thumbnail"` coincide con un elemento `<img>` que tiene la clase `"thumbnail"`.  
* `getAttribute("src")` devuelve el valor exacto del atributo `src`, que es la respuesta al problema de **get image src**.

### Cuando el `src` es relativo

Si el atributo `src` es una URL relativa (`/images/thumb.jpg`), probablemente querrás una URL absoluta para el procesamiento posterior:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Paso 4: Combinar XPath y selectores CSS en un único flujo de trabajo

A veces necesitas **select element xpath** para un nodo que no se expresa fácilmente con CSS, y luego **switch to CSS** para un elemento hijo. El siguiente patrón muestra ese enfoque híbrido.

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

**Conclusión clave:**  
*XPath* te brinda una segmentación jerárquica poderosa, mientras que los *selectores CSS* sobresalen en búsquedas rápidas basadas en clases. Mezclarlos te permite escribir código conciso y legible sin sacrificar flexibilidad.

## Problemas comunes y cómo evitarlos

| Problema | Síntomas | Solución |
|----------|----------|----------|
| Nodo nulo devuelto | `priceNode` o `thumbnailImg` es `null` | Verifica que el HTML realmente contenga la clase/atributo. Usa `contains(@class, '…')` para valores con múltiples clases. |
| Codificación incorrecta | Caracteres corruptos en `priceNode.getTextContent()` | Lee el archivo con el charset correcto, o permite que HtmlUnit lo detecte automáticamente. |
| `src` relativo | La salida muestra `/images/pic.jpg` en lugar de una URL completa | Resuelve contra la URL base del documento con `new URL(base, relative)`. |
| Conflictos de espacio de nombres (HTML basado en XML) | XPath lanza `XPathExpressionException` | Registra el espacio de nombres HTML o usa consultas del estilo `//*[local-name()='div']`. |

## Ejemplo completo y ejecutable

A continuación tienes un programa autónomo que puedes compilar y ejecutar con `javac`/`java`. Demuestra **read html file java**, **parse html with xpath**, **find element by class** y **get image src**, todo en un solo flujo.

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

**Salida esperada (suponiendo que el HTML de ejemplo contenga los nodos relevantes):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Si falta alguno de los nodos, el programa imprimirá un mensaje de error en `stderr`, facilitando la depuración.

## Conclusión

Ahora sabes cómo **get image src** y **find element by class** en Java mediante:

1. **Leer el archivo HTML** (`read html file java`).  
2. **Analizar el DOM con XPath** (`parse html with xpath`).  
3. **Seleccionar nodos vía selectores CSS** (`select element xpath` when

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que amplían las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos con explicaciones paso a paso para ayudarte a dominar funciones adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}