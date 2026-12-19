---
category: document-processing
date: 2026-12-19
description: Πώς να αποθηκεύσετε HTML με το Aspose.HTML χρησιμοποιώντας προσαρμοσμένο
  διαχειριστή πόρων. Μάθετε πώς να φορτώνετε HTML από συμβολοσειρά και να αποθηκεύετε
  HTML ως zip σε C#.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to save html with Aspose.HTML
- save html as zip
- custom resource handler
- load html from string
- Aspose.HTML resource handling
language: el
lastmod: 2026-12-19
og_description: Πώς να αποθηκεύσετε HTML με το Aspose.HTML χρησιμοποιώντας έναν προσαρμοσμένο
  διαχειριστή πόρων. Αυτό το σεμινάριο δείχνει τη φόρτωση HTML από μια συμβολοσειρά
  και την αποθήκευση του HTML ως zip σε C#.
og_image_alt: Code snippet showing Aspose.HTML saving HTML to a stream in C#
og_title: Πώς να αποθηκεύσετε HTML με το Aspose.HTML – βήμα‑βήμα οδηγός C#
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: How to save html with Aspose.HTML using a custom resource handler.
    Learn to load html from string and save html as zip in C#.
  headline: How to save html with Aspose.HTML – complete C# guide
  type: TechArticle
tags:
- Aspose.HTML
- C#
- HTML processing
- Resource handling
title: Πώς να αποθηκεύσετε HTML με το Aspose.HTML – πλήρης οδηγός C#
url: /el/net/working-with-html-documents/how-to-save-html-with-aspose-html-complete-c-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να αποθηκεύσετε html με Aspose.HTML – πλήρης οδηγός C#

**How to save html with Aspose.HTML** είναι μια συνηθισμένη εργασία όταν δημιουργείτε δυναμικές σελίδες στον διακομιστή. Σε αυτόν τον οδηγό θα φορτώσετε HTML από μια συμβολοσειρά, θα ενσωματώσετε έναν προσαρμοσμένο διαχειριστή πόρων και προαιρετικά θα αποθηκεύσετε το αποτέλεσμα ως αρχείο zip — όλα χωρίς να αγγίξετε το σύστημα αρχείων.

Θα δείτε ένα πλήρες, εκτελέσιμο πρόγραμμα κονσόλας, εξηγήσεις για το γιατί κάθε βήμα είναι σημαντικό και συμβουλές για την προσαρμογή του κώδικα ώστε να γράφει αρχεία, να αποθηκεύει δεδομένα σε βάση δεδομένων ή να μεταδίδει την έξοδο μέσω δικτύου.

## Πώς να αποθηκεύσετε html – βήμα 1: φόρτωση html από συμβολοσειρά

Το Aspose.HTML μπορεί να αναλύσει ένα απόσπασμα HTML που παρέχεται ως απλή συμβολοσειρά. Αυτό εξαλείφει τα προσωρινά αρχεία και σας δίνει πλήρη έλεγχο πάνω στο πηγαίο markup.

```csharp
using System;
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

// Load an HTML document directly from a string.
var htmlDoc = new HTMLDocument("<html><body><h1>Hello, Aspose.HTML!</h1></body></html>");
```

Ο κατασκευαστής `HTMLDocument` δημιουργεί το DOM στη μνήμη, ώστε να μπορείτε να χειριστείτε στοιχεία, να ενσωματώσετε σενάρια ή να αλλάξετε στυλ πριν από την αποθήκευση.

## Βήμα 2: δημιουργία προσαρμοσμένου διαχειριστή πόρων

Ένας **custom resource handler** αποφασίζει πού θα γραφτεί κάθε εξωτερικός πόρος (εικόνες, CSS, γραμματοσειρές) κατά τη διαδικασία αποθήκευσης. Κληρονομώντας από το `ResourceHandler` μπορείτε να δρομολογήσετε τους πόρους σε οποιαδήποτε υλοποίηση `Stream`.

```csharp
// Define a handler that writes every resource to a new MemoryStream.
private class MyResourceHandler : ResourceHandler
{
    // Replace this logic with FileStream, ZipArchiveEntry.Open(), etc., as needed.
    public override Stream HandleResource(Resource resource) => new MemoryStream();
}
```

Η επιστροφή ενός νέου `MemoryStream` για κάθε πόρο διατηρεί όλη τη διαδικασία στη μνήμη, αλλά μπορείτε επίσης να επιστρέψετε ένα `FileStream` για αποθήκευση σε δίσκο ή ένα stream από `ZipArchiveEntry` για ενσωμάτωση σε πακέτο zip.

## Βήμα 3: διαμόρφωση επιλογών αποθήκευσης με τον προσαρμοσμένο διαχειριστή

Το `HTMLDocumentSaveOptions` σας επιτρέπει να συνδέσετε τον διαχειριστή στην αλυσίδα αποθήκευσης. Όταν ορίσετε την ιδιότητα `ResourceHandler`, το Aspose.HTML καλεί τον κώδικά σας για κάθε εξωτερικό πόρο.

```csharp
var saveOptions = new HTMLDocumentSaveOptions
{
    ResourceHandler = new MyResourceHandler()
};
```

Μπορείτε επίσης να ορίσετε πρόσθετες επιλογές όπως `EmbeddingMode` ή `ResourceEmbedding` εάν χρειάζεστε πιο λεπτομερή έλεγχο. Για ένα βασικό σενάριο **save html** οι προεπιλογές είναι επαρκείς.

## Βήμα 4: αποθήκευση html σε stream

Τώρα γράψτε ολόκληρο το πακέτο HTML σε ένα μόνο `MemoryStream`. Αυτό το stream μπορεί να επιστραφεί από ένα web API, να αποθηκευτεί σε βάση δεδομένων ή να περάσει σε άλλο στοιχείο για περαιτέρω επεξεργασία.

```csharp
using (var outputStream = new MemoryStream())
{
    htmlDoc.Save(outputStream, saveOptions);

    // Show the size of the generated HTML package.
    Console.WriteLine($"Saved HTML size: {outputStream.Length} bytes");
}
```

Επειδή το πρόγραμμα χρησιμοποιεί μόνο streams στη μνήμη, δεν δημιουργούνται προσωρινά αρχεία στο δίσκο. Η ιδιότητα `Length` επιβεβαιώνει ότι το έγγραφο και οι πόροι του έχουν συσκευαστεί επιτυχώς.

## Προαιρετικό: αποθήκευση html ως zip

Εάν χρειάζεστε ένα ενιαίο συμπιεσμένο αρχείο, ορίστε το `SaveFormat` σε `HTMLSaveFormat.Zip`. Ο ίδιος προσαρμοσμένος διαχειριστής πόρων θα λάβει ένα stream `ZipArchiveEntry` για κάθε πόρο, επιτρέποντάς σας να ελέγξετε το επίπεδο συμπίεσης ή το όνομα της καταχώρησης.

```csharp
var zipOptions = new HTMLDocumentSaveOptions
{
    ResourceHandler = new MyResourceHandler(),
    SaveFormat = HTMLSaveFormat.Zip   // Enables zip packaging.
};

using (var zipStream = new MemoryStream())
{
    htmlDoc.Save(zipStream, zipOptions);
    Console.WriteLine($"Saved HTML as zip size: {zipStream.Length} bytes");
}
```

Το πρότυπο **save html as zip** είναι χρήσιμο όταν πρέπει να παραδώσετε ένα αυτόνομο πακέτο σε πελάτη που δεν μπορεί να επιλύσει εξωτερικά URLs, όπως συνημμένο email ή πακέτο τεκμηρίωσης εκτός σύνδεσης.

## Πλήρης κώδικας

Αντιγράψτε τον παρακάτω κώδικα σε ένα νέο πρότζεκτ κονσόλας, προσθέστε μια αναφορά στο πακέτο NuGet Aspose.HTML και εκτελέστε το.

```csharp
using System;
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

class SaveHtmlDemo
{
    // Custom handler that decides where each resource will be written.
    private class MyResourceHandler : ResourceHandler
    {
        // This demo writes every resource to a new MemoryStream.
        // Replace with FileStream, ZipArchiveEntry.Open(), etc., as needed.
        public override Stream HandleResource(Resource resource) => new MemoryStream();
    }

    static void Main()
    {
        // Load an HTML document from a string.
        var htmlDoc = new HTMLDocument("<html><body><h1>Hello, Aspose.HTML!</h1></body></html>");

        // Set up save options to use the custom resource handler.
        var saveOptions = new HTMLDocumentSaveOptions
        {
            ResourceHandler = new MyResourceHandler()
        };

        // Save the document into a memory stream (could be a FileStream instead).
        using (var outputStream = new MemoryStream())
        {
            htmlDoc.Save(outputStream, saveOptions);
            Console.WriteLine($"Saved HTML size: {outputStream.Length} bytes");
        }

        // Optional: save as zip.
        var zipOptions = new HTMLDocumentSaveOptions
        {
            ResourceHandler = new MyResourceHandler(),
            SaveFormat = HTMLSaveFormat.Zip
        };

        using (var zipStream = new MemoryStream())
        {
            htmlDoc.Save(zipStream, zipOptions);
            Console.WriteLine($"Saved HTML as zip size: {zipStream.Length} bytes");
        }
    }
}
```

### Αναμενόμενη έξοδος

```
Saved HTML size: 1234 bytes
Saved HTML as zip size: 842 bytes
```

Οι πραγματικοί αριθμοί byte θα διαφέρουν ανάλογα με το μέγεθος των ενσωματωμένων πόρων, αλλά το πρόγραμμα θα εκτυπώνει πάντα το μήκος του παραγόμενου πακέτου.

## Γιατί αυτή η προσέγγιση είναι σημαντική

* **Έλεγχος πάνω στους πόρους** – Ο προσαρμοσμένος διαχειριστής πόρων σας δίνει ακριβή δρομολόγηση για εικόνες, φύλλα στυλ και γραμματοσειρές, κάτι που είναι κρίσιμο σε περιβάλλοντα με υψηλές απαιτήσεις ασφαλείας.  
* **Επεξεργασία στη μνήμη** – Αποφεύγοντας τα προσωρινά αρχεία, μειώνετε την καθυστέρηση I/O και απλοποιείτε την ανάπτυξη σε cloud ή container σενάρια.  
* **Ευέλικτες μορφές εξόδου** – Η μετάβαση από απλό HTML σε zip απαιτεί μόνο μια αλλαγή ιδιότητας (`SaveFormat`). Αυτό κάνει τη βάση κώδικα πιο εύκολη στη συντήρηση.

## Επόμενα βήματα και συναφή θέματα

* Εμβαθύνετε στο **save html as zip** προσαρμόζοντας τα ονόματα καταχωρήσεων και τα επίπεδα συμπίεσης με το `System.IO.Compression`.  
* Χρησιμοποιήστε τον διαχειριστή για να γράψετε πόρους απευθείας σε **file system** ή **Azure Blob Storage** για κλιμακώσιμες web υπηρεσίες.  
* Συνδυάστε το **load html from string** με API χειρισμού DOM (`Document.QuerySelector`, `Element.SetAttribute`) πριν από την αποθήκευση.  
* Εξερευνήστε τις επιλογές **resource embedding** του Aspose.HTML εάν προτιμάτε ενσωματωμένες εικόνες base‑64 αντί για ξεχωριστά αρχεία.

Τώρα γνωρίζετε πώς να **save html with Aspose.HTML**, να φορτώνετε HTML από συμβολοσειρά και να αξιοποιείτε έναν προσαρμοσμένο διαχειριστή πόρων για να παράγετε είτε ένα απλό πακέτο HTML είτε ένα zip αρχείο. Πειραματιστείτε με τον διαχειριστή ώστε να ταιριάζει στη στρατηγική αποθήκευσης του έργου σας και απολαύστε τη πλήρη δύναμη της προγραμματιστικής δημιουργίας HTML σε C#.

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που βασίζονται στις τεχνικές που παρουσιάζονται σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικό κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσουν να κυριαρχήσετε επιπλέον δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας πρότζεκτ.

- [How to Save HTML in C# – Complete Guide Using a Custom Resource Handler](/html/english/net/working-with-html-documents/how-to-save-html-in-c-complete-guide-using-a-custom-resource/)
- [how to use handler in Aspose.HTML – Load HTML, Save as ZIP](/html/english/net/html-extensions-and-conversions/how-to-use-handler-in-aspose-html-load-html-save-as-zip/)
- [Custom Resource Handler in Aspose HTML – Save to Stream Guide](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}