---
category: general
date: 2026-12-30
description: 学习如何使用 Aspose.HTML for Python 将 HTML 转换为 Markdown 并从 HTML 中提取链接。本教程还展示了如何从
  HTML 文件生成 Markdown。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to markdown
- extract links from html
- generate markdown from html
- how to convert html
- convert html file md
language: zh
lastmod: 2026-12-30
og_description: 使用 Aspose.HTML for Python 快速将 HTML 转换为 Markdown。请按照本指南从 HTML 中提取链接并从
  HTML 文件生成 Markdown。
og_image_alt: Code editor showing a Python script that converts an HTML file to a
  Markdown document
og_title: 在 Python 中将 HTML 转换为 Markdown – 完整指南
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to convert html to markdown and extract links from html using
    Aspose.HTML for Python. This tutorial also shows how to generate markdown from
    html files.
  headline: How to convert html to markdown in Python – a step‑by‑step guide
  type: TechArticle
tags:
- HTML conversion
- Markdown
- Python
title: 如何在 Python 中将 HTML 转换为 Markdown – 步骤指南
url: /zh/python/general/how-to-convert-html-to-markdown-in-python-a-step-by-step-gui/
---

# 如何在 Python 中将 html 转换为 markdown – 步骤指南

如果你需要 **将 html 转换为 markdown**，本指南会展示可以直接复制粘贴到项目中的完整代码。无论你是构建静态站点生成器、文档流水线，还是仅仅需要从 html 中提取链接，本文提供的解决方案开箱即用。

你还将看到如何 **从 html 中提取链接** 并使用相同的转换选项 **从 html 生成 markdown**，从而在不编写额外解析器的情况下同时得到干净的 Markdown 文件和 URL 列表。

## 前置条件

在开始之前，请确保你已经：

* 安装了 Python 3.8 或更高版本。
* 安装了 `aspose.html` 包（官方的 Aspose.HTML for Python 库）。使用以下命令安装：

```bash
pip install aspose-html
```

* 在已知目录下准备一个示例 HTML 文件（`sample.html`）。该文件可以包含标题、段落、图片和链接。

## 第一步：加载源 HTML 文档

首先需要创建一个代表源文件的 `HTMLDocument` 对象。该对象让转换器能够完整访问 DOM 树。

```python
from aspose.html import HTMLDocument

# Load the source HTML document from disk
src_doc = HTMLDocument("YOUR_DIRECTORY/sample.html")
```

*此步骤重要原因*：将文档加载到内存后，库会使用与浏览器相同的渲染引擎，确保在转换前能够正确解释复杂的标记（表格、嵌套列表等）。

## 第二步：配置转换选项以 **将 html 转换为 markdown**

Aspose.HTML 提供了 `MarkdownSaveOptions` 类，可对导出内容进行精细调控。本教程重点演示两个功能：

1. **仅导出链接和段落** – 这样输出文件轻量，适合只需要文本内容和 URL 的场景。
2. **Git 风格格式** – `MarkdownFormatter.GIT` 选项生成干净、适合 diff 的 Markdown。

```python
from aspose.html import MarkdownSaveOptions, MarkdownFeatures, MarkdownFormatter

# Set up Markdown conversion options
md_options = MarkdownSaveOptions()
md_options.features = MarkdownFeatures.LINKS | MarkdownFeatures.PARAGRAPHS
md_options.formatter = MarkdownFormatter.GIT
```

*选择这些选项的原因*：  
* `MarkdownFeatures.LINKS` 告诉转换器将每个 `<a>` 元素保留为 `[text](url)` 链接。  
* `MarkdownFeatures.PARAGRAPHS` 保留段落换行，提升可读性。  
* `MarkdownFormatter.GIT` 去除不必要的 HTML 实体，并使用纯文本换行，使结果更适合版本控制系统。

## 第三步：执行转换并 **从 html 中提取链接**

现在调用静态的 `Converter.convert` 方法，传入已加载的文档、目标文件路径以及刚才配置的选项。

```python
from aspose.html import Converter

# Convert the HTML to Markdown and save the result
Converter.convert(src_doc, "YOUR_DIRECTORY/sample.md", md_options)
```

转换完成后，`sample.md` 只包含段落和链接，且采用 Git 风格的 Markdown。因为我们启用了 `MarkdownFeatures.LINKS`，同一过程还能为你提供一份干净的 URL 列表，后续可自行收集使用。

### 快速读取提取的链接

如果希望以编程方式处理这些链接，可以读取生成的 Markdown 并提取其中的 URL：

```python
import re

markdown_path = "YOUR_DIRECTORY/sample.md"
with open(markdown_path, "r", encoding="utf-8") as f:
    markdown_text = f.read()

# Regular expression to match Markdown links: [text](url)
links = re.findall(r'\[.*?\]\((.*?)\)', markdown_text)

print("Extracted links:")
for link in links:
    print(link)
```

*此方法有效的原因*：正则表达式捕获了 Markdown 链接括号之间的所有内容，直接得到一个纯 Python 的 URL 列表，无需额外的 HTML 解析。

## 为 **从 html 生成 markdown** 文件的额外技巧

| 场景 | 推荐的调整 |
|-----------|-------------------|
| **需要图片** | 在 `md_options.features` 中加入 `MarkdownFeatures.IMAGES`。 |
| **保留表格** | 包含 `MarkdownFeatures.TABLES`。 |
| **完整文档转换**（标题、列表、代码块） | 使用 `MarkdownFeatures.ALL` 或者完全省略 `features` 的赋值。 |
| **自定义换行符** | 将 `md_options.new_line_type = NewLineType.UNIX` 设置为 `\n`，或 `NewLineType.WINDOWS` 设置为 `\r\n`。 |

通过这些调整，你可以 **将 html 文件转换为 md**，并精确控制下游工具链所需的细节层级。

## 完整、可运行的示例

下面是一段完整脚本，你可以将其保存为 `convert_html_to_md.py` 并直接运行。脚本包含导入、选项配置、转换以及链接提取，全部集中在一个文件中。

```python
# convert_html_to_md.py
# -------------------------------------------------
# Complete example that converts an HTML file to Markdown,
# extracts all links, and prints them to the console.
# -------------------------------------------------

import re
from aspose.html import (
    HTMLDocument,
    MarkdownSaveOptions,
    MarkdownFeatures,
    MarkdownFormatter,
    Converter,
)

def convert_html_to_markdown(src_path: str, dst_path: str) -> None:
    """
    Loads an HTML file, converts it to Markdown, and saves the result.
    The conversion exports only links and paragraphs using Git‑style formatting.
    """
    # Load the HTML document
    src_doc = HTMLDocument(src_path)

    # Configure conversion options
    md_options = MarkdownSaveOptions()
    md_options.features = MarkdownFeatures.LINKS | MarkdownFeatures.PARAGRAPHS
    md_options.formatter = MarkdownFormatter.GIT

    # Perform the conversion
    Converter.convert(src_doc, dst_path, md_options)

def extract_links_from_markdown(md_path: str) -> list[str]:
    """
    Reads a Markdown file and returns a list of URLs found in link definitions.
    """
    with open(md_path, "r", encoding="utf-8") as f:
        markdown = f.read()
    # Find all occurrences of [text](url)
    return re.findall(r'\[.*?\]\((.*?)\)', markdown)

if __name__ == "__main__":
    source_html = "YOUR_DIRECTORY/sample.html"
    markdown_file = "YOUR_DIRECTORY/sample.md"

    # Convert HTML → Markdown
    convert_html_to_markdown(source_html, markdown_file)
    print(f"Markdown saved to: {markdown_file}")

    # Extract and display links
    links = extract_links_from_markdown(markdown_file)
    print("\nExtracted links:")
    for url in links:
        print(url)
```

### 预期输出

假设 `sample.html` 内容如下：

```html
<p>Welcome to the <a href="https://example.com">example site</a>.</p>
<p>Read the <a href="https://example.com/docs">documentation</a> for details.</p>
```

运行脚本后会生成 `sample.md`：

```markdown
Welcome to the [example site](https://example.com).

Read the [documentation](https://example.com/docs) for details.
```

控制台会输出：

```
Markdown saved to: YOUR_DIRECTORY/sample.md

Extracted links:
https://example.com
https://example.com/docs
```

## 结论

现在你已经掌握了使用 Aspose.HTML for Python **将 html 转换为 markdown**、**从 html 中提取链接**，以及 **从 html 生成仅包含所需内容的 markdown** 文件的完整流程。同样的模式同样适用于更大的项目——只需根据需要调整 `MarkdownFeatures`，即可加入图片、表格或代码块等。

接下来，你可以进一步探索：

* 对整个目录（批量处理）进行 **将 html 转换为 markdown**。  
* 使用 `MarkdownSaveOptions` **从 html 生成 markdown**，并自定义 CSS 处理。  
* 将脚本集成到 CI 流水线中，以保持文档与源 HTML 同步。

尽情尝试这些选项，让库帮你完成繁重的工作，你只需专注于业务逻辑。祝编码愉快！

## 接下来你应该学习什么？

以下教程涵盖了与本指南技术紧密相关的主题，帮助你在自己的项目中进一步掌握 API 功能并探索替代实现方式。每篇资源都提供了完整可运行的代码示例和逐步解释。

- [How to Use Aspose to Convert HTML to Markdown in Python – Complete Guide](/html/english/python/general/how-to-use-aspose-to-convert-html-to-markdown-in-python-comp/)
- [How to convert HTML to markdown with images using Python](/html/english/python/general/how-to-convert-html-to-markdown-with-images-using-python/)
- [How to convert HTML to PDF and HTML to Markdown in Python with Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-and-html-to-markdown-in-python-wi/)