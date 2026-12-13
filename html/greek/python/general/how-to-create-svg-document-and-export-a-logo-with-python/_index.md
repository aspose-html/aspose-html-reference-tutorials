---
category: general
date: 2026-11-30
description: Μάθετε πώς να δημιουργείτε έγγραφο SVG, να ορίζετε το χρώμα γεμίσματος
  SVG και να αποθηκεύετε το αρχείο SVG σε Python για εξαγωγή ενός λογότυπου ως SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: el
lastmod: 2026-11-30
og_description: Δημιουργήστε έγγραφο SVG με Python, ορίστε το χρώμα γεμίσματος SVG
  και αποθηκεύστε το αρχείο SVG για εξαγωγή λογότυπου ως SVG σε λίγα εύκολα βήματα.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Δημιουργία εγγράφου SVG σε Python – οδηγός βήμα‑προς‑βήμα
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
title: Πώς να δημιουργήσετε έγγραφο SVG και να εξάγετε λογότυπο με Python
url: /el/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε έγγραφο SVG και να εξάγετε ένα λογότυπο με Python

Αν χρειάζεστε **δημιουργία εγγράφου SVG** προγραμματιστικά, αυτός ο οδηγός σας δείχνει ακριβώς πώς. Θα δείτε πώς να ορίσετε το χρώμα γεμίσματος SVG, να προσθέσετε βασικά σχήματα και **να αποθηκεύσετε το αρχείο SVG** ώστε να μπορείτε **να εξάγετε το λογότυπο ως SVG** για χρήση στο web ή στην εκτύπωση.

Η δημιουργία διανυσματικών γραφικών σε πραγματικό χρόνο εξαλείφει την ανάγκη για εργαλεία σχεδίασης. Στο τέλος αυτού του tutorial θα έχετε μια επαναχρησιμοποιήσιμη συνάρτηση Python που παράγει ένα καθαρό λογότυπο SVG σε οποιοδήποτε μέγεθος επιλέγετε.

## Προαπαιτούμενα

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

* Εγκατεστημένο Python 3.8+  
* Τη βιβλιοθήκη `svgwrite` (`pip install svgwrite`) – μια ελαφριά βιβλιοθήκη δημιουργίας SVG  
* Βασική εξοικείωση με συναρτήσεις Python και διαδρομές αρχείων  

Δεν απαιτούνται πρόσθετες εξαρτήσεις συστήματος.

## Βήμα 1: Δημιουργία εγγράφου SVG με svgwrite

Το πρώτο βήμα είναι η δημιουργία ενός αντικειμένου `svgwrite.Drawing`. Αυτό το αντικείμενο αντιπροσωπεύει ολόκληρο το αρχείο SVG και παρέχει μεθόδους για προσθήκη σχημάτων, κειμένου και άλλων διανυσματικών στοιχείων.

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

*Γιατί είναι σημαντικό*: Η αρχικοποίηση του εγγράφου απομονώνει το περιβάλλον σχεδίασης, επιτρέποντάς σας να επαναχρησιμοποιήσετε την ίδια συνάρτηση για πολλά λογότυπα ή εικονίδια χωρίς να ξαναγράψετε κώδικα boilerplate.

## Βήμα 2: Ορισμός χρώματος γεμίσματος SVG και προσθήκη σχημάτων

Ένα λογότυπο συνήθως αποτελείται από απλά γεωμετρικά σχήματα. Παρακάτω σχεδιάζουμε έναν μπλε κύκλο και ένα λευκό ορθογώνιο, δείχνοντας **ορισμό χρώματος γεμίσματος SVG** για κάθε στοιχείο.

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

*Γιατί είναι σημαντικό*: Ο ρητός ορισμός του χρώματος γεμίσματος εξασφαλίζει συνεπή απόδοση σε όλα τα προγράμματα περιήγησης και επεξεργαστές διανυσματικών γραφικών. Η μέθοδος `fill` δέχεται οποιοδήποτε CSS χρώμα, επιτρέποντάς σας να ταιριάξετε ακριβώς τις παλέτες της μάρκας.

## Βήμα 3: Αποθήκευση αρχείου SVG στον δίσκο

Αφού δημιουργήσετε το γραφικό, πρέπει να **αποθηκεύσετε το αρχείο SVG** ώστε να μπορεί να χρησιμοποιηθεί από προγράμματα περιήγησης, εργαλεία σχεδίασης ή pipelines CI.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

Η μέθοδος `svgwrite.Drawing.save()` γράφει ένα αρχείο `.svg` κωδικοποιημένο σε UTF‑8. Επειδή το όνομα αρχείου δόθηκε κατά τη δημιουργία του εγγράφου, η θέση εξόδου είναι προβλέψιμη.

## Πλήρες παράδειγμα: Εξαγωγή λογότυπου ως SVG

Συνδυάζοντας όλα τα παραπάνω παίρνετε μια ενιαία κλήσιμη ρουτίνα που **εξάγει λογότυπο ως SVG** με μία μόνο γραμμή κώδικα.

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

### Αναμενόμενη έξοδος

Η εκτέλεση του script δημιουργεί ένα αρχείο `generated_svgs/logo.svg` με περιεχόμενο παρόμοιο με:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Ανοίγοντας το αρχείο σε πρόγραμμα περιήγησης εμφανίζεται ένας μπλε κύκλος με λευκό τετράγωνο επικάλυψη—ακριβώς το λογότυπο που προγραμματίσαμε.

![Διάγραμμα που δείχνει ένα δημιουργημένο έγγραφο SVG με λογότυπο](logo-preview.svg){alt="Διάγραμμα που δείχνει ένα δημιουργημένο έγγραφο SVG με λογότυπο"}

## Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

| Κατάσταση | Πώς να προσαρμόσετε τον κώδικα |
|-----------|-------------------------------|
| **Διαφορετικό μέγεθος καμβά** | Περάστε ένα προσαρμοσμένο πλέγμα `size` στη `create_svg_document`, π.χ., `(400, 400)`. |
| **Πολλαπλά χρώματα** | Καλέστε `element.fill(color='…')` για κάθε σχήμα· μπορείτε επίσης να χρησιμοποιήσετε διαβαθμίσεις μέσω `svgwrite.gradients`. |
| **Διαφανές φόντο** | Παραλείψτε οποιοδήποτε `fill` στο ριζικό στοιχείο `<svg>`· το προεπιλεγμένο είναι διαφανές. |
| **Ενσωμάτωση κειμένου** | Χρησιμοποιήστε `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Μαζική δημιουργία** | Επανάληψη πάνω σε λίστα ονομάτων αρχείων και κλήση `export_logo_as_svg` για κάθε ένα, επαναχρησιμοποιώντας την ίδια λογική σχεδίασης. |

**Συμβουλή:** Όταν δημιουργείτε πολλά SVG σε pipeline CI, ορίστε `profile='tiny'` για να κρατήσετε το μέγεθος του αρχείου κάτω από 5 KB, κάτι που επιταχύνει την επεξεργασία downstream.

## Συμπέρασμα

Τώρα ξέρετε πώς να **δημιουργήσετε έγγραφο SVG**, **να ορίσετε χρώμα γεμίσματος SVG**, και **να αποθηκεύσετε το αρχείο SVG** για **εξαγωγή λογότυπου ως SVG** χρησιμοποιώντας τη βιβλιοθήκη `svgwrite` της Python. Η πλήρης λύση είναι ενσωματωμένη σε επαναχρησιμοποιήσιμες συναρτήσεις, καθιστώντας εύκολη την ενσωμάτωση σε web services, αυτοματοποιημένα scripts build ή επιτραπέζιες εφαρμογές.

Επόμενα βήματα, μπορείτε να εξερευνήσετε:

* Προσθήκη **πώς να δημιουργήσετε SVG** animations με στοιχεία `<animate>`  
* Μετατροπή του SVG σε PNG σε πραγματικό χρόνο με `cairosvg`  
* Ενσωμάτωση του παραγόμενου SVG απευθείας σε πρότυπα HTML για δυναμική επωνυμία  

Νιώστε ελεύθεροι να πειραματιστείτε με διαφορετικά σχήματα, χρώματα και μεγέθη—τα διανυσματικά γραφικά σας προσφέρουν άπειρη κλιμακωσιμότητα χωρίς απώλεια ποιότητας. Καλό κώδικα!

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετα χαρακτηριστικά API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}