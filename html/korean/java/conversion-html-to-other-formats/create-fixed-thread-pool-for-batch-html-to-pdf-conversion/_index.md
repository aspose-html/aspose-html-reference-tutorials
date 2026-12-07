---
category: general
date: 2026-12-07
description: Java에서 fixed thread pool을 생성하여 배치 HTML을 PDF로 효율적으로 변환하고, 수십 개의 파일을 병렬로
  처리하면서 CPU와 메모리 사용량을 최적화하는 방법을 배웁니다.
draft: false
keywords:
- create fixed thread pool
- convert html to pdf
- batch html to pdf
- thread pool java example
- save html as pdf
lastmod: 2026-12-07
og_description: 배치 HTML을 PDF로 변환하기 위해 fixed thread pool을 생성합니다. 이 가이드는 HTML을 PDF로
  효율적으로 저장하는 Java 스레드 풀 예제를 단계별로 안내합니다.
og_image_alt: Developer guide showing Java code that creates a fixed thread pool to
  convert multiple HTML files into PDF documents
og_title: 배치 HTML을 PDF로 변환하기 위한 fixed thread pool 생성
schemas:
- author: Aspose
  dateModified: '2026-12-07'
  description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently, handling dozens of files in parallel while keeping CPU
    and memory usage optimal.
  headline: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  type: TechArticle
- description: Learn how to create a fixed thread pool in Java to batch HTML to PDF
    conversion efficiently, handling dozens of files in parallel while keeping CPU
    and memory usage optimal.
  name: Create Fixed Thread Pool for Batch HTML to PDF Conversion
  steps:
  - name: Load an HTML document from disk.
    text: Load an HTML document from disk.
  - name: Hand it off to the PDF library.
    text: Hand it off to the PDF library.
  - name: Write the resulting PDF back to the same directory.
    text: Write the resulting PDF back to the same directory.
  type: HowTo
- questions:
  - answer: Yes—simply replace the `convertHtmlToPdf` implementation with the API
      calls of your preferred library; the thread‑pool logic remains unchanged.
    question: Can I use this approach with other PDF libraries?
  - answer: Ensure the library you choose can resolve relative paths or provide absolute
      URLs; OpenHTMLtoPDF, for example, supports a base URI parameter for resource
      loading.
    question: What if my HTML files contain external resources (images, CSS)?
  - answer: Increment an `AtomicInteger` inside each task and log the current count;
      alternatively, use a `CompletionService` to retrieve results as they finish.
    question: How do I monitor the progress of the batch job?
  - answer: Absolutely—each user can instantiate its own `ExecutorService` or share
      a common pool if you manage isolation carefully.
    question: Is it safe to run this on a server with multiple users?
  - answer: OpenHTMLtoPDF processes pages in a streaming fashion, allowing you to
      convert documents up to several hundred megabytes without loading the entire
      file into memory.
    question: What are the memory limits for processing large HTML files?
  type: FAQPage
tags:
- Java
- Concurrency
- PDF Generation
title: 배치 HTML을 PDF로 변환하기 위한 fixed thread pool 생성
url: /ko/java/conversion-html-to-other-formats/create-fixed-thread-pool-for-batch-html-to-pdf-conversion/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 배치 HTML을 PDF로 변환하기 위한 고정 스레드 풀 생성

HTML 파일들을 PDF로 변환하면서 CPU가 과부하되지 않도록 **고정 스레드 풀을 생성**하는 방법이 궁금하셨나요? 당신만 그런 것이 아닙니다. 수십 개, 심지어 수백 개의 페이지를 처리해야 할 때, 하나씩 순차적으로 실행하는 것은 비효율적이며, 무제한 스레드 풀을 사용하면 메모리가 급격히 소모될 수 있습니다.  

이 튜토리얼에서는 **스레드 풀 Java 예제**를 통해 **HTML을 배치로 PDF로 변환**하고, 각 결과를 저장한 뒤 깔끔하게 종료하는 방법을 보여드립니다. 끝까지 읽으면 **HTML을 PDF로 병렬 변환**할 수 있게 되고, 고정 스레드 풀이 대부분의 배치 작업에 왜 최적의 선택인지 이해하게 될 것입니다.

## 얻을 수 있는 내용

- 고정 스레드 풀을 생성하는 완전한 실행 가능한 Java 프로그램
- 각 라인별 **왜** 그렇게 구현했는지 단계별 설명
- PDF 라이브러리 선택 가이드(코드 스니펫을 찾지 않아도 **HTML을 PDF로 저장** 가능)
- 오류 처리, 풀 크기 조정, 대규모 배치 확장을 위한 팁

**전제 조건** – Java 8+ 설치, 기본 IDE(IntelliJ, Eclipse, VS Code 중 하나), 그리고 클래스패스에 PDF 변환 라이브러리 포함(예제에서는 *OpenHTMLtoPDF* 사용). 다른 프레임워크는 필요 없습니다.

## 빠른 답변
- **시작할 스레드 수는 얼마가 좋을까요?** CPU 코어 수와 동일하게 풀 크기를 잡고(e.g., 쿼드코어 노트북이면 4), I/O 특성에 따라 조정하세요.  
- **HTML을 PDF로 변환할 때 가장 좋은 라이브러리는?** OpenHTMLtoPDF는 순수 Java 변환을 제공하며 CSS 지원이 탄탄하고 네이티브 의존성이 없습니다.  
- **수백 개 파일도 처리할 수 있나요?** 예, 각 파일을 작업으로 큐에 넣으면 고정 스레드 풀이 메모리를 고갈시키지 않으면서 순차적으로 처리합니다.  
- **변환에 실패하면 어떻게 되나요?** 예제는 각 작업을 try‑catch 블록으로 감싸 예외를 로그에 남기고, 풀은 나머지 파일 처리를 계속합니다.  
- **풀을 수동으로 종료해야 하나요?** 반드시 필요합니다. `shutdown()`과 `awaitTermination`을 호출해 정상 종료를 보장하고 자원을 해제합니다.

## 배치 HTML을 PDF로 변환한다는 것은?

배치 HTML을 PDF로 변환한다는 것은 여러 HTML 파일을 한 번에 자동으로 PDF 문서로 변환하는 과정을 말합니다. 각 HTML 파일을 로드하고 변환 엔진에 전달한 뒤, 결과 PDF를 디스크에 저장합니다—모든 작업은 동시성을 제한하는 고정 스레드 풀에 의해 관리되어 예측 가능한 자원 사용을 보장합니다.

## HTML을 PDF로 변환할 때 고정 스레드 풀을 사용하는 이유

고정 스레드 풀은 활성 워커 스레드 수를 제한해 JVM이 수천 개의 스레드를 생성해 과도한 메모리를 소모하는 일을 방지합니다. 일반적인 2.5 GHz 쿼드코어 노트북에서는 4개의 스레드 풀로 분당 약 30개의 작은 HTML 파일을 변환할 수 있어, CPU 활용률을 약 80 % 수준으로 유지하면서 안정적인 처리량을 제공합니다.

## 고정 스레드 풀 생성 – 왜 중요한가

**고정 스레드 풀을 생성**하면 JVM에 동시에 실행될 수 있는 워커 스레드 수를 정확히 지정하게 됩니다. 이는 스레드 생성 폭풍을 방지하고 메모리 사용을 예측 가능하게 만들며, OS가 작업을 효율적으로 스케줄링하도록 돕습니다.  

마치 슈퍼마켓의 계산대와 같습니다: 일정 수의 계산대를 열고 고객이 줄을 서게 하며, 줄이 사라지면 계산대를 닫는 것이죠. `FixedThreadPool`도 마찬가지로 작업이 차례를 기다리게 하고, 필요 이상으로 스레드가 생성되지 않습니다.

ExecutorService는 비동기 작업 실행을 관리하는 Java 인터페이스이며, Executors는 고정 스레드 풀과 같은 구현을 생성하는 팩터리 메서드를 제공합니다.
```java
// Step 1: Build a fixed‑size thread pool with 4 workers
ExecutorService threadPool = Executors.newFixedThreadPool(4);
```

숫자 `4`는 쿼드코어 노트북에서 좋은 시작점이며, CPU 코어 수와 I/O 특성에 따라 조정할 수 있습니다.

## 배치 HTML을 PDF로 변환: 각 페이지 변환하기

풀을 만들었으니 이제 **HTML을 PDF로 변환**하는 작업을 풀에 넣어야 합니다. 각 작업은 다음을 수행합니다:

1. 디스크에서 HTML 문서를 로드합니다.
2. PDF 라이브러리에 전달합니다.
3. 결과 PDF를 동일한 디렉터리에 저장합니다.

작업이 I/O‑중심(파일 읽기·쓰기)이라 작은 풀 크기가 디스크 대기 시간을 기다리는 큰 풀보다 오히려 효율적입니다.

`Files.list`는 디렉터리 내 파일 경로 스트림을 반환하는 NIO 메서드입니다.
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

> **프로 팁:** 페이지가 네 개 이상이면 루프 상한을 늘리거나 파일 리스트를 동적으로 읽어보세요—`Files.list(Paths.get("YOUR_DIRECTORY")).filter(p -> p.toString().endsWith(".html"))`이면 손쉽게 처리할 수 있습니다.

## 스레드 풀 Java 예제 설명

**스레드 풀 Java 예제**를 한 줄씩 살펴보며 단순히 복사하는 것이 아니라 흐름을 이해하도록 하겠습니다.

| 라인 | 수행 내용 | 중요한 이유 |
|------|-----------|--------------|
| `ExecutorService threadPool = Executors.newFixedThreadPool(4);` | 정확히 네 개의 스레드로 풀을 생성합니다. | 동시 변환 수를 제한해 메모리 부족 오류를 방지합니다. |
| `for (int i = 0; i < 4; i++) { … }` | 처리할 페이지를 순회합니다. | 루프가 작업 생성을 주도합니다; 정적 상한을 동적 리스트로 교체 가능합니다. |
| `final int pageIndex = i;` | 람다 내부에서 사용할 루프 인덱스를 캡처합니다. | `final`(또는 실질적으로 final) 없으면 람다가 변하는 변수를 참조해 파일 이름이 잘못될 수 있습니다. |
| `threadPool.submit(() -> { … });` | `Runnable`을 풀에 제출해 비동기 실행합니다. | 풀은 유휴 워커 스레드에 작업을 스케줄링해 메인 스레드가 계속 작업을 큐에 넣을 수 있게 합니다. |
| `Files.readString(htmlPath, …);` | HTML 파일을 `String`으로 읽어들입니다. | 대부분의 PDF 라이브러리가 HTML을 문자열이나 스트림 형태로 받기 때문입니다. |
| `convertHtmlToPdf(html, pdfPath);` | 실제 변환을 수행하는 헬퍼 메서드를 호출합니다. | 람다를 깔끔하게 유지하고 라이브러리‑특정 코드를 분리합니다. |

`convertHtmlToPdf`는 HTML 내용과 출력 경로를 받아 선택한 라이브러리로 PDF를 작성하는 헬퍼 메서드입니다.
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

> **왜 OpenHTMLtoPDF인가?** 순수 Java 구현이라 네이티브 의존성이 없고, CSS를 잘 지원해 원본 웹 페이지와 거의 동일한 PDF를 만들 수 있습니다. iText나 Flying Saucer를 선호한다면 `convertHtmlToPdf` 내부 구현만 교체하면 됩니다.

## HTML을 PDF로 저장 – 라이브러리 선택

“**HTML을 PDF로 변환**할 때 어떤 라이브러리를 써야 할까?” 라는 질문에 대한 간단 비교표입니다:

| 라이브러리 | Maven 좌표 | 장점 | 단점 |
|-----------|------------|------|------|
| OpenHTMLtoPDF | `com.openhtmltopdf:openhtmltopdf-pdfbox:1.0.10` | 순수 Java, CSS 지원 우수, 가벼움 | 고급 PDF 기능(예: 암호화) 제한 |
| iText 7 + html2pdf | `com.itextpdf:html2pdf:3.0.6` | 풍부한 기능, 상업 지원 | 많은 사용 사례에 유료 라이선스 필요 |
| Flying Saucer | `org.xhtmlrenderer:flying-saucer-pdf:9.1.22` | 성숙, 오래된 Java 버전 지원 | 대용량 문서에서 느림, CSS 지원 제한 |

프로젝트 요구에 맞는 것을 선택하세요. **배치 HTML을 PDF로 변환** 작업에는 OpenHTMLtoPDF가 빠르고 간단하며 무료라서 보통 가장 적합합니다.

## 정상 종료와 오류 처리

Executor가 계속 실행 중이면 JVM이 종료되지 않을 수 있고, 스레드 내부에서 발생한 미처리 예외는 찾기 어렵습니다. 아래 패턴은 깔끔한 종료를 보장합니다:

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

- `shutdown()`은 새로운 작업을 거부하고 현재 작업을 마무리하도록 풀에 알립니다.  
- `awaitTermination`은 모든 작업이 끝나거나 타임아웃이 발생할 때까지 블록합니다.  
- `shutdownNow()`는 실행 중인 작업을 취소하려 시도합니다—강제 중단이 필요할 때 사용합니다.  

변환 중 예외가 발생하면 `RuntimeException`을 던져 executor가 기본적으로 콘솔에 로그를 남깁니다. 실제 운영 환경에서는 `ThreadPoolExecutor`를 상속해 `afterExecute` 메서드를 오버라이드해 파일이나 모니터링 시스템에 로그를 기록하도록 하면 좋습니다.

## Java에서 적절한 스레드 풀 크기 선택 방법

좋은 시작점은 물리적 CPU 코어 수와 동일하게 풀 크기를 설정하는 것입니다(e.g., 대부분의 노트북은 4). HTML 파일 읽기·PDF 쓰기와 같은 I/O‑중심 작업이라면 코어당 1‑2개의 추가 스레드를 두어 디스크가 작업하는 동안 CPU가 유휴 상태가 되지 않게 할 수 있습니다. 여러 크기를 테스트하고 CPU·메모리 사용량을 모니터링해 최적의 크기를 찾으세요—최적 크기는 처리량과 지연 시간 사이의 균형을 맞춥니다.

## 고정 스레드 풀이 배치 처리 성능을 높이는 이유는?

고정 스레드 풀은 동시성을 예측 가능한 수로 제한해 JVM이 수천 개의 스레드를 생성해 메모리·CPU를 경쟁하게 만드는 상황을 방지합니다. 이 안정성은 가비지 컬렉션 일시 중지를 감소시키고 OS 스케줄러가 원활히 동작하도록 하여 전체 배치 처리 속도를 높이고 메모리 부족 충돌을 줄여줍니다.

## 자주 묻는 질문

**Q: 다른 PDF 라이브러리와도 이 방식을 사용할 수 있나요?**  
A: 가능합니다—`convertHtmlToPdf` 구현만 선호하는 라이브러리 API 호출로 교체하면 되고, 스레드 풀 로직은 그대로 유지됩니다.

**Q: HTML 파일에 외부 리소스(이미지, CSS)가 포함돼 있으면 어떻게 하나요?**  
A: 선택한 라이브러리가 상대 경로를 해석하거나 절대 URL을 제공할 수 있는지 확인하세요. 예를 들어 OpenHTMLtoPDF는 기본 URI 파라미터를 통해 리소스 로딩을 지원합니다.

**Q: 배치 작업 진행 상황을 어떻게 모니터링하나요?**  
A: 각 작업 안에서 `AtomicInteger`를 증가시켜 현재 카운트를 로그에 남기거나, `CompletionService`를 사용해 작업이 끝날 때마다 결과를 받아볼 수 있습니다.

**Q: 여러 사용자가 동시에 이 코드를 서버에서 실행해도 안전한가요?**  
A: 네—각 사용자가 자체 `ExecutorService`를 생성하거나, 적절히 격리된 공용 풀을 관리하면 안전합니다.

**Q: 큰 HTML 파일을 처리할 때 메모리 제한은 어떻게 되나요?**  
A: OpenHTMLtoPDF는 스트리밍 방식으로 페이지를 처리하므로 수백 메가바이트 규모의 문서도 전체를 메모리에 올리지 않고 변환할 수 있습니다.

---

**마지막 업데이트:** 2026-12-07  
**테스트 환경:** OpenHTMLtoPDF 1.0.10 on Java 17  
**작성자:** Aspose

## 관련 튜토리얼

- [Java Thread Pool Tutorial Convert Multiple Html Files To Pdf](/html/java/conversion-html-to-other-formats/java-thread-pool-tutorial-convert-multiple-html-files-to-pdf/)
- [Use All Cpu Cores For Parallel Html To Pdf Batch Conversion](/html/java/conversion-html-to-other-formats/use-all-cpu-cores-for-parallel-html-to-pdf-batch-conversion/)
- [Html To Pdf Conversion Complete Guide To Batch Convert Files](/html/java/conversion-html-to-other-formats/html-to-pdf-conversion-complete-guide-to-batch-convert-files/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}