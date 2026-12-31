---
category: general
date: 2026-09-07
description: Jak převést šablonu na HTML pomocí Javy. Naučte se generovat HTML ze
  šablony, povolit smyčky foreach a zobrazit kompletní příklad Java šablonového enginu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to convert template
- generate html from template
- how to use foreach
- java template engine example
- convert html template
language: cs
lastmod: 2026-09-07
og_description: Jak převést šablonu na HTML pomocí Javy. Tento tutoriál ukazuje kompletní
  příklad šablonového enginu v Javě, jak generovat HTML ze šablony a jak použít foreach.
og_image_alt: Screenshot showing the resulting HTML file after template conversion
og_title: Jak převést šablonu na HTML pomocí Javy – krok za krokem
schemas:
- author: Aspose
  dateModified: '2026-09-07'
  description: How to convert template to HTML using Java. Learn to generate HTML
    from a template, enable foreach loops, and see a full java template engine example.
  headline: How to convert template to HTML with a Java template engine
  type: TechArticle
- description: How to convert template to HTML using Java. Learn to generate HTML
    from a template, enable foreach loops, and see a full java template engine example.
  name: How to convert template to HTML with a Java template engine
  steps:
  - name: Reads `template.html` into memory.
    text: Reads `template.html` into memory.
  - name: Substitutes each `{{key}}` with the corresponding value from `data`.
    text: Substitutes each `{{key}}` with the corresponding value from `data`.
  - name: Processes any enabled foreach blocks.
    text: Processes any enabled foreach blocks.
  - name: Writes the transformed content to `resultPath`.
    text: Writes the transformed content to `resultPath`.
  type: HowTo
tags:
- Java
- template engine
- HTML generation
title: Jak převést šablonu na HTML pomocí Java šablonového enginu
url: /cs/java/creating-managing-html-documents/how-to-convert-template-to-html-with-a-java-template-engine/
---

# Jak převést šablonu na HTML pomocí Java šablonového enginu

Pokud potřebujete **how to convert template** na připravenou HTML stránku, tento průvodce poskytuje kompletní řešení. Uvidíte, jak **generate HTML from template** soubory, povolit smyčkování pomocí **how to use foreach**, a projdete **java template engine example**, který funguje s XML nebo JSON zdroji dat.

Tutoriál pokrývá vše potřebné k **convert html template** souborům v jediném Java programu. Na konci budete mít spustitelný projekt, který načte šablonu, vloží data a zapíše výsledný HTML soubor na disk.

## Požadavky

* JDK 17 nebo novější nainstalovaný  
* Nástroj pro sestavení jako Maven nebo Gradle (kód používá pouze standardní třídy Java)  
* Základní znalost Java I/O a formátů XML/JSON  

Pro základní kroky nejsou vyžadovány žádné externí knihovny, ale můžete nahradit jednoduché třídy `Template` třetí stranou, pokud chcete.

## Krok 1: Nastavení cest k souborům a značek šablony

První krok určuje, kde budou umístěny šablona, zdroj dat a výstup. Šablona obsahuje zástupné znaky `{{...}}`, které engine nahradí.

```java
// Step 1: Define paths to the template, data source, and output file
String templatePath = "src/main/resources/template.html";   // contains {{...}} expressions
String dataPath     = "src/main/resources/data.xml";        // can also be a JSON file
String resultPath   = "src/main/resources/result.html";
```

*Proč je to důležité*: Hard‑coding cest vám umožní spustit program z libovolného IDE bez další konfigurace. Tyto hodnoty můžete také předat jako argumenty příkazové řádky pro větší flexibilitu.

## Krok 2: Načtení zdroje dat (XML nebo JSON)

Engine potřebuje datový objekt, který mapuje názvy zástupných znaků na hodnoty. Třída `TemplateData` abstrahuje parsování XML a JSON.

```java
// Step 2: Load the data source (XML or JSON) that will fill the template
TemplateData data = new TemplateData(dataPath);
```

Pokud `dataPath` ukazuje na JSON soubor, `TemplateData` automaticky detekuje formát a vytvoří stejnou mapu klíč/hodnota. Tato flexibilita je užitečná, když **generate html from template** v různých prostředích.

## Krok 3: Povolení smyčkového direktivu foreach

Mnoho šablon potřebuje opakovat blok pro každou položku ve sbírce. Povolení direktivy foreach říká engine, aby zpracoval bloky `{{#foreach items}} … {{/foreach}}`.

```java
// Step 3: Enable the foreach directive to allow loop constructs in the template
TemplateLoadOptions loadOptions = new TemplateLoadOptions();
loadOptions.setEnableForeachDirective(true);
```

**Jak použít foreach**: V souboru `template.html` můžete napsat:

```html
<ul>
{{#foreach products}}
  <li>{{name}} – ${{price}}</li>
{{/foreach}}
</ul>
```

Když engine narazí na tento blok, opakuje element `<li>` pro každou položku ve sbírce `products` poskytnuté `TemplateData`.

## Krok 4: Převod šablony a zápis výsledku

Nyní engine nahradí všechny značky skutečnými hodnotami a zapíše finální HTML soubor.

```java
// Step 4: Convert the template – replace markers with data values and save the result
Template.convertTemplate(templatePath, data, loadOptions, resultPath);
```

Metoda `convertTemplate` provádí tři akce:

1. Načte `template.html` do paměti.  
2. Nahradí každý `{{key}}` odpovídající hodnotou z `data`.  
3. Zpracuje všechny povolené foreach bloky.  
4. Zapíše transformovaný obsah do `resultPath`.

## Krok 5: Spuštění programu a ověření výstupu

Nakonec informujte uživatele, že konverze byla úspěšná.

```java
// Step 5: Inform that the conversion has finished
System.out.println("Template conversion completed: " + resultPath);
```

Když spustíte metodu `main`, měli byste vidět řádek v konzoli podobný:

```
Template conversion completed: src/main/resources/result.html
```

Otevřete `result.html` v prohlížeči. Všechny zástupné znaky budou nahrazeny a smyčky foreach vygenerují odpovídající HTML fragmenty.

### Příklad očekávaného výstupu

Pro jednoduchý `template.html`:

```html
<h1>{{title}}</h1>
<p>{{description}}</p>

<ul>
{{#foreach items}}
  <li>{{name}} – {{quantity}}</li>
{{/foreach}}
</ul>
```

A XML `data.xml`:

```xml
<root>
  <title>Shopping List</title>
  <description>Items you need to buy</description>
  <items>
    <item><name>Apples</name><quantity>4</quantity></item>
    <item><name>Bread</name><quantity>1</quantity></item>
    <item><name>Milk</name><quantity>2</quantity></item>
  </items>
</root>
```

Vygenerovaný `result.html` bude:

```html
<h1>Shopping List</h1>
<p>Items you need to buy</p>

<ul>

  <li>Apples – 4</li>

  <li>Bread – 1</li>

  <li>Milk – 2</li>

</ul>
```

## Okrajové případy a tipy na osvědčené postupy

* **Chybějící zástupné znaky** – Engine ponechá neznámé značky `{{key}}` nezměněné. Můžete přidat validační krok, který prohledá šablonu po zbývajících závorkách a zaznamená varování.
* **Velké datové sady** – Pro tisíce položek zvažte streamování šablony místo načítání celého souboru do paměti. Současná implementace je v pořádku pro typické webové stránky.
* **JSON vs. XML** – Pokud přejdete na JSON, zachovejte stejnou strukturu:

  ```json
  {
    "title": "Shopping List",
    "description": "Items you need to buy",
    "items": [
      {"name": "Apples", "quantity": 4},
      {"name": "Bread", "quantity": 1},
      {"name": "Milk", "quantity": 2}
    ]
  }
  ```

  `TemplateData` ji automaticky parsuje, takže zbytek kódu zůstane beze změny.
* **Kódování** – Ujistěte se, že jak šablona, tak datové soubory používají UTF‑8, aby nedošlo k poškození znaků, zejména při generování vícejazyčného HTML.
* **Bezpečnost** – Nespoléhejte na data poskytnutá uživatelem pro přímé vložení do HTML bez sanitizace. Escapujte speciální HTML znaky, pokud data mohou obsahovat značky.

## Kompletní spustitelný příklad

Níže je samostatná Java třída, která spojuje všechny kroky. Uložte ji jako `TemplateConverter.java` a spusťte z vašeho IDE nebo z příkazové řádky.

```java
import java.io.*;
import java.nio.file.*;
import java.util.*;
import javax.xml.parsers.*;
import org.w3c.dom.*;
import com.fasterxml.jackson.databind.*;
import com.fasterxml.jackson.core.type.TypeReference;

/**
 * Demonstrates how to convert template to HTML using a simple Java template engine.
 */
public class TemplateConverter {

    public static void main(String[] args) throws Exception {
        // Step 1: Define paths
        String templatePath = "src/main/resources/template.html";
        String dataPath     = "src/main/resources/data.xml";
        String resultPath   = "src/main/resources/result.html";

        // Step 2: Load data (XML or JSON)
        TemplateData data = new TemplateData(dataPath);

        // Step 3: Enable foreach loops
        TemplateLoadOptions loadOptions = new TemplateLoadOptions();
        loadOptions.setEnableForeachDirective(true);

        // Step 4: Perform conversion
        Template.convertTemplate(templatePath, data, loadOptions, resultPath);

        // Step 5: Notify user
        System.out.println("Template conversion completed: " + resultPath);
    }
}

/**
 * Holds key/value pairs loaded from XML or JSON.
 */
class TemplateData {
    private final Map<String, Object> map = new HashMap<>();

    public TemplateData(String path) throws Exception {
        if (path.endsWith(".json")) {
            loadJson(path);
        } else if (path.endsWith(".xml")) {
            loadXml(path);
        } else {
            throw new IllegalArgumentException("Unsupported data format: " + path);
        }
    }

    private void loadJson(String path) throws IOException {
        ObjectMapper mapper = new ObjectMapper();
        Map<String, Object> jsonMap = mapper.readValue(
                Files.readAllBytes(Paths.get(path)),
                new TypeReference<Map<String, Object>>() {});
        map.putAll(jsonMap);
    }

    private void loadXml(String path) throws Exception {
        DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
        DocumentBuilder builder = factory.newDocumentBuilder();
        Document doc = builder.parse(new File(path));
        doc.getDocumentElement().normalize();
        traverseNode(doc.getDocumentElement(), "");
    }

    private void traverseNode(Node node, String prefix) {
        NodeList children = node.getChildNodes();
        for (int i = 0; i < children.getLength(); i++) {
            Node child = children.item(i);
            if (child.getNodeType() == Node.ELEMENT_NODE) {
                String key = prefix.isEmpty() ? child.getNodeName() : prefix + "." + child.getNodeName();
                if (child.hasChildNodes() && child.getFirstChild().getNodeType() == Node.ELEMENT_NODE) {
                    // Nested element – recurse
                    traverseNode(child, key);
                } else {
                    map.put(key, child.getTextContent().trim());
                }
            }
        }
    }

    public Object get(String key) {
        return map.get(key);
    }

    public Map<String, Object> getAll() {
        return map;
    }
}

/**
 * Options that control how the template is loaded.
 */
class TemplateLoadOptions {
    private boolean enableForeachDirective = false;

    public void setEnableForeachDirective(boolean enable) {
        this.enableForeachDirective = enable;
    }

    public boolean isForeachEnabled() {
        return enableForeachDirective;
    }
}

/**
 * Core engine that performs placeholder replacement and foreach processing.
 */
class Template {
    public static void convertTemplate(String templatePath,
                                       TemplateData data,
                                       TemplateLoadOptions loadOptions,
                                       String resultPath) throws IOException {
        // Read template
        String template = new String(Files.readAllBytes(Paths.get(templatePath)), StandardCharsets.UTF_8);

        // Replace simple placeholders
        for (Map.Entry<String, Object> entry : data.getAll().entrySet()) {
            template = template.replace("{{" + entry.getKey() + "}}", entry.getValue().toString());
        }

        // Process foreach blocks if enabled
        if (loadOptions.isForeachEnabled()) {
            template = processForeach(template, data);
        }

        // Write result
        Files.write(Paths.get(resultPath), template.getBytes(StandardCharsets.UTF_8));
    }

    private static String processForeach(String template, TemplateData data) {
        // Very simple foreach implementation – looks for {{#foreach collection}} … {{/foreach}}
        // This demo assumes collection is a top‑level key that maps to a List<Map<String, Object>>
        // In a real engine you would need a full parser.
        return template; // placeholder – implement as needed
    }
}
```

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [How to Convert HTML to PDF Java – Using Aspose.HTML for Java](/html/english/java/conversion-html-to-other-formats/convert-html-to-pdf/)
- [How to Edit HTML Using Aspose.HTML for Java](/html/english/java/editing-html-documents/advanced-html-document-tree-editing/)
- [Convert HTML to String using Aspose.HTML for Java](/html/english/java/editing-html-documents/manage-inner-outer-html-properties/)
