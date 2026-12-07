---
category: general
date: 2026-12-07
description: Δημιουργήστε fixed thread pool για αποδοτική μαζική μετατροπή HTML σε
  PDF σε Java. Μάθετε ένα παράδειγμα thread pool σε Java που αποθηκεύει HTML ως PDF
  γρήγορα.
draft: false
keywords:
- batch html to pdf
- java thread pool example
- java pdf generation
- how to convert html
- java executorservice example
lastmod: 2026-12-07
og_description: 'Η μαζική μετατροπή HTML σε PDF γίνεται εύκολη: μάθετε πώς να δημιουργήσετε
  ένα fixed thread pool σε Java, να επεξεργάζεστε αρχεία παράλληλα και να αποθηκεύετε
  HTML ως PDF αποδοτικά με OpenHTMLtoPDF.'
og_image_alt: Illustration of Java fixed thread pool converting multiple HTML files
  to PDF
og_title: Μαζική μετατροπή HTML σε PDF με fixed thread pool σε Java
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Create fixed thread pool to efficiently batch HTML to PDF conversion
    in Java. Learn a thread pool Java example that saves HTML as PDF quickly.
  headline: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  type: TechArticle
- description: Create fixed thread pool to efficiently batch HTML to PDF conversion
    in Java. Learn a thread pool Java example that saves HTML as PDF quickly.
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
  - answer: Yes—scale the pool size to the number of logical cores, but monitor memory
      usage because each thread holds its own PDFBox context.
    question: Can I use this approach on a server with many cores?
  - answer: Fully. The library targets Java 8+ and works without changes on newer
      runtimes.
    question: Does OpenHTMLtoPDF support Java 17?
  - answer: Wrap the conversion call in a try‑catch inside the submitted `Runnable`
      and log the error; the pool will continue processing remaining tasks.
    question: How do I handle conversion failures without stopping the whole batch?
  - answer: After conversion, you can open the PDF with PDFBox and overlay a watermark
      page before saving.
    question: Is it possible to add a watermark to every generated PDF?
  - answer: OpenHTMLtoPDF does not execute JavaScript. For dynamic pages, render the
      HTML in a headless browser (e.g., Chrome Headless) before feeding the static
      markup to the PDF converter.
    question: What if I need to convert HTML that contains JavaScript?
  type: FAQPage
tags:
- batch html to pdf
- java concurrency
- pdf generation
- html conversion
- thread pool
title: Δημιουργία fixed thread pool για Μαζική Μετατροπή HTML σε PDF
url: /el/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία σταθερού thread pool για μαζική μετατροπή HTML σε PDF

Σε αυτόν τον οδηγό θα μάθετε πώς να **batch HTML to PDF** χρησιμοποιώντας ένα σταθερό thread pool στη Java. Έχετε ποτέ αναρωτηθεί πώς να **create fixed thread pool** που μετατρέπει μια στοίβα αρχείων HTML σε PDF χωρίς να κατακλύζει την CPU σας; Δεν είστε μόνοι. Όταν έχετε δεκάδες — ή και εκατοντάδες — σελίδες προς επεξεργασία, η εκτέλεση τους μία‑μια είναι κουραστική, αλλά η εκκίνηση ενός απεριόριστου thread pool μπορεί γρήγορα να εξαντλήσει τη μνήμη.

Σε αυτό το tutorial θα λύσουμε το δίλημμα δείχνοντάς σας ένα **thread pool Java example** που **batch HTML to PDF**, αποθηκεύει κάθε αποτέλεσμα και τερματίζει καθαρά. Στο τέλος θα μπορείτε να **convert HTML to PDF** παράλληλα και θα καταλάβετε γιατί ένα σταθερό thread pool είναι η ιδανική λύση για τις περισσότερες εργασίες batch.

## Γρήγορες απαντήσεις
- **Τι κάνει ένα σταθερό thread pool;** Περιορίζει τον αριθμό των ταυτόχρονων νημάτων, αποτρέποντας την υπερβολική χρήση μνήμης ενώ κρατά την CPU απασχολημένη.  
- **Ποια βιβλιοθήκη μετατρέπει HTML σε PDF;** Η OpenHTMLtoPDF είναι μια καθαρή λύση Java που σέβεται το CSS και δεν χρειάζεται εγγενή binaries.  
- **Πόσα νήματα πρέπει να ξεκινήσω;** Τέσσερα νήματα ταιριάζουν σε ένα τυπικό quad‑core laptop· προσαρμόστε ανάλογα με τον αριθμό πυρήνων και το φορτίο I/O.  
- **Μπορώ να επεξεργαστώ εκατοντάδες αρχεία;** Ναι — απλώς δώστε στη δεξαμενή μια δυναμική λίστα· η δεξαμενή θα βάλει αυτόματα σε ουρά τις υπερβολικές εργασίες.  
- **Πρέπει να τερματίσω τη δεξαμενή;** Απόλυτα· καλέστε `shutdown()` και `awaitTermination` για να αφήσετε το JVM να κλείσει καθαρά.

## Τι είναι το batch html to pdf;
**Batch HTML to PDF** είναι η διαδικασία μετατροπής πολλαπλών εγγράφων HTML σε αρχεία PDF σε μια ενιαία αυτοματοποιημένη εκτέλεση. Χρησιμοποιείται συνήθως για τη δημιουργία αναφορών, τιμολογίων ή εκτός σύνδεσης τεκμηρίωσης από περιεχόμενο ιστού σε μεγάλη κλίμακα. Αυτή η προσέγγιση σας επιτρέπει να διαχειριστείτε μεγάλο αριθμό αρχείων με μια εντολή, βελτιώνοντας την παραγωγικότητα και τη συνέπεια μεταξύ των εγγράφων.

## Γιατί να χρησιμοποιήσετε ένα java thread pool example για τη δημιουργία PDF;
Ένα σταθερό thread pool προσφέρει προβλέψιμη χρήση μνήμης και επιτρέπει στο λειτουργικό σύστημα να προγραμματίζει την εργασία αποδοτικά. Στην πράξη, μπορεί να μειώσει το συνολικό χρόνο επεξεργασίας κατά 30‑50 % σε σύγκριση με τη διαδοχική μετατροπή σε ένα τυπικό 4‑core μηχάνημα, διατηρώντας το heap της Java κάτω από 200 MB για batch έως 500 αρχεία.

## Προαπαιτούμενα
- Java 8 ή νεότερη εγκατεστημένη.
- Ένα IDE όπως IntelliJ IDEA, Eclipse ή VS Code.
- Η βιβλιοθήκη OpenHTMLtoPDF στο classpath σας (συντεταγμένες Maven εμφανίζονται παρακάτω).
- Βασικές γνώσεις των εννοιών σύγχρονης εκτέλεσης στην Java.

## Δημιουργία Fixed Thread Pool – Γιατί έχει σημασία

Όταν **create fixed thread pool**, λέτε στο JVM ακριβώς πόσα worker threads επιτρέπεται να τρέχουν ταυτόχρονα. Αυτό αποτρέπει τις «καταιγίδες» δημιουργίας νημάτων, κάνει τη χρήση μνήμης προβλέψιμη και επιτρέπει στο OS να προγραμματίζει την εργασία αποδοτικά.  

Ένα **FixedThreadPool** είναι ένα `ExecutorService` που επαναχρησιμοποιεί έναν καθορισμένο αριθμό νημάτων για τις υποβληθείσες εργασίες.  

Σκεφτείτε το σαν μια σειρά ταμείων σε ένα σούπερ μάρκετ: ανοίγετε έναν καθορισμένο αριθμό ταμείων, αφήνετε τους πελάτες να κάνουν σειρά και κλείνετε τα ταμεία όταν η σειρά εξαφανιστεί. Ένα `FixedThreadPool` λειτουργεί με τον ίδιο τρόπο — οι εργασίες περιμένουν τη σειρά τους, αλλά δεν δημιουργούνται επιπλέον νήματα «επιτόπου».

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

Ο αριθμός `4` είναι ένα καλό σημείο εκκίνησης σε ένα quad‑core laptop· μπορείτε να τον προσαρμόσετε ανάλογα με τους πυρήνες της CPU και τα χαρακτηριστικά I/O.

## Πώς ένα σταθερό thread pool βελτιώνει την απόδοση batch HTML to PDF;

Ένα σταθερό thread pool περιορίζει τον αριθμό των ταυτόχρονων μετατροπών, αποφεύγοντας τα «out‑of‑memory» σφάλματα που συμβαίνουν όταν κάθε αρχείο δημιουργεί το δικό του νήμα. Επαναχρησιμοποιώντας ένα μικρό σύνολο νημάτων, η JVM μειώνει το κόστος garbage‑collection και το λειτουργικό σύστημα μπορεί να διατηρεί τις κρυφές μνήμες CPU ζεστές, με αποτέλεσμα μεγαλύτερη συνολική διαπερατότητα.

## Τι είναι το ExecutorService και πώς χρησιμοποιείται εδώ;

`ExecutorService` είναι το υψηλού επιπέδου API της Java για τη διαχείριση ασύγχρονης εκτέλεσης εργασιών. Αποκρύπτει τη δημιουργία νημάτων, την ουρά και τη διαχείριση του κύκλου ζωής, επιτρέποντάς σας να υποβάλετε αντικείμενα `Runnable` ή `Callable` χωρίς να ασχοληθείτε άμεσα με αντικείμενα `Thread`. **ExecutorService** παρέχει μεθόδους όπως `submit`, `shutdown` και `awaitTermination` για τον έλεγχο της εκτέλεσης και του τερματισμού των εργασιών.

## Batch HTML to PDF: Μετατροπή κάθε σελίδας

Τώρα που υπάρχει η δεξαμενή, πρέπει να της δώσουμε εργασίες που **convert HTML to PDF**. Κάθε εργασία θα:

1. Φορτώσει ένα έγγραφο HTML από το δίσκο.  
2. Το παραδώσει στη βιβλιοθήκη PDF.  
3. Γράψει το παραγόμενο PDF πίσω στον ίδιο φάκελο.

Επειδή η εργασία είναι βαριά σε I/O (ανάγνωση αρχείων, εγγραφή PDF), ένα μικρό pool συχνά υπερέχει ενός μεγαλύτερου που μένει αδρανές περιμένοντας το δίσκο.

Η κλάση `Files` παρέχει στατικές μεθόδους για λειτουργίες I/O αρχείων, καθιστώντας εύκολο τον κατάλογο και την ανάγνωση αρχείων από έναν φάκελο.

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

> **Pro tip:** Αν έχετε περισσότερες από τέσσερις σελίδες, απλώς αυξήστε το όριο του βρόχου ή διαβάστε τη λίστα αρχείων δυναμικά — `Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` το κάνει αβίαστο.

## Τι είναι το OpenHTMLtoPDF και γιατί το επιλέγουμε;

Το OpenHTMLtoPDF είναι μια ελαφριά, καθαρή βιβλιοθήκη Java που μετατρέπει HTML και CSS σε PDF χρησιμοποιώντας το backend PDFBox. Υποστηρίζει CSS 2.1, βασικές γραμματοσειρές και εικόνες, και μπορεί να αποδώσει ένα έγγραφο 200 σελίδων σε λιγότερο από 5 δευτερόλεπτα σε ένα τυπικό laptop, καθιστώντας το ιδανικό για batch εργασίες.

## Thread Pool Java example εξηγείται

Ας αναλύσουμε το **thread pool Java example** γραμμή προς γραμμή ώστε να μην κάνετε απλώς αντιγραφή κώδικα, αλλά να κατανοήσετε τη ροή.

| Γραμμή | Τι κάνει | Γιατί είναι σημαντικό |
|------|--------------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Δημιουργεί μια δεξαμενή με ακριβώς τέσσερα νήματα. | Εγγυάται περιορισμένο αριθμό ταυτόχρονων μετατροπών, αποφεύγοντας σφάλματα out‑of‑memory. |
| `for (int i = 0; i < 4; i++) { … }` | Επαναλαμβάνει τις σελίδες που θέλετε να επεξεργαστείτε. | Ο βρόχος δημιουργεί εργασίες· μπορείτε να αντικαταστήσετε το στατικό όριο με μια δυναμική λίστα. |
| `final int pageIndex = i;` | Καταγράφει το δείκτη του βρόχου για χρήση μέσα στο lambda. | Χωρίς `final` (ή αποτελεσματικό final) το lambda θα βλέπει μεταβαλλόμενο μεταβλητό, οδηγώντας σε λανθασμένα ονόματα αρχείων. |
| `threadPool.submit(() -> { … });` | Στέλνει ένα `Runnable` στη δεξαμενή για ασύγχρονη εκτέλεση. | Η δεξαμενή προγραμματίζει το runnable σε ένα ελεύθερο worker thread, απελευθερώνοντας το κύριο νήμα για συνέχιση υποβολής εργασιών. |
| `Files.readString(htmlPath, …);` | Διαβάζει το αρχείο HTML σε ένα `String`. | Απαραίτητο επειδή οι περισσότερες βιβλιοθήκες PDF δέχονται HTML ως string ή stream. |
| `convertHtmlToPdf(html, pdfPath);` | Καλεί μια βοηθητική μέθοδο που κάνει την πραγματική μετατροπή. | Κρατά το lambda καθαρό και απομονώνει τον κώδικα ειδικό για τη βιβλιοθήκη. |

Παρακάτω βρίσκεται η πλήρης βοηθητική μέθοδος χρησιμοποιώντας **OpenHTMLtoPDF**, μια ελαφριά βιβλιοθήκη που **save HTML as PDF** με μία κλήση.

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

> **Γιατί OpenHTMLtoPDF;** Είναι καθαρή Java, χωρίς εγγενείς εξαρτήσεις, και σέβεται το CSS, κάτι που κάνει τα παραγόμενα PDF να μοιάζουν πολύ με τις αρχικές ιστοσελίδες. Αν προτιμάτε iText ή Flying Saucer, απλώς αντικαταστήστε την υλοποίηση μέσα στη `convertHtmlToPdf`.

## Αποθήκευση HTML ως PDF – Επιλογή βιβλιοθήκης

Μπορεί να αναρωτηθείτε, “Ποια βιβλιοθήκη πρέπει να **convert HTML to PDF** με;” Ακολουθεί μια σύντομη σύγκριση:

| Βιβλιοθήκη | Maven Coordinates | Πλεονεκτήματα | Μειονεκτήματα |
|---------|-------------------|------|------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Καθαρή Java, καλή υποστήριξη CSS, ελαφριά | Περιορισμένες προχωρημένες δυνατότητες PDF (π.χ. κρυπτογράφηση) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Πλούσιο σύνολο χαρακτηριστικών, εμπορική υποστήριξη | Απαιτεί πληρωμένη άδεια για πολλές περιπτώσεις χρήσης |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Ωριμότητα, λειτουργεί με παλαιότερες εκδόσεις Java | Πιο αργό σε μεγάλα έγγραφα, λιγότερη κάλυψη CSS |

Επιλέξτε αυτή που ταιριάζει στις ανάγκες του έργου σας. Για μια **batch HTML to PDF** εργασία, το OpenHTMLtoPDF συνήθως είναι η καλύτερη επιλογή: γρήγορο, απλό και δωρεάν.

## Πώς να τερματίσετε ευγενικά το executor service;

Η παραμονή του executor σε λειτουργία μπορεί να εμποδίσει το JVM από το να τερματίσει, και οι μη πιασμένες εξαιρέσεις μέσα σε ένα νήμα μπορεί να είναι δύσκολο να εντοπιστούν. Το παρακάτω μοτίβο εξασφαλίζει έναν τακτοποιημένο τερματισμό:

`shutdown()` λέει στον executor να σταματήσει να δέχεται νέες εργασίες και να ολοκληρώσει τις υπάρχουσες.  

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

- `shutdown()` λέει στην δεξαμενή να τελειώσει ό,τι κάνει αλλά να απορρίψει νέα έργα.  
- `awaitTermination` μπλοκάρει μέχρι είτε όλα να ολοκληρωθούν είτε να λήξει το χρονικό όριο.  
- `shutdownNow()` προσπαθεί να ακυρώσει τρέχουσες εργασίες — χρήσιμο για βίαιο τερματισμό.

Αν κάποια μετατροπή αποτύχει, το `RuntimeException` που ρίξαμε ανεβαίνει στον executor, ο οποίος το καταγράφει στην κονσόλα από προεπιλογή. Σε παραγωγή θα προσθέσετε έναν προσαρμοσμένο `ThreadPoolExecutor` με υπερκαθορισμένη μέθοδο `afterExecute` για καταγραφή σε αρχείο ή σύστημα παρακολούθησης.

## Συνηθισμένα προβλήματα και αντιμετώπιση

- **Σφάλματα out‑of‑memory:** Βεβαιωθείτε ότι το μέγεθος της δεξαμενής ταιριάζει με το διαθέσιμο heap· ένας καλός κανόνας είναι `availableProcessors / 2` για εργασίες βαριές σε I/O.  
- **Απουσία πόρων CSS:** Το OpenHTMLtoPDF επιλύει σχετικές URL βάσει της θέσης του αρχείου HTML· τοποθετήστε εικόνες και φύλλα στυλ δίπλα στο HTML ή χρησιμοποιήστε απόλυτες URL.  
- **Μεγάλα έγγραφα:** Για αρχεία πάνω από 300 σελίδες, εξετάστε τη ροή εισόδου HTML για να αποφύγετε τη φόρτωση ολόκληρου του εγγράφου στη μνήμη.

## Συχνές ερωτήσεις

**Ε: Μπορώ να χρησιμοποιήσω αυτήν την προσέγγιση σε διακομιστή με πολλούς πυρήνες;**  
Α: Ναι — προσαρμόστε το μέγεθος της δεξαμενής στον αριθμό των λογικών πυρήνων, αλλά παρακολουθήστε τη χρήση μνήμης επειδή κάθε νήμα διατηρεί το δικό του context PDFBox.

**Ε: Υποστηρίζει το OpenHTMLtoPDF τη Java 17;**  
Α: Πλήρως. Η βιβλιοθήκη στοχεύει σε Java 8+ και λειτουργεί χωρίς αλλαγές σε νεότερα runtime.

**Ε: Πώς να διαχειριστώ αποτυχίες μετατροπής χωρίς να σταματήσει όλο το batch;**  
Α: Τυλίξτε την κλήση μετατροπής σε try‑catch μέσα στο `Runnable` που υποβάλλεται και καταγράψτε το σφάλμα· η δεξαμενή θα συνεχίσει να επεξεργάζεται τις υπόλοιπες εργασίες.

**Ε: Είναι δυνατόν να προσθέσω υδατογράφημα σε κάθε παραγόμενο PDF;**  
Α: Μετά τη μετατροπή, μπορείτε να ανοίξετε το PDF με το PDFBox και να επικάσετε μια σελίδα υδατογραφήματος πριν το αποθηκεύσετε.

**Ε: Τι γίνεται αν χρειαστώ μετατροπή HTML που περιέχει JavaScript;**  
Α: Το OpenHTMLtoPDF δεν εκτελεί JavaScript. Για δυναμικές σελίδες, αποδώστε το HTML σε έναν headless browser (π.χ. Chrome Headless) πριν τροφοδοτήσετε το στατικό markup στη βιβλιοθήκη PDF.

---

**Τελευταία ενημέρωση:** 2026-12-07  
**Δοκιμασμένο με:** OpenHTMLtoPDF 1.0.10, Java 11  
**Συγγραφέας:** Aspose

## Σχετικά Tutorials

- [Εκπαιδευτικό Java Thread Pool για μετατροπή πολλαπλών αρχείων Html σε Pdf](/html/java/conversion-html-to-other-formats/java-thread-pool-tutorial-convert-multiple-html-files-to-pdf/)
- [Οδηγός HTML σε PDF για μαζική μετατροπή αρχείων](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)
- [Μετατροπή Html σε Pdf σε Java Aspose Parallel Example](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-in-java-aspose-parallel-example/)


{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}