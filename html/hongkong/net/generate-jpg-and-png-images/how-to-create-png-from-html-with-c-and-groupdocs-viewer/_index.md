---
category: general
date: 2026-12-22
description: 使用 C# 與 GroupDocs.Viewer 從 HTML 產生 PNG。學習如何將 HTML 渲染為 PNG、將 HTML 轉換為
  PNG，以及在幾行程式碼中將 HTML 儲存為 PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create PNG from HTML
- render HTML to PNG
- convert HTML to PNG
- save HTML as PNG
- how to export HTML to PNG
language: zh-hant
lastmod: 2026-12-22
og_description: 在 C# 中從 HTML 建立 PNG。本教學示範如何將 HTML 渲染為 PNG、將 HTML 轉換為 PNG，以及高效地將 HTML
  儲存為 PNG。
og_image_alt: HTML rendered as PNG using GroupDocs.Viewer in C#
og_title: 使用 C# 從 HTML 產生 PNG – 快速逐步指南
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
title: 如何使用 C# 與 GroupDocs.Viewer 從 HTML 產生 PNG
url: /zh-hant/net/generate-jpg-and-png-images/how-to-create-png-from-html-with-c-and-groupdocs-viewer/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 C# 與 GroupDocs.Viewer 從 HTML 建立 PNG

如果您需要在 .NET 應用程式中 **從 HTML 建立 PNG**，本指南將逐步說明完整流程。您將看到如何將 HTML 轉換為 PNG、如何渲染 HTML 為 PNG，以及僅使用幾行 C# 程式碼即可將 HTML 儲存為 PNG。

將 HTML 渲染為影像在您需要產生縮圖、在報告中嵌入網頁內容，或將頁面存檔為靜態視覺時非常方便。以下範例使用官方的 GroupDocs.Viewer for .NET 函式庫，因此程式碼僅依賴真實的 API 呼叫。

## 前置條件

在開始之前，請確保您已具備：

* .NET 6.0 SDK 或更新版本  
* 相容 C# 的 IDE（Visual Studio、Rider、VS Code 等）  
* 有效的 GroupDocs.Viewer for .NET 授權（免費試用版可用於測試）  
* 欲轉換的 HTML 檔案（`styled.html`）

## 步驟 1：安裝 GroupDocs.Viewer NuGet 套件

在專案資料夾中開啟終端機並執行：

```bash
dotnet add package GroupDocs.Viewer
```

此套件會加入 `Viewer` 類別與 `ImageOptions` 型別，讓您能夠 **將 HTML 渲染為 PNG**。

## 步驟 2：設定專案並匯入命名空間

建立新的主控台應用程式或將以下程式碼加入現有專案：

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

### 為何需要這些命名空間？

* `GroupDocs.Viewer` 提供 `Viewer` 類別，用於解析 HTML 及其他文件類型。  
* `GroupDocs.Viewer.Options` 包含 `ImageOptions`，可控制 PNG 的產生方式（尺寸、解析度等）。

## 步驟 3：說明程式碼的每個部分

### 初始化 Viewer

```csharp
var loadOptions = new LoadOptions { BasePath = Path.GetDirectoryName(htmlPath) };
using (var viewer = new Viewer(htmlPath, loadOptions))
```

*`Viewer` 建構子會讀取 HTML 檔案，並建立可供渲染的內部表示。*  
`LoadOptions.BasePath` 告訴 Viewer 在哪裡尋找連結的 CSS 檔案、圖片或字型，避免出現「找不到資源」的錯誤。

### 設定影像渲染選項

```csharp
var options = new ImageOptions
{
    // Width, Height, and Resolution can be set here.
};
```

`ImageOptions` 並未提供 `FontStyle` 屬性，因為 Viewer 會自動遵循來源 HTML 中的 `<b>`、`<i>` 以及 CSS 的 font-weight / font-style 宣告。您仍可控制輸出尺寸與 DPI，這對高解析度縮圖相當有用。

### 渲染並儲存 PNG

```csharp
using (var outStream = new FileStream(pngPath, FileMode.Create))
{
    viewer.View(options, outStream);
}
```

`View` 方法會直接將渲染後的影像寫入提供的 `Stream`。檔案副檔名（`.png`）決定影像格式，因此只要更改輸出路徑的副檔名即可切換為 `.jpeg`。

## 步驟 4：執行程式並驗證輸出

1. 建置專案：`dotnet build`  
2. 執行程式：`dotnet run`  

程式執行完畢後，開啟 `C:\Temp\styled.png`。您應該會看到 `styled.html` 的像素完美渲染。

![HTML rendered as PNG](rendered-html.png "Result of rendering styled.html to PNG")

*上圖說明文字：「使用 GroupDocs.Viewer 於 C# 將 HTML 渲染為 PNG」*  

## 常見變化與邊緣案例

| 情境 | 處理方式 |
|-----------|-----------------|
| **大型 HTML 檔案** | 遍歷 `viewer.PageCount`，對每一頁呼叫 `viewer.View(options, stream)`，以產生多個 PNG 檔案。 |
| **外部資源（CSS、圖片）** | 將 `LoadOptions.BasePath` 設為包含這些資源的資料夾（如程式碼所示）。 |
| **需要透明背景** | 加入 `options.BackgroundColor = System.Drawing.Color.Transparent;` — PNG 支援透明。 |
| **不同 DPI** | 將 `options.Resolution = 300;` 設為列印品質的輸出。 |
| **僅需頁面的一部分** | 使用 `options.CropArea` 定義要擷取的矩形區域。 |

**小技巧：** 批次轉換大量 HTML 檔案時，對每個檔案重複使用單一 `Viewer` 實例並及時釋放。這可減少長時間執行服務的記憶體負擔。

## 步驟 5：清理資源（可選）

`Viewer` 類別實作 `IDisposable`。如上所示將其包在 `using` 區塊中，可確保在轉換完成後立即釋放非受控資源（原生函式庫、檔案句柄）。

如果您偏好顯式釋放，可寫成：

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

您現在已掌握如何使用 C# 與 GroupDocs.Viewer **從 HTML 建立 PNG**。完整解決方案會載入 HTML 檔案、設定影像渲染選項，並將結果儲存為 PNG 影像——全部只需幾行簡潔的程式碼。

### 接下來可以探索的內容

* **將 HTML 渲染為 JPEG** — 將輸出副檔名改為 `.jpeg`，並透過 `options.JpegQuality` 調整壓縮設定。  
* **批次轉換** — 迭代 HTML 檔案目錄，對每個檔案呼叫 `ConvertHtmlToPng`。  
* **ASP.NET Core 端點** — 從控制器動作直接回傳 PNG 串流，以即時渲染。  

歡迎自行嘗試不同的渲染選項，以符合專案的視覺需求。祝開發愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南技術緊密相關的主題，並提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [建立 HTML 文件 C# – 將 HTML 渲染為 PNG](/html/english/net/rendering-html-documents/create-html-document-c-render-html-to-png/)
- [建立 HTML 文件 C# – 以高品質輸出渲染為 PNG](/html/english/net/generate-jpg-and-png-images/create-html-document-c-render-to-png-with-high-quality-outpu/)
- [使用 C# 將 HTML 渲染為 PNG 並儲存至 ZIP – 完整指南](/html/english/net/rendering-html-documents/render-html-to-png-and-save-to-zip-with-c-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}