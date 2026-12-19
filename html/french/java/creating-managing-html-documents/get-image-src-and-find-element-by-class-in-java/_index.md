---
category: general
date: 2026-12-19
description: Obtenez le src de l'image en Java en lisant un fichier HTML, en l'analysant
  avec XPath et en sélectionnant l'élément par classe. Suivez un guide complet étape
  par étape.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: fr
lastmod: 2026-12-19
og_description: Obtenez le src de l'image en Java rapidement. Ce tutoriel montre comment
  lire un fichier HTML, le parser avec XPath et trouver des éléments par classe.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Obtenir le src d’une image en Java – guide complet pour analyser le HTML
  et sélectionner les éléments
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
title: Obtenir le src de l’image et trouver l’élément par classe en Java
url: /fr/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Obtenir le src d’une image et trouver un élément par classe en Java

Si vous devez **obtenir le src d’une image** à partir d’une page HTML en travaillant avec Java, ce tutoriel vous montre exactement comment le faire. À la fin du guide, vous serez capable de lire un fichier HTML, de le parser avec XPath et de localiser des éléments par leur classe CSS — sans outils externes requis.

De nombreux développeurs commencent par extraire un élément de prix ou une image miniature, mais ils se heurtent souvent à la façon de combiner la lecture de fichiers, les requêtes XPath et les sélecteurs de type CSS dans un flux de travail unique et propre. Cet article parcourt chaque étape, explique pourquoi chaque appel d’API est important et fournit un exemple complet et exécutable que vous pouvez copier‑coller dans votre projet.

## Ce que vous allez apprendre

* Comment **read html file java** en utilisant un parseur moderne.  
* Comment **parse html with xpath** pour localiser n’importe quel nœud.  
* Comment **find element by class** avec un sélecteur de type CSS.  
* Comment **select element xpath** et extraire en toute sécurité l’attribut `src`.  
* Les pièges courants tels que les espaces de noms manquants, les nœuds nuls et les problèmes d’encodage.

Vous avez seulement besoin de Java 17 ou plus récent et de la bibliothèque [HtmlUnit](https://htmlunit.sourceforge.io/) (ou de toute implémentation DOM compatible). Les concepts s’appliquent de la même façon à Jsoup, Selenium ou aux API intégrées `javax.xml`.

## Prérequis

| Exigence | Pourquoi c’est important |
|----------|---------------------------|
| Java 17+ | Fournit `var` et une gestion améliorée de `Path`. |
| HtmlUnit 2.70+ (ou similaire) | Fournit `HtmlDocument`, `HtmlNode`, XPath et le support des sélecteurs CSS dans un seul package. |
| Connaissances de base de la structure HTML | Vous aide à créer des requêtes XPath ou CSS précises. |

Si vous préférez Jsoup, remplacez les appels `HtmlDocument`/`HtmlNode` par `Jsoup.parse(...)` et ajustez la syntaxe du sélecteur en conséquence — les idées principales restent les mêmes.

## Étape 1 : Lire le fichier HTML en Java

Avant de pouvoir interroger quoi que ce soit, vous devez charger le fichier dans un objet DOM. Le code suivant crée un `HtmlDocument` à partir d’un chemin de fichier local.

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

**Pourquoi c’est important :**  
Lire le fichier sous forme de chaîne préserve l’encodage original et permet au parseur de travailler avec une représentation en mémoire. L’utilisation de `Files.readString` (disponible depuis Java 11) évite le code boiler‑plate de `InputStreamReader`.

> **Astuce :** Si le HTML contient un charset déclaré différent de UTF‑8, lisez d’abord les octets et laissez le parseur détecter l’encodage :

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Étape 2 : Parser le HTML avec XPath pour localiser le prix

XPath excelle dans la navigation de structures hiérarchiques. Pour extraire un prix encapsulé dans `<div class="price">…</div>`, utilisez la requête suivante.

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

**Explication :**  
* `//div[@class='price']` sélectionne tout `<div>` dont l’attribut `class` vaut exactement `"price"`.  
* `evaluate(doc)` renvoie un `NodeList` ; nous prenons le premier élément car nous nous attendons à un seul prix par page.  
* `getTextContent()` renvoie le texte brut à l’intérieur du `<div>`, que nous tronquons pour enlever les espaces blancs.

### Cas particulier : plusieurs classes

Si l’élément possède plusieurs classes, par ex. `<div class="price highlighted">`, la correspondance exacte échoue. Utilisez la fonction `contains` à la place :

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Étape 3 : Trouver l’image miniature avec un sélecteur de type CSS

Lorsque vous devez **find element by class** et récupérer l’URL de l’image, un sélecteur CSS est souvent plus concis qu’XPath. `querySelector` d’HtmlUnit fonctionne comme `document.querySelector` du navigateur.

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

**Pourquoi cela fonctionne :**  
* `"img.thumbnail"` correspond à un élément `<img>` qui possède la classe `"thumbnail"`.  
* `getAttribute("src")` renvoie la valeur exacte de l’attribut `src`, qui est la réponse au problème **get image src**.

### Quand le `src` est relatif

Si l’attribut `src` est une URL relative (`/images/thumb.jpg`), vous voudrez probablement obtenir une URL absolue pour le traitement en aval :

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Étape 4 : Combiner XPath et sélecteurs CSS dans un même flux de travail

Parfois vous devez **select element xpath** pour un nœud qui n’est pas facilement exprimable en CSS, puis passer à CSS pour un élément enfant. Le modèle suivant illustre cette approche hybride.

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

**Leçon principale :**  
*XPath* vous offre un ciblage hiérarchique puissant, tandis que les *sélecteurs CSS* excellent pour les recherches rapides basées sur les classes. Les combiner vous permet d’écrire du code concis et lisible sans sacrifier la flexibilité.

## Pièges courants et comment les éviter

| Problème | Symptômes | Solution |
|----------|-----------|----------|
| Nœud nul retourné | `priceNode` ou `thumbnailImg` est `null` | Vérifiez que le HTML contient réellement la classe/l’attribut. Utilisez `contains(@class, '…')` pour les valeurs multi‑classes. |
| Mauvais encodage | Caractères corrompus dans `priceNode.getTextContent()` | Lisez le fichier avec le charset correct, ou laissez HtmlUnit détecter automatiquement. |
| `src` relatif | La sortie montre `/images/pic.jpg` au lieu d’une URL complète | Résolvez par rapport à l’URL de base du document avec `new URL(base, relative)`. |
| Conflits d’espaces de noms (HTML basé sur XML) | XPath lève `XPathExpressionException` | Enregistrez l’espace de noms HTML ou utilisez des requêtes du type `//*[local-name()='div']`. |

## Exemple complet, exécutable

Voici un programme autonome que vous pouvez compiler et exécuter avec `javac`/`java`. Il démontre **read html file java**, **parse html with xpath**, **find element by class** et **get image src** — le tout en un seul flux.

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

**Sortie attendue (en supposant que le HTML d’exemple contient les nœuds pertinents) :**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Si l’un des nœuds est absent, le programme affiche un message d’erreur sur `stderr`, ce qui facilite le débogage.

## Conclusion

Vous savez maintenant comment **get image src** et **find element by class** en Java en :

1. **Lis​ant le fichier HTML** (`read html file java`).  
2. **Parse​ant le DOM avec XPath** (`parse html with xpath`).  
3. **Sélectionnant les nœuds via des sélecteurs CSS** (`select element xpath` when

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets et fonctionnels avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités d’API supplémentaires et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}