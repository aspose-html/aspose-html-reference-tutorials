---
category: document-processing
date: 2026-12-30
description: Aspose.HTML のカスタムリソースハンドラを使用して画像付き HTML を保存し、すべてを ZIP アーカイブにまとめます。ステップバイステップの
  C# チュートリアルをご覧ください。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: ja
lastmod: 2026-12-30
og_description: Aspose.HTML のカスタム リソース ハンドラを使用して画像付き HTML を保存し、マークアップとアセットを ZIP ファイルにまとめます。完全な
  C# 実装を学びましょう。
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: カスタムリソースハンドラを使用して画像付きHTMLを保存する – C#チュートリアル
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Save HTML with images using a custom resource handler in Aspose.HTML
    and bundle everything into a ZIP archive. Follow this step‑by‑step C# tutorial.
  headline: Save HTML with images using a custom resource handler – complete C# guide
  type: TechArticle
- description: Save HTML with images using a custom resource handler in Aspose.HTML
    and bundle everything into a ZIP archive. Follow this step‑by‑step C# tutorial.
  name: Save HTML with images using a custom resource handler – complete C# guide
  steps:
  - name: Use a file‑based stream instead of `MemoryStream`
    text: '`MemoryStream` works for small images, but it can exhaust memory with large
      assets. Replace it with a `FileStream` that writes directly to the temporary
      folder:'
  - name: Preserve folder hierarchy
    text: 'If you need resources to appear in subfolders (e.g., `images/logo.png`),
      set the `RelativePath` property on the `Resource` object before returning the
      stream:'
  - name: Handling CSS and fonts
    text: The same handler captures CSS files and font files referenced by the HTML.
      No extra code is required; just ensure the markup points to those resources
      correctly.
  type: HowTo
tags:
- Aspose.HTML
- C#
- ZIP
title: カスタムリソースハンドラで画像付きHTMLを保存する – 完全C#ガイド
url: /ja/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# カスタムリソースハンドラを使用して画像付きHTMLを保存する – 完全なC#ガイド

カスタムリソースハンドラを使用して画像付きHTMLを**保存**する必要がある場合、このチュートリアルでは Aspose.HTML for .NET を使ってその手順を正確に示します。外部アセットをすべてキャプチャするハンドラを添付することで、マークアップと画像を単一のZIPファイルにまとめ、オフラインでも動作させることができます。

以下を学びます:

* `ResourceHandler` をカスタム実装し、各画像リクエストを受け取る方法。  
* 外部ファイルを参照するHTML文字列をロードする方法。  
* `SaveOptions` にハンドラを設定する方法。  
* **HTMLからZIPを作成**し、出力にマークアップとそのアセットの両方が含まれるようにする方法。

サードパーティツールは不要です—Aspose.HTML と数行のC#だけで完結します。

## 前提条件

* .NET 6.0 以降（コードは .NET Framework 4.7+ でも動作します）。  
* Aspose.HTML for .NET の NuGet パッケージ（`Aspose.Html`）。  
* C# とストリームの基本的な知識。

## 手順 1: カスタムリソースハンドラの実装

`ResourceHandler` から派生し、`HandleResource` をオーバーライドするクラスを作成します。このメソッドは要求されたアセット（例: 画像ファイル）を表す `Resource` オブジェクトを受け取ります。Aspose.HTML がコンテンツを書き込むための書き込み可能な `Stream` を返します。

```csharp
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

/// <summary>
/// Captures external resources (images, CSS, fonts) during the save process.
/// </summary>
class MyResourceHandler : ResourceHandler
{
    public override Stream HandleResource(Resource resource)
    {
        // For small assets a MemoryStream is sufficient.
        // For large files you could return a FileStream instead.
        return new MemoryStream();
    }
}
```

**重要な理由:** ハンドラがないと、Aspose.HTML は ZIP に保存する際に外部参照を無視し、画像が壊れた状態になります。ハンドラを使用することで、リンクされたすべてのファイルが HTML と共に保存されます。

## 手順 2: HTMLコンテンツのロード

HTML は文字列、ファイル、または URL からロードできます。この例では、マークアップに `logo.png` を指す `<img>` タグが含まれています。ドキュメントを保存すると、Aspose.HTML はハンドラに `logo.png` を要求します。

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **ヒント:** 画像がディスク上にある場合、出力ZIPと同じフォルダーに配置するか、ハンドラが解決できる相対パスになるように `src` 属性を調整してください。

## 手順 3: `SaveOptions` にハンドラを添付する

`SaveOptions` で `ResourceHandler` を指定できます。その後 `Save` を呼び出すと、Aspose.HTML は外部アセットごにハンドラを呼び出します。

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## 手順 4: ドキュメントをZIPアーカイブとして保存

`SaveFormat.ZIP` を指定して `Save` を呼び出すと、HTML ファイルとすべてのキャプチャされたリソースを含む単一のアーカイブが作成されます。生成されたファイルは、画像が欠けることなく任意のブラウザーで開くことができます。

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**期待される出力:**  

`output.zip` の内容:

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

ZIP 内の `output.html` をブラウザーで開くと、画像が正しく表示されます。

## 大規模リソースに対する追加考慮事項

### `MemoryStream` の代わりにファイルベースのストリームを使用する

`MemoryStream` は小さな画像には問題ありませんが、大きなアセットになるとメモリを使い果たす可能性があります。代わりに一時フォルダーに直接書き込む `FileStream` に置き換えてください:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Build a unique temporary file name that preserves the original extension.
    string tempFile = Path.Combine(
        Path.GetTempPath(),
        Guid.NewGuid().ToString() + Path.GetExtension(resource.Uri));

    return new FileStream(tempFile, FileMode.Create, FileAccess.Write);
}
```

Aspose.HTML は一時ファイルを自動的に ZIP に含め、保存操作後に削除します。

### フォルダー階層を保持する

リソースをサブフォルダー（例: `images/logo.png`）に配置したい場合は、ストリームを返す前に `Resource` オブジェクトの `RelativePath` プロパティを設定します:

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### CSS とフォントの処理

同じハンドラが HTML が参照する CSS ファイルやフォントファイルもキャプチャします。追加のコードは不要で、マークアップがそれらのリソースを正しく指していることを確認してください。

## 完全な動作例

以下は完全な実行可能プログラムです。`outputDir` の値をマシン上の既存フォルダーに置き換えてください。

```csharp
using System;
using System.IO;
using Aspose.Html;
using Aspose.Html.Saving;

class MyResourceHandler : ResourceHandler
{
    public override Stream HandleResource(Resource resource)
    {
        // Use a memory stream for demonstration purposes.
        return new MemoryStream();
    }
}

class Program
{
    static void Main()
    {
        // 1️⃣ Load HTML that references an external image.
        string html = @"<html>
<head><title>Demo</title></head>
<body>
    <h2>Hello, Aspose.HTML!</h2>
    <img src='logo.png' alt='Logo'>
</body>
</html>";

        HTMLDocument doc = new HTMLDocument(html);

        // 2️⃣ Configure save options with the custom handler.
        SaveOptions opts = new SaveOptions();
        opts.ResourceHandler = new MyResourceHandler();

        // 3️⃣ Define the output ZIP path.
        string outputDir = @"C:\Temp\AsposeDemo";
        Directory.CreateDirectory(outputDir);
        string zipPath = Path.Combine(outputDir, "output.zip");

        // 4️⃣ Save as ZIP – this bundles the HTML and the captured image.
        doc.Save(zipPath, SaveFormat.ZIP, opts);

        Console.WriteLine($"ZIP archive created at: {zipPath}");
    }
}
```

プログラムを実行すると `C:\Temp\AsposeDemo` に `output.zip` が生成されます。アーカイブを展開し `output.html` を開くと、画像が元のマークアップと同じように表示されます。

## よくある質問とエッジケース

| 質問 | 回答 |
|----------|--------|
| **画像ファイルがディスク上に存在しない場合はどうなりますか？** | ハンドラは `logo.png` のリクエストを受け取ります。ファイルを開けない場合、Aspose.HTML は空のストリームを書き込み、画像参照が壊れます。`HandleResource` 内でエラーハンドリングを追加し、欠損ファイルをログに記録するか、プレースホルダー画像を提供してください。 |
| **ZIP の圧縮レベルを制御できますか？** | `SaveFormat.ZIP` はすでに標準的な ZIP 圧縮を適用します。Aspose.HTML には圧縮レベル設定はありません。特別な要件がある場合は、カスタム ZIP ライブラリでアーカイブを後処理する必要があります。 |
| **ファイルではなくストリームに直接保存できますか？** | はい。`MemoryStream zipStream = new MemoryStream();` を作成し、`doc.Save(zipStream, SaveFormat.ZIP, opts);` を呼び出します。その後、`zipStream` をデータベース、HTTPレスポンス、またはクラウドストレージに書き込むことができます。 |
| **.NET Core / .NET 5+ でも動作しますか？** | もちろんです。Aspose.HTML は .NET Standard 2.0 を対象としているため、同じコードが .NET Core、.NET 5、.NET 6 以降でも動作します。 |

## 結論

これで **カスタムリソースハンドラを使用して画像付きHTMLを保存** し、Aspose.HTML の **HTMLからZIPを作成** 機能を利用する方法が分かりました。このソリューションはすべての外部アセットをキャプチャし、フォルダー構造を保持し、サポートされているすべての .NET ランタイムで動作します。

ここからは以下が可能です:

* **HTML アセットをバンドル** して、メールテンプレート、オフラインドキュメント、または静的サイトジェネレータに利用できます。  
* ハンドラを拡張してリソースをクラウドストレージ（Azure Blob、AWS S...

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [カスタムリソースハンドラでHTMLをZIPとして保存 – ステップバイステップガイド](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [Aspose HTML のカスタムリソースハンドラ – ストリーム保存ガイド](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [HTML ドキュメント作成 C# – カスタムリソースハンドラ付き完全ガイド](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)