---
category: general
date: 2026-11-30
description: Μετατρέψτε HTML σε PDF χρησιμοποιώντας Python με ένα απλό script. Μάθετε
  επίσης πώς να αποθηκεύετε HTML ως PNG και να δημιουργείτε PDF από HTML γρήγορα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: el
lastmod: 2026-11-30
og_description: Μετατρέψτε HTML σε PDF χρησιμοποιώντας Python και επίσης αποθηκεύστε
  HTML ως PNG. Ακολουθήστε αυτόν τον βήμα‑βήμα οδηγό για να δημιουργήσετε γρήγορα
  PDF και εικόνες από HTML.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Μετατροπή HTML σε PDF και αποθήκευση HTML ως PNG – Οδηγός Python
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
title: Μετατροπή HTML σε PDF και αποθήκευση HTML ως PNG σε Python – πλήρης οδηγός
url: /el/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Μετατροπή HTML σε PDF και αποθήκευση HTML ως PNG σε Python – πλήρης οδηγός

Αν χρειάζεστε να **μετατρέψετε HTML σε PDF** άμεσα, αυτό το tutorial σας δείχνει ένα έτοιμο‑για‑εκτέλεση script Python που κάνει ακριβώς αυτό. Επιπλέον, θα δείτε πώς να **αποθηκεύσετε HTML ως PNG** ώστε να μπορείτε να δημιουργήσετε μια εικόνα από το ίδιο αρχείο πηγής χωρίς να βγείτε από τη βάση κώδικά σας.

Θα περάσετε από την εγκατάσταση ενός ελαφρού wrapper, τη ρύθμιση της υποκείμενης μηχανής, και τη συγγραφή μερικών γραμμών κώδικα που διαχειρίζονται τόσο την έξοδο PDF όσο και PNG. Στο τέλος θα μπορείτε να **δημιουργήσετε PDF από HTML** και **δημιουργήσετε εικόνα από HTML** με μία μόνο κλήση συνάρτησης.

## Προαπαιτούμενα

- Python 3.8 ή νεότερη εγκατεστημένη
- Βασική εξοικείωση με τη γραμμή εντολών
- Ένα αρχείο HTML που θέλετε να μετατρέψετε (π.χ., `report.html`)

Δεν απαιτούνται εξωτερικές υπηρεσίες· όλα εκτελούνται τοπικά.

## Βήμα 1: Εγκατάσταση των απαιτούμενων βιβλιοθηκών

Θα χρησιμοποιήσουμε το **pdfkit** για έξοδο PDF και το **imgkit** για έξοδο PNG. Και τα δύο είναι ελαφρά Python wrappers γύρω από τα binaries `wkhtmltopdf`/`wkhtmltoimage`, τα οποία αποδίδουν HTML χρησιμοποιώντας τη μηχανή WebKit.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Γιατί αυτά τα εργαλεία;**  
> `wkhtmltopdf` και `wkhtmltoimage` παράγουν αποτελέσματα pixel‑perfect επειδή αποδίδουν τη σελίδα ακριβώς όπως θα έκανε ένας φυλλομετρητής. Υποστηρίζουν επίσης CSS, JavaScript και σύγχρονες δυνατότητες HTML5, καθιστώντας τα αξιόπιστα για παραγωγικές εργασίες.

## Βήμα 2: Επαλήθευση των τοποθεσιών των binaries

Τα wrappers πρέπει να γνωρίζουν πού βρίσκονται τα εκτελέσιμα `wkhtmltopdf` και `wkhtmltoimage`. Στα περισσότερα συστήματα οι εγκαταστάτες τα τοποθετούν στο `PATH`, αλλά μπορείτε επίσης να καθορίσετε ρητή διαδρομή.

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

> **Συμβουλή:** Αν τα binaries είναι ήδη στο `PATH` σας, μπορείτε να παραλείψετε τη ρητή διαδρομή και απλώς να χρησιμοποιήσετε `pdfkit.configuration()` χωρίς ορίσματα.

## Βήμα 3: Γράψτε μια επαναχρησιμοποιήσιμη συνάρτηση μετατροπής

Παρακάτω υπάρχει μια σύντομη συνάρτηση που δέχεται μια διαδρομή αρχείου HTML και παράγει τόσο PDF όσο και PNG. Δείχνει **αποθήκευση HTML ως PDF** και **αποθήκευση HTML ως PNG** με μία κλήση.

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

### Επεξήγηση βασικών τμημάτων

- **Έλεγχος ύπαρξης αρχείου** – αποτρέπει σιωπηλή αποτυχία όταν η διαδρομή του HTML είναι λανθασμένη.
- **`enable-local-file-access`** – απαιτείται όταν το HTML σας αναφέρει τοπικά CSS ή εικόνες.
- **Ξεχωριστά λεξικά επιλογών** – σας δίνουν λεπτομερή έλεγχο πάνω στη δημιουργία PDF vs. PNG.
- **Διαχείριση εξαιρέσεων** – εμφανίζει σαφή μηνύματα σφάλματος, κάτι που είναι απαραίτητο για αποσφαλμάτωση σε CI pipelines.

## Βήμα 4: Εκτελέστε το script μετατροπής

Δημιουργήστε ένα μικρό driver script (ή τρέξτε το διαδραστικά) που δείχνει στο αρχείο HTML σας και στις επιθυμητές τοποθεσίες εξόδου.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Όταν εκτελέσετε το script:

```bash
python convert_html.py
```

θα πρέπει να δείτε:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Και τα δύο αρχεία θα εμφανιστούν στον καθορισμένο φάκελο, έτοιμα για επεξεργασία downstream (π.χ., συνημμένα email, αποθήκευση αρχείων, ή εξυπηρέτηση μέσω web).

## Βήμα 5: Επαλήθευση της εξόδου (προαιρετικό)

Μπορείτε γρήγορα να επιβεβαιώσετε τα αποτελέσματα με μερικούς ελέγχους Python:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Ένα μέγεθος διαφορετικό από μηδέν υποδεικνύει επιτυχημένη μετατροπή. Ανοίξτε το PDF σε οποιονδήποτε προβολέα και το PNG σε επεξεργαστή εικόνας για να βεβαιωθείτε ότι η διάταξη ταιριάζει με το αρχικό HTML.

## Ακραίες περιπτώσεις & Συνηθισμένα προβλήματα

| Situation                               | Solution                                                                                     |
|---------------------------------------- |----------------------------------------------------------------------------------------------|
| Το HTML χρησιμοποιεί σχετικές URL για πόρους      | Τρέξτε το script από τον φάκελο που περιέχει το HTML, ή ορίστε `base_url` στις επιλογές.   |
| Μεγάλες σελίδες προκαλούν αυξήσεις μνήμης         | Προσθέστε τις επιλογές `--javascript-delay` ή `--zoom` για να ελέγξετε την απόδοση.                          |
| Γραμματοσειρές που λείπουν στον διακομιστή             | Εγκαταστήστε τα απαιτούμενα πακέτα γραμματοσειρών ή ενσωματώστε web fonts μέσω `<link>` στο HTML.            |
| Η μετατροπή αποτυγχάνει με “exit status 1”   | Βεβαιωθείτε ότι το `enable-local-file-access` είναι ενεργοποιημένο· επίσης ελέγξτε ότι τα binaries wkhtml είναι εκτελέσιμα. |

## Συμβουλή Pro: Μαζική μετατροπή

Αν χρειάζεστε να **δημιουργήσετε PDF από HTML** για δεκάδες αρχεία, τυλίξτε την κλήση `convert_html` σε έναν βρόχο:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Αυτό το μοτίβο κλιμακώνεται σε χιλιάδες έγγραφα με ελάχιστες αλλαγές κώδικα.

## Συμπέρασμα

Τώρα έχετε μια αξιόπιστη, δια-πλατφόρμα μέθοδο για **μετατροπή HTML σε PDF** και **αποθήκευση HTML ως PNG** χρησιμοποιώντας Python. Η μοναδική συνάρτηση `convert_html` δείχνει τόσο **αποθήκευση HTML ως PDF** όσο και **αποθήκευση HTML ως PNG**, ενώ η συνοδευτική ρύθμιση εξηγεί **δημιουργία PDF από HTML** και **δημιουργία εικόνας από HTML** με σαφή, επαναλήψιμο τρόπο.

Από εδώ μπορείτε να εξερευνήσετε προχωρημένα θέματα όπως:

- Προσθήκη κεφαλίδων/υποσέλιδων στο PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Απόδοση σελίδων με διαγράμματα που δημιουργούνται από JavaScript (`pdf_options["javascript-delay"]`)
- Παράλληλη εκτέλεση μαζικών εργασιών με `concurrent.futures`

Μη διστάσετε να πειραματιστείτε με διαφορετικές επιλογές, να ενσωματώσετε προσαρμοσμένο CSS, ή να ενσωματώσετε το script σε μια υπηρεσία web που δέχεται payloads HTML

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε επιπλέον δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}