---
category: general
date: 2026-12-30
description: 使用 Python 的 Converter 将 HTML 转换为 Markdown，限制递归深度，并学习如何配置 markdown 选项，以高效地将
  HTML 保存为 Markdown。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to markdown
- save html as markdown
- how to convert html
- limit recursion depth
- how to configure markdown
language: zh
lastmod: 2026-12-30
og_description: 通过配置 Markdown 选项并限制递归深度，将 HTML 转换为 Markdown。本指南向您展示如何高效地将 HTML 保存为
  Markdown。
og_image_alt: Screenshot of Python code converting an HTML file to a Markdown file
og_title: 将 HTML 转换为 Markdown – 带深度限制的完整指南
schemas:
- author: GroupDocs
  dateModified: '2026-12-30'
  description: Convert HTML to Markdown using Python's Converter, limit recursion
    depth, and learn how to configure markdown options to save HTML as markdown efficiently.
  headline: How to convert HTML to Markdown with recursion depth control
  type: TechArticle
- description: Convert HTML to Markdown using Python's Converter, limit recursion
    depth, and learn how to configure markdown options to save HTML as markdown efficiently.
  name: How to convert HTML to Markdown with recursion depth control
  steps:
  - name: Prerequisites
    text: '* Python 3.8+ installed on your machine. * Basic familiarity with HTML
      and Markdown. * Access to the `groupdocs-conversion` (or similar) library that
      provides `MarkdownSaveOptions`, `ResourceHandlingOptions`, `Converter`, and
      `HTMLDocument`. Install it with:'
  - name: Why configure `ResourceHandlingOptions`?
    text: When an HTML file includes images that reference other HTML files (or CSS
      that imports more HTML), the converter may recurse indefinitely. Setting a recursion
      limit prevents stack overflow errors and keeps the conversion fast.
  - name: Expected output
    text: 'Running the script creates `doc.md` in the same directory. Open it with
      any text editor to see clean Markdown, for example:'
  - name: How the script answers common questions
    text: '* **How to convert HTML?** – Use `Converter.convert` with `HTMLDocument`
      and a `.md` target. * **How to save HTML as markdown?** – Provide a `.md` filename
      as the output argument. * **How to configure markdown?** – Adjust `MarkdownSaveOptions`
      (e.g., `use_atx_headings`). * **How to limit recursion d'
  - name: What’s next?
    text: '* Explore other output formats (PDF, DOCX) using the same `Converter` pattern.
      * Automate batch conversion for whole directories. * Combine this script with
      a static site generator to transform legacy HTML blogs into Markdown‑first workflows.'
  type: HowTo
tags:
- HTML conversion
- Markdown
- Python
title: 如何在递归深度控制下将 HTML 转换为 Markdown
url: /zh/python/general/how-to-convert-html-to-markdown-with-recursion-depth-control/
---

# 如何在递归深度受控的情况下将 HTML 转换为 Markdown

如果您需要 **将 HTML 转换为 Markdown**，本指南将带您完成一个完整、可直接运行的解决方案。您将看到如何 **将 HTML 保存为 Markdown**、配置 Markdown 转换，并安全地限制递归深度以避免无限循环。

本教程涵盖了从安装所需包到自定义转换管道的所有内容。完成后，您将拥有一个脚本，能够将任意 `.html` 文件转换为干净的 `.md` 文件，同时对资源处理保持控制。

## 您将学到的内容

* 如何使用 `Converter` 类 **转换 HTML**。
* 正确配置 markdown 选项（如资源处理）的方式。
* 为什么以及如何在源 HTML 包含嵌套资源时 **限制递归深度**。
* 一个完整、可运行的 Python 示例，您可以直接放入项目中使用。
* 常见陷阱（例如循环图片引用）和最佳实践提示。

### 前置条件

* 在您的机器上已安装 Python 3.8+。
* 对 HTML 和 Markdown 有基本了解。
* 能够访问提供 `MarkdownSaveOptions`、`ResourceHandlingOptions`、`Converter` 和 `HTMLDocument` 的 `groupdocs-conversion`（或类似）库。使用以下命令安装：

```bash
pip install groupdocs-conversion
```

> **小贴士：** 如果您使用虚拟环境，请在安装包之前激活它，以保持依赖隔离。

## 第一步：导入所需类

首先，将转换类导入作用域。库的命名空间可能因包版本略有不同，但核心类保持不变。

```python
from groupdocs.conversion import Converter, MarkdownSaveOptions, ResourceHandlingOptions, HTMLDocument
```

* `Converter` 执行实际的格式转换。
* `MarkdownSaveOptions` 让您定制 Markdown 输出。
* `ResourceHandlingOptions` 控制嵌入资源（图片、CSS 等）的处理方式。
* `HTMLDocument` 包装源文件，以便转换器读取。

## 第二步：创建并配置 markdown 选项

配置 markdown 即是回答 **如何配置 markdown** 的地方。您可以设置换行、标题样式，最重要的是，决定转换器如何处理外部资源。

```python
# Step 2: Create options for saving as Markdown
markdown_options = MarkdownSaveOptions()

# Optional: customize markdown formatting (e.g., use ATX headings)
markdown_options.use_atx_headings = True
```

### 为什么要配置 `ResourceHandlingOptions`？

当 HTML 文件包含引用其他 HTML 文件的图片（或导入更多 HTML 的 CSS）时，转换器可能会无限递归。设置递归限制可以防止栈溢出错误，并保持转换速度。

```python
# Step 3: Configure resource handling to limit recursion depth
resource_opts = ResourceHandlingOptions()
resource_opts.max_handling_depth = 3   # stop after three nested levels
markdown_options.resource_handling_options = resource_opts
```

* `max_handling_depth` 是 **限制递归深度** 的参数。深度设为 `3` 对大多数文档有效，同时能防止循环引用。

## 第三步：执行转换

现在您已经准备好 **将 HTML 转换为 Markdown**。提供源 HTML 路径、目标 Markdown 路径以及刚才构建的选项。

```python
# Step 4: Convert the HTML document to Markdown using the configured options
source_path = "YOUR_DIRECTORY/doc.html"
output_path = "YOUR_DIRECTORY/doc.md"

Converter.convert(
    HTMLDocument(source_path),
    output_path,
    markdown_options
)

print(f"✅ Conversion complete: '{output_path}' created.")
```

### 预期输出

运行脚本后会在同一目录下生成 `doc.md`。使用任意文本编辑器打开，即可看到干净的 Markdown，例如：

```markdown
# Sample Document

This is a paragraph extracted from the original HTML.

![Sample image](images/sample.png)
```

如果 HTML 中包含嵌套资源，转换器将在三层后停止，留下更深层的引用未处理——这正是 **限制递归深度** 设置所保证的效果。

## 第四步：验证结果并处理边缘情况

转换完成后，您可能需要：

1. **检查缺失的图片** – 脚本会为任何未能处理的资源记录警告。
2. **验证 Markdown 语法** – 如 `markdownlint` 等工具可以自动标记问题。
3. **调整深度** – 如果发现内容被截断，可将 `max_handling_depth` 提升至 `5` 或 `10`。

```bash
pip install markdownlint
markdownlint YOUR_DIRECTORY/doc.md
```

> **注意：** 循环的 CSS 导入仍可能触发递归警告，即使设置了深度限制。如果出现意外警告，请检查 HTML 源码。

## 快速复制‑粘贴的完整脚本

下面是实现上述所有步骤的完整、独立的 Python 程序。将其保存为 `html_to_md.py`，然后使用 `python html_to_md.py` 运行。

```python
#!/usr/bin/env python3
"""
Convert HTML to markdown with controlled recursion depth.

This script demonstrates:
- How to convert HTML (save html as markdown)
- How to configure markdown options
- How to limit recursion depth safely
"""

from groupdocs.conversion import Converter, MarkdownSaveOptions, ResourceHandlingOptions, HTMLDocument
import os
import sys

def convert_html_to_md(src_html: str, dst_md: str, depth: int = 3) -> None:
    """Convert an HTML file to Markdown while limiting resource recursion."""
    if not os.path.isfile(src_html):
        sys.exit(f"❌ Source file not found: {src_html}")

    # 1️⃣ Create markdown options
    md_options = MarkdownSaveOptions()
    md_options.use_atx_headings = True  # optional style preference

    # 2️⃣ Configure recursion depth
    res_opts = ResourceHandlingOptions()
    res_opts.max_handling_depth = depth
    md_options.resource_handling_options = res_opts

    # 3️⃣ Run the conversion
    Converter.convert(HTMLDocument(src_html), dst_md, md_options)
    print(f"✅ Successfully saved markdown to '{dst_md}' (depth limit = {depth})")

if __name__ == "__main__":
    # Adjust these paths as needed
    source_html = "YOUR_DIRECTORY/doc.html"
    output_md = "YOUR_DIRECTORY/doc.md"

    # You can change the depth limit here
    recursion_limit = 3

    convert_html_to_md(source_html, output_md, recursion_limit)
```

### 脚本如何回答常见问题

* **如何转换 HTML？** – 使用 `Converter.convert` 搭配 `HTMLDocument` 并指定 `.md` 目标。
* **如何将 HTML 保存为 Markdown？** – 将 `.md` 文件名作为输出参数传入。
* **如何配置 markdown？** – 调整 `MarkdownSaveOptions`（例如 `use_atx_headings`）。
* **如何限制递归深度？** – 设置 `ResourceHandlingOptions.max_handling_depth`。

## 结论

现在您已经掌握了 **可靠地将 HTML 转换为 Markdown** 的方法，能够完整控制 markdown 配置，并安全地使用 **限制递归深度** 设置。该脚本覆盖了从安装库到处理边缘情况的整个工作流，帮助您在任何 Python 项目中集成 HTML‑to‑Markdown 转换。

### 接下来可以做什么？

* 使用相同的 `Converter` 模式探索其他输出格式（PDF、DOCX）。
* 为整个目录实现批量转换自动化。
* 将此脚本与静态站点生成器结合，将传统的 HTML 博客转变为 Markdown‑first 工作流。

欢迎尝试不同的 `MarkdownSaveOptions` 值，为更大的文档调整递归限制，并将您的成果分享给社区！

## 接下来您应该学习什么？

以下教程涵盖与本指南技术紧密相关的主题，帮助您进一步掌握 API 功能并探索替代实现方式，每篇资源均提供完整可运行的代码示例和逐步解释。

- [How to convert HTML to Markdown and save the Markdown file](/html/english/python/general/how-to-convert-html-to-markdown-and-save-the-markdown-file/)
- [How to convert HTML to markdown with images using Python](/html/english/python/general/how-to-convert-html-to-markdown-with-images-using-python/)
- [How to convert HTML to Markdown in Python – step‑by‑step guide](/html/english/python/general/how-to-convert-html-to-markdown-in-python-step-by-step-guide/)