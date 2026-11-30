---
category: general
date: 2026-11-30
description: 學習如何在 Python 中建立 SVG 文件、設定填色，並儲存 SVG 檔案，以匯出標誌為 SVG。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: zh-hant
lastmod: 2026-11-30
og_description: 使用 Python 建立 SVG 文件，設定填色，並儲存 SVG 檔案，輕鬆幾步即可匯出標誌為 SVG。
og_image_alt: Diagram showing a created SVG document with a logo
og_title: 在 Python 中建立 SVG 文件 – 步驟教學
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Learn how to create SVG document, set fill color SVG, and save SVG
    file in Python to export a logo as SVG.
  headline: How to create SVG document and export a logo with Python
  type: TechArticle
tags:
- SVG
- Python
- graphics
title: 如何使用 Python 建立 SVG 文件並匯出標誌
url: /zh-hant/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Python 建立 SVG 文件並匯出商標

如果你需要以程式方式 **create SVG document**，本指南會一步步說明。你將會看到如何 **set fill color SVG**、加入基本形狀，並 **save SVG file**，從而 **export logo as SVG** 以供網站或列印使用。

即時產生向量圖形可免除手動設計工具的需求。完成本教學後，你將擁有一個可重複使用的 Python 函式，能產生任意尺寸的乾淨 SVG 商標。

## 前置條件

在開始之前，請確保你已具備：

* 已安裝 Python 3.8+  
* `svgwrite` 函式庫 (`pip install svgwrite`) – 輕量級的 SVG 產生函式庫  
* 對 Python 函式與檔案路徑有基本了解  

不需要其他系統相依性。

## 步驟 1：使用 svgwrite 建立 SVG 文件

第一步是實例化 `svgwrite.Drawing` 物件。此物件代表整個 SVG 檔案，並提供加入形狀、文字及其他向量元素的方法。

```python
import svgwrite
from pathlib import Path

def create_svg_document(filename: str, size: tuple[int, int] = (200, 200)) -> svgwrite.Drawing:
    """
    Returns a new SVG document ready for drawing.

    Args:
        filename: Path where the SVG will be saved.
        size: Width and height of the canvas in pixels.

    Returns:
        An svgwrite.Drawing instance.
    """
    # The `profile='tiny'` flag keeps the output lightweight for logos.
    dwg = svgwrite.Drawing(filename=filename, size=size, profile='tiny')
    return dwg
```

*Why this matters*：初始化文件可將繪圖上下文隔離，使你能在多個商標或圖示間重複使用相同函式，而不必重新定義樣板程式碼。

## 步驟 2：設定 fill color SVG 並加入形狀

商標通常由簡單的幾何形狀組成。以下示範繪製藍色圓形與白色矩形，展示每個元素的 **set fill color SVG**。

```python
def add_logo_elements(dwg: svgwrite.Drawing) -> None:
    """
    Draws a sample logo consisting of a circle and a rectangle.

    The circle uses a custom fill color, while the rectangle uses the default (none).
    """
    # Center the circle in the canvas
    circle = dwg.circle(center=('50%', '50%'), r=60)
    # set fill color SVG – blue with 80% opacity
    circle.fill(color='#1E90FF', opacity=0.8)
    dwg.add(circle)

    # Add a white rectangle on top of the circle
    rect = dwg.rect(insert=('30%', '30%'), size=('40%', '40%'))
    rect.fill(color='white')
    dwg.add(rect)
```

*Why this matters*：明確設定填色可確保在瀏覽器與向量編輯器中的渲染一致性。`fill` 方法接受任意 CSS 顏色字串，讓你精確匹配品牌調色板。

## 步驟 3：將 SVG 檔案儲存至磁碟

在完成圖形建構後，你需要 **save SVG file**，以便讓瀏覽器、設計工具或 CI 流程使用。

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

`svgwrite.Drawing.save()` 方法會寫入 UTF‑8 編碼的 `.svg` 檔案。由於檔名在建立文件時已提供，輸出位置因而是確定的。

## 完整範例：Export logo as SVG

將上述步驟組合起來，即可得到一個可直接呼叫的例程，只需一行程式碼即可 **export logo as SVG**。

```python
def export_logo_as_svg(output_dir: Path, filename: str = "logo.svg") -> Path:
    """
    Generates a simple logo and saves it as an SVG file.

    Returns the path to the created file.
    """
    output_path = output_dir / filename
    dwg = create_svg_document(str(output_path))
    add_logo_elements(dwg)
    save_svg(dwg)
    return output_path

# ------------------------------------------------------------------
# Usage example
if __name__ == "__main__":
    # Choose a directory where you have write permission
    target_dir = Path.cwd() / "generated_svgs"
    target_dir.mkdir(parents=True, exist_ok=True)

    svg_path = export_logo_as_svg(target_dir)
    print(f"✅ SVG logo created at: {svg_path.resolve()}")
```

### 預期輸出

執行腳本會產生 `generated_svgs/logo.svg` 檔案，其內容類似於：

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

在瀏覽器中開啟該檔案會顯示藍色圓形覆蓋白色方形——正是我們腳本所產生的商標。

![顯示已建立 SVG 文件與商標的示意圖](logo-preview.svg){alt="顯示已建立 SVG 文件與商標的示意圖"}

## 常見變化與邊緣情況

| 情境 | 如何調整程式碼 |
|-----------|-----------------------|
| **不同的畫布尺寸** | 將自訂的 `size` 元組傳入 `create_svg_document`，例如 `(400, 400)`。 |
| **多種顏色** | 對每個形狀呼叫 `element.fill(color='…')`；亦可透過 `svgwrite.gradients` 使用漸層。 |
| **透明背景** | 在根 `<svg>` 元素上省略任何 `fill`；預設即為透明。 |
| **嵌入文字** | 使用 `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`。 |
| **批次產生** | 對檔名清單迴圈，對每個檔案呼叫 `export_logo_as_svg`，重複使用相同的繪圖邏輯。 |

**Pro tip**：在 CI 流程中大量產生 SVG 時，設定 `profile='tiny'` 可將檔案大小控制在 5 KB 以下，從而加速後續處理。

## 結論

現在你已了解如何使用 Python 的 `svgwrite` 函式庫 **create SVG document**、**set fill color SVG**，以及 **save SVG file** 以 **export logo as SVG**。完整解決方案已封裝於可重複使用的函式中，便於整合至網路服務、自動化建置腳本或桌面工具。

接下來，你可以探索：

* 加入使用 `<animate>` 元素的 **how to generate SVG** 動畫  
* 使用 `cairosvg` 即時將 SVG 轉換為 PNG  
* 將產生的 SVG 直接嵌入 HTML 範本，以實現動態品牌化  

歡迎隨意嘗試不同的形狀、顏色與尺寸——向量圖形提供無限的可伸縮性且不會失真。祝程式開發愉快！

## 接下來該學什麼？

以下教學涵蓋與本指南緊密相關的主題，並以此為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助你精通更多 API 功能，並在自己的專案中探索替代實作方式。

- [建立 SVG 文件 – 加入圓形並儲存為 SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Python 中的建立 SVG 文件 – SVG 轉 PNG 指南](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [載入 SVG 檔案 Python – 匯出、嵌入與轉換完整指南](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}