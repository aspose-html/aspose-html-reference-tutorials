---
category: general
date: 2026-12-30
description: Aspose.HTML for Python ile kırpılmış HTML belgesini nasıl kaydedeceğinizi
  öğrenin. Kaynak işleme derinliğini yapılandırın ve dakikalar içinde temiz çıktı
  oluşturun.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- save trimmed html document
- Aspose.HTML for Python
- HTMLDocument class
- HtmlSaveOptions
- resource handling depth
- trim HTML resources
language: tr
lastmod: 2026-12-30
og_description: Aspose.HTML for Python ile kırpılmış HTML belgesini kaydedin. Kaynak
  işleme derinliğini yapılandırmak ve temiz HTML çıktısı üretmek için bu kılavuzu
  izleyin.
og_image_alt: Screenshot of Python code using Aspose.HTML to save a trimmed HTML document
og_title: Aspose.HTML for Python ile kırpılmış HTML belgesini kaydetme – adım adım
  rehber
schemas:
- author: Aspose
  dateModified: '2026-12-30'
  description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  headline: How to save trimmed HTML document using Aspose.HTML for Python
  type: TechArticle
- description: Learn how to save trimmed HTML document with Aspose.HTML for Python.
    Configure resource handling depth and generate clean output in minutes.
  name: How to save trimmed HTML document using Aspose.HTML for Python
  steps:
  - name: Understanding “resource handling depth”
    text: '- **Depth 0** – No external resources are saved; only the original HTML
      remains. - **Depth 1** – Directly linked resources (images, CSS, JS) are saved.
      - **Depth 2‑4** – Nested resources (e.g., CSS importing other CSS) are also
      saved. - **Depth > 4** – Rarely needed; may increase processing time.'
  - name: 1. Missing resources
    text: 'If a linked resource does not exist on disk or cannot be downloaded, Aspose.HTML
      skips it silently. To detect missing assets, enable logging:'
  - name: 2. Large CSS files with many imports
    text: Deep CSS import chains can exceed the default depth. Increase `max_handling_depth`
      cautiously, as higher values may increase memory consumption.
  - name: 3. Preserving specific resources
    text: 'If you need to keep a particular script or stylesheet regardless of depth,
      add it manually after saving:'
  - name: 4. Encoding issues
    text: 'Aspose.HTML respects the original document’s encoding. For UTF‑8 source
      files, no extra steps are required. For other encodings, specify the charset
      when loading:'
  type: HowTo
- questions:
  - answer: Yes. Inline `style` attributes are part of the HTML markup and are preserved
      regardless of depth.
    question: Does the trimmed document retain inline styles?
  - answer: Set `save_options.resource_handling_options.resource_type = ResourceType.CSS`
      to limit handling to CSS only.
    question: Can I exclude JavaScript while keeping CSS?
  - answer: 'Fonts referenced via `@font-face` are treated as resources. Their inclusion
      depends on the configured depth and the `resource_type` filter. ## Conclusion
      You now know how to **save trimmed HTML document** using Aspose.HTML for Python,
      configure `resource handling depth`, and verify the clean output.'
    question: Will external fonts be downloaded?
  type: FAQPage
tags:
- Aspose.HTML
- Python
- HTML processing
- resource handling
title: Aspose.HTML for Python kullanarak kırpılmış HTML belgesini nasıl kaydederiz
url: /tr/python/general/how-to-save-trimmed-html-document-using-aspose-html-for-pyth/
---

# Aspose.HTML for Python kullanarak kırpılmış HTML belgesini kaydetme

Gereksiz kaynakları kaldırdıktan sonra **kırpılmış HTML belgesini kaydetmeniz** gerekiyorsa, bu kılavuz size tam adımları gösterir. Bir HTML dosyasını nasıl yükleyeceğinizi, kaynak işleme derinliğini nasıl yapılandıracağınızı ve Aspose.HTML for Python ile temiz bir çıktı dosyası nasıl yazacağınızı göreceksiniz.

HTML'i kırpmak sayfa boyutunu azaltır, yükleme süresini iyileştirir ve kırık bağlantıları ortadan kaldırır. Eğitim, ön koşullardan doğrulamaya kadar tam iş akışını kapsar ve derin kaynak ağaçlarını işleme veya belirli varlıkları koruma gibi yaygın “ne olur” senaryolarına yanıt verir.

## Önkoşullar

- Python 3.8 veya daha yeni bir sürüm yüklü.
- Aktif bir Aspose.HTML for Python lisansı (veya geçici bir değerlendirme anahtarı).
- `pip install aspose-html` komutuyla yüklenmiş `aspose-html` paketi.
- Bilinen bir dizine yerleştirilmiş bir kaynak HTML dosyası (`input.html`).

Bu öğeler, kodun ek yapılandırma olmadan çalışmasını sağlar.

## Adım 1: HTMLDocument sınıfı ile HTML belgesini yükleyin

`HTMLDocument` sınıfı, kaynak dosyayı bellek içinde temsil eder. Dosyanın yüklenmesi, sonraki işlemler için ilk gerekliliktir.

```python
from aspose.html import HTMLDocument

# Load the source HTML document
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html")
```

*Neden önemli*: `HTMLDocument` örneği oluşturmak işaretlemeyi ayrıştırır, bir DOM ağacı oluşturur ve belgeyi manipülasyona hazırlar. Belge yüklenmeden sonraki kaydetme seçeneklerinin bağlamı olmaz.

## Adım 2: HtmlSaveOptions oluşturun ve kaynak işleme derinliğini ayarlayın

`HtmlSaveOptions`, kaydetme işlemi sırasında kaynakların (görseller, CSS, betikler) nasıl ele alınacağını kontrol etmenizi sağlar. `resource_handling_options.max_handling_depth` ayarlamak, kütüphanenin takip edeceği bağlı kaynak seviyelerinin sayısını tanımlar.

```python
from aspose.html import HtmlSaveOptions, ResourceHandlingOptions

# Create save options and configure resource handling depth
save_options = HtmlSaveOptions()
save_options.resource_handling_options = ResourceHandlingOptions()
save_options.resource_handling_options.max_handling_depth = 4
```

*Neden önemli*: `4` derinlik, Aspose.HTML'in bağlı kaynakların dört katmanına kadar (ör. başka bir CSS dosyasını içe aktaran bir CSS dosyası) takip etmesini söyler. Derinliği ayarlamak, sonsuz yinelemeyi önler ve çıktıyı en ilgili varlıklara kadar kırpar.

### “Kaynak işleme derinliği”ni anlama

- **Depth 0** – Harici kaynaklar kaydedilmez; yalnızca orijinal HTML kalır.
- **Depth 1** – Doğrudan bağlı kaynaklar (görseller, CSS, JS) kaydedilir.
- **Depth 2‑4** – İç içe kaynaklar (ör. başka bir CSS'i içe aktaran CSS) de kaydedilir.
- **Depth > 4** – Nadiren gerekir; işlem süresini artırabilir.

Projenizin gereksinimlerine uygun bir derinlik seçin. Çoğu web sayfası kırpma görevi için, 3‑4 derinlik tamlık ve performans arasında bir denge sağlar.

## Adım 3: Kırpılmış HTML belgesini kaydedin

Seçenekler yapılandırıldıktan sonra, temiz dosyayı yazmak için `save` metodunu çağırın. Bu işlem derinlik ayarına uyar ve yapılandırılmış sınırın ötesindeki kaynakları kaldırır.

```python
# Save the trimmed document using the configured options
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

*Neden önemli*: `save` metodu, yalnızca belirtilen derinliğe kadar olan kaynakları içeren yeni bir HTML dosyası yazar. Sonuç, daha hızlı yüklenen ve arşivlemesi daha kolay olan **kırpılmış HTML belgesi** olur.

## Adım 4: Çıktıyı doğrulayın (isteğe bağlı ama önerilir)

Kaydetmeden sonra, istenmeyen kaynakların kaldırıldığından emin olmak için `output.html` dosyasını bir tarayıcıda açın veya BeautifulSoup gibi bir araçla ayrıştırın.

```python
from bs4 import BeautifulSoup

with open("YOUR_DIRECTORY/output.html", "r", encoding="utf-8") as f:
    soup = BeautifulSoup(f, "html.parser")

# Count <img> tags to verify image trimming
img_count = len(soup.find_all("img"))
print(f"Number of images in trimmed document: {img_count}")
```

Yazdırılan sayı, yalnızca işleme derinliği içinde olan görselleri yansıtmalıdır. Sayı beklenenden yüksekse, `max_handling_depth` değerini yeniden gözden geçirin.

## Yaygın kenar durumlarını ele alma

### 1. Eksik kaynaklar

Bağlı bir kaynak diskte bulunmuyorsa veya indirilemiyorsa, Aspose.HTML sessizce atlar. Eksik varlıkları tespit etmek için günlük kaydını etkinleştirin:

```python
save_options.logging = True  # Enable detailed logs
```

Kullanılamayan dosyalarla ilgili uyarılar için konsol çıktısını kontrol edin.

### 2. Çok sayıda içe aktarma içeren büyük CSS dosyaları

Derin CSS içe aktarma zincirleri varsayılan derinliği aşabilir. `max_handling_depth` değerini dikkatli artırın; daha yüksek değerler bellek tüketimini artırabilir.

### 3. Belirli kaynakları koruma

Derinliğe bakılmaksızın belirli bir betik veya stil sayfasını tutmanız gerekiyorsa, kaydettikten sonra manuel olarak ekleyin:

```python
# Append a custom script tag after trimming
script_tag = html_doc.create_element("script")
script_tag.set_attribute("src", "essential.js")
html_doc.body.append_child(script_tag)
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

### 4. Kodlama sorunları

Aspose.HTML, orijinal belgenin kodlamasına saygı gösterir. UTF‑8 kaynak dosyaları için ek bir adım gerekmez. Diğer kodlamalar için, yüklerken karakter kümesini belirtin:

```python
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html", encoding="iso-8859-1")
```

## Optimum kırpma için profesyonel ipuçları

- **Kaydetme seçeneklerini yeniden kullanın**: Bir döngüde birden çok dosya işliyorsanız tek bir `HtmlSaveOptions` örneği oluşturun; bu, nesne oluşturma maliyetini azaltır.
- **Toplu işleme**: Tüm bir dizinin otomatik kırpılması için yükleme, yapılandırma ve kaydetmeyi bir `for` döngüsü içinde birleştirin.
- **Performansı profil oluşturun**: Python’un `time` modülünü kullanarak farklı derinlik değerlerinin işlem süresini nasıl etkilediğini ölçün, özellikle büyük siteler için.

```python
import time, os

def trim_html(file_path, out_path, depth=4):
    start = time.time()
    doc = HTMLDocument(file_path)
    opts = HtmlSaveOptions()
    opts.resource_handling_options = ResourceHandlingOptions()
    opts.resource_handling_options.max_handling_depth = depth
    doc.save(out_path, opts)
    print(f"Trimmed {os.path.basename(file_path)} in {time.time() - start:.2f}s")

# Example batch call
for file in os.listdir("YOUR_DIRECTORY"):
    if file.endswith(".html"):
        trim_html(f"YOUR_DIRECTORY/{file}", f"YOUR_DIRECTORY/trimmed/{file}")
```

## Sıkça sorulan sorular

**S: Kırpılmış belge satır içi stilleri korur mu?**  
C: Evet. Satır içi `style` öznitelikleri HTML işaretlemesinin bir parçasıdır ve derinlikten bağımsız olarak korunur.

**S: CSS'i korurken JavaScript'i dışarıda bırakabilir miyim?**  
C: İşlemeyi yalnızca CSS ile sınırlamak için `save_options.resource_handling_options.resource_type = ResourceType.CSS` ayarlayın.

**S: Harici yazı tipleri indirilecek mi?**  
C: `@font-face` ile referans verilen yazı tipleri kaynak olarak değerlendirilir. Bunların dahil edilmesi, yapılandırılmış derinlik ve `resource_type` filtresine bağlıdır.

## Sonuç

Artık Aspose.HTML for Python kullanarak **kırpılmış HTML belgesini kaydetmeyi**, `resource handling depth` ayarlamayı ve temiz çıktıyı doğrulamayı biliyorsunuz. Kılavuz, HTMLDocument sınıfının yüklenmesi, HtmlSaveOptions ayarlanması, kenar durumlarının ele alınması ve toplu işlemlerin optimize edilmesini kapsadı.

Sonra, **Aspose.HTML ile HTML'i PDF'e dönüştürme**, **kırpılmış sayfalara yazı tipi ekleme** veya **kırpma sürecini CI pipeline'ına entegre etme** gibi ilgili konuları keşfedin. Farklı derinlik değerleri ve kaynak filtreleriyle deney yaparak çıktıyı projenizin performans hedeflerine göre özelleştirin.

---  
## Sonra Ne Öğrenmelisiniz?

Aşağıdaki eğitimler, bu rehberde gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olmak için adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Python'da HTML kaynak işleme yapılandırması ve bir HTML belgesi yükleme](/html/english/python/general/how-to-configure-html-resource-handling-in-python-and-load-a/)
- [Aspose.HTML Python'da max_handling_depth ayarlama – Tam Kılavuz](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [Python'da Aspose.HTML ile iç içe kaynak derinliğini sınırlama](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)