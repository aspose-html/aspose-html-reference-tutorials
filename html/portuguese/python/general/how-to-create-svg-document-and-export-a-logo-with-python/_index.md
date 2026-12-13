---
category: general
date: 2026-11-30
description: Aprenda a criar um documento SVG, definir a cor de preenchimento do SVG
  e salvar o arquivo SVG em Python para exportar um logotipo como SVG.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create SVG document
- save SVG file
- how to generate SVG
- set fill color SVG
- export logo as SVG
language: pt
lastmod: 2026-11-30
og_description: Crie um documento SVG com Python, defina a cor de preenchimento do
  SVG e salve o arquivo SVG para exportar o logotipo como SVG em alguns passos fáceis.
og_image_alt: Diagram showing a created SVG document with a logo
og_title: Criar documento SVG em Python – guia passo a passo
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
title: Como criar um documento SVG e exportar um logotipo com Python
url: /pt/python/general/how-to-create-svg-document-and-export-a-logo-with-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como criar um documento SVG e exportar um logotipo com Python

Se você precisa **criar documento SVG** programaticamente, este guia mostra exatamente como fazer. Você verá como definir a cor de preenchimento SVG, adicionar formas básicas e **salvar arquivo SVG** para que possa **exportar logotipo como SVG** para uso na web ou impressão.

Gerar gráficos vetoriais em tempo real elimina a necessidade de ferramentas de design manuais. Ao final deste tutorial, você terá uma função Python reutilizável que produz um logotipo SVG limpo em qualquer tamanho que escolher.

## Pré-requisitos

* Python 3.8+ instalado  
* A biblioteca `svgwrite` (`pip install svgwrite`) – uma biblioteca leve de geração de SVG  
* Familiaridade básica com funções Python e caminhos de arquivos  

Nenhuma dependência de sistema adicional é necessária.

## Etapa 1: Criar documento SVG com svgwrite

O primeiro passo é instanciar um objeto `svgwrite.Drawing`. Esse objeto representa todo o arquivo SVG e fornece métodos para adicionar formas, texto e outros elementos vetoriais.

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

*Por que isso importa*: Inicializar o documento isola o contexto de desenho, permitindo reutilizar a mesma função para múltiplos logotipos ou ícones sem redefinir código boilerplate.

## Etapa 2: Definir cor de preenchimento SVG e adicionar formas

Um logotipo geralmente consiste em formas geométricas simples. Abaixo desenhamos um círculo azul e um retângulo branco, demonstrando **definir cor de preenchimento SVG** para cada elemento.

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

*Por que isso importa*: Definir explicitamente a cor de preenchimento garante renderização consistente em navegadores e editores vetoriais. O método `fill` aceita qualquer string de cor CSS, permitindo combinar paletas de marca com precisão.

## Etapa 3: Salvar arquivo SVG no disco

Após construir o gráfico, você precisa **salvar o arquivo SVG** para que ele possa ser usado por navegadores, ferramentas de design ou pipelines de CI.

```python
def save_svg(dwg: svgwrite.Drawing) -> None:
    """
    Writes the SVG document to the path specified when the Drawing was created.
    """
    dwg.save()
```

O método `svgwrite.Drawing.save()` grava um arquivo `.svg` codificado em UTF‑8. Como o nome do arquivo foi fornecido quando o documento foi criado, o local de saída é determinístico.

## Exemplo completo: Exportar logotipo como SVG

Juntando as partes, você obtém uma única rotina chamável que **exporta logotipo como SVG** com apenas uma linha de código.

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

### Saída esperada

Executar o script gera um arquivo `generated_svgs/logo.svg` com conteúdo semelhante a:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<svg height="200" width="200" version="1.1" xmlns="http://www.w3.org/2000/svg">
  <circle cx="50%" cy="50%" r="60" fill="#1E90FF" opacity="0.8"/>
  <rect x="30%" y="30%" width="40%" height="40%" fill="white"/>
</svg>
```

Abrir o arquivo em um navegador exibe um círculo azul com uma sobreposição de quadrado branco — exatamente o logotipo que scriptamos.

![Diagram showing a created SVG document with a logo](logo-preview.svg){alt="Diagrama mostrando um documento SVG criado com um logotipo"}

## Variações comuns e casos de borda

| Situação | Como adaptar o código |
|-----------|-----------------------|
| **Tamanho de canvas diferente** | Passe uma tupla `size` personalizada para `create_svg_document`, por exemplo, `(400, 400)`. |
| **Múltiplas cores** | Chame `element.fill(color='…')` para cada forma; você também pode usar gradientes via `svgwrite.gradients`. |
| **Fundo transparente** | Omitir qualquer `fill` no elemento raiz `<svg>`; o padrão é transparente. |
| **Incorporar texto** | Use `dwg.text('My Brand', insert=('50%', '80%'), text_anchor='middle').font(size=24, family='Arial')`. |
| **Geração em lote** | Percorra uma lista de nomes de arquivos e chame `export_logo_as_svg` para cada um, reutilizando a mesma lógica de desenho. |

**Dica profissional:** Ao gerar muitos SVGs em um pipeline de CI, defina `profile='tiny'` para manter o tamanho do arquivo abaixo de 5 KB, o que acelera o processamento subsequente.

## Conclusão

Agora você sabe como **criar documento SVG**, **definir cor de preenchimento SVG** e **salvar arquivo SVG** para **exportar logotipo como SVG** usando a biblioteca `svgwrite` do Python. A solução completa está encapsulada em funções reutilizáveis, facilitando a integração em serviços web, scripts de build automatizados ou utilitários de desktop.

Em seguida, você pode explorar:

* Adicionar animações **como gerar SVG** com elementos `<animate>`  
* Converter o SVG para PNG em tempo real usando `cairosvg`  
* Incorporar o SVG gerado diretamente em templates HTML para branding dinâmico  

Sinta-se à vontade para experimentar diferentes formas, cores e tamanhos — gráficos vetoriais oferecem escalabilidade infinita sem perda de qualidade. Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá-lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Criar Documento SVG – Adicionar um Círculo e Salvar como SVG](/html/english/python/general/create-svg-document-add-a-circle-and-save-as-svg/)
- [Criar Documento SVG em Python – Guia de Conversão de SVG para PNG](/html/english/python/general/create-svg-document-in-python-convert-svg-to-png-guide/)
- [Carregar Arquivo SVG Python – Guia Completo de Exportação, Incorporação e Conversão](/html/english/python/general/load-svg-file-python-complete-guide-to-export-embed-convert/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}