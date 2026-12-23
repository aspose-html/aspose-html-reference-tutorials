---
category: general
date: 2026-12-22
description: Μετατρέψτε docx σε png σε C# χρησιμοποιώντας το GroupDocs.Viewer με εξομάλυνση.
  Μάθετε πώς να εξάγετε ένα έγγραφο Word ως PNG γρήγορα και αξιόπιστα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert docx to png
- export word document as png
- how to export word to image format
- GroupDocs Viewer C#
- image rendering options
language: el
lastmod: 2026-12-22
og_description: Μετατροπή docx σε png σε C# με πλήρες παράδειγμα κώδικα. Αυτό το σεμινάριο
  δείχνει πώς να εξάγετε ένα έγγραφο Word ως PNG χρησιμοποιώντας εξομάλυνση για καθαρά
  αποτελέσματα.
og_image_alt: Screenshot of a Word page rendered as a PNG image after conversion
og_title: Μετατροπή docx σε png σε C# – βήμα‑βήμα οδηγός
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
title: Μετατροπή docx σε png σε C# – πλήρης οδηγός προγραμματισμού
url: /el/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-complete-programming-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Μετατροπή docx σε png σε C# – πλήρης προγραμματιστικός οδηγός

Αν χρειάζεστε **convert docx to png**, αυτός ο οδηγός σας δείχνει ακριβώς πώς να το κάνετε. Θα μάθετε έναν αξιόπιστο τρόπο για **export Word document as png** διατηρώντας τις άκρες ομαλές σε κάθε πλατφόρμα.

Θα περάσουμε από κάθε απαιτούμενο βήμα, από την εγκατάσταση του πακέτου NuGet μέχρι τη διαχείριση κοινών προβλημάτων όπως ελλιπή αρχεία ή ιδιαιτερότητες απόδοσης ανά πλατφόρμα. Στο τέλος του οδηγού θα έχετε μια αυτόνομη εφαρμογή console που παράγει εικόνες PNG υψηλής ποιότητας από οποιοδήποτε αρχείο DOCX.

## Τι θα μάθετε

* Πώς να φορτώσετε ένα αρχείο `.docx` με τη βιβλιοθήκη **GroupDocs.Viewer** για .NET.  
* Πώς να διαμορφώσετε το `ImageViewOptions` για antialiasing.  
* Πώς να αποδώσετε και να αποθηκεύσετε κάθε σελίδα ως αρχείο PNG.  
* Συμβουλές για αντιμετώπιση προβλημάτων και επέκταση της λύσης σε έγγραφα πολλαπλών σελίδων.  

## Προαπαιτούμενα

| Απαίτηση | Αιτία |
|-------------|--------|
| .NET 6.0 SDK ή νεότερο | Το παράδειγμα στοχεύει στο .NET 6, αλλά οποιοδήποτε runtime .NET 5+ λειτουργεί. |
| Visual Studio 2022 (ή οποιοδήποτε IDE) | Παρέχει IntelliSense και εύκολη δημιουργία έργου. |
| GroupDocs.Viewer for .NET (NuGet) | Παρέχει τις κλάσεις `Viewer` και `ImageViewOptions` που χρησιμοποιούνται στον κώδικα. |
| Αρχείο DOCX για δοκιμή | Το πηγαίο έγγραφο που θέλετε να μετατρέψετε. |

> **Συμβουλή:** Αν προτιμάτε μια διαφορετική βιβλιοθήκη (π.χ., Aspose.Words), η γενική ροή είναι η ίδια—φόρτωση, διαμόρφωση, και στη συνέχεια απόδοση. Τα αποσπάσματα κώδικα παρακάτω είναι συγκεκριμένα για το GroupDocs.Viewer επειδή το `ImageViewOptions` εκθέτει antialiasing από την αρχή.

## Βήμα 1: Εγκατάσταση του πακέτου NuGet GroupDocs.Viewer

Ανοίξτε ένα τερματικό στον φάκελο του έργου σας και εκτελέστε:

```bash
dotnet add package GroupDocs.Viewer
```

Το πακέτο προσθέτει το namespace `GroupDocs.Viewer`, το οποίο περιέχει την κλάση `Viewer` που χρησιμοποιείται για απόδοση.

## Βήμα 2: Δημιουργία έργου console και προσθήκη των using directives

```csharp
using System;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;
```

Αυτές οι οδηγίες σας δίνουν πρόσβαση στο βασικό API απόδοσης και στις επιλογές εικόνας που θα χρειαστούμε.

## Βήμα 3: Επικύρωση του αρχείου εισόδου και δημιουργία του viewer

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

*Γιατί είναι σημαντικό αυτό το βήμα*: `Viewer` αφαιρεί την πολυπλοκότητα της μορφής Word και την προετοιμάζει για απόδοση. Ο έλεγχος της ύπαρξης του αρχείου αποτρέπει μια `FileNotFoundException` κατά την εκτέλεση.

## Βήμα 4: Διαμόρφωση του `ImageViewOptions` για antialiasing

Το antialiasing λειαίνει τις άκρες σε Linux, macOS και οθόνες χαμηλής ανάλυσης. Χωρίς αυτό, το κείμενο και τα διανυσματικά γραφικά μπορεί να εμφανίζονται σκαλιστά.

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

> **Σημείωση:** Το `ImageViewOptions` λειτουργεί για PNG, JPEG και BMP. Η σημαία `UseAntialiasing` είναι η μοναδική ιδιότητα που απαιτείται για ένα καθαρό PNG αποτέλεσμα.

## Βήμα 5: Απόδοση του εγγράφου – σενάρια μονής σελίδας και πολλαπλών σελίδων

### 5‑α. Απόδοση μιας σελίδας (ή μόνο της πρώτης σελίδας)

```csharp
// Render only the first page
viewOptions.PageNumber = 1;
viewer.View(viewOptions);
Console.WriteLine("Page 1 rendered as PNG.");
```

### 5‑β. Απόδοση κάθε σελίδας σε DOCX πολλαπλών σελίδων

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

`Viewer.GetPagesCount()` επιστρέφει τον συνολικό αριθμό σελίδων, εξαλείφοντας την ανάγκη για μια μη υπάρχουσα ιδιότητα `Pages.Count`.

## Βήμα 6: Επαλήθευση του αποτελέσματος

Ανοίξτε τα παραγόμενα αρχεία PNG με οποιονδήποτε προβολέα εικόνας. Θα πρέπει να δείτε μια pixel‑perfect αναπαράσταση των αρχικών σελίδων Word, με ομαλό κείμενο και γραφικά χάρη στο antialiasing.

Αν οι εικόνες φαίνονται θολές, αυξήστε τις τιμές `DpiX` και `DpiY` στο `ImageViewOptions`. Ένα υψηλότερο DPI παρέχει περισσότερα pixel ανά ίντσα, βελτιώνοντας την καθαρότητα με κόστος μεγαλύτερου μεγέθους αρχείου.

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω υπάρχει ένα πλήρες `Program.cs` που μπορείτε να αντιγράψετε σε ένα νέο έργο console.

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

### Πώς να εκτελέσετε

1. Αντικαταστήστε το `YOUR_DIRECTORY` με μια απόλυτη ή σχετική διαδρομή στο μηχάνημά σας.  
2. Δομήστε το έργο: `dotnet build`.  
3. Εκτελέστε: `dotnet run`.  

Θα πρέπει να δείτε ένα μήνυμα επιτυχίας ακολουθούμενο από ένα αρχείο PNG ανά σελίδα στον φάκελο προορισμού.

## Συνηθισμένα προβλήματα και πώς να τα αποφύγετε

| Σύμπτωμα | Αιτία | Διόρθωση |
|---------|-------|-----|
| `System.TypeInitializationException` | Απουσία εγγενών εξαρτήσεων σε Linux | Εγκαταστήστε το `libgdiplus` (`sudo apt-get install libgdiplus`). |
| Κενό PNG αποτέλεσμα | Το αρχείο εισόδου είναι προστατευμένο με κωδικό ή κατεστραμμένο | Παρέχετε κωδικό μέσω `LoadOptions` κατά τη δημιουργία του `Viewer`. |
| Πολύ μεγάλα αρχεία PNG | Το DPI παραμένει σε υψηλή τιμή για απλά έγγραφα | Χρησιμοποιήστε το προεπιλεγμένο 96 DPI ή ορίστε μια μέτρια τιμή (150–300) μόνο όταν χρειάζεται. |
| Πολλαπλά αρχεία PNG με απρόσμενα ονόματα | `OutputFilePath` δεν ενημερώνεται ανά επανάληψη | Βεβαιωθείτε ότι η διαδρομή αρχείου περιλαμβάνει τον δείκτη σελίδας, όπως φαίνεται στον παραπάνω βρόχο. |

## Επέκταση της λύσης

* **Export to JPEG** – Αλλάξτε το `ImageFormat = ImageFileType.Jpeg` και προσαρμόστε την επέκταση αρχείου στο `OutputFilePath`.  
* **Batch conversion** – Τυλίξτε τη λογική απόδοσης σε έναν βρόχο `foreach` που διατρέχει όλα τα αρχεία `.docx` σε έναν φάκελο.  
* **ASP.NET Core integration** – Επιστρέψτε το PNG ως `FileResult` από μια ενέργεια ελεγκτή για μετατροπή κατόπιν ζήτησης.  

## Συμπέρασμα

Τώρα ξέρετε πώς να **convert docx to png** σε C# χρησιμοποιώντας το GroupDocs.Viewer, με πλήρες antialiasing για καθαρά αποτελέσματα. Ο οδηγός κάλυψε τα πάντα από την εγκατάσταση της βιβλιοθήκης μέχρι τη διαχείριση πολλαπλών σελίδων

## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικές θεματικές που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κατακτήσετε πρόσθετες δυνατότητες API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Πώς να ενεργοποιήσετε το Antialiasing κατά τη μετατροπή DOCX σε PNG/JPG](/html/english/net/generate-jpg-and-png-images/how-to-enable-antialiasing-when-converting-docx-to-png-jpg/)
- [Μετατροπή docx σε png σε C# – Πλήρης Οδηγός Βήμα‑βήμα](/html/english/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-full-step-by-step-guide/)
- [Εξαγωγή docx ως png – Πλήρης Οδηγός C#](/html/english/net/generate-jpg-and-png-images/export-docx-as-png-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}