---
category: general
date: 2026-11-30
description: Pelajari cara membuat dokumen SVG, mengatur warna isi SVG, dan menyimpan
  file SVG dengan Python untuk mengekspor logo sebagai SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: id
lastmod: 2026-11-30
og_description: Buat dokumen SVG dengan Python, atur warna isian SVG, dan simpan file
  SVG untuk mengekspor logo sebagai SVG dalam beberapa langkah mudah.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Buat dokumen SVG di Python – panduan langkah demi langkah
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
title: Cara membuat dokumen SVG dan mengekspor logo dengan Python
url: /id/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara membuat dokumen SVG dan mengekspor logo dengan Python

Jika Anda perlu **membuat dokumen SVG** secara programatik, panduan ini menunjukkan cara tepatnya. Anda akan melihat cara mengatur warna isi SVG, menambahkan bentuk dasar, dan **menyimpan file SVG** sehingga Anda dapat **mengekspor logo sebagai SVG** untuk penggunaan web atau cetak.

Membuat grafik vektor secara dinamis menghilangkan kebutuhan akan alat desain manual. Pada akhir tutorial ini Anda akan memiliki fungsi Python yang dapat digunakan kembali yang menghasilkan logo SVG bersih dalam ukuran apa pun yang Anda pilih.

## Prasyarat

Sebelum memulai, pastikan Anda memiliki:

* Python 3.8+ terpasang  
* Library `svgwrite` (`pip install svgwrite`) – library generasi SVG yang ringan  
* Familiaritas dasar dengan fungsi Python dan jalur file  

Tidak ada ketergantungan sistem tambahan yang diperlukan.

## Langkah 1: Buat dokumen SVG dengan svgwrite

Langkah pertama adalah menginstansiasi objek `svgwrite.Drawing`. Objek ini mewakili seluruh file SVG dan memberikan Anda metode untuk menambahkan bentuk, teks, dan elemen vektor lainnya.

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

*Mengapa ini penting*: Menginisialisasi dokumen memisahkan konteks gambar, memungkinkan Anda menggunakan fungsi yang sama untuk banyak logo atau ikon tanpa harus menulis ulang kode boilerplate.

## Langkah 2: Atur warna isi SVG dan tambahkan bentuk

Logo biasanya terdiri dari bentuk geometris sederhana. Di bawah ini kami menggambar lingkaran biru dan persegi panjang putih, memperlihatkan **set fill color SVG** untuk setiap elemen.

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

*Mengapa ini penting*: Menetapkan warna isi secara eksplisit memastikan rendering yang konsisten di semua browser dan editor vektor. Metode `fill` menerima string warna CSS apa pun, memungkinkan Anda mencocokkan palet merek dengan tepat.

## Langkah 3: Simpan file SVG ke disk

Setelah membangun grafik, Anda perlu **menyimpan file SVG** agar dapat digunakan oleh browser, alat desain, atau pipeline CI.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

Metode `svgwrite.Drawing.save()` menulis file `.svg` yang terkode UTF‑8. Karena nama file sudah diberikan saat dokumen dibuat, lokasi output menjadi deterministik.

## Contoh lengkap: Ekspor logo sebagai SVG

Menggabungkan semua bagian memberi Anda satu rutin yang dapat dipanggil yang **export logo as SVG** dengan hanya satu baris kode.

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

### Output yang diharapkan

Menjalankan skrip menghasilkan file `generated_svgs/logo.svg` dengan konten serupa:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Membuka file di browser menampilkan lingkaran biru dengan overlay kotak putih—tepat logo yang kami skrip.

![Diagram showing a created SVG document with a logo](logo-preview.svg){alt="Diagram yang menunjukkan dokumen SVG yang dibuat dengan logo"}

## Variasi umum dan kasus tepi

| Situasi | Cara menyesuaikan kode |
|-----------|-----------------------|
| **Ukuran kanvas berbeda** | Berikan tuple `size` khusus ke `create_svg_document`, misalnya `(400, 400)`. |
| **Beberapa warna** | Panggil `element.fill(color='…')` untuk setiap bentuk; Anda juga dapat menggunakan gradien melalui `svgwrite.gradients`. |
| **Latar belakang transparan** | Hilangkan `fill` apa pun pada elemen `<svg>` root; defaultnya transparan. |
| **Menyisipkan teks** | Gunakan `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Generasi batch** | Loop melalui daftar nama file dan panggil `export_logo_as_svg` untuk masing‑masing, menggunakan kembali logika gambar yang sama. |

**Pro tip:** Saat menghasilkan banyak SVG dalam pipeline CI, atur `profile='tiny'` untuk menjaga ukuran file di bawah 5 KB, yang mempercepat pemrosesan selanjutnya.

## Kesimpulan

Anda kini tahu cara **membuat dokumen SVG**, **mengatur warna isi SVG**, dan **menyimpan file SVG** untuk **mengekspor logo sebagai SVG** menggunakan library `svgwrite` Python. Solusi lengkapnya dibungkus dalam fungsi yang dapat digunakan kembali, memudahkan integrasi ke layanan web, skrip build otomatis, atau utilitas desktop.

Selanjutnya, Anda dapat menjelajahi:

* Menambahkan **cara menghasilkan animasi SVG** dengan elemen `<animate>`  
* Mengonversi SVG ke PNG secara langsung menggunakan `cairosvg`  
* Menyematkan SVG yang dihasilkan langsung ke dalam templat HTML untuk branding dinamis  

Silakan bereksperimen dengan bentuk, warna, dan ukuran yang berbeda—grafik vektor memberi Anda skalabilitas tak terbatas tanpa kehilangan kualitas. Selamat coding!


## Apa yang Harus Anda Pelajari Selanjutnya?


Tutorial berikut mencakup topik terkait yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber menyertakan contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda sendiri.

- [Create SVG Document – Add a Circle and Save as SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Create SVG Document in Python – Convert SVG to PNG Guide](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Load SVG File Python – Complete Guide to Export, Embed & Convert](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}