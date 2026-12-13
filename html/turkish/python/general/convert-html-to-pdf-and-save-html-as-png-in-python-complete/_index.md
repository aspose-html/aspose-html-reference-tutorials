---
category: general
date: 2026-11-30
description: Python ile basit bir betik kullanarak HTML'yi PDF'ye dönüştürün. Ayrıca
  HTML'yi PNG olarak kaydetmeyi ve HTML'den hızlı bir şekilde PDF oluşturmayı öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: tr
lastmod: 2026-11-30
og_description: Python kullanarak HTML'yi PDF'ye dönüştürün ve ayrıca HTML'yi PNG
  olarak kaydedin. HTML'den PDF ve görselleri hızlı bir şekilde oluşturmak için bu
  adım adım öğreticiyi izleyin.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: HTML'yi PDF'ye dönüştür ve HTML'yi PNG olarak kaydet – Python rehberi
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
title: HTML'yi PDF'ye dönüştür ve Python'da HTML'yi PNG olarak kaydet – tam rehber
url: /tr/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# HTML'yi PDF'ye Dönüştür ve HTML'yi Python’da PNG Olarak Kaydet – tam rehber

Eğer anında **HTML'yi PDF'ye dönüştürmeniz** gerekiyorsa, bu öğretici tam olarak bunu yapan hazır bir Python betiğini size gösterir. Ayrıca, **HTML'yi PNG olarak kaydetmeyi** göreceksiniz, böylece aynı kaynak dosyadan kod tabanınızdan çıkmadan bir görüntü oluşturabilirsiniz.

Hafif bir sarmalayıcı kurulumunu, temel motorun yapılandırılmasını ve hem PDF hem de PNG çıktısını yöneten birkaç satır kod yazımını adım adım öğreneceksiniz. Sonunda sadece bir fonksiyon çağrısıyla **HTML'den PDF oluşturabilir** ve **HTML'den görüntü oluşturabilirsiniz**.

## Önkoşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

- Python 3.8 ve üzeri yüklü
- Komut satırıyla temel aşinalık
- Dönüştürmek istediğiniz bir HTML dosyası (ör. `report.html`)

Harici hizmetlere gerek yok; her şey yerel olarak çalışır.

## Adım 1: Gerekli kütüphaneleri kurun

PDF çıktısı için **pdfkit**, PNG çıktısı için **imgkit** kullanacağız. İkisi de `wkhtmltopdf`/`wkhtmltoimage` ikili dosyaları etrafında ince Python sarmalayıcılarıdır ve HTML'yi WebKit motoru ile render eder.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Neden bu araçlar?**  
> `wkhtmltopdf` ve `wkhtmltoimage` sayfayı tam olarak bir tarayıcı gibi render ettikleri için piksel‑tam sonuçlar üretir. Ayrıca CSS, JavaScript ve modern HTML5 özelliklerini destekler, bu da onları üretim ortamları için güvenilir kılar.

## Adım 2: İkili dosyaların konumlarını doğrulayın

Sarmalayıcıların `wkhtmltopdf` ve `wkhtmltoimage` yürütülebilir dosyalarının nerede olduğunu bilmesi gerekir. Çoğu sistemde kurulumlar bu dosyaları `PATH` içine koyar, ancak açık bir yol da belirtebilirsiniz.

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

> **İpucu:** İkili dosyalar zaten `PATH` içinde ise, açık yolu atlayabilir ve sadece `pdfkit.configuration()`'ı argümansız kullanabilirsiniz.

## Adım 3: Yeniden kullanılabilir bir dönüşüm fonksiyonu yazın

Aşağıda bir HTML dosya yolunu alıp hem PDF hem de PNG üreten kompakt bir fonksiyon bulunuyor. Tek bir çağrıyla **HTML'yi PDF olarak kaydet** ve **HTML'yi PNG olarak kaydet** işlevlerini gösterir.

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

### Ana bölümlerin açıklaması

- **Dosya varlığı kontrolü** – HTML yolu yanlış olduğunda sessiz bir hatayı önler.
- **`enable-local-file-access`** – HTML'niz yerel CSS veya resimlere referans verdiğinde gereklidir.
- **Ayrı seçenek sözlükleri** – PDF ve PNG üretimi üzerinde ayrıntılı kontrol sağlar.
- **İstisna yönetimi** – CI boru hatlarında hata ayıklama için gerekli olan net hata mesajlarını gösterir.

## Adım 4: Dönüşüm betiğini çalıştırın

Küçük bir sürücü betiği oluşturun (veya etkileşimli çalıştırın) ve HTML dosyanız ile istenen çıktı konumlarını belirtin.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Betik çalıştırıldığında:

```bash
python convert_html.py
```

şu çıktıyı görmelisiniz:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Her iki dosya da belirtilen dizinde ortaya çıkar, sonraki işlemler için hazırdır (ör. e‑posta ekleri, arşivleme, web sunumu).

## Adım 5: Çıktıyı doğrulayın (isteğe bağlı)

Birkaç Python kontrolüyle sonuçları hızlıca teyit edebilirsiniz:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Sıfır olmayan bir boyut başarılı dönüşümü gösterir. PDF'i herhangi bir görüntüleyicide, PNG'yi bir resim düzenleyicide açarak düzenin orijinal HTML ile eşleştiğinden emin olun.

## Kenar Durumları ve Yaygın Tuzaklar

| Durum                                   | Çözüm                                                                                     |
|---------------------------------------- |------------------------------------------------------------------------------------------|
| HTML varlıklar için göreli URL'ler kullanıyor | Betik dosyasını HTML'nin bulunduğu dizinden çalıştırın veya seçeneklerde `base_url` ayarlayın. |
| Büyük sayfalar bellek dalgalanmalarına neden olur | Render'ı kontrol etmek için `--javascript-delay` veya `--zoom` seçeneklerini ekleyin. |
| Sunucuda fontlar eksik                    | Gerekli font paketlerini kurun veya HTML içinde `<link>` ile web fontlarını gömün. |
| Dönüşüm “exit status 1” hatasıyla başarısız oluyor | `enable-local-file-access` ayarlandığından emin olun; ayrıca wkhtml ikili dosyalarının çalıştırılabilir olduğunu kontrol edin. |

## Profesyonel ipucu: Toplu dönüşüm

Onlarca dosya için **HTML'den PDF oluşturmanız** gerekiyorsa, `convert_html` çağrısını bir döngü içinde sarın:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Bu desen, kodda minimal değişiklikle binlerce belgeye ölçeklenebilir.

## Sonuç

Artık Python kullanarak **HTML'yi PDF'ye dönüştürmek** ve **HTML'yi PNG olarak kaydetmek** için güvenilir, çapraz‑platform bir yönteme sahipsiniz. Tek `convert_html` fonksiyonu hem **HTML'yi PDF olarak kaydet** hem de **HTML'yi PNG olarak kaydet** işlevlerini gösterirken, çevresel kurulum **HTML'den PDF oluştur** ve **HTML'den görüntü oluştur** süreçlerini açık ve tekrarlanabilir bir şekilde açıklar.

Bundan sonra şu gelişmiş konuları keşfedebilirsiniz:

- PDF'ye üstbilgi/altbilgi ekleme (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- JavaScript‑tabanlı grafiklerle sayfaları render etme (`pdf_options["javascript-delay"]`)
- `concurrent.futures` ile toplu işleri paralelleştirme

Farklı seçeneklerle denemeler yapmaktan, özel CSS gömmekten veya betiği HTML yüklerini kabul eden bir web servisine entegre etmekten çekinmeyin.


## Sonra Ne Öğrenmelisin?


Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanarak yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanız ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmeniz için adım‑adım açıklamalı tam çalışan kod örnekleri içerir.

- [Python’da HTML’yi PDF’ye Dönüştür – Tam Adım‑Adım Kılavuz](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [Aspose kullanarak Python’da HTML’yi PDF olarak kaydetme](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [Aspose.HTML kullanarak Python’da HTML’yi PDF’ye dönüştürme](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}