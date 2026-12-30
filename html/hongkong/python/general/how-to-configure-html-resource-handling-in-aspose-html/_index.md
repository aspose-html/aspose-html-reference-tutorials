---
category: general
date: 2026-12-30
description: 學習使用 Aspose.HTML 配置 HTML 資源處理。限制嵌套資源深度，並使用 HtmlSaveOptions 高效儲存文件。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- configure HTML resource handling
- resource handling options
- HtmlSaveOptions
- nested resource depth
- HTMLDocument save
language: zh-hant
lastmod: 2026-12-30
og_description: 在 Aspose.HTML 中設定 HTML 資源處理，以限制巢狀資源深度。遵循本完整指南，可有效率地儲存 HTML。
og_image_alt: Code view illustrating how to configure HTML resource handling with
  Aspose.HTML
og_title: 設定 HTML 資源處理 – Aspose.HTML 一步一步指南
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  headline: How to configure HTML resource handling in Aspose.HTML
  type: TechArticle
- description: Learn to configure HTML resource handling with Aspose.HTML. Limit nested
    resource depth and save documents efficiently using HtmlSaveOptions.
  name: How to configure HTML resource handling in Aspose.HTML
  steps:
  - name: Sets a depth limit of five levels for resource handling.
    text: Sets a depth limit of five levels for resource handling.
  - name: Embeds all allowed resources directly into the output HTML.
    text: Embeds all allowed resources directly into the output HTML.
  - name: Loads `big.html` from the specified directory.
    text: Loads `big.html` from the specified directory.
  - name: Saves the processed file as `out.html`, respecting the depth limit.
    text: Saves the processed file as `out.html`, respecting the depth limit.
  type: HowTo
tags:
- Aspose.HTML
- HTML processing
- .NET
title: 如何在 Aspose.HTML 中配置 HTML 資源處理
url: /zh-hant/python/general/how-to-configure-html-resource-handling-in-aspose-html/
---

# 如何在 Aspose.HTML 中配置 HTML 資源處理

如果您需要為大型網頁 **配置 HTML 資源處理**，本指南將向您展示具體步驟。透過限制巢狀資源深度，您可以防止無止盡的下載，並使輸出檔案保持可預測。

在本教學中，您將了解如何使用 **ResourceHandlingOptions**、將其附加至 **HtmlSaveOptions**，最後以設定好的限制儲存 `HTMLDocument`。不需要任何外部工具——只需 Aspose.HTML for .NET 函式庫。

## 前置條件

在開始之前，請確保您已具備：

* .NET 6.0 或更新版本已安裝  
* 擁有 **Aspose.HTML for .NET** 的授權或免費評估版  
* 使用 Visual Studio 2022 等 IDE（任何支援 C# 的編輯器皆可）  

以下程式碼片段假設您已將 `Aspose.Html` NuGet 套件加入專案：

```bash
dotnet add package Aspose.Html
```

## 步驟 1：建立並設定 **resource handling options**

首先需要實例化 `ResourceHandlingOptions` 物件，並設定 `MaxHandlingDepth`。此屬性告訴儲存程式在停止前要追蹤多少層級的連結資源（圖片、CSS、腳本等）。

```csharp
using Aspose.Html;
using Aspose.Html.Saving;

// Step 1 – configure resource handling
var handlingOptions = new ResourceHandlingOptions
{
    // Stop after 5 levels of nested resources.
    MaxHandlingDepth = 5
};
```

*為什麼這很重要：* 大型 HTML 頁面常會引用其他頁面，而這些頁面又會再引用更多資源。若未設定深度限制，儲存程式可能會遍歷整個網路，導致記憶體不足錯誤或產生過大的輸出檔案。將 `MaxHandlingDepth` 設為合理的數值，例如 **5**，即可在完整性與效能之間取得平衡。

## 步驟 2：將選項附加至 **HtmlSaveOptions**

接著，建立 `HtmlSaveOptions` 實例，並指派剛才設定好的 `ResourceHandlingOptions`。`HtmlSaveOptions` 控制文件寫入磁碟的方式，包括資源是嵌入、外部儲存或忽略。

```csharp
// Step 2 – attach the handling options to save options
var saveOptions = new HtmlSaveOptions
{
    ResourceHandlingOptions = handlingOptions,
    // Optional: embed all resources into the HTML file.
    EmbedResources = true
};
```

*為什麼這很重要：* 透過將 `ResourceHandlingOptions` 連結至 `HtmlSaveOptions`，可確保在儲存過程中遵守深度限制。`EmbedResources` 旗標為可選項，但在需要單一自包含 HTML 檔案時常很有用。

## 步驟 3：載入來源 HTML 文件並以設定好的選項儲存

現在使用 `HTMLDocument` 載入原始 HTML 檔案，並呼叫 `Save`，傳入 `HtmlSaveOptions`。儲存程式會遵守先前定義的最大處理深度。

```csharp
// Step 3 – load and save the document using the configured options
var sourcePath = @"YOUR_DIRECTORY\big.html";
var outputPath = @"YOUR_DIRECTORY\out.html";

var document = new HTMLDocument(sourcePath);
document.Save(outputPath, saveOptions);
```

*為什麼這很重要：* 這一次呼叫即完成繁重工作——解析來源、下載至設定深度的連結資源，並寫入最終的 HTML。由於您已 **配置 HTML 資源處理**，操作快速完成且輸出大小可控。

### 預期輸出

執行程式後，`out.html` 會包含：

* `big.html` 的原始標記  
* 所有深度至五層的資源（圖片、CSS、字型等），若 `EmbedResources` 為 `true` 則直接嵌入  
* 不會有超過第五層的資源參照，避免斷裂或無止盡的下載  

在瀏覽器中開啟 `out.html`，確認頁面正確呈現，且不會對更深層的資源發出外部網路請求。

## 常見變化與邊緣情況

| 情況 | 如何調整程式碼 |
|-----------|-----------------------|
| **您想忽略所有外部資源** | Set `saveOptions.EmbedResources = false` and optionally `saveOptions.ResourceSavingMode = ResourceSavingMode.NoResources`. |
| **特定專案需要不同的深度** | Change `handlingOptions.MaxHandlingDepth` to the required number (e.g., `2` for shallow saves). |
| **將儲存目標改為記憶體串流而非檔案** | Replace `document.Save(outputPath, saveOptions);` with `using var stream = new MemoryStream(); document.Save(stream, saveOptions);` |
| **在 .NET Core 上執行且未持有授權** | Use the free evaluation mode; the API usage stays the same. |
| **批次處理大量 HTML 檔案** | Wrap the three‑step logic in a `foreach` loop and reuse the same `saveOptions` object to avoid redundant allocations. |

**小技巧：** 若儲存後發現圖片遺失，請提升 `MaxHandlingDepth`，或檢查來源 HTML 中是否有深度巢狀的 `<iframe>` 或 CSS `@import` 陳述式，可能超出限制。

## 完整、可執行範例

以下是一個完整的主控台應用程式，示範整個工作流程。將程式碼複製到新的 `.csproj` 中並執行。

```csharp
using System;
using Aspose.Html;
using Aspose.Html.Saving;

namespace HtmlResourceHandlingDemo
{
    class Program
    {
        static void Main()
        {
            // Configure resource handling – stop after 5 levels.
            var handlingOptions = new ResourceHandlingOptions
            {
                MaxHandlingDepth = 5
            };

            // Prepare save options and attach the handling configuration.
            var saveOptions = new HtmlSaveOptions
            {
                ResourceHandlingOptions = handlingOptions,
                EmbedResources = true   // Produce a single self‑contained HTML file.
            };

            // Paths – modify to point to your actual files.
            string sourcePath = @"YOUR_DIRECTORY\big.html";
            string outputPath = @"YOUR_DIRECTORY\out.html";

            // Load the source document.
            var document = new HTMLDocument(sourcePath);

            // Save using the configured options.
            document.Save(outputPath, saveOptions);

            Console.WriteLine($"Document saved to {outputPath} with max handling depth {handlingOptions.MaxHandlingDepth}.");
        }
    }
}
```

**此程式的功能：**

1. 設定資源處理的深度上限為五層。  
2. 將所有允許的資源直接嵌入輸出 HTML。  
3. 從指定目錄載入 `big.html`。  
4. 將處理後的檔案儲存為 `out.html`，遵守深度限制。  

執行程式後，於任何瀏覽器開啟 `out.html`。您應該會看到頁面與原始完全相同，但不會對超過五層的資源發出任何網路請求。

## 結論

現在您已了解如何在 Aspose.HTML 中 **配置 HTML 資源處理**、限制巢狀資源深度，並有效地儲存文件。透過建立 `ResourceHandlingOptions` 物件、將其附加至 `HtmlSaveOptions`，以及在呼叫 `HTMLDocument.Save` 時使用這些選項，您即可完整掌控外部資產的處理方式。

接下來，您可以探索：

* **微調資源儲存模式**（例如 `ResourceSavingMode.External`）  
* **壓縮嵌入資源** 以減少檔案大小  
* **使用平行處理批次處理多個 HTML 檔案**，以應對大規模遷移  

嘗試不同的 `MaxHandlingDepth` 值與嵌入策略，找出符合您專案效能與檔案大小需求的最佳平衡。祝開發愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南技術緊密相關的主題，並在此基礎上延伸。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助您精通更多 API 功能，並在專案中探索替代實作方式。

- [Aspose HTML 自訂資源處理器 – 儲存至串流指南](/html/english/net/advanced-features/custom-resource-handler-in-aspose-html-save-to-stream-guide/)
- [如何在 Python 中使用 Aspose.HTML 限制巢狀資源深度](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)
- [在 Python 中建立資源處理選項並載入 HTML 文件](/html/english/python/general/create-resource-handling-options-and-load-an-html-document-i/)