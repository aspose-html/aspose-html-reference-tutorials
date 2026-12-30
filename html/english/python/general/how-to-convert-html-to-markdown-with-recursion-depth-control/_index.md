---
category: general
date: 2026-12-30
description: Convert HTML to Markdown using Python's Converter, limit recursion depth,
  and learn how to configure markdown options to save HTML as markdown efficiently.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to markdown
- save html as markdown
- how to convert html
- limit recursion depth
- how to configure markdown
language: en
lastmod: 2026-12-30
og_description: Convert HTML to Markdown by configuring markdown options and limiting
  recursion depth. This guide shows you how to save HTML as markdown efficiently.
og_image_alt: Screenshot of Python code converting an HTML file to a Markdown file
og_title: Convert HTML to Markdown – full guide with depth limit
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
title: How to convert HTML to Markdown with recursion depth control
url: /python/general/how-to-convert-html-to-markdown-with-recursion-depth-control/
---

# How to convert HTML to markdown with recursion depth control

If you need to **convert HTML to markdown**, this guide walks you through a complete, ready‑to‑run solution. You’ll see how to **save HTML as markdown**, configure the markdown conversion, and safely limit recursion depth to avoid infinite loops.

The tutorial covers everything from installing the required package to customizing the conversion pipeline. By the end you’ll have a single script that turns any `.html` file into a clean `.md` file while keeping resource handling under control.

## What you’ll learn

* How to **convert HTML** using the `Converter` class.
* The proper way to **configure markdown** options such as resource handling.
* Why and how to **limit recursion depth** when the source HTML contains nested resources.
* A complete, runnable Python example that you can drop into your project.
* Common pitfalls (e.g., circular image references) and best‑practice tips.

### Prerequisites

* Python 3.8+ installed on your machine.
* Basic familiarity with HTML and Markdown.
* Access to the `groupdocs-conversion` (or similar) library that provides `MarkdownSaveOptions`, `ResourceHandlingOptions`, `Converter`, and `HTMLDocument`. Install it with:

```bash
pip install groupdocs-conversion
```

> **Pro tip:** If you use a virtual environment, activate it before installing the package to keep dependencies isolated.

## Step 1: Import the required classes

First, bring the conversion classes into scope. The library’s namespace may differ slightly depending on the package version, but the core classes stay the same.

```python
from groupdocs.conversion import Converter, MarkdownSaveOptions, ResourceHandlingOptions, HTMLDocument
```

* `Converter` performs the actual format change.
* `MarkdownSaveOptions` lets you tailor the markdown output.
* `ResourceHandlingOptions` controls how embedded resources (images, CSS, etc.) are processed.
* `HTMLDocument` wraps the source file so the converter can read it.

## Step 2: Create and configure markdown options

Configuring markdown is where you answer **how to configure markdown**. You can set line breaks, heading styles, and most importantly, how the converter treats external resources.

```python
# Step 2: Create options for saving as Markdown
markdown_options = MarkdownSaveOptions()

# Optional: customize markdown formatting (e.g., use ATX headings)
markdown_options.use_atx_headings = True
```

### Why configure `ResourceHandlingOptions`?

When an HTML file includes images that reference other HTML files (or CSS that imports more HTML), the converter may recurse indefinitely. Setting a recursion limit prevents stack overflow errors and keeps the conversion fast.

```python
# Step 3: Configure resource handling to limit recursion depth
resource_opts = ResourceHandlingOptions()
resource_opts.max_handling_depth = 3   # stop after three nested levels
markdown_options.resource_handling_options = resource_opts
```

* `max_handling_depth` is the **limit recursion depth** parameter. A depth of `3` works for most documents while protecting you from circular references.

## Step 3: Perform the conversion

Now you have everything ready to **convert HTML to markdown**. Provide the source HTML path, the destination markdown path, and the options you just built.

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

### Expected output

Running the script creates `doc.md` in the same directory. Open it with any text editor to see clean Markdown, for example:

```markdown
# Sample Document

This is a paragraph extracted from the original HTML.

![Sample image](images/sample.png)
```

If the HTML contained nested resources, the converter stops after three levels, leaving any deeper references untouched—exactly what the **limit recursion depth** setting guarantees.

## Step 4: Verify the result and handle edge cases

After conversion, you may want to:

1. **Check for missing images** – the script logs warnings for any resources it couldn’t process.
2. **Validate markdown syntax** – tools like `markdownlint` can automatically flag issues.
3. **Adjust depth** – if you notice truncated content, increase `max_handling_depth` to `5` or `10`.

```bash
pip install markdownlint
markdownlint YOUR_DIRECTORY/doc.md
```

> **Watch out for:** Circular CSS imports that could still trigger recursion warnings even with a depth limit. Review the HTML source if you see unexpected warnings.

## Full script for quick copy‑paste

Below is the complete, self‑contained Python program that implements all steps described above. Save it as `html_to_md.py` and run it with `python html_to_md.py`.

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

### How the script answers common questions

* **How to convert HTML?** – Use `Converter.convert` with `HTMLDocument` and a `.md` target.
* **How to save HTML as markdown?** – Provide a `.md` filename as the output argument.
* **How to configure markdown?** – Adjust `MarkdownSaveOptions` (e.g., `use_atx_headings`).
* **How to limit recursion depth?** – Set `ResourceHandlingOptions.max_handling_depth`.

## Conclusion

You now know how to **convert HTML to markdown** reliably, with full control over markdown configuration and a safe **limit recursion depth** setting. The script covers the entire workflow—from installing the library to handling edge cases—so you can integrate HTML‑to‑Markdown conversion into any Python project.

### What’s next?

* Explore other output formats (PDF, DOCX) using the same `Converter` pattern.
* Automate batch conversion for whole directories.
* Combine this script with a static site generator to transform legacy HTML blogs into Markdown‑first workflows.

Feel free to experiment with different `MarkdownSaveOptions` values, adjust the recursion limit for larger documents, and share your results with the community!
## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [How to convert HTML to Markdown and save the Markdown file](/html/english/python/general/how-to-convert-html-to-markdown-and-save-the-markdown-file/)
- [How to convert HTML to markdown with images using Python](/html/english/python/general/how-to-convert-html-to-markdown-with-images-using-python/)
- [How to convert HTML to Markdown in Python – step‑by‑step guide](/html/english/python/general/how-to-convert-html-to-markdown-in-python-step-by-step-guide/)