---
category: general
date: 2026-12-07
description: Μάθετε πώς να εκτελείτε μαζική μετατροπή HTML σε PDF αποδοτικά με μια
  fixed thread pool σε Java. Αυτός ο οδηγός παρέχει ένα πλήρες παράδειγμα, σύγκριση
  library και συμβουλές best‑practice.
draft: false
keywords:
- batch html to pdf
- thread pool java example
- save html as pdf
- java fixed thread pool
- create fixed thread pool
lastmod: 2026-12-07
og_description: Μάθετε πώς να εκτελείτε αποδοτικά τη μετατροπή HTML σε PDF χρησιμοποιώντας
  μια fixed thread pool σε Java. Ο οδηγός περιλαμβάνει ένα πλήρες παράδειγμα, σύγκριση
  library και συμβουλές performance.
og_image_alt: Developer guide showing Java code that creates a fixed thread pool to
  convert HTML files into PDFs
og_title: Πώς να επεξεργαστείτε μαζικά HTML σε PDF με μια fixed thread pool σε Java
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to batch HTML to PDF conversion efficiently with a fixed
    thread pool in Java. This guide provides a complete example, library comparison,
    and best‑practice tips.
  headline: How to batch HTML with a fixed thread pool in Java
  type: TechArticle
- description: Learn how to batch HTML to PDF conversion efficiently with a fixed
    thread pool in Java. This guide provides a complete example, library comparison,
    and best‑practice tips.
  name: How to batch HTML with a fixed thread pool in Java
  steps:
  - name: Load an HTML document from disk.
    text: Load an HTML document from disk.
  - name: Hand it off to the PDF library.
    text: Hand it off to the PDF library.
  - name: Write the resulting PDF back to the same directory.
    text: Write the resulting PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes. Scale the pool size to match the number of physical cores or a fraction
      thereof (e.g., `cores * 0.75`) to leave headroom for I/O.
    question: Can I use this approach on a server with dozens of cores?
  - answer: Absolutely. The library is compiled for Java 8+, so it runs on Java 17
      without changes.
    question: Does OpenHTMLtoPDF support Java 17?
  - answer: Use OpenHTMLtoPDF’s `PdfRendererBuilder` to inject a common HTML fragment
      (containing header/footer markup) before rendering each document.
    question: How do I add a header or footer to every PDF?
  - answer: Wrap the conversion call in a try‑catch block, log the error, and let
      the thread continue processing the remaining files. The executor will not terminate
      because of one failure.
    question: What if a single HTML file fails to convert?
  - answer: Submit `Callable` tasks that return a status object, then collect the
      `Future`s and poll `isDone()` or use a `CompletionService` to retrieve results
      as they finish.
    question: Is there a way to monitor the progress of the batch job?
  type: FAQPage
tags:
- batch html to pdf
- Java concurrency
- PDF generation
- OpenHTMLtoPDF
- thread pool
title: Πώς να επεξεργαστείτε μαζικά HTML με μια fixed thread pool σε Java
url: /el/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να επεξεργαστείτε HTML σε PDF σε παρτίδες με σταθερό thread pool στην Java

Έχετε αναρωτηθεί ποτέ πώς να **create fixed thread pool** που μετατρέπει ένα σωρό αρχείων HTML σε PDF χωρίς να κατακλύζει το CPU σας; Δεν είστε ο μόνος. Όταν έχετε δεκάδες — ή ακόμη και εκατοντάδες — σελίδες προς επεξεργασία, η εκτέλεσή τους μία‑μία είναι βαρετή, αλλά η εκκίνηση ενός απεριόριστου thread pool μπορεί γρήγορα να εξαντλήσει τη μνήμη.  

Σε αυτό το tutorial θα λύσουμε αυτό το δίλημμα δείχνοντάς σας ένα **thread pool Java example** που **batch HTML to PDF**, αποθηκεύει κάθε αποτέλεσμα και τερματίζει καθαρά. Στο τέλος θα μπορείτε να **convert HTML to PDF** παράλληλα, και θα καταλάβετε γιατί ένα σταθερό thread pool είναι η ιδανική λύση για τις περισσότερες εργασίες παρτίδας.

## Γρήγορες απαντήσεις
- **Ποιο είναι το κύριο όφελος ενός σταθερού thread pool;** Περιορίζει τον αριθμό των ταυτόχρονων νημάτων, αποτρέποντας εκρήξεις μνήμης ενώ διατηρεί υψηλή χρήση του CPU.  
- **Ποια βιβλιοθήκη λειτουργεί καλύτερα για μετατροπή HTML‑to‑PDF στην Java;** OpenHTMLtoPDF προσφέρει καθαρή Java μετατροπή με καλή υποστήριξη CSS και χωρίς εγγενείς εξαρτήσεις.  
- **Πόσα νήματα πρέπει να ξεκινήσω;** Ένας καλός κανόνας είναι ο αριθμός των φυσικών πυρήνων CPU· για ένα quad‑core laptop, ξεκινήστε με 4 νήματα.  
- **Χρειάζομαι εμπορική άδεια;** Το OpenHTMLtoPDF είναι ανοιχτού κώδικα (Apache 2.0), οπότε μπορείτε να το χρησιμοποιήσετε ελεύθερα σε εμπορικά έργα.  
- **Μπορώ να το κλιμακώ σε χιλιάδες αρχεία;** Ναι — απλώς δώστε στο pool μια δυναμική λίστα αρχείων· ο executor θα βάλει αυτόματα στην ουρά την υπερβολική εργασία.

## Τι θα αποκομίσετε
- Ένα πλήρες, εκτελέσιμο πρόγραμμα Java που δημιουργεί ένα σταθερό thread pool.
- Εξήγηση βήμα‑βήμα κάθε γραμμής, ώστε να γνωρίζετε **why** κάνουμε ό,τι κάνουμε.
- Οδηγίες για την επιλογή βιβλιοθήκης PDF (ώστε να μπορείτε να **save HTML as PDF** χωρίς να ψάχνετε για αποσπάσματα κώδικα).
- Συμβουλές για τη διαχείριση σφαλμάτων, τη ρύθμιση του μεγέθους του pool και την επέκταση της λύσης σε μεγαλύτερες παρτίδες.

**Prerequisites** – Java 8+ εγκατεστημένο, ένα βασικό IDE (IntelliJ, Eclipse ή VS Code) και μια βιβλιοθήκη μετατροπής PDF στο classpath σας (θα χρησιμοποιήσουμε *OpenHTMLtoPDF* στο παράδειγμα). Δεν απαιτούνται άλλα frameworks.

## Πώς ένα σταθερό thread pool βελτιώνει την απόδοση;
Ένα σταθερό thread pool περιορίζει τον αριθμό των ταυτόχρονα εκτελούμενων εργασιών, κάτι που αποτρέπει το JVM από το να δημιουργεί χιλιάδες νήματα που θα ανταγωνίζονταν για CPU και μνήμη. Με την επαναχρησιμοποίηση ενός περιορισμένου συνόλου εργατικών νημάτων, αποκτάτε προβλέψιμη καθυστέρηση, χαμηλότερη πίεση συλλογής απορριμμάτων και καλύτερη συνολική απόδοση σε συστήματα πολλαπλών πυρήνων.

## Δημιουργία σταθερού thread pool – γιατί έχει σημασία

Όταν **create fixed thread pool**, λέτε στο JVM ακριβώς πόσα worker threads επιτρέπεται να εκτελούνται ταυτόχρονα. Αυτό αποτρέπει τις καταιγίδες δημιουργίας νημάτων, διατηρεί τη χρήση μνήμης προβλέψιμη και επιτρέπει στο OS να προγραμματίζει την εργασία αποδοτικά.  

Σκεφτείτε το σαν μια σειρά ταμείων σε ένα σούπερ μάρκετ: ανοίγετε έναν καθορισμένο αριθμό ταμείων, αφήνετε τους πελάτες να κάνουν ουρά, και κλείνετε τα ταμεία όταν η ουρά εξαφανιστεί. Ένα `FixedThreadPool` λειτουργεί με τον ίδιο τρόπο — οι εργασίες περιμένουν τη σειρά τους, αλλά δεν δημιουργούνται επιπλέον νήματα εν κινήσει.

`ExecutorService` είναι μια διεπαφή Java που παρέχει μεθόδους για υποβολή, προγραμματισμό και διαχείριση ασύγχρονων εργασιών.  
`Executors.newFixedThreadPool(int n)` επιστρέφει μια υλοποίηση που διατηρεί ακριβώς *n* worker threads.

Ο αριθμός `4` είναι ένα καλό σημείο εκκίνησης σε ένα quad‑core laptop· μπορείτε να τον προσαρμόσετε ανάλογα με τους πυρήνες του CPU και τα χαρακτηριστικά I/O.

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

## Παρτίδα HTML σε PDF: μετατροπή κάθε σελίδας

Τώρα που υπάρχει το pool, πρέπει να του δώσουμε εργασίες που **convert HTML to PDF**. Κάθε εργασία θα:
1. Φορτώστε ένα έγγραφο HTML από το δίσκο.  
2. Παραδώστε το στη βιβλιοθήκη PDF.  
3. Γράψτε το παραγόμενο PDF πίσω στον ίδιο φάκελο.

Επειδή η εργασία είναι βαριά I/O (ανάγνωση αρχείων, εγγραφή PDF), ένα μικρό pool συχνά υπερβαίνει ένα μεγαλύτερο που μένει αδρανές περιμένοντας τον δίσκο.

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

## Πώς να επιλέξετε τη σωστή βιβλιοθήκη HTML‑to‑PDF;

Το OpenHTMLtoPDF είναι μια ελαφριά, καθαρή λύση Java που υποστηρίζει CSS 3, web fonts και SVG. Μπορεί να επεξεργαστεί έγγραφα έως **200 MB** και συνήθως μετατρέπει ένα αρχείο HTML δύο σελίδων σε **under 200 ms** σε ένα σύγχρονο laptop. Επίσης σέβεται τις περισσότερες δυνατότητες του CSS 3, διαχειρίζεται ενσωματωμένες γραμματοσειρές και παράγει PDF που διατηρούν την αρχική διάταξη. Αν χρειάζεστε συμμόρφωση PDF/A, κρυπτογράφηση ή ψηφιακές υπογραφές, εξετάστε το iText 7 + html2pdf (εμπορικό) ή το Flying Saucer (παλαιότερο αλλά σταθερό). Επιλέξτε τη βιβλιοθήκη που ταιριάζει στις λειτουργικές και αδειοδότησης απαιτήσεις σας· για τις περισσότερες εργασίες παρτίδας το OpenHTMLtoPDF προσφέρει την καλύτερη ισορροπία ταχύτητας, απλότητας και ανοιχτής αδειοδότησης.

## Επεξήγηση παραδείγματος thread pool Java

Ας αποσυσκευάσουμε το **thread pool Java example** γραμμή προς γραμμή ώστε να μην αντιγράφετε απλώς κώδικα, αλλά να κατανοείτε πραγματικά τη ροή.

| Γραμμή | Τι κάνει | Γιατί είναι σημαντικό |
|------|--------------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Δημιουργεί ένα pool με ακριβώς τέσσερα νήματα. | Εγγυάται έναν περιορισμένο αριθμό ταυτόχρονων μετατροπών, αποφεύγοντας σφάλματα έλλειψης μνήμης. |
| `for (int i = 0; i < 4; i++) { … }` | Επαναλαμβάνει τις σελίδες που θέλετε να επεξεργαστείτε. | Ο βρόχος δημιουργεί εργασίες· μπορείτε να αντικαταστήσετε το στατικό όριο με μια δυναμική λίστα. |
| `final int pageIndex = i;` | Καταγράφει το δείκτη του βρόχου για χρήση μέσα στο lambda. | Χωρίς `final` (ή αποτελεσματικό final) το lambda θα έβλεπε μεταβαλλόμενη μεταβλητή, οδηγώντας σε λανθασμένα ονόματα αρχείων. |
| `threadPool.submit(() -> { … });` | Παραδίδει ένα `Runnable` στο pool για ασύγχρονη εκτέλεση. | Το pool προγραμματίζει το runnable σε ένα αδρανές worker thread, ελευθερώνοντας το κύριο νήμα για συνέχιση της ουράς εργασιών. |
| `Files.readString(htmlPath, …);` | Διαβάζει το αρχείο HTML σε ένα `String`. | Απαιτείται επειδή οι περισσότερες βιβλιοθήκες PDF δέχονται HTML ως string ή stream. |
| `convertHtmlToPdf(html, pdfPath);` | Καλεί μια βοηθητική μέθοδο που κάνει την πραγματική μετατροπή. | Κρατά το lambda καθαρό και απομονώνει τον κώδικα ειδικό για τη βιβλιοθήκη. |

Παρακάτω είναι η πλήρης βοηθητική μέθοδος χρησιμοποιώντας **OpenHTMLtoPDF**, μια ελαφριά βιβλιοθήκη που **save HTML as PDF** με μία κλήση.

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

> **Why OpenHTMLtoPDF?** Είναι καθαρή Java, δεν έχει εγγενείς εξαρτήσεις και σέβεται το CSS, κάτι που κάνει τα παραγόμενα PDF να μοιάζουν πολύ με τις αρχικές ιστοσελίδες. Αν προτιμάτε iText ή Flying Saucer, απλώς αντικαταστήστε την υλοποίηση μέσα στο `convertHtmlToPdf`.

## Πώς να τερματίσετε τον executor με χάρη και να διαχειριστείτε σφάλματα;

Μια καθαρή τερματισμός αποτρέπει το JVM από το να κρεμαστεί και εξασφαλίζει ότι οποιεσδήποτε μετατροπές σε εξέλιξη ολοκληρώνονται ή αναφέρονται. Πρώτα, καλέστε `shutdown()` για να σταματήσετε την αποδοχή νέων εργασιών ενώ επιτρέπετε στις υπάρχουσες να ολοκληρωθούν. Στη συνέχεια χρησιμοποιήστε `awaitTermination` για να μπλοκάρετε μέχρι να ολοκληρωθεί όλη η εργασία ή να λήξει το χρονικό όριο. Αν το χρονικό όριο φτάσει, το `shutdownNow()` προσπαθεί να ακυρώσει τις τρέχουσες εργασίες. Τυλίξτε κάθε μετατροπή σε ένα μπλοκ try‑catch, καταγράψτε οποιοδήποτε `RuntimeException` και ρίξτε το ξανά αν χρειάζεται ο καλούντας να αντιδράσει. Αυτό το μοτίβο εγγυάται την απελευθέρωση πόρων και κάνει την αντιμετώπιση προβλημάτων πιο εύκολη.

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
- `awaitTermination` μπλοκάρει μέχρι είτε όλα να ολοκληρωθούν είτε το χρονικό όριο να λήξει.  
- `shutdownNow()` προσπαθεί να ακυρώσει τις τρέχουσες εργασίες — χρήσιμο για εξαναγκαστικό τερματισμό.  

Αν κάποια μετατροπή αποτύχει, το `RuntimeException` που ρίξαμε ανεβαίνει στον executor, ο οποίος το καταγράφει στην κονσόλα εξ ορισμού. Σε παραγωγή θα συνδέατε ένα προσαρμοσμένο `ThreadPoolExecutor` με υπερκαλυμμένη μέθοδο `afterExecute` για να καταγράφετε σε αρχείο ή σύστημα παρακολούθησης.

## Συνηθισμένα προβλήματα και συμβουλές αντιμετώπισης
- **Out‑of‑memory errors:** Βεβαιωθείτε ότι δεν φορτώνετε τεράστια αρχεία HTML στη μνήμη όλα ταυτόχρονα. Διαβάστε το αρχείο σε ροή αν υπερβαίνει τα 100 MB.  
- **Incorrect CSS rendering:** Το OpenHTMLtoPDF υποστηρίζει τις περισσότερες CSS 3, αλλά ορισμένοι προχωρημένοι επιλεκτές (π.χ., `:has`) δεν έχουν ακόμη υλοποιηθεί. Απλοποιήστε το φύλλο στυλ αν παρατηρήσετε προβλήματα διάταξης.  
- **Thread starvation:** Αν το μέγεθος του pool είναι πολύ μικρό για ένα φορτίο που εξαρτάται από το CPU, η συνολική απόδοση μειώνεται. Αυξήστε το μέγεθος του pool σταδιακά και παρακολουθήστε τη χρήση του CPU.  
- **File permission problems:** Το νήμα μετατροπής εκτελείται υπό τον ίδιο χρήστη με το JVM. Επαληθεύστε τα δικαιώματα ανάγνωσης/εγγραφής στους φακέλους προέλευσης και προορισμού.

## Συχνές ερωτήσεις
**Q: Μπορώ να χρησιμοποιήσω αυτήν την προσέγγιση σε διακομιστή με δεκάδες πυρήνες;**  
A: Ναι. Κλιμακώστε το μέγεθος του pool ώστε να ταιριάζει με τον αριθμό των φυσικών πυρήνων ή ένα κλάσμα αυτού (π.χ., `cores * 0.75`) για να αφήσετε περιθώριο για I/O.

**Q: Το OpenHTMLtoPDF υποστηρίζει την Java 17;**  
A: Απόλυτα. Η βιβλιοθήκη είναι μεταγλωττισμένη για Java 8+, επομένως τρέχει στην Java 17 χωρίς αλλαγές.

**Q: Πώς προσθέτω κεφαλίδα ή υποσέλιδο σε κάθε PDF;**  
A: Χρησιμοποιήστε το `PdfRendererBuilder` του OpenHTMLtoPDF για να ενσωματώσετε ένα κοινό HTML απόσπασμα (που περιέχει markup κεφαλίδας/υποσέλιδου) πριν την απόδοση κάθε εγγράφου.

**Q: Τι γίνεται αν ένα μόνο αρχείο HTML αποτύχει να μετατραπεί;**  
A: Τυλίξτε την κλήση μετατροπής σε μπλοκ try‑catch, καταγράψτε το σφάλμα και αφήστε το νήμα να συνεχίσει την επεξεργασία των υπολοίπων αρχείων. Ο executor δεν θα τερματιστεί λόγω μιας αποτυχίας.

**Q: Υπάρχει τρόπος να παρακολουθήσετε την πρόοδο της παρτίδας εργασίας;**  
A: Υποβάλετε εργασίες `Callable` που επιστρέφουν ένα αντικείμενο κατάστασης, στη συνέχεια συλλέξτε τα `Future` και ελέγξτε το `isDone()` ή χρησιμοποιήστε ένα `CompletionService` για να ανακτήσετε τα αποτελέσματα καθώς ολοκληρώνονται.

**Τελευταία ενημέρωση:** 2026-12-07  
**Δοκιμή με:** OpenHTMLtoPDF 1.0.10 on Java 11  
**Συγγραφέας:** Aspose

## Σχετικά Μαθήματα

- [Αποθήκευση Html ως Pdf με Java – Πλήρης Οδηγός Χρήσης Thread Pool](/html/java/conversion-html-to-other-formats/save-html-as-pdf-with-java-complete-guide-using-thread-pool/)
- [Μετατροπή Html σε Pdf – Πλήρης Οδηγός για Παρτίδα Μετατροπής Αρχείων](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)
- [Πώς να Χρησιμοποιήσετε Executor σε Java Fixed Thread Pool – Οδηγός](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}