---
category: general
date: 2026-12-30
description: Python'un Dönüştürücüsü ile HTML'yi Markdown'a dönüştürün, özyineleme
  derinliğini sınırlayın ve HTML'yi verimli bir şekilde Markdown olarak kaydetmek
  için markdown seçeneklerini nasıl yapılandıracağınızı öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to markdown
- save html as markdown
- how to convert html
- limit recursion depth
- how to configure markdown
language: tr
lastmod: 2026-12-30
og_description: Markdown seçeneklerini yapılandırarak ve yineleme derinliğini sınırlayarak
  HTML'yi Markdown'a dönüştürün. Bu rehber, HTML'yi verimli bir şekilde Markdown olarak
  kaydetmeyi gösterir.
og_image_alt: Screenshot of Python code converting an HTML file to a Markdown file
og_title: HTML'yi Markdown'a Dönüştür – Derinlik Sınırıyla Tam Kılavuz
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
title: HTML'yi Markdown'a, yineleme derinliği kontrolüyle nasıl dönüştürürsünüz
url: /tr/python/general/how-to-convert-html-to-markdown-with-recursion-depth-control/
---

# HTML'yi markdown'a dönüştürme ve yineleme derinliği kontrolü

HTML'yi **markdown'a dönüştürmeniz** gerekiyorsa, bu rehber sizi tam, çalıştırmaya hazır bir çözüm üzerinden yönlendirir. **HTML'yi markdown olarak kaydetmeyi**, markdown dönüşümünü yapılandırmayı ve sonsuz döngüleri önlemek için yineleme derinliğini güvenli bir şekilde sınırlamayı göreceksiniz.

Bu öğretici, gerekli paketin kurulmasından dönüşüm hattının özelleştirilmesine kadar her şeyi kapsar. Sonunda, kaynak yönetimini kontrol altında tutarken herhangi bir `.html` dosyasını temiz bir `.md` dosyasına dönüştüren tek bir betiğe sahip olacaksınız.

## Öğrenecekleriniz

* `Converter` sınıfını kullanarak **HTML'yi dönüştürmeyi** nasıl yapacağınızı.
* Kaynak yönetimi gibi **markdown** seçeneklerini **yapılandırmanın** doğru yolu.
* Kaynak HTML iç içe geçmiş kaynaklar içerdiğinde **yineleme derinliğini sınırlamanın** neden ve nasıl yapılacağını.
* Projenize ekleyebileceğiniz tam, çalıştırılabilir bir Python örneği.
* Yaygın tuzaklar (örn. döngüsel görüntü referansları) ve en iyi uygulama ipuçları.

### Önkoşullar

* Makinenizde yüklü Python 3.8+.
* HTML ve Markdown hakkında temel bilgi.
* `MarkdownSaveOptions`, `ResourceHandlingOptions`, `Converter` ve `HTMLDocument` sağlayan `groupdocs-conversion` (veya benzeri) kütüphanesine erişim. Şöyle kurun:

```bash
pip install groupdocs-conversion
```

> **Pro ipucu:** Sanal bir ortam kullanıyorsanız, paket kurulumundan önce ortamı etkinleştirerek bağımlılıkları izole tutun.

## Adım 1: Gerekli sınıfları içe aktarın

İlk olarak, dönüşüm sınıflarını kapsam içine alın. Kütüphanenin ad alanı paket sürümüne bağlı olarak biraz farklı olabilir, ancak temel sınıflar aynı kalır.

```python
from groupdocs.conversion import Converter, MarkdownSaveOptions, ResourceHandlingOptions, HTMLDocument
```

* `Converter` gerçek format değişikliğini gerçekleştirir.
* `MarkdownSaveOptions` markdown çıktısını özelleştirmenizi sağlar.
* `ResourceHandlingOptions` gömülü kaynakların (görseller, CSS vb.) nasıl işlendiğini kontrol eder.
* `HTMLDocument` kaynak dosyayı sarar, böylece dönüştürücü onu okuyabilir.

## Adım 2: Markdown seçeneklerini oluşturun ve yapılandırın

Markdown yapılandırması, **markdown'ı nasıl yapılandıracağınızı** yanıtladığınız yerdir. Satır sonlarını, başlık stillerini ve en önemlisi, dönüştürücünün dış kaynakları nasıl ele aldığını ayarlayabilirsiniz.

```python
# Step 2: Create options for saving as Markdown
markdown_options = MarkdownSaveOptions()

# Optional: customize markdown formatting (e.g., use ATX headings)
markdown_options.use_atx_headings = True
```

### Neden `ResourceHandlingOptions` yapılandırılır?

Bir HTML dosyası, diğer HTML dosyalarına referans veren görseller (veya daha fazla HTML içe aktaran CSS) içerdiğinde, dönüştürücü sınırsız şekilde yineleme yapabilir. Bir yineleme sınırı ayarlamak, yığın taşması hatalarını önler ve dönüşümü hızlı tutar.

```python
# Step 3: Configure resource handling to limit recursion depth
resource_opts = ResourceHandlingOptions()
resource_opts.max_handling_depth = 3   # stop after three nested levels
markdown_options.resource_handling_options = resource_opts
```

* `max_handling_depth` **yineleme derinliğini sınırlama** parametresidir. `3` derinlik çoğu belge için çalışır ve sizi döngüsel referanslardan korur.

## Adım 3: Dönüşümü gerçekleştirin

Artık **HTML'yi markdown'a dönüştürmek** için her şey hazır. Kaynak HTML yolunu, hedef markdown yolunu ve az önce oluşturduğunuz seçenekleri sağlayın.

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

### Beklenen çıktı

Betik çalıştırıldığında aynı dizinde `doc.md` oluşturulur. Herhangi bir metin düzenleyiciyle açarak temiz Markdown'u görebilirsiniz, örneğin:

```markdown
# Sample Document

This is a paragraph extracted from the original HTML.

![Sample image](images/sample.png)
```

HTML içinde iç içe geçmiş kaynaklar varsa, dönüştürücü üç seviyeden sonra durur ve daha derin referansları dokunulmaz bırakır—tam da **yineleme derinliğini sınırlama** ayarının garantisi.

## Adım 4: Sonucu doğrulayın ve kenar durumlarını yönetin

Dönüşümden sonra şunları yapmak isteyebilirsiniz:

1. **Eksik görselleri kontrol edin** – betik işleyemediği kaynaklar için uyarı kaydeder.
2. **Markdown sözdizimini doğrulayın** – `markdownlint` gibi araçlar otomatik olarak sorunları işaretleyebilir.
3. **Derinliği ayarlayın** – eğer kesilmiş içerik görürseniz, `max_handling_depth` değerini `5` ya da `10` olarak artırın.

```bash
pip install markdownlint
markdownlint YOUR_DIRECTORY/doc.md
```

> **Dikkat:** Derinlik sınırı olsa bile yineleme uyarılarına neden olabilecek döngüsel CSS içe aktarmaları. Beklenmedik uyarılar görürseniz HTML kaynağını inceleyin.

## Hızlı kopyala‑yapıştır için tam betik

Aşağıda, yukarıda açıklanan tüm adımları uygulayan eksiksiz, bağımsız bir Python programı yer alıyor. `html_to_md.py` olarak kaydedin ve `python html_to_md.py` ile çalıştırın.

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

### Betiğin sık sorulan sorulara yanıtları

* **HTML nasıl dönüştürülür?** – `.md` hedefiyle `HTMLDocument` ve `Converter.convert` kullanın.
* **HTML nasıl markdown olarak kaydedilir?** – Çıktı argümanı olarak bir `.md` dosya adı sağlayın.
* **Markdown nasıl yapılandırılır?** – `MarkdownSaveOptions`'ı (örn. `use_atx_headings`) ayarlayın.
* **Yineleme derinliği nasıl sınırlanır?** – `ResourceHandlingOptions.max_handling_depth` değerini belirleyin.

## Sonuç

Artık **HTML'yi markdown'a güvenilir bir şekilde dönüştürmeyi**, markdown yapılandırması üzerinde tam kontrol ve güvenli bir **yineleme derinliği sınırlama** ayarını biliyorsunuz. Betik, kütüphaneyi kurmaktan kenar durumlarını yönetmeye kadar tüm iş akışını kapsar—böylece HTML‑to‑Markdown dönüşümünü herhangi bir Python projesine entegre edebilirsiniz.

### Sıradaki adımlar

* Aynı `Converter` deseniyle diğer çıktı formatlarını (PDF, DOCX) keşfedin.
* Tüm dizinler için toplu dönüşümü otomatikleştirin.
* Bu betiği bir statik site jeneratörüyle birleştirerek eski HTML bloglarını Markdown‑öncelikli iş akışlarına dönüştürün.

Farklı `MarkdownSaveOptions` değerleriyle denemeler yapmaktan, daha büyük belgeler için yineleme sınırını ayarlamaktan ve sonuçlarınızı toplulukla paylaşmaktan çekinmeyin!

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [HTML'yi Markdown'a dönüştürme ve Markdown dosyasını kaydetme](/html/english/python/general/how-to-convert-html-to-markdown-and-save-the-markdown-file/)
- [HTML'yi markdown'a görsellerle birlikte Python kullanarak dönüştürme](/html/english/python/general/how-to-convert-html-to-markdown-with-images-using-python/)
- [Python'da HTML'yi Markdown'a dönüştürme – adım adım rehber](/html/english/python/general/how-to-convert-html-to-markdown-in-python-step-by-step-guide/)