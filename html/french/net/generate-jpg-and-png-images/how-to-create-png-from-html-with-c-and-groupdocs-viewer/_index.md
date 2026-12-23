---
category: general
date: 2026-12-22
description: Créer un PNG à partir de HTML en utilisant C# et GroupDocs.Viewer. Apprenez
  à rendre le HTML en PNG, convertir le HTML en PNG et enregistrer le HTML en PNG
  en quelques lignes de code.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: fr
lastmod: 2026-12-22
og_description: Créer un PNG à partir de HTML en C#. Ce tutoriel montre comment rendre
  le HTML en PNG, convertir le HTML en PNG et enregistrer le HTML en PNG efficacement.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Créer un PNG à partir de HTML avec C# – guide rapide étape par étape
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
title: Comment créer un PNG à partir de HTML avec C# et GroupDocs.Viewer
url: /fr/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer un PNG à partir de HTML avec C# et GroupDocs.Viewer

Si vous devez **créer un PNG à partir de HTML** dans une application .NET, ce guide vous accompagne pas à pas. Vous verrez comment rendre le HTML en PNG, convertir le HTML en PNG et enregistrer le HTML en PNG en quelques lignes de code C#.

Rendre du HTML sous forme d'image est pratique lorsque vous souhaitez générer des miniatures, intégrer du contenu web dans des rapports ou archiver des pages sous forme de visuels statiques. L'exemple ci‑dessous utilise la bibliothèque officielle GroupDocs.Viewer pour .NET, de sorte que le code repose uniquement sur de véritables appels d'API.

## Prérequis

* SDK .NET 6.0 ou version ultérieure installé  
* Un IDE compatible C# (Visual Studio, Rider, VS Code, etc.)  
* Une licence valide de GroupDocs.Viewer pour .NET (l'essai gratuit fonctionne pour les tests)  
* Un fichier HTML (`styled.html`) que vous souhaitez convertir  

## Étape 1 : Installer le package NuGet GroupDocs.Viewer

Ouvrez un terminal dans le dossier de votre projet et exécutez :

```bash
dotnet add package GroupDocs.Viewer
```

Le package ajoute la classe `Viewer` et le type `ImageOptions` dont vous avez besoin pour **rendre du HTML en PNG**.

## Étape 2 : Configurer le projet et importer les espaces de noms

Créez une nouvelle application console ou ajoutez le code suivant à un projet existant :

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

### Pourquoi ces espaces de noms ?

* `GroupDocs.Viewer` fournit la classe `Viewer` qui analyse le HTML et d'autres types de documents.  
* `GroupDocs.Viewer.Options` contient `ImageOptions`, qui contrôle la façon dont le PNG est généré (taille, résolution, etc.).  

## Étape 3 : Expliquer chaque partie du code

### Initialiser le viewer

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*Le constructeur `Viewer` lit le fichier HTML et construit une représentation interne prête pour le rendu.*  
`LoadOptions.BasePath` indique au viewer où chercher les fichiers CSS, images ou polices liés, évitant les erreurs « resource not found ».

### Configurer les options de rendu d'image

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` n'expose pas de propriété `FontStyle` car le viewer respecte automatiquement les balises `<b>`, `<i>` et les déclarations CSS de font‑weight/‑style présentes dans le HTML source. Vous pouvez néanmoins contrôler la taille de sortie et le DPI, ce qui est utile pour des miniatures haute résolution.

### Rendre et enregistrer le PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

La méthode `View` écrit l'image rendue directement dans le `Stream` fourni. L'extension du fichier (`.png`) détermine le format de l'image, vous pouvez donc passer à `.jpeg` en modifiant simplement le chemin de sortie.

## Étape 4 : Exécuter le programme et vérifier la sortie

1. Compilez le projet : `dotnet build`  
2. Exécutez‑le : `dotnet run`  

Après la fin du programme, ouvrez `C:\Temp\styled.png`. Vous devriez voir un rendu pixel‑parfait de `styled.html`.

![HTML rendu en PNG](rendered-html.png "Résultat du rendu de styled.html en PNG")

*Texte alternatif pour l'image ci‑dessus : « HTML rendu en PNG avec GroupDocs.Viewer en C# »*  

## Variations courantes et cas limites

| Situation | Comment le gérer |
|-----------|-----------------|
| **Fichiers HTML volumineux** | Boucler sur `viewer.PageCount` et appeler `viewer.View(options, stream)` pour chaque page afin de générer plusieurs fichiers PNG. |
| **Ressources externes (CSS, images)** | Définir `LoadOptions.BasePath` sur le dossier contenant ces ressources (comme indiqué dans le code). |
| **Fond transparent requis** | Ajouter `options.BackgroundColor = System.Drawing.Color.Transparent;` – le PNG prend en charge la transparence. |
| **DPI différent** | Définir `options.Resolution = 300;` pour une sortie de qualité impression. |
| **Seule une partie de la page** | Utiliser `options.CropArea` pour définir le rectangle à capturer. |

**Astuce :** Lors de la conversion de nombreux fichiers HTML en lot, réutilisez une seule instance `Viewer` par fichier et libérez‑la rapidement. Cela réduit la pression mémoire dans les services de longue durée.

## Étape 5 : Nettoyer les ressources (facultatif)

La classe `Viewer` implémente `IDisposable`. L’envelopper dans un bloc `using`, comme montré ci‑dessus, garantit que les ressources non gérées (bibliothèques natives, poignées de fichiers) sont libérées dès que la conversion se termine.

Si vous préférez une libération explicite, vous pouvez écrire :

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

## Conclusion

Vous savez maintenant comment **créer un PNG à partir de HTML** en utilisant C# et GroupDocs.Viewer. La solution complète charge un fichier HTML, configure les options de rendu d'image et enregistre le résultat sous forme d'image PNG — le tout en quelques lignes de code concises.

### Que explorer ensuite

* **Rendre le HTML en JPEG** – changez l'extension de sortie en `.jpeg` et ajustez les paramètres de compression via `options.JpegQuality`.  
* **Conversion par lots** – parcourez un répertoire de fichiers HTML et appelez `ConvertHtmlToPng` pour chaque fichier.  
* **Point de terminaison ASP.NET Core** – renvoyez le flux PNG directement depuis une action de contrôleur pour un rendu à la volée.  

N'hésitez pas à expérimenter les options de rendu pour répondre aux exigences visuelles de votre projet. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités d'API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Créer un document HTML C# – Rendre le HTML en PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Créer un document HTML C# – Rendre en PNG avec une sortie haute qualité](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Rendre le HTML en PNG et enregistrer dans un ZIP avec C# – Guide complet](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}