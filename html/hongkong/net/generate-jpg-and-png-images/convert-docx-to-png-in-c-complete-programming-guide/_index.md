---
category: general
date: 2026-12-22
description: 使用 GroupDocs.Viewer 在 C# 中將 docx 轉換為 png，並啟用抗鋸齒。了解如何快速且可靠地將 Word 文件匯出為
  PNG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert docx to png
- export word document as png
- how to export word to image format
- GroupDocs Viewer C#
- image rendering options
language: zh-hant
lastmod: 2026-12-22
og_description: 在 C# 中將 docx 轉換為 png，提供完整程式碼範例。本教學示範如何使用抗鋸齒將 Word 文件匯出為 PNG，確保圖像清晰。
og_image_alt: Screenshot of a Word page rendered as a PNG image after conversion
og_title: 在 C# 中將 docx 轉換為 png – 步驟指南
schemas:
- author: GroupDocs
  dateModified: '2026-12-22'
  description: Convert docx to png in C# using GroupDocs.Viewer with antialiasing.
    Learn how to export a Word document as PNG quickly and reliably.
  headline: Convert docx to png in C# – complete programming guide
  type: TechArticle
- description: Convert docx to png in C# using GroupDocs.Viewer with antialiasing.
    Learn how to export a Word document as PNG quickly and reliably.
  name: Convert docx to png in C# – complete programming guide
  steps:
  - name: 5‑a. Render a single page (or the first page only)
    text: '```csharp // Render only the first page viewOptions.PageNumber = 1; viewer.View(viewOptions);
      Console.WriteLine("Page 1 rendered as PNG."); ```'
  - name: 5‑b. Render every page in a multi‑page DOCX
    text: '```csharp int pageCount = viewer.GetPagesCount();'
  - name: How to run
    text: '1. Replace `YOUR_DIRECTORY` with an absolute or relative path on your machine.
      2. Build the project: `dotnet build`. 3. Execute: `dotnet run`.'
  type: HowTo
tags:
- C#
- Word
- Image conversion
title: 在 C# 中將 docx 轉換為 png – 完整程式設計指南
url: /zh-hant/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-complete-programming-guide/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 C# 中將 docx 轉換為 png – 完整程式指南

如果您需要 **將 docx 轉換為 png**，本指南將完整說明操作步驟。您將學會一種可靠的 **將 Word 文件匯出為 png** 方法，且在各平台上保持邊緣平滑。

我們會一步步說明從安裝 NuGet 套件到處理常見問題（例如檔案遺失或平台特定的渲染差異）。完成本教學後，您將擁有一個自包含的主控台應用程式，能夠從任何 DOCX 檔案產生高品質的 PNG 圖片。

## 您將學會

* 如何使用 **GroupDocs.Viewer** for .NET 套件載入 `.docx` 檔案。  
* 如何為 `ImageViewOptions` 設定抗鋸齒。  
* 如何將每一頁渲染並儲存為 PNG 檔案。  
* 疑難排解技巧，以及將解決方案擴充至多頁文件的方法。  

## 前置條件

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 SDK 或更新版本 | 範例以 .NET 6 為目標，但任何 .NET 5+ 執行環境皆可運作。 |
| Visual Studio 2022（或任何 IDE） | 提供 IntelliSense 並方便建立專案。 |
| GroupDocs.Viewer for .NET（NuGet） | 提供程式碼中使用的 `Viewer` 與 `ImageViewOptions` 類別。 |
| 用於測試的 DOCX 檔案 | 您想要轉換的來源文件。 |

> **Pro tip:** 若您偏好使用其他函式庫（例如 Aspose.Words），整體流程相同——載入、設定，然後渲染。以下程式碼片段特別針對 GroupDocs.Viewer，因為它的 `ImageViewOptions` 內建抗鋸齒功能。

## Step 1: Install the GroupDocs.Viewer NuGet package

在專案資料夾的終端機中執行：

```bash
dotnet add package GroupDocs.Viewer
```

此套件會加入 `GroupDocs.Viewer` 命名空間，提供用於渲染的 `Viewer` 類別。

## Step 2: Create a console project and add the using directives

```csharp
using System;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;
```

這些 using 指令讓您可以存取核心渲染 API 以及本教學所需的影像相關選項。

## Step 3: Validate the input file and instantiate the viewer

```csharp
// Replace with the actual path to your .docx file
string inputPath = @"YOUR_DIRECTORY/input.docx";

if (!System.IO.File.Exists(inputPath))
{
    Console.WriteLine($"Error: The file '{inputPath}' does not exist.");
    return;
}

// The Viewer class represents the Word file you want to render
Viewer viewer = new Viewer(inputPath);
```

*Why this step matters*: `Viewer` 抽象化 Word 格式並為渲染作好準備。先檢查檔案是否存在，可避免執行時拋出 `FileNotFoundException`。

## Step 4: Configure `ImageViewOptions` for antialiasing

抗鋸齒可平滑 Linux、macOS 以及低解析度螢幕上的邊緣。若未啟用，文字與向量圖形可能會出現鋸齒狀。

```csharp
ImageViewOptions viewOptions = new ImageViewOptions(Path.Combine(@"YOUR_DIRECTORY", "page_{0}.png"))
{
    // Render each page as a PNG image
    ImageFormat = ImageFileType.Png,

    // Enable antialiasing for smoother edges
    UseAntialiasing = true,

    // Optional: set the DPI to control image size and quality (default is 96)
    // DpiX = 150,
    // DpiY = 150
};
```

> **Note:** `ImageViewOptions` 支援 PNG、JPEG 與 BMP。`UseAntialiasing` 旗標是產出銳利 PNG 所唯一必須設定的屬性。

## Step 5: Render the document – single‑page and multi‑page scenarios

### 5‑a. Render a single page (or the first page only)

```csharp
// Render only the first page
viewOptions.PageNumber = 1;
viewer.View(viewOptions);
Console.WriteLine("Page 1 rendered as PNG.");
```

### 5‑b. Render every page in a multi‑page DOCX

```csharp
int pageCount = viewer.GetPagesCount();

for (int i = 1; i <= pageCount; i++)
{
    viewOptions.PageNumber = i;                     // Set the current page
    viewOptions.OutputFilePath = 
        string.Format(@"YOUR_DIRECTORY\page_{0}.png", i); // Unique file name per page

    viewer.View(viewOptions);
    Console.WriteLine($"Page {i} saved as PNG.");
}
```

`Viewer.GetPagesCount()` 會回傳總頁數，省去使用不存在的 `Pages.Count` 屬性的需求。

## Step 6: Verify the output

使用任意圖像檢視器開啟產生的 PNG 檔案。您應該會看到與原始 Word 頁面像素對齊的完美呈現，文字與線條因抗鋸齒而平滑。

若圖像看起來模糊，可在 `ImageViewOptions` 中提升 `DpiX` 與 `DpiY` 的數值。較高的 DPI 會提供每英吋更多像素，提升清晰度，但同時會增加檔案大小。

## Full, runnable example

以下是一個完整的 `Program.cs`，可直接複製到全新主控台專案中使用。

```csharp
using System;
using System.IO;
using GroupDocs.Viewer;
using GroupDocs.Viewer.Options;

namespace DocxToPngDemo
{
    internal class Program
    {
        private static void Main(string[] args)
        {
            // -------------------------------------------------
            // 1️⃣ Define input and output folder
            // -------------------------------------------------
            string inputPath = @"YOUR_DIRECTORY/input.docx";
            string outputFolder = @"YOUR_DIRECTORY";

            // -------------------------------------------------
            // 2️⃣ Validate the source file
            // -------------------------------------------------
            if (!File.Exists(inputPath))
            {
                Console.WriteLine($"Error: File not found – {inputPath}");
                return;
            }

            // -------------------------------------------------
            // 3️⃣ Create the Viewer instance
            // -------------------------------------------------
            Viewer viewer = new Viewer(inputPath);

            // -------------------------------------------------
            // 4️⃣ Prepare rendering options (antialiasing enabled)
            // -------------------------------------------------
            ImageViewOptions viewOptions = new ImageViewOptions(Path.Combine(outputFolder, "page_{0}.png"))
            {
                ImageFormat = ImageFileType.Png,
                UseAntialiasing = true,
                // DpiX = 150,
                // DpiY = 150
            };

            // -------------------------------------------------
            // 5️⃣ Render each page as a separate PNG
            // -------------------------------------------------
            int pageCount = viewer.GetPagesCount();

            for (int i = 1; i <= pageCount; i++)
            {
                viewOptions.PageNumber = i;
                viewOptions.OutputFilePath = string.Format(Path.Combine(outputFolder, "page_{0}.png"), i);
                viewer.View(viewOptions);
                Console.WriteLine($"Page {i} saved to {viewOptions.OutputFilePath}");
            }

            Console.WriteLine("Document conversion completed successfully.");
        }
    }
}
```

### How to run

1. 將 `YOUR_DIRECTORY` 替換為您機器上的絕對路徑或相對路徑。  
2. 建置專案：`dotnet build`。  
3. 執行：`dotnet run`。  

執行後您應會看到成功訊息，且目標資料夾內會產生每一頁對應的 PNG 檔案。

## Common pitfalls and how to avoid them

| Symptom | Cause | Fix |
|---------|-------|-----|
| `System.TypeInitializationException` | Linux 上缺少原生相依套件 | 安裝 `libgdiplus`（`sudo apt-get install libgdiplus`）。 |
| Blank PNG output | 輸入檔案受密碼保護或已損毀 | 在建立 `Viewer` 時透過 `LoadOptions` 提供密碼。 |
| Very large PNG files | DPI 設定過高，導致簡單文件產生過大檔案 | 使用預設 96 DPI，或僅在需要時將 DPI 設為 150–300 的適中值。 |
| Multiple PNG files with unexpected names | `OutputFilePath` 未在每次迴圈中更新 | 確認檔案路徑包含頁碼索引，如上述迴圈所示。 |

## Extending the solution

* **Export to JPEG** – 將 `ImageFormat = ImageFileType.Jpeg`，並在 `OutputFilePath` 中調整副檔名。  
* **Batch conversion** – 使用 `foreach` 迴圈將渲染邏輯包裹起來，遍歷目錄中的所有 `.docx` 檔案。  
* **ASP.NET Core integration** – 從控制器動作回傳 PNG 作為 `FileResult`，實現即時轉換。  

## Conclusion

您現在已掌握如何在 C# 中使用 GroupDocs.Viewer **將 docx 轉換為 png**，並透過抗鋸齒取得銳利的結果。本文從安裝函式庫到處理多頁文件的全流程皆有說明。

## What Should You Learn Next?

以下教學與本指南緊密相關，能進一步深化您對相關 API 的運用，並探索其他實作方式：

- [如何在將 DOCX 轉換為 PNG/JPG 時啟用抗鋸齒](/html/english/net/generate-jpg-and-png-images/how-to-enable-antialiasing-when-converting-docx-to-png-jpg/)
- [在 C# 中將 docx 轉換為 png – 完整步驟指南](/html/english/net/generate-jpg-and-png-images/convert-docx-to-png-in-c-full-step-by-step-guide/)
- [將 docx 匯出為 png – 完整 C# 教學](/html/english/net/generate-jpg-and-png-images/export-docx-as-png-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}