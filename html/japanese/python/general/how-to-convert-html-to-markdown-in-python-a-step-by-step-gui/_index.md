---
category: general
date: 2026-12-30
description: Aspose.HTML for Python を使用して HTML を Markdown に変換し、HTML からリンクを抽出する方法を学びます。このチュートリアルでは、HTML
  ファイルから Markdown を生成する方法も示しています。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to markdown
- extract links from html
- generate markdown from html
- how to convert html
- convert html file md
language: ja
lastmod: 2026-12-30
og_description: Aspose.HTML for Python を使用して、HTML を Markdown に迅速に変換します。このガイドに従って、HTML
  からリンクを抽出し、HTML ファイルから Markdown を生成しましょう。
og_image_alt: Code editor showing a Python script that converts an HTML file to a
  Markdown document
og_title: PythonでHTMLをMarkdownに変換する完全ガイド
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
title: PythonでHTMLをMarkdownに変換する方法 – ステップバイステップガイド
url: /ja/python/general/how-to-convert-html-to-markdown-in-python-a-step-by-step-gui/
---

# PythonでHTMLをMarkdownに変換する方法 – ステップバイステップガイド

HTMLをMarkdownに**変換**する必要がある場合、このガイドではプロジェクトにそのままコピー＆ペーストできる正確なコードを示します。静的サイトジェネレータやドキュメンテーションパイプラインを構築している場合でも、HTMLからリンクを抽出したいだけの場合でも、ソリューションはすぐに使えます。

同じ変換オプションを使用して**HTMLからリンクを抽出**し、**HTMLからMarkdownを生成**する方法も紹介します。これにより、余分なパーサーを書かずに、クリーンなMarkdownファイルとURLのリストの両方を取得できます。

## 前提条件

開始する前に、以下が揃っていることを確認してください。

* Python 3.8 以上がインストールされていること。
* `aspose.html` パッケージ（公式の Aspose.HTML for Python ライブラリ）をインストールしてください。インストールは次のコマンドで行います：

```bash
pip install aspose-html
```

* 既知のディレクトリにサンプルHTMLファイル（`sample.html`）があること。ファイルには見出し、段落、画像、リンクが含まれていても構いません。

## ステップ 1: ソースHTMLドキュメントをロードする

最初に行うことは、ソースファイルを表す `HTMLDocument` オブジェクトを作成することです。このオブジェクトはコンバータにDOMツリーへの完全なアクセス権を提供します。

```python
from aspose.html import HTMLDocument

# Load the source HTML document from disk
src_doc = HTMLDocument("YOUR_DIRECTORY/sample.html")
```

*このステップが重要な理由*：ドキュメントをメモリにロードすることで、ライブラリはブラウザで使用するのと同じレンダリングエンジンを適用でき、複雑なマークアップ（テーブル、入れ子リストなど）が変換前に正しく解釈されます。

## ステップ 2: **HTMLをMarkdownに変換**するための変換オプションを設定する

Aspose.HTML はエクスポート内容を細かく調整できる `MarkdownSaveOptions` クラスを提供します。このチュートリアルでは次の2つの機能に焦点を当てます：

1. **リンクと段落のみをエクスポート** – 出力が軽量になり、テキストコンテンツとURLだけが必要な場合に最適です。
2. **Gitスタイルのフォーマット** – `MarkdownFormatter.GIT` オプションはクリーンで diff に適した Markdown を生成します。

```python
from aspose.html import MarkdownSaveOptions, MarkdownFeatures, MarkdownFormatter

# Set up Markdown conversion options
md_options = MarkdownSaveOptions()
md_options.features = MarkdownFeatures.LINKS | MarkdownFeatures.PARAGRAPHS
md_options.formatter = MarkdownFormatter.GIT
```

*これらのオプションの理由*：  
* `MarkdownFeatures.LINKS` はコンバータにすべての `<a>` 要素を `[text](url)` リンクとして保持させます。  
* `MarkdownFeatures.PARAGRAPHS` は段落区切りを保持し、可読性を向上させます。  
* `MarkdownFormatter.GIT` は不要な HTML エンティティを除去し、プレーンテキストの改行を使用するため、バージョン管理システムに最適です。

## ステップ 3: 変換を実行し、**HTMLからリンクを抽出**する

ここで、ロードしたドキュメント、ターゲットファイルパス、先ほど設定したオプションを渡して、静的メソッド `Converter.convert` を呼び出します。

```python
from aspose.html import Converter

# Convert the HTML to Markdown and save the result
Converter.convert(src_doc, "YOUR_DIRECTORY/sample.md", md_options)
```

変換が完了すると、`sample.md` には段落とリンクのみが含まれ、Gitスタイルの Markdown でフォーマットされます。`MarkdownFeatures.LINKS` を指定したため、同じプロセスで後で必要に応じて収集できるクリーンな URL リストも取得できます。

### 抽出したリンクをすぐに読む方法

リンクをプログラムで扱いたい場合は、生成された Markdown を読み取り、URL を抽出できます：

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

*この方法が機能する理由*：正規表現が Markdown リンクの丸括弧内のすべてをキャプチャし、余分な HTML パースなしで URL のプレーンな Python リストを取得できます。

## **HTMLからMarkdownを生成**するための追加ヒント

| Situation | Recommended tweak |
|-----------|-------------------|
| **画像が必要** | `md_options.features` に `MarkdownFeatures.IMAGES` を追加します。 |
| **テーブルを保持** | `MarkdownFeatures.TABLES` を含めます。 |
| **全文書変換**（見出し、リスト、コードブロック） | `MarkdownFeatures.ALL` を使用するか、`features` の割り当てを完全に省略します。 |
| **カスタム改行** | `\n` 用に `md_options.new_line_type = NewLineType.UNIX`、`\r\n` 用に `NewLineType.WINDOWS` を設定します。 |

これらの調整により、下流のツールチェーンが期待する正確な詳細レベルで **HTMLファイルをMarkdownに変換** できます。

## 完全な実行可能サンプル

以下は `convert_html_to_md.py` というファイルに貼り付けて直接実行できる単一スクリプトです。インポート、オプション設定、変換、リンク抽出がすべて一箇所にまとめられています。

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

### 期待される出力

`sample.html` が次のような内容であると仮定すると：

```html
<p>Welcome to the <a href="https://example.com">example site</a>.</p>
<p>Read the <a href="https://example.com/docs">documentation</a> for details.</p>
```

スクリプトを実行すると `sample.md` が生成されます：

```markdown
Welcome to the [example site](https://example.com).

Read the [documentation](https://example.com/docs) for details.
```

コンソールには次のように出力されます：

```
Markdown saved to: YOUR_DIRECTORY/sample.md

Extracted links:
https://example.com
https://example.com/docs
```

## 結論

これで、Aspose.HTML for Python を使用して **HTMLをMarkdownに変換**する方法、**HTMLからリンクを抽出**する方法、そして必要なコンテンツだけを含む **HTMLからMarkdownを生成**する方法が分かりました。同じパターンは大規模プロジェクトでも機能します—必要に応じて `MarkdownFeatures` を調整し、画像、テーブル、コードブロックを含めるだけです。

次に、以下のことを検討してみてください：

* ディレクトリ全体（バッチ処理）に対して **HTMLをMarkdownに変換** する。
* カスタムCSS処理とともに `MarkdownSaveOptions` を使用して **HTMLからMarkdownを生成** する。
* スクリプトをCIパイプラインに統合し、ドキュメントをソースHTMLと同期させる。

オプションを自由に試してみてください。ライブラリに重い処理を任せ、アプリケーションで最も重要なロジックに集中できるようにしましょう。ハッピーコーディング！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを扱っています。各リソースには、ステップバイステップの解説と完全な動作コード例が含まれており、追加の API 機能を習得し、プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [How to Use Aspose to Convert HTML to Markdown in Python – Complete Guide](/html/english/python/general/how-to-use-aspose-to-convert-html-to-markdown-in-python-comp/)
- [How to convert HTML to markdown with images using Python](/html/english/python/general/how-to-convert-html-to-markdown-with-images-using-python/)
- [How to convert HTML to PDF and HTML to Markdown in Python with Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-and-html-to-markdown-in-python-wi/)