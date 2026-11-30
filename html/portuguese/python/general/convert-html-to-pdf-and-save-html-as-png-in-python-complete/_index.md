---
category: general
date: 2026-11-30
description: Converta HTML em PDF usando Python com um script simples. Também aprenda
  como salvar HTML como PNG e gerar PDF a partir de HTML rapidamente.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: pt
lastmod: 2026-11-30
og_description: Converter HTML para PDF usando Python e também salvar HTML como PNG.
  Siga este tutorial passo a passo para gerar PDFs e imagens a partir de HTML rapidamente.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: Converter HTML para PDF e salvar HTML como PNG – Guia Python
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
title: Converter HTML em PDF e salvar HTML como PNG em Python – guia completo
url: /pt/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Converter HTML para PDF e salvar HTML como PNG em Python – guia completo

Se você precisa **converter HTML para PDF** de forma dinâmica, este tutorial mostra um script Python pronto‑para‑usar que faz exatamente isso. Além disso, você verá como **salvar HTML como PNG** para gerar uma imagem a partir do mesmo arquivo fonte sem sair do seu código.

Você percorrerá a instalação de um wrapper leve, a configuração do motor subjacente e a escrita de algumas linhas de código que tratam tanto da saída PDF quanto PNG. Ao final, será capaz de **gerar PDF a partir de HTML** e **gerar imagem a partir de HTML** com apenas uma chamada de função.

## Pré‑requisitos

Antes de começar, certifique‑se de que você tem:

- Python 3.8 ou mais recente instalado
- Familiaridade básica com a linha de comando
- Um arquivo HTML que você deseja converter (por exemplo, `report.html`)

Nenhum serviço externo é necessário; tudo roda localmente.

## Etapa 1: Instalar as bibliotecas necessárias

Usaremos **pdfkit** para saída PDF e **imgkit** para saída PNG. Ambos são wrappers Python leves em torno dos binários `wkhtmltopdf`/`wkhtmltoimage`, que renderizam HTML usando o motor WebKit.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **Por que essas ferramentas?**  
> `wkhtmltopdf` e `wkhtmltoimage` produzem resultados pixel‑perfeitos porque renderizam a página exatamente como um navegador faria. Eles também suportam CSS, JavaScript e recursos modernos do HTML5, tornando‑os confiáveis para cargas de trabalho de produção.

## Etapa 2: Verificar a localização dos binários

Os wrappers precisam saber onde os executáveis `wkhtmltopdf` e `wkhtmltoimage` estão instalados. Na maioria dos sistemas, os instaladores os colocam no `PATH`, mas você também pode especificar um caminho explícito.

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

> **Dica:** Se os binários já estiverem no seu `PATH`, você pode omitir o caminho explícito e simplesmente usar `pdfkit.configuration()` sem argumentos.

## Etapa 3: Escrever uma função reutilizável de conversão

Abaixo está uma função compacta que aceita o caminho de um arquivo HTML e produz tanto um PDF quanto um PNG. Ela demonstra **salvar HTML como PDF** e **salvar HTML como PNG** em uma única chamada.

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

### Explicação das partes principais

- **Verificação de existência do arquivo** – evita falhas silenciosas quando o caminho do HTML está errado.  
- **`enable-local-file-access`** – necessário quando seu HTML referencia CSS ou imagens locais.  
- **Dicionários de opções separados** – dão controle granular sobre a geração de PDF vs. PNG.  
- **Tratamento de exceções** – exibe mensagens de erro claras, essencial para depuração em pipelines de CI.

## Etapa 4: Executar o script de conversão

Crie um pequeno script driver (ou execute interativamente) que aponte para seu arquivo HTML e os locais de saída desejados.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

Ao executar o script:

```bash
python convert_html.py
```

você deverá ver:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

Ambos os arquivos aparecerão no diretório especificado, prontos para processamento posterior (por exemplo, anexos de e‑mail, armazenamento de arquivamento ou serviço web).

## Etapa 5: Verificar a saída (opcional)

Você pode confirmar rapidamente os resultados com algumas verificações em Python:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

Um tamanho diferente de zero indica que a conversão foi bem‑sucedida. Abra o PDF em qualquer visualizador e o PNG em um editor de imagens para garantir que o layout corresponde ao HTML original.

## Casos de borda e armadilhas comuns

| Situação                                 | Solução                                                                                     |
|------------------------------------------|---------------------------------------------------------------------------------------------|
| HTML usa URLs relativas para recursos   | Execute o script a partir do diretório que contém o HTML, ou defina `base_url` nas opções. |
| Páginas grandes causam picos de memória  | Adicione as opções `--javascript-delay` ou `--zoom` para controlar a renderização.          |
| Fontes ausentes no servidor              | Instale os pacotes de fontes necessários ou incorpore fontes web via `<link>` no HTML.    |
| Conversão falha com “exit status 1”      | Garanta que `enable-local-file-access` esteja definido; verifique também se os binários wkhtml são executáveis. |

## Dica avançada: Conversão em lote

Se você precisar **gerar PDF a partir de HTML** para dezenas de arquivos, envolva a chamada `convert_html` em um loop:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

Esse padrão escala para milhares de documentos com mudanças mínimas no código.

## Conclusão

Agora você tem um método confiável e multiplataforma para **converter HTML para PDF** e **salvar HTML como PNG** usando Python. A única função `convert_html` demonstra tanto **salvar HTML como PDF** quanto **salvar HTML como PNG**, enquanto a configuração ao redor explica **gerar PDF a partir de HTML** e **gerar imagem a partir de HTML** de forma clara e reproduzível.

A partir daqui, você pode explorar tópicos avançados como:

- Adicionar cabeçalhos/rodapés ao PDF (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- Renderizar páginas com gráficos gerados por JavaScript (`pdf_options["javascript-delay"]`)
- Paralelizar trabalhos em lote com `concurrent.futures`

Sinta‑se à vontade para experimentar diferentes opções, incorporar CSS personalizado ou integrar o script a um serviço web que aceita payloads HTML.

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas de implementação em seus próprios projetos.

- [Convert HTML to PDF in Python – Complete Step‑by‑Step Guide](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [How to save HTML as PDF in Python using Aspose](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [How to convert HTML to PDF in Python using Aspose.HTML](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}