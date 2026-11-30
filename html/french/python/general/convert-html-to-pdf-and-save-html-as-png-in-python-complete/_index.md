---
category: general
date: 2026-11-30
description: Convertir le HTML en PDF avec Python à l'aide d'un script simple. Apprenez
  également comment enregistrer le HTML en PNG et générer rapidement un PDF à partir
  du HTML.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: fr
lastmod: 2026-11-30
og_description: Convertissez le HTML en PDF avec Python et enregistrez également le
  HTML au format PNG. Suivez ce tutoriel étape par étape pour générer rapidement des
  PDF et des images à partir du HTML.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Convertir le HTML en PDF et enregistrer le HTML en PNG – Guide Python
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Convert HTML to PDF using Python with a simple script. Also learn how
    to save HTML as PNG and generate PDF from HTML quickly.
  headline: Convert HTML to PDF and save HTML as PNG in Python – complete guide
  type: TechArticle
tags:
- html conversion
- pdf generation
- image generation
title: Convertir le HTML en PDF et enregistrer le HTML en PNG avec Python – guide
  complet
url: /fr/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Convertir HTML en PDF et enregistrer HTML en PNG avec Python – guide complet

Si vous avez besoin de **convertir HTML en PDF** à la volée, ce tutoriel vous présente un script Python prêt à l’emploi qui fait exactement cela. De plus, vous verrez comment **enregistrer HTML en PNG** afin de générer une image à partir du même fichier source sans quitter votre base de code.

Vous parcourrez l’installation d’un wrapper léger, la configuration du moteur sous‑jacent, et l’écriture de quelques lignes de code qui gèrent à la fois la sortie PDF et PNG. À la fin, vous pourrez **générer un PDF à partir de HTML** et **générer une image à partir de HTML** avec un seul appel de fonction.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

- Python 3.8 ou version supérieure installé
- Familiarité de base avec la ligne de commande
- Un fichier HTML que vous souhaitez convertir (par ex., `report.html`)

Aucun service externe n’est requis ; tout s’exécute localement.

## Étape 1 : Installer les bibliothèques requises

Nous utiliserons **pdfkit** pour la sortie PDF et **imgkit** pour la sortie PNG. Les deux sont de fins wrappers Python autour des binaires `wkhtmltopdf`/`wkhtmltoimage`, qui rendent le HTML en utilisant le moteur WebKit.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Pourquoi ces outils ?**  
> `wkhtmltopdf` et `wkhtmltoimage` produisent des résultats pixel‑parfait car ils rendent la page exactement comme le ferait un navigateur. Ils prennent également en charge le CSS, le JavaScript et les fonctionnalités modernes HTML5, ce qui les rend fiables pour les charges de travail en production.

## Étape 2 : Vérifier l’emplacement des exécutables

Les wrappers doivent savoir où se trouvent les exécutables `wkhtmltopdf` et `wkhtmltoimage`. Sur la plupart des systèmes, les installateurs les placent dans le `PATH`, mais vous pouvez aussi spécifier un chemin explicite.

```python
import pdfkit
import imgkit
import os

# Detect the platform‑specific binary locations
if os.name == "nt":  # Windows
    WKHTMLTOPDF_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe"
    WKHTMLTOIMAGE_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltoimage.exe"
else:  # macOS / Linux
    WKHTMLTOPDF_PATH = "/usr/local/bin/wkhtmltopdf"
    WKHTMLTOIMAGE_PATH = "/usr/local/bin/wkhtmltoimage"

# Create configuration objects for pdfkit and imgkit
pdf_config = pdfkit.configuration(wkhtmltopdf=WKHTMLTOPDF_PATH)
img_config = imgkit.config(wkhtmltoimage=WKHTMLTOIMAGE_PATH)
```

> **Astuce :** Si les binaires sont déjà dans votre `PATH`, vous pouvez omettre le chemin explicite et simplement utiliser `pdfkit.configuration()` sans arguments.

## Étape 3 : Écrire une fonction de conversion réutilisable

Voici une fonction compacte qui accepte le chemin d’un fichier HTML et produit à la fois un PDF et un PNG. Elle montre **enregistrer HTML en PDF** et **enregistrer HTML en PNG** en un seul appel.

```python
def convert_html(input_html: str, output_pdf: str, output_png: str) -> None:
    """
    Convert an HTML document to PDF and PNG.

    Args:
        input_html: Path to the source HTML file.
        output_pdf: Desired path for the generated PDF.
        output_png: Desired path for the generated PNG image.

    Raises:
        FileNotFoundError: If ``input_html`` does not exist.
        RuntimeError: If the conversion tools return a non‑zero exit code.
    """
    if not os.path.isfile(input_html):
        raise FileNotFoundError(f"HTML source not found: {input_html}")

    # 1️⃣ Save HTML as PDF
    pdf_options = {
        "enable-local-file-access": None,  # allow loading local CSS/JS
        "quiet": ""                         # suppress console output
    }
    try:
        pdfkit.from_file(input_html, output_pdf, options=pdf_options, configuration=pdf_config)
        print(f"✅ PDF saved to {output_pdf}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PDF: {e}")

    # 2️⃣ Save HTML as PNG
    png_options = {
        "format": "png",
        "quality": "100",
        "enable-local-file-access": None,
        "quiet": ""
    }
    try:
        imgkit.from_file(input_html, output_png, options=png_options, config=img_config)
        print(f"✅ PNG saved to {output_png}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PNG: {e}")
```

### Explication des parties clés

- **Vérification de l’existence du fichier** – empêche un échec silencieux lorsque le chemin HTML est incorrect.
- **`enable-local-file-access`** – requis lorsque votre HTML fait référence à des CSS ou images locales.
- **Dictionnaires d’options séparés** – vous offrent un contrôle fin sur la génération PDF vs. PNG.
- **Gestion des exceptions** – affiche des messages d’erreur clairs, ce qui est essentiel pour le débogage dans les pipelines CI.

## Étape 4 : Exécuter le script de conversion

Créez un petit script pilote (ou exécutez‑le de façon interactive) qui pointe vers votre fichier HTML et les emplacements de sortie souhaités.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Lorsque vous exécutez le script :

```bash
python convert_html.py
```

vous devriez voir :

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Les deux fichiers apparaîtront dans le répertoire spécifié, prêts pour le traitement en aval (par ex., pièces jointes d’e‑mail, archivage, ou diffusion web).

## Étape 5 : Vérifier la sortie (optionnel)

Vous pouvez rapidement confirmer les résultats avec quelques vérifications Python :

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Une taille non nulle indique une conversion réussie. Ouvrez le PDF dans n’importe quel lecteur et le PNG dans un éditeur d’image pour vérifier que la mise en page correspond au HTML original.

## Cas limites & pièges courants

| Situation                               | Solution                                                                                     |
|---------------------------------------- |----------------------------------------------------------------------------------------------|
| HTML utilise des URL relatives pour les ressources | Exécutez le script depuis le répertoire contenant le HTML, ou définissez `base_url` dans les options. |
| Les pages volumineuses provoquent des pics de mémoire | Ajoutez les options `--javascript-delay` ou `--zoom` pour contrôler le rendu.                |
| Polices manquantes sur le serveur       | Installez les paquets de polices requis ou intégrez des polices web via `<link>` dans le HTML. |
| La conversion échoue avec « exit status 1 » | Assurez‑vous que `enable-local-file-access` est activé ; vérifiez également que les binaires wkhtml sont exécutables. |

## Astuce pro : Conversion par lots

Si vous devez **générer un PDF à partir de HTML** pour des dizaines de fichiers, encapsulez l’appel `convert_html` dans une boucle :

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Ce modèle s’étend à des milliers de documents avec peu de modifications de code.

## Conclusion

Vous disposez maintenant d’une méthode fiable et multiplateforme pour **convertir HTML en PDF** et **enregistrer HTML en PNG** avec Python. La fonction unique `convert_html` montre à la fois **enregistrer HTML en PDF** et **enregistrer HTML en PNG**, tandis que la configuration environnante explique **générer PDF à partir de HTML** et **générer image à partir de HTML** de façon claire et reproductible.

À partir d’ici, vous pouvez explorer des sujets avancés tels que :

- Ajouter des en‑têtes/pieds‑de‑page au PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Rendre des pages avec des graphiques pilotés par JavaScript (`pdf_options["javascript-delay"]`)
- Paralleliser les traitements par lots avec `concurrent.futures`

N’hésitez pas à expérimenter avec différentes options, à intégrer du CSS personnalisé, ou à intégrer le script dans un service web qui accepte des charges utiles HTML.

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets et fonctionnels avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Convertir HTML en PDF avec Python – Guide complet pas à pas](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [Comment enregistrer HTML en PDF avec Python en utilisant Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [Comment convertir HTML en PDF avec Python en utilisant Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}