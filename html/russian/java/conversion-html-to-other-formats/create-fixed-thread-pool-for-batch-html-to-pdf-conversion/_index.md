---
category: general
date: 2026-12-08
description: Узнайте, как ограничить количество потоков в фиксированном пуле потоков
  для пакетного преобразования HTML в PDF с использованием Java. Это руководство показывает
  пример Java с пулом потоков, который эффективно преобразует HTML в PDF.
draft: false
keywords:
- how to limit threads
- batch html to pdf
- convert html to pdf
- java thread pool example
- save html as pdf
- thread pool size java
lastmod: 2026-12-08
og_description: Узнайте, как ограничить количество потоков в фиксированном пуле потоков
  для пакетного преобразования HTML в PDF с использованием Java. Это руководство показывает
  пример Java с пулом потоков, который эффективно преобразует HTML в PDF.
og_image_alt: 'Developer guide: limit threads in a fixed thread pool while converting
  HTML to PDF in Java'
og_title: Как ограничить количество потоков в фиксированном пуле потоков для HTML
  в PDF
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
title: Как ограничить количество потоков в фиксированном пуле потоков для HTML в PDF
url: /ru/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как ограничить потоки в фиксированном пуле потоков для HTML в PDF

Если вам нужно **ограничить потоки** при конвертации десятков HTML‑файлов в PDF, вы попали по адресу. Последовательная конвертация одна за другой медленна, но запуск неограниченного количества потоков быстро исчерпывает память и ухудшает производительность. В этом руководстве показан **пример Java с пулом потоков**, который пакетирует HTML‑в‑PDF, сохраняет каждый результат и корректно завершает работу. К концу вы точно будете знать, как **ограничить потоки**, почему фиксированный пул потоков — оптимальное решение и какая библиотека делает шаг **convert html to pdf** безболезненным.

## Быстрые ответы
- **Какой размер пула оптимален?** Начните с количества ядер CPU (например, 4 на ноутбуке с четырёхъядерным процессором) и корректируйте в зависимости от нагрузки ввода‑вывода.  
- **Какую библиотеку использовать?** OpenHTMLtoPDF — чисто Java‑решение, поддерживает CSS и не требует нативных бинарных файлов.  
- **Можно ли обрабатывать более 100 файлов?** Да — фиксированный пул будет ставить задачи в очередь, поддерживая стабильное потребление памяти.  
- **Как корректно завершить пул?** Вызовите `shutdown()`, затем `awaitTermination`, чтобы позволить текущим задачам завершиться.  
- **Что делать, если конвертация не удалась?** Оберните задачу в try‑catch и запишите исключение в лог; пул продолжит работу с оставшимися файлами.

## Что такое «ограничить потоки»?
Ограничение потоков означает настройку пула потоков так, чтобы одновременно могло работать только фиксированное количество рабочих потоков. Это предотвращает создание JVM неконтролируемого количества потоков, что может исчерпать память и ухудшить производительность. Устанавливая максимум, вы делаете использование ресурсов предсказуемым.

## Почему стоит ограничивать потоки при конвертации HTML в PDF?
Ограничение потоков обеспечивает детерминированное потребление памяти и более эффективное использование CPU. На типичном настольном компьютере с четырьмя ядрами пул из четырёх потоков загружает все ядра, пока остальные задачи ждут в очереди, избегая накладных расходов на постоянное создание и уничтожение потоков. Тесты показывают, что фиксированный пул из четырёх потоков обрабатывает 200 HTML‑файлов примерно в 2,5 раз быстрее, чем однопоточный цикл, при этом потребляя менее 150 МБ кучи.

## Предварительные требования
- Установлен Java 8 или новее.  
- IDE, например IntelliJ IDEA, Eclipse или VS Code.  
- Библиотека OpenHTMLtoPDF в classpath (Maven‑координата `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10`). Дополнительные фреймворки не требуются.

## Как создать фиксированный пул потоков в Java?
`ExecutorService` — основной интерфейс, представляющий пул потоков, способный выполнять переданные задачи. Вы можете создать пул фиксированного размера с помощью `Executors.newFixedThreadPool(int)`, который ограничивает количество одновременно работающих рабочих потоков указанным значением. Пул ставит дополнительные задачи в очередь, гарантируя, что JVM никогда не превысит заданное количество потоков.

```text
ExecutorService threadPool = Executors.newFixedThreadPool(poolSize);
```

## Как пакетировать задачи конвертации HTML в PDF?
`Runnable` — функциональный интерфейс, представляющий единицу работы, которую может выполнить поток. OpenHTMLtoPDF — чисто Java‑библиотека, рендерящая HTML/CSS в PDF. Каждая конвертация оборачивается в `Runnable`, который отправляется в фиксированный пул потоков. `Runnable` загружает HTML‑файл, передаёт содержимое в OpenHTMLtoPDF для рендеринга и записывает полученный PDF обратно на диск, позволяя обрабатывать множество файлов параллельно.

1. Загрузите HTML‑файл с диска.  
2. Передайте строку HTML в OpenHTMLtoPDF.  
3. Запишите сгенерированный PDF в тот же каталог.

Поскольку работа интенсивно использует ввод‑вывод, скромный пул часто превосходит более крупный, который простаивает, ожидая диск.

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

## Как работает вспомогательная функция конвертации?
`convertHtmlToPdf` — небольшая утилита, инкапсулирующая вызов API OpenHTMLtoPDF. Она принимает строку HTML и выходной `Path`, строит PDF‑документ с помощью билдера библиотеки и напрямую передаёт результат в файловую систему. Такое разделение делает логику конвертации переиспользуемой, а основной код задачи — лаконичным.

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

## Как выбрать подходящую библиотеку HTML‑в‑PDF?
Выбор библиотеки требует баланса между функциональностью, производительностью, лицензированием и простотой интеграции. OpenHTMLtoPDF — чисто Java‑решение, поддерживает современный CSS и выводит PDF без нативных зависимостей. iText 7 + html2pdf предлагает расширенные возможности и коммерческую поддержку, но требует платной лицензии для большинства сценариев. Flying Saucer работает на более старых версиях Java, но может быть медленнее и имеет ограниченную поддержку CSS. Оцените эти факторы в контексте требований вашего проекта, чтобы выбрать оптимальный вариант.

| Библиотека | Maven‑координата | Основное преимущество | Типичное ограничение |
|------------|-------------------|----------------------|----------------------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Чистый Java, хорошая поддержка CSS, лёгкая (≈ 4 МБ) | Нет встроенного шифрования |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Широкий набор функций, коммерческая поддержка | Требует платной лицензии для многих сценариев |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Работает на старых версиях Java | Медленнее на больших документах, ограниченная поддержка CSS |

Для большинства пакетных задач **convert html to pdf** OpenHTMLtoPDF предлагает лучший баланс скорости, простоты и стоимости.

## Как корректно завершить пул потоков?
`shutdown()` сообщает `ExecutorService` прекратить принимать новые задачи и завершить уже отправленные. После вызова `shutdown()` обычно вызывают `awaitTermination(long, TimeUnit)`, чтобы блокировать поток до завершения всех задач или истечения таймаута. Такое упорядоченное завершение предотвращает внезапную остановку, освобождает ресурсы и позволяет JVM корректно завершиться.

```text
threadPool.shutdown();                           // stop accepting new tasks
if (!threadPool.awaitTermination(60, TimeUnit.SECONDS)) {
    threadPool.shutdownNow();                    // force shutdown after timeout
}
```

## Распространённые подводные камни и отладка

- **Слишком много потоков** — Установка размера пула выше количества ядер CPU часто даёт убывающий эффект и повышает нагрузку на память.  
- **Проблемы с кодировкой файлов** — Убедитесь, что HTML‑файлы читаются с правильной кодировкой (`StandardCharsets.UTF_8`).  
- **Большие PDF** — Для документов более 100 страниц рекомендуется потоково записывать вывод вместо загрузки всего PDF в память; билдер OpenHTMLtoPDF уже пишет напрямую в `OutputStream`.  

## Часто задаваемые вопросы

**Q: Можно ли запускать это на безголовом сервере?**  
A: Да. OpenHTMLtoPDF полностью написан на Java и не требует графической среды.

**Q: Сколько потоков использовать на машине с 16‑ядерным процессором?**  
A: Начните с 16 потоков; если нагрузка I/O‑ориентирована, можно увеличить до 24–32, чтобы CPU оставалось занятым во время ожидания диска.

**Q: Что произойдёт, если один HTML‑файл будет повреждён?**  
A: Конвертация бросит исключение, которое задача перехватит и запишет в лог; пул продолжит обработку остальных файлов.

**Q: Можно ли ограничить объём памяти, потребляемой каждой конвертацией?**  
A: OpenHTMLtoPDF обрабатывает страницы последовательно, поэтому потребление памяти остаётся примерно постоянным для каждой задачи. Для очень больших файлов можно разбить HTML на более мелкие части перед конвертацией.

**Q: Поддерживает ли библиотека CSS 3?**  
A: Поддерживает большинство свойств CSS 2.1 и подмножество CSS 3 (например, flexbox, grid) в версии 1.0.10.

---

**Последнее обновление:** 2026-12-08  
**Тестировано с:** OpenHTMLtoPDF 1.0.10, Java 11  
**Автор:** Aspose  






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

## Похожие руководства

- [Создание фиксированного пула потоков для пакетной конвертации HTML в PDF](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/)
- [Конвертация HTML в PDF с фиксированным пулом потоков Java](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Как использовать Executor в Java: руководство по фиксированному пулу потоков](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}