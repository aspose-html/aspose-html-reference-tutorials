---
category: general
date: 2026-12-19
description: Μάθετε πώς να φορτώνετε ένα αρχείο HTML και να εκτελείτε JavaScript σε
  Java, εκτελώντας κώδικα μετά την ετοιμότητα της σελίδας με μια απλή καθυστέρηση.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: el
lastmod: 2026-12-19
og_description: Φορτώστε αρχείο HTML και εκτελέστε JavaScript σε Java με αυτόν τον
  οδηγό. Εκτελέστε κώδικα μετά τη φόρτωση της σελίδας χρησιμοποιώντας το HtmlUnit
  και το setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Φόρτωση αρχείου HTML και εκτέλεση JavaScript σε Java – οδηγός βήμα‑προς‑βήμα
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to load an HTML file and run JavaScript in Java, executing
    code after the page is ready with a simple delay.
  headline: How to load an HTML file and run JavaScript in Java
  type: TechArticle
tags:
- HTML parsing
- Java
- JavaScript integration
title: Πώς να φορτώσετε ένα αρχείο HTML και να εκτελέσετε JavaScript σε Java
url: /el/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να φορτώσετε ένα αρχείο HTML και να εκτελέσετε JavaScript σε Java

Αν χρειάζεται να **φορτώσετε αρχείο HTML** και να εκτελέσετε ένα script μετά το τέλος της φόρτωσης της σελίδας, αυτός ο οδηγός σας δείχνει ακριβώς πώς να το κάνετε σε Java. Θα δείτε ένα πλήρες, εκτελέσιμο παράδειγμα που φορτώνει ένα τοπικό έγγραφο HTML, προγραμματίζει ένα απόσπασμα JavaScript και εκτυπώνει μια επιβεβαίωση μόλις το script εκτελεστεί.

Η εκτέλεση κώδικα μετά τη φόρτωση μιας σελίδας είναι συχνή απαίτηση όταν ενσωματώνετε έναν headless browser ή χρειάζεστε να εξάγετε δυναμικό περιεχόμενο. Στα παρακάτω βήματα καλύπτουμε επίσης πώς να **εκτελέσετε κώδικα μετά τη σχεδίαση της σελίδας**, πώς να **εκτελέσετε όταν το έγγραφο είναι έτοιμο**, και πώς να **εκτελέσετε JavaScript σε Java** με μια ρυθμιζόμενη τεχνική **delay script execution Java**.

## Τι θα πετύχετε

- Φορτώσετε ένα τοπικό αρχείο HTML χρησιμοποιώντας τη βιβλιοθήκη HtmlUnit.  
- Χρησιμοποιήσετε `setTimeout` για **delay script execution Java** μέχρι το DOM να είναι έτοιμο.  
- Εκτυπώσετε ένα μήνυμα από το μπλοκ JavaScript στην κονσόλα της Java.  
- Κατανοήσετε εναλλακτικές προσεγγίσεις και κοινά προβλήματα.

## Προαπαιτούμενα

- JDK 17 ή νεότερο εγκατεστημένο.  
- Βασικές γνώσεις Java και Maven (ή Gradle) για διαχείριση εξαρτήσεων.  
- Ένα απλό αρχείο HTML με όνομα `dynamic.html` τοποθετημένο σε φάκελο που μπορείτε να αναφέρετε (π.χ., `src/main/resources`).

---

## Βήμα 1: Προσθέστε το HtmlUnit στο έργο σας

Το HtmlUnit παρέχει έναν headless browser που υποστηρίζει πλήρως το JavaScript. Προσθέστε την παρακάτω εξάρτηση Maven (ή το ισοδύναμο entry για Gradle) στο έργο σας:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Pro tip:** Χρησιμοποιήστε την πιο πρόσφατη σταθερή έκδοση του HtmlUnit για να επωφεληθείτε από διορθώσεις ασφαλείας και βελτιωμένη υποστήριξη JavaScript.

## Βήμα 2: Φορτώστε το αρχείο HTML

Δημιουργήστε μια κλάση Java με μέθοδο `main`. Το πρώτο βήμα είναι να **φορτώσετε το αρχείο HTML** σε ένα αντικείμενο `HtmlPage`. Το HtmlUnit αντιμετωπίζει το αρχείο ως κανονική ιστοσελίδα, οπότε όλα τα scripts μέσα σε αυτό είναι διαθέσιμα για εκτέλεση.

```java
import com.gargoylesoftware.htmlunit.*;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
import java.io.File;

public class HtmlLoader {
    public static void main(String[] args) {
        // Initialize the WebClient with JavaScript enabled
        try (WebClient webClient = new WebClient(BrowserVersion.CHROME)) {
            webClient.getOptions().setJavaScriptEnabled(true);
            webClient.getOptions().setThrowExceptionOnScriptError(false);

            // Step 2: Load the HTML file from the local file system
            File htmlFile = new File("src/main/resources/dynamic.html");
            String url = htmlFile.toURI().toURL().toString();
            HtmlPage page = webClient.getPage(url);

            // Wait for background JavaScript (e.g., AJAX) to finish
            webClient.waitForBackgroundJavaScriptStartingBefore(1000);
```

Το `WebClient` λειτουργεί όπως ένας browser, και η `getPage` **φορτώνει το αρχείο HTML** ενώ αυτόματα αναλύει το DOM.

## Βήμα 3: Προγραμματίστε ένα script να εκτελεστεί μετά το έτοιμο της σελίδας

Για να **εκτελέσετε κώδικα μετά τη φόρτωση της σελίδας**, χρησιμοποιούμε τη συνάρτηση `window.setTimeout` του browser. Αυτό μιμείται το κλασικό μοτίβο “execute when document ready” που χρησιμοποιείται στην ανάπτυξη web.

```java
            // Step 3: Run JavaScript after the document is ready
            String script = """
                // Your JavaScript code goes here
                console.log('Page loaded – script executed.');
                // Communicate back to Java via a custom alert
                alert('JavaScript has finished.');
                """;

            // Schedule the script with a zero‑delay (runs after current call stack)
            page.getEnclosingWindow().setTimeout(script, 0);

            // Allow the scheduled script to run
            webClient.waitForBackgroundJavaScript(1000);
```

**Γιατί να χρησιμοποιήσετε `setTimeout`;**  
`setTimeout` με καθυστέρηση `0` σπρώχνει το callback στο τέλος της ουράς γεγονότων JavaScript, εξασφαλίζοντας ότι το DOM είναι πλήρως κατασκευασμένο. Αυτός είναι ο πιο αξιόπιστος τρόπος για **execute when document ready** σε περιβάλλον headless.

## Βήμα 4: Συλλέξτε το αποτέλεσμα στη Java

Το HtmlUnit προωθεί τις κλήσεις `alert` σε έναν Java `AlertHandler`. Εγκαθιστώντας έναν προσαρμοσμένο handler, μπορείτε να συλλάβετε το μήνυμα που εκτυπώνεται από το μπλοκ JavaScript.

```java
            // Step 4: Capture JavaScript alerts in Java
            webClient.setAlertHandler((page1, message) ->
                System.out.println("Alert from JavaScript: " + message)
            );

            // Give the alert a moment to fire
            Thread.sleep(500);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

Όταν εκτελέσετε το πρόγραμμα, θα πρέπει να δείτε:

```
Alert from JavaScript: JavaScript has finished.
```

Το μήνυμα στην κονσόλα επιβεβαιώνει ότι το βήμα **run JavaScript in Java** ολοκληρώθηκε, και το script εκτελέστηκε **after the page** μόλις ολοκληρωθεί η φόρτωση.

## Εναλλακτική: Χρήση JavaFX WebView για UI‑based scripts

Αν χρειάζεστε έναν γραφικό browser αντί για headless, το `WebView` του JavaFX υποστηρίζει επίσης callbacks `setOnSucceeded` που σας επιτρέπουν να **run code after page** rendering. Η αρχή είναι η ίδια—να ακούτε το γεγονός `Worker.State.SUCCEEDED` και στη συνέχεια να ενσωματώνετε JavaScript με `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

Αυτή η προσέγγιση είναι χρήσιμη όταν χρειάζεστε οπτική επαλήθευση ή αλληλεπίδραση χρήστη.

## Ακραίες περιπτώσεις και κοινά προβλήματα

| Κατάσταση | Σε τι πρέπει να προσέξετε | Συνιστώμενη λύση |
|-----------|---------------------------|------------------|
| **JavaScript απενεργοποιημένο** | Το HtmlUnit είναι προεπιλογή με JavaScript ενεργό, αλλά ένας προσαρμοσμένος `WebClient` μπορεί να το απενεργοποιήσει. | Βεβαιωθείτε ότι `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Μεγάλες καθυστερήσεις script** | Η χρήση μεγάλης καθυστέρησης (π.χ., `setTimeout(..., 5000)`) μπορεί να κάνει τα τεστ ασταθή. | Κρατήστε την καθυστέρηση ελάχιστη· βασιστείτε στο `waitForBackgroundJavaScript` για συγχρονισμό. |
| **Αρχείο δεν βρέθηκε** | Οι σχετικές διαδρομές μπορεί να διαφέρουν μεταξύ IDE και γραμμής εντολών. | Χρησιμοποιήστε `File.toURI().toURL()` όπως φαίνεται για να δημιουργήσετε απόλυτο URL τύπου `file:`. |
| **Καταστολή alerts** | Το HtmlUnit μπορεί να καταπίνει alerts αν δεν έχει οριστεί handler. | Καταχωρίστε έναν `AlertHandler` πριν φορτώσετε τη σελίδα. |

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω βρίσκεται η πλήρης κλάση Java που μπορείτε να αντιγράψετε σε ένα Maven project. Περιλαμβάνει όλες τις εισαγωγές, τη σημείωση εξάρτησης HtmlUnit, και τα βήματα που περιγράφηκαν παραπάνω.

```java
package com.example.htmlloader;

import com.gargoylesoftware.htmlunit.*;
import com.gargoylesoftware.htmlunit.html.HtmlPage;
import java.io.File;

/**
 * Demonstrates how to load an HTML file and run JavaScript in Java.
 * The script is scheduled with setTimeout to ensure it runs after the document is ready.
 */
public class HtmlLoader {
    public static void main(String[] args) {
        // Create a WebClient that simulates Chrome
        try (WebClient webClient = new WebClient(BrowserVersion.CHROME)) {
            // Enable JavaScript and disable CSS for speed
            webClient.getOptions().setJavaScriptEnabled(true);
            webClient.getOptions().setCssEnabled(false);
            webClient.getOptions().setThrowExceptionOnScriptError(false);

            // Register an alert handler to capture JavaScript alerts
            webClient.setAlertHandler((page, message) ->
                System.out.println("Alert from JavaScript: " + message)
            );

            // Load the local HTML file
            File htmlFile = new File("src/main/resources/dynamic.html");
            String url = htmlFile.toURI().toURL().toString();
            HtmlPage page = webClient.getPage(url);

            // Wait for any background JavaScript (e.g., timers) to start
            webClient.waitForBackgroundJavaScriptStartingBefore(1000);

            // JavaScript to be executed


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Execute JavaScript in Java – Run JS from HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Run JavaScript in Java and Update HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Render HTML in Java – Complete Guide to Waiting for Page Load & Query Selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}