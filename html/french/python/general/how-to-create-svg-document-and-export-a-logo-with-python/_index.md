---
category: general
date: 2026-11-30
description: Apprenez à créer un document SVG, à définir la couleur de remplissage
  du SVG et à enregistrer le fichier SVG en Python pour exporter un logo au format
  SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: fr
lastmod: 2026-11-30
og_description: Créez un document SVG avec Python, définissez la couleur de remplissage
  du SVG et enregistrez le fichier SVG pour exporter le logo au format SVG en quelques
  étapes simples.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Créer un document SVG en Python – guide étape par étape
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create SVG document, set fill color SVG, and save SVG
    file in Python to export a logo as SVG.
  headline: How to create SVG document and export a logo with Python
  type: TechArticle
tags:
- SVG
- Python
- graphics
title: Comment créer un document SVG et exporter un logo avec Python
url: /fr/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer un document SVG et exporter un logo avec Python

Si vous devez **créer un document SVG** de façon programmatique, ce guide vous montre exactement comment faire. Vous verrez comment définir la couleur de remplissage SVG, ajouter des formes de base, et **enregistrer le fichier SVG** afin de **exporter le logo au format SVG** pour le web ou l’impression.

Générer des graphiques vectoriels à la volée élimine le besoin d’outils de conception manuels. À la fin de ce tutoriel, vous disposerez d’une fonction Python réutilisable qui produit un logo SVG propre, quelle que soit la taille que vous choisissez.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* Python 3.8+ installé  
* La bibliothèque `svgwrite` (`pip install svgwrite`) – une bibliothèque légère de génération SVG  
* Une connaissance de base des fonctions Python et des chemins de fichiers  

Aucune dépendance système supplémentaire n’est requise.

## Étape 1 : Créer un document SVG avec svgwrite

La première étape consiste à instancier un objet `svgwrite.Drawing`. Cet objet représente l’ensemble du fichier SVG et vous fournit des méthodes pour ajouter des formes, du texte et d’autres éléments vectoriels.

```python
import svgwrite
from pathlib import Path

def create_svg_document(filename: str, size: tuple[int, int] = (200, 200)) -> svgwrite.Drawing:
    """
    Returns a new SVG document ready for drawing.

    Args:
        filename: Path where the SVG will be saved.
        size: Width and height of the canvas in pixels.

    Returns:
        An svgwrite.Drawing instance.
    """
    # The `profile='tiny'` flag keeps the output lightweight for logos.
    dwg = svgwrite.Drawing(filename=filename, size=size, profile='tiny')
    return dwg
```

*Pourquoi c’est important* : L’initialisation du document isole le contexte de dessin, vous permettant de réutiliser la même fonction pour plusieurs logos ou icônes sans redéfinir du code boilerplate.

## Étape 2 : Définir la couleur de remplissage SVG et ajouter des formes

Un logo se compose généralement de formes géométriques simples. Ci‑dessous, nous dessinons un cercle bleu et un rectangle blanc, démontrant **la définition de la couleur de remplissage SVG** pour chaque élément.

```python
def add_logo_elements(dwg: svgwrite.Drawing) -> None:
    """
    Draws a sample logo consisting of a circle and a rectangle.

    The circle uses a custom fill color, while the rectangle uses the default (none).
    """
    # Center the circle in the canvas
    circle = dwg.circle(center=('50%', '50%'), r=60)
    # set fill color SVG – blue with 80% opacity
    circle.fill(color='#1E90FF', opacity=0.8)
    dwg.add(circle)

    # Add a white rectangle on top of the circle
    rect = dwg.rect(insert=('30%', '30%'), size=('40%', '40%'))
    rect.fill(color='white')
    dwg.add(rect)
```

*Pourquoi c’est important* : Définir explicitement la couleur de remplissage garantit un rendu cohérent sur tous les navigateurs et éditeurs vectoriels. La méthode `fill` accepte n’importe quelle chaîne de couleur CSS, vous permettant d’assortir précisément les palettes de marque.

## Étape 3 : Enregistrer le fichier SVG sur le disque

Après avoir construit le graphique, vous devez **enregistrer le fichier SVG** afin qu’il puisse être utilisé par les navigateurs, les outils de conception ou les pipelines CI.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

La méthode `svgwrite.Drawing.save()` écrit un fichier `.svg` encodé en UTF‑8. Comme le nom de fichier a été fourni lors de la création du document, l’emplacement de sortie est déterministe.

## Exemple complet : Exporter le logo au format SVG

Assembler les différentes parties vous donne une routine appelable unique qui **exporte le logo au format SVG** en une seule ligne de code.

```python
def export_logo_as_svg(output_dir: Path, filename: str = "logo.svg") -> Path:
    """
    Generates a simple logo and saves it as an SVG file.

    Returns the path to the created file.
    """
    output_path = output_dir / filename
    dwg = create_svg_document(str(output_path))
    add_logo_elements(dwg)
    save_svg(dwg)
    return output_path

# ------------------------------------------------------------------
# Usage example
if __name__ == "__main__":
    # Choose a directory where you have write permission
    target_dir = Path.cwd() / "generated_svgs"
    target_dir.mkdir(parents=True, exist_ok=True)

    svg_path = export_logo_as_svg(target_dir)
    print(f"✅ SVG logo created at: {svg_path.resolve()}")
```

### Résultat attendu

L’exécution du script produit un fichier `generated_svgs/logo.svg` dont le contenu ressemble à :

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Ouvrir le fichier dans un navigateur affiche un cercle bleu avec un carré blanc superposé — exactement le logo que nous avons scripté.

![Diagram showing a created SVG document with a logo](logo-preview.svg){alt="Diagramme montrant un document SVG créé avec un logo"}

## Variantes courantes et cas limites

| Situation | Comment adapter le code |
|-----------|--------------------------|
| **Taille de canevas différente** | Passez un tuple `size` personnalisé à `create_svg_document`, par ex. `(400, 400)`. |
| **Couleurs multiples** | Appelez `element.fill(color='…')` pour chaque forme ; vous pouvez également utiliser des dégradés via `svgwrite.gradients`. |
| **Arrière‑plan transparent** | Omettez tout `fill` sur l’élément racine `<svg>` ; la valeur par défaut est transparente. |
| **Intégration de texte** | Utilisez `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Génération en lot** | Parcourez une liste de noms de fichiers et appelez `export_logo_as_svg` pour chacun, en réutilisant la même logique de dessin. |

**Astuce :** Lors de la génération de nombreux SVG dans un pipeline CI, définissez `profile='tiny'` pour garder la taille du fichier sous 5 KB, ce qui accélère le traitement en aval.

## Conclusion

Vous savez maintenant comment **créer un document SVG**, **définir la couleur de remplissage SVG**, et **enregistrer le fichier SVG** pour **exporter le logo au format SVG** en utilisant la bibliothèque `svgwrite` de Python. La solution complète est encapsulée dans des fonctions réutilisables, ce qui facilite son intégration dans des services web, des scripts de construction automatisés ou des utilitaires de bureau.

Ensuite, vous pourriez explorer :

* Ajouter **comment générer des animations SVG** avec des éléments `<animate>`  
* Convertir le SVG en PNG à la volée avec `cairosvg`  
* Intégrer le SVG généré directement dans des modèles HTML pour un branding dynamique  

N’hésitez pas à expérimenter avec différentes formes, couleurs et tailles — les graphiques vectoriels offrent une évolutivité infinie sans perte de qualité. Bon codage !


## Que devriez‑vous apprendre ensuite ?


Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}