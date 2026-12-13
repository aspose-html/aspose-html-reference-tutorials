---
category: general
date: 2026-11-30
description: Python'da SVG belgesi oluşturmayı, SVG'nin dolgu rengini ayarlamayı ve
  bir logoyu SVG olarak dışa aktarmak için SVG dosyasını kaydetmeyi öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: tr
lastmod: 2026-11-30
og_description: Python ile SVG belgesi oluşturun, SVG'nin dolgu rengini ayarlayın
  ve birkaç kolay adımda logoyu SVG olarak dışa aktarmak için SVG dosyasını kaydedin.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Python'da SVG belgesi oluşturma – adım adım rehber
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
title: Python ile SVG belgesi oluşturma ve logo dışa aktarma
url: /tr/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Python ile SVG belgesi oluşturma ve logo dışa aktarma

Eğer **SVG belgesi** oluşturmanız gerekiyorsa, bu rehber tam olarak nasıl yapılacağını gösterir. Doldurma rengi (fill color) ayarlamayı, temel şekiller eklemeyi ve **SVG dosyasını kaydetmeyi** öğrenecek, böylece **logoyu SVG olarak dışa aktarabileceksiniz** web veya baskı amaçlı.

Vektör grafikleri anında üretmek, manuel tasarım araçlarına olan ihtiyacı ortadan kaldırır. Bu öğreticinin sonunda, istediğiniz boyutta temiz bir SVG logo üretebilen yeniden kullanılabilir bir Python işlevine sahip olacaksınız.

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

* Python 3.8+  
* `svgwrite` kütüphanesi (`pip install svgwrite`) – hafif bir SVG üretim kütüphanesi  
* Python fonksiyonları ve dosya yolları hakkında temel bilgi  

Ek sistem bağımlılıkları gerekmez.

## Adım 1: svgwrite ile SVG belgesi oluşturma

İlk adım, bir `svgwrite.Drawing` nesnesi örneklemektir. Bu nesne tüm SVG dosyasını temsil eder ve şekil, metin ve diğer vektör öğelerini eklemenizi sağlayan yöntemler sunar.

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

*Neden önemli*: Belgeyi başlatmak, çizim bağlamını izole eder; böylece aynı işlevi birden fazla logo veya ikon için, tekrarlayan kod yazmadan yeniden kullanabilirsiniz.

## Adım 2: Doldurma rengi (fill color) ayarlama ve şekil ekleme

Bir logo genellikle basit geometrik şekillerden oluşur. Aşağıda mavi bir daire ve beyaz bir dikdörtgen çizerek **set fill color SVG** işlemini gösteriyoruz.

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

*Neden önemli*: Doldurma rengini açıkça ayarlamak, tarayıcılar ve vektör editörleri arasında tutarlı render alınmasını sağlar. `fill` yöntemi herhangi bir CSS renk dizesini kabul eder, böylece marka renk paletlerinizi tam olarak eşleştirebilirsiniz.

## Adım 3: SVG dosyasını diske kaydetme

Grafiği oluşturduktan sonra **SVG dosyasını kaydetmeniz** gerekir; böylece tarayıcılar, tasarım araçları veya CI pipeline'ları tarafından kullanılabilir.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

`svgwrite.Drawing.save()` yöntemi UTF‑8 kodlu bir `.svg` dosyası yazar. Dosya adı, belge oluşturulurken sağlandığı için çıktı konumu deterministiktir.

## Tam örnek: Logoyu SVG olarak dışa aktarma

Parçaları birleştirerek sadece bir satır kodla **export logo as SVG** yapan tek bir çağrılabilir rutin elde edersiniz.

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

### Beklenen çıktı

Betik çalıştırıldığında `generated_svgs/logo.svg` adlı bir dosya oluşturulur ve içeriği aşağıdakine benzer:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Dosyayı bir tarayıcıda açtığınızda, üzerine beyaz bir kare yerleştirilmiş mavi bir daire gösterilir—tam olarak betik ile oluşturduğumuz logo.

![Diagram showing a created SVG document with a logo](logo-preview.svg){alt="Diagram showing a created SVG document with a logo"}

## Yaygın varyasyonlar ve kenar durumları

| Durum | Kodu nasıl uyarlarsınız |
|-----------|-----------------------|
| **Farklı tuval boyutu** | `create_svg_document` fonksiyonuna özel bir `size` ikilisi geçirin, ör. `(400, 400)`. |
| **Birden fazla renk** | Her şekil için `element.fill(color='…')` çağırın; ayrıca `svgwrite.gradients` ile degradeler kullanabilirsiniz. |
| **Şeffaf arka plan** | Kök `<svg>` öğesine herhangi bir `fill` eklemeyin; varsayılan şeffaftır. |
| **Metin ekleme** | `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')` kullanın. |
| **Toplu üretim** | Bir dosya adı listesi üzerinde döngü kurun ve her biri için `export_logo_as_svg` fonksiyonunu çağırarak aynı çizim mantığını yeniden kullanın. |

**İpucu:** CI pipeline'ında çok sayıda SVG üretirken, dosya boyutunu 5 KB altında tutmak ve sonraki işlemleri hızlandırmak için `profile='tiny'` ayarını kullanın.

## Sonuç

Artık **SVG belgesi oluşturma**, **fill color SVG ayarlama** ve **SVG dosyasını kaydetme** yoluyla **logoyu SVG olarak dışa aktarma** işlemlerini Python’un `svgwrite` kütüphanesi ile yapabiliyorsunuz. Tam çözüm, yeniden kullanılabilir fonksiyonlar içinde paketlenmiştir; böylece web servislerine, otomatik derleme betiklerine veya masaüstü yardımcı programlarına kolayca entegre edilebilir.

İleride keşfedebileceğiniz konular:

* `<animate>` öğeleriyle **SVG animasyonları oluşturma**  
* `cairosvg` kullanarak SVG’yi anında PNG’ye dönüştürme  
* Dinamik marka oluşturmak için üretilen SVG’yi doğrudan HTML şablonlarına gömme  

Farklı şekiller, renkler ve boyutlarla denemeler yapın—vektör grafikleri, kalite kaybı olmadan sonsuz ölçeklenebilirlik sunar. Kodlamanın tadını çıkarın!


## Sonraki Öğrenmeniz Gerekenler


Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanız ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmeniz için adım adım açıklamalı tam çalışan kod örnekleri içerir.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}