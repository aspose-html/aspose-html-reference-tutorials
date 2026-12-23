---
category: general
date: 2026-12-22
description: Δημιουργήστε PNG από HTML χρησιμοποιώντας C# και GroupDocs.Viewer. Μάθετε
  πώς να αποδίδετε HTML σε PNG, να μετατρέπετε HTML σε PNG και να αποθηκεύετε HTML
  ως PNG με λίγες γραμμές κώδικα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: el
lastmod: 2026-12-22
og_description: Δημιουργήστε PNG από HTML σε C#. Αυτό το σεμινάριο δείχνει πώς να
  αποδώσετε HTML σε PNG, να μετατρέψετε HTML σε PNG και να αποθηκεύσετε HTML ως PNG
  αποδοτικά.
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: Δημιουργία PNG από HTML με C# – γρήγορος οδηγός βήμα‑βήμα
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
title: Πώς να δημιουργήσετε PNG από HTML με C# και GroupDocs.Viewer
url: /el/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να δημιουργήσετε PNG από HTML με C# και GroupDocs.Viewer

Αν χρειάζεστε **να δημιουργήσετε PNG από HTML** σε μια εφαρμογή .NET, αυτός ο οδηγός σας καθοδηγεί βήμα-βήμα. Θα δείτε πώς να αποδώσετε HTML σε PNG, να μετατρέψετε HTML σε PNG και να αποθηκεύσετε HTML ως PNG χρησιμοποιώντας μόνο μερικές γραμμές κώδικα C#.

Η απόδοση του HTML ως εικόνα είναι χρήσιμη όταν θέλετε να δημιουργήσετε μικρογραφίες, να ενσωματώσετε περιεχόμενο ιστού σε αναφορές ή να αρχειοθετήσετε σελίδες ως στατικές εικόνες. Το παρακάτω παράδειγμα χρησιμοποιεί την επίσημη βιβλιοθήκη GroupDocs.Viewer για .NET, έτσι ο κώδικας βασίζεται μόνο σε πραγματικές κλήσεις API.

## Προαπαιτούμενα

* .NET 6.0 SDK ή νεότερο εγκατεστημένο  
* Ένα IDE συμβατό με C# (Visual Studio, Rider, VS Code, κ.λπ.)  
* Ένα έγκυρο άδεια GroupDocs.Viewer για .NET (η δωρεάν δοκιμή λειτουργεί για δοκιμές)  
* Ένα αρχείο HTML (`styled.html`) που θέλετε να μετατρέψετε  

## Βήμα 1: Εγκατάσταση του πακέτου NuGet GroupDocs.Viewer

Ανοίξτε ένα τερματικό στο φάκελο του έργου σας και εκτελέστε:

```bash
dotnet add package GroupDocs.Viewer
```

Το πακέτο προσθέτει την κλάση `Viewer` και τον τύπο `ImageOptions` που χρειάζεστε για **να αποδώσετε HTML σε PNG**.

## Βήμα 2: Ρύθμιση του έργου και εισαγωγή namespaces

Δημιουργήστε μια νέα εφαρμογή console ή προσθέστε τον παρακάτω κώδικα σε ένα υπάρχον έργο:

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

### Γιατί αυτά τα namespaces;

- `GroupDocs.Viewer` παρέχει την κλάση `Viewer` που αναλύει HTML και άλλους τύπους εγγράφων.  
- `GroupDocs.Viewer.Options` περιέχει το `ImageOptions`, το οποίο ελέγχει πώς δημιουργείται το PNG (μέγεθος, ανάλυση, κ.λπ.).  

## Βήμα 3: Επεξήγηση κάθε μέρους του κώδικα

### Αρχικοποίηση του viewer

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*Ο κατασκευαστής `Viewer` διαβάζει το αρχείο HTML και δημιουργεί μια εσωτερική αναπαράσταση έτοιμη για απόδοση.*  
`LoadOptions.BasePath` ενημερώνει το viewer πού να ψάξει για συνδεδεμένα αρχεία CSS, εικόνες ή γραμματοσειρές, αποτρέποντας σφάλματα “resource not found”.

### Διαμόρφωση επιλογών απόδοσης εικόνας

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` δεν εκθέτει ιδιότητα `FontStyle` επειδή το viewer αυτόματα σέβεται τις ετικέτες `<b>`, `<i>` και τις δηλώσεις CSS font‑weight/‑style που βρίσκονται στο πηγαίο HTML. Μπορείτε ακόμη να ελέγξετε το μέγεθος εξόδου και το DPI, κάτι που είναι χρήσιμο για μικρογραφίες υψηλής ανάλυσης.

### Απόδοση και αποθήκευση του PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

Η μέθοδος `View` γράφει την αποδοθείσα εικόνα απευθείας στο παρεχόμενο `Stream`. Η επέκταση αρχείου (`.png`) καθορίζει τη μορφή εικόνας, έτσι μπορείτε να αλλάξετε σε `.jpeg` απλώς αλλάζοντας τη διαδρομή εξόδου.

## Βήμα 4: Εκτέλεση του προγράμματος και επαλήθευση του αποτελέσματος

1. Δομήστε το έργο: `dotnet build`  
2. Εκτελέστε το: `dotnet run`  

Μετά την ολοκλήρωση του προγράμματος, ανοίξτε το `C:\Temp\styled.png`. Θα πρέπει να δείτε μια απόδοση pixel‑perfect του `styled.html`.

![HTML αποδομένο ως PNG](rendered-html.png "Αποτέλεσμα απόδοσης του styled.html σε PNG")

*Κείμενο alt για την παραπάνω εικόνα: “HTML αποδομένο ως PNG χρησιμοποιώντας GroupDocs.Viewer σε C#”*  

## Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

| Situation | How to handle it |
|-----------|-----------------|
| **Μεγάλα αρχεία HTML** | Επανάληψη πάνω στο `viewer.PageCount` και κλήση του `viewer.View(options, stream)` για κάθε σελίδα ώστε να δημιουργηθούν πολλαπλά αρχεία PNG. |
| **Εξωτερικοί πόροι (CSS, εικόνες)** | Ορίστε το `LoadOptions.BasePath` στο φάκελο που περιέχει αυτούς τους πόρους (όπως φαίνεται στον κώδικα). |
| **Απαιτείται διαφανές φόντο** | Προσθέστε `options.BackgroundColor = System.Drawing.Color.Transparent;` – το PNG υποστηρίζει διαφάνεια. |
| **Διαφορετικό DPI** | Ορίστε `options.Resolution = 300;` για έξοδο εκτύπωσης υψηλής ποιότητας. |
| **Μόνο ένα τμήμα της σελίδας** | Χρησιμοποιήστε `options.CropArea` για να ορίσετε ένα ορθογώνιο που θα πρέπει να καταγραφεί. |

**Συμβουλή:** Όταν μετατρέπετε πολλά αρχεία HTML σε παρτίδα, επαναχρησιμοποιήστε ένα μόνο αντικείμενο `Viewer` ανά αρχείο και απελευθερώστε το άμεσα. Αυτό μειώνει την πίεση μνήμης σε υπηρεσίες που τρέχουν για μεγάλο χρονικό διάστημα.

## Βήμα 5: Εκκαθάριση πόρων (προαιρετικό)

Η κλάση `Viewer` υλοποιεί το `IDisposable`. Η τοποθέτησή της σε μπλοκ `using`, όπως φαίνεται παραπάνω, εξασφαλίζει ότι οι μη διαχειριζόμενοι πόροι (αρχικές βιβλιοθήκες, χειριστές αρχείων) απελευθερώνονται μόλις ολοκληρωθεί η μετατροπή.

Αν προτιμάτε ρητή απελευθέρωση, μπορείτε να γράψετε:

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

## Συμπέρασμα

Τώρα ξέρετε πώς να **δημιουργήσετε PNG από HTML** χρησιμοποιώντας C# και GroupDocs.Viewer. Η πλήρης λύση φορτώνει ένα αρχείο HTML, διαμορφώνει τις επιλογές απόδοσης εικόνας και αποθηκεύει το αποτέλεσμα ως εικόνα PNG — όλα σε λίγες συνοπτικές γραμμές κώδικα.

### Τι να εξερευνήσετε στη συνέχεια

* **Απόδοση HTML σε JPEG** – αλλάξτε την επέκταση εξόδου σε `.jpeg` και προσαρμόστε τις ρυθμίσεις συμπίεσης μέσω `options.JpegQuality`.  
* **Μετατροπή παρτίδας** – επαναλάβετε πάνω σε έναν φάκελο με αρχεία HTML και καλέστε `ConvertHtmlToPng` για κάθε αρχείο.  
* **Τερματικό ASP.NET Core** – επιστρέψτε το ρεύμα PNG απευθείας από μια ενέργεια ελεγκτή για απόδοση εν κινήσει.  

Νιώστε ελεύθεροι να πειραματιστείτε με τις επιλογές απόδοσης ώστε να ταιριάζουν με τις οπτικές απαιτήσεις του έργου σας. Καλή προγραμματιστική!

## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά συναφή θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα-βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Δημιουργία εγγράφου HTML C# – Απόδοση HTML σε PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [Δημιουργία εγγράφου HTML C# – Απόδοση σε PNG με υψηλής ποιότητας έξοδο](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [Απόδοση HTML σε PNG και αποθήκευση σε ZIP με C# – Πλήρης οδηγός](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}