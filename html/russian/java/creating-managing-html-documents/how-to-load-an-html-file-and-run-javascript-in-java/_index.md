---
category: general
date: 2026-12-19
description: Узнайте, как загрузить HTML‑файл и выполнить JavaScript в Java, запуская
  код после готовности страницы с помощью простой задержки.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: ru
lastmod: 2026-12-19
og_description: Загрузите HTML‑файл и выполните JavaScript в Java с помощью этого
  руководства. Выполняйте код после загрузки страницы, используя HtmlUnit и setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: Загрузите HTML‑файл и выполните JavaScript в Java – пошаговое руководство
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
title: Как загрузить HTML‑файл и выполнить JavaScript в Java
url: /ru/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как загрузить HTML‑файл и выполнить JavaScript в Java

Если вам нужно **загрузить HTML‑файл** и выполнить скрипт после завершения загрузки страницы, это руководство покажет, как сделать это в Java. Вы увидите полностью готовый пример, который загружает локальный HTML‑документ, планирует выполнение фрагмента JavaScript и выводит подтверждение после выполнения скрипта.

Выполнение кода после загрузки страницы — распространённая задача, когда вы встраиваете безголовый браузер или собираете динамический контент. В следующих шагах мы также рассмотрим, как **выполнять код после рендеринга страницы**, как **выполнять при готовности документа**, и как **запускать JavaScript в Java** с настраиваемой техникой **задержки выполнения скрипта в Java**.

## Что вы достигнете

- Загрузить локальный HTML‑файл с помощью библиотеки HtmlUnit.
- Использовать `setTimeout` для **задержки выполнения скрипта в Java**, пока DOM не будет готов.
- Вывести сообщение из блока JavaScript в консоль Java.
- Понять альтернативные подходы и распространённые подводные камни.

## Предварительные требования

- Установлен JDK 17 или новее.
- Базовые знания Java и Maven (или Gradle) для управления зависимостями.
- Простой HTML‑файл с именем `dynamic.html`, размещённый в папке, к которой вы можете обратиться (например, `src/main/resources`).

---

## Шаг 1: Добавьте HtmlUnit в ваш проект

HtmlUnit предоставляет безголовый браузер с полной поддержкой JavaScript. Добавьте следующую зависимость Maven (или эквивалентную запись Gradle) в ваш проект:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Pro tip:** Используйте последнюю стабильную версию HtmlUnit, чтобы получить преимущества от исправлений безопасности и улучшенной поддержки JavaScript.

## Шаг 2: Загрузите HTML‑файл

Создайте Java‑класс с методом `main`. Первый шаг — **загрузить HTML‑файл** в объект `HtmlPage`. HtmlUnit рассматривает файл как обычную веб‑страницу, поэтому все скрипты внутри него доступны для выполнения.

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

`WebClient` работает как браузер, а `getPage` **загружает HTML‑файл**, автоматически разбирая DOM.

## Шаг 3: Запланируйте выполнение скрипта после готовности страницы

Чтобы **выполнять код после загрузки страницы**, мы используем функцию `window.setTimeout` браузера. Это имитирует классический шаблон «выполнить, когда документ готов», используемый в веб‑разработке.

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

**Почему использовать `setTimeout`?**  
`setTimeout` с задержкой `0` помещает обратный вызов в конец очереди событий JavaScript, гарантируя, что DOM полностью построен. Это самый надёжный способ **выполнить, когда документ готов** в безголовой среде.

## Шаг 4: Захватите результат в Java

HtmlUnit перенаправляет вызовы `alert` в Java‑объект `AlertHandler`. Установив пользовательский обработчик, вы можете захватить сообщение, выведенное из блока JavaScript.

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

При запуске программы вы должны увидеть:

```
Alert from JavaScript: JavaScript has finished.
```

Сообщение в консоли подтверждает, что шаг **запуск JavaScript в Java** выполнен успешно, и скрипт был выполнен **после загрузки страницы**.

## Альтернатива: Использование JavaFX WebView для скриптов с пользовательским интерфейсом

Если вам нужен графический браузер вместо безголового, `WebView` из JavaFX также поддерживает обратные вызовы `setOnSucceeded`, позволяющие **выполнять код после рендеринга страницы**. Принцип тот же — слушать событие `Worker.State.SUCCEEDED` и затем внедрять JavaScript с помощью `engine.executeScript(...)`.

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

Этот подход полезен, когда требуется визуальная проверка или взаимодействие с пользователем.

## Пограничные случаи и распространённые подводные камни

| Ситуация | На что обратить внимание | Рекомендуемое решение |
|-----------|-------------------|-----------------|
| **JavaScript отключён** | По умолчанию HtmlUnit включает JavaScript, но пользовательский `WebClient` может его отключить. | Убедитесь, что `webClient.getOptions().setJavaScriptEnabled(true);` |
| **Большие задержки скриптов** | Использование большой задержки (например, `setTimeout(..., 5000)`) может сделать тесты нестабильными. | Сведите задержку к минимуму; полагайтесь на `waitForBackgroundJavaScript` для синхронизации. |
| **Файл не найден** | Относительные пути могут различаться между IDE и командной строкой. | Используйте `File.toURI().toURL()` как показано, чтобы получить абсолютный URL `file:`. |
| **Подавление alert** | HtmlUnit может поглощать alert, если обработчик не установлен. | Зарегистрируйте `AlertHandler` перед загрузкой страницы. |

## Полный, исполняемый пример

Ниже приведён полный Java‑класс, который вы можете скопировать в Maven‑проект. Он включает все импорты, примечание о зависимости HtmlUnit и описанные выше шаги.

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


## Что вы изучите дальше?

Следующие руководства охватывают тесно связанные темы, опираясь на техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, чтобы помочь вам освоить дополнительные возможности API и изучить альтернативные подходы к реализации в ваших проектах.

- [Выполнение JavaScript в Java – Запуск JS из HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Выполнение JavaScript в Java и обновление HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Отображение HTML в Java – Полное руководство по ожиданию загрузки страницы и использованию Query Selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}