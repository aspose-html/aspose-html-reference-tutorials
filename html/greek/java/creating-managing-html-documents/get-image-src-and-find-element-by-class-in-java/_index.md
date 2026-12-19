---
category: general
date: 2026-12-19
description: Αποκτήστε το src της εικόνας σε Java διαβάζοντας ένα αρχείο HTML, αναλύοντάς
  το με XPath και επιλέγοντας το στοιχείο με βάση την κλάση. Ακολουθήστε έναν πλήρη
  οδηγό βήμα‑προς‑βήμα.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: el
lastmod: 2026-12-19
og_description: Αποκτήστε το src της εικόνας σε Java γρήγορα. Αυτό το σεμινάριο δείχνει
  πώς να διαβάσετε ένα αρχείο HTML, να το αναλύσετε με XPath και να βρείτε στοιχεία
  κατά κλάση.
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Αποκτήστε το src της εικόνας σε Java – πλήρης οδηγός για την ανάλυση HTML
  και την επιλογή στοιχείων
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  headline: Get image src and find element by class in Java
  type: TechArticle
- description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  name: Get image src and find element by class in Java
  steps:
  - name: '**Reading the HTML file** (`read html file java`).'
    text: '**Reading the HTML file** (`read html file java`).'
  - name: '**Parsing the DOM with XPath** (`parse html with xpath`).'
    text: '**Parsing the DOM with XPath** (`parse html with xpath`).'
  - name: '**Selecting nodes via CSS selectors** (`select element xpath` when'
    text: '**Selecting nodes via CSS selectors** (`select element xpath` when'
  type: HowTo
tags:
- Java
- HTML parsing
- XPath
- DOM manipulation
title: Λήψη του src της εικόνας και εύρεση στοιχείου με κλάση σε Java
url: /el/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Λήψη του src της εικόνας και εύρεση στοιχείου κατά κλάση σε Java

Αν χρειάζεστε να **get image src** από μια σελίδα HTML ενώ εργάζεστε σε Java, αυτό το tutorial σας δείχνει ακριβώς πώς να το κάνετε. Στο τέλος του οδηγού θα μπορείτε να διαβάσετε ένα αρχείο HTML, να το αναλύσετε με XPath και να εντοπίσετε στοιχεία με την CSS class τους — χωρίς εξωτερικά εργαλεία.

Πολλοί προγραμματιστές ξεκινούν με την εξαγωγή ενός στοιχείου τιμής ή μιας μικρογραφίας εικόνας, αλλά συχνά συναντούν δυσκολίες στο πώς να συνδυάσουν το I/O αρχείων, τα ερωτήματα XPath και τους selectors τύπου CSS σε μια ενιαία, καθαρή ροή εργασίας. Αυτό το άρθρο περνάει βήμα‑βήμα, εξηγεί γιατί κάθε κλήση API είναι σημαντική και παρέχει ένα πλήρες, εκτελέσιμο παράδειγμα που μπορείτε να αντιγράψετε‑και‑επικολλήσετε στο έργο σας.

## Τι θα μάθετε

* Πώς να **read html file java** χρησιμοποιώντας έναν σύγχρονο parser.  
* Πώς να **parse html with xpath** για να εντοπίσετε οποιονδήποτε κόμβο.  
* Πώς να **find element by class** με έναν selector τύπου CSS.  
* Πώς να **select element xpath** και να εξάγετε με ασφάλεια το χαρακτηριστικό `src`.  
* Συνηθισμένα προβλήματα όπως ελλιπείς namespaces, null nodes και προβλήματα κωδικοποίησης.

Χρειάζεστε μόνο Java 17 ή νεότερη έκδοση και τη βιβλιοθήκη [HtmlUnit](https://htmlunit.sourceforge.io/) (ή οποιαδήποτε συμβατή υλοποίηση DOM). Οι έννοιες ισχύουν εξίσου για Jsoup, Selenium ή τις ενσωματωμένες API `javax.xml`.

## Προαπαιτήσεις

| Απαίτηση | Γιατί είναι σημαντικό |
|----------|-----------------------|
| Java 17+ | Παρέχει `var` και βελτιωμένη διαχείριση `Path`. |
| HtmlUnit 2.70+ (ή παρόμοιο) | Προσφέρει `HtmlDocument`, `HtmlNode`, XPath και υποστήριξη CSS‑selector σε ένα πακέτο. |
| Βασική γνώση της δομής HTML | Σας βοηθά να δημιουργήσετε ακριβή ερωτήματα XPath ή CSS. |

Αν προτιμάτε Jsoup, αντικαταστήστε τις κλήσεις `HtmlDocument`/`HtmlNode` με `Jsoup.parse(...)` και προσαρμόστε τη σύνταξη του selector ανάλογα — οι βασικές ιδέες παραμένουν ίδιες.

## Βήμα 1: Διαβάστε το αρχείο HTML σε Java

Πριν μπορέσετε να κάνετε ερωτήματα, πρέπει να φορτώσετε το αρχείο σε ένα αντικείμενο DOM. Ο παρακάτω κώδικας δημιουργεί ένα `HtmlDocument` από τοπική διαδρομή αρχείου.

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import java.nio.file.Files;
import java.nio.file.Path;

// Step 1: Load the HTML document from disk
Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");

// HtmlUnit can parse a raw string; we read the file as UTF‑8.
String htmlContent = Files.readString(htmlPath);
HtmlDocument doc = new HtmlDocument(htmlContent);
```

**Γιατί αυτό είναι σημαντικό:**  
Η ανάγνωση του αρχείου ως συμβολοσειρά διατηρεί την αρχική κωδικοποίηση και επιτρέπει στον parser να δουλέψει με μια αναπαράσταση στη μνήμη. Η χρήση του `Files.readString` (διαθέσιμο από την Java 11) αποφεύγει το boiler‑plate του `InputStreamReader`.

> **Pro tip:** Αν το HTML περιέχει δηλωμένο charset διαφορετικό από UTF‑8, διαβάστε πρώτα τα bytes και αφήστε τον parser να ανιχνεύσει την κωδικοποίηση:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## Βήμα 2: Αναλύστε το HTML με XPath για να εντοπίσετε την τιμή

Το XPath διαπρέπει στην πλοήγηση ιεραρχικών δομών. Για να εξάγετε μια τιμή που βρίσκεται μέσα σε `<div class="price">…</div>`, χρησιμοποιήστε το παρακάτω ερώτημα.

```java
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

// Step 2: Find the price element using an XPath query
XPath xpath = new XPath("//div[@class='price']");
HtmlNode priceNode = (HtmlNode) xpath.evaluate(doc).item(0);

if (priceNode == null) {
    System.err.println("Price element not found – check the class name or HTML structure.");
} else {
    System.out.println("Price: " + priceNode.getTextContent().trim());
}
```

**Εξήγηση:**  
* `//div[@class='price']` επιλέγει οποιοδήποτε `<div>` του οποίου το χαρακτηριστικό `class` ισούται με `"price"`.  
* `evaluate(doc)` επιστρέφει ένα `NodeList`; παίρνουμε το πρώτο στοιχείο επειδή αναμένουμε μία μόνο τιμή ανά σελίδα.  
* `getTextContent()` επιστρέφει το ακατέργαστο κείμενο μέσα στο `<div>`, το οποίο κόβουμε (`trim`) για να αφαιρέσουμε λευκούς χαρακτήρες.

### Περίπτωση άκρης: πολλαπλές κλάσεις

Αν το στοιχείο έχει πολλές κλάσεις, π.χ. `<div class="price highlighted">`, η ακριβής αντιστοίχηση αποτυγχάνει. Χρησιμοποιήστε τη συνάρτηση `contains` αντί αυτού:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## Βήμα 3: Βρείτε την μικρογραφία εικόνας χρησιμοποιώντας έναν CSS‑style selector

Όταν χρειάζεται να **find element by class** και επίσης να ανακτήσετε το URL της εικόνας, ένας CSS selector είναι συχνά πιο σύντομος από το XPath. Η μέθοδος `querySelector` του HtmlUnit λειτουργεί όπως το `document.querySelector` του προγράμματος περιήγησης.

```java
// Step 3: Find the thumbnail image using a CSS selector query
HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");

if (thumbnailImg == null) {
    System.err.println("Thumbnail image not found – verify the selector.");
} else {
    // Step 4: Get the image src attribute (the core “get image src” operation)
    String imgSrc = thumbnailImg.getAttribute("src");
    System.out.println("Thumbnail src: " + imgSrc);
}
```

**Γιατί αυτό λειτουργεί:**  
* `"img.thumbnail"` ταιριάζει με ένα στοιχείο `<img>` που έχει την κλάση `"thumbnail"`.  
* `getAttribute("src")` επιστρέφει την ακριβή τιμή του χαρακτηριστικού `src`, που αποτελεί τη λύση στο πρόβλημα **get image src**.

### Όταν το `src` είναι σχετικό

Αν το χαρακτηριστικό `src` είναι σχετικό URL (`/images/thumb.jpg`), πιθανότατα θα θέλετε ένα απόλυτο URL για επεξεργασία downstream:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## Βήμα 4: Συνδυάστε XPath και CSS selectors σε μια ενιαία ροή εργασίας

Μερικές φορές χρειάζεται να **select element xpath** για έναν κόμβο που δεν εκφράζεται εύκολα με CSS, και μετά να μεταβείτε σε CSS για ένα παιδικό στοιχείο. Το παρακάτω μοτίβο δείχνει αυτήν τη υβριδική προσέγγιση.

```java
// Locate a product container with XPath
XPath productXPath = new XPath("//div[contains(@class, 'product')]");
HtmlNode productNode = (HtmlNode) productXPath.evaluate(doc).item(0);

if (productNode != null) {
    // Within the product container, use CSS to find the thumbnail
    HtmlNode img = productNode.querySelector("img.thumbnail");
    if (img != null) {
        String src = img.getAttribute("src");
        System.out.println("Product thumbnail src: " + src);
    }
}
```

**Κύριο συμπέρασμα:**  
*XPath* σας δίνει ισχυρή ιεραρχική στόχευση, ενώ οι *CSS selectors* διαπρέπουν στις γρήγορες αναζητήσεις βάσει κλάσης. Ο συνδυασμός τους σας επιτρέπει να γράψετε σύντομο, ευανάγνωστο κώδικα χωρίς να θυσιάζετε την ευελιξία.

## Συνηθισμένα προβλήματα και πώς να τα αποφύγετε

| Πρόβλημα | Συμπτώματα | Διόρθωση |
|----------|------------|----------|
| Επιστρέφεται null node | `priceNode` ή `thumbnailImg` είναι `null` | Επαληθεύστε ότι το HTML περιέχει πράγματι την κλάση/χαρακτηριστικό. Χρησιμοποιήστε `contains(@class, '…')` για τιμές με πολλαπλές κλάσεις. |
| Λάθος κωδικοποίηση | Παραμορφωμένοι χαρακτήρες στο `priceNode.getTextContent()` | Διαβάστε το αρχείο με το σωστό charset ή αφήστε το HtmlUnit να το ανιχνεύσει αυτόματα. |
| Σχετικό `src` | Η έξοδος δείχνει `/images/pic.jpg` αντί για πλήρη URL | Επίλυση σε σχέση με το base URL του εγγράφου με `new URL(base, relative)`. |
| Συγκρούσεις namespace (HTML‑based XML) | Το XPath ρίχνει `XPathExpressionException` | Καταχωρήστε το namespace του HTML ή χρησιμοποιήστε ερωτήματα τύπου `//*[local-name()='div']`. |

## Πλήρες, εκτελέσιμο παράδειγμα

Παρακάτω υπάρχει ένα αυτόνομο πρόγραμμα που μπορείτε να μεταγλωττίσετε και να τρέξετε με `javac`/`java`. Δείχνει **read html file java**, **parse html with xpath**, **find element by class** και **get image src** — όλα σε μία ροή.

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCharsets;

public class HtmlExtractor {

    public static void main(String[] args) throws Exception {
        // ----- Step 1: Load the HTML file -----
        Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");
        String html = Files.readString(htmlPath, StandardCharsets.UTF_8);
        HtmlDocument doc = new HtmlDocument(html);

        // ----- Step 2: Extract price with XPath -----
        XPath priceXPath = new XPath("//div[contains(@class, 'price')]");
        HtmlNode priceNode = (HtmlNode) priceXPath.evaluate(doc).item(0);
        if (priceNode != null) {
            System.out.println("Price: " + priceNode.getTextContent().trim());
        } else {
            System.err.println("Price element not found.");
        }

        // ----- Step 3: Find thumbnail image with CSS selector -----
        HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");
        if (thumbnailImg != null) {
            String src = thumbnailImg.getAttribute("src");
            // Resolve relative URLs if needed
            String base = doc.getUrl().toString(); // may be null for local files
            if (base != null && !src.startsWith("http")) {
                src = new java.net.URL(new java.net.URL(base), src).toString();
            }
            System.out.println("Thumbnail src: " + src);
        } else {
            System.err.println("Thumbnail image not found.");
        }
    }
}
```

**Αναμενόμενη έξοδος (υπόθεση ότι το δείγμα HTML περιέχει τα σχετικά στοιχεία):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

Αν λείπει κάποιο από τα δύο στοιχεία, το πρόγραμμα εκτυπώνει μήνυμα σφάλματος στο `stderr`, καθιστώντας την αποσφαλμάτωση απλή.

## Συμπέρασμα

Τώρα γνωρίζετε πώς να **get image src** και **find element by class** σε Java με:

1. **Reading the HTML file** (`read html file java`).  
2. **Parsing the DOM with XPath** (`parse html with xpath`).  
3. **Selecting nodes via CSS selectors** (`select element xpath` when

## Τι πρέπει να μάθετε στη συνέχεια;

Τα παρακάτω tutorials καλύπτουν στενά σχετικές θεματικές που επεκτείνουν τις τεχνικές που παρουσιάστηκαν σε αυτόν τον οδηγό. Κάθε πόρος περιλαμβάνει πλήρη λειτουργικά παραδείγματα κώδικα με βήμα‑βήμα εξηγήσεις για να κυριαρχήσετε σε πρόσθετα χαρακτηριστικά API και να εξερευνήσετε εναλλακτικές προσεγγίσεις υλοποίησης στα δικά σας έργα.

- [Επανάληψη NodeList Java – Διαβάστε HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)  
- [java load html file – select element by class – Πλήρης Οδηγός](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)  
- [Πώς να λάβετε CSS από ένα HTML Element σε Java – Πλήρης Οδηγός](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}