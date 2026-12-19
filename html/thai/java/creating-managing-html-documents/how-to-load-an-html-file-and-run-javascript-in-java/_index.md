---
category: general
date: 2026-12-19
description: เรียนรู้วิธีโหลดไฟล์ HTML และรัน JavaScript ใน Java โดยทำการเรียกใช้โค้ดหลังจากหน้าเว็บพร้อมด้วยการหน่วงเวลาอย่างง่าย.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- load html file
- run code after page
- execute when document ready
- run javascript in java
- delay script execution java
language: th
lastmod: 2026-12-19
og_description: โหลดไฟล์ HTML และรัน JavaScript ใน Java ด้วยคู่มือนี้ เรียกใช้โค้ดหลังจากหน้าโหลดเสร็จโดยใช้
  HtmlUnit และ setTimeout.
og_image_alt: Diagram showing Java code loading an HTML file and executing JavaScript
  after document ready
og_title: โหลดไฟล์ HTML และรัน JavaScript ใน Java – คู่มือขั้นตอนโดยละเอียด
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
title: วิธีโหลดไฟล์ HTML และรัน JavaScript ใน Java
url: /th/java/creating-managing-html-documents/how-to-load-an-html-file-and-run-javascript-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีโหลดไฟล์ HTML และรัน JavaScript ใน Java

ถ้าคุณต้อง **โหลดไฟล์ HTML** และรันสคริปต์หลังจากหน้าเว็บโหลดเสร็จ คู่มือนี้จะแสดงวิธีทำใน Java อย่างละเอียด คุณจะได้เห็นตัวอย่างที่ทำงานได้เต็มรูปแบบ ซึ่งโหลดเอกสาร HTML ในเครื่อง, กำหนดให้สคริปต์ JavaScript ทำงาน, และพิมพ์ข้อความยืนยันเมื่อสคริปต์ทำงานเสร็จ

การรันโค้ดหลังจากหน้าโหลดเป็นความต้องการทั่วไปเมื่อคุณฝัง headless browser หรือจำเป็นต้องดึงข้อมูลจากเนื้อหาแบบไดนามิก ในขั้นตอนต่อไปเราจะครอบคลุมวิธี **รันโค้ดหลังจากการเรนเดอร์หน้า** , วิธี **ทำงานเมื่อ document ready** , และวิธี **run JavaScript in Java** ด้วยเทคนิค **delay script execution Java** ที่กำหนดค่าได้

## สิ่งที่คุณจะได้เรียนรู้

- โหลดไฟล์ HTML ในเครื่องโดยใช้ไลบรารี HtmlUnit
- ใช้ `setTimeout` เพื่อ **delay script execution Java** จนกว่า DOM จะพร้อม
- พิมพ์ข้อความจากบล็อก JavaScript ไปยังคอนโซลของ Java
- เข้าใจวิธีทางเลือกและข้อผิดพลาดที่พบบ่อย

## ข้อกำหนดเบื้องต้น

- ติดตั้ง JDK 17 หรือใหม่กว่า
- มีความรู้พื้นฐานเกี่ยวกับ Java และ Maven (หรือ Gradle) สำหรับการจัดการ dependency
- มีไฟล์ HTML ง่ายชื่อ `dynamic.html` อยู่ในโฟลเดอร์ที่อ้างอิงได้ (เช่น `src/main/resources`)

---

## ขั้นตอนที่ 1: เพิ่ม HtmlUnit ลงในโปรเจคของคุณ

HtmlUnit ให้บริการ headless browser ที่รองรับ JavaScript อย่างเต็มที่ เพิ่ม dependency ของ Maven ด้านล่าง (หรือรายการเทียบเท่าใน Gradle) ลงในโปรเจคของคุณ:

```xml
<!-- pom.xml -->
<dependency>
    <groupId>net.sourceforge.htmlunit</groupId>
    <artifactId>htmlunit</artifactId>
    <version>2.71.0</version>
</dependency>
```

> **Pro tip:** ใช้เวอร์ชันล่าสุดของ HtmlUnit เพื่อรับประโยชน์จากแพตช์ความปลอดภัยและการสนับสนุน JavaScript ที่ดีขึ้น

## ขั้นตอนที่ 2: โหลดไฟล์ HTML

สร้างคลาส Java ที่มีเมธอด `main` ขั้นตอนแรกคือ **โหลดไฟล์ HTML** เข้าไปในอ็อบเจ็กต์ `HtmlPage` HtmlUnit จะถือไฟล์นี้เป็นหน้าเว็บปกติ ทำให้สคริปต์ทั้งหมดภายในไฟล์พร้อมสำหรับการทำงาน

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

`WebClient` ทำหน้าที่เหมือนเบราว์เซอร์ และ `getPage` **loads the HTML file** พร้อมกับทำการพาร์ส DOM อัตโนมัติ

## ขั้นตอนที่ 3: กำหนดให้สคริปต์ทำงานหลังจากหน้าพร้อม

เพื่อ **run code after page** load เราใช้ฟังก์ชัน `window.setTimeout` ของเบราว์เซอร์ ซึ่งเลียนแบบรูปแบบ “execute when document ready” ที่ใช้กันทั่วไปในเว็บดีเวลอปเมนท์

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

**ทำไมต้องใช้ `setTimeout`?**  
`setTimeout` ที่กำหนดค่า delay เป็น `0` จะผลักคอลแบ็กไปยังท้ายคิวของเหตุการณ์ JavaScript ทำให้มั่นใจว่า DOM ถูกสร้างครบถ้วน นี่เป็นวิธีที่เชื่อถือได้ที่สุดในการ **execute when document ready** ในสภาพแวดล้อม headless

## ขั้นตอนที่ 4: ดักจับผลลัพธ์ใน Java

HtmlUnit จะส่งต่อการเรียก `alert` ไปยัง `AlertHandler` ของ Java โดยการติดตั้ง handler แบบกำหนดเอง คุณสามารถดักจับข้อความที่พิมพ์จากบล็อก JavaScript ได้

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

เมื่อคุณรันโปรแกรม คุณควรเห็น:

```
Alert from JavaScript: JavaScript has finished.
```

ข้อความในคอนโซลยืนยันว่า ขั้นตอน **run JavaScript in Java** สำเร็จ และสคริปต์ถูกดำเนินการ **after the page** โหลดเสร็จแล้ว

## ทางเลือก: ใช้ JavaFX WebView สำหรับสคริปต์แบบ UI‑based

หากคุณต้องการเบราว์เซอร์ที่มีกราฟิกแทนการใช้ headless, `WebView` ของ JavaFX ยังรองรับคอลแบ็ก `setOnSucceeded` ที่ให้คุณ **run code after page** rendering หลักการเดียวกัน—ฟังเหตุการณ์ `Worker.State.SUCCEEDED` แล้วฉีด JavaScript ด้วย `engine.executeScript(...)`

```java
WebEngine engine = new WebView().getEngine();
engine.getLoadWorker().stateProperty().addListener((obs, oldState, newState) -> {
    if (newState == Worker.State.SUCCEEDED) {
        engine.executeScript("console.log('Page ready – script runs now');");
    }
});
engine.load(new File("dynamic.html").toURI().toString());
```

วิธีนี้เหมาะสำหรับกรณีที่ต้องการตรวจสอบด้วยภาพหรือการโต้ตอบของผู้ใช้

## กรณีขอบและข้อผิดพลาดที่พบบ่อย

| สถานการณ์ | สิ่งที่ต้องระวัง | วิธีแก้แนะนำ |
|-----------|-------------------|-----------------|
| **JavaScript ถูกปิด** | HtmlUnit มีการเปิด JavaScript เป็นค่าเริ่มต้น แต่ `WebClient` ที่กำหนดเองอาจปิดไว้ | ตรวจสอบให้ `webClient.getOptions().setJavaScriptEnabled(true);` |
| **การหน่วงเวลาสคริปต์มากเกินไป** | การใช้ timeout ยาว (เช่น `setTimeout(..., 5000)`) ทำให้การทดสอบไม่เสถียร | ควรตั้งค่า delay ให้สั้นที่สุด; ใช้ `waitForBackgroundJavaScript` เพื่อซิงโครไนซ์ |
| **ไม่พบไฟล์** | เส้นทางสัมพันธ์อาจต่างกันระหว่าง IDE กับ command line | ใช้ `File.toURI().toURL()` ตามที่แสดงเพื่อสร้าง URL แบบ `file:` แบบเต็ม |
| **Alert ถูกละเลย** | HtmlUnit อาจละเลย alert หากไม่มีการตั้ง handler | ลงทะเบียน `AlertHandler` ก่อนโหลดหน้า |

## ตัวอย่างเต็มที่สามารถรันได้

ด้านล่างเป็นคลาส Java ฉบับสมบูรณ์ที่คุณสามารถคัดลอกไปใส่ในโปรเจค Maven ได้ รวมทุก import, หมายเหตุ dependency ของ HtmlUnit, และขั้นตอนที่อธิบายไว้ข้างต้น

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


## สิ่งที่คุณควรเรียนต่อไป?


บทเรียนต่อไปนี้ครอบคลุมหัวข้อที่เกี่ยวข้องอย่างใกล้ชิดและต่อยอดจากเทคนิคที่แสดงในคู่มือนี้ แต่ละแหล่งข้อมูลมีโค้ดตัวอย่างที่ทำงานได้สมบูรณ์พร้อมคำอธิบายทีละขั้นตอน เพื่อช่วยให้คุณเชี่ยวชาญฟีเจอร์ API เพิ่มเติมและสำรวจวิธีการทำงานแบบอื่นในโปรเจคของคุณ

- [Execute JavaScript in Java – Run JS from HTML](/html/english/java/advanced-usage/execute-javascript-in-java-run-js-from-html/)
- [javascript settimeout async: Run JavaScript in Java and Update HTML](/html/english/java/creating-managing-html-documents/javascript-settimeout-async-run-javascript-in-java-and-updat/)
- [Render HTML in Java – Complete Guide to Waiting for Page Load & Query Selector](/html/english/java/creating-managing-html-documents/render-html-in-java-complete-guide-to-waiting-for-page-load/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}