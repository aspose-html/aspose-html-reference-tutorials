---
category: general
date: 2026-11-30
description: PythonでSVGドキュメントを作成し、塗りつぶし色を設定し、SVGファイルとして保存してロゴをエクスポートする方法を学びましょう。
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: ja
lastmod: 2026-11-30
og_description: PythonでSVGドキュメントを作成し、塗りつぶし色を設定して、数ステップでロゴをSVGとしてエクスポートできるようにSVGファイルを保存します。
og_image_alt: Diagram showing a created SVG document with a logo
og_title: PythonでSVG文書を作成する – ステップバイステップガイド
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
title: PythonでSVGドキュメントを作成し、ロゴをエクスポートする方法
url: /ja/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# PythonでSVGドキュメントを作成し、ロゴをエクスポートする方法

プログラムで **create SVG document** が必要な場合、このガイドでは正確な手順を示します。**fill color SVG** の設定方法、基本的な形状の追加方法、そして **save SVG file** して **export logo as SVG** をウェブや印刷用に利用できる方法が分かります。

ベクターグラフィックをその場で生成することで、手動のデザインツールが不要になります。このチュートリアルの最後までに、任意のサイズでクリーンなSVGロゴを生成できる再利用可能なPython関数が手に入ります。

## 前提条件

* Python 3.8+ がインストールされていること  
* `svgwrite` ライブラリ (`pip install svgwrite`) – 軽量なSVG生成ライブラリ  
* Python の関数とファイルパスに関する基本的な知識  

追加のシステム依存関係は必要ありません。

## ステップ 1: svgwriteでSVGドキュメントを作成

最初のステップは `svgwrite.Drawing` オブジェクトをインスタンス化することです。このオブジェクトは SVG ファイル全体を表し、形状、テキスト、その他のベクター要素を追加するためのメソッドを提供します。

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

*Why this matters*: ドキュメントを初期化することで描画コンテキストが分離され、同じ関数を複数のロゴやアイコンに再利用でき、定型コードを再定義する必要がなくなります。

## ステップ 2: fill color SVG を設定し形状を追加

ロゴは通常、シンプルな幾何学的形状で構成されます。以下では青い円と白い矩形を描き、各要素に対して **set fill color SVG** を設定する例を示します。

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

*Why this matters*: 塗りつぶし色を明示的に設定することで、ブラウザやベクターエディタ間で一貫した描画が保証されます。`fill` メソッドは任意の CSS カラー文字列を受け付けるため、ブランドのカラーパレットに正確に合わせることができます。

## ステップ 3: SVGファイルをディスクに保存

グラフィックを構築したら、**save SVG file** を行い、ブラウザやデザインツール、CI パイプラインで使用できるようにします。

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

`svgwrite.Drawing.save()` メソッドは UTF‑8 エンコードされた `.svg` ファイルを書き込みます。ファイル名はドキュメント作成時に指定されているため、出力先は決定的です。

## 完全な例: ロゴをSVGとしてエクスポート

これらを組み合わせることで、**export logo as SVG** をわずか1行のコードで実行できる単一の呼び出し可能な関数が得られます。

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

### 期待される出力

スクリプトを実行すると、`generated_svgs/logo.svg` というファイルが生成され、内容は以下のようになります：

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

ブラウザでファイルを開くと、白い正方形が重なった青い円が表示されます—スクリプトで作成したロゴそのものです。

![作成されたSVGドキュメントとロゴを示す図](logo-preview.svg){alt="作成されたSVGドキュメントとロゴを示す図"}

## よくあるバリエーションとエッジケース

| 状況 | コードの適応方法 |
|-----------|-----------------------|
| **異なるキャンバスサイズ** | `create_svg_document` にカスタムの `size` タプルを渡します。例: `(400, 400)`。 |
| **複数の色** | 各形状に対して `element.fill(color='…')` を呼び出します。また、`svgwrite.gradients` を使用してグラデーションも利用可能です。 |
| **透明な背景** | ルートの `<svg>` 要素の `fill` を省略します。デフォルトは透明です。 |
| **テキストの埋め込み** | `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')` を使用します。 |
| **バッチ生成** | ファイル名のリストをループし、各々に対して `export_logo_as_svg` を呼び出し、同じ描画ロジックを再利用します。 |

**Pro tip:** CI パイプラインで多数の SVG を生成する場合、`profile='tiny'` を設定してファイルサイズを 5 KB 未満に抑えると、下流の処理が高速化します。

## 結論

これで、Python の `svgwrite` ライブラリを使用して **create SVG document**、**set fill color SVG**、**save SVG file** を行い、**export logo as SVG** する方法が分かりました。完全なソリューションは再利用可能な関数にカプセル化されているため、ウェブサービスや自動ビルドスクリプト、デスクトップユーティリティへの統合が容易です。

次に、以下を検討できます：

* `<animate>` 要素を使用した **how to generate SVG** アニメーションの追加  
* `cairosvg` を使用して SVG をリアルタイムで PNG に変換する  
* 生成された SVG を HTML テンプレートに直接埋め込み、動的ブランディングを行う  

さまざまな形状、色、サイズで自由に試してみてください。ベクターグラフィックは品質を損なうことなく無限のスケーラビリティを提供します。コーディングを楽しんで！

## 次に学ぶべきことは？

以下のチュートリアルは、本ガイドで示した手法を基にした密接に関連するトピックを取り上げています。各リソースには、ステップバイステップの解説付きの完全なコード例が含まれており、追加の API 機能を習得し、プロジェクトで代替実装アプローチを検討するのに役立ちます。

- [SVGドキュメント作成 – 円を追加してSVGとして保存](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [PythonでSVGドキュメント作成 – SVGをPNGに変換するガイド](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [PythonでSVGファイルをロード – エクスポート、埋め込み、変換の完全ガイド](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}