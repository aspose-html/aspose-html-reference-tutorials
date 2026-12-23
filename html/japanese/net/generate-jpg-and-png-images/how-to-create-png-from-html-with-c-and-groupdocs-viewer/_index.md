---
category: general
date: 2026-12-22
description: C# と GroupDocs.Viewer を使用して HTML から PNG を作成します。HTML を PNG にレンダリングする方法、HTML
  を PNG に変換する方法、数行のコードで HTML を PNG として保存する方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: ja
lastmod: 2026-12-22
og_description: C#でHTMLからPNGを作成する。このチュートリアルでは、HTMLをPNGにレンダリングする方法、HTMLをPNGに変換する方法、そしてHTMLを効率的にPNGとして保存する方法を示します。
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: C#でHTMLからPNGを作成する – 簡単ステップバイステップガイド
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render
    HTML to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
  headline: How to create PNG from HTML with C# and GroupDocs.Viewer
  type: TechArticle
- description: Create PNG from HTML using C# and GroupDocs.Viewer. Learn to render
    HTML to PNG, convert HTML to PNG, and save HTML as PNG in a few lines of code.
  name: How to create PNG from HTML with C# and GroupDocs.Viewer
  steps:
  - name: Why these namespaces?
    text: '* `GroupDocs.Viewer` provides the `Viewer` class that parses HTML and other
      document types. * `GroupDocs.Viewer.Options` contains `ImageOptions`, which
      control how the PNG is generated (size, resolution, etc.).'
  - name: Initialize the viewer
    text: '```csharp var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath)
      }; using (var viewer = new Viewer(htmlPath, loadOptions)) ```'
  - name: Configure image rendering options
    text: '```csharp var options = new ImageOptions { // Width, Height, and Resolution
      can be set here. }; ```'
  - name: Render and save the PNG
    text: '```csharp using (var outStream = new FileStream(pngPath, FileMode.Create))
      { viewer.View(options, outStream); } ```'
  - name: What to explore next
    text: '* **Render HTML to JPEG** – change the output extension to `.jpeg` and
      adjust compression settings via `options.JpegQuality`. * **Batch conversion**
      – iterate over a directory of HTML files and call `ConvertHtmlToPng` for each
      file. * **ASP.NET Core endpoint** – return the PNG stream directly from a'
  type: HowTo
tags:
- C#
- GroupDocs.Viewer
- Image conversion
title: C# と GroupDocs.Viewer を使用して HTML から PNG を作成する方法
url: /ja/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# と GroupDocs.Viewer を使用して HTML から PNG を作成する方法

.NET アプリケーションで **HTML から PNG を作成** する必要がある場合、このガイドでは正確な手順を案内します。HTML を PNG にレンダリングし、変換し、数行の C# コードだけで PNG として保存する方法が分かります。

HTML を画像としてレンダリングすることは、サムネイルを生成したり、レポートにウェブコンテンツを埋め込んだり、ページを静的なビジュアルとしてアーカイブしたりする際に便利です。以下の例は公式の GroupDocs.Viewer for .NET ライブラリを使用しているため、コードは実際の API 呼び出しのみで構成されています。

## 前提条件

* .NET 6.0 SDK 以降がインストールされていること  
* C# 対応の IDE（Visual Studio、Rider、VS Code など）  
* 有効な GroupDocs.Viewer for .NET ライセンス（無料トライアルでテスト可能）  
* 変換したい HTML ファイル（`styled.html`）

## 手順 1: GroupDocs.Viewer NuGet パッケージをインストールする

プロジェクトフォルダーでターミナルを開き、次のコマンドを実行します：

```bash
dotnet add package GroupDocs.Viewer
```

このパッケージは `Viewer` クラスと `ImageOptions` 型を追加し、**HTML を PNG にレンダリング** するために必要です。

## 手順 2: プロジェクトを設定し、名前空間をインポートする

新しいコンソール アプリケーションを作成するか、既存プロジェクトに以下のコードを追加してください：

```csharp
using System;
using System.IO;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

namespace HtmlToPngDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // Convert the HTML file to a PNG image
            ConvertHtmlToPng(
                htmlPath: @"C:\Temp\styled.html",
                pngPath:  @"C:\Temp\styled.png");
        }

        /// <summary>
        /// Renders a local HTML file to a PNG image using GroupDocs.Viewer.
        /// </summary>
        private static void ConvertHtmlToPng(string htmlPath, string pngPath)
        {
            // Initialize the viewer with the HTML document.
            // The optional LoadOptions lets you set a base directory for external resources.
            var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
            using (var viewer = new Viewer(htmlPath, loadOptions))
            {
                // Configure image rendering options.
                var options = new ImageOptions
                {
                    // The output format is inferred from the file extension (.png).
                    // You can also set Width, Height, or Resolution for custom sizing.
                    // Example: options.Width = 1024;
                    // Example: options.Resolution = 300;
                };

                // Render the whole document to a PNG file.
                using (var outStream = new FileStream(pngPath, FileMode.Create))
                {
                    // The View method writes the rendered image to the provided stream.
                    viewer.View(options, outStream);
                }
            }
        }
    }
}
```

### なぜこれらの名前空間が必要か？

* `GroupDocs.Viewer` は HTML やその他のドキュメントタイプを解析する `Viewer` クラスを提供します。  
* `GroupDocs.Viewer.Options` には PNG の生成方法（サイズ、解像度など）を制御する `ImageOptions` が含まれます。

## 手順 3: コードの各部分を説明する

### ビューアの初期化

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*`Viewer` コンストラクタは HTML ファイルを読み込み、レンダリングの準備ができた内部表現を構築します。*  
`LoadOptions.BasePath` はビューアにリンクされた CSS ファイル、画像、フォントの検索場所を指示し、“リソースが見つかりません” エラーを防ぎます。

### 画像レンダリングオプションの設定

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` には `FontStyle` プロパティがありません。ビューアはソース HTML に含まれる `<b>`、`<i>`、および CSS の font-weight/ style 宣言を自動的に尊重するためです。出力サイズや DPI は引き続き制御でき、高解像度サムネイルに便利です。

### PNG のレンダリングと保存

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

`View` メソッドはレンダリングされた画像を指定された `Stream` に直接書き込みます。ファイル拡張子（`.png`）が画像フォーマットを決定するため、出力パスを変更すれば `.jpeg` に切り替えることも可能です。

## 手順 4: プログラムを実行し、出力を確認する

1. プロジェクトをビルド: `dotnet build`  
2. 実行: `dotnet run`  

プログラムが終了したら `C:\Temp\styled.png` を開いてください。`styled.html` のピクセルパーフェクトなレンダリングが表示されます。

![HTML rendered as PNG](rendered-html.png "Result of rendering styled.html to PNG")

*上記画像の代替テキスト: “C# で GroupDocs.Viewer を使用して HTML を PNG にレンダリング”*  

## 一般的なバリエーションとエッジケース

| Situation | How to handle it |
|-----------|-----------------|
| **大きな HTML ファイル** | `viewer.PageCount` をループし、各ページで `viewer.View(options, stream)` を呼び出して複数の PNG ファイルを生成します。 |
| **外部リソース（CSS、画像）** | `LoadOptions.BasePath` をそれらのリソースが格納されたフォルダーに設定します（コード参照）。 |
| **透過背景が必要** | `options.BackgroundColor = System.Drawing.Color.Transparent;` を追加します – PNG は透過をサポートします。 |
| **異なる DPI** | 印刷品質の出力のために `options.Resolution = 300;` を設定します。 |
| **ページの一部だけ** | 取得したい矩形領域を定義するために `options.CropArea` を使用します。 |

**プロのコツ:** バッチで多数の HTML ファイルを変換する場合、ファイルごとに単一の `Viewer` インスタンスを再利用し、速やかに破棄してください。これにより長時間稼働するサービスのメモリ負荷が軽減されます。

## 手順 5: リソースのクリーンアップ（オプション）

`Viewer` クラスは `IDisposable` を実装しています。上記のように `using` ブロックでラップすると、変換が完了した時点でアンマネージドリソース（ネイティブライブラリ、ファイルハンドル）が即座に解放されます。

明示的に破棄したい場合は、次のように記述できます：

```csharp
var viewer = new Viewer(htmlPath, loadOptions);
try
{
    viewer.View(options, outStream);
}
finally
{
    viewer.Dispose();
}
```

## 結論

これで C# と GroupDocs.Viewer を使用して **HTML から PNG を作成** する方法が分かりました。完全なソリューションは HTML ファイルを読み込み、画像レンダリングオプションを設定し、結果を PNG 画像として保存します—すべて数行のコードで実現できます。

### 次に探求すべきこと

* **HTML を JPEG にレンダリング** – 出力拡張子を `.jpeg` に変更し、`options.JpegQuality` で圧縮設定を調整します。  
* **バッチ変換** – HTML ファイルが格納されたディレクトリを走査し、各ファイルに対して `ConvertHtmlToPng` を呼び出します。  
* **ASP.NET Core エンドポイント** – コントローラ アクションから PNG ストリームを直接返し、オンザフライでレンダリングします。  

プロジェクトのビジュアル要件に合わせてレンダリングオプションを自由に試してみてください。コーディングを楽しんで！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、独自プロジェクトで代替実装アプローチを探求するのに役立ちます。

- [HTML ドキュメント作成 C# – HTML を PNG にレンダリング](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [HTML ドキュメント作成 C# – 高品質出力で PNG にレンダリング](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [HTML を PNG にレンダリングし ZIP に保存する C# 完全ガイド](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}