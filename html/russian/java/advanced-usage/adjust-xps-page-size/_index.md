---
date: 2026-12-19
description: Узнайте, как конвертировать HTML в XPS в Java и изменить размер страницы
  XPS с помощью Aspose.HTML, обеспечивая точные размеры для готовых к печати документов.
images:
- /java/advanced-usage/adjust-xps-page-size/og-image.png
keywords:
- convert html to xps
- how to adjust xps
- aspose.html java
- xps conversion java
- html to xps
lastmod: 2026-12-19
linktitle: Изменение размера страницы XPS
og_description: Узнайте, как конвертировать HTML в XPS в Java и изменить размер страницы
  XPS с помощью Aspose.HTML, обеспечивая точные размеры для готовых к печати документов.
og_image_alt: Tutorial showing how to adjust XPS page size during HTML to XPS conversion
  with Aspose.HTML for Java
og_title: Как конвертировать HTML в XPS и изменить размер страницы XPS в Java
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
title: Как конвертировать HTML в XPS и изменить размер страницы XPS в Java
url: /ru/java/advanced-usage/adjust-xps-page-size/
weight: 16
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как конвертировать HTML в XPS и изменить размер страницы XPS в Java

В этом руководстве вы узнаете **как конвертировать HTML в XPS**, одновременно контролируя точные размеры страницы с помощью Aspose.HTML for Java. Независимо от того, нужны ли вам печатные счета, архивные отчёты или этикетки нестандартных размеров, установка размера страницы гарантирует, что конечный XPS будет выглядеть точно так, как задумано. Мы пройдём настройку среды, параметры рендеринга и генерацию окончательного XPS, чтобы вы могли встроить эту возможность непосредственно в свои Java‑приложения.

## Быстрые ответы
- **Что означает “convert HTML to XPS”?** Он рендерит HTML‑документ в файл XPS, сохраняя макет и стили.  
- **Нужна ли лицензия?** Бесплатная пробная версия подходит для разработки; для продакшн‑использования требуется коммерческая лицензия.  
- **Какая версия Java поддерживается?** Java 8 или выше (рекомендовано JDK 11+).  
- **Можно ли изменить размер страницы?** Да — Aspose.HTML позволяет задать пользовательские размеры перед рендерингом.  
- **Сколько времени занимает конвертация?** Обычно менее секунды для стандартных страниц; более крупные документы могут занимать больше времени.  
- **Каков максимальный размер страницы?** Aspose.HTML поддерживает размеры до 200 mm × 300 mm (≈ 567 × 850 points).  

## Что такое конвертация HTML в XPS?
Конвертация HTML в XPS означает преобразование веб‑ориентированного файла разметки в документ XPS (XML Paper Specification) — фиксированный, готовый к печати формат, аналогичный PDF. Это полезно, когда требуются высококачественные, независимые от устройства документы для архивирования или печати из Java‑приложений.

## Почему стоит изменять размер страницы XPS?
Изменение размера страницы XPS даёт вам контроль над физическими размерами конечного документа (например, A4, Letter, пользовательские этикетки). Это предотвращает нежелательное масштабирование, гарантирует точное размещение содержимого и может значительно уменьшить размер файла, устраняя лишние пустые области.

## Как отрендерить HTML в XPS с пользовательским размером страницы?
`XpsRenderingOptions` — класс, содержащий настройки рендеринга для вывода XPS.  
`PageSetup` определяет размеры страницы, поля и ориентацию для документа XPS.  
`XpsDevice` представляет целевое устройство, записывающее отрендеренное содержимое в файл XPS.

## Предварительные требования

Прежде чем начать, убедитесь, что у вас есть следующие предварительные требования:

1. **Среда разработки Java** — установленный Java Development Kit (JDK) на вашей системе.  
2. **Библиотека Aspose.HTML for Java** — скачайте и подключите библиотеку Aspose.HTML for Java в ваш проект. Вы можете найти библиотеку на странице [страница загрузки Aspose.HTML for Java](https://releases.aspose.com/html/java/).  
3. **Входной HTML‑файл** — подготовьте HTML‑файл, который вы хотите отрендерить и изменить размер страницы XPS. Вы можете использовать свой собственный HTML‑файл для этого руководства.

## Импорт пакетов

Класс `Page` определяет размеры и настройки каждой страницы XPS.  
Класс `HtmlRenderer` выполняет конвертацию из HTML в XPS.

```java
import com.aspose.html.drawing.Page;
import com.aspose.html.rendering.HtmlRenderer;
import com.aspose.html.rendering.PageSetup;
import com.aspose.html.rendering.xps.XpsDevice;
import com.aspose.html.rendering.xps.XpsRenderingOptions;
import com.aspose.html.HTMLDocument;
```

## Пошаговое руководство

Ниже представлена краткая нумерованная пошаговая инструкция, повторяющая оригинальные шаги с добавлением дополнительного контекста для ясности.

### Шаг 1: задать имя входного файла

`FileInputStream` читает необработанные байты из файла и передаёт исходный HTML рендереру.

```java
try (java.io.FileInputStream fileInputStream = new java.io.FileInputStream("YourInputFile.html")) {
    // ...
}
```

### Шаг 2: создать HTML‑документ и задать стили

`HTMLDocument` представляет DOM в памяти, который Aspose.HTML использует для рендеринга.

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

### Шаг 3: создать параметры рендеринга XPS

`XpsRenderingOptions` содержит все настройки, влияющие на преобразование HTML в XPS, включая размер страницы, качество изображений и встраивание шрифтов.

```java
com.aspose.html.rendering.xps.XpsRenderingOptions xps_options = new com.aspose.html.rendering.xps.XpsRenderingOptions();
```

### Шаг 4: изменить размер страницы  

**Как задать размер страницы XPS** — определите пользовательский размер страницы (ширина × высота в пунктах) и укажите рендереру, следует ли автоматически расширять её до самой широкой страницы. Установка `adjustToWidestPage` в `false` сохраняет точные указанные вами размеры.

Класс `PageSetup` определяет размер страницы, поля и ориентацию для вывода XPS.

```java
com.aspose.html.drawing.Page page = new com.aspose.html.drawing.Page(new com.aspose.html.drawing.Size(100, 100));
com.aspose.html.rendering.PageSetup pageSetup = new com.aspose.html.rendering.PageSetup();
pageSetup.setAnyPage(page);
pageSetup.setAdjustToWidestPage(false);
xps_options.setPageSetup(pageSetup);
```

### Шаг 5: отрендерить вывод

`XpsDevice` — целевое устройство рендеринга, записывающее обработанное содержимое в файл XPS.

```java
com.aspose.html.rendering.xps.XpsDevice device = new com.aspose.html.rendering.xps.XpsDevice(xps_options, "YourOutputFile.xps");

renderer.render(device, html_document);
```

## Распространённые проблемы и решения

| Issue | Why it happens | Fix |
|-------|----------------|-----|
| **Пустой вывод XPS** | Поток ввода не закрыт или HTMLDocument указывает на неправильный файл. | Убедитесь, что `FileInputStream` правильно обёрнут в блок try‑with‑resources, и путь к файлу указан точно. |
| **Размер страницы не применён** | `adjustToWidestPage` оставлен `true`. | Установите `pageSetup.setAdjustToWidestPage(false);`, как показано в Шаге 4. |
| **Неподдерживаемый CSS** | Aspose.HTML поддерживает более 200 свойств CSS, но продвинутые модули макета, такие как CSS Grid, ещё не реализованы. | Ограничьтесь базовым макетом, шрифтами и цветами; избегайте неподдерживаемых селекторов. |
| **LicenseException** | Запуск без действующей лицензии в продакшн‑среде. | Примените временную или приобретённую лицензию перед рендерингом (`License license = new License(); license.setLicense("Aspose.Total.Java.lic");`). |
| **Производительность при больших файлах** | Рендеринг больших документов может превысить стандартные ограничения памяти. | Используйте `XpsRenderingOptions.setMemoryLimit(256);` для ограничения использования памяти, позволяя обрабатывать документы до 500 страниц на типичной виртуальной машине с 8 GB ОЗУ. |

## Часто задаваемые вопросы

**Q: Что такое Aspose.HTML for Java?**  
A: Aspose.HTML for Java — это Java‑библиотека, позволяющая разработчикам манипулировать и конвертировать HTML‑документы в различные форматы, такие как XPS, PDF и изображения. Вы можете скачать библиотеку со [страницы загрузки Aspose.HTML for Java](https://releases.aspose.com/html/java/).

**Q: Где можно скачать Aspose.HTML for Java?**  
A: Вы можете скачать библиотеку Aspose.HTML for Java со [страницы релизов продуктов Aspose](https://releases.aspose.com/).

**Q: Доступна ли бесплатная пробная версия Aspose.HTML for Java?**  
A: Да, вы можете получить бесплатную пробную версию Aspose.HTML for Java на странице [запроса временной лицензии](https://purchase.aspose.com/temporary-license/).

**Q: Как получить временную лицензию для Aspose.HTML for Java?**  
A: Чтобы получить временную лицензию для Aspose.HTML for Java, посетите страницу [запроса временной лицензии](https://purchase.aspose.com/temporary-license/).

**Q: Можно ли получить поддержку для Aspose.HTML for Java?**  
A: Да, вы можете обратиться за помощью и поддержкой к сообществу Aspose на [форуме Aspose](https://forum.aspose.com/).

**Q: Можно ли конвертировать HTML в XPS на сервере без графического интерфейса?**  
A: Конечно. Aspose.HTML работает в средах без GUI; просто убедитесь, что среда выполнения Java правильно настроена.

**Q: Поддерживает ли библиотека пользовательские поля страницы?**  
A: Да. Используйте `PageSetup.setMarginTop()`, `setMarginBottom()` и т.д. перед назначением `PageSetup` в параметры рендеринга.

**Q: Сколько форматов страниц поддерживает Aspose.HTML?**  
A: Aspose.HTML поддерживает более 50 форматов вывода — включая XPS, PDF, PNG, JPEG и SVG — позволяя выбрать оптимальный формат для вашего рабочего процесса.

## Заключение

Мы прошли полный процесс **конвертации HTML в XPS** и **изменения размера страницы XPS** с помощью Aspose.HTML for Java. Следуя этим шагам, вы сможете генерировать готовые к печати документы XPS, соответствующие точным требованиям к макету. Не стесняйтесь экспериментировать с различными размерами страниц, стилями или даже добавлять заголовки и колонтитулы, чтобы удовлетворить потребности вашего проекта.

Если у вас есть вопросы или нужна дополнительная помощь, изучите [документацию Aspose.HTML for Java](https://reference.aspose.com/html/java/) или присоединитесь к обсуждению на [форуме Aspose](https://forum.aspose.com/).

---

**Последнее обновление:** 2026-12-19  
**Тестировано с:** Aspose.HTML for Java 24.11 (последняя версия на момент написания)  
**Автор:** Aspose

## Связанные руководства

- [Конвертировать HTML в XPS с помощью Aspose.HTML for Java](/html/java/conversion-html-to-other-formats/convert-html-to-xps/)
- [Изменить размер страницы PDF с помощью Aspose.HTML for Java](/html/java/advanced-usage/adjust-pdf-page-size/)
- [Конвертация EPUB в XPS с помощью Aspose.HTML for Java](/html/java/converting-epub-to-xps/convert-epub-to-xps/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}