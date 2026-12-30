---
category: general
date: 2026-12-30
description: Μάθετε πώς να αποθηκεύετε ένα περικομμένο έγγραφο HTML με το Aspose.HTML
  για Python. Διαμορφώστε το βάθος διαχείρισης πόρων και δημιουργήστε καθαρό αποτέλεσμα
  σε λίγα λεπτά.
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
language: el
lastmod: 2026-12-30
og_description: Αποθηκεύστε το περικομμένο έγγραφο HTML με το Aspose.HTML για Python.
  Ακολουθήστε αυτόν τον οδηγό για να ρυθμίσετε το βάθος διαχείρισης πόρων και να παράγετε
  καθαρή έξοδο HTML.
og_image_alt: Screenshot of Python code using Aspose.HTML to save a trimmed HTML document
og_title: Αποθήκευση περικομμένου εγγράφου HTML με το Aspose.HTML για Python – οδηγός
  βήμα‑προς‑βήμα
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
title: Πώς να αποθηκεύσετε ένα περικομμένο έγγραφο HTML χρησιμοποιώντας το Aspose.HTML
  για Python
url: /el/python/general/how-to-save-trimmed-html-document-using-aspose-html-for-pyth/
---

# Πώς να αποθηκεύσετε ένα περικομμένο έγγραφο HTML χρησιμοποιώντας το Aspose.HTML για Python

Αν χρειάζεστε **save trimmed HTML document** μετά την αφαίρεση περιττών πόρων, αυτός ο οδηγός σας δείχνει τα ακριβή βήματα. Θα δείτε πώς να φορτώσετε ένα αρχείο HTML, να ρυθμίσετε το βάθος διαχείρισης πόρων και να γράψετε ένα καθαρό αρχείο εξόδου με το Aspose.HTML για Python.

Η περικοπή του HTML μειώνει το μέγεθος της σελίδας, βελτιώνει τον χρόνο φόρτωσης και εξαλείφει σπασμένους συνδέσμους. Το tutorial καλύπτει ολόκληρη τη ροή εργασίας, από τις προαπαιτήσεις μέχρι την επαλήθευση, και απαντά σε κοινά σενάρια “τι γίνεται αν” όπως η διαχείριση βαθιών δέντρων πόρων ή η διατήρηση συγκεκριμένων στοιχείων.

## Προαπαιτήσεις

Πριν ξεκινήσετε, βεβαιωθείτε ότι έχετε:

- Εγκατεστημένο Python 3.8 ή νεότερο.
- Ένα ενεργό license του Aspose.HTML για Python (ή ένα προσωρινό κλειδί αξιολόγησης).
- Το πακέτο `aspose-html` εγκατεστημένο μέσω `pip install aspose-html`.
- Ένα αρχείο πηγής HTML (`input.html`) τοποθετημένο σε γνωστό φάκελο.

Αυτά τα στοιχεία εξασφαλίζουν ότι ο κώδικας εκτελείται χωρίς πρόσθετη διαμόρφωση.

## Βήμα 1: Φόρτωση του εγγράφου HTML με την κλάση HTMLDocument

Η κλάση `HTMLDocument` αντιπροσωπεύει το αρχείο πηγής στη μνήμη. Η φόρτωση του αρχείου είναι η πρώτη απαίτηση για οποιαδήποτε περαιτέρω επεξεργασία.

```python
from aspose.html import HTMLDocument

# Load the source HTML document
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html")
```

*Γιατί αυτό είναι σημαντικό*: Η δημιουργία αντικειμένου `HTMLDocument` αναλύει το markup, δημιουργεί ένα δέντρο DOM και προετοιμάζει το έγγραφο για επεξεργασία. Χωρίς τη φόρτωση του εγγράφου, οι επόμενες επιλογές αποθήκευσης δεν έχουν πλαίσιο.

## Βήμα 2: Δημιουργία HtmlSaveOptions και ρύθμιση του βάθους διαχείρισης πόρων

`HtmlSaveOptions` σας επιτρέπει να ελέγξετε πώς αντιμετωπίζονται οι πόροι (εικόνες, CSS, scripts) κατά τη λειτουργία αποθήκευσης. Η ρύθμιση του `resource_handling_options.max_handling_depth` ορίζει πόσα επίπεδα συνδεδεμένων πόρων θα ακολουθήσει η βιβλιοθήκη.

```python
from aspose.html import HtmlSaveOptions, ResourceHandlingOptions

# Create save options and configure resource handling depth
save_options = HtmlSaveOptions()
save_options.resource_handling_options = ResourceHandlingOptions()
save_options.resource_handling_options.max_handling_depth = 4
```

*Γιατί αυτό είναι σημαντικό*: Ένα βάθος `4` λέει στο Aspose.HTML να ακολουθήσει έως και τέσσερα επίπεδα συνδεδεμένων πόρων (π.χ. ένα αρχείο CSS που εισάγει άλλο CSS). Η ρύθμιση του βάθους αποτρέπει την άπειρη επανάληψη και περικόπτει την έξοδο στα πιο σχετικούς πόρους.

### Κατανόηση του “βάθους διαχείρισης πόρων”

- **Depth 0** – Δεν αποθηκεύονται εξωτερικοί πόροι· παραμένει μόνο το αρχικό HTML.
- **Depth 1** – Αποθηκεύονται άμεσα συνδεδεμένοι πόροι (εικόνες, CSS, JS).
- **Depth 2‑4** – Αποθηκεύονται επίσης ένθετοι πόροι (π.χ. CSS που εισάγει άλλο CSS).
- **Depth > 4** – Σπάνια χρειάζεται· μπορεί να αυξήσει τον χρόνο επεξεργασίας.

Επιλέξτε ένα βάθος που ταιριάζει στις απαιτήσεις του έργου σας. Για τις περισσότερες εργασίες περικοπής ιστοσελίδων, ένα βάθος 3‑4 εξισορροπεί την πληρότητα με την απόδοση.

## Βήμα 3: Αποθήκευση του περικομμένου εγγράφου HTML

Με τις επιλογές διαμορφωμένες, καλέστε τη μέθοδο `save` για να γράψετε το καθαρό αρχείο. Η λειτουργία αυτή σέβεται τη ρύθμιση του βάθους και αφαιρεί οποιουσδήποτε πόρους πέρα από το καθορισμένο όριο.

```python
# Save the trimmed document using the configured options
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

*Γιατί αυτό είναι σημαντικό*: Η μέθοδος `save` γράφει ένα νέο αρχείο HTML που περιέχει μόνο τους πόρους μέχρι το καθορισμένο βάθος. Το αποτέλεσμα είναι ένα **save trimmed html document** που φορτώνεται πιο γρήγορα και είναι πιο εύκολο στην αρχειοθέτηση.

## Βήμα 4: Επαλήθευση της εξόδου (προαιρετικό αλλά συνιστάται)

Μετά την αποθήκευση, ανοίξτε το `output.html` σε έναν περιηγητή ή αναλύστε το με ένα εργαλείο όπως το BeautifulSoup για να βεβαιωθείτε ότι οι ανεπιθύμητοι πόροι έχουν αφαιρεθεί.

```python
from bs4 import BeautifulSoup

with open("YOUR_DIRECTORY/output.html", "r", encoding="utf-8") as f:
    soup = BeautifulSoup(f, "html.parser")

# Count <img> tags to verify image trimming
img_count = len(soup.find_all("img"))
print(f"Number of images in trimmed document: {img_count}")
```

Ο εκτυπωμένος αριθμός θα πρέπει να αντανακλά μόνο τις εικόνες που βρίσκονταν εντός του βάθους διαχείρισης. Αν ο αριθμός είναι μεγαλύτερος από το αναμενόμενο, επανεξετάστε την τιμή του `max_handling_depth`.

## Διαχείριση κοινών περιπτώσεων άκρων

### 1. Ελλιπείς πόροι

Αν ένας συνδεδεμένος πόρος δεν υπάρχει στο δίσκο ή δεν μπορεί να ληφθεί, το Aspose.HTML τον παραλείπει σιωπηρά. Για να εντοπίσετε ελλιπή στοιχεία, ενεργοποιήστε την καταγραφή:

```python
save_options.logging = True  # Enable detailed logs
```

Ελέγξτε την έξοδο της κονσόλας για προειδοποιήσεις σχετικά με μη διαθέσιμα αρχεία.

### 2. Μεγάλα αρχεία CSS με πολλαπλές εισαγωγές

Οι βαθιές αλυσίδες εισαγωγής CSS μπορούν να υπερβούν το προεπιλεγμένο βάθος. Αυξήστε προσεκτικά το `max_handling_depth`, καθώς υψηλότερες τιμές μπορεί να αυξήσουν την κατανάλωση μνήμης.

### 3. Διατήρηση συγκεκριμένων πόρων

Αν χρειάζεται να διατηρήσετε ένα συγκεκριμένο script ή stylesheet ανεξάρτητα από το βάθος, προσθέστε το χειροκίνητα μετά την αποθήκευση:

```python
# Append a custom script tag after trimming
script_tag = html_doc.create_element("script")
script_tag.set_attribute("src", "essential.js")
html_doc.body.append_child(script_tag)
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

### 4. Προβλήματα κωδικοποίησης

Το Aspose.HTML σέβεται την κωδικοποίηση του αρχικού εγγράφου. Για αρχεία πηγής UTF‑8, δεν απαιτούνται επιπλέον βήματα. Για άλλες κωδικοποιήσεις, καθορίστε το charset κατά τη φόρτωση:

```python
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html", encoding="iso-8859-1")
```

## Pro tips για βέλτιστη περικοπή

- **Reuse save options**: Δημιουργήστε ένα μόνο αντικείμενο `HtmlSaveOptions` αν επεξεργάζεστε πολλά αρχεία σε βρόχο· αυτό μειώνει το κόστος δημιουργίας αντικειμένων.
- **Batch processing**: Συνδυάστε τη φόρτωση, τη διαμόρφωση και την αποθήκευση μέσα σε έναν `for` βρόχο για να αυτοματοποιήσετε την περικοπή ολόκληρου καταλόγου.
- **Profile performance**: Χρησιμοποιήστε το module `time` της Python για να μετρήσετε πώς διαφορετικές τιμές βάθους επηρεάζουν τον χρόνο επεξεργασίας, ειδικά για μεγάλους ιστότοπους.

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

## Συχνές ερωτήσεις

**Q: Διατηρεί το περικομμένο έγγραφο τα ενσωματωμένα στυλ;**  
A: Ναι. Τα ενσωματωμένα `style` attributes είναι μέρος του markup HTML και διατηρούνται ανεξάρτητα από το βάθος.

**Q: Μπορώ να εξαιρέσω το JavaScript ενώ διατηρώ το CSS;**  
A: Ορίστε `save_options.resource_handling_options.resource_type = ResourceType.CSS` για να περιορίσετε τη διαχείριση μόνο στο CSS.

**Q: Θα ληφθούν τα εξωτερικά fonts;**  
A: Τα fonts που αναφέρονται μέσω `@font-face` θεωρούνται πόροι. Η συμπερίληψή τους εξαρτάται από το ρυθμισμένο βάθος και το φίλτρο `resource_type`.

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **save trimmed HTML document** χρησιμοποιώντας το Aspose.HTML για Python, να ρυθμίσετε το `resource handling depth` και να επαληθεύσετε την καθαρή έξοδο. Ο οδηγός κάλυψε τη φόρτωση της κλάσης HTMLDocument, τη ρύθμιση του HtmlSaveOptions, τη διαχείριση περιπτώσεων άκρων και τη βελτιστοποίηση επεξεργασίας σε batch.

Στη συνέχεια, εξερευνήστε σχετικές θεματικές όπως **convert HTML to PDF with Aspose.HTML**, **embed fonts in trimmed pages**, ή **integrate the trimming process into a CI pipeline**. Πειραματιστείτε με διαφορετικές τιμές βάθους και φίλτρα πόρων για να προσαρμόσετε την έξοδο στους στόχους απόδοσης του έργου σας.

---  
## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικές θεματικές που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κυριαρχήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [How to configure HTML resource handling in Python and load an HTML document](/html/english/python/general/how-to-configure-html-resource-handling-in-python-and-load-a/)
- [How to Set max_handling_depth in Aspose.HTML Python – Complete Guide](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [How to limit nested resource depth with Aspose.HTML in Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)