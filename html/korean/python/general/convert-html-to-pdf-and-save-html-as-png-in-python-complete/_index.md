---
category: general
date: 2026-11-30
description: 간단한 스크립트를 사용하여 Python으로 HTML을 PDF로 변환합니다. 또한 HTML을 PNG로 저장하고 HTML에서 빠르게
  PDF를 생성하는 방법을 배워보세요.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- convert html to pdf
- save html as pdf
- save html as png
- generate pdf from html
- generate image from html
language: ko
lastmod: 2026-11-30
og_description: Python을 사용하여 HTML을 PDF로 변환하고 HTML을 PNG로 저장합니다. 이 단계별 튜토리얼을 따라 HTML에서
  PDF와 이미지를 빠르게 생성하세요.
og_image_alt: Screenshot showing a PDF generated from HTML using Python – convert
  html to pdf
og_title: HTML을 PDF로 변환하고 HTML을 PNG로 저장 – Python 가이드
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
title: Python에서 HTML을 PDF로 변환하고 HTML을 PNG로 저장하기 – 완전 가이드
url: /ko/python/general/convert-html-to-pdf-and-save-html-as-png-in-python-complete/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Python에서 HTML을 PDF로 변환하고 HTML을 PNG로 저장하기 – 완전 가이드

실시간으로 **HTML을 PDF로 변환**해야 한다면, 이 튜토리얼에서는 바로 실행할 수 있는 Python 스크립트를 보여줍니다. 또한 **HTML을 PNG로 저장**하는 방법을 확인하여 동일한 소스 파일에서 코드를 떠나지 않고 이미지도 생성할 수 있습니다.

가벼운 래퍼 설치, 기본 엔진 설정, PDF와 PNG 출력을 모두 처리하는 몇 줄의 코드를 작성하는 과정을 단계별로 안내합니다. 최종적으로 **HTML에서 PDF 생성** 및 **HTML에서 이미지 생성**을 단 한 번의 함수 호출로 수행할 수 있게 됩니다.

## 사전 요구 사항

시작하기 전에 다음이 준비되어 있는지 확인하세요:

- Python 3.8 이상 설치
- 명령줄에 대한 기본적인 이해
- 변환하려는 HTML 파일 (예: `report.html`)

외부 서비스가 필요하지 않으며, 모든 것이 로컬에서 실행됩니다.

## 1단계: 필요한 라이브러리 설치

PDF 출력에는 **pdfkit**, PNG 출력에는 **imgkit**을 사용합니다. 두 라이브러리 모두 `wkhtmltopdf`/`wkhtmltoimage` 바이너리를 감싸는 얇은 Python 래퍼이며, WebKit 엔진으로 HTML을 렌더링합니다.

```bash
# Install the Python wrappers
pip install pdfkit imgkit

# On macOS you can install wkhtmltopdf via Homebrew
brew install wkhtmltopdf

# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y wkhtmltopdf
```

> **왜 이 도구들을 사용하는가?**  
> `wkhtmltopdf`와 `wkhtmltoimage`는 페이지를 브라우저와 동일하게 렌더링하기 때문에 픽셀 단위로 정확한 결과를 제공합니다. 또한 CSS, JavaScript, 최신 HTML5 기능을 지원해 프로덕션 환경에서도 신뢰할 수 있습니다.

## 2단계: 바이너리 위치 확인

래퍼가 `wkhtmltopdf`와 `wkhtmltoimage` 실행 파일이 어디에 있는지 알아야 합니다. 대부분의 시스템에서는 설치 프로그램이 이들을 `PATH`에 배치하지만, 명시적인 경로를 지정할 수도 있습니다.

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

> **팁:** 바이너리가 이미 `PATH`에 있다면, 명시적인 경로를 생략하고 인수 없이 `pdfkit.configuration()`만 사용하면 됩니다.

## 3단계: 재사용 가능한 변환 함수 작성

아래는 HTML 파일 경로를 받아 PDF와 PNG를 모두 생성하는 간결한 함수 예시입니다. **HTML을 PDF로 저장**과 **HTML을 PNG로 저장**을 한 번에 수행합니다.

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

### 핵심 부분 설명

- **파일 존재 여부 확인** – HTML 경로가 잘못되었을 때 조용히 실패하는 것을 방지합니다.
- **`enable-local-file-access`** – HTML이 로컬 CSS나 이미지를 참조할 때 필요합니다.
- **별도 옵션 딕셔너리** – PDF와 PNG 생성에 대해 세밀한 제어를 제공합니다.
- **예외 처리** – 명확한 오류 메시지를 표시하여 CI 파이프라인에서 디버깅에 필수적입니다.

## 4단계: 변환 스크립트 실행

작은 드라이버 스크립트를 만들거나 인터랙티브하게 실행하여 HTML 파일과 원하는 출력 위치를 지정합니다.

```python
if __name__ == "__main__":
    # Adjust these paths to match your project layout
    html_path = "YOUR_DIRECTORY/report.html"
    pdf_path = "YOUR_DIRECTORY/report.pdf"
    png_path = "YOUR_DIRECTORY/report.png"

    # Perform the conversion
    convert_html(html_path, pdf_path, png_path)
```

스크립트를 실행하면:

```bash
python convert_html.py
```

다음과 같은 출력이 나타납니다:

```
✅ PDF saved to YOUR_DIRECTORY/report.pdf
✅ PNG saved to YOUR_DIRECTORY/report.png
```

두 파일 모두 지정된 디렉터리에 생성되어 이메일 첨부, 아카이브 저장, 웹 서빙 등 후속 처리에 바로 사용할 수 있습니다.

## 5단계: 출력 확인 (선택 사항)

몇 가지 Python 검증 코드를 통해 결과를 빠르게 확인할 수 있습니다:

```python
import pathlib

def check_file(path: str) -> None:
    size = pathlib.Path(path).stat().st_size
    print(f"{path} exists, size = {size} bytes")

check_file(pdf_path)
check_file(png_path)
```

크기가 0이 아닌 경우 변환이 성공한 것입니다. PDF는 뷰어에서, PNG는 이미지 편집기에서 열어 레이아웃이 원본 HTML과 일치하는지 확인하세요.

## 엣지 케이스 및 일반적인 함정

| 상황 | 해결책 |
|----------------------------------------|----------------------------------------------------------------------------------------------|
| HTML이 자산에 상대 URL을 사용 | HTML이 있는 디렉터리에서 스크립트를 실행하거나 옵션에 `base_url`을 설정합니다. |
| 큰 페이지가 메모리 급증을 일으킴 | `--javascript-delay` 또는 `--zoom` 옵션을 추가하여 렌더링을 제어합니다. |
| 서버에 폰트가 없음 | 필요한 폰트 패키지를 설치하거나 HTML에 `<link>`를 통해 웹 폰트를 포함합니다. |
| “exit status 1” 오류가 발생 | `enable-local-file-access`가 설정되어 있는지 확인하고, wkhtml 바이너리가 실행 가능하도록 확인합니다. |

## 프로 팁: 배치 변환

수십 개의 파일에 대해 **HTML에서 PDF 생성**이 필요하다면 `convert_html` 호출을 루프에 감싸면 됩니다:

```python
import glob

html_files = glob.glob("reports/*.html")
for html_file in html_files:
    base = pathlib.Path(html_file).stem
    convert_html(html_file, f"pdf/{base}.pdf", f"png/{base}.png")
```

이 패턴은 최소한의 코드 변경으로 수천 개 문서까지 확장할 수 있습니다.

## 결론

이제 Python을 사용해 **HTML을 PDF로 변환**하고 **HTML을 PNG로 저장**하는 신뢰할 수 있는 크로스‑플랫폼 방법을 갖추었습니다. 단일 `convert_html` 함수는 **HTML을 PDF로 저장**과 **HTML을 PNG로 저장**을 모두 보여주며, 주변 설정은 **HTML에서 PDF 생성**과 **HTML에서 이미지 생성**을 명확하고 재현 가능한 방식으로 설명합니다.

여기서부터는 다음과 같은 고급 주제를 탐색할 수 있습니다:

- PDF에 헤더/푸터 추가 (`pdf_options["header-html"]`, `pdf_options["footer-html"]`)
- JavaScript 기반 차트가 포함된 페이지 렌더링 (`pdf_options["javascript-delay"]`)
- `concurrent.futures`를 사용한 배치 작업 병렬 처리

다양한 옵션을 실험하고, 커스텀 CSS를 삽입하거나, HTML 페이로드를 받아들이는 웹 서비스에 스크립트를 통합해 보세요.

## 다음에 배워야 할 내용은?

다음 튜토리얼들은 이 가이드에서 다룬 기술을 기반으로 하며, 단계별 코드 예제와 상세 설명을 제공해 추가 API 기능을 마스터하고 대체 구현 방법을 탐색할 수 있도록 도와줍니다.

- [Python에서 HTML을 PDF로 변환 – 완전 단계별 가이드](/html/english/python/general/convert-html-to-pdf-in-python-complete-step-by-step-guide/)
- [Aspose를 사용하여 Python에서 HTML을 PDF로 저장하는 방법](/html/english/python/general/how-to-save-html-as-pdf-in-python-using-aspose/)
- [Aspose.HTML을 사용하여 Python에서 HTML을 PDF로 변환하는 방법](/html/english/python/general/how-to-convert-html-to-pdf-in-python-using-aspose-html/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}