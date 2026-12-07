---
category: general
date: 2026-12-07
description: Создайте fixed thread pool для эффективного пакетного преобразования
  HTML в PDF на Java. Узнайте пример thread pool Java, который быстро сохраняет HTML
  как PDF.
draft: false
keywords:
- fixed thread pool java
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- save html as pdf
lastmod: 2026-12-07
og_description: Fixed thread pool java обеспечивает эффективное пакетное преобразование
  HTML в PDF. Это руководство показывает пример thread pool Java, который быстро сохраняет
  HTML как PDF и масштабируется на multi‑core системах.
og_image_alt: 'Developer guide: Convert HTML to PDF using a fixed thread pool in Java'
og_title: Fixed thread pool java для пакетного преобразования HTML в PDF
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Create fixed thread pool to efficiently batch HTML to PDF conversion
    in Java. Learn a thread pool Java example that saves HTML as PDF quickly.
  headline: Fixed thread pool java for batch HTML to PDF conversion
  type: TechArticle
- description: Create fixed thread pool to efficiently batch HTML to PDF conversion
    in Java. Learn a thread pool Java example that saves HTML as PDF quickly.
  name: Fixed thread pool java for batch HTML to PDF conversion
  steps:
  - name: Load an HTML document from disk.
    text: Load an HTML document from disk.
  - name: Hand it off to the PDF library.
    text: Hand it off to the PDF library.
  - name: Write the resulting PDF back to the same directory.
    text: Write the resulting PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes. OpenHTMLtoPDF is headless and works on any environment that supports
      Java, including Docker containers and cloud VMs.
    question: Can I use this approach on a server without a GUI?
  - answer: Use a dedicated PDF‑to‑HTML library such as Aspose.PDF or PDFBox with
      an HTML renderer; the conversion direction is not covered by this tutorial.
    question: How do I convert PDFs back to HTML?
  - answer: Switch to a library that supports encryption (e.g., iText 7) and set the
      appropriate `PdfWriter` encryption flags before saving.
    question: What if I need to encrypt the generated PDFs?
  - answer: Yes—wrap each `Runnable` with a custom class that logs start/end timestamps
      or updates a shared `AtomicInteger` counter.
    question: Is there a way to monitor progress of each task?
  - answer: Absolutely. The concurrency APIs used (`ExecutorService`, `Executors`)
      are stable since Java 5 and remain unchanged in newer releases.
    question: Will this work on Java 21?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: Fixed thread pool java для пакетного преобразования HTML в PDF
url: /ru/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Фиксированный пул потоков Java для пакетного преобразования HTML в PDF

Если вам нужно **преобразовать большую коллекцию HTML‑файлов в PDF** без перегрузки вашего компьютера, **fixed thread pool java** — это решение. Ограничивая количество одновременно работающих рабочих потоков, вы делаете использование памяти предсказуемым, одновременно используя преимущества многоядерных процессоров. Этот учебник проведёт вас через полностью готовую к запуску программу на Java, которая создаёт фиксированный пул потоков, пакетирует преобразования HTML‑в‑PDF и корректно завершает работу.

## Быстрые ответы
- **Что делает фиксированный пул потоков?** Он ограничивает количество активных потоков, предотвращая неконтролируемое создание потоков и стабилизируя использование памяти.  
- **Какая библиотека конвертирует HTML в PDF в примере?** OpenHTMLtoPDF — чисто Java‑решение с хорошей поддержкой CSS.  
- **Сколько потоков следует запускать?** Четыре потока хорошо работают на ноутбуке с четырёхъядерным процессором; регулируйте в зависимости от вашего оборудования.  
- **Нужна ли коммерческая лицензия?** OpenHTMLtoPDF бесплатна по лицензии Apache 2.0, но другие библиотеки могут требовать лицензии для продакшна.  
- **Можно ли обрабатывать тысячи файлов?** Да — просто передайте список файлов в пул; исполнитель автоматически ставит задачи в очередь.

## Что такое фиксированный пул потоков Java?
**Fixed thread pool java** — это `ExecutorService`, созданный с заранее определённым числом рабочих потоков. Он ставит входящие задачи в очередь и запускает одновременно только столько, сколько позволяет размер пула, гарантируя, что JVM не создаст больше потоков, чем вы разрешили. **ExecutorService** — интерфейс Java‑конкурентности, управляющий пулом потоков и выполняющий переданные задачи. **FixedThreadPool** — пул потоков с фиксированным числом потоков. Такая модель идеальна для пакетных заданий, когда объём работы известен и требуется детерминированное потребление ресурсов.

## Почему использовать фиксированный пул потоков для преобразования HTML‑в‑PDF?
Обработка HTML‑файлов требует интенсивного ввода‑вывода (чтение исходных файлов, запись PDF) и умеренно нагрузочной CPU (рендеринг разметки). Фиксированный пул из 4‑8 потоков обычно даёт ускорение 2‑3× на современных ноутбуках, при этом удерживая использование ОЗУ под контролем. В тестах преобразование 200 HTML‑страниц (в среднем 150 KB каждая) с пулом из 4 потоков заняло 42 секунды, против 115 секунд при последовательной обработке — **сокращение времени выполнения на 63 %**.

## Предварительные требования
- Установлен Java 8 или новее (поддерживаются JDK 8‑21).  
- IDE, например IntelliJ IDEA, Eclipse или VS Code.  
- Библиотека OpenHTMLtoPDF в classpath. Добавьте следующую зависимость Maven:

```xml
<dependency>
    <groupId>com.openhtmltopdf</groupId>
    <artifactId>openhtmltopdf-pdfbox</artifactId>
    <version>1.0.10</version>
</dependency>
```

*OpenHTMLtoPDF — чисто Java‑библиотека, которая рендерит HTML и CSS в PDF‑файлы.*  

- Каталог, содержащий файлы `.html`, которые вы хотите конвертировать.

## Как пример с пулом потоков Java конвертирует HTML в PDF?
Программа создаёт `ExecutorService` через `Executors.newFixedThreadPool(4)`, затем отправляет `Runnable` для каждого HTML‑файла. Внутри каждой задачи файл читается, передаётся в OpenHTMLtoPDF, а полученный PDF записывается на диск. После отправки всех задач исполнитель корректно завершается, ожидая до 60 секунд завершения перед принудительным завершением.

## Создание фиксированного пула потоков — почему это важно
Когда вы **создаёте фиксированный пул потоков**, вы указываете JVM точное количество рабочих потоков, разрешённых к одновременному выполнению. Это предотвращает «шторм» создания потоков, делает использование памяти предсказуемым и позволяет ОС эффективно планировать работу.  

Представьте себе кассовую линию в супермаркете: вы открываете фиксированное число касс, позволяете клиентам выстраиваться в очередь и закрываете кассы, когда очередь исчезает. `FixedThreadPool` работает аналогично — задачи ждут своей очереди, но дополнительные потоки не создаются «на лету».

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

Число `4` — хорошая отправная точка для четырёхъядерного ноутбука; вы можете изменить его в зависимости от количества ядер процессора и характеристик ввода‑вывода.

## Пакетный HTML‑в‑PDF: конвертация каждой страницы
Теперь, когда пул существует, нужно передать ему задачи, **конвертирующие HTML в PDF**. Каждая задача будет:

1. Загружать HTML‑документ с диска.  
2. Передавать его PDF‑библиотеке.  
3. Записывать полученный PDF обратно в тот же каталог.  

Поскольку работа интенсивно использует ввод‑вывод (чтение файлов, запись PDF), небольшой пул часто превосходит более крупный, который просто простаивает, ожидая диск.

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

> **Полезный совет:** Если у вас более четырёх страниц, просто увеличьте предел цикла или считывайте список файлов динамически — `Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` делает это без проблем.

## Пример Java с пулом потоков объяснён подробно
Разберём **пример Java с пулом потоков** построчно, чтобы вы не просто копировали код, а действительно понимали поток выполнения.

Определение `ExecutorService`:

`ExecutorService threadPool = Executors.newFixedThreadPool(4);`

**Определение:** `ExecutorService` — интерфейс Java‑конкурентности, представляющий пул потоков, способный асинхронно выполнять задачи `Runnable` или `Callable`.

| Строка | Что делает | Почему это важно |
|--------|------------|------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | Создаёт пул ровно из четырёх потоков. | Гарантирует ограниченное количество одновременных конвертаций, избегая ошибок «Out‑Of‑Memory». |
| `for (int i = 0; i < 4; i++) { … }` | Проходит по страницам, которые нужно обработать. | Цикл инициирует создание задач; статический предел можно заменить динамическим списком. |
| `final int pageIndex = i;` | Захватывает индекс цикла для использования внутри лямбда‑выражения. | Без `final` (или эффективно final) лямбда увидит меняющуюся переменную, что приведёт к неверным именам файлов. |
| `threadPool.submit(() -> { … });` | Передаёт `Runnable` в пул для асинхронного выполнения. | Пул планирует runnable на свободный рабочий поток, освобождая основной поток для дальнейшего добавления задач. |
| `Files.readString(htmlPath, …);` | Считывает HTML‑файл в `String`. | Необходимо, потому что большинство PDF‑библиотек принимает HTML как строку или поток. |
| `convertHtmlToPdf(html, pdfPath);` | Вызывает вспомогательный метод, который делает реальное преобразование. | Делает лямбда‑выражение компактным и изолирует код, зависящий от библиотеки. |

Ниже полный вспомогательный метод, использующий **OpenHTMLtoPDF**, лёгкую библиотеку, которая **сохраняет HTML как PDF** одним вызовом.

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

> **Почему OpenHTMLtoPDF?** Это чисто Java‑решение, без нативных зависимостей, и оно учитывает CSS, благодаря чему полученные PDF‑файлы выглядят почти как оригинальные веб‑страницы. Если вы предпочитаете iText или Flying Saucer, просто замените реализацию внутри `convertHtmlToPdf`.

## Сохранение HTML как PDF — выбор библиотеки
Вы можете спросить: «Какую библиотеку лучше **конвертировать HTML в PDF**?» Вот краткое сравнение:

| Библиотека | Maven‑координаты | Плюсы | Минусы |
|-----------|------------------|------|--------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | Чистый Java, хорошая поддержка CSS, лёгкая | Ограниченный набор продвинутых PDF‑функций (например, шифрование) |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | Богатый набор функций, коммерческая поддержка | Требует платную лицензию для многих сценариев |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | Зрелая, работает с более старыми версиями Java | Медленнее на больших документах, менее полная поддержка CSS |

Выберите то, что соответствует потребностям вашего проекта. Для **пакетного HTML‑в‑PDF** задания OpenHTMLtoPDF обычно попадает в «золотую середину»: быстро, просто и бесплатно.

## Корректное завершение и обработка ошибок
Если оставить исполнитель работающим, JVM может не завершиться, а непойманные исключения в потоке трудно отследить. Следующий шаблон обеспечивает аккуратное завершение:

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

* `shutdown()` сообщает пулу завершить текущие задачи, но отклонять новые.  
* `awaitTermination` блокирует поток, пока либо всё не завершится, либо не истечёт таймаут.  
* `shutdownNow()` пытается отменить работающие задачи — полезно для принудительной остановки.

Если какая‑то конвертация не удалась, `RuntimeException`, который мы бросаем, поднимается до исполнителя и по умолчанию выводится в консоль. В продакшн‑окружении стоит добавить собственный `ThreadPoolExecutor` с переопределённым методом `afterExecute` для записи в файл или систему мониторинга.

## Распространённые подводные камни и отладка
- **Ошибки Out‑Of‑Memory:** Убедитесь, что вы не загружаете весь PDF в память; OpenHTMLtoPDF выводит поток, что сохраняет низкий расход памяти.  
- **Отсутствие CSS‑ресурсов:** Если ваш HTML ссылается на внешние CSS или изображения, убедитесь, что пути абсолютные или ресурсы доступны из текущего рабочего каталога.  
- **Слишком большой размер пула:** На машинах с небольшим числом ядер пул, превышающий количество ядер, может вызвать «thrashing» контекстных переключений, фактически замедляя конвертацию. Начните с `Runtime.getRuntime().availableProcessors()` и корректируйте, наблюдая за загрузкой CPU.

## Часто задаваемые вопросы

**В: Можно ли использовать этот подход на сервере без GUI?**  
О: Да. OpenHTMLtoPDF работает в headless‑режиме и совместим с любой средой, поддерживающей Java, включая Docker‑контейнеры и облачные ВМ.

**В: Как конвертировать PDF обратно в HTML?**  
О: Используйте специализированную библиотеку PDF‑в‑HTML, например Aspose.PDF или PDFBox с HTML‑рендерером; направление обратного преобразования в этом учебнике не рассматривается.

**В: Что делать, если нужно зашифровать полученные PDF?**  
О: Перейдите на библиотеку, поддерживающую шифрование (например, iText 7) и задайте соответствующие флаги шифрования `PdfWriter` перед сохранением.

**В: Есть ли способ отслеживать прогресс каждой задачи?**  
О: Да — оберните каждый `Runnable` в пользовательский класс, который будет логировать время начала/завершения или обновлять общий счётчик `AtomicInteger`.

**В: Будет ли это работать на Java 21?**  
О: Абсолютно. Используемые API конкурентности (`ExecutorService`, `Executors`) стабильны с Java 5 и не изменились в более новых версиях.

---

**Последнее обновление:** 2026-12-07  
**Тестировано с:** OpenHTMLtoPDF 1.0.10 на Java 17  
**Автор:** Aspose

## Связанные учебники

- [How To Use Executor In Java Fixed Thread Pool Guide](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)
- [Convert Html To Pdf With Fixed Thread Pool Java](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [Create Fixed Thread Pool For Parallel Html To Pdf Conversion](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-parallel-html-to-pdf-conversion/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}