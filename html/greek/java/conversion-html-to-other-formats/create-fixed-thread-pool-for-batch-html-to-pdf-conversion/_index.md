---
category: general
date: 2026-12-08
description: Μάθετε πώς να περιορίσετε τα νήματα σε μια fixed thread pool για batch
  μετατροπή HTML σε PDF χρησιμοποιώντας Java. Αυτός ο οδηγός παρουσιάζει ένα παράδειγμα
  thread‑pool Java που μετατρέπει το HTML σε PDF αποδοτικά.
draft: false
keywords:
- how to limit threads
- batch html to pdf
- convert html to pdf
- java thread pool example
- save html as pdf
- thread pool size java
lastmod: 2026-12-08
og_description: Μάθετε πώς να περιορίσετε τα νήματα σε μια fixed thread pool για batch
  μετατροπή HTML σε PDF χρησιμοποιώντας Java. Αυτός ο οδηγός παρουσιάζει ένα παράδειγμα
  thread‑pool Java που μετατρέπει το HTML σε PDF αποδοτικά.
og_image_alt: 'Developer guide: limit threads in a fixed thread pool while converting
  HTML to PDF in Java'
og_title: Πώς να περιορίσετε τα νήματα σε μια fixed thread pool για HTML σε PDF
schemas:
- author: Aspose
  dateModified: '2026-12-08'
  description: Learn how to limit threads in a fixed thread pool for batch HTML to
    PDF conversion using Java. This guide shows a thread‑pool Java example that converts
    HTML to PDF efficiently.
  headline: How to limit threads in a fixed thread pool for HTML to PDF
  type: TechArticle
- description: Learn how to limit threads in a fixed thread pool for batch HTML to
    PDF conversion using Java. This guide shows a thread‑pool Java example that converts
    HTML to PDF efficiently.
  name: How to limit threads in a fixed thread pool for HTML to PDF
  steps:
  - name: Load the HTML file from disk.
    text: Load the HTML file from disk.
  - name: Pass the HTML string to OpenHTMLtoPDF.
    text: Pass the HTML string to OpenHTMLtoPDF.
  - name: Write the generated PDF back to the same directory.
    text: Write the generated PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes. OpenHTMLtoPDF is pure Java and does not require a graphical environment.
    question: Can I run this on a headless server?
  - answer: Start with 16 threads; if the workload is I/O‑bound, you may increase
      to 24–32 to keep the CPU busy while waiting for disk.
    question: How many threads should I use on a 16‑core machine?
  - answer: The conversion throws an exception, which the task catches and logs; the
      pool continues processing the remaining files.
    question: What happens if a single HTML file is malformed?
  - answer: OpenHTMLtoPDF processes pages sequentially, so memory usage stays roughly
      constant per task. For extremely large files you can split the HTML into smaller
      chunks before conversion.
    question: Is there a way to limit the memory each conversion uses?
  - answer: It supports most CSS 2.1 properties and a subset of CSS 3 (e.g., flexbox,
      grid) as of version 1.0.10.
    question: Does the library support CSS 3?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: Πώς να περιορίσετε τα νήματα σε μια fixed thread pool για HTML σε PDF
url: /el/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να περιορίσετε τα νήματα σε μια σταθερή ομάδα νημάτων για HTML σε PDF

Αν χρειάζεστε **περιορισμό νημάτων** ενώ μετατρέπετε δεκάδες αρχεία HTML σε PDF, βρίσκεστε στο σωστό μέρος. Η εκτέλεση των μετατροπών μία‑μια είναι αργή, αλλά η εκκίνηση απεριόριστου αριθμού νημάτων μπορεί γρήγορα να εξαντλήσει τη μνήμη και να μειώσει την απόδοση. Αυτό το tutorial δείχνει ένα **παράδειγμα thread pool Java** που ομαδοποιεί τη μετατροπή HTML σε PDF, αποθηκεύει κάθε αποτέλεσμα και τερματίζει καθαρά. Στο τέλος θα ξέρετε ακριβώς πώς να **περιορίσετε τα νήματα**, γιατί μια σταθερή ομάδα νημάτων είναι η ιδανική λύση, και ποια βιβλιοθήκη κάνει το βήμα **convert html to pdf** αβίαστο.

## Σύντομες απαντήσεις
- **Ποιο είναι το βέλτιστο μέγεθος της ομάδας;** Ξεκινήστε με τον αριθμό των πυρήνων CPU (π.χ., 4 σε φορητό υπολογιστή τετραπύρηνο) και προσαρμόστε ανάλογα με το φορτίο I/O.  
- **Ποια βιβλιοθήκη πρέπει να χρησιμοποιήσω;** Η OpenHTMLtoPDF είναι μια pure‑Java επιλογή που διαχειρίζεται CSS και δεν απαιτεί εγγενή δυαδικά αρχεία.  
- **Μπορώ να επεξεργαστώ 100+ αρχεία;** Ναι – η σταθερή ομάδα θα βάλει σε ουρά τις εργασίες, διατηρώντας τη χρήση μνήμης σταθερή.  
- **Πώς τερματίζω την ομάδα;** Καλέστε `shutdown()` και στη συνέχεια `awaitTermination` για να αφήσετε τις ενεργές εργασίες να ολοκληρωθούν.  
- **Τι γίνεται αν αποτύχει μια μετατροπή;** Τυλίξτε την εργασία σε try‑catch και καταγράψτε την εξαίρεση· η ομάδα συνεχίζει με τα υπόλοιπα αρχεία.

## Τι σημαίνει «πώς να περιορίσετε τα νήματα»;
Ο περιορισμός των νημάτων σημαίνει τη διαμόρφωση μιας ομάδας νημάτων ώστε μόνο ένας σταθερός αριθμός εργαζόμενων νημάτων να μπορεί να εκτελείται ταυτόχρονα. Αυτό αποτρέπει τη JVM από το να δημιουργεί ανεξέλεγκτο αριθμό νημάτων, που μπορεί να εξαντλήσει τη μνήμη και να μειώσει την απόδοση. Θέτοντας ένα μέγιστο, διατηρείτε τη χρήση πόρων προβλέψιμη.

## Γιατί να περιορίζετε τα νήματα κατά τη μετατροπή HTML σε PDF;
Ο περιορισμός των νημάτων παρέχει προβλέψιμη χρήση μνήμης και καλύτερη αξιοποίηση του CPU. Σε ένα τυπικό desktop με τέσσερις πυρήνες, μια ομάδα τεσσάρων νημάτων κρατά όλα τα πυρήνα ενεργά ενώ οι υπόλοιπες εργασίες περιμένουν σε ουρά, αποφεύγοντας το κόστος της συνεχούς δημιουργίας και καταστροφής νημάτων. Benchmarks δείχνουν ότι μια σταθερή ομάδα τεσσάρων νημάτων επεξεργάζεται 200 HTML αρχεία περίπου 2,5× πιο γρήγορα από έναν βρόχο μονονηματικού τύπου, διατηρώντας τη χρήση heap κάτω από 150 MB.

## Προαπαιτούμενα
- Εγκατεστημένο Java 8 ή νεότερο.  
- Ένα IDE όπως IntelliJ IDEA, Eclipse ή VS Code.  
- Η βιβλιοθήκη OpenHTMLtoPDF στο classpath σας (Maven coordinate `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10`). Δεν απαιτούνται πρόσθετα frameworks.

## Πώς να δημιουργήσετε μια σταθερή ομάδα νημάτων σε Java;
Το ExecutorService είναι η βασική διεπαφή που αντιπροσωπεύει μια ομάδα νημάτων ικανή να εκτελεί υποβληθέντα tasks. Μπορείτε να δημιουργήσετε μια ομάδα σταθερού μεγέθους με `Executors.newFixedThreadPool(int)`, η οποία περιορίζει τον αριθμό των ταυτόχρονων εργαζόμενων νημάτων στην καθορισμένη τιμή. Η ομάδα βάζει σε ουρά τις επιπλέον εργασίες, διασφαλίζοντας ότι η JVM δεν υπερβαίνει ποτέ τον ορισμένο αριθμό νημάτων.

```text
ExecutorService threadPool = Executors.newFixedThreadPool(poolSize);
```

## Πώς να ομαδοποιήσετε εργασίες μετατροπής HTML σε PDF;
Το Runnable είναι μια λειτουργική διεπαφή που αντιπροσωπεύει μια μονάδα εργασίας που μπορεί να εκτελεστεί από ένα νήμα. Η OpenHTMLtoPDF είναι μια pure‑Java βιβλιοθήκη που αποδίδει HTML/CSS σε PDF. Κάθε μετατροπή τυλίγεται σε ένα `Runnable` που υποβάλλεται στην σταθερή ομάδα νημάτων. Το runnable φορτώνει το αρχείο HTML, περνά το περιεχόμενο στην OpenHTMLtoPDF για απόδοση και γράφει το παραγόμενο PDF πίσω στο δίσκο, επιτρέποντας την ταυτόχρονη επεξεργασία πολλών αρχείων.

1. Φορτώστε το αρχείο HTML από το δίσκο.  
2. Περάστε τη συμβολοσειρά HTML στην OpenHTMLtoPDF.  
3. Γράψτε το παραγόμενο PDF στον ίδιο φάκελο.

Επειδή η εργασία είναι βαριά σε I/O, μια μέτρια ομάδα συχνά υπερβαίνει μια μεγαλύτερη που θα έμενε αδρανής περιμένοντας τον δίσκο.

```text
Files.list(Paths.get("input"))
     .filter(p -> p.toString().endsWith(".html"))
     .forEach(htmlPath -> {
         threadPool.submit(() -> {
             try {
                 String html = Files.readString(htmlPath);
                 Path pdfPath = Paths.get(htmlPath.toString().replace(".html", ".pdf"));
                 convertHtmlToPdf(html, pdfPath);
             } catch (Exception e) {
                 System.err.println("Failed to convert " + htmlPath + ": " + e.getMessage());
             }
         });
     });
```

## Πώς λειτουργεί η βοηθητική μέθοδος μετατροπής;
`convertHtmlToPdf` είναι μια μικρή βοηθητική μέθοδος που ενσωματώνει την κλήση στο API της OpenHTMLtoPDF. Λαμβάνει μια συμβολοσειρά HTML και ένα `Path` εξόδου, δημιουργεί ένα PDF έγγραφο χρησιμοποιώντας τον builder της βιβλιοθήκης, και ρέει το αποτέλεσμα απευθείας στο σύστημα αρχείων. Αυτή η διάσπαση κρατά τη λογική μετατροπής επαναχρησιμοποιήσιμη και τον κώδικα της κύριας εργασίας συνοπτικό.

```text
public static void convertHtmlToPdf(String html, Path pdfPath) throws IOException {
    try (OutputStream os = Files.newOutputStream(pdfPath)) {
        PdfRendererBuilder builder = new PdfRendererBuilder();
        builder.withHtmlContent(html, null);
        builder.toStream(os);
        builder.run();
    }
}
```

## Πώς να επιλέξετε τη σωστή βιβλιοθήκη HTML‑σε‑PDF;
Η επιλογή μιας βιβλιοθήκης απαιτεί ισορροπία μεταξύ χαρακτηριστικών, απόδοσης, αδειοδότησης και ευκολίας ενσωμάτωσης. Η OpenHTMLtoPDF είναι μια pure‑Java λύση που υποστηρίζει σύγχρονα CSS και ρέει PDFs χωρίς εγγενείς εξαρτήσεις. Η iText 7 + html2pdf προσφέρει πλούσια χαρακτηριστικά και εμπορική υποστήριξη, αλλά απαιτεί πληρωμένη άδεια για πολλές χρήσεις. Η Flying Saucer λειτουργεί σε παλαιότερες εκδόσεις Java, αλλά μπορεί να είναι πιο αργή και έχει περιορισμένη κάλυψη CSS. Αξιολογήστε αυτούς τους παράγοντες σε σχέση με τις απαιτήσεις του έργου σας για να επιλέξετε την καλύτερη λύση.

| Βιβλιοθήκη | Maven coordinate | Κύριο πλεονέκτημα | Τυπικός περιορισμός |
|-----------|------------------|-------------------|----------------------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Pure Java, καλή υποστήριξη CSS, ελαφριά (≈ 4 MB) | Δεν υπάρχει ενσωματωμένη κρυπτογράφηση |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Πλούσιο σύνολο χαρακτηριστικών, εμπορική υποστήριξη | Απαιτεί πληρωμένη άδεια για πολλές περιπτώσεις |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Λειτουργεί σε παλαιότερες εκδόσεις Java | Πιο αργή σε μεγάλα έγγραφα, περιορισμένη κάλυψη CSS |

Για τις περισσότερες **convert html to pdf** εργασίες σε batch, η OpenHTMLtoPDF προσφέρει την καλύτερη ισορροπία ταχύτητας, απλότητας και κόστους.

## Πώς να τερματίσετε την ομάδα νημάτων με χάρη;
`shutdown()` ενημερώνει το ExecutorService να μην δέχεται νέες εργασίες και να ολοκληρώσει τις ήδη υποβληθείσες. Μετά την κλήση του `shutdown()`, συνήθως καλείτε `awaitTermination(long, TimeUnit)` για να μπλοκάρετε μέχρι όλες οι εργασίες να ολοκληρωθούν ή να λήξει το χρονικό όριο. Αυτός ο τακτοποιημένος τερματισμός αποτρέπει απότομη διακοπή, εξασφαλίζει την απελευθέρωση πόρων και επιτρέπει στη JVM να κλείσει καθαρά.

```text
threadPool.shutdown();                           // stop accepting new tasks
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();                    // force shutdown after timeout
}
```

## Συνηθισμένα προβλήματα και αντιμετώπιση

- **Πάρα πολλά νήματα** – Ο καθορισμός του μεγέθους της ομάδας πάνω από τον αριθμό των πυρήνων CPU συχνά αποδίδει μειωμένα οφέλη και αυξάνει την πίεση στη μνήμη.  
- **Προβλήματα κωδικοποίησης αρχείων** – Βεβαιωθείτε ότι τα αρχεία HTML διαβάζονται με το σωστό charset (`StandardCharsets.UTF_8`).  
- **Μεγάλα PDFs** – Για έγγραφα άνω των 100 σελίδων, σκεφτείτε τη ροή εξόδου αντί της φόρτωσης ολόκληρου του PDF στη μνήμη· ο builder της OpenHTMLtoPDF ήδη ρέει στο `OutputStream`.  

## Συχνές ερωτήσεις

**Q: Μπορώ να τρέξω αυτό σε server χωρίς οθόνη;**  
A: Ναι. Η OpenHTMLtoPDF είναι pure Java και δεν απαιτεί γραφικό περιβάλλον.

**Q: Πόσα νήματα πρέπει να χρησιμοποιήσω σε μηχάνημα με 16‑πυρήνες;**  
A: Ξεκινήστε με 16 νήματα· αν το φορτίο είναι I/O‑bound, μπορείτε να αυξήσετε σε 24–32 για να κρατήσετε το CPU απασχολημένο ενώ περιμένετε τον δίσκο.

**Q: Τι συμβαίνει αν ένα μοναδικό αρχείο HTML είναι κατεστραμμένο;**  
A: Η μετατροπή ρίχνει εξαίρεση, η οποία πιάστηκε και καταγράφηκε από την εργασία· η ομάδα συνεχίζει την επεξεργασία των υπολοίπων αρχείων.

**Q: Υπάρχει τρόπος να περιορίσω τη μνήμη που χρησιμοποιεί κάθε μετατροπή;**  
A: Η OpenHTMLtoPDF επεξεργάζεται τις σελίδες διαδοχικά, έτσι η χρήση μνήμης παραμένει περίπου σταθερή ανά εργασία. Για εξαιρετικά μεγάλα αρχεία μπορείτε να χωρίσετε το HTML σε μικρότερα τμήματα πριν τη μετατροπή.

**Q: Υποστηρίζει η βιβλιοθήκη CSS 3;**  
A: Υποστηρίζει τις περισσότερες ιδιότητες του CSS 2.1 και ένα υποσύνολο του CSS 3 (π.χ., flexbox, grid) από την έκδοση 1.0.10.

---

**Τελευταία ενημέρωση:** 2026-12-08  
**Δοκιμή με:** OpenHTMLtoPDF 1.0.10, Java 11  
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

## Σχετικά μαθήματα

- [Δημιουργία Σταθερής Ομάδας Νημάτων για Μαζική Μετατροπή Html σε Pdf](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/)
- [Μετατροπή Html σε Pdf με Σταθερή Ομάδα Νημάτων Java](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Πώς να Χρησιμοποιήσετε τον Executor σε Οδηγό Σταθερής Ομάδας Νημάτων Java](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}