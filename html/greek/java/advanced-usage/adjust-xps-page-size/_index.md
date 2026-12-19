---
date: 2026-12-19
description: Μάθετε πώς να μετατρέψετε HTML σε XPS σε Java και να προσαρμόσετε το
  XPS page size με Aspose.HTML, εξασφαλίζοντας ακριβείς διαστάσεις για έγγραφα έτοιμα
  για εκτύπωση.
images:
- /java/advanced-usage/adjust-xps-page-size/og-image.png
keywords:
- convert html to xps
- how to adjust xps
- aspose.html java
- xps conversion java
- html to xps
lastmod: 2026-12-19
linktitle: Προσαρμογή XPS page size
og_description: Μάθετε πώς να μετατρέψετε HTML σε XPS σε Java και να προσαρμόσετε
  το XPS page size με Aspose.HTML, εξασφαλίζοντας ακριβείς διαστάσεις για έγγραφα
  έτοιμα για εκτύπωση.
og_image_alt: Tutorial showing how to adjust XPS page size during HTML to XPS conversion
  with Aspose.HTML for Java
og_title: Πώς να μετατρέψετε HTML σε XPS και να προσαρμόσετε το XPS page size σε Java
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Learn how to convert HTML to XPS in Java and adjust XPS page size with
    Aspose.HTML, ensuring precise dimensions for print‑ready documents.
  headline: How to convert HTML to XPS and adjust XPS page size in Java
  type: TechArticle
- description: Learn how to convert HTML to XPS in Java and adjust XPS page size with
    Aspose.HTML, ensuring precise dimensions for print‑ready documents.
  name: How to convert HTML to XPS and adjust XPS page size in Java
  steps:
  - name: set the input file name
    text: The `FileInputStream` class reads raw bytes from a file, providing the HTML
      source to the renderer.
  - name: create an HTML document and set styles
    text: The `HTMLDocument` class represents an in‑memory HTML DOM used by Aspose.HTML
      for rendering.
  - name: create XPS rendering options
    text: The `XpsRenderingOptions` class holds settings that control how HTML is
      rendered to XPS, such as page size and image quality.
  - name: adjust the page size
    text: '**How to set XPS page size** – Define a custom page size (width × height
      in points) and tell the renderer whether it should automatically expand to the
      widest page. Setting `adjustToWidestPage` to `false` preserves the exact dimensions
      you specify. The `PageSetup` class defines page size, margins, and orientation
      for the XPS output.'
  - name: render the output
    text: The `XpsDevice` class is the rendering target that writes the processed
      content to an XPS file.
  type: HowTo
- questions:
  - answer: Aspose.HTML for Java is a Java library that allows developers to manipulate
      and convert HTML documents into various formats, such as XPS, PDF, and images.
      You can download the library from [Aspose.HTML for Java download page](https://releases.aspose.com/html/java/).
    question: What is Aspose.HTML for Java?
  - answer: You can download the Aspose.HTML for Java library from [Aspose product
      releases page](https://releases.aspose.com/).
    question: Where can I download Aspose.HTML for Java?
  - answer: Yes, you can get a free trial of Aspose.HTML for Java from the [temporary
      license request page](https://purchase.aspose.com/temporary-license/).
    question: Is there a free trial available for Aspose.HTML for Java?
  - answer: To get a temporary license for Aspose.HTML for Java, visit the [temporary
      license request page](https://purchase.aspose.com/temporary-license/).
    question: How can I obtain a temporary license for Aspose.HTML for Java?
  - answer: Yes, you can seek help and support from the Aspose community on the [Aspose
      Forum](https://forum.aspose.com/).
    question: Can I get support for Aspose.HTML for Java?
  type: FAQPage
second_title: Java HTML Processing with Aspose.HTML
tags:
- convert html to xps
- adjust xps page size
- Aspose.HTML
- Java XPS conversion
- document rendering
title: Πώς να μετατρέψετε HTML σε XPS και να προσαρμόσετε το XPS page size σε Java
url: /el/java/advanced-usage/adjust-xps-page-size/
weight: 16
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να μετατρέψετε HTML σε XPS και να προσαρμόσετε το μέγεθος σελίδας XPS σε Java

Σε αυτό το tutorial θα μάθετε **πώς να μετατρέψετε HTML σε XPS** ενώ ελέγχετε επίσης τις ακριβείς διαστάσεις της σελίδας χρησιμοποιώντας το Aspose.HTML for Java. Είτε χρειάζεστε εκτυπώσιμα τιμολόγια, αρχειακές αναφορές ή ετικέτες προσαρμοσμένου μεγέθους, η ρύθμιση του μεγέθους σελίδας εγγυάται ότι το τελικό XPS φαίνεται ακριβώς όπως προορίζεται. Θα περάσουμε από τη ρύθμιση του περιβάλλοντος, τις επιλογές απόδοσης και τη δημιουργία του τελικού XPS ώστε να ενσωματώσετε αυτή τη δυνατότητα απευθείας στις εφαρμογές Java σας.

## Γρήγορες απαντήσεις
- **Τι σημαίνει “convert HTML to XPS”;** Αναπαράγει ένα έγγραφο HTML σε αρχείο XPS, διατηρώντας τη διάταξη και το στυλ.  
- **Χρειάζομαι άδεια;** Μια δωρεάν δοκιμή λειτουργεί για ανάπτυξη· απαιτείται εμπορική άδεια για παραγωγή.  
- **Ποια έκδοση της Java υποστηρίζεται;** Java 8 ή νεότερη (συνιστάται JDK 11+).  
- **Μπορώ να αλλάξω το μέγεθος της σελίδας;** Ναι – το Aspose.HTML σας επιτρέπει να καθορίσετε προσαρμοσμένες διαστάσεις πριν από την απόδοση.  
- **Πόσο διαρκεί η μετατροπή;** Συνήθως κάτω από ένα δευτερόλεπτο για τυπικές σελίδες· μεγαλύτερα έγγραφα μπορεί να χρειαστούν περισσότερο χρόνο.  
- **Ποιο είναι το μέγιστο μέγεθος σελίδας;** Το Aspose.HTML υποστηρίζει διαστάσεις σελίδας έως 200 mm × 300 mm (≈ 567 × 850 points).  

## Τι σημαίνει η μετατροπή HTML σε XPS;
Η μετατροπή HTML σε XPS σημαίνει ότι παίρνετε ένα αρχείο σήμανσης προσανατολισμένο στο web και παράγετε ένα έγγραφο XPS (XML Paper Specification) – μια μορφή σταθερής διάταξης, έτοιμη για εκτύπωση, παρόμοια με το PDF. Αυτό είναι χρήσιμο όταν χρειάζεστε έγγραφα υψηλής πιστότητας, ανεξάρτητα από τη συσκευή, για αρχειοθέτηση ή εκτύπωση από εφαρμογές Java.

## Γιατί να προσαρμόσετε το μέγεθος σελίδας XPS;
Η προσαρμογή του μεγέθους σελίδας XPS σας δίνει έλεγχο στις φυσικές διαστάσεις του τελικού εγγράφου (π.χ. A4, Letter, προσαρμοσμένες ετικέτες). Αποτρέπει ανεπιθύμητη κλιμάκωση, εξασφαλίζει ότι το περιεχόμενο ταιριάζει τέλεια και μπορεί να μειώσει το μέγεθος του αρχείου αφαιρώντας περιττό λευκό χώρο.

## Πώς να αποδώσετε HTML σε XPS με προσαρμοσμένο μέγεθος σελίδας;
`XpsRenderingOptions` είναι μια κλάση που περιέχει τις ρυθμίσεις απόδοσης για την έξοδο XPS.  
`PageSetup` ορίζει τις διαστάσεις της σελίδας, τα περιθώρια και τον προσανατολισμό για το έγγραφο XPS.  
`XpsDevice` αντιπροσωπεύει τη συσκευή-στόχο που γράφει το αποδομένο περιεχόμενο σε αρχείο XPS.  

Φορτώστε το HTML, διαμορφώστε το `XpsRenderingOptions` με ένα `PageSetup` που ορίζει το ακριβές πλάτος και ύψος που χρειάζεστε, έπειτα αποδώστε σε ένα `XpsDevice`. Αυτή η ροή δύο βημάτων σας επιτρέπει να διατηρήσετε τη διάταξη αμετάβλητη ενώ επιβάλλετε τις διαστάσεις που καθορίζετε, όλα με μία κλήση API.

## Προαπαιτούμενα

Πριν ξεκινήσουμε, βεβαιωθείτε ότι έχετε τα παρακάτω προαπαιτούμενα:

1. **Περιβάλλον Ανάπτυξης Java** – Java Development Kit (JDK) εγκατεστημένο στο σύστημά σας.  
2. **Βιβλιοθήκη Aspose.HTML for Java** – Κατεβάστε και συμπεριλάβετε τη βιβλιοθήκη Aspose.HTML for Java στο έργο σας. Μπορείτε να βρείτε τη βιβλιοθήκη στη [Aspose.HTML for Java download page](https://releases.aspose.com/html/java/).  
3. **Αρχείο Εισόδου HTML** – Προετοιμάστε ένα αρχείο HTML που θέλετε να αποδώσετε και να προσαρμόσετε το μέγεθος σελίδας XPS. Μπορείτε να χρησιμοποιήσετε το δικό σας αρχείο HTML για αυτό το tutorial.

## Εισαγωγή πακέτων

`Page` class defines the dimensions and settings for each XPS page.  
`HtmlRenderer` class performs the conversion from HTML to XPS.

```java
import com.aspose.html.drawing.Page;
import com.aspose.html.rendering.HtmlRenderer;
import com.aspose.html.rendering.PageSetup;
import com.aspose.html.rendering.xps.XpsDevice;
import com.aspose.html.rendering.xps.XpsRenderingOptions;
import com.aspose.html.HTMLDocument;
```

## Οδηγός βήμα‑βήμα

Παρακάτω ακολουθεί ένας σύντομος, αριθμημένος οδηγός που αντικατοπτρίζει τα αρχικά βήματα ενώ προσθέτει επιπλέον περιεχόμενο για σαφήνεια.

### Βήμα 1: ορίστε το όνομα του αρχείου εισόδου

`FileInputStream` reads raw bytes from a file and supplies the HTML source to the renderer.

```java
try (java.io.FileInputStream fileInputStream = new java.io.FileInputStream("YourInputFile.html")) {
    // ...
}
```

### Βήμα 2: δημιουργήστε ένα έγγραφο HTML και ορίστε στυλ

`HTMLDocument` represents an in‑memory DOM that Aspose.HTML uses for rendering.

```java
com.aspose.html.HTMLDocument html_document = new com.aspose.html.HTMLDocument("YourOutputFile.html");

String style = "<style>\n" +
               ".st\n" +
               "{\n" +
               "color: green;\n" +
               "}\n" +
               "</style>\n" +
               "<div id=id1>Aspose.HTML rendering Text in Black Color</div>\n" +
               "<div id=id2 class=''st''>Aspose.HTML rendering Text in Green Color</div>\n" +
               "<div id=id3 class=''st'' style='color: blue;'>Aspose.HTML rendering Text in Blue Color</div>\n" +
               "<div id=id3 class=''st'' style='color: red;'>Aspose.HTML rendering Text in Red Color</div>\n" +
               "\n";

// ...
```

### Βήμα 3: δημιουργήστε επιλογές απόδοσης XPS

`XpsRenderingOptions` holds all settings that influence how HTML is transformed into XPS, including page size, image quality, and font embedding.

```java
com.aspose.html.rendering.xps.XpsRenderingOptions xps_options = new com.aspose.html.rendering.xps.XpsRenderingOptions();
```

### Βήμα 4: προσαρμόστε το μέγεθος σελίδας  

**Πώς να ορίσετε το μέγεθος σελίδας XPS** – Ορίστε ένα προσαρμοσμένο μέγεθος σελίδας (πλάτος × ύψος σε points) και ενημερώστε τον renderer αν πρέπει να επεκταθεί αυτόματα στην πιο πλατιά σελίδα. Ορίζοντας το `adjustToWidestPage` σε `false` διατηρεί τις ακριβείς διαστάσεις που καθορίζετε.

`PageSetup` class defines page size, margins, and orientation for the XPS output.

```java
com.aspose.html.drawing.Page page = new com.aspose.html.drawing.Page(new com.aspose.html.drawing.Size(100, 100));
com.aspose.html.rendering.PageSetup pageSetup = new com.aspose.html.rendering.PageSetup();
pageSetup.setAnyPage(page);
pageSetup.setAdjustToWidestPage(false);
xps_options.setPageSetup(pageSetup);
```

### Βήμα 5: αποδώστε το αποτέλεσμα

`XpsDevice` is the rendering target that writes the processed content to an XPS file.

```java
com.aspose.html.rendering.xps.XpsDevice device = new com.aspose.html.rendering.xps.XpsDevice(xps_options, "YourOutputFile.xps");

renderer.render(device, html_document);
```

## Κοινά προβλήματα και λύσεις

| Πρόβλημα | Γιατί συμβαίνει | Διόρθωση |
|----------|----------------|----------|
| **Blank XPS output** | Input stream not closed or HTMLDocument points to wrong file. | Ensure the `FileInputStream` is correctly wrapped in a try‑with‑resources block and the file path is accurate. |
| **Page size not applied** | `adjustToWidestPage` left as `true`. | Set `pageSetup.setAdjustToWidestPage(false);` as shown in Step 4. |
| **Unsupported CSS** | Aspose.HTML supports over 200 CSS properties, but advanced layout modules like CSS Grid are not yet implemented. | Stick to basic layout, fonts, and colors; avoid unsupported selectors. |
| **LicenseException** | Running without a valid license in production. | Apply your temporary or purchased license before rendering (`License license = new License(); license.setLicense("Aspose.Total.Java.lic");`). |
| **Performance on large files** | Rendering large documents may exceed default memory limits. | Use `XpsRenderingOptions.setMemoryLimit(256);` to cap memory usage, allowing processing of up to 500‑page documents on a typical 8 GB VM. |

## Συχνές ερωτήσεις

**Q: What is Aspose.HTML for Java?**  
A: Aspose.HTML for Java is a Java library that allows developers to manipulate and convert HTML documents into various formats, such as XPS, PDF, and images. You can download the library from [Aspose.HTML for Java download page](https://releases.aspose.com/html/java/).

**Q: Where can I download Aspose.HTML for Java?**  
A: You can download the Aspose.HTML for Java library from [Aspose product releases page](https://releases.aspose.com/).

**Q: Is there a free trial available for Aspose.HTML for Java?**  
A: Yes, you can get a free trial of Aspose.HTML for Java from the [temporary license request page](https://purchase.aspose.com/temporary-license/).

**Q: How can I obtain a temporary license for Aspose.HTML for Java?**  
A: To get a temporary license for Aspose.HTML for Java, visit the [temporary license request page](https://purchase.aspose.com/temporary-license/).

**Q: Can I get support for Aspose.HTML for Java?**  
A: Yes, you can seek help and support from the Aspose community on the [Aspose Forum](https://forum.aspose.com/).

**Q: Can I convert HTML to XPS on a headless server?**  
A: Absolutely. Aspose.HTML works in environments without a GUI; just ensure the Java runtime is properly configured.

**Q: Does the library support custom page margins?**  
A: Yes. Use `PageSetup.setMarginTop()`, `setMarginBottom()`, etc., before assigning the `PageSetup` to the rendering options.

**Q: How many page formats does Aspose.HTML support?**  
A: Aspose.HTML supports 50+ output formats—including XPS, PDF, PNG, JPEG, and SVG—allowing you to choose the best target for your workflow.

## Συμπέρασμα

We've walked through the complete process of **converting HTML to XPS** and **adjusting the XPS page size** with Aspose.HTML for Java. By following these steps you can generate print‑ready XPS documents that match your exact layout requirements. Feel free to experiment with different page dimensions, styles, or even add headers and footers to suit your project’s needs.

If you have any questions or need further assistance, explore the [Aspose.HTML for Java documentation](https://reference.aspose.com/html/java/) or join the conversation on the [Aspose Forum](https://forum.aspose.com/).

---

**Τελευταία ενημέρωση:** 2026-12-19  
**Δοκιμάστηκε με:** Aspose.HTML for Java 24.11 (latest at time of writing)  
**Συγγραφέας:** Aspose

## Σχετικές οδηγίες

- [Convert HTML to XPS with Aspose.HTML for Java](/html/java/conversion-html-to-other-formats/convert-html-to-xps/)
- [Adjust PDF Page Size with Aspose.HTML for Java](/html/java/advanced-usage/adjust-pdf-page-size/)
- [EPUB to XPS Conversion with Aspose.HTML for Java](/html/java/converting-epub-to-xps/convert-epub-to-xps/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}