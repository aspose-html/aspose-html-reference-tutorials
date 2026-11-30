---
category: general
date: 2026-11-30
description: 使用 Python 透過簡單腳本將 HTML 轉換為 PDF。亦可學習如何將 HTML 儲存為 PNG，並快速從 HTML 產生 PDF。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: zh-hant
lastmod: 2026-11-30
og_description: 使用 Python 將 HTML 轉換為 PDF，並將 HTML 儲存為 PNG。跟隨此一步一步的教學，快速從 HTML 產生 PDF
  與圖片。
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: 將 HTML 轉換為 PDF 並將 HTML 儲存為 PNG – Python 指南
schemas:
- author: Aspose
  dateModified: '2026-11-30'
  description: Convert HTML to PDF using Python with a simple script. Also learn how
    to save HTML as PNG and generate PDF from HTML quickly.
  headline: Convert HTML to PDF and save HTML as PNG in Python – complete guide
  type: TechArticle
tags:
- html conversion
- pdf generation
- image generation
title: 將 HTML 轉換為 PDF 並將 HTML 儲存為 PNG（使用 Python）— 完整指南
url: /zh-hant/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 在 Python 中將 HTML 轉換為 PDF 並將 HTML 儲存為 PNG – 完整指南

如果你需要即時 **convert HTML to PDF**，本教學會示範一個可直接執行的 Python 程式碼，正好完成此工作。另外，你也會看到如何 **save HTML as PNG**，讓你能在不離開程式碼庫的情況下，從相同的來源檔案產生圖片。

你將會一步步安裝輕量級的 wrapper、設定底層引擎，並撰寫少量程式碼同時處理 PDF 與 PNG 輸出。完成後，你只需一次函式呼叫，即可 **generate PDF from HTML** 與 **generate image from HTML**。

## 前置條件

- 已安裝 Python 3.8 或更新版本
- 基本的命令列操作知識
- 想要轉換的 HTML 檔案（例如 `report.html`）

不需要任何外部服務；所有操作皆在本機執行。

## 步驟 1：安裝所需函式庫

我們將使用 **pdfkit** 產生 PDF，使用 **imgkit** 產生 PNG。兩者皆是薄層的 Python wrapper，封裝 `wkhtmltopdf`/`wkhtmltoimage` 二進位檔，利用 WebKit 引擎渲染 HTML。

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **為什麼選擇這些工具？**  
> `wkhtmltopdf` 與 `wkhtmltoimage` 能產生像素完美的結果，因為它們會如同瀏覽器般完整渲染頁面。它們亦支援 CSS、JavaScript 以及現代 HTML5 功能，使其在正式環境中相當可靠。

## 步驟 2：驗證二進位檔位置

wrapper 必須知道 `wkhtmltopdf` 與 `wkhtmltoimage` 可執行檔所在位置。大多數系統會將它們安裝至 `PATH`，但你也可以自行指定完整路徑。

```python
import pdfkit
import imgkit
import os

# Detect the platform‑specific binary locations
if os.name == "nt":  # Windows
    WKHTMLTOPDF_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltopdf.exe"
    WKHTMLTOIMAGE_PATH = r"C:\Program Files\wkhtmltopdf\bin\wkhtmltoimage.exe"
else:  # macOS / Linux
    WKHTMLTOPDF_PATH = "/usr/local/bin/wkhtmltopdf"
    WKHTMLTOIMAGE_PATH = "/usr/local/bin/wkhtmltoimage"

# Create configuration objects for pdfkit and imgkit
pdf_config = pdfkit.configuration(wkhtmltopdf=WKHTMLTOPDF_PATH)
img_config = imgkit.config(wkhtmltoimage=WKHTMLTOIMAGE_PATH)
```

> **提示：** 若二進位檔已在 `PATH` 中，你可以省略明確路徑，直接使用 `pdfkit.configuration()`（不帶參數）。

## 步驟 3：撰寫可重複使用的轉換函式

以下是一個精簡函式，接受 HTML 檔案路徑，並同時產生 PDF 與 PNG。它在一次呼叫中示範 **save HTML as PDF** 與 **save HTML as PNG**。

```python
def convert_html(input_html: str, output_pdf: str, output_png: str) -> None:
    """
    Convert an HTML document to PDF and PNG.

    Args:
        input_html: Path to the source HTML file.
        output_pdf: Desired path for the generated PDF.
        output_png: Desired path for the generated PNG image.

    Raises:
        FileNotFoundError: If ``input_html`` does not exist.
        RuntimeError: If the conversion tools return a non‑zero exit code.
    """
    if not os.path.isfile(input_html):
        raise FileNotFoundError(f"HTML source not found: {input_html}")

    # 1️⃣ Save HTML as PDF
    pdf_options = {
        "enable-local-file-access": None,  # allow loading local CSS/JS
        "quiet": ""                         # suppress console output
    }
    try:
        pdfkit.from_file(input_html, output_pdf, options=pdf_options, configuration=pdf_config)
        print(f"✅ PDF saved to {output_pdf}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PDF: {e}")

    # 2️⃣ Save HTML as PNG
    png_options = {
        "format": "png",
        "quality": "100",
        "enable-local-file-access": None,
        "quiet": ""
    }
    try:
        imgkit.from_file(input_html, output_png, options=png_options, config=img_config)
        print(f"✅ PNG saved to {output_png}")
    except OSError as e:
        raise RuntimeError(f"Failed to generate PNG: {e}")
```

### 主要部分說明

- **File existence check** – 防止在 HTML 路徑錯誤時靜默失敗。
- **`enable-local-file-access`** – 當 HTML 參照本機 CSS 或圖片時必須啟用。
- **Separate option dictionaries** – 讓你能細緻控制 PDF 與 PNG 的產生選項。
- **Exception handling** – 顯示清晰的錯誤訊息，對於 CI pipeline 的除錯相當重要。

## 步驟 4：執行轉換腳本

建立一個小型驅動腳本（或以互動方式執行），指向你的 HTML 檔案與目標輸出位置。

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

執行腳本時：

```bash
python convert_html.py
```

你應該會看到：

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

兩個檔案會出現在指定的目錄中，隨時可供後續處理（例如電郵附件、歸檔儲存或網路服務）。

## 步驟 5：驗證輸出（可選）

你可以使用幾個 Python 檢查快速驗證結果：

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

非零檔案大小表示轉換成功。使用任何 PDF 閱讀器開啟 PDF，使用圖像編輯器開啟 PNG，確認版面與原始 HTML 相符。

## 邊緣情況與常見陷阱

| Situation                               | Solution                                                                                     |
|---------------------------------------- |----------------------------------------------------------------------------------------------|
| HTML 使用相對 URL 取得資源               | 從包含 HTML 的目錄執行腳本，或在選項中設定 `base_url`。                                        |
| 大型頁面導致記憶體激增                   | 加入 `--javascript-delay` 或 `--zoom` 選項以控制渲染。                                         |
| 伺服器缺少字型                           | 安裝所需的字型套件，或在 HTML 中透過 `<link>` 嵌入網路字型。                                   |
| 轉換失敗並顯示 “exit status 1”          | 確保已設定 `enable-local-file-access`；同時檢查 wkhtml 二進位檔是否具可執行權限。            |

## 專業提示：批次轉換

如果你需要為數十個檔案 **generate PDF from HTML**，可將 `convert_html` 呼叫包在迴圈中：

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

此模式可輕鬆擴展至上千份文件，且僅需少量程式碼變更。

## 結論

現在你已擁有一套可靠、跨平台的方式，使用 Python **convert HTML to PDF** 與 **save HTML as PNG**。單一的 `convert_html` 函式同時示範 **save HTML as PDF** 與 **save HTML as PNG**，而前置設定則清楚且可重現地說明 **generate PDF from HTML** 與 **generate image from HTML**。

接下來，你可以探索以下進階主題：

- 在 PDF 中加入頁首/頁尾 (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- 使用 JavaScript 驅動的圖表渲染頁面 (`pdf_options["javascript-delay"]`)
- 使用 `concurrent.futures` 平行化批次工作

歡迎嘗試不同的選項、嵌入自訂 CSS，或將此腳本整合至接受 HTML 輸入的 Web 服務中。

## 接下來該學什麼？

以下教學涵蓋與本指南密切相關的主題，並以此技術為基礎。每個資源皆提供完整可執行的程式碼範例與逐步說明，協助你精通更多 API 功能，並在專案中探索其他實作方式。

- [在 Python 中將 HTML 轉換為 PDF – 完整步驟指南](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [如何使用 Aspose 在 Python 中將 HTML 儲存為 PDF](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [如何使用 Aspose.HTML 在 Python 中將 HTML 轉換為 PDF](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}