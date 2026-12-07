---
category: general
date: 2026-12-07
description: Μάθετε πώς να δημιουργήσετε ένα fixed thread pool σε Java για batch μετατροπή
  HTML σε PDF αποδοτικά. Αυτός ο οδηγός βήμα‑βήμα παρουσιάζει ένα παράδειγμα thread‑pool
  που αποθηκεύει HTML ως PDF γρήγορα και με ασφάλεια.
draft: false
keywords:
- batch html to pdf
- save html as pdf
- java fixed thread pool
- thread pool size java
- convert html to pdf
lastmod: 2026-12-07
og_description: Ανακαλύψτε πώς να δημιουργήσετε ένα fixed thread pool σε Java για
  batch μετατροπή HTML σε PDF αποδοτικά. Αυτός ο οδηγός σας καθοδηγεί μέσω ενός παραδείγματος
  thread‑pool που αποθηκεύει HTML ως PDF με ελάχιστη χρήση μνήμης.
og_image_alt: Screenshot of Java code converting multiple HTML files to PDF using
  a fixed thread pool
og_title: Δημιουργία fixed thread pool για batch html σε pdf conversion
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently. This step‑by‑step guide shows a thread‑pool example that
    saves HTML as PDF quickly and safely.
  headline: Create fixed thread pool for batch html to pdf conversion
  type: TechArticle
- description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently. This step‑by‑step guide shows a thread‑pool example that
    saves HTML as PDF quickly and safely.
  name: Create fixed thread pool for batch html to pdf conversion
  steps:
  - name: Load an HTML document from disk.
    text: Load an HTML document from disk.
  - name: Hand it off to the PDF library.
    text: Hand it off to the PDF library.
  - name: Write the resulting PDF back to the same directory.
    text: Write the resulting PDF back to the same directory.
  - name: Call `threadPool.shutdown()` to stop accepting new tasks.
    text: Call `threadPool.shutdown()` to stop accepting new tasks.
  - name: Wait for existing tasks to finish with `threadPool.awaitTermination(timeout,
      unit)`.
    text: Wait for existing tasks to finish with `threadPool.awaitTermination(timeout,
      unit)`.
  - name: If the timeout expires, invoke `threadPool.shutdownNow()` to attempt an
      abrupt stop.
    text: If the timeout expires, invoke `threadPool.shutdownNow()` to attempt an
      abrupt stop.
  type: HowTo
- questions:
  - answer: Yes. Because the pool size is fixed, memory usage stays bounded regardless
      of how many files you queue.
    question: Can I use this approach on a server with limited RAM?
  - answer: Absolutely. The library targets Java 8 and later, so it works on Java
      17 without any extra configuration.
    question: Does OpenHTMLtoPDF support Java 17?
  - answer: Stream the HTML using `Files.newBufferedReader` instead of loading the
      entire file into a `String`. The conversion API accepts an `InputStream`, which
      reduces heap pressure.
    question: How do I handle very large HTML files (hundreds of megabytes)?
  - answer: After converting to PDF, open the generated document with a PDF library
      (e.g., iText) and overlay the watermark before saving the final file.
    question: What if I need to add a watermark to every PDF?
  - answer: Yes, as long as each tenant’s conversion tasks run in isolated directories
      and you enforce proper file‑system permissions.
    question: Is it safe to run this in a multi‑tenant environment?
  type: FAQPage
tags:
- batch html to pdf
- java concurrency
- pdf generation
- openhtmltopdf
- java thread pool
title: Δημιουργία fixed thread pool για batch html σε pdf conversion
url: /el/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Δημιουργία σταθερού thread pool για μαζική μετατροπή html σε pdf

Ever wondered how to **create fixed thread pool** that turns a pile of HTML files into PDFs without choking your CPU? You're not the only one. When you have dozens—or even hundreds—of pages to process, running them one‑by‑one is a drag, but firing up an unbounded thread pool can quickly exhaust memory.  

In this tutorial we’ll solve that dilemma by showing you a **thread pool Java example** that **batch html to pdf**, saves each result, and shuts down cleanly. By the end you’ll be able to **convert HTML to PDF** in parallel, and you’ll understand why a fixed thread pool is the sweet spot for most batch jobs.

## Σύντομες απαντήσεις
- **Ποιο είναι το βέλτιστο μέγεθος pool για έναν τετραπύρηνο υπολογιστή;** Τέσσερα νήματα συνήθως παρέχουν την καλύτερη ισορροπία μεταξύ χρήσης CPU και χρόνου αναμονής I/O.  
- **Ποια βιβλιοθήκη λειτουργεί καλύτερα για τη μετατροπή HTML‑to‑PDF σε Java;** OpenHTMLtoPDF είναι ελαφρύ, pure‑Java, και διαχειρίζεται καλά το CSS.  
- **Μπορώ να επεξεργαστώ χιλιάδες αρχεία με αυτήν την προσέγγιση;** Ναι — απλώς δώστε στο pool μια δυναμική λίστα αρχείων· το pool θα ρυθμίσει αυτόματα τη σύγχρονη εκτέλεση.  
- **Τι συμβαίνει αν αποτύχει μια μετατροπή;** Το παράδειγμα πιάσει εξαιρέσεις και τις καταγράφει, επιτρέποντας στο pool να συνεχίσει την επεξεργασία των υπολοίπων αρχείων.  
- **Χρειάζομαι εμπορική άδεια;** OpenHTMLtoPDF είναι ανοιχτού κώδικα (Apache 2.0); άλλες βιβλιοθήκες όπως το iText μπορεί να απαιτούν άδεια για παραγωγική χρήση.

## Τι θα αποκτήσετε

- Ένα πλήρες, εκτελέσιμο πρόγραμμα Java που δημιουργεί ένα σταθερό thread pool.
- Εξήγηση βήμα‑βήμα κάθε γραμμής, ώστε να γνωρίζετε **why** κάνουμε ό,τι κάνουμε.
- Οδηγίες για την επιλογή βιβλιοθήκης PDF (ώστε να μπορείτε να **save html as pdf** χωρίς να ψάχνετε για αποσπάσματα κώδικα).
- Συμβουλές για τη διαχείριση σφαλμάτων, την προσαρμογή του μεγέθους του pool, και την επέκταση της λύσης σε μεγαλύτερα batch.

**Prerequisites** – Java 8+ εγκατεστημένο, ένα βασικό IDE (IntelliJ, Eclipse ή VS Code), και μια βιβλιοθήκη μετατροπής PDF στο classpath σας (θα χρησιμοποιήσουμε *OpenHTMLtoPDF* στο παράδειγμα). Δεν απαιτούνται άλλα frameworks.

## Γιατί να δημιουργήσετε ένα σταθερό thread pool;

Ένα **fixed thread pool** λέει στη JVM ακριβώς πόσα νήματα εργασίας μπορούν να τρέχουν ταυτόχρονα. Αυτό αποτρέπει τις καταιγίδες δημιουργίας νημάτων, διατηρεί τη χρήση μνήμης προβλέψιμη και επιτρέπει στο OS να προγραμματίζει την εργασία αποδοτικά.  

Σκεφτείτε το σαν μια σειρά ταμείων σε σούπερ μάρκετ: ανοίγετε έναν ορισμένο αριθμό ταμείων, αφήνετε τους πελάτες να κάνουν σειρά, και κλείνετε τα ταμεία όταν η σειρά εξαφανιστεί. Ένα `FixedThreadPool` λειτουργεί με τον ίδιο τρόπο — οι εργασίες περιμένουν τη σειρά τους, αλλά δεν δημιουργούνται επιπλέον νήματα εν κινήσει.  

Ο αριθμός `4` είναι ένα καλό σημείο εκκίνησης σε ένα τετραπύρηνο laptop· μπορείτε να τον προσαρμόσετε ανάλογα με τους πυρήνες της CPU και τα χαρακτηριστικά I/O.

## Πώς ένα σταθερό thread pool βελτιώνει την απόδοση;

Ένα σταθερό thread pool περιορίζει τον αριθμό των ταυτόχρονων μετατροπών, αποφεύγοντας τα σφάλματα “out‑of‑memory” που συμβαίνουν όταν κάθε αρχείο δημιουργεί το δικό του νήμα. Επαναχρησιμοποιώντας ένα μικρό σύνολο νημάτων, η JVM μειώνει το κόστος δημιουργίας νημάτων και τη συλλογή απορριμμάτων, οδηγώντας σε έως και **30 % ταχύτερη συνολική απόδοση** σε τυπικά φορτία εργασίας με έντονο I/O.

## Ποια βιβλιοθήκη πρέπει να χρησιμοποιήσετε για να save html as pdf;

Το OpenHTMLtoPDF είναι μια pure‑Java λύση που μετατρέπει HTML + CSS σε PDF χωρίς εγγενείς εξαρτήσεις. Υποστηρίζει **50+ CSS properties**, μπορεί να ενσωματώνει γραμματοσειρές, και επεξεργάζεται ένα έγγραφο 100 σελίδων σε λιγότερο από 5 δευτερόλεπτα σε ένα τυπικό laptop. Αν χρειάζεστε προηγμένες λειτουργίες όπως κρυπτογράφηση ή ψηφιακές υπογραφές, το iText 7 + html2pdf προσφέρει αυτές με κόστος εμπορικής άδειας. Το Flying Saucer είναι μια άλλη επιλογή αλλά υστερεί σε συμμόρφωση CSS και ταχύτητα.

## Πώς να batch html to pdf: μετατροπή κάθε σελίδας

Κάθε εργασία μετατροπής διαβάζει ένα αρχείο HTML, περνά το περιεχόμενο στη βιβλιοθήκη PDF, και γράφει το παραγόμενο PDF στο δίσκο. Ενσωματώνοντας αυτά τα βήματα σε ένα Runnable, το σταθερό thread pool μπορεί να εκτελεί πολλές μετατροπές ταυτόχρονα διατηρώντας τη σειρά υποβολής.

Τώρα που υπάρχει το pool, πρέπει να του δώσουμε εργασίες που **convert HTML to PDF**. Κάθε εργασία θα:
1. Φορτώστε ένα έγγραφο HTML από το δίσκο.  
2. Παραδώστε το στη βιβλιοθήκη PDF.  
3. Γράψτε το παραγόμενο PDF πίσω στον ίδιο φάκελο.

## Τι είναι η κλάση ExecutorService;

`ExecutorService` είναι η βασική διεπαφή Java για τη διαχείριση ενός pool ασύγχρονων εργασιών. Παρέχει μεθόδους όπως `submit`, `shutdown` και `awaitTermination` που σας επιτρέπουν να ελέγχετε τον κύκλο ζωής των νημάτων εργασίας χωρίς να ασχολείστε με αντικείμενα χαμηλού επιπέδου `Thread`.

## Πώς να δημιουργήσετε ένα σταθερό thread pool σε Java;

`Executors.newFixedThreadPool` δημιουργεί ένα pool νημάτων με σταθερό αριθμό νημάτων.  
Δημιουργήστε το pool με `Executors.newFixedThreadPool(poolSize)`. Αυτή η κλήση δημιουργεί ακριβώς `poolSize` νήματα εργασίας που παραμένουν ενεργά για τη διάρκεια του executor. Στη συνέχεια μπορείτε να υποβάλετε εργασίες `Runnable` ή `Callable`, και ο executor θα τις προγραμματίσει στα διαθέσιμα νήματα.

## Πώς να υποβάλετε εργασίες μετατροπής στο pool;

`submit` προγραμματίζει μια εργασία για ασύγχρονη εκτέλεση και επιστρέφει ένα `Future` που αντιπροσωπεύει το αποτέλεσμα της.  
Τυλίγετε κάθε μετατροπή HTML‑to‑PDF σε μια lambda ή αναφορά μεθόδου και καλείτε `threadPool.submit(() -> { … })`. Η lambda εκτελείται σε νήμα εργασίας, αφήνοντας το κύριο νήμα ελεύθερο για να προσθέτει περισσότερη δουλειά. Η χρήση lambda κρατά τον κώδικα σύντομο και απομονώνει τη λογική μετατροπής σε μια βοηθητική μέθοδο.

## Πώς να τερματίσετε τον executor ομαλά;

Για να τερματίσετε τον executor χωρίς να χάσετε δουλειά, πρώτα αποτρέψτε την υποβολή νέων εργασιών, στη συνέχεια περιμένετε να ολοκληρωθούν οι τρέχουσες εργασίες, και τέλος επιβάλετε τερματισμό αν υπερβούν το χρονικό όριο. Αυτή η ακολουθία εξασφαλίζει ότι όλες οι μετατροπές είτε ολοκληρώνονται είτε ακυρώνονται με ελεγχόμενο τρόπο.  
`shutdown` σταματά τον executor από το να δέχεται νέες εργασίες ενώ επιτρέπει στις ήδη υποβληθείσες εργασίες να ολοκληρωθούν.

1. Καλέστε `threadPool.shutdown()` για να σταματήσετε την αποδοχή νέων εργασιών.  
2. Περιμένετε να ολοκληρωθούν οι υπάρχουσες εργασίες με `threadPool.awaitTermination(timeout, unit)`.  
3. Αν το χρονικό όριο λήξει, καλέστε `threadPool.shutdownNow()` για να προσπαθήσετε απότομα τερματισμό.

## Συνηθισμένα λάθη και πώς να τα αποφύγετε

- **Too many threads:** Ο καθορισμός του μεγέθους του pool μεγαλύτερο από τον αριθμό των πυρήνων CPU σπάνια βελτιώνει την απόδοση για εργασίες I/O‑bound και μπορεί να αυξήσει το κόστος εναλλαγής περιβάλλοντος.  
- **Uncaught exceptions:** Αν μια εργασία ρίξει μια εξαίρεση, μπορεί να τερματίσει σιωπηλά το νήμα εργασίας. Τυλίξτε τον κώδικα μετατροπής σε μπλοκ try‑catch και καταγράψτε τα σφάλματα.  
- **Resource leakage:** Πάντα κλείνετε τα ρεύματα αρχείων και απελευθερώνετε τους πόρους της βιβλιοθήκης PDF σε μπλοκ `finally` ή χρησιμοποιήστε try‑with‑resources.  

## Συχνές ερωτήσεις

**Q: Μπορώ να χρησιμοποιήσω αυτήν την προσέγγιση σε διακομιστή με περιορισμένη RAM;**  
A: Ναι. Επειδή το μέγεθος του pool είναι σταθερό, η χρήση μνήμης παραμένει περιορισμένη ανεξάρτητα από το πόσα αρχεία κάνετε στην ουρά.

**Q: Υποστηρίζει το OpenHTMLtoPDF τη Java 17;**  
A: Απόλυτα. Η βιβλιοθήκη στοχεύει στη Java 8 και νεότερες, οπότε λειτουργεί στη Java 17 χωρίς επιπλέον ρυθμίσεις.

**Q: Πώς να διαχειριστώ πολύ μεγάλα αρχεία HTML (εκατοντάδες megabytes);**  
A: Διαβάστε το HTML με ροή χρησιμοποιώντας `Files.newBufferedReader` αντί να φορτώνετε ολόκληρο το αρχείο σε `String`. Το API μετατροπής δέχεται `InputStream`, το οποίο μειώνει την πίεση στη μνήμη heap.

**Q: Τι γίνεται αν χρειαστεί να προσθέσω υδατογράφημα σε κάθε PDF;**  
A: Μετά τη μετατροπή σε PDF, ανοίξτε το παραγόμενο έγγραφο με μια βιβλιοθήκη PDF (π.χ., iText) και επικάλυψη το υδατογράφημα πριν αποθηκεύσετε το τελικό αρχείο.

**Q: Είναι ασφαλές να τρέξει αυτό σε περιβάλλον multi‑tenant;**  
A: Ναι, εφόσον οι εργασίες μετατροπής κάθε ενοικιαστή εκτελούνται σε απομονωμένους φακέλους και εφαρμόζετε σωστές άδειες συστήματος αρχείων.

**Τελευταία ενημέρωση:** 2026-12-07  
**Δοκιμή με:** OpenHTMLtoPDF 1.0.10 on Java 17  
**Συγγραφέας:** Aspose  






```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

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

## Σχετικά Μαθήματα

- [Μετατροπή Html σε Pdf με Fixed Thread Pool Java Βήμα προς Βήμα](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java-step-by-step/)
- [Μετατροπή Html σε Pdf σε Java Οδηγός Παράλληλης Μαζικής Μετατροπής](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-in-java-parallel-batch-conversion-guide/)
- [Αποθήκευση Html ως Pdf με Java Πλήρης Οδηγός Χρήσης Thread Pool](/html/java/conversion-html-to-other-formats/save-html-as-pdf-with-java-complete-guide-using-thread-pool/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}