---
category: general
date: 2026-11-30
description: Convert HTML to PDF using Python with a simple script. Also learn how
  to save HTML as PNG and generate PDF from HTML quickly.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: en
lastmod: 2026-11-30
og_description: Convert HTML to PDF using Python and also save HTML as PNG. Follow
  this step‑by‑step tutorial to generate PDFs and images from HTML quickly.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Convert HTML to PDF and save HTML as PNG – Python guide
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
title: Convert HTML to PDF and save HTML as PNG in Python – complete guide
url: /python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Convert HTML to PDF and save HTML as PNG in Python – complete guide

If you need to **convert HTML to PDF** on the fly, this tutorial shows you a ready‑to‑run Python script that does exactly that. In addition, you’ll see how to **save HTML as PNG** so you can generate an image from the same source file without leaving your codebase.

You’ll walk through installing a lightweight wrapper, configuring the underlying engine, and writing a few lines of code that handle both PDF and PNG output. By the end you’ll be able to **generate PDF from HTML** and **generate image from HTML** with just one function call.

## Prerequisites

Before you start, make sure you have:

- Python 3.8 or newer installed
- Basic familiarity with the command line
- An HTML file you want to convert (e.g., `report.html`)

No external services are required; everything runs locally.

## Step 1: Install the required libraries

We’ll use **pdfkit** for PDF output and **imgkit** for PNG output. Both are thin Python wrappers around the `wkhtmltopdf`/`wkhtmltoimage` binaries, which render HTML using the WebKit engine.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Why these tools?**  
> `wkhtmltopdf` and `wkhtmltoimage` produce pixel‑perfect results because they render the page exactly as a browser would. They also support CSS, JavaScript, and modern HTML5 features, making them reliable for production workloads.

## Step 2: Verify the binary locations

The wrappers need to know where the `wkhtmltopdf` and `wkhtmltoimage` executables live. On most systems the installers place them on the `PATH`, but you can also specify an explicit path.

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

> **Tip:** If the binaries are already on your `PATH`, you can omit the explicit path and simply use `pdfkit.configuration()` without arguments.

## Step 3: Write a reusable conversion function

Below is a compact function that accepts an HTML file path and produces both a PDF and a PNG. It demonstrates **save HTML as PDF** and **save HTML as PNG** in a single call.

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

### Explanation of key parts

- **File existence check** – prevents a silent failure when the HTML path is wrong.
- **`enable-local-file-access`** – required when your HTML references local CSS or images.
- **Separate option dictionaries** – give you fine‑grained control over PDF vs. PNG generation.
- **Exception handling** – surfaces clear error messages, which is essential for debugging in CI pipelines.

## Step 4: Run the conversion script

Create a small driver script (or run interactively) that points to your HTML file and desired output locations.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

When you execute the script:

```bash
python convert_html.py
```

you should see:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Both files will appear in the specified directory, ready for downstream processing (e.g., email attachments, archival storage, or web serving).

## Step 5: Verify the output (optional)

You can quickly confirm the results with a few Python checks:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

A non‑zero size indicates a successful conversion. Open the PDF in any viewer and the PNG in an image editor to ensure the layout matches the original HTML.

## Edge Cases & Common Pitfalls

| Situation                               | Solution                                                                                     |
|---------------------------------------- |----------------------------------------------------------------------------------------------|
| HTML uses relative URLs for assets      | Run the script from the directory containing the HTML, or set `base_url` in the options.   |
| Large pages cause memory spikes         | Add `--javascript-delay` or `--zoom` options to control rendering.                          |
| Fonts missing on the server             | Install the required font packages or embed web fonts via `<link>` in the HTML.            |
| Conversion fails with “exit status 1”   | Ensure `enable-local-file-access` is set; also check that the wkhtml binaries are executable. |

## Pro tip: Batch conversion

If you need to **generate PDF from HTML** for dozens of files, wrap the `convert_html` call in a loop:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

This pattern scales to thousands of documents with minimal code changes.

## Conclusion

You now have a reliable, cross‑platform method to **convert HTML to PDF** and **save HTML as PNG** using Python. The single `convert_html` function demonstrates both **save HTML as PDF** and **save HTML as PNG**, while the surrounding setup explains **generate PDF from HTML** and **generate image from HTML** in a clear, reproducible way.

From here you can explore advanced topics such as:

- Adding headers/footers to the PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Rendering pages with JavaScript‑driven charts (`pdf_options["javascript-delay"]`)
- Parallelizing batch jobs with `concurrent.futures`

Feel free to experiment with different options, embed custom CSS, or integrate the script into a web service that accepts HTML payloads


## What Should You Learn Next?


The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}