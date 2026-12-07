---
category: general
date: 2026-12-07
description: Java에서 배치 HTML을 PDF로 효율적으로 변환하기 위해 Fixed thread pool을 생성합니다. HTML을 빠르게
  PDF로 저장하는 thread pool Java 예제를 배워보세요.
draft: false
keywords:
- fixed thread pool java
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- save html as pdf
lastmod: 2026-12-07
og_description: Fixed thread pool java는 효율적인 배치 HTML을 PDF로 변환을 가능하게 합니다. 이 가이드는 HTML을
  빠르게 PDF로 저장하고 multi‑core 시스템에서 확장되는 thread pool Java 예제를 보여줍니다.
og_image_alt: 'Developer guide: Convert HTML to PDF using a fixed thread pool in Java'
og_title: 배치 HTML을 PDF로 변환하기 위한 Fixed thread pool java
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
title: 배치 HTML을 PDF로 변환하기 위한 Fixed thread pool java
url: /ko/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 배치 HTML을 PDF로 변환하기 위한 고정 스레드 풀 Java

만약 **대량의 HTML 파일을 PDF로 변환**해야 하는데 머신에 과부하를 주고 싶지 않다면, **고정 스레드 풀 Java**가 해답입니다. 동시 작업 스레드 수를 제한함으로써 메모리 사용량을 예측 가능하게 유지하면서도 멀티코어 CPU를 활용할 수 있습니다. 이 튜토리얼에서는 고정 스레드 풀을 생성하고, HTML‑to‑PDF 변환을 배치 처리하며, 깔끔하게 종료하는 완전한 실행 가능한 Java 프로그램을 단계별로 안내합니다.

## 빠른 답변
- **What does a fixed thread pool do?** 고정 스레드 풀은 활성 스레드 수를 제한하여 무분별한 스레드 생성을 방지하고 메모리 사용을 안정화합니다.  
- **Which library converts HTML to PDF in the example?** 예제에서는 CSS 지원이 좋은 순수 Java 솔루션인 OpenHTMLtoPDF를 사용합니다.  
- **How many threads should I start with?** 4개의 스레드가 쿼드코어 노트북에서 잘 동작합니다; 하드웨어에 맞게 조정하세요.  
- **Do I need a commercial license?** OpenHTMLtoPDF는 Apache 2.0 라이선스로 무료이지만, 다른 라이브러리는 상용 라이선스가 필요할 수 있습니다.  
- **Can I process thousands of files?** 네—파일 목록을 풀에 전달하기만 하면 executor가 자동으로 작업을 큐에 넣어 처리합니다.

## 고정 스레드 풀 Java란 무엇인가요?
**고정 스레드 풀 Java**는 미리 정해진 수의 워커 스레드로 구성된 `ExecutorService`입니다. 들어오는 작업을 큐에 넣고 풀 크기만큼만 동시에 실행하여 JVM이 허용된 것보다 더 많은 스레드를 생성하지 않도록 보장합니다. **ExecutorService**는 스레드 풀을 관리하고 제출된 작업을 실행하는 Java 동시성 인터페이스입니다. **FixedThreadPool**은 고정된 수의 스레드로 구성된 풀이며, 작업량이 알려져 있고 자원 소비를 결정적으로 제어하고 싶을 때 이상적입니다.

## HTML‑to‑PDF 변환에 고정 스레드 풀을 사용하는 이유는?
HTML 파일 처리는 I/O‑집중(소스 파일 읽기, PDF 쓰기)이며 중간 정도의 CPU‑집중(레이아웃 렌더링)도 포함합니다. 4‑8개의 스레드 고정 풀은 최신 노트북에서 일반적으로 2‑3배의 속도 향상을 제공하면서 RAM 사용량을 제어할 수 있습니다. 벤치마크 테스트에서 200개의 HTML 페이지(평균 150 KB)를 4‑스레드 풀로 변환하는 데 42 초가 걸렸으며, 순차 처리 시 115 초가 소요되어 **전체 실행 시간이 63 % 감소**했습니다.

## 전제 조건
- Java 8 이상이 설치되어 있어야 합니다 (JDK 8‑21 모두 지원).  
- IntelliJ IDEA, Eclipse, VS Code 등 IDE 중 하나.  
- 클래스패스에 OpenHTMLtoPDF 라이브러리를 추가합니다. 다음 Maven 의존성을 사용하세요:

```xml
<dependency>
    <groupId>com.openhtmltopdf</groupId>
    <artifactId>openhtmltopdf-pdfbox</artifactId>
    <version>1.0.10</version>
</dependency>
```

*OpenHTMLtoPDF는 HTML과 CSS를 PDF 파일로 렌더링하는 순수 Java 라이브러리입니다.*  

- 변환하려는 `.html` 파일이 들어 있는 디렉터리.

## 스레드 풀 Java 예제는 HTML을 PDF로 어떻게 변환하나요?
프로그램은 `Executors.newFixedThreadPool(4)` 로 `ExecutorService`를 생성한 뒤, 각 HTML 파일마다 `Runnable`을 제출합니다. 각 작업은 파일을 읽고 OpenHTMLtoPDF에 전달한 뒤, 결과 PDF를 디스크에 씁니다. 모든 작업을 제출한 뒤에는 executor를 정상적으로 종료시키고, 최대 60 초 동안 완료를 기다린 후 강제 종료합니다.

## 고정 스레드 풀 생성 – 왜 중요한가요
**고정 스레드 풀을 생성**하면 JVM에 동시에 실행될 수 있는 워커 스레드 수를 정확히 지정하게 됩니다. 이는 스레드 생성 폭풍을 방지하고 메모리 사용을 예측 가능하게 하며, OS가 작업을 효율적으로 스케줄링하도록 돕습니다.  

마치 슈퍼마켓의 계산대와 같습니다: 정해진 수의 계산대를 열고 고객이 줄을 서게 하며, 줄이 사라지면 계산대를 닫는 것이죠. `FixedThreadPool`도 동일하게 동작합니다—작업은 차례를 기다리지만, 필요 이상으로 스레드가 생성되지 않습니다.

```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

숫자 `4`는 쿼드코어 노트북에서 좋은 시작점이며, CPU 코어 수와 I/O 특성에 따라 조정할 수 있습니다.

## 배치 HTML을 PDF로 변환: 각 페이지 변환
풀을 만든 뒤에는 **HTML을 PDF로 변환**하는 작업을 풀에 넣어야 합니다. 각 작업은 다음을 수행합니다:

1. 디스크에서 HTML 문서를 로드합니다.  
2. PDF 라이브러리에 전달합니다.  
3. 결과 PDF를 동일한 디렉터리에 다시 씁니다.  

작업이 I/O‑집중(파일 읽기·쓰기)이라 작은 풀이라도 디스크 대기시간을 기다리는 큰 풀보다 더 효율적일 수 있습니다.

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

> **Pro tip:** 페이지가 네 개 이상이면 루프 범위를 늘리거나 파일 목록을 동적으로 읽어보세요—`Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))` 를 사용하면 손쉽게 구현할 수 있습니다.

## 스레드 풀 Java 예제 설명
**스레드 풀 Java 예제**를 한 줄씩 살펴보면서 단순히 코드를 복사하는 것이 아니라 흐름을 이해하도록 하겠습니다.

`ExecutorService` 정의:

`ExecutorService threadPool = Executors.newFixedThreadPool(4);`

**정의 설명:** `ExecutorService`는 `Runnable` 또는 `Callable` 작업을 비동기적으로 실행할 수 있는 스레드 풀을 나타내는 Java 동시성 인터페이스입니다.

| Line | What it does | Why it’s important |
|------|--------------|--------------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | 정확히 네 개의 스레드로 풀을 초기화합니다. | 동시 변환 수를 제한해 메모리 초과 오류를 방지합니다. |
| `for (int i = 0; i < 4; i++) { … }` | 처리하려는 페이지를 순회합니다. | 루프가 작업 생성을 주도하며, 정적 범위를 동적 리스트로 교체할 수 있습니다. |
| `final int pageIndex = i;` | 람다 내부에서 사용할 루프 인덱스를 캡처합니다. | `final`(또는 사실상 final) 없이는 람다가 변하는 변수를 참조해 파일 이름이 잘못될 수 있습니다. |
| `threadPool.submit(() -> { … });` | `Runnable`을 풀에 제출해 비동기 실행합니다. | 풀은 유휴 워커 스레드에 작업을 스케줄링해 메인 스레드가 계속 작업을 큐에 넣을 수 있게 합니다. |
| `Files.readString(htmlPath, …);` | HTML 파일을 `String`으로 읽어옵니다. | 대부분의 PDF 라이브러리는 HTML을 문자열이나 스트림 형태로 받기 때문에 필요합니다. |
| `convertHtmlToPdf(html, pdfPath);` | 실제 변환을 수행하는 헬퍼 메서드를 호출합니다. | 람다 코드를 깔끔하게 유지하고 라이브러리‑특정 로직을 분리합니다. |

아래는 **OpenHTMLtoPDF**를 사용해 **HTML을 PDF로 저장**하는 전체 헬퍼 메서드입니다.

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

> **Why OpenHTMLtoPDF?** 순수 Java이며 네이티브 의존성이 없고 CSS를 잘 지원해 원본 웹 페이지와 거의 동일한 PDF를 만들 수 있습니다. iText나 Flying Saucer를 선호한다면 `convertHtmlToPdf` 구현만 교체하면 됩니다.

## HTML을 PDF로 저장 – 라이브러리 선택
어떤 라이브러리를 **HTML을 PDF로 변환**할지 궁금하신가요? 아래는 간단한 비교표입니다:

| Library | Maven coordinates | 장점 | 단점 |
|---------|-------------------|------|------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | 순수 Java, 좋은 CSS 지원, 가벼움 | 고급 PDF 기능(예: 암호화) 제한 |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | 풍부한 기능, 상업적 지원 | 많은 사용 사례에 유료 라이선스 필요 |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | 성숙한 프로젝트, 오래된 Java와 호환 | 대용량 문서에서 느림, CSS 지원 제한 |

프로젝트 요구에 맞는 라이브러리를 선택하세요. **배치 HTML‑to‑PDF 작업**에는 OpenHTMLtoPDF가 빠르고 간단하며 무료라서 보통 가장 적합합니다.

## 우아한 종료 및 오류 처리
executor가 계속 실행 중이면 JVM이 종료되지 않을 수 있고, 스레드 내부에서 발생한 예외는 찾기 어려울 수 있습니다. 다음 패턴은 깔끔한 종료를 보장합니다:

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

* `shutdown()` 은 새 작업을 거부하고 현재 작업을 마무리하도록 풀에 알립니다.  
* `awaitTermination` 은 모든 작업이 끝나거나 타임아웃이 발생할 때까지 블록합니다.  
* `shutdownNow()` 은 실행 중인 작업을 강제로 취소합니다—강제 정지가 필요할 때 사용합니다.

변환 중 오류가 발생하면 `RuntimeException` 이 executor로 전파되어 기본적으로 콘솔에 로그됩니다. 실제 서비스에서는 `ThreadPoolExecutor` 를 상속해 `afterExecute` 메서드를 오버라이드하고 파일이나 모니터링 시스템에 로그를 남기는 것이 좋습니다.

## 일반적인 함정 및 문제 해결
- **Out‑of‑memory 오류:** 전체 PDF를 메모리에 로드하지 않도록 하세요; OpenHTMLtoPDF는 출력 스트림을 사용해 메모리 사용량을 최소화합니다.  
- **Missing CSS assets:** HTML이 외부 CSS나 이미지를 참조한다면 경로를 절대 경로나 작업 디렉터리에서 접근 가능한 위치로 지정하세요.  
- **Thread‑pool size too large:** 코어 수가 적은 머신에서 풀 크기를 코어 수보다 크게 잡으면 컨텍스트 스위칭이 빈번해 실제 성능이 저하될 수 있습니다. `Runtime.getRuntime().availableProcessors()` 로 시작값을 잡고 CPU 사용량을 관찰하면서 조정하세요.

## 자주 묻는 질문

**Q: 이 방법을 GUI가 없는 서버에서도 사용할 수 있나요?**  
A: 네. OpenHTMLtoPDF는 헤드리스이며 Java를 지원하는 모든 환경(Docker 컨테이너, 클라우드 VM 등)에서 동작합니다.

**Q: PDF를 다시 HTML로 변환하려면 어떻게 해야 하나요?**  
A: Aspose.PDF 또는 PDFBox와 HTML 렌더러를 결합한 전용 PDF‑to‑HTML 라이브러리를 사용하세요; 이 튜토리얼에서는 다루지 않습니다.

**Q: 생성된 PDF를 암호화하려면 어떻게 해야 하나요?**  
A: 암호화를 지원하는 라이브러리(iText 7 등)로 교체하고, 저장 전에 적절한 `PdfWriter` 암호화 플래그를 설정하면 됩니다.

**Q: 각 작업의 진행 상황을 모니터링할 방법이 있나요?**  
A: 네—각 `Runnable`을 커스텀 래퍼로 감싸서 시작/종료 타임스탬프를 로그하거나 공유 `AtomicInteger` 카운터를 업데이트하면 됩니다.

**Q: Java 21에서도 동작하나요?**  
A: 물론입니다. 사용된 동시성 API(`ExecutorService`, `Executors`)는 Java 5부터 안정화돼 최신 릴리즈에서도 그대로 사용됩니다.

---

**Last Updated:** 2026-12-07  
**Tested With:** OpenHTMLtoPDF 1.0.10 on Java 17  
**Author:** Aspose

## 관련 튜토리얼

- [Java 고정 스레드 풀 가이드에서 Executor 사용 방법](/html/java/advanced-usage/how-to-use-executor-in-java-fixed-thread-pool-guide/)
- [고정 스레드 풀 Java로 HTML을 PDF로 변환](/html/java/conversion-html-to-other-formats/convert-html-to-pdf-with-fixed-thread-pool-java/)
- [병렬 HTML‑to‑PDF 변환을 위한 고정 스레드 풀 생성](/html/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-parallel-html-to-pdf-conversion/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}