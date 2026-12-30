---
category: general
date: 2026-12-30
description: Aprenda como salvar um documento HTML recortado com Aspose.HTML para
  Python. Configure a profundidade de manipulação de recursos e gere uma saída limpa
  em minutos.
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
language: pt
lastmod: 2026-12-30
og_description: Salve o documento HTML recortado com Aspose.HTML para Python. Siga
  este guia para configurar a profundidade de tratamento de recursos e produzir uma
  saída HTML limpa.
og_image_alt: Screenshot of Python code using Aspose.HTML to save a trimmed HTML document
og_title: Salvar documento HTML recortado com Aspose.HTML para Python – guia passo
  a passo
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
title: Como salvar documento HTML recortado usando Aspose.HTML para Python
url: /pt/python/general/how-to-save-trimmed-html-document-using-aspose-html-for-pyth/
---

# Como salvar documento HTML recortado usando Aspose.HTML para Python

Se você precisa **salvar documento HTML recortado** após remover recursos desnecessários, este guia mostra os passos exatos. Você verá como carregar um arquivo HTML, configurar a profundidade de tratamento de recursos e escrever um arquivo de saída limpo com Aspose.HTML para Python.

Recortar HTML reduz o tamanho da página, melhora o tempo de carregamento e elimina links quebrados. O tutorial cobre o fluxo de trabalho completo, desde os pré-requisitos até a verificação, e responde a cenários comuns de “e se”, como lidar com árvores de recursos profundas ou preservar ativos específicos.

## Pré-requisitos

- Python 3.8 ou mais recente instalado.
- Uma licença ativa do Aspose.HTML para Python (ou uma chave de avaliação temporária).
- O pacote `aspose-html` instalado via `pip install aspose-html`.
- Um arquivo HTML de origem (`input.html`) colocado em um diretório conhecido.

Esses itens garantem que o código seja executado sem configuração adicional.

## Etapa 1: Carregar o documento HTML com a classe HTMLDocument

A classe `HTMLDocument` representa o arquivo de origem na memória. Carregar o arquivo é o primeiro requisito para qualquer processamento posterior.

```python
from aspose.html import HTMLDocument

# Load the source HTML document
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html")
```

*Por que isso importa*: Instanciar `HTMLDocument` analisa a marcação, constrói uma árvore DOM e prepara o documento para manipulação. Sem carregar o documento, as opções de salvamento subsequentes não têm contexto.

## Etapa 2: Criar HtmlSaveOptions e definir a profundidade de tratamento de recursos

`HtmlSaveOptions` permite controlar como os recursos (imagens, CSS, scripts) são tratados durante a operação de salvamento. Ajustar `resource_handling_options.max_handling_depth` define quantos níveis de recursos vinculados a biblioteca seguirá.

```python
from aspose.html import HtmlSaveOptions, ResourceHandlingOptions

# Create save options and configure resource handling depth
save_options = HtmlSaveOptions()
save_options.resource_handling_options = ResourceHandlingOptions()
save_options.resource_handling_options.max_handling_depth = 4
```

*Por que isso importa*: Uma profundidade de `4` indica ao Aspose.HTML para seguir até quatro camadas de recursos vinculados (por exemplo, um arquivo CSS que importa outro CSS). Definir a profundidade evita recursão infinita e recorta a saída para os ativos mais relevantes.

### Entendendo “profundidade de tratamento de recursos”

- **Profundidade 0** – Nenhum recurso externo é salvo; apenas o HTML original permanece.
- **Profundidade 1** – Recursos vinculados diretamente (imagens, CSS, JS) são salvos.
- **Profundidade 2‑4** – Recursos aninhados (por exemplo, CSS importando outro CSS) também são salvos.
- **Profundidade > 4** – Raramente necessário; pode aumentar o tempo de processamento.

Escolha uma profundidade que corresponda aos requisitos do seu projeto. Para a maioria das tarefas de recorte de páginas web, uma profundidade de 3‑4 equilibra completude e desempenho.

## Etapa 3: Salvar o documento HTML recortado

Com as opções configuradas, chame o método `save` para gravar o arquivo limpo. Esta operação respeita a configuração de profundidade e remove quaisquer recursos além do limite configurado.

```python
# Save the trimmed document using the configured options
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

*Por que isso importa*: O método `save` grava um novo arquivo HTML que contém apenas os recursos até a profundidade especificada. O resultado é um **documento HTML recortado salvo** que carrega mais rápido e é mais fácil de arquivar.

## Etapa 4: Verificar a saída (opcional, mas recomendado)

Após salvar, abra `output.html` em um navegador ou analise-o com uma ferramenta como BeautifulSoup para garantir que recursos indesejados foram removidos.

```python
from bs4 import BeautifulSoup

with open("YOUR_DIRECTORY/output.html", "r", encoding="utf-8") as f:
    soup = BeautifulSoup(f, "html.parser")

# Count <img> tags to verify image trimming
img_count = len(soup.find_all("img"))
print(f"Number of images in trimmed document: {img_count}")
```

A contagem impressa deve refletir apenas as imagens que estavam dentro da profundidade de tratamento. Se o número for maior que o esperado, reveja o valor de `max_handling_depth`.

## Lidando com casos de borda comuns

### 1. Recursos ausentes

Se um recurso vinculado não existir no disco ou não puder ser baixado, o Aspose.HTML o ignora silenciosamente. Para detectar ativos ausentes, habilite o registro de logs:

```python
save_options.logging = True  # Enable detailed logs
```

Verifique a saída do console para avisos sobre arquivos indisponíveis.

### 2. Arquivos CSS grandes com muitas importações

Cadeias profundas de importação de CSS podem exceder a profundidade padrão. Aumente `max_handling_depth` com cautela, pois valores mais altos podem aumentar o consumo de memória.

### 3. Preservando recursos específicos

Se precisar manter um script ou folha de estilo específico independentemente da profundidade, adicione-o manualmente após a gravação:

```python
# Append a custom script tag after trimming
script_tag = html_doc.create_element("script")
script_tag.set_attribute("src", "essential.js")
html_doc.body.append_child(script_tag)
html_doc.save("YOUR_DIRECTORY/output.html", save_options)
```

### 4. Problemas de codificação

Aspose.HTML respeita a codificação do documento original. Para arquivos fonte UTF‑8, nenhuma etapa extra é necessária. Para outras codificações, especifique o charset ao carregar:

```python
html_doc = HTMLDocument("YOUR_DIRECTORY/input.html", encoding="iso-8859-1")
```

## Dicas profissionais para recorte ideal

- **Reutilizar opções de salvamento**: Crie uma única instância de `HtmlSaveOptions` se você processar muitos arquivos em um loop; isso reduz a sobrecarga de criação de objetos.
- **Processamento em lote**: Combine carregamento, configuração e salvamento dentro de um loop `for` para automatizar o recorte de um diretório inteiro.
- **Perfil de desempenho**: Use o módulo `time` do Python para medir como diferentes valores de profundidade afetam o tempo de processamento, especialmente em sites grandes.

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

## Perguntas frequentes

**Q: O documento recortado mantém estilos inline?**  
A: Sim. Atributos `style` inline fazem parte da marcação HTML e são preservados independentemente da profundidade.

**Q: Posso excluir JavaScript mantendo CSS?**  
A: Defina `save_options.resource_handling_options.resource_type = ResourceType.CSS` para limitar o tratamento apenas ao CSS.

**Q: Fontes externas serão baixadas?**  
A: Fontes referenciadas via `@font-face` são tratadas como recursos. Sua inclusão depende da profundidade configurada e do filtro `resource_type`.

## Conclusão

Agora você sabe como **salvar documento HTML recortado** usando Aspose.HTML para Python, configurar a `profundidade de tratamento de recursos` e verificar a saída limpa. O guia abordou o carregamento da classe HTMLDocument, a definição de HtmlSaveOptions, o tratamento de casos de borda e a otimização de operações em lote.

Em seguida, explore tópicos relacionados como **converter HTML para PDF com Aspose.HTML**, **incorporar fontes em páginas recortadas**, ou **integrar o processo de recorte em um pipeline CI**. Experimente diferentes valores de profundidade e filtros de recursos para adaptar a saída aos objetivos de desempenho do seu projeto.

---  
## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá-lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como configurar o tratamento de recursos HTML em Python e carregar um documento HTML](/html/english/python/general/how-to-configure-html-resource-handling-in-python-and-load-a/)
- [Como definir max_handling_depth no Aspose.HTML Python – Guia Completo](/html/english/python/general/how-to-set-max-handling-depth-in-aspose-html-python-complete/)
- [Como limitar a profundidade de recursos aninhados com Aspose.HTML em Python](/html/english/python/general/how-to-limit-nested-resource-depth-with-aspose-html-in-pytho/)