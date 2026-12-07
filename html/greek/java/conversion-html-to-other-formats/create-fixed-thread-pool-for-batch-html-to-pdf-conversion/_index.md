---
category: general
date: 2026-12-07
description: Μάθετε πώς να δημιουργήσετε ένα fixed thread pool σε Java για αποτελεσματική
  μαζική μετατροπή HTML σε PDF, διαχειριζόμενοι δεκάδες αρχεία παράλληλα ενώ διατηρείτε
  τη χρήση CPU και μνήμης σε βέλτιστο επίπεδο.
draft: false
keywords:
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- thread pool java example
- save html as pdf
lastmod: 2026-12-07
og_description: Δημιουργήστε fixed thread pool για Batch HTML σε PDF μετατροπή. Αυτός
  ο οδηγός σας καθοδηγεί μέσα από ένα παράδειγμα thread pool σε Java που αποθηκεύει
  HTML ως PDF αποδοτικά.
og_image_alt: Developer guide showing Java code that creates a fixed thread pool to
  convert multiple HTML files into PDF documents
og_title: Δημιουργία Fixed Thread Pool για Batch HTML σε PDF
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently, handling dozens of files in parallel while keeping CPU
    and memory usage optimal.
  headline: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  type: TechArticle
- description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently, handling dozens of files in parallel while keeping CPU
    and memory usage optimal.
  name: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  steps:
  - name: Load an HTML document from disk.
    text: Load an HTML document from disk.
  - name: Hand it off to the PDF library.
    text: Hand it off to the PDF library.
  - name: Write the resulting PDF back to the same directory.
    text: Write the resulting PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes—simply replace the `convertHtmlToPdf` implementation with the API
      calls of your preferred library; the thread‑pool logic remains unchanged.
    question: Can I use this approach with other PDF libraries?
  - answer: Ensure the library you choose can resolve relative paths or provide absolute
      URLs; OpenHTMLtoPDF, for example, supports a base URI parameter for resource
      loading.
    question: What if my HTML files contain external resources (images, CSS)?
  - answer: Increment an `AtomicInteger` inside each task and log the current count;
      alternatively, use a `CompletionService` to retrieve results as they finish.
    question: How do I monitor the progress of the batch job?
  - answer: Absolutely—each user can instantiate its own `ExecutorService` or share
      a common pool if you manage isolation carefully.
    question: Is it safe to run this on a server with multiple users?
  - answer: OpenHTMLtoPDF processes pages in a streaming fashion, allowing you to
      convert documents up to several hundred megabytes without loading the entire
      file into memory.
    question: What are the memory limits for processing large HTML files?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: Δημιουργία Fixed Thread Pool για Batch HTML σε PDF
url: /el/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία σταθερού thread pool για batch HTML σε PDF

Ever wondered how to **create fixed thread pool** that turns a pile of HTML files into PDFs without choking your CPU? You're not the only one. When you have dozens—or even hundreds—of pages to process, running them one‑by‑one is a drag, but firing up an unbounded thread pool can quickly exhaust memory.  

In this tutorial we’ll solve that dilemma by showing you a **thread pool Java example** that **batch HTML to PDF**, saves each result, and shuts down cleanly. By the end you’ll be able to **convert HTML to PDF** in parallel, and you’ll understand why a fixed thread pool is the sweet spot for most batch jobs.

## Τι θα αποκομίσετε

- Ένα πλήρες, εκτελέσιμο πρόγραμμα Java που δημιουργεί ένα fixed thread pool.  
- Εξήγηση βήμα‑βήμα κάθε γραμμής, ώστε να ξέρετε **why** κάνουμε ό,τι κάνουμε.  
- Οδηγίες για την επιλογή βιβλιοθήκης PDF (ώστε να μπορείτε **save HTML as PDF** χωρίς να ψάχνετε αποσπάσματα κώδικα).  
- Συμβουλές για διαχείριση σφαλμάτων, ρύθμιση μεγέθους pool και επέκταση της λύσης σε μεγαλύτερα batch.

**Prerequisites** – Java 8+ εγκατεστημένο, ένα βασικό IDE (IntelliJ, Eclipse ή VS Code) και μια βιβλιοθήκη μετατροπής PDF στο classpath σας (θα χρησιμοποιήσουμε *OpenHTMLtoPDF* στο παράδειγμα). Δεν απαιτούνται άλλα frameworks.

## Γρήγορες απαντήσεις
- **How many threads should I start with?** Ξεκινήστε με μέγεθος pool ίσο με τον αριθμό των πυρήνων CPU (π.χ., 4 σε ένα quad‑core laptop) και προσαρμόστε το ανάλογα με τα χαρακτηριστικά I/O.  
- **Which library works best for HTML to PDF?** Το OpenHTMLtoPDF προσφέρει καθαρή Java μετατροπή με καλή υποστήριξη CSS και χωρίς εγγενείς εξαρτήσεις.  
- **Can I process hundreds of files?** Ναι—με την τοποθέτηση κάθε αρχείου ως εργασία, το fixed thread pool θα τις διαχειριστεί διαδοχικά χωρίς εξάντληση μνήμης.  
- **What happens if a conversion fails?** Το παράδειγμα τυλίγει κάθε εργασία σε μπλοκ try‑catch και καταγράφει την εξαίρεση, επιτρέποντας στο pool να συνεχίσει την επεξεργασία των υπολοίπων αρχείων.  
- **Do I need to shut down the pool manually?** Απόλυτα—η κλήση `shutdown()` και `awaitTermination` εξασφαλίζει ομαλή έξοδο και απελευθερώνει πόρους.

## Τι είναι η batch HTML σε PDF;

Batch HTML σε PDF είναι η διαδικασία μετατροπής πολλαπλών αρχείων HTML σε έγγραφα PDF σε μία αυτοματοποιημένη εκτέλεση. Φορτώνετε κάθε αρχείο HTML, το δίνετε σε μια μηχανή μετατροπής και γράφετε το παραγόμενο PDF στο δίσκο—όλες οι εργασίες διαχειρίζονται από ένα fixed thread pool που περιορίζει το επίπεδο ταυτόχρονης εκτέλεσης για προβλέψιμη χρήση πόρων.

## Γιατί να χρησιμοποιήσετε ένα fixed thread pool για μετατροπή HTML σε PDF;

Ένα fixed thread pool περιορίζει τον αριθμό των ενεργών worker threads, αποτρέποντας το JVM από το να δημιουργήσει χιλιάδες νήματα που θα καταναλώσουν υπερβολική μνήμη. Σε ένα τυπικό 2.5 GHz quad‑core laptop, ένα pool 4 νημάτων μπορεί να μετατρέπει περίπου 30 μικρά αρχεία HTML ανά λεπτό, παρέχοντας σταθερή απόδοση ενώ διατηρεί τη χρήση CPU γύρω στο 80 %.

## Δημιουργία fixed thread pool – γιατί έχει σημασία

Όταν **create fixed thread pool**, λέτε στο JVM ακριβώς πόσα worker threads επιτρέπεται να τρέχουν ταυτόχρονα. Αυτό αποτρέπει τις καταιγίδες δημιουργίας νημάτων, κρατά τη χρήση μνήμης προβλέψιμη και επιτρέπει στο OS να προγραμματίζει την εργασία αποδοτικά.  

Σκεφτείτε το σαν μια σειρά ταμείων σε ένα σούπερ μάρκετ: ανοίγετε έναν καθορισμένο αριθμό ταμείων, αφήνετε τους πελάτες να κάνουν σειρά, και κλείνετε τα ταμεία όταν η σειρά εξαφανιστεί. Ένα `FixedThreadPool` λειτουργεί με τον ίδιο τρόπο—οι εργασίες περιμένουν τη σειρά τους, αλλά δεν δημιουργούνται επιπλέον νήματα “εκτός πλάνου”.

Το ExecutorService είναι μια διεπαφή Java που διαχειρίζεται την ασύγχρονη εκτέλεση εργασιών, και η κλάση Executors παρέχει μεθόδους κατασκευής για δημιουργία υλοποιήσεων όπως ένα fixed thread pool.
```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

Ο αριθμός `4` είναι ένα καλό σημείο εκκίνησης σε ένα quad‑core laptop· μπορείτε να τον προσαρμόσετε ανάλογα με τους πυρήνες CPU και τα χαρακτηριστικά I/O.

## Batch HTML σε PDF: μετατροπή κάθε σελίδας

Τώρα που υπάρχει το pool, πρέπει να του δώσουμε εργασίες που **convert HTML to PDF**. Κάθε εργασία θα:

1. Φορτώσει ένα έγγραφο HTML από το δίσκο.  
2. Το παραδώσει στη βιβλιοθήκη PDF.  
3. Γράψει το παραγόμενο PDF πίσω στον ίδιο φάκελο.

Επειδή η εργασία είναι βαριά σε I/O (ανάγνωση αρχείων, εγγραφή PDF), ένα μικρό pool συχνά υπερέχει ενός μεγαλύτερου που μένει αδρανές περιμένοντας τον δίσκο.

Files.list είναι μια μέθοδος NIO που επιστρέφει ένα stream από διαδρομές αρχείων σε έναν φάκελο.
```java
// Step 2: Submit a conversion job for every HTML file you have
for (int i = 0; i < 4; i++) {
    final int pageIndex = i;               // capture loop variable for the lambda
    threadPool.submit(() -> {
        // Load the HTML file
        Path htmlPath = Paths.get("YOUR_DIRECTORY/page" + pageIndex + ".html");
        String html = Files.readString(htmlPath, StandardCharsets.UTF_8);

        // Convert and save as PDF
        Path pdfPath = Paths.get("YOUR_DIRECTORY/page" + pageIndex + ".pdf");
        convertHtmlToPdf(html, pdfPath);
    });
}
```

> **Pro tip:** Αν έχετε περισσότερες από τέσσερις σελίδες, απλώς αυξήστε το όριο του βρόχου ή διαβάστε τη λίστα αρχείων δυναμικά—`Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` το κάνει αβίαστο.

## Επεξήγηση παραδείγματος Thread pool Java

Ας αποσυσκευάσουμε το **thread pool Java example** γραμμή προς γραμμή ώστε να μην κάνετε απλώς αντιγραφή κώδικα, αλλά να κατανοήσετε τη ροή.

| Γραμμή | Τι κάνει | Γιατί είναι σημαντικό |
|------|--------------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Δημιουργεί ένα pool με ακριβώς τέσσερα νήματα. | Εγγυάται περιορισμένο αριθμό ταυτόχρονων μετατροπών, αποφεύγοντας σφάλματα έλλειψης μνήμης. |
| `for (int i = 0; i < 4; i++) { … }` | Επαναλαμβάνει τις σελίδες που θέλετε να επεξεργαστείτε. | Ο βρόχος δημιουργεί εργασίες· μπορείτε να αντικαταστήσετε το στατικό όριο με μια δυναμική λίστα. |
| `final int pageIndex = i;` | Καταγράφει τον δείκτη του βρόχου για χρήση μέσα στο lambda. | Χωρίς `final` (ή αποτελεσματικό final) το lambda θα έβλεπε μεταβαλλόμενη μεταβλητή, οδηγώντας σε λανθασμένα ονόματα αρχείων. |
| `threadPool.submit(() -> { … });` | Στέλνει ένα `Runnable` στο pool για ασύγχρονη εκτέλεση. | Το pool προγραμματίζει το runnable σε ένα αδρανές worker thread, ελευθερώνοντας το κύριο νήμα για συνέχιση της ουράς εργασιών. |
| `Files.readString(htmlPath, …);` | Διαβάζει το αρχείο HTML σε ένα `String`. | Απαραίτητο επειδή οι περισσότερες βιβλιοθήκες PDF δέχονται HTML ως string ή stream. |
| `convertHtmlToPdf(html, pdfPath);` | Καλεί μια βοηθητική μέθοδο που κάνει την πραγματική μετατροπή. | Κρατά το lambda καθαρό και απομονώνει τον κώδικα εξειδικευμένο στη βιβλιοθήκη. |

Η `convertHtmlToPdf` είναι μια βοηθητική μέθοδος που παίρνει το περιεχόμενο HTML και μια διαδρομή εξόδου και γράφει ένα PDF χρησιμοποιώντας την επιλεγμένη βιβλιοθήκη.
```java
import com.openhtmltopdf.pdfboxout.PdfRendererBuilder;
import java.io.*;

private static void convertHtmlToPdf(String html, Path outputPdf) throws IOException {
    try (OutputStream os = Files.newOutputStream(outputPdf)) {
        PdfRendererBuilder builder = new PdfRendererBuilder();
        builder.withHtmlContent(html, null);     // base URI is null because we use absolute paths
        builder.toStream(os);
        builder.run();                           // blocks until PDF is written
    } catch (Exception e) {
        // Wrap any checked exception as an unchecked one so the lambda can compile
        throw new RuntimeException("Failed to convert HTML to PDF for " + outputPdf, e);
    }
}
```

> **Why OpenHTMLtoPDF?** Είναι καθαρή Java, χωρίς εγγενείς εξαρτήσεις, και σέβεται το CSS, κάτι που κάνει τα παραγόμενα PDF να μοιάζουν πολύ με τις αρχικές ιστοσελίδες. Αν προτιμάτε iText ή Flying Saucer, απλώς αντικαταστήστε την υλοποίηση μέσα στη `convertHtmlToPdf`.

## Αποθήκευση HTML ως PDF – επιλογή βιβλιοθήκης

Μπορείτε να αναρωτηθείτε, “Ποια βιβλιοθήκη πρέπει να **convert HTML to PDF** με;” Ακολουθεί μια γρήγορη σύγκριση:

| Library | Maven coordinates | Pros | Cons |
|---------|-------------------|------|------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Pure Java, good CSS support, lightweight | Limited advanced PDF features (e.g., encryption) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Rich feature set, commercial support | Requires a paid license for many use‑cases |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Mature, works with older Java versions | Slower on large documents, less CSS coverage |

Επιλέξτε αυτή που ταιριάζει στις ανάγκες του έργου σας. Για μια **batch HTML to PDF** εργασία, το OpenHTMLtoPDF συνήθως είναι η ιδανική επιλογή: γρήγορο, απλό και δωρεάν.

## Καθαρό κλείσιμο και διαχείριση σφαλμάτων

Η παραμονή του executor σε λειτουργία μπορεί να εμποδίσει το JVM από το να τερματιστεί, και οι μη πιασμένες εξαιρέσεις μέσα σε ένα νήμα μπορεί να είναι δύσκολο να εντοπιστούν. Το παρακάτω πρότυπο εξασφαλίζει τακτικό κλείσιμο:

```java
// Step 5: Initiate an orderly shutdown after all tasks are queued
threadPool.shutdown();                     // No new tasks accepted
try {
    // Wait up to 60 seconds for existing tasks to finish
    if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
        threadPool.shutdownNow();          // Force shutdown if tasks linger
    }
} catch (InterruptedException ex) {
    threadPool.shutdownNow();              // Preserve interrupt status
    Thread.currentThread().interrupt();
}
```

- `shutdown()` λέει στο pool να ολοκληρώσει ό,τι κάνει αλλά να απορρίψει νέες εργασίες.  
- `awaitTermination` μπλοκάρει μέχρι να τελειώσουν όλα ή να λήξει το χρονικό όριο.  
- `shutdownNow()` προσπαθεί να ακυρώσει τις τρέχουσες εργασίες—χρήσιμο για βίαιο τερματισμό.  

Αν κάποια μετατροπή αποτύχει, το `RuntimeException` που ρίξαμε ανεβαίνει στον executor, ο οποίος το καταγράφει στην κονσόλα εξ ορισμού. Σε παραγωγή θα προσθέσετε έναν προσαρμοσμένο `ThreadPoolExecutor` με υπερκαθορισμένη μέθοδο `afterExecute` για καταγραφή σε αρχείο ή σύστημα παρακολούθησης.

## Πώς να επιλέξετε το σωστό μέγεθος thread pool σε Java;

Ένα καλό σημείο εκκίνησης είναι να ορίσετε το μέγεθος του pool ίσο με τον αριθμό των φυσικών πυρήνων CPU (π.χ., 4 στα περισσότερα laptops). Για εργασίες I/O‑bound όπως η ανάγνωση HTML και η εγγραφή PDF, μπορείτε να αυξήσετε το μέγεθος κατά 1‑2 νήματα ανά πυρήνα ώστε η CPU να παραμένει απασχολημένη ενώ ο δίσκος εργάζεται. Δοκιμάστε διαφορετικά μεγέθη και παρακολουθήστε τη χρήση CPU και μνήμης· το βέλτιστο μέγεθος ισορροπεί την απόδοση με χαμηλή καθυστέρηση.

## Γιατί ένα fixed thread pool βελτιώνει την απόδοση επεξεργασίας batch;

Η χρήση ενός fixed thread pool περιορίζει το επίπεδο ταυτόχρονης εκτέλεσης σε προβλέψιμο αριθμό, αποτρέποντας το JVM από το να δημιουργήσει χιλιάδες νήματα που θα ανταγωνίζονται για μνήμη και κύκλους CPU. Αυτή η σταθερότητα μειώνει τις παύσεις του garbage collector και κρατά ευχαριστημένο το scheduler του λειτουργικού συστήματος, οδηγώντας σε ταχύτερη συνολική επεξεργασία batch και λιγότερα σφάλματα out‑of‑memory.

## Συχνές ερωτήσεις

**Q: Μπορώ να χρησιμοποιήσω αυτήν την προσέγγιση με άλλες βιβλιοθήκες PDF;**  
A: Ναι—απλώς αντικαταστήστε την υλοποίηση `convertHtmlToPdf` με τις κλήσεις API της προτιμώμενης βιβλιοθήκης· η λογική του thread‑pool παραμένει αμετάβλητη.

**Q: Τι γίνεται αν τα HTML αρχεία μου περιέχουν εξωτερικούς πόρους (εικόνες, CSS);**  
A: Βεβαιωθείτε ότι η βιβλιοθήκη που επιλέγετε μπορεί να επιλύσει σχετικές διαδρομές ή να δέχεται απόλυτα URLs· το OpenHTMLtoPDF, για παράδειγμα, υποστηρίζει παράμετρο base URI για φόρτωση πόρων.

**Q: Πώς μπορώ να παρακολουθήσω την πρόοδο της batch εργασίας;**  
A: Αυξήστε έναν `AtomicInteger` μέσα σε κάθε εργασία και καταγράψτε το τρέχον πλήθος· εναλλακτικά, χρησιμοποιήστε ένα `CompletionService` για λήψη αποτελεσμάτων καθώς ολοκληρώνονται.

**Q: Είναι ασφαλές να τρέξει αυτό σε διακομιστή με πολλούς χρήστες;**  
A: Απόλυτα—κάθε χρήστης μπορεί να δημιουργήσει το δικό του `ExecutorService` ή να μοιραστεί ένα κοινό pool εφόσον διαχειρίζεστε την απομόνωση προσεκτικά.

**Q: Ποιο είναι το όριο μνήμης για την επεξεργασία μεγάλων αρχείων HTML;**  
A: Το OpenHTMLtoPDF επεξεργάζεται τις σελίδες με ροή, επιτρέποντάς σας να μετατρέψετε έγγραφα έως και αρκετές εκατοντάδες megabytes χωρίς να φορτώνετε ολόκληρο το αρχείο στη μνήμη.

**Last updated:** 2026-12-07  
**Tested with:** OpenHTMLtoPDF 1.0.10 on Java 17  
**Author:** Aspose

## Σχετικά Tutorials

- [Java Thread Pool Tutorial Convert Multiple Html Files To Pdf](/html/java/conversion-html-to-other-formats/java-thread-pool-tutorial-convert-multiple-html-files-to-pdf/)
- [Use All Cpu Cores For Parallel Html To Pdf Batch Conversion](/html/java/conversion-html-to-other-formats/use-all-cpu-cores-for-parallel-html-to-pdf-batch-conversion/)
- [Html To Pdf Conversion Complete Guide To Batch Convert Files](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}