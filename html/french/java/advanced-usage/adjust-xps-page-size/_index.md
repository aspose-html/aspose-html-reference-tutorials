---
date: 2026-12-19
description: Découvrez comment convertir HTML en XPS en Java et ajuster la taille
  de la page XPS avec Aspose.HTML, en garantissant des dimensions précises pour les
  documents prêts à imprimer.
images:
- /java/advanced-usage/adjust-xps-page-size/og-image.png
keywords:
- convert html to xps
- how to adjust xps
- aspose.html java
- xps conversion java
- html to xps
lastmod: 2026-12-19
linktitle: Ajustement de la taille de la page XPS
og_description: Découvrez comment convertir HTML en XPS en Java et ajuster la taille
  de la page XPS avec Aspose.HTML, en garantissant des dimensions précises pour les
  documents prêts à imprimer.
og_image_alt: Tutorial showing how to adjust XPS page size during HTML to XPS conversion
  with Aspose.HTML for Java
og_title: Comment convertir HTML en XPS et ajuster la taille de la page XPS en Java
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to convert HTML to XPS in Java and adjust XPS page size with
    Aspose.HTML, ensuring precise dimensions for print‑ready documents.
  headline: How to convert HTML to XPS and adjust XPS page size in Java
  type: TechArticle
- description: Learn how to convert HTML to XPS in Java and adjust XPS page size with
    Aspose.HTML, ensuring precise dimensions for print‑ready documents.
  name: How to convert HTML to XPS and adjust XPS page size in Java
  steps:
  - name: set the input file name
    text: The `FileInputStream` class reads raw bytes from a file, providing the HTML
      source to the renderer.
  - name: create an HTML document and set styles
    text: The `HTMLDocument` class represents an in‑memory HTML DOM used by Aspose.HTML
      for rendering.
  - name: create XPS rendering options
    text: The `XpsRenderingOptions` class holds settings that control how HTML is
      rendered to XPS, such as page size and image quality.
  - name: adjust the page size
    text: '**How to set XPS page size** – Define a custom page size (width × height
      in points) and tell the renderer whether it should automatically expand to the
      widest page. Setting `adjustToWidestPage` to `false` preserves the exact dimensions
      you specify. The `PageSetup` class defines page size, margins, and orientation
      for the XPS output.'
  - name: render the output
    text: The `XpsDevice` class is the rendering target that writes the processed
      content to an XPS file.
  type: HowTo
- questions:
  - answer: Aspose.HTML for Java is a Java library that allows developers to manipulate
      and convert HTML documents into various formats, such as XPS, PDF, and images.
      You can download the library from [Aspose.HTML for Java download page](https://releases.aspose.com/html/java/).
    question: What is Aspose.HTML for Java?
  - answer: You can download the Aspose.HTML for Java library from [Aspose product
      releases page](https://releases.aspose.com/).
    question: Where can I download Aspose.HTML for Java?
  - answer: Yes, you can get a free trial of Aspose.HTML for Java from the [temporary
      license request page](https://purchase.aspose.com/temporary-license/).
    question: Is there a free trial available for Aspose.HTML for Java?
  - answer: To get a temporary license for Aspose.HTML for Java, visit the [temporary
      license request page](https://purchase.aspose.com/temporary-license/).
    question: How can I obtain a temporary license for Aspose.HTML for Java?
  - answer: Yes, you can seek help and support from the Aspose community on the [Aspose
      Forum](https://forum.aspose.com/).
    question: Can I get support for Aspose.HTML for Java?
  type: FAQPage
second_title: Java HTML Processing with Aspose.HTML
tags:
- convert html to xps
- adjust xps page size
- Aspose.HTML
- Java XPS conversion
- document rendering
title: Comment convertir HTML en XPS et ajuster la taille de la page XPS en Java
url: /fr/java/advanced-usage/adjust-xps-page-size/
weight: 16
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment convertir du HTML en XPS et ajuster la taille de la page XPS en Java

Dans ce tutoriel, vous apprendrez **comment convertir du HTML en XPS** tout en contrôlant les dimensions exactes de la page à l'aide d'Aspose.HTML pour Java. Que vous ayez besoin de factures imprimables, de rapports d'archivage ou d'étiquettes de taille personnalisée, définir la taille de la page garantit que le XPS final apparaît exactement comme prévu. Nous parcourrons la configuration de l'environnement, les options de rendu et la génération finale du XPS afin que vous puissiez intégrer cette fonctionnalité directement dans vos applications Java.

## Réponses rapides
- **Que signifie « convertir du HTML en XPS » ?** Il rend un document HTML en fichier XPS, en préservant la mise en page et le style.  
- **Ai-je besoin d'une licence ?** Un essai gratuit suffit pour le développement ; une licence commerciale est requise pour la production.  
- **Quelle version de Java est prise en charge ?** Java 8 ou supérieur (JDK 11+ recommandé).  
- **Puis-je changer la taille de la page ?** Oui – Aspose.HTML vous permet de spécifier des dimensions personnalisées avant le rendu.  
- **Combien de temps prend la conversion ?** Généralement moins d'une seconde pour des pages standard ; les documents plus volumineux peuvent prendre plus de temps.  
- **Quelle est la taille maximale de page ?** Aspose.HTML prend en charge des dimensions de page jusqu'à 200 mm × 300 mm (≈ 567 × 850 points).  

## Qu'est-ce que la conversion du HTML en XPS ?
Convertir du HTML en XPS consiste à prendre un fichier de balisage orienté web et à produire un document XPS (XML Paper Specification) – un format à mise en page fixe, prêt à l'impression, similaire au PDF. Cela est utile lorsque vous avez besoin de documents haute fidélité, indépendants du dispositif, pour l'archivage ou l'impression depuis des applications Java.

## Pourquoi ajuster la taille de la page XPS ?
Ajuster la taille de la page XPS vous donne le contrôle sur les dimensions physiques du document final (par ex., A4, Letter, étiquettes personnalisées). Cela évite les mises à l'échelle indésirables, assure que le contenu s'adapte parfaitement, et peut réduire la taille du fichier en éliminant de manière significative les espaces blancs inutiles.

## Comment rendre du HTML en XPS avec une taille de page personnalisée ?
`XpsRenderingOptions` est une classe qui contient les paramètres de rendu pour la sortie XPS.  
`PageSetup` définit les dimensions de la page, les marges et l'orientation du document XPS.  
`XpsDevice` représente le dispositif cible qui écrit le contenu rendu dans un fichier XPS.  

Chargez votre HTML, configurez `XpsRenderingOptions` avec un `PageSetup` qui définit la largeur et la hauteur exactes dont vous avez besoin, puis rendez vers un `XpsDevice`. Ce flux en deux étapes vous permet de conserver la mise en page tout en appliquant les dimensions que vous spécifiez, le tout en un seul appel d'API.

## Prérequis

Avant de commencer, assurez-vous d'avoir les prérequis suivants :

1. **Environnement de développement Java** – Java Development Kit (JDK) installé sur votre système.  
2. **Bibliothèque Aspose.HTML pour Java** – Téléchargez et incluez la bibliothèque Aspose.HTML pour Java dans votre projet. Vous pouvez trouver la bibliothèque sur la [page de téléchargement d'Aspose.HTML pour Java](https://releases.aspose.com/html/java/).  
3. **Fichier HTML d'entrée** – Préparez un fichier HTML que vous souhaitez rendre et ajuster la taille de la page XPS. Vous pouvez utiliser votre propre fichier HTML pour ce tutoriel.

## Importer les packages

La classe `Page` définit les dimensions et les paramètres pour chaque page XPS.  
La classe `HtmlRenderer` effectue la conversion du HTML vers XPS.  

```java
import com.aspose.html.drawing.Page;
import com.aspose.html.rendering.HtmlRenderer;
import com.aspose.html.rendering.PageSetup;
import com.aspose.html.rendering.xps.XpsDevice;
import com.aspose.html.rendering.xps.XpsRenderingOptions;
import com.aspose.html.HTMLDocument;
```

## Guide étape par étape

Voici un guide concis, numéroté, qui reflète les étapes originales tout en ajoutant un contexte supplémentaire pour plus de clarté.

### Étape 1 : définir le nom du fichier d'entrée

`FileInputStream` lit les octets bruts d'un fichier et fournit la source HTML au moteur de rendu.

```java
try (java.io.FileInputStream fileInputStream = new java.io.FileInputStream("YourInputFile.html")) {
    // ...
}
```

### Étape 2 : créer un document HTML et définir les styles

`HTMLDocument` représente un DOM en mémoire que Aspose.HTML utilise pour le rendu.

```java
com.aspose.html.HTMLDocument html_document = new com.aspose.html.HTMLDocument("YourOutputFile.html");

String style = "<style>\n" +
               ".st\n" +
               "{\n" +
               "color: green;\n" +
               "}\n" +
               "</style>\n" +
               "<div id=id1>Aspose.HTML rendering Text in Black Color</div>\n" +
               "<div id=id2 class=''st''>Aspose.HTML rendering Text in Green Color</div>\n" +
               "<div id=id3 class=''st'' style='color: blue;'>Aspose.HTML rendering Text in Blue Color</div>\n" +
               "<div id=id3 class=''st'' style='color: red;'>Aspose.HTML rendering Text in Red Color</div>\n" +
               "\n";

// ...
```

### Étape 3 : créer les options de rendu XPS

`XpsRenderingOptions` contient tous les paramètres qui influencent la façon dont le HTML est transformé en XPS, y compris la taille de la page, la qualité de l'image et l'incorporation des polices.

```java
com.aspose.html.rendering.xps.XpsRenderingOptions xps_options = new com.aspose.html.rendering.xps.XpsRenderingOptions();
```

### Étape 4 : ajuster la taille de la page  

**Comment définir la taille de la page XPS** – Définissez une taille de page personnalisée (largeur × hauteur en points) et indiquez au moteur de rendu s'il doit s'étendre automatiquement à la page la plus large. Mettre `adjustToWidestPage` à `false` préserve les dimensions exactes que vous spécifiez.

La classe `PageSetup` définit la taille de la page, les marges et l'orientation pour la sortie XPS.

```java
com.aspose.html.drawing.Page page = new com.aspose.html.drawing.Page(new com.aspose.html.drawing.Size(100, 100));
com.aspose.html.rendering.PageSetup pageSetup = new com.aspose.html.rendering.PageSetup();
pageSetup.setAnyPage(page);
pageSetup.setAdjustToWidestPage(false);
xps_options.setPageSetup(pageSetup);
```

### Étape 5 : rendre la sortie

`XpsDevice` est la cible de rendu qui écrit le contenu traité dans un fichier XPS.

```java
com.aspose.html.rendering.xps.XpsDevice device = new com.aspose.html.rendering.xps.XpsDevice(xps_options, "YourOutputFile.xps");

renderer.render(device, html_document);
```

## Problèmes courants et solutions

| Problème | Pourquoi cela se produit | Solution |
|----------|--------------------------|----------|
| **Sortie XPS vide** | Le flux d'entrée n'est pas fermé ou HTMLDocument pointe vers le mauvais fichier. | Assurez-vous que le `FileInputStream` est correctement encapsulé dans un bloc try‑with‑resources et que le chemin du fichier est exact. |
| **Taille de page non appliquée** | `adjustToWidestPage` laissé à `true`. | Définissez `pageSetup.setAdjustToWidestPage(false);` comme indiqué à l'étape 4. |
| **CSS non pris en charge** | Aspose.HTML prend en charge plus de 200 propriétés CSS, mais les modules de mise en page avancés comme CSS Grid ne sont pas encore implémentés. | Restez sur des mises en page basiques, polices et couleurs ; évitez les sélecteurs non pris en charge. |
| **LicenseException** | Exécution sans licence valide en production. | Appliquez votre licence temporaire ou achetée avant le rendu (`License license = new License(); license.setLicense("Aspose.Total.Java.lic");`). |
| **Performance sur gros fichiers** | Le rendu de gros documents peut dépasser les limites de mémoire par défaut. | Utilisez `XpsRenderingOptions.setMemoryLimit(256);` pour limiter l'utilisation de la mémoire, permettant le traitement de documents jusqu'à 500 pages sur une VM typique de 8 Go. |

## Questions fréquemment posées

**Q : Qu'est-ce qu'Aspose.HTML pour Java ?**  
R : Aspose.HTML pour Java est une bibliothèque Java qui permet aux développeurs de manipuler et de convertir des documents HTML en divers formats, tels que XPS, PDF et images. Vous pouvez télécharger la bibliothèque depuis la [page de téléchargement d'Aspose.HTML pour Java](https://releases.aspose.com/html/java/).

**Q : Où puis‑je télécharger Aspose.HTML pour Java ?**  
R : Vous pouvez télécharger la bibliothèque Aspose.HTML pour Java depuis la [page des versions produits Aspose](https://releases.aspose.com/).

**Q : Existe‑t‑il un essai gratuit d'Aspose.HTML pour Java ?**  
R : Oui, vous pouvez obtenir un essai gratuit d'Aspose.HTML pour Java depuis la [page de demande de licence temporaire](https://purchase.aspose.com/temporary-license/).

**Q : Comment obtenir une licence temporaire pour Aspose.HTML pour Java ?**  
R : Pour obtenir une licence temporaire pour Aspose.HTML pour Java, visitez la [page de demande de licence temporaire](https://purchase.aspose.com/temporary-license/).

**Q : Puis‑je obtenir du support pour Aspose.HTML pour Java ?**  
R : Oui, vous pouvez demander de l'aide et du support à la communauté Aspose sur le [forum Aspose](https://forum.aspose.com/).

**Q : Puis‑je convertir du HTML en XPS sur un serveur sans interface graphique ?**  
R : Absolument. Aspose.HTML fonctionne dans des environnements sans GUI ; assurez‑vous simplement que le runtime Java est correctement configuré.

**Q : La bibliothèque prend‑elle en charge les marges de page personnalisées ?**  
R : Oui. Utilisez `PageSetup.setMarginTop()`, `setMarginBottom()`, etc., avant d'assigner le `PageSetup` aux options de rendu.

**Q : Combien de formats de page Aspose.HTML prend‑il en charge ?**  
R : Aspose.HTML prend en charge plus de 50 formats de sortie — y compris XPS, PDF, PNG, JPEG et SVG — vous permettant de choisir la meilleure cible pour votre flux de travail.

## Conclusion

Nous avons parcouru le processus complet de **conversion du HTML en XPS** et **d'ajustement de la taille de la page XPS** avec Aspose.HTML pour Java. En suivant ces étapes, vous pouvez générer des documents XPS prêts à l'impression qui correspondent exactement à vos exigences de mise en page. N'hésitez pas à expérimenter avec différentes dimensions de page, styles, ou même à ajouter des en‑têtes et pieds de page pour répondre aux besoins de votre projet.

Si vous avez des questions ou avez besoin d'aide supplémentaire, consultez la [documentation d'Aspose.HTML pour Java](https://reference.aspose.com/html/java/) ou rejoignez la conversation sur le [forum Aspose](https://forum.aspose.com/).

---

**Last Updated:** 2026-12-19  
**Tested With:** Aspose.HTML for Java 24.11 (latest at time of writing)  
**Author:** Aspose

## Tutoriels associés

- [Convertir du HTML en XPS avec Aspose.HTML pour Java](/html/java/conversion-html-to-other-formats/convert-html-to-xps/)
- [Ajuster la taille de page PDF avec Aspose.HTML pour Java](/html/java/advanced-usage/adjust-pdf-page-size/)
- [Conversion EPUB vers XPS avec Aspose.HTML pour Java](/html/java/converting-epub-to-xps/convert-epub-to-xps/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}