---
category: general
date: 2026-11-30
description: シンプルなスクリプトでPythonを使ってHTMLをPDFに変換します。また、HTMLをPNGとして保存し、HTMLからPDFを迅速に生成する方法も学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: ja
lastmod: 2026-11-30
og_description: Python を使用して HTML を PDF に変換し、HTML を PNG として保存します。ステップバイステップのチュートリアルに従い、HTML
  から PDF と画像を素早く生成しましょう。
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: HTMLをPDFに変換し、HTMLをPNGとして保存 – Pythonガイド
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
title: PythonでHTMLをPDFに変換し、HTMLをPNGとして保存する完全ガイド
url: /ja/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PythonでHTMLをPDFに変換し、HTMLをPNGとして保存 – 完全ガイド

HTMLをリアルタイムで **PDFに変換** したい場合、このチュートリアルではそのまま実行できるPythonスクリプトをご紹介します。さらに、**HTMLをPNGとして保存** する方法も示すので、コードベースを離れることなく同じソースファイルから画像を生成できます。

軽量ラッパーのインストール、基盤エンジンの設定、PDF と PNG の両方を処理する数行のコードを書く手順を順に追っていきます。最後には **HTMLからPDFを生成** し、 **HTMLから画像を生成** できる関数呼び出しが1つで完了します。

## Prerequisites

開始する前に、以下を確認してください。

- Python 3.8 以上がインストールされていること
- コマンドラインの基本的な知識
- 変換したいHTMLファイル（例: `report.html`）

外部サービスは不要です。すべてローカルで実行できます。

## Step 1: Install the required libraries

PDF 出力には **pdfkit**、PNG 出力には **imgkit** を使用します。どちらも `wkhtmltopdf`/`wkhtmltoimage` バイナリの薄い Python ラッパーで、WebKit エンジンを使って HTML をレンダリングします。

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
> `wkhtmltopdf` と `wkhtmltoimage` は、ページをブラウザと同様にレンダリングするため、ピクセル単位で正確な結果を出します。また、CSS、JavaScript、最新の HTML5 機能をサポートしているため、プロダクション環境でも信頼して使用できます。

## Step 2: Verify the binary locations

ラッパーは `wkhtmltopdf` と `wkhtmltoimage` の実行ファイルがどこにあるかを知る必要があります。多くのシステムではインストーラが `PATH` に配置しますが、明示的にパスを指定することもできます。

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

> **Tip:** バイナリがすでに `PATH` にある場合は、明示的なパスを省略して `pdfkit.configuration()` を引数なしで使用できます。

## Step 3: Write a reusable conversion function

以下は HTML ファイルパスを受け取り、PDF と PNG の両方を生成するコンパクトな関数です。**HTMLをPDFとして保存** と **HTMLをPNGとして保存** を一度の呼び出しで実現します。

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

- **File existence check** – HTML パスが間違っているときに無音の失敗を防ぎます。  
- **`enable-local-file-access`** – HTML がローカルの CSS や画像を参照している場合に必須です。  
- **Separate option dictionaries** – PDF と PNG の生成を細かく制御できるようにオプションを分けています。  
- **Exception handling** – 明確なエラーメッセージを出すことで、CI パイプラインでのデバッグが容易になります。

## Step 4: Run the conversion script

HTML ファイルと出力先を指定して、簡単なドライバースクリプト（または対話的に）を作成します。

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

スクリプトを実行すると:

```bash
python convert_html.py
```

次のように表示されます:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

指定したディレクトリに両方のファイルが生成され、メール添付やアーカイブ保存、Web 配信などの後続処理にすぐ利用できます。

## Step 5: Verify the output (optional)

以下の Python チェックで結果をすぐに確認できます:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

サイズが 0 でないことが変換成功の指標です。PDF は任意のビューアで、PNG は画像エディタで開き、レイアウトが元の HTML と一致しているか確認してください。

## Edge Cases & Common Pitfalls

| 状況                                   | 解決策                                                                                     |
|----------------------------------------|--------------------------------------------------------------------------------------------|
| HTMLが資産の相対URLを使用している      | スクリプトを HTML があるディレクトリから実行するか、オプションで `base_url` を設定する。 |
| 大きなページでメモリ使用量が急増する   | `--javascript-delay` や `--zoom` オプションを追加してレンダリングを制御する。            |
| サーバーにフォントがない               | 必要なフォントパッケージをインストールするか、HTML 内の `<link>` でウェブフォントを埋め込む。 |
| “exit status 1”で変換が失敗する        | `enable-local-file-access` が設定されていることを確認し、wkhtml バイナリが実行可能かチェックする。 |

## Pro tip: Batch conversion

多数のファイルに対して **HTMLからPDFを生成** したい場合は、`convert_html` 呼び出しをループでラップします:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

このパターンはコード変更を最小限に抑えつつ、数千件のドキュメントにもスケールします。

## Conclusion

Python を使って **HTMLをPDFに変換** し、 **HTMLをPNGとして保存** する信頼性の高いクロスプラットフォーム手法が手に入りました。単一の `convert_html` 関数で **HTMLをPDFとして保存** と **HTMLをPNGとして保存** の両方を実演し、セットアップ全体が **HTMLからPDFを生成** と **HTMLから画像を生成** を明確に解説しています。

ここからさらに踏み込むテーマ例:

- PDF にヘッダー/フッターを追加する (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- JavaScript で描画されたチャートを含むページをレンダリングする (`pdf_options["javascript-delay"]`)
- `concurrent.futures` を使ってバッチジョブを並列化する

さまざまなオプションを試したり、カスタム CSS を埋め込んだり、HTML ペイロードを受け取る Web サービスにスクリプトを統合したりして、自由に実験してみてください。

## What Should You Learn Next?

以下のチュートリアルは、本ガイドで示した手法を基にした関連トピックを扱っています。各リソースには、ステップバイステップの解説と完全なコード例が含まれており、追加の API 機能を習得したり、代替実装アプローチを自分のプロジェクトで試したりするのに役立ちます。

- [PythonでHTMLをPDFに変換 – 完全ステップバイステップガイド](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [Aspose を使用して Python で HTML を PDF に保存する方法](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [Aspose.HTML を使用して Python で HTML を PDF に変換する方法](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}