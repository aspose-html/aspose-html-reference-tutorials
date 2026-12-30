---
category: general
date: 2026-12-30
description: Apprenez comment enregistrer un document HTML épuré avec Aspose.HTML
  pour Python. Configurez la profondeur de gestion des ressources et générez une sortie
  propre en quelques minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save trimmed html document
- Aspose.HTML for Python
- HTMLDocument class
- HtmlSaveOptions
- resource handling depth
- trim HTML resources
language: fr
lastmod: 2026-12-30
og_description: Enregistrez un document HTML épuré avec Aspose.HTML pour Python. Suivez
  ce guide pour configurer la profondeur de gestion des ressources et produire une
  sortie HTML propre.
og_image_alt: Screenshot of Python code using Aspose.HTML to save a trimmed HTML document
og_title: Enregistrez un document HTML épuré avec Aspose.HTML pour Python – guide
  étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  headline: How to save trimmed HTML document using Aspose.HTML for Python
  type: TechArticle
- description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  name: How to save trimmed HTML document using Aspose.HTML for Python
  steps:
  - name: Understanding “resource handling depth”
    text: '- **Depth 0** – No external resources are saved; only the original HTML
      remains. - **Depth 1** – Directly linked resources (images, CSS, JS) are saved.
      - **Depth 2‑4** – Nested resources (e.g., CSS importing other CSS) are also
      saved. - **Depth > 4** – Rarely needed; may increase processing time.'
  - name: 1. Missing resources
    text: 'If a linked resource does not exist on disk or cannot be downloaded, Aspose.HTML
      skips it silently. To detect missing assets, enable logging:'
  - name: 2. Large CSS files with many imports
    text: Deep CSS import chains can exceed the default depth. Increase `max_handling_depth`
      cautiously, as higher values may increase memory consumption.
  - name: 3. Preserving specific resources
    text: 'If you need to keep a particular script or stylesheet regardless of depth,
      add it manually after saving:'
  - name: 4. Encoding issues
    text: 'Aspose.HTML respects the original document’s encoding. For UTF‑8 source
      files, no extra steps are required. For other encodings, specify the charset
      when loading:'
  type: HowTo
- questions:
  - answer: Yes. Inline `style` attributes are part of the HTML markup and are preserved
      regardless of depth.
    question: Does the trimmed document retain inline styles?
  - answer: Set `save_options.resource_handling_options.resource_type = ResourceType.CSS`
      to limit handling to CSS only.
    question: Can I exclude JavaScript while keeping CSS?
  - answer: 'Fonts referenced via `@font-face` are treated as resources. Their inclusion
      depends on the configured depth and the `resource_type` filter. ## Conclusion
      You now know how to **save trimmed HTML document** using Aspose.HTML for Python,
      configure `resource handling depth`, and verify the clean output.'
    question: Will external fonts be downloaded?
  type: FAQPage
tags:
- Aspose.HTML
- Python
- HTML processing
- resource handling
title: Comment enregistrer un document HTML tronqué avec Aspose.HTML pour Python
url: /fr/python/general/how-to-save-trimmed-html-document-using-aspose-html-for-pyth/
---

# Comment enregistrer un document HTML tronqué avec Aspose.HTML pour Python

Si vous devez **enregistrer un document HTML tronqué** après avoir supprimé les ressources inutiles, ce guide vous montre les étapes exactes. Vous verrez comment charger un fichier HTML, configurer la profondeur de gestion des ressources et écrire un fichier de sortie propre avec Aspose.HTML pour Python.

Le tronçonnage du HTML réduit la taille de la page, améliore le temps de chargement et élimine les liens brisés. Le tutoriel couvre le flux de travail complet, des prérequis à la vérification, et répond aux scénarios courants « et si » tels que la gestion d’arbres de ressources profonds ou la préservation d’actifs spécifiques.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

- Python 3.8 ou une version plus récente installé.
- Une licence active d’Aspose.HTML pour Python (ou une clé d’évaluation temporaire).
- Le package `aspose-html` installé via `pip install aspose-html`.
- Un fichier HTML source (`input.html`) placé dans un répertoire connu.

Ces éléments garantissent que le code s’exécute sans configuration supplémentaire.

## Étape 1 : Charger le document HTML avec la classe HTMLDocument

La classe `HTMLDocument` représente le fichier source en mémoire. Charger le fichier est la première exigence pour tout traitement ultérieur.

```python
from aspose.html import HTMLDocument

# Load the source HTML document
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html")
```

*Pourquoi c’est important* : Instancier `HTMLDocument` analyse le balisage, construit un arbre DOM et prépare le document pour la manipulation. Sans charger le document, les options d’enregistrement ultérieures n’ont aucun contexte.

## Étape 2 : Créer HtmlSaveOptions et définir la profondeur de gestion des ressources

`HtmlSaveOptions` vous permet de contrôler la façon dont les ressources (images, CSS, scripts) sont traitées pendant l’opération d’enregistrement. Ajuster `resource_handling_options.max_handling_depth` définit combien de niveaux de ressources liées la bibliothèque suivra.

```python
from aspose.html import HtmlSaveOptions, ResourceHandlingOptions

# Create save options and configure resource handling depth
save_options = HtmlSaveOptions()
save_options.resource_handling_options = ResourceHandlingOptions()
save_options.resource_handling_options.max_handling_depth = 4
```

*Pourquoi c’est important* : Une profondeur de `4` indique à Aspose.HTML de suivre jusqu’à quatre couches de ressources liées (par ex., un fichier CSS qui importe un autre fichier CSS). Définir la profondeur évite la récursion infinie et tronque la sortie aux actifs les plus pertinents.

### Comprendre la « profondeur de gestion des ressources »

- **Profondeur 0** – Aucune ressource externe n’est enregistrée ; seul le HTML original reste.  
- **Profondeur 1** – Les ressources directement liées (images, CSS, JS) sont enregistrées.  
- **Profondeur 2‑4** – Les ressources imbriquées (par ex., CSS important d’autres CSS) sont également enregistrées.  
- **Profondeur > 4** – Rarement nécessaire ; peut augmenter le temps de traitement.

Choisissez une profondeur qui correspond aux exigences de votre projet. Pour la plupart des tâches de tronçonnage de pages web, une profondeur de 3‑4 équilibre complétude et performances.

## Étape 3 : Enregistrer le document HTML tronqué

Avec les options configurées, appelez la méthode `save` pour écrire le fichier nettoyé. Cette opération respecte le paramètre de profondeur et supprime toutes les ressources au‑delà de la limite configurée.

```python
# Save the trimmed document using the configured options
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

*Pourquoi c’est important* : La méthode `save` écrit un nouveau fichier HTML qui ne contient que les ressources jusqu’à la profondeur spécifiée. Le résultat est un **document HTML tronqué enregistré** qui se charge plus rapidement et est plus facile à archiver.

## Étape 4 : Vérifier la sortie (optionnel mais recommandé)

Après l’enregistrement, ouvrez `output.html` dans un navigateur ou analysez‑le avec un outil comme BeautifulSoup pour vous assurer que les ressources indésirables ont disparu.

```python
from bs4 import BeautifulSoup

with open("YOUR_DIRECTORY/output.html", "r", encoding="utf-8") as f:
    soup = BeautifulSoup(f, "html.parser")

# Count <img> tags to verify image trimming
img_count = len(soup.find_all("img"))
print(f"Number of images in trimmed document: {img_count}")
```

Le nombre imprimé doit refléter uniquement les images qui se trouvaient dans la profondeur de gestion. Si le nombre est supérieur à ce qui était attendu, revoyez la valeur de `max_handling_depth`.

## Gestion des cas limites courants

### 1. Ressources manquantes

Si une ressource liée n’existe pas sur le disque ou ne peut pas être téléchargée, Aspose.HTML l’ignore silencieusement. Pour détecter les actifs manquants, activez la journalisation :

```python
save_options.logging = True  # Enable detailed logs
```

Vérifiez la sortie de la console pour les avertissements concernant les fichiers indisponibles.

### 2. Fichiers CSS volumineux avec de nombreux imports

Des chaînes d’imports CSS profondes peuvent dépasser la profondeur par défaut. Augmentez `max_handling_depth` avec prudence, car des valeurs plus élevées peuvent augmenter la consommation de mémoire.

### 3. Préserver des ressources spécifiques

Si vous devez conserver un script ou une feuille de style particulière quel que soit la profondeur, ajoutez‑le manuellement après l’enregistrement :

```python
# Append a custom script tag after trimming
script_tag = html_doc.create_element("script")
script_tag.set_attribute("src", "essential.js")
html_doc.body.append_child(script_tag)
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

### 4. Problèmes d’encodage

Aspose.HTML respecte l’encodage du document original. Pour les fichiers source UTF‑8, aucune étape supplémentaire n’est requise. Pour d’autres encodages, spécifiez le jeu de caractères lors du chargement :

```python
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html", encoding="iso-8859-1")
```

## Astuces pro pour un tronçonnage optimal

- **Réutiliser les options d’enregistrement** : Créez une seule instance de `HtmlSaveOptions` si vous traitez de nombreux fichiers dans une boucle ; cela réduit la surcharge de création d’objets.  
- **Traitement par lots** : Combinez le chargement, la configuration et l’enregistrement à l’intérieur d’une boucle `for` pour automatiser le tronçonnage d’un répertoire complet.  
- **Profiler les performances** : Utilisez le module `time` de Python pour mesurer comment différentes valeurs de profondeur affectent le temps de traitement, notamment pour les grands sites.

```python
import time, os

def trim_html(file_path, out_path, depth=4):
    start = time.time()
    doc = HTMLDocument(file_path)
    opts = HtmlSaveOptions()
    opts.resource_handling_options = ResourceHandlingOptions()
    opts.resource_handling_options.max_handling_depth = depth
    doc.save(out_path, opts)
    print(f"Trimmed {os.path.basename(file_path)} in {time.time() - start:.2f}s")

# Example batch call
for file in os.listdir("YOUR_DIRECTORY"):
    if file.endswith(".html"):
        trim_html(f"YOUR_DIRECTORY/{file}", f"YOUR_DIRECTORY/trimmed/{file}")
```

## Questions fréquemment posées

**Q : Le document tronqué conserve‑t‑il les styles en ligne ?**  
R : Oui. Les attributs `style` en ligne font partie du balisage HTML et sont conservés quel que soit la profondeur.

**Q : Puis‑je exclure le JavaScript tout en conservant le CSS ?**  
R : Définissez `save_options.resource_handling_options.resource_type = ResourceType.CSS` pour limiter le traitement au CSS uniquement.

**Q : Les polices externes seront‑elles téléchargées ?**  
R : Les polices référencées via `@font-face` sont traitées comme des ressources. Leur inclusion dépend de la profondeur configurée et du filtre `resource_type`.

## Conclusion

Vous savez maintenant comment **enregistrer un document HTML tronqué** avec Aspose.HTML pour Python, configurer la `profondeur de gestion des ressources` et vérifier la sortie propre. Le guide a couvert le chargement de la classe HTMLDocument, la configuration de HtmlSaveOptions, la gestion des cas limites et l’optimisation des opérations par lots.

Ensuite, explorez des sujets connexes tels que **convertir HTML en PDF avec Aspose.HTML**, **intégrer des polices dans les pages tronquées**, ou **intégrer le processus de tronçonnage dans une chaîne CI**. Expérimentez avec différentes valeurs de profondeur et filtres de ressources pour adapter la sortie aux objectifs de performance de votre projet.

---  

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment configurer la gestion des ressources HTML en Python et charger un document HTML](/html/english/python/general/how-to-configure-html-resource-handling-in-python-and-load-a/)
- [Comment définir max_handling_depth dans Aspose.HTML Python – Guide complet](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [Comment limiter la profondeur des ressources imbriquées avec Aspose.HTML en Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)