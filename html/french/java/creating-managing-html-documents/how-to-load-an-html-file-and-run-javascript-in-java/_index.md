---
category: general
date: 2026-12-19
description: Apprenez à charger un fichier HTML et à exécuter du JavaScript en Java,
  en exécutant du code après que la page soit prête avec un simple délai.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: fr
lastmod: 2026-12-19
og_description: Chargez un fichier HTML et exécutez du JavaScript en Java avec ce
  guide. Exécutez du code après le chargement de la page en utilisant HtmlUnit et
  setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Charger un fichier HTML et exécuter du JavaScript en Java – guide étape
  par étape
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
title: Comment charger un fichier HTML et exécuter du JavaScript en Java
url: /fr/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment charger un fichier HTML et exécuter du JavaScript en Java

Si vous devez **charger un fichier HTML** et exécuter un script après le chargement complet de la page, ce guide vous montre exactement comment le faire en Java. Vous verrez un exemple complet et exécutable qui charge un document HTML local, planifie un extrait JavaScript et affiche une confirmation une fois le script exécuté.

Exécuter du code après le chargement d’une page est une exigence courante lorsque vous intégrez un navigateur sans tête ou que vous devez extraire du contenu dynamique. Dans les étapes ci‑dessous, nous couvrons également comment **exécuter du code après le rendu de la page**, comment **exécuter lorsque le document est prêt**, et comment **exécuter du JavaScript en Java** avec une technique configurable de **retard d’exécution du script Java**.

## Ce que vous allez réaliser

- Charger un fichier HTML local en utilisant la bibliothèque HtmlUnit.
- Utiliser `setTimeout` pour **retarder l'exécution du script Java** jusqu'à ce que le DOM soit prêt.
- Imprimer un message du bloc JavaScript dans la console Java.
- Comprendre les approches alternatives et les pièges courants.

## Prérequis

- JDK 17 ou version supérieure installé.
- Connaissances de base en Java et Maven (ou Gradle) pour la gestion des dépendances.
- Un fichier HTML simple nommé `dynamic.html` placé dans un dossier que vous pouvez référencer (par ex., `src/main/resources`).

---

## Étape 1 : Ajouter HtmlUnit à votre projet

HtmlUnit fournit un navigateur sans tête qui prend pleinement en charge JavaScript. Ajoutez la dépendance Maven suivante (ou l’équivalent Gradle) à votre projet :

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Astuce :** Utilisez la dernière version stable d’HtmlUnit pour bénéficier des correctifs de sécurité et d’une prise en charge améliorée de JavaScript.

## Étape 2 : Charger le fichier HTML

Créez une classe Java avec une méthode `main`. La première étape consiste à **charger le fichier HTML** dans un objet `HtmlPage`. HtmlUnit traite le fichier comme une page web ordinaire, de sorte que tous les scripts qu’il contient sont disponibles pour l’exécution.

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

Le `WebClient` agit comme un navigateur, et `getPage` **charge le fichier HTML** tout en analysant automatiquement le DOM.

## Étape 3 : Planifier un script à exécuter après que la page soit prête

Pour **exécuter du code après le chargement de la page**, nous utilisons la fonction `window.setTimeout` du navigateur. Cela imite le modèle classique « exécuter lorsque le document est prêt » utilisé en développement web.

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

**Pourquoi utiliser `setTimeout` ?**  
`setTimeout` avec un délai de `0` place le rappel à la fin de la file d’attente des événements JavaScript, garantissant que le DOM est entièrement construit. C’est la méthode la plus fiable pour **exécuter lorsque le document est prêt** dans un environnement sans tête.

## Étape 4 : Capturer le résultat en Java

HtmlUnit transmet les appels `alert` à un `AlertHandler` Java. En installant un gestionnaire personnalisé, vous pouvez capturer le message affiché depuis le bloc JavaScript.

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

Lorsque vous exécutez le programme, vous devriez voir :

```
Alert from JavaScript: JavaScript has finished.
```

Le message de la console confirme que l’étape **exécuter du JavaScript en Java** a réussi, et que le script a été exécuté **après que la page** ait fini de charger.

## Alternative : Utiliser JavaFX WebView pour des scripts basés sur l’UI

Si vous avez besoin d’un navigateur graphique au lieu d’un sans tête, le `WebView` de JavaFX prend également en charge les rappels `setOnSucceeded` qui vous permettent de **exécuter du code après le rendu de la page**. Le principe est le même — écoutez l’événement `Worker.State.SUCCEEDED` puis injectez du JavaScript avec `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

Cette approche est utile lorsque vous avez besoin d’une vérification visuelle ou d’une interaction utilisateur.

## Cas limites et pièges courants

| Situation | À surveiller | Correction recommandée |
|-----------|--------------|------------------------|
| **JavaScript disabled** | HtmlUnit active par défaut le JavaScript, mais un `WebClient` personnalisé peut le désactiver. | Assurez‑vous que `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Large script delays** | Utiliser un délai important (par ex., `setTimeout(..., 5000)`) peut rendre les tests instables. | Gardez le délai minimal ; reposez‑vous sur `waitForBackgroundJavaScript` pour synchroniser. |
| **File not found** | Les chemins relatifs peuvent différer entre l’IDE et la ligne de commande. | Utilisez `File.toURI().toURL()` comme indiqué pour générer une URL `file:` absolue. |
| **Alert suppression** | HtmlUnit peut ignorer les alertes si aucun gestionnaire n’est défini. | Enregistrez un `AlertHandler` avant de charger la page. |

## Exemple complet et exécutable

Voici la classe Java complète que vous pouvez copier dans un projet Maven. Elle inclut tous les imports, la note de dépendance HtmlUnit, et les étapes décrites ci‑dessus.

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


## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités d’API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Exécuter JavaScript en Java – Exécuter du JS depuis HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async : Exécuter JavaScript en Java et mettre à jour le HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Rendre le HTML en Java – Guide complet pour attendre le chargement de la page & le sélecteur de requête](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}