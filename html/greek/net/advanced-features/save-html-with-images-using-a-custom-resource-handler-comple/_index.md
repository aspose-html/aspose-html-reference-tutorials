---
category: document-processing
date: 2026-12-30
description: Αποθηκεύστε HTML με εικόνες χρησιμοποιώντας έναν προσαρμοσμένο διαχειριστή
  πόρων στο Aspose.HTML και συσκευάστε τα όλα σε αρχείο ZIP. Ακολουθήστε αυτόν τον
  βήμα‑βήμα οδηγό C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: el
lastmod: 2026-12-30
og_description: Αποθηκεύστε HTML με εικόνες χρησιμοποιώντας έναν προσαρμοσμένο διαχειριστή
  πόρων στο Aspose.HTML και ομαδοποιήστε το markup και τα περιουσιακά στοιχεία σε
  αρχείο ZIP. Μάθετε την πλήρη υλοποίηση σε C#.
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: Αποθήκευση HTML με εικόνες χρησιμοποιώντας προσαρμοσμένο διαχειριστή πόρων
  – Εγχειρίδιο C#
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
title: Αποθήκευση HTML με εικόνες χρησιμοποιώντας προσαρμοσμένο διαχειριστή πόρων
  – πλήρης οδηγός C#
url: /el/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# Αποθήκευση HTML με εικόνες χρησιμοποιώντας προσαρμοσμένο διαχειριστή πόρων – πλήρης οδηγός C#

Αν χρειάζεστε **αποθήκευση HTML με εικόνες χρησιμοποιώντας προσαρμοσμένο διαχειριστή πόρων**, αυτό το tutorial σας δείχνει ακριβώς πώς να το κάνετε με το Aspose.HTML για .NET. Συνδέοντας έναν διαχειριστή που καταγράφει κάθε εξωτερικό στοιχείο, μπορείτε να συσσωρεύσετε το markup και τις εικόνες του σε ένα ενιαίο αρχείο ZIP που λειτουργεί εκτός σύνδεσης.

Θα μάθετε πώς να:

* Υλοποιήσετε έναν προσαρμοσμένο `ResourceHandler` που λαμβάνει κάθε αίτημα εικόνας.  
* Φορτώσετε μια συμβολοσειρά HTML που αναφέρεται σε εξωτερικά αρχεία.  
* Διαμορφώσετε το `SaveOptions` ώστε να χρησιμοποιεί τον διαχειριστή.  
* **Δημιουργήσετε ZIP από HTML** ώστε η έξοδος να περιέχει τόσο το markup όσο και τους πόρους του.

Δεν απαιτούνται εργαλεία τρίτων—μόνο το Aspose.HTML και λίγες γραμμές C#.

## Προαπαιτήσεις

* .NET 6.0 ή νεότερη (ο κώδικας λειτουργεί επίσης σε .NET Framework 4.7+).  
* Πακέτο NuGet Aspose.HTML for .NET (`Aspose.Html`).  
* Βασική εξοικείωση με C# και ροές δεδομένων.

## Βήμα 1: Υλοποίηση του προσαρμοσμένου διαχειριστή πόρων

Δημιουργήστε μια κλάση που κληρονομεί από `ResourceHandler` και υπερκαλύπτει τη μέθοδο `HandleResource`. Η μέθοδος λαμβάνει ένα αντικείμενο `Resource` που περιγράφει τον ζητούμενο πόρο (π.χ., ένα αρχείο εικόνας). Επιστρέψτε ένα εγγράψιμο `Stream` όπου το Aspose.HTML θα γράψει το περιεχόμενο.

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

**Γιατί είναι σημαντικό:** Χωρίς διαχειριστή, το Aspose.HTML θα αγνοήσει τις εξωτερικές αναφορές κατά την αποθήκευση σε ZIP, με αποτέλεσμα σπασμένες εικόνες. Ο διαχειριστής εξασφαλίζει ότι κάθε συνδεδεμένο αρχείο αποθηκεύεται μαζί με το HTML.

## Βήμα 2: Φόρτωση του περιεχομένου HTML

Μπορείτε να φορτώσετε HTML από συμβολοσειρά, αρχείο ή URL. Σε αυτό το παράδειγμα το markup περιέχει μια ετικέτα `<img>` που δείχνει στο `logo.png`. Όταν το έγγραφο αποθηκευτεί, το Aspose.HTML θα ζητήσει από τον διαχειριστή το `logo.png`.

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **Συμβουλή:** Αν η εικόνα βρίσκεται στο δίσκο, τοποθετήστε την στον ίδιο φάκελο με το αρχείο ZIP εξόδου ή προσαρμόστε το χαρακτηριστικό `src` σε σχετική διαδρομή που μπορεί να επιλύσει ο διαχειριστής.

## Βήμα 3: Σύνδεση του διαχειριστή με το `SaveOptions`

Το `SaveOptions` σας επιτρέπει να ορίσετε τον `ResourceHandler`. Όταν καλέσετε αργότερα το `Save`, το Aspose.HTML θα ενεργοποιήσει τον διαχειριστή για κάθε εξωτερικό πόρο.

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## Βήμα 4: Αποθήκευση του εγγράφου ως αρχείο ZIP

Καλώντας το `Save` με `SaveFormat.ZIP` δημιουργείται ένα ενιαίο αρχείο που περιέχει το αρχείο HTML και όλους τους καταγεγραμμένους πόρους. Το παραγόμενο αρχείο μπορεί να ανοιχθεί σε οποιονδήποτε φυλλομετρητή χωρίς ελλιπείς εικόνες.

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**Αναμενόμενο αποτέλεσμα:**  

`output.zip` περιέχει:

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

Ανοίξτε το `output.html` από το ZIP σε έναν φυλλομετρητή και θα δείτε την εικόνα να εμφανίζεται σωστά.

## Πρόσθετες παρατηρήσεις για μεγάλους πόρους

### Χρήση ροής βασισμένης σε αρχείο αντί για `MemoryStream`

Το `MemoryStream` λειτουργεί για μικρές εικόνες, αλλά μπορεί να εξαντλήσει τη μνήμη με μεγάλους πόρους. Αντικαταστήστε το με ένα `FileStream` που γράφει απευθείας στον προσωρινό φάκελο:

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

Το Aspose.HTML συμπεριλαμβάνει αυτόματα τα προσωρινά αρχεία στο ZIP και τα διαγράφει μετά την ολοκλήρωση της αποθήκευσης.

### Διατήρηση της ιεραρχίας φακέλων

Αν χρειάζεται οι πόροι να εμφανίζονται σε υποφακέλους (π.χ., `images/logo.png`), ορίστε την ιδιότητα `RelativePath` στο αντικείμενο `Resource` πριν επιστρέψετε τη ροή:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### Διαχείριση CSS και γραμματοσειρών

Ο ίδιος διαχειριστής καταγράφει αρχεία CSS και γραμματοσειρών που αναφέρονται από το HTML. Δεν απαιτείται επιπλέον κώδικας· απλώς βεβαιωθείτε ότι το markup δείχνει σωστά σε αυτούς τους πόρους.

## Πλήρες λειτουργικό παράδειγμα

Παρακάτω βρίσκεται το ολοκληρωμένο, έτοιμο‑για‑εκτέλεση πρόγραμμα. Αντικαταστήστε την τιμή του `outputDir` με έναν υπάρχοντα φάκελο στο σύστημά σας.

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

Η εκτέλεση του προγράμματος παράγει το `output.zip` στο `C:\Temp\AsposeDemo`. Εξαγάγετε το αρχείο και ανοίξτε το `output.html`; η εικόνα εμφανίζεται ακριβώς όπως στο αρχικό markup.

## Συχνές ερωτήσεις και ειδικές περιπτώσεις

| Ερώτηση | Απάντηση |
|----------|--------|
| **Τι γίνεται αν το αρχείο εικόνας λείπει από το δίσκο;** | Ο διαχειριστής λαμβάνει ένα αίτημα για το `logo.png`. Αν το αρχείο δεν μπορεί να ανοιχθεί, το Aspose.HTML γράφει μια κενή ροή, με αποτέλεσμα σπασμένη αναφορά εικόνας. Προσθέστε διαχείριση σφαλμάτων μέσα στο `HandleResource` για να καταγράψετε τα ελλείποντα αρχεία ή να παρέχετε μια εναλλακτική εικόνα. |
| **Μπορώ να ελέγξω το επίπεδο συμπίεσης του ZIP;** | Το `SaveFormat.ZIP` εφαρμόζει ήδη την τυπική συμπίεση ZIP. Το Aspose.HTML δεν εκθέτει ρύθμιση επιπέδου συμπίεσης· θα χρειαστεί να επεξεργαστείτε το αρχείο με μια προσαρμοσμένη βιβλιοθήκη ZIP εάν έχετε ειδικές απαιτήσεις. |
| **Είναι δυνατόν να αποθηκεύσω απευθείας σε ροή αντί για αρχείο;** | Ναι. Δημιουργήστε ένα `MemoryStream zipStream = new MemoryStream();` και καλέστε `doc.Save(zipStream, SaveFormat.ZIP, opts);`. Στη συνέχεια γράψτε το `zipStream` σε βάση δεδομένων, σε HTTP response ή σε αποθήκευση cloud. |
| **Θα λειτουργήσει αυτό σε .NET Core / .NET 5+;** | Απόλυτα. Το Aspose.HTML στοχεύει στο .NET Standard 2.0, έτσι ο ίδιος κώδικας εκτελείται σε .NET Core, .NET 5, .NET 6 και μεταγενέστερες εκδόσεις. |

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **αποθηκεύετε HTML με εικόνες χρησιμοποιώντας προσαρμοσμένο διαχειριστή πόρων** και τη λειτουργία **create ZIP from HTML** του Aspose.HTML. Η λύση καταγράφει κάθε εξωτερικό πόρο, διατηρεί τη δομή των φακέλων και λειτουργεί σε όλες τις υποστηριζόμενες εκδόσεις .NET.

Από εδώ μπορείτε:

* **Συμπτύξτε πόρους HTML** για πρότυπα email, τεκμηρίωση εκτός σύνδεσης ή γεννήτριες στατικών ιστοτόπων.  
* Επεκτείνετε τον διαχειριστή για να γράφει πόρους σε αποθήκευση cloud (Azure Blob, AWS S

## Τι πρέπει να μάθετε επόμενα;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [αποθήκευση html ως zip με προσαρμοσμένο διαχειριστή πόρων – οδηγός βήμα‑βήμα](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [Προσαρμοσμένος Διαχειριστής Πόρων στο Aspose HTML – Οδηγός Αποθήκευσης σε Ροή](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Δημιουργία Εγγράφου HTML C# – Πλήρης Οδηγός με Προσαρμοσμένο Διαχειριστή Πόρων](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)