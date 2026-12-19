---
category: general
date: 2026-12-19
description: HTMLファイルを読み込み、XPathで解析し、クラスで要素を選択して、Javaで画像のsrcを取得する。完全なステップバイステップガイドに従ってください。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- get image src
- find element by class
- read html file java
- parse html with xpath
- select element xpath
language: ja
lastmod: 2026-12-19
og_description: Javaで画像のsrcをすばやく取得する。このチュートリアルでは、HTMLファイルを読み込み、XPathで解析し、クラスで要素を見つける方法を示します。
og_image_alt: Screenshot of Java code extracting image src and price from an HTML
  document
og_title: Javaで画像のsrcを取得する – HTMLを解析し要素を選択する完全ガイド
schemas:
- author: Aspose
  dateModified: '2026-12-19'
  description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  headline: Get image src and find element by class in Java
  type: TechArticle
- description: Get image src in Java by reading an HTML file, parsing with XPath,
    and selecting element by class. Follow a complete step‑by‑step guide.
  name: Get image src and find element by class in Java
  steps:
  - name: '**Reading the HTML file** (`read html file java`).'
    text: '**Reading the HTML file** (`read html file java`).'
  - name: '**Parsing the DOM with XPath** (`parse html with xpath`).'
    text: '**Parsing the DOM with XPath** (`parse html with xpath`).'
  - name: '**Selecting nodes via CSS selectors** (`select element xpath` when'
    text: '**Selecting nodes via CSS selectors** (`select element xpath` when'
  type: HowTo
tags:
- Java
- HTML parsing
- XPath
- DOM manipulation
title: Javaで画像のsrcを取得し、クラスで要素を検索する
url: /ja/java/creating-managing-html-documents/get-image-src-and-find-element-by-class-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Javaで image src を取得し、クラスで要素を検索する

Javaで作業しながらHTMLページから **image src** を取得する必要がある場合、このチュートリアルではその手順を正確に示します。ガイドの最後までに、HTMLファイルを読み込み、XPathで解析し、CSSクラスで要素を特定できるようになります—外部ツールは不要です。

多くの開発者は価格要素やサムネイル画像をスクレイピングしようとしますが、ファイル I/O、XPath クエリ、CSS スタイルのセレクタを単一のクリーンなワークフローで組み合わせる方法でつまずくことが多いです。本記事では各ステップを順に解説し、なぜ各 API 呼び出しが重要なのかを説明し、プロジェクトにコピペできる完全な実行可能サンプルを提供します。

## 学べること

* **read html file java** をモダンなパーサで読む方法  
* **parse html with xpath** で任意のノードを特定する方法  
* **find element by class** を CSS ライクなセレクタで行う方法  
* **select element xpath** で安全に `src` 属性を抽出する方法  
* 名前空間の欠如、null ノード、エンコーディング問題などの一般的な落とし穴

Java 17 以降と [HtmlUnit](https://htmlunit.sourceforge.io/) ライブラリ（または互換性のある DOM 実装）があれば十分です。概念は Jsoup、Selenium、組み込みの `javax.xml` API にも同様に適用できます。

## 前提条件

| Requirement | Why it matters |
|-------------|----------------|
| Java 17+    | `var` や改良された `Path` 処理を提供します。 |
| HtmlUnit 2.70+ (or similar) | `HtmlDocument`、`HtmlNode`、XPath、CSS‑selector のサポートを一つのパッケージで提供します。 |
| Basic knowledge of HTML structure | 正確な XPath または CSS クエリを作成するのに役立ちます。 |

Jsoup を使いたい場合は、`HtmlDocument`/`HtmlNode` の呼び出しを `Jsoup.parse(...)` に置き換え、セレクタ構文を調整してください—コアとなる考え方は変わりません。

## 手順 1: Java で HTML ファイルを読み込む

何かをクエリできるようになる前に、ファイルを DOM オブジェクトにロードする必要があります。以下のコードはローカルファイルパスから `HtmlDocument` を作成します。

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import java.nio.file.Files;
import java.nio.file.Path;

// Step 1: Load the HTML document from disk
Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");

// HtmlUnit can parse a raw string; we read the file as UTF‑8.
String htmlContent = Files.readString(htmlPath);
HtmlDocument doc = new HtmlDocument(htmlContent);
```

**Why this matters:**  
ファイルを文字列として読み込むことで元のエンコーディングが保持され、パーサがインメモリ表現で処理できます。`Files.readString`（Java 11 以降利用可能）を使用すると `InputStreamReader` の冗長さを回避できます。

> **Pro tip:** HTML に UTF‑8 以外の宣言された charset がある場合は、まずバイトを読み取り、パーサにエンコーディング検出を任せてください:

```java
byte[] bytes = Files.readAllBytes(htmlPath);
HtmlDocument doc = new HtmlDocument(new String(bytes, StandardCharsets.ISO_8859_1));
```

## 手順 2: XPath で HTML を解析し、価格を特定する

XPath は階層構造のナビゲーションに優れています。`<div class="price">…</div>` に包まれた価格を抽出するには、次のクエリを使用します。

```java
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

// Step 2: Find the price element using an XPath query
XPath xpath = new XPath("//div[@class='price']");
HtmlNode priceNode = (HtmlNode) xpath.evaluate(doc).item(0);

if (priceNode == null) {
    System.err.println("Price element not found – check the class name or HTML structure.");
} else {
    System.out.println("Price: " + priceNode.getTextContent().trim());
}
```

**Explanation:**  
* `//div[@class='price']` は `class` 属性が `"price"` と等しい任意の `<div>` を選択します。  
* `evaluate(doc)` は `NodeList` を返し、ページごとに価格は一つと想定して最初の項目を取得します。  
* `getTextContent()` は `<div>` 内の生テキストを返し、余分な空白は `trim()` で除去します。

### Edge case: multiple classes

要素に複数のクラスがある場合、例として `<div class="price highlighted">` のように、完全一致は失敗します。その代わりに `contains` 関数を使用します:

```java
XPath xpath = new XPath("//div[contains(@class, 'price')]");
```

## 手順 3: CSS スタイルのセレクタでサムネイル画像を取得する

**find element by class** しつつ画像 URL も取得したいとき、CSS セレクタは XPath より簡潔になることが多いです。HtmlUnit の `querySelector` はブラウザの `document.querySelector` と同様に動作します。

```java
// Step 3: Find the thumbnail image using a CSS selector query
HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");

if (thumbnailImg == null) {
    System.err.println("Thumbnail image not found – verify the selector.");
} else {
    // Step 4: Get the image src attribute (the core “get image src” operation)
    String imgSrc = thumbnailImg.getAttribute("src");
    System.out.println("Thumbnail src: " + imgSrc);
}
```

**Why this works:**  
* `"img.thumbnail"` はクラス `"thumbnail"` を持つ `<img>` 要素にマッチします。  
* `getAttribute("src")` は `src` 属性の正確な値を返し、これが **get image src** の答えになります。

### When the `src` is relative

`src` 属性が相対 URL（`/images/thumb.jpg`）の場合、下流処理のために絶対 URL が必要になることが多いです:

```java
String baseUrl = doc.getUrl().toString();          // e.g., "https://example.com/page.html"
String absoluteSrc = new java.net.URL(new java.net.URL(baseUrl), imgSrc).toString();
System.out.println("Absolute thumbnail src: " + absoluteSrc);
```

## 手順 4: XPath と CSS セレクタを組み合わせた単一ワークフロー

CSS だけで表現しにくいノードに対して **select element xpath** を使用し、子要素には CSS を使うケースがあります。以下のパターンはハイブリッドアプローチを示しています。

```java
// Locate a product container with XPath
XPath productXPath = new XPath("//div[contains(@class, 'product')]");
HtmlNode productNode = (HtmlNode) productXPath.evaluate(doc).item(0);

if (productNode != null) {
    // Within the product container, use CSS to find the thumbnail
    HtmlNode img = productNode.querySelector("img.thumbnail");
    if (img != null) {
        String src = img.getAttribute("src");
        System.out.println("Product thumbnail src: " + src);
    }
}
```

**Key takeaway:**  
*XPath* は強力な階層ターゲティングを提供し、*CSS selectors* はクラスベースの高速検索に優れています。両者を組み合わせることで、柔軟性を犠牲にせず簡潔で可読性の高いコードが書けます。

## よくある落とし穴と回避策

| Issue | Symptoms | Fix |
|-------|----------|-----|
| Null node returned | `priceNode` や `thumbnailImg` が `null` | HTML に対象のクラス/属性が実際に存在するか確認。マルチクラスの場合は `contains(@class, '…')` を使用。 |
| Wrong encoding | `priceNode.getTextContent()` が文字化け | 正しい charset でファイルを読み込むか、HtmlUnit に自動検出させる。 |
| Relative `src` | 出力が `/images/pic.jpg` のままでフル URL にならない | `new URL(base, relative)` で文書のベース URL に対して解決する。 |
| Namespace conflicts (XML‑based HTML) | XPath が `XPathExpressionException` を投げる | HTML 名前空間を登録するか、`//*[local-name()='div']` 形式のクエリを使用。 |

## 完全な実行可能サンプル

以下は `javac`/`java` でコンパイル・実行できる、自己完結型プログラムです。**read html file java**、**parse html with xpath**、**find element by class**、そして **get image src** をすべて一連の流れで示しています。

```java
import com.gargoylesoftware.htmlunit.html.HtmlDocument;
import com.gargoylesoftware.htmlunit.html.HtmlNode;
import com.gargoylesoftware.htmlunit.xpath.XPath;

import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCharsets;

public class HtmlExtractor {

    public static void main(String[] args) throws Exception {
        // ----- Step 1: Load the HTML file -----
        Path htmlPath = Path.of("YOUR_DIRECTORY/input.html");
        String html = Files.readString(htmlPath, StandardCharsets.UTF_8);
        HtmlDocument doc = new HtmlDocument(html);

        // ----- Step 2: Extract price with XPath -----
        XPath priceXPath = new XPath("//div[contains(@class, 'price')]");
        HtmlNode priceNode = (HtmlNode) priceXPath.evaluate(doc).item(0);
        if (priceNode != null) {
            System.out.println("Price: " + priceNode.getTextContent().trim());
        } else {
            System.err.println("Price element not found.");
        }

        // ----- Step 3: Find thumbnail image with CSS selector -----
        HtmlNode thumbnailImg = doc.querySelector("img.thumbnail");
        if (thumbnailImg != null) {
            String src = thumbnailImg.getAttribute("src");
            // Resolve relative URLs if needed
            String base = doc.getUrl().toString(); // may be null for local files
            if (base != null && !src.startsWith("http")) {
                src = new java.net.URL(new java.net.URL(base), src).toString();
            }
            System.out.println("Thumbnail src: " + src);
        } else {
            System.err.println("Thumbnail image not found.");
        }
    }
}
```

**Expected output (assuming the sample HTML contains the relevant nodes):**

```
Price: $49.99
Thumbnail src: https://example.com/images/product-thumb.jpg
```

いずれかのノードが欠けている場合、プログラムは `stderr` にエラーメッセージを出力し、デバッグが容易になります。

## 結論

以下の手順で **image src を取得** し、**クラスで要素を検索** できるようになりました:

1. **HTML ファイルを読み込む**（`read html file java`）。  
2. **XPath で DOM を解析する**（`parse html with xpath`）。  
3. **CSS セレクタでノードを選択する**（`select element xpath` が必要なときは併用）。

## 次に学ぶべきこと

以下のチュートリアルは、本ガイドで示したテクニックを応用した関連トピックを扱っています。各リソースには完全なコード例とステップバイステップの解説が含まれており、追加の API 機能を習得したり、別の実装アプローチを自分のプロジェクトで試したりするのに役立ちます。

- [Iterate NodeList Java – Read HTML & Get Image src](/html/english/java/creating-managing-html-documents/iterate-nodelist-java-read-html-get-image-src/)
- [java load html file – select element by class – Complete How‑To Guide](/html/english/java/css-html-form-editing/select-element-by-class-in-java-complete-how-to-guide/)
- [How to Get CSS from an HTML Element in Java – Complete Guide](/html/english/java/css-html-form-editing/how-to-get-css-from-an-html-element-in-java-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}