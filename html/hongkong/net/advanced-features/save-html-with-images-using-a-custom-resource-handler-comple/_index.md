---
category: document-processing
date: 2026-12-30
description: 使用 Aspose.HTML 的自訂資源處理程式儲存含圖片的 HTML，並將所有內容打包成 ZIP 檔案。請參考此一步一步的 C# 教學。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save HTML with images using a custom resource handler
- Aspose.HTML resource handler
- bundle HTML assets
- create ZIP from HTML
- C# HTML processing
language: zh-hant
lastmod: 2026-12-30
og_description: 使用 Aspose.HTML 的自訂資源處理程式儲存含圖片的 HTML，並將標記與資產打包成 ZIP 檔案。了解完整的 C# 實作。
og_image_alt: Code snippet that shows a custom ResourceHandler and saving HTML with
  images to a ZIP archive
og_title: 使用自訂資源處理程式儲存含圖片的 HTML – C# 教學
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
title: 儲存 HTML 及圖片，使用自訂資源處理程式 – 完整 C# 指南
url: /zh-hant/net/advanced-features/save-html-with-images-using-a-custom-resource-handler-comple/
---

# 使用自訂資源處理程式儲存含圖片的 HTML – 完整 C# 教學

如果您需要 **使用自訂資源處理程式儲存含圖片的 HTML**，本教學將示範如何在 Aspose.HTML for .NET 中完成此操作。透過掛接一個能捕捉每個外部資源的處理程式，您可以將標記與其圖片打包成單一 ZIP 檔，讓離線瀏覽成為可能。

您將學會：

* 實作一個自訂的 `ResourceHandler` 以接收每個圖片請求。  
* 載入包含外部檔案參照的 HTML 字串。  
* 設定 `SaveOptions` 以使用該處理程式。  
* **從 HTML 建立 ZIP**，讓輸出同時包含標記與資源。

不需要任何第三方工具——只要 Aspose.HTML 與少量 C# 程式碼即可。

## 前置條件

* .NET 6.0 或更新版本（此程式碼亦可在 .NET Framework 4.7+ 上執行）。  
* Aspose.HTML for .NET NuGet 套件（`Aspose.Html`）。  
* 具備 C# 與串流的基本概念。

## 第一步：實作自訂資源處理程式

建立一個繼承自 `ResourceHandler` 並覆寫 `HandleResource` 的類別。此方法會收到描述請求資源（例如圖片檔案）的 `Resource` 物件。回傳一個可寫入的 `Stream`，Aspose.HTML 會將內容寫入該串流。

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

**為什麼這很重要：** 若未提供處理程式，Aspose.HTML 在儲存為 ZIP 時會忽略外部參照，導致圖片遺失。處理程式可確保每個連結檔案都會與 HTML 一同儲存。

## 第二步：載入 HTML 內容

您可以從字串、檔案或 URL 載入 HTML。以下範例的標記包含一個指向 `logo.png` 的 `<img>` 標籤。當文件儲存時，Aspose.HTML 會向處理程式請求 `logo.png`。

```csharp
// The HTML includes an image reference that the handler will capture.
string html = "<html><body><h1>Welcome</h1><img src='logo.png' alt='Company logo'></body></html>";

// Create the HTMLDocument instance.
HTMLDocument htmlDoc = new HTMLDocument(html);
```

> **小技巧：** 若圖片位於磁碟上，請將其放在輸出 ZIP 相同的資料夾，或將 `src` 屬性調整為處理程式能解析的相對路徑。

## 第三步：將處理程式附加到 `SaveOptions`

`SaveOptions` 允許您指定 `ResourceHandler`。之後呼叫 `Save` 時，Aspose.HTML 會為每個外部資源觸發該處理程式。

```csharp
// Configure save options and bind our custom handler.
SaveOptions saveOpts = new SaveOptions();
saveOpts.ResourceHandler = new MyResourceHandler();
```

## 第四步：將文件儲存為 ZIP 壓縮檔

使用 `SaveFormat.ZIP` 呼叫 `Save`，即可產生一個同時包含 HTML 檔案與所有捕獲資源的單一壓縮檔。產出的檔案可在任何瀏覽器中開啟，且不會缺少圖片。

```csharp
// Define the output path (ensure the directory exists).
string outputPath = Path.Combine("C:\\Temp\\AsposeDemo", "output.zip");

// Save the HTML + resources as a ZIP file.
htmlDoc.Save(outputPath, SaveFormat.ZIP, saveOpts);
```

**預期輸出：**  

`output.zip` 內含：

```
/output.html   <-- the original markup (with unchanged <img src>)
/logo.png      <-- the image captured by MyResourceHandler
```

從 ZIP 中開啟 `output.html`，即可在瀏覽器看到正確顯示的圖片。

## 大型資源的額外考量

### 使用基於檔案的串流取代 `MemoryStream`

`MemoryStream` 適用於小型圖片，但面對大型資產時可能耗盡記憶體。可改用直接寫入暫存資料夾的 `FileStream`：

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

Aspose.HTML 會自動將暫存檔納入 ZIP，並在儲存完成後刪除它們。

### 保留資料夾層級

若需要資源出現在子資料夾（例如 `images/logo.png`），請在回傳串流前於 `Resource` 物件設定 `RelativePath` 屬性：

```csharp
public override Stream HandleResource(Resource resource)
{
    // Keep the original folder hierarchy.
    resource.RelativePath = resource.Uri; // e.g., "images/logo.png"
    return new MemoryStream();
}
```

### 處理 CSS 與字型

相同的處理程式也會捕捉 HTML 參照的 CSS 檔案與字型檔案。無需額外程式碼，只要確保標記正確指向這些資源即可。

## 完整範例程式

以下為完整、可直接執行的程式。請將 `outputDir` 的值改為您機器上已存在的資料夾。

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

執行程式後會在 `C:\Temp\AsposeDemo` 產生 `output.zip`。解壓縮後開啟 `output.html`，即可看到圖片與原始標記完全相同。

## 常見問題與邊緣案例

| 問題 | 解答 |
|----------|--------|
| **如果磁碟上找不到圖片檔案會怎樣？** | 處理程式會收到 `logo.png` 的請求。若檔案無法開啟，Aspose.HTML 會寫入空的串流，導致圖片顯示破碎。建議在 `HandleResource` 內加入錯誤處理，記錄遺失檔案或提供佔位圖。 |
| **我可以控制 ZIP 的壓縮等級嗎？** | `SaveFormat.ZIP` 已使用標準 ZIP 壓縮。Aspose.HTML 並未提供壓縮等級設定；若有特殊需求，需在儲存後使用自訂 ZIP 函式庫進行後處理。 |
| **能否直接儲存到串流而非檔案？** | 可以。建立 `MemoryStream zipStream = new MemoryStream();`，然後呼叫 `doc.Save(zipStream, SaveFormat.ZIP, opts);`。之後可將 `zipStream` 寫入資料庫、HTTP 回應或雲端儲存。 |
| **這在 .NET Core / .NET 5+ 上可用嗎？** | 完全支援。Aspose.HTML 目標為 .NET Standard 2.0，故相同程式碼可在 .NET Core、.NET 5、.NET 6 以及更新版本上執行。 |

## 結論

您現在已掌握 **使用自訂資源處理程式儲存含圖片的 HTML** 以及 Aspose.HTML 的 **從 HTML 建立 ZIP** 功能。此解決方案能捕捉所有外部資產、保留資料夾結構，且相容所有支援的 .NET 執行環境。

接下來您可以：

* **將 HTML 資產打包** 用於電子郵件範本、離線文件或靜態網站產生器。  
* 擴充處理程式，將資源寫入雲端儲存（Azure Blob、AWS S

## 您接下來可以學習什麼？

以下教學與本指南的技術緊密相關，提供完整可執行的程式碼範例與逐步說明，協助您深入掌握其他 API 功能並探索替代實作方式。

- [save html as zip with a custom resource handler – step‑by‑step guide](/html/english/net/html-extensions-and-conversions/save-html-as-zip-with-a-custom-resource-handler-step-by-step/)
- [Custom Resource Handler in Aspose HTML – Save to Stream Guide](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [Create HTML Document C# – Complete Guide with Custom Resource Handler](/html/english/net/working-with-html-documents/create-html-document-c-complete-guide-with-custom-resource-h/)