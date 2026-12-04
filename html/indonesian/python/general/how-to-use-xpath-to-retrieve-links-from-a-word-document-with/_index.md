---
category: general
date: 2026-12-03
description: Pelajari cara menggunakan XPath dalam Python dengan Aspose.Words untuk
  memilih elemen berdasarkan kelas dan mengambil tautan dari dokumen Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to use xpath
- select elements by class
- how to query word
- retrieve links from word
- select nodes with xpath
language: id
lastmod: 2026-12-03
og_description: Cara menggunakan XPath di Python dengan Aspose.Words untuk memilih
  elemen berdasarkan kelas dan mengambil tautan dari dokumen Word. Ikuti contoh lengkapnya.
og_image_alt: Diagram illustrating how to use XPath to select link elements in a Word
  document
og_title: Cara menggunakan XPath untuk mengambil tautan dari dokumen Word – panduan
  langkah demi langkah
schemas:
- author: Aspose
  dateModified: '2026-12-03'
  description: Learn how to use XPath in Python with Aspose.Words to select elements
    by class and retrieve links from a Word document.
  headline: How to use XPath to retrieve links from a Word document with Aspose.Words
  type: TechArticle
tags:
- Aspose.Words
- Python
- XPath
- Word automation
title: Cara menggunakan XPath untuk mengambil tautan dari dokumen Word dengan Aspose.Words
url: /id/python/general/how-to-use-xpath-to-retrieve-links-from-a-word-document-with/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Cara menggunakan XPath untuk mengambil tautan dari dokumen Word dengan Aspose.Words

Jika Anda perlu **how to use xpath** untuk mengambil data spesifik dari file Word, panduan ini menunjukkan hal tersebut secara tepat. Anda akan melihat cara men‑query .docx, memilih elemen berdasarkan kelas, dan mengambil tautan dari Word tanpa menulis XML secara manual.

Contoh ini menggunakan Aspose.Words for Python via .NET, tetapi konsep‑konsep—sintaks XPath, pemilihan berbasis kelas, dan pengambilan node—berlaku untuk library apa pun yang mengekspos Word DOM. Pada akhir tutorial ini Anda akan dapat:

* Memuat dokumen Word secara programatis.  
* Menggunakan ekspresi XPath untuk **select elements by class**.  
* Menggunakan selector CSS sebagai alternatif.  
* Mengiterasi set hasil dan mengekstrak URL hyperlink.

> **Prerequisite** – Anda harus memiliki lisensi Aspose.Words for Python yang valid (atau menggunakan evaluasi gratis) dan Python 3.8+ terpasang.

---

## Cara menggunakan XPath dengan Aspose.Words

Langkah pertama adalah membuat objek `Document` yang mewakili file .docx. Aspose.Words memuat seluruh paket Open XML ke dalam memori, menyediakan API mirip DOM yang dapat Anda query dengan XPath.

```python
# Step 1: Load the document you want to query
from aspose.words import Document

# Replace the path with your own .docx file
doc = Document("YOUR_DIRECTORY/input.docx")
```

**Why this matters:** Memuat dokumen sekali memberi Anda satu sumber kebenaran. Semua query selanjutnya dijalankan terhadap model dalam memori ini, yang cepat dan aman untuk akses berulang.

---

## Memilih elemen berdasarkan kelas menggunakan XPath

XPath dapat menyaring node berdasarkan nilai atribut, menjadikannya sempurna untuk skenario “select elements by class”. Dalam dokumen Word, hyperlink disimpan sebagai elemen `<w:hyperlink>` yang ditampilkan sebagai `<a>` dalam tampilan HTML. Atribut `class` bukan bagian dari skema Word asli, tetapi jika Anda menyisipkan HTML khusus atau menggunakan kontrol konten yang dipetakan ke kelas, atribut tersebut akan ada.

```python
# Step 2: Select all <a> elements with class="link" using an XPath expression
xpath_nodes = doc.select_nodes("//a[@class='link']")
```

**Explanation**

* `//a` – memilih semua elemen `<a>` pada kedalaman berapa pun.  
* `[@class='link']` – membatasi pemilihan ke node yang atribut `class`‑nya sama dengan **link**.  

Hasilnya, `xpath_nodes`, adalah kumpulan objek `Node` yang dapat Anda iterasi.

---

## Mengambil tautan dari Word menggunakan selector CSS

Aspose.Words juga mendukung selector bergaya CSS melalui metode `query_selector_all`. Ini berguna ketika Anda lebih nyaman dengan sintaks CSS atau perlu menggabungkan beberapa selector.

```python
# Step 3: Select the same elements using a CSS selector
css_nodes = doc.query_selector_all("a.link")
```

**Why use CSS?**  
Selector CSS sering lebih singkat dan lebih mudah dibaca bagi pengembang yang bekerja pada front‑end web. Selector `a.link` berarti “elemen `<a>` apa pun dengan kelas *link*”, yang secara langsung sesuai dengan ekspresi XPath yang kami gunakan sebelumnya.

---

## Mengiterasi node yang dipilih dan mengekstrak URL

Baik `xpath_nodes` maupun `css_nodes` berisi objek hyperlink. Anda dapat mengambil atribut `href` (URL sebenarnya) seperti ini:

```python
def extract_hyperlinks(node_collection):
    links = []
    for node in node_collection:
        # The node represents a hyperlink; its "href" attribute holds the URL.
        href = node.get_attribute("href")
        if href:
            links.append(href)
    return links

# Using XPath result
xpath_links = extract_hyperlinks(xpath_nodes)
print("Links found with XPath:", xpath_links)

# Using CSS selector result
css_links = extract_hyperlinks(css_nodes)
print("Links found with CSS selector:", css_links)
```

**Expected output**

```
Links found with XPath: ['https://example.com/page1', 'https://example.org/resource']
Links found with CSS selector: ['https://example.com/page1', 'https://example.org/resource']
```

Jika dokumen tidak berisi elemen `<a class="link">` yang cocok, kedua daftar akan kosong.

---

## Memilih node dengan XPath – tips lanjutan

Meskipun ekspresi dasar bekerja untuk satu kelas, file Word dunia nyata sering memiliki banyak kelas atau atribut tambahan. Berikut beberapa pola yang mungkin Anda perlukan:

| Tujuan | Ekspresi XPath | Penjelasan |
|------|------------------|-------------|
| Cocokkan semua `<a>` yang memiliki kelas **link** *atau* **button** | `//a[contains(@class, 'link') or contains(@class, 'button')]` | `contains()` memeriksa substring, berguna ketika atribut `class` berisi beberapa nilai dipisahkan spasi. |
| Pilih hyperlink yang URL‑nya mengandung `example.com` | `//a[contains(@href, 'example.com')]` | Memfilter langsung pada atribut `href`. |
| Ambil tautan di dalam gaya paragraf tertentu | `//p[@style='Heading1']//a[@class='link']` | Membatasi pencarian ke wilayah dengan gaya tertentu. |

**Pro tip:** Saat menangani banyak kelas, hindari positif palsu dengan mencocokkan kata lengkap:

```python
# Exact match for a single class among many
xpath_nodes = doc.select_nodes("//a[contains(concat(' ', normalize-space(@class), ' '), ' link ')]")
```

---

## Kesalahan umum dan cara menghindarinya

| Masalah | Gejala | Solusi |
|-------|----------|-----|
| **Missing `class` attribute** – Anda menambahkan hyperlink tetapi tidak menetapkan kelas. | `xpath_nodes` mengembalikan 0 hasil. | Pastikan Anda menetapkan kelas saat menyisipkan hyperlink, misalnya `doc.insert_hyperlink(..., class_name='link')`. |
| **Namespace confusion** – XML Word menggunakan namespace (`w:`) yang dapat merusak XPath sederhana. | XPath menghasilkan error “Invalid expression”. | Gunakan overload `select_nodes` yang menerima `NamespaceManager`, atau gunakan tampilan HTML sederhana yang disediakan Aspose.Words (seperti ditunjukkan di atas). |
| **Case sensitivity** – XPath bersifat case‑sensitive. | Mencari `//A[@class='link']` tidak menghasilkan apa‑apa. | Selalu cocokkan huruf tepat pada nama elemen (`a`). |
| **Large documents** – Men‑query file Word 100 halaman dapat lambat. | Kinerja terlihat lambat. | Muat dokumen sekali, gunakan kembali objek `Document` yang sama, dan batasi ruang lingkup XPath ke subtree yang lebih kecil bila memungkinkan (misalnya `//body//a[@class='link']`). |

---

## Contoh lengkap yang dapat dijalankan

Berikut adalah skrip mandiri yang dapat Anda salin, sesuaikan jalur file, dan jalankan langsung.

```python
# ------------------------------------------------------------
# Full example: retrieve all hyperlinks with class="link"
# from a Word document using Aspose.Words for Python.
# ------------------------------------------------------------
from aspose.words import Document

def load_document(path: str) -> Document:
    """Loads a .docx file and returns the Document object."""
    return Document(path)

def select_by_xpath(doc: Document):
    """Selects <a> elements with class='link' using XPath."""
    return doc.select_nodes("//a[@class='link']")

def select_by_css(doc: Document):
    """Selects the same elements using a CSS selector."""
    return doc.query_selector_all("a.link")

def extract_hyperlinks(nodes):
    """Extracts the href attribute from a collection of nodes."""
    links = []
    for node in nodes:
        href = node.get_attribute("href")
        if href:
            links.append(href)
    return links

def main():
    # Adjust this path to point at your .docx file
    doc_path = "YOUR_DIRECTORY/input.docx"
    doc = load_document(doc_path)

    xpath_nodes = select_by_xpath(doc)
    css_nodes   = select_by_css(doc)

    xpath_links = extract_hyperlinks(xpath_nodes)
    css_links   = extract_hyperlinks(css_nodes)

    print("Links found with XPath:", xpath_links)
    print("Links found with CSS selector:", css_links)

if __name__ == "__main__":
    main()
```

Menjalankan skrip mencetak dua daftar identik—satu dihasilkan oleh **how to use xpath**, yang lainnya oleh alternatif CSS. Ini menunjukkan bahwa kedua gaya query dapat dipertukarkan untuk kasus penggunaan “select elements by class”.

---

## Kesimpulan

Anda kini tahu **how to use xpath** dengan Aspose.Words untuk **select elements by class**, **retrieve links from Word**, dan bahkan **select nodes with xpath** menggunakan pola yang lebih maju. Teknik yang sama memungkinkan Anda **how to query word** dokumen untuk data berbasis atribut apa pun, memberi Anda kontrol detail atas tugas otomasi Word.

Langkah selanjutnya yang dapat Anda jelajahi:

* Menggabungkan XPath dengan kontrol konten Word untuk mengekstrak data formulir.  
* Menggunakan selector CSS untuk query dinamis ketika nama kelas diberikan oleh input pengguna.  
* Mengekspor URL yang diekstrak ke CSV atau basis data untuk pemrosesan lebih lanjut.  

Silakan bereksperimen dengan pola di atas, dan sesuaikan dengan struktur dokumen Anda sendiri. Selamat coding!

## Apa yang Harus Anda Pelajari Selanjutnya?

Tutorial berikut mencakup topik terkait erat yang membangun teknik yang ditunjukkan dalam panduan ini. Setiap sumber mencakup contoh kode lengkap yang berfungsi dengan penjelasan langkah demi langkah untuk membantu Anda menguasai fitur API tambahan dan mengeksplorasi pendekatan implementasi alternatif dalam proyek Anda.

- [How to Use Aspose – Convert HTML to Markdown and Extract Links](/html/english/python/general/how-to-use-aspose-convert-html-to-markdown-and-extract-links/)
- [How to Export Links: Convert HTML to Markdown with Aspose.Words](/html/english/python/general/how-to-export-links-convert-html-to-markdown-with-aspose-wor/)
- [How to use resource options with Aspose.HTML for Python](/html/english/python/general/how-to-use-resource-options-with-aspose-html-for-python/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}