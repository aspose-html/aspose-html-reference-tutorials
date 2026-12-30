---
category: general
date: 2026-12-30
description: Μάθετε πώς να διαμορφώνετε τη διαχείριση πόρων HTML με το Aspose.HTML.
  Περιορίστε το βάθος των ένθετων πόρων και αποθηκεύστε έγγραφα αποδοτικά χρησιμοποιώντας
  το HtmlSaveOptions.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- configure HTML resource handling
- resource handling options
- HtmlSaveOptions
- nested resource depth
- HTMLDocument save
language: el
lastmod: 2026-12-30
og_description: Διαμορφώστε τη διαχείριση πόρων HTML στο Aspose.HTML για να περιορίσετε
  το βάθος των ένθετων πόρων. Ακολουθήστε αυτόν τον πλήρη οδηγό για να αποθηκεύετε
  HTML αποδοτικά.
og_image_alt: Code view illustrating how to configure HTML resource handling with
  Aspose.HTML
og_title: Διαμόρφωση διαχείρισης πόρων HTML – βήμα‑βήμα οδηγός για το Aspose.HTML
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  headline: How to configure HTML resource handling in Aspose.HTML
  type: TechArticle
- description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  name: How to configure HTML resource handling in Aspose.HTML
  steps:
  - name: Sets a depth limit of five levels for resource handling.
    text: Sets a depth limit of five levels for resource handling.
  - name: Embeds all allowed resources directly into the output HTML.
    text: Embeds all allowed resources directly into the output HTML.
  - name: Loads `big.html` from the specified directory.
    text: Loads `big.html` from the specified directory.
  - name: Saves the processed file as `out.html`, respecting the depth limit.
    text: Saves the processed file as `out.html`, respecting the depth limit.
  type: HowTo
tags:
- Aspose.HTML
- HTML processing
- .NET
title: Πώς να ρυθμίσετε τη διαχείριση πόρων HTML στο Aspose.HTML
url: /el/python/general/how-to-configure-html-resource-handling-in-aspose-html/
---

# Πώς να διαμορφώσετε τη διαχείριση πόρων HTML στο Aspose.HTML

Αν χρειάζεστε **διαμόρφωση της διαχείρισης πόρων HTML** για μεγάλες ιστοσελίδες, αυτός ο οδηγός σας δείχνει τα ακριβή βήματα. Περιορίζοντας το βάθος των ένθετων πόρων αποτρέπετε ανεξέλεγκτες λήψεις και διατηρείτε τα αρχεία εξόδου προβλέψιμα.

Σε αυτό το tutorial θα δείτε πώς να χρησιμοποιήσετε το **ResourceHandlingOptions**, να το συνδέσετε με το **HtmlSaveOptions**, και τελικά να αποθηκεύσετε ένα `HTMLDocument` με τα διαμορφωμένα όρια. Δεν απαιτούνται εξωτερικά εργαλεία—μόνο η βιβλιοθήκη Aspose.HTML για .NET.

## Προαπαιτούμενα

* .NET 6.0 ή νεότερο εγκατεστημένο  
* Άδεια ή δωρεάν έκδοση αξιολόγησης του **Aspose.HTML for .NET**  
* Ένα IDE όπως το Visual Studio 2022 (οποιοσδήποτε επεξεργαστής που υποστηρίζει C# λειτουργεί)  

Τα αποσπάσματα κώδικα υποθέτουν ότι έχετε προσθέσει το πακέτο NuGet `Aspose.Html` στο έργο σας:

```bash
dotnet add package Aspose.Html
```

## Βήμα 1: Δημιουργία και διαμόρφωση **resource handling options**

Το πρώτο που πρέπει να κάνετε είναι να δημιουργήσετε ένα αντικείμενο `ResourceHandlingOptions` και να ορίσετε το `MaxHandlingDepth`. Αυτή η ιδιότητα λέει στον αποθηκευτή πόσα επίπεδα συνδεδεμένων πόρων (εικόνες, CSS, scripts κ.λπ.) πρέπει να ακολουθήσει πριν σταματήσει.

```csharp
using Aspose.Html;
using Aspose.Html.Saving;

// Step 1 – configure resource handling
var handlingOptions = new ResourceHandlingOptions
{
    // Stop after 5 levels of nested resources.
    MaxHandlingDepth = 5
};
```

*Γιατί είναι σημαντικό:* Οι μεγάλες σελίδες HTML συχνά παραπέμπουν σε άλλες σελίδες, οι οποίες με τη σειρά τους παραπέμπουν σε περισσότερους πόρους. Χωρίς περιορισμό βάθους, ο αποθηκευτής μπορεί να διασχίσει ολόκληρο το διαδίκτυο, οδηγώντας σε σφάλματα έλλειψης μνήμης ή υπερβολικά μεγάλα αρχεία εξόδου. Ορίζοντας το `MaxHandlingDepth` σε έναν λογικό αριθμό, όπως **5**, εξισορροπεί την πληρότητα με την απόδοση.

## Βήμα 2: Συνδέστε τις επιλογές με **HtmlSaveOptions**

Στη συνέχεια, δημιουργήστε μια παρουσία `HtmlSaveOptions` και αναθέστε το `ResourceHandlingOptions` που μόλις διαμορφώσατε. Το `HtmlSaveOptions` ελέγχει πώς το έγγραφο γράφεται στο δίσκο, συμπεριλαμβανομένου του αν οι πόροι θα ενσωματωθούν, θα αποθηκευτούν εξωτερικά ή θα αγνοηθούν.

```csharp
// Step 2 – attach the handling options to save options
var saveOptions = new HtmlSaveOptions
{
    ResourceHandlingOptions = handlingOptions,
    // Optional: embed all resources into the HTML file.
    EmbedResources = true
};
```

*Γιατί είναι σημαντικό:* Συνδέοντας το `ResourceHandlingOptions` με το `HtmlSaveOptions`, εξασφαλίζετε ότι το όριο βάθους θα τηρηθεί κατά τη διάρκεια της λειτουργίας αποθήκευσης. Η σημαία `EmbedResources` είναι προαιρετική αλλά συχνά χρήσιμη όταν χρειάζεστε ένα ενιαίο αυτό‑συμπεριλαμβανόμενο αρχείο HTML.

## Βήμα 3: Φορτώστε το πηγαίο έγγραφο HTML και αποθηκεύστε το με τις διαμορφωμένες επιλογές

Τώρα φορτώστε το αρχικό αρχείο HTML με το `HTMLDocument` και καλέστε τη μέθοδο `Save`, περνώντας το `HtmlSaveOptions`. Ο αποθηκευτής θα τηρήσει το μέγιστο βάθος διαχείρισης που ορίσατε προηγουμένως.

```csharp
// Step 3 – load and save the document using the configured options
var sourcePath = @"YOUR_DIRECTORY\big.html";
var outputPath = @"YOUR_DIRECTORY\out.html";

var document = new HTMLDocument(sourcePath);
document.Save(outputPath, saveOptions);
```

*Γιατί είναι σημαντικό:* Αυτή η ενιαία κλήση εκτελεί το βαρέως φορτίου έργο—ανάλυση του πηγαίου, λήψη των συνδεδεμένων πόρων μέχρι το καθορισμένο βάθος, και εγγραφή του τελικού HTML. Επειδή έχετε **διαμορφώσει τη διαχείριση πόρων HTML**, η λειτουργία ολοκληρώνεται γρήγορα και το μέγεθος της εξόδου παραμένει ελεγχόμενο.

### Αναμενόμενο αποτέλεσμα

Μετά την εκτέλεση του προγράμματος, το `out.html` θα περιέχει:

* Το αρχικό markup από το `big.html`  
* Όλους τους πόρους μέχρι πέντε επίπεδα βάθος (εικόνες, CSS, γραμματοσειρές κ.λπ.) ενσωματωμένους άμεσα εάν το `EmbedResources` είναι `true`  
* Καμία αναφορά σε πόρους πέρα από το πέμπτο επίπεδο, αποτρέποντας σπασμένες ή ατέρμονες λήψεις  

Ανοίξτε το `out.html` σε έναν φυλλομετρητή για να επαληθεύσετε ότι η σελίδα αποδίδει σωστά και ότι δεν γίνονται εξωτερικές κλήσεις δικτύου για πόρους μεγαλύτερου βάθους.

## Συνηθισμένες παραλλαγές και ειδικές περιπτώσεις

| Κατάσταση | Πώς να προσαρμόσετε τον κώδικα |
|-----------|-------------------------------|
| **Θέλετε να αγνοήσετε όλους τους εξωτερικούς πόρους** | Ορίστε `saveOptions.EmbedResources = false` και προαιρετικά `saveOptions.ResourceSavingMode = ResourceSavingMode.NoResources`. |
| **Απαιτείται διαφορετικό βάθος για συγκεκριμένο έργο** | Αλλάξτε το `handlingOptions.MaxHandlingDepth` στον απαιτούμενο αριθμό (π.χ., `2` για ρηχές αποθηκεύσεις). |
| **Αποθήκευση σε ροή μνήμης αντί για αρχείο** | Αντικαταστήστε το `document.Save(outputPath, saveOptions);` με `using var stream = new MemoryStream(); document.Save(stream, saveOptions);` |
| **Εκτέλεση σε .NET Core χωρίς άδεια** | Χρησιμοποιήστε τη δωρεάν λειτουργία αξιολόγησης· η χρήση του API παραμένει η ίδια. |
| **Επεξεργασία πολλών αρχείων HTML σε παρτίδα** | Τυλίξτε τη λογική των τριών βημάτων σε έναν βρόχο `foreach` και επαναχρησιμοποιήστε το ίδιο αντικείμενο `saveOptions` για να αποφύγετε περιττές εκχωρήσεις. |

**Συμβουλή:** Εάν παρατηρήσετε ελλιπείς εικόνες μετά την αποθήκευση, αυξήστε το `MaxHandlingDepth` ή ελέγξτε το πηγαίο HTML για ένθετα `<iframe>` ή δηλώσεις CSS `@import` που μπορεί να υπερβαίνουν το όριο.

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω υπάρχει μια πλήρης εφαρμογή κονσόλας που δείχνει όλη τη ροή εργασίας. Αντιγράψτε τον κώδικα σε ένα νέο `.csproj` και τρέξτε το.

```csharp
using System;
using Aspose.Html;
using Aspose.Html.Saving;

namespace HtmlResourceHandlingDemo
{
    class Program
    {
        static void Main()
        {
            // Configure resource handling – stop after 5 levels.
            var handlingOptions = new ResourceHandlingOptions
            {
                MaxHandlingDepth = 5
            };

            // Prepare save options and attach the handling configuration.
            var saveOptions = new HtmlSaveOptions
            {
                ResourceHandlingOptions = handlingOptions,
                EmbedResources = true   // Produce a single self‑contained HTML file.
            };

            // Paths – modify to point to your actual files.
            string sourcePath = @"YOUR_DIRECTORY\big.html";
            string outputPath = @"YOUR_DIRECTORY\out.html";

            // Load the source document.
            var document = new HTMLDocument(sourcePath);

            // Save using the configured options.
            document.Save(outputPath, saveOptions);

            Console.WriteLine($"Document saved to {outputPath} with max handling depth {handlingOptions.MaxHandlingDepth}.");
        }
    }
}
```

**Τι κάνει αυτό το πρόγραμμα:**

1. Ορίζει όριο βάθους πέντε επιπέδων για τη διαχείριση πόρων.  
2. Ενσωματώνει όλους τους επιτρεπόμενους πόρους άμεσα στο αρχείο HTML εξόδου.  
3. Φορτώνει το `big.html` από τον καθορισμένο φάκελο.  
4. Αποθηκεύει το επεξεργασμένο αρχείο ως `out.html`, τηρώντας το όριο βάθους.  

Εκτελέστε το πρόγραμμα, έπειτα ανοίξτε το `out.html` σε οποιονδήποτε φυλλομετρητή. Θα πρέπει να δείτε τη σελίδα να αποδίδεται ακριβώς όπως το αρχικό, αλλά χωρίς αιτήματα δικτύου για πόρους μεγαλύτερου από πέντε επιπέδων βάθους.

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **διαμορφώσετε τη διαχείριση πόρων HTML** στο Aspose.HTML, να περιορίσετε το ένθετο βάθος πόρων και να αποθηκεύετε έγγραφα αποδοτικά. Δημιουργώντας ένα αντικείμενο `ResourceHandlingOptions`, συνδέοντάς το με το `HtmlSaveOptions` και χρησιμοποιώντας αυτές τις επιλογές κατά την κλήση του `HTMLDocument.Save`, αποκτάτε πλήρη έλεγχο του πώς επεξεργάζονται τα εξωτερικά περιουσιακά στοιχεία.

Στη συνέχεια, μπορείτε να εξερευνήσετε:

* **Λεπτομερή ρύθμιση των τρόπων αποθήκευσης πόρων** (π.χ., `ResourceSavingMode.External`)  
* **Συμπίεση ενσωματωμένων πόρων** για μείωση του μεγέθους του αρχείου  
* **Επεξεργασία σε παρτίδες πολλαπλών αρχείων HTML** με παράλληλη εκτέλεση για μεταναστεύσεις μεγάλης κλίμακας  

Πειραματιστείτε με διαφορετικές τιμές του `MaxHandlingDepth` και στρατηγικές ενσωμάτωσης για να βρείτε το ιδανικό σημείο για τις απαιτήσεις απόδοσης και μεγέθους του έργου σας. Καλή προγραμματιστική!

## Τι θα πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετιζόμενα θέματα που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να σας βοηθήσει να κατακτήσετε πρόσθετες δυνατότητες του API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Προσαρμοσμένος Διαχειριστής Πόρων στο Aspose HTML – Οδηγός Αποθήκευσης σε Ροή](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Πώς να περιορίσετε το ένθετο βάθος πόρων με το Aspose.HTML σε Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)
- [Δημιουργία επιλογών διαχείρισης πόρων και φόρτωση εγγράφου HTML σε Python](/html/english/python/general/create-resource-handling-options-and-load-an-html-document-i/)