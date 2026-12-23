---
category: general
date: 2026-12-22
description: Convertir un docx en png en C# avec GroupDocs.Viewer et l'anticrénelage.
  Apprenez à exporter un document Word au format PNG rapidement et de manière fiable.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert docx to png
- export word document as png
- how to export word to image format
- GroupDocs Viewer C#
- image rendering options
language: fr
lastmod: 2026-12-22
og_description: Convertir un docx en png en C# avec un exemple complet de code. Ce
  tutoriel montre comment exporter un document Word au format PNG en utilisant l'anticrénelage
  pour des résultats nets.
og_image_alt: Screenshot of a Word page rendered as a PNG image after conversion
og_title: Convertir docx en png en C# – guide étape par étape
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
title: Convertir docx en png en C# – guide complet de programmation
url: /fr/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-complete-programming-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Convertir docx en png en C# – guide complet de programmation

Si vous devez **convertir docx en png**, ce guide vous montre exactement comment le faire. Vous apprendrez une méthode fiable pour **exporter un document Word en png** tout en conservant des bords lisses sur chaque plateforme.

Nous parcourrons chaque étape requise, de l’installation du package NuGet à la gestion des problèmes courants tels que les fichiers manquants ou les particularités de rendu propres à chaque plateforme. À la fin du tutoriel, vous disposerez d’une application console autonome qui produit des images PNG de haute qualité à partir de n’importe quel fichier DOCX.

## Ce que vous apprendrez

* Comment charger un fichier `.docx` avec la bibliothèque **GroupDocs.Viewer** pour .NET.  
* Comment configurer `ImageViewOptions` pour l'anticrénelage.  
* Comment rendre et enregistrer chaque page en fichier PNG.  
* Conseils pour le dépannage et l'extension de la solution aux documents multi‑pages.  

## Prérequis

| Exigence | Raison |
|----------|--------|
| .NET 6.0 SDK ou version ultérieure | L'exemple cible .NET 6, mais tout runtime .NET 5+ fonctionne. |
| Visual Studio 2022 (ou tout IDE) | Fournit IntelliSense et facilite la création de projet. |
| GroupDocs.Viewer pour .NET (NuGet) | Fournit les classes `Viewer` et `ImageViewOptions` utilisées dans le code. |
| Un fichier DOCX pour les tests | Le document source que vous souhaitez convertir. |

> **Astuce :** Si vous préférez une autre bibliothèque (par ex., Aspose.Words), le flux général reste le même — charger, configurer, puis rendre. Les extraits de code ci‑dessous sont spécifiques à GroupDocs.Viewer car son `ImageViewOptions` expose l'anticrénelage dès le départ.

## Étape 1 : Installer le package NuGet GroupDocs.Viewer

Ouvrez un terminal dans le dossier de votre projet et exécutez :

```bash
dotnet add package GroupDocs.Viewer
```

Le package ajoute l’espace de noms `GroupDocs.Viewer`, qui contient la classe `Viewer` utilisée pour le rendu.

## Étape 2 : Créer un projet console et ajouter les directives using

```csharp
using System;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;
```

Ces directives vous donnent accès à l’API de rendu principale et aux options spécifiques aux images dont nous aurons besoin.

## Étape 3 : Valider le fichier d’entrée et instancier le viewer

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

*Pourquoi cette étape est importante* : `Viewer` abstrait le format Word et le prépare pour le rendu. Vérifier l’existence du fichier évite une `FileNotFoundException` à l’exécution.

## Étape 4 : Configurer `ImageViewOptions` pour l'anticrénelage

L'anticrénelage adoucit les bords sous Linux, macOS et sur les écrans à faible résolution. Sans lui, le texte et les graphiques vectoriels peuvent apparaître dentelés.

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

> **Note :** `ImageViewOptions` fonctionne pour PNG, JPEG et BMP. Le drapeau `UseAntialiasing` est la seule propriété requise pour une sortie PNG nette.

## Étape 5 : Rendre le document – scénarios page unique et multi‑pages

### 5‑a. Rendre une page unique (ou uniquement la première page)

```csharp
// Render only the first page
viewOptions.PageNumber = 1;
viewer.View(viewOptions);
Console.WriteLine("Page 1 rendered as PNG.");
```

### 5‑b. Rendre chaque page d’un DOCX multi‑pages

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

`Viewer.GetPagesCount()` renvoie le nombre total de pages, éliminant le besoin d’une propriété inexistante `Pages.Count`.

## Étape 6 : Vérifier la sortie

Ouvrez les fichiers PNG générés avec n’importe quel visualiseur d’images. Vous devriez voir une représentation pixel‑parfait du document Word original, avec du texte et des illustrations lisses grâce à l'anticrénelage.

Si les images semblent floues, augmentez les valeurs `DpiX` et `DpiY` dans `ImageViewOptions`. Un DPI plus élevé fournit plus de pixels par pouce, améliorant la netteté au prix d’une taille de fichier plus importante.

## Exemple complet et exécutable

Voici un `Program.cs` complet que vous pouvez copier dans un nouveau projet console.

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

### Comment exécuter

1. Remplacez `YOUR_DIRECTORY` par un chemin absolu ou relatif sur votre machine.  
2. Construisez le projet : `dotnet build`.  
3. Exécutez : `dotnet run`.  

Vous devriez voir un message de succès suivi d’un fichier PNG par page dans le dossier cible.

## Pièges courants et comment les éviter

| Symptôme | Cause | Solution |
|----------|-------|----------|
| `System.TypeInitializationException` | Dépendances natives manquantes sous Linux | Installez `libgdiplus` (`sudo apt-get install libgdiplus`). |
| Sortie PNG vide | Le fichier d’entrée est protégé par mot de passe ou corrompu | Fournissez un mot de passe via `LoadOptions` lors de la création du `Viewer`. |
| Fichiers PNG très volumineux | DPI laissé à une valeur élevée pour des documents simples | Utilisez le DPI par défaut de 96 DPI ou définissez une valeur modérée (150–300) uniquement si nécessaire. |
| Plusieurs fichiers PNG avec des noms inattendus | `OutputFilePath` non mis à jour à chaque itération | Assurez‑vous que le chemin du fichier inclut l’indice de page, comme montré dans la boucle ci‑dessus. |

## Étendre la solution

* **Exportation en JPEG** – Changez `ImageFormat = ImageFileType.Jpeg` et ajustez l’extension du fichier dans `OutputFilePath`.  
* **Conversion par lots** – Enveloppez la logique de rendu dans une boucle `foreach` qui parcourt tous les fichiers `.docx` d’un répertoire.  
* **Intégration ASP.NET Core** – Retournez le PNG en tant que `FileResult` depuis une action de contrôleur pour une conversion à la demande.  

## Conclusion

Vous savez maintenant comment **convertir docx en png** en C# en utilisant GroupDocs.Viewer, avec l'anticrénelage pour des résultats nets. Le tutoriel a couvert tout, de l’installation de la bibliothèque à la gestion des documents multi‑pages.

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants abordent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment activer l'anticrénelage lors de la conversion de DOCX en PNG/JPG](/html/english/net/generate-jpg-and-png-images/how-to-enable-antialiasing-when-converting-docx-to-png-jpg/)
- [Convertir docx en png en C# – Guide complet étape par étape](/html/english/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-full-step-by-step-guide/)
- [Exporter docx en png – Guide complet C#](/html/english/net/generate-jpg-and-png-images/export-docx-as-png-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}