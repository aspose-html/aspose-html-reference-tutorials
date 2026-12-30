---
category: document-processing
date: 2026-12-30
description: Enregistrez le HTML avec les images en utilisant un gestionnaire de ressources
  personnalisé dans Aspose.HTML et regroupez le tout dans une archive ZIP. Suivez
  ce tutoriel C# pas à pas.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: fr
lastmod: 2026-12-30
og_description: Enregistrez le HTML avec les images en utilisant un gestionnaire de
  ressources personnalisé dans Aspose.HTML et regroupez le balisage et les ressources
  dans un fichier ZIP. Découvrez l'implémentation complète en C#.
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: Enregistrer du HTML avec des images en utilisant un gestionnaire de ressources
  personnalisé – Tutoriel C#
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
title: Sauvegarder le HTML avec des images à l'aide d'un gestionnaire de ressources
  personnalisé – guide complet C#
url: /fr/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# Enregistrer du HTML avec des images à l'aide d'un gestionnaire de ressources personnalisé – guide complet C#

Si vous devez **enregistrer du HTML avec des images à l'aide d'un gestionnaire de ressources personnalisé**, ce tutoriel vous montre exactement comment le faire avec Aspose.HTML pour .NET. En attachant un gestionnaire qui capture chaque ressource externe, vous pouvez regrouper le balisage et ses images dans un seul fichier ZIP qui fonctionne hors ligne.

Vous apprendrez à :

* Implémenter un `ResourceHandler` personnalisé qui reçoit chaque requête d'image.  
* Charger une chaîne HTML qui fait référence à des fichiers externes.  
* Configurer `SaveOptions` pour utiliser le gestionnaire.  
* **Créer un ZIP à partir du HTML** afin que la sortie contienne à la fois le balisage et ses ressources.

Aucun outil tiers n'est requis — seulement Aspose.HTML et quelques lignes de C#.

## Prérequis

* .NET 6.0 ou version ultérieure (le code fonctionne également sur .NET Framework 4.7+).  
* Package NuGet Aspose.HTML pour .NET (`Aspose.Html`).  
* Familiarité de base avec C# et les flux.

## Étape 1 : Implémenter le gestionnaire de ressources personnalisé

Créez une classe qui dérive de `ResourceHandler` et surcharge `HandleResource`. La méthode reçoit un objet `Resource` décrivant la ressource demandée (par exemple, un fichier image). Retournez un `Stream` inscriptible où Aspose.HTML écrira le contenu.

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

**Pourquoi c'est important :** Sans gestionnaire, Aspose.HTML ignorerait les références externes lors de l'enregistrement en ZIP, ce qui entraînerait des images cassées. Le gestionnaire garantit que chaque fichier lié est stocké avec le HTML.

## Étape 2 : Charger le contenu HTML

Vous pouvez charger le HTML depuis une chaîne, un fichier ou une URL. Dans cet exemple, le balisage contient une balise `<img>` qui pointe vers `logo.png`. Lors de l'enregistrement du document, Aspose.HTML demandera le gestionnaire pour `logo.png`.

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **Astuce :** Si l'image se trouve sur le disque, placez‑la dans le même dossier que le ZIP de sortie ou ajustez l'attribut `src` avec un chemin relatif que le gestionnaire peut résoudre.

## Étape 3 : Attacher le gestionnaire à `SaveOptions`

`SaveOptions` vous permet de spécifier le `ResourceHandler`. Lorsque vous appellerez plus tard `Save`, Aspose.HTML invoquera le gestionnaire pour chaque ressource externe.

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## Étape 4 : Enregistrer le document sous forme d'archive ZIP

Appeler `Save` avec `SaveFormat.ZIP` crée une archive unique contenant le fichier HTML et chaque ressource capturée. Le fichier résultant peut être ouvert dans n'importe quel navigateur sans images manquantes.

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**Sortie attendue :**  

`output.zip` contient :

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

Ouvrez `output.html` depuis le ZIP dans un navigateur et vous verrez l'image affichée correctement.

## Considérations supplémentaires pour les ressources volumineuses

### Utiliser un flux basé sur fichier au lieu de `MemoryStream`

`MemoryStream` convient aux petites images, mais il peut épuiser la mémoire avec des ressources importantes. Remplacez‑le par un `FileStream` qui écrit directement dans le dossier temporaire :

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

Aspose.HTML inclut automatiquement les fichiers temporaires dans le ZIP et les supprime après l'opération d'enregistrement.

### Conserver la hiérarchie des dossiers

Si vous avez besoin que les ressources apparaissent dans des sous‑dossiers (par ex., `images/logo.png`), définissez la propriété `RelativePath` sur l'objet `Resource` avant de retourner le flux :

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### Gestion du CSS et des polices

Le même gestionnaire capture les fichiers CSS et les polices référencés par le HTML. Aucun code supplémentaire n'est requis ; assurez‑vous simplement que le balisage pointe correctement vers ces ressources.

## Exemple complet fonctionnel

Voici le programme complet, prêt à être exécuté. Remplacez la valeur de `outputDir` par un dossier existant sur votre machine.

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

L'exécution du programme produit `output.zip` dans `C:\Temp\AsposeDemo`. Extrayez l'archive et ouvrez `output.html ; l'image apparaît exactement comme dans le balisage d'origine.

## Questions fréquentes et cas particuliers

| Question | Réponse |
|----------|--------|
| **Que se passe‑t‑il si le fichier image est absent du disque ?** | Le gestionnaire reçoit une requête pour `logo.png`. Si le fichier ne peut pas être ouvert, Aspose.HTML écrit un flux vide, ce qui entraîne une référence d'image cassée. Ajoutez une gestion d’erreur dans `HandleResource` pour consigner les fichiers manquants ou fournir une image de substitution. |
| **Puis‑je contrôler le niveau de compression du ZIP ?** | `SaveFormat.ZIP` applique déjà la compression ZIP standard. Aspose.HTML n'expose pas de paramètre de niveau de compression ; vous devrez post‑traiter l'archive avec une bibliothèque ZIP personnalisée si vous avez des exigences spécifiques. |
| **Est‑il possible d'enregistrer directement dans un flux au lieu d'un fichier ?** | Oui. Créez un `MemoryStream zipStream = new MemoryStream();` et appelez `doc.Save(zipStream, SaveFormat.ZIP, opts);`. Puis écrivez `zipStream` dans une base de données, une réponse HTTP ou un stockage cloud. |
| **Cela fonctionnera‑t‑il sur .NET Core / .NET 5+ ?** | Absolument. Aspose.HTML cible .NET Standard 2.0, donc le même code s'exécute sur .NET Core, .NET 5, .NET 6 et les versions ultérieures. |

## Conclusion

Vous savez maintenant comment **enregistrer du HTML avec des images à l'aide d'un gestionnaire de ressources personnalisé** et la fonctionnalité **create ZIP from HTML** d'Aspose.HTML. La solution capture chaque ressource externe, préserve la structure des dossiers et fonctionne sur tous les runtimes .NET pris en charge.

À partir d'ici, vous pouvez :

* **Regrouper les actifs HTML** pour des modèles d'e‑mail, de la documentation hors ligne ou des générateurs de sites statiques.  
* Étendre le gestionnaire pour écrire les ressources vers un stockage cloud (Azure Blob, AWS S

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [save html as zip with a custom resource handler – step‑by‑step guide](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [Custom Resource Handler in Aspose HTML – Save to Stream Guide](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Create HTML Document C# – Complete Guide with Custom Resource Handler](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)