---
category: general
date: 2026-11-30
description: 使用 Python 的简易脚本将 HTML 转换为 PDF。同时学习如何将 HTML 保存为 PNG，并快速生成 PDF。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: zh
lastmod: 2026-11-30
og_description: 使用 Python 将 HTML 转换为 PDF，并将 HTML 保存为 PNG。按照本分步教程，快速从 HTML 生成 PDF 和图像。
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: 将HTML转换为PDF并将HTML保存为PNG – Python指南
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
title: 使用 Python 将 HTML 转换为 PDF 并保存为 PNG – 完整指南
url: /zh/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 将 HTML 转换为 PDF 并在 Python 中保存为 PNG – 完整指南

如果你需要 **实时将 HTML 转换为 PDF**，本教程会提供一个可直接运行的 Python 脚本来实现此功能。此外，你还将学习如何 **将 HTML 保存为 PNG**，从而在不离开代码库的情况下生成同一源文件的图片。

你将会学习如何安装轻量级的包装器、配置底层引擎，并编写几行代码同时处理 PDF 与 PNG 输出。完成后，你只需一次函数调用即可 **从 HTML 生成 PDF** 并 **从 HTML 生成图片**。

## 前置条件

在开始之前，请确保你拥有：

- 已安装 Python 3.8 或更高版本
- 基本的命令行使用经验
- 一个需要转换的 HTML 文件（例如 `report.html`）

无需外部服务；所有操作均在本地完成。

## 第一步：安装所需库

我们将使用 **pdfkit** 生成 PDF，使用 **imgkit** 生成 PNG。两者都是围绕 `wkhtmltopdf`/`wkhtmltoimage` 二进制文件的轻量级 Python 包装器，利用 WebKit 引擎渲染 HTML。

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **为什么选择这些工具？**  
> `wkhtmltopdf` 和 `wkhtmltoimage` 能够像浏览器一样渲染页面，因而能够产生像素级精确的结果。它们还支持 CSS、JavaScript 以及现代 HTML5 特性，是生产环境的可靠选择。

## 第二步：验证二进制文件位置

包装器需要知道 `wkhtmltopdf` 和 `wkhtmltoimage` 可执行文件所在路径。大多数系统的安装程序会将它们放入 `PATH`，但你也可以显式指定路径。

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

> **提示：** 如果二进制文件已经在你的 `PATH` 中，可以省略显式路径，直接使用 `pdfkit.configuration()`（不带参数）。

## 第三步：编写可复用的转换函数

下面是一个简洁的函数，它接受 HTML 文件路径并同时生成 PDF 与 PNG。该函数演示了 **将 HTML 保存为 PDF** 与 **将 HTML 保存为 PNG** 的单次调用方式。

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

### 关键部分说明

- **文件存在性检查** – 当 HTML 路径错误时防止静默失败。  
- **`enable-local-file-access`** – 当 HTML 引用了本地 CSS 或图片时必需。  
- **独立的选项字典** – 让你对 PDF 与 PNG 的生成进行细粒度控制。  
- **异常处理** – 抛出明确的错误信息，便于在 CI 流水线中调试。

## 第四步：运行转换脚本

创建一个小的驱动脚本（或交互式运行），指向你的 HTML 文件及期望的输出位置。

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

执行脚本时：

```bash
python convert_html.py
```

你应当看到：

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

两个文件会出现在指定目录中，准备好进行后续处理（例如邮件附件、归档存储或 Web 服务）。

## 第五步：验证输出（可选）

你可以使用几行 Python 代码快速确认结果：

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

非零文件大小表示转换成功。使用任意 PDF 查看器打开 PDF，使用图像编辑器打开 PNG，检查布局是否与原始 HTML 相符。

## 边缘情况与常见陷阱

| 情况                                     | 解决方案                                                                                     |
|---------------------------------------- |----------------------------------------------------------------------------------------------|
| HTML 使用相对 URL 引用资源               | 在包含 HTML 的目录下运行脚本，或在选项中设置 `base_url`。                                   |
| 大页面导致内存激增                       | 添加 `--javascript-delay` 或 `--zoom` 选项以控制渲染。                                      |
| 服务器缺少字体                           | 安装所需的字体包，或在 HTML 中通过 `<link>` 嵌入网络字体。                                 |
| 转换出现 “exit status 1” 错误            | 确保已设置 `enable-local-file-access`；同时检查 wkhtml 二进制文件是否可执行。            |

## 专业技巧：批量转换

如果需要为数十个文件 **从 HTML 生成 PDF**，可以将 `convert_html` 调用包装在循环中：

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

该模式可以轻松扩展到成千上万的文档，只需极少的代码改动。

## 结论

现在，你已经掌握了一种可靠、跨平台的方式，使用 Python **将 HTML 转换为 PDF** 并 **将 HTML 保存为 PNG**。单一的 `convert_html` 函数展示了 **将 HTML 保存为 PDF** 与 **将 HTML 保存为 PNG**，而配套的设置则阐释了 **从 HTML 生成 PDF** 与 **从 HTML 生成图片** 的完整、可复现流程。

接下来，你可以进一步探索以下高级主题：

- 为 PDF 添加页眉/页脚（`pdf_options["header-html"]`、`pdf_options["footer-html"]`）  
- 渲染包含 JavaScript 动态图表的页面（`pdf_options["javascript-delay"]`）  
- 使用 `concurrent.futures` 并行化批量任务  

欢迎尝试不同的选项、嵌入自定义 CSS，或将脚本集成到接受 HTML 负载的 Web 服务中。

## 接下来该学习什么？

以下教程涵盖了与本指南紧密相关的主题，帮助你进一步掌握 API 功能并探索替代实现方式，每篇都提供完整可运行的代码示例和逐步解释。

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}