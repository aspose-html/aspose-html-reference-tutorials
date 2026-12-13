---
category: general
date: 2026-11-30
description: 学习如何在 Python 中创建 SVG 文档、设置填充颜色并保存 SVG 文件，以导出 SVG 格式的徽标。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: zh
lastmod: 2026-11-30
og_description: 使用 Python 创建 SVG 文档，设置 SVG 填充颜色，并保存 SVG 文件，轻松几步即可导出徽标为 SVG。
og_image_alt: Diagram showing a created SVG document with a logo
og_title: 在 Python 中创建 SVG 文档 – 步骤指南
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
title: 如何使用 Python 创建 SVG 文档并导出徽标
url: /zh/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Python 创建 SVG 文档并导出徽标

如果您需要以编程方式 **create SVG document**，本指南将准确展示操作步骤。您将看到如何 **set fill color SVG**、添加基本形状，以及 **save SVG file**，从而 **export logo as SVG** 用于网页或印刷。

即时生成矢量图形可以省去手动设计工具的需求。完成本教程后，您将拥有一个可复用的 Python 函数，能够生成任意尺寸的清晰 SVG 徽标。

## 前提条件

* 已安装 Python 3.8+  
* `svgwrite` 库 (`pip install svgwrite`) – 一个轻量级的 SVG 生成库  
* 对 Python 函数和文件路径有基本了解  

无需额外的系统依赖。

## 步骤 1：使用 svgwrite 创建 SVG 文档

第一步是实例化一个 `svgwrite.Drawing` 对象。该对象代表整个 SVG 文件，并提供用于添加形状、文本和其他矢量元素的方法。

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

*Why this matters*: 初始化文档可以隔离绘图上下文，使您能够在多个徽标或图标之间复用同一函数，而无需重新定义样板代码。

## 步骤 2：设置 fill color SVG 并添加形状

徽标通常由简单的几何形状组成。下面我们绘制一个蓝色圆形和一个白色矩形，演示对每个元素 **set fill color SVG**。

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

*Why this matters*: 明确设置填充颜色可确保在浏览器和矢量编辑器中的渲染保持一致。`fill` 方法接受任意 CSS 颜色字符串，让您能够精确匹配品牌配色。

## 步骤 3：将 SVG 文件保存到磁盘

构建完图形后，您需要 **save SVG file**，以便在浏览器、设计工具或 CI 流水线中使用。

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

`svgwrite.Drawing.save()` 方法会写入一个 UTF‑8 编码的 `.svg` 文件。由于文件名在创建文档时已提供，输出位置是确定的。

## 完整示例：Export logo as SVG

将各部分组合起来即可得到一个可调用的例程，只需一行代码即可 **export logo as SVG**。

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

### 预期输出

运行脚本会生成文件 `generated_svgs/logo.svg`，其内容类似于：

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

在浏览器中打开该文件会显示一个带有白色方块覆盖的蓝色圆形——正是我们脚本生成的徽标。

![展示已创建 SVG 文档及徽标的示意图](logo-preview.svg){alt="展示已创建 SVG 文档及徽标的示意图"}

## 常见变体和边缘情况

| 情况 | 如何调整代码 |
|-----------|-----------------------|
| **不同的画布尺寸** | 向 `create_svg_document` 传递自定义的 `size` 元组，例如 `(400, 400)`。 |
| **多种颜色** | 对每个形状调用 `element.fill(color='…')`；也可以通过 `svgwrite.gradients` 使用渐变。 |
| **透明背景** | 在根 `<svg>` 元素上省略任何 `fill`；默认即为透明。 |
| **嵌入文本** | 使用 `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`。 |
| **批量生成** | 遍历文件名列表，对每个文件调用 `export_logo_as_svg`，复用相同的绘图逻辑。 |

**Pro tip:** 当在 CI 流水线中生成大量 SVG 时，设置 `profile='tiny'` 可将文件大小控制在 5 KB 以下，从而加快后续处理速度。

## 结论

现在您已经了解如何使用 Python 的 `svgwrite` 库 **create SVG document**、**set fill color SVG**，以及 **save SVG file** 以 **export logo as SVG**。完整的解决方案封装在可复用的函数中，便于集成到 Web 服务、自动化构建脚本或桌面工具中。

接下来，您可以探索：

* 添加使用 `<animate>` 元素的 **how to generate SVG** 动画  
* 使用 `cairosvg` 实时将 SVG 转换为 PNG  
* 将生成的 SVG 直接嵌入 HTML 模板，实现动态品牌化  

欢迎尝试不同的形状、颜色和尺寸——矢量图形提供无限的可伸缩性且不失真。祝编码愉快！

## 接下来该学习什么？

以下教程涵盖与本指南紧密相关的主题，基于所示技术进行扩展。每个资源都包含完整的可运行代码示例和逐步解释，帮助您掌握更多 API 功能并在项目中探索替代实现方案。

- [创建 SVG 文档 – 添加圆形并保存为 SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Python 中创建 SVG 文档 – 将 SVG 转换为 PNG 指南](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [加载 SVG 文件 Python – 导出、嵌入与转换完整指南](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}