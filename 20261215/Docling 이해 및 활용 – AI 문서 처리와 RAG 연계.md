# Docling 이해 및 활용 – AI 문서 처리와 RAG 연계

## 1. Docling이란?

**Docling은 PDF, Word, PowerPoint, Excel, 이미지 등 다양한 문서를 분석하여 AI가 이해하고 활용할 수 있는 구조화된 데이터로 변환하는 오픈소스 문서 처리 프레임워크입니다.**

IBM에서 개발한 프로젝트이며, 문서에 포함된 텍스트뿐 아니라 표, 이미지, 제목, 문단, 레이아웃 등의 구조적 정보까지 추출할 수 있습니다.

일반적인 PDF 텍스트 추출 도구가 문서의 글자를 가져오는 데 집중한다면, Docling은 문서의 구조와 의미적 관계를 최대한 유지하면서 데이터를 추출하는 데 초점을 둡니다.

### 1.1 Docling이 필요한 이유

RAG(Retrieval-Augmented Generation) 시스템을 구축할 때 중요한 과정 중 하나가 문서 전처리입니다.

예를 들어 PDF에서 텍스트만 단순 추출하면 다음과 같은 문제가 발생할 수 있습니다.

- 표의 행과 열 관계가 깨질 수 있습니다.
- 제목과 본문 사이의 계층 구조가 사라질 수 있습니다.
- 이미지에 포함된 텍스트를 추출하지 못할 수 있습니다.
- 여러 단으로 구성된 문서의 읽기 순서가 뒤섞일 수 있습니다.
- 문서의 문맥과 구성 요소 간 관계가 손실될 수 있습니다.

Docling은 이러한 문제를 줄이고 원본 문서의 구조적 정보를 유지하여 AI가 활용할 수 있는 형태로 변환합니다.

## 2. Docling의 주요 기능

| 기능 | 설명 |
|---|---|
| PDF Parsing | PDF 문서의 텍스트와 구조 분석 |
| OCR | 스캔 문서 및 이미지의 문자 인식 |
| Layout Analysis | 제목, 본문, 표, 이미지 영역 식별 |
| Table Extraction | 표의 행, 열, 셀 구조 추출 |
| Reading Order | 문서의 읽기 순서 분석 |
| Image Extraction | 문서에 포함된 이미지 추출 |
| Markdown Export | Markdown 형식으로 변환 |
| JSON Export | 구조화된 JSON 형식으로 변환 |
| Chunking | RAG에 활용할 문서 단위 분할 |

## 3. Docling의 전체 처리 구조

Docling은 원본 문서를 입력받아 문서 분석과 구조화 과정을 거쳐 AI 시스템에서 사용할 수 있는 데이터로 변환합니다.

```text
[원본 문서]
     |
     +-- PDF
     +-- DOCX
     +-- PPTX
     +-- XLSX
     +-- 이미지
     |
     v
[Docling 문서 처리]
     |
     +-- Layout Analysis
     +-- OCR
     +-- Table Extraction
     +-- Reading Order
     |
     v
[구조화 데이터 생성]
     |
     +-- 텍스트
     +-- 표
     +-- 이미지
     +-- 문서 계층 구조
     |
     v
[데이터 변환]
     |
     +-- Markdown
     +-- JSON
     +-- HTML
     |
     v
[AI 서비스 연계]
     |
     +-- Chunking
     +-- Embedding
     +-- Vector DB
     +-- RAG
     +-- LLM
```

**핵심:** Docling은 LLM 자체가 아닙니다. LLM이 문서를 더 정확하게 활용할 수 있도록 문서를 분석하고 구조화하는 전처리 기술입니다.

## 4. Docling의 주요 구성 요소

| 구성 요소 | 역할 |
|---|---|
| DocumentConverter | 다양한 문서를 변환하는 핵심 객체 |
| PDF Pipeline | PDF 문서 처리 파이프라인 |
| OCR | 이미지 및 스캔 문서의 문자 인식 |
| Layout Analysis | 문서의 구성 영역 분석 |
| TableFormer | 표의 행과 열 구조 분석 |
| DoclingDocument | 문서 요소와 계층 구조를 표현하는 객체 |
| HybridChunker | 문서 구조와 토큰 크기를 고려한 Chunking |

### 4.1 DocumentConverter

Docling에서 가장 기본이 되는 객체입니다.

PDF, Word, PowerPoint 등의 문서를 입력받아 내부적으로 처리하고 DoclingDocument 형태로 변환합니다.

### 4.2 DoclingDocument

문서를 단순한 문자열이 아닌 구조화된 객체로 표현합니다.

관리하는 주요 정보는 다음과 같습니다.

- 문서 제목과 본문
- 문단과 헤딩의 계층 구조
- 표와 표 내부 셀
- 이미지와 캡션
- 페이지 정보
- 문서 요소의 위치 정보

### 4.3 HybridChunker

RAG 시스템에서 활용할 수 있는 문서 분할 기능입니다.

일반적인 Chunking은 글자 수나 토큰 수를 기준으로 문서를 분할합니다.

반면 HybridChunker는 문서의 구조와 의미 단위를 고려하고 토큰 크기에 맞춰 분할합니다.

예를 들어 다음과 같은 문서가 있다고 가정하겠습니다.

```text
1. 설비 관리
   1.1 설비 점검
       - 모터 온도 확인
       - 진동 수치 확인

   1.2 이상 발생 시 조치
       - 설비 정지
       - 담당자 통보
```

단순히 일정한 글자 수로 자르면 제목과 본문이 분리될 수 있습니다.

문서 구조를 고려한 Chunking을 사용하면 관련된 제목과 내용을 함께 검색할 수 있도록 구성할 수 있습니다.

## 5. Docling 환경 구성

실습 환경은 Windows + Python + VS Code를 기준으로 합니다.

| 항목 | 권장 구성 |
|---|---|
| OS | Windows 10/11 |
| Python | Python 3.11 또는 3.12 |
| IDE | VS Code |
| 가상환경 | venv |
| 주요 패키지 | docling |
| 실행 장치 | CPU 우선 |
| GPU | 선택 사항 |
| 결과 저장 | Markdown, JSON |

### 5.1 프로젝트 디렉터리 생성

```bash
mkdir docling-lab
cd docling-lab
```

### 5.2 가상환경 생성

```bash
python -m venv .venv
```

가상환경 활성화:

```powershell
.venv\Scripts\Activate.ps1
```

### 5.3 Docling 설치

```bash
python -m pip install --upgrade pip

pip install docling
```

설치 확인:

```bash
pip show docling
```

Python에서 모듈 확인:

```python
from docling.document_converter import DocumentConverter

print("Docling 설치 완료")
```

참고로 OCR 엔진을 별도로 사용하려면 해당 엔진의 실행 파일과 언어 데이터 설치가 필요할 수 있습니다.

### 5.4 프로젝트 디렉터리 구성

```text
docling-lab/
│
├── .venv/
│
├── data/
│   ├── input/
│   │   ├── sample.pdf
│   │   ├── sample.docx
│   │   └── sample.xlsx
│   │
│   └── output/
│       ├── result.md
│       └── result.json
│
├── src/
│   └── convert.py
│
├── requirements.txt
└── README.md
```

## 6. Docling 기본 사용법

### 6.1 PDF 문서 변환

`src/convert.py` 파일을 생성합니다.

```python
from docling.document_converter import DocumentConverter

# 1. 변환기 생성
converter = DocumentConverter()

# 2. PDF 파일 경로
source_file = "data/input/sample.pdf"

# 3. 문서 변환
result = converter.convert(source_file)

# 4. Markdown 변환
markdown_text = result.document.export_to_markdown()

# 5. Markdown 저장
with open(
    "data/output/result.md",
    "w",
    encoding="utf-8"
) as f:
    f.write(markdown_text)

# 6. JSON 저장
result.document.save_as_json(
    "data/output/result.json"
)

print("문서 변환 완료")
```

실행:

```bash
python src/convert.py
```

### 6.2 변환 결과

예를 들어 다음과 같은 PDF 문서를 처리했다고 가정하겠습니다.

```text
설비 운영 관리

1. 설비 현황

설비 번호: M-001
설비 유형: 산업용 모터

2. 점검 결과

항목       측정값       기준값
온도        75           80
진동        4.2          5.0
```

Markdown 변환 결과는 다음과 같은 구조로 활용할 수 있습니다.

```markdown
# 설비 운영 관리

## 1. 설비 현황

설비 번호: M-001

설비 유형: 산업용 모터

## 2. 점검 결과

| 항목 | 측정값 | 기준값 |
|---|---:|---:|
| 온도 | 75 | 80 |
| 진동 | 4.2 | 5.0 |
```

이렇게 변환된 데이터는 문서 검색, RAG, AI Agent의 지식 데이터로 활용할 수 있습니다.

### 6.3 다양한 문서 형식 처리

Docling은 여러 문서 형식을 동일한 DocumentConverter 인터페이스로 처리할 수 있습니다.

지원 여부와 처리 방식은 파일 형식 및 버전에 따라 확인해야 합니다.

## 7. OCR과 Docling

OCR(Optical Character Recognition)은 이미지나 스캔된 문서에 포함된 문자를 인식하는 기술입니다.

PDF에는 크게 두 가지 유형이 있습니다.

| 구분 | 일반 PDF | 스캔 PDF |
|---|---|---|
| 데이터 형태 | 텍스트 정보 포함 | 페이지가 이미지 형태 |
| 텍스트 추출 | 직접 추출 가능 | OCR 필요 |
| 처리 방식 | PDF Parsing | OCR + 문서 분석 |

### 7.1 OCR 엔진

| OCR 엔진 | 특징 |
|---|---|
| Tesseract | 오픈소스 OCR 엔진 |
| EasyOCR | 다양한 언어 지원 |
| RapidOCR | ONNX Runtime 기반 활용 |
| OCRMac | macOS 기본 OCR 기술 활용 |

한국어 문서를 처리하려면 OCR 엔진의 한국어 언어 데이터가 준비되어 있어야 합니다.

Docling의 OCR 설정은 설치한 엔진과 버전에 따라 달라질 수 있습니다.

## 8. Docling과 일반 PDF 추출 도구 비교

| 구분 | PyPDF | PyMuPDF | Docling |
|---|---|---|---|
| 텍스트 추출 | 지원 | 지원 | 지원 |
| OCR | 별도 구성 | 별도 구성 | 지원 |
| 레이아웃 분석 | 제한적 | 제한적 | 지원 |
| 표 구조 분석 | 제한적 | 제한적 | 지원 |
| 문서 계층 구조 | 제한적 | 제한적 | 지원 |
| Markdown 변환 | 별도 구현 | 별도 구현 | 지원 |
| RAG 연계 | 가능 | 가능 | 가능 |

### 선택 기준

- 단순한 텍스트 추출: PyMuPDF
- PDF 페이지 및 텍스트 위치 분석: PyMuPDF
- 복잡한 표와 문서 구조 분석: Docling
- RAG용 문서 전처리: Docling

Docling이 모든 문서에서 항상 더 정확하거나 빠른 것은 아닙니다. 실제 적용 전에는 문서 유형별 비교 테스트가 필요합니다.

## 9. Docling과 RAG 연계

Docling의 대표적인 활용 분야 중 하나는 RAG 시스템의 문서 전처리입니다.

### 9.1 RAG 처리 과정

```text
[1. 문서 수집]
 PDF / DOCX / PPTX
       |
       v
[2. 문서 분석]
     Docling
       |
       v
[3. 데이터 변환]
 Markdown / JSON
       |
       v
[4. 문서 분할]
 HybridChunker
       |
       v
[5. 벡터 변환]
   Embedding
       |
       v
[6. 벡터 저장]
 Qdrant / ChromaDB
       |
       v
[7. 관련 문서 검색]
   Retrieval
       |
       v
[8. 답변 생성]
      LLM
```

### 9.2 각 기술의 역할

| 단계 | 기술 | 역할 |
|---|---|---|
| 문서 수집 | PDF, DOCX | 원본 문서 수집 |
| 문서 분석 | Docling | 문서 구조 추출 |
| 데이터 변환 | Markdown, JSON | 구조화 데이터 생성 |
| Chunking | HybridChunker | 문서 분할 |
| Embedding | 임베딩 모델 | 텍스트를 벡터로 변환 |
| Vector DB | Qdrant, ChromaDB | 벡터 저장 |
| Retrieval | 검색 엔진 | 관련 문서 검색 |
| Generation | LLM | 최종 답변 생성 |

## 10. 실제 프로젝트 적용 사례

### 10.1 TMS 문서 기반 AI Agent

TMS 프로젝트에 Docling을 적용한다면 설비 운영 매뉴얼, 환경 관련 기술 문서, 점검 보고서 등을 AI Agent가 검색하고 활용하도록 구성할 수 있습니다.

```text
[문서 데이터 수집]
   |
   +-- 설비 매뉴얼
   +-- TMS 운영 지침
   +-- 점검 보고서
   +-- 기술 문서
   |
   v
[Docling]
   |
   +-- OCR
   +-- Layout Analysis
   +-- Table Extraction
   |
   v
[문서 구조화]
   |
   +-- Markdown
   +-- JSON
   +-- HybridChunker
   |
   v
[Embedding]
   |
   v
[Qdrant]
   |
   v
[LangGraph AI Agent]
   |
   +-- RAG 검색
   +-- LLM 분석
   +-- HITL
   |
   v
[최종 서비스]
   |
   +-- 이상 원인 후보 설명
   +-- 점검 절차 검색
   +-- 조치 방법 안내
```

예를 들어 TMS에서 NOx 이상이 탐지되면 다음과 같은 기능을 구현할 수 있습니다.

1. AI 모델이 NOx 이상 상태를 탐지합니다.
2. AI Agent가 이상 상태와 관련 설비 정보를 확인합니다.
3. Vector DB에서 관련 설비 매뉴얼을 검색합니다.
4. LLM이 이상 원인 후보와 점검 절차를 생성합니다.
5. 담당자가 결과를 검토하고 조치합니다.

**중요:** Docling은 이상 탐지 모델이 아닙니다. 문서 기반 지식 데이터를 구축하고 AI Agent가 활용할 수 있도록 지원하는 기술입니다.

## 11. 학습 및 실습 권장 순서

| 순서 | 학습 주제 | 실습 목표 |
|---|---|---|
| 1 | Docling 이해 및 환경 구성 | 실행 환경 구축 |
| 2 | PDF 및 Office 문서 변환 | Markdown, JSON 생성 |
| 3 | OCR 및 Layout Analysis | 스캔 문서 처리 |
| 4 | Table Extraction | 표 구조 추출 |
| 5 | DoclingDocument 이해 | 문서 구조 분석 |
| 6 | HybridChunker | RAG용 Chunk 생성 |
| 7 | Embedding 및 Qdrant | 벡터 저장 |
| 8 | LangGraph RAG Agent | 문서 검색 AI Agent 구축 |

### 11.1 평가 및 검증 항목

| 평가 항목 | 평가 내용 |
|---|---|
| Text Extraction Accuracy | 원본 대비 텍스트 추출 정확도 |
| OCR Accuracy | 문자 인식 정확도 |
| Table Extraction Accuracy | 표의 행·열 및 셀 복원 정확도 |
| Layout Accuracy | 제목, 본문, 이미지 영역 구분 |
| Processing Time | 문서 처리 시간 |
| Chunk Quality | 의미 단위 분할 품질 |
| Retrieval Quality | 검색 결과의 관련성 |

## 12. 공식 학습 자료

- Docling 공식 문서: https://docling-project.github.io/docling/
- Docling GitHub: https://github.com/docling-project/docling
- 설치 가이드: https://docling-project.github.io/docling/getting_started/installation/
- 공식 예제: https://docling-project.github.io/docling/examples/

## 13. 핵심 정리

Docling을 이해할 때 다음 세 가지를 기억하면 됩니다.

1. **Document Understanding:** 문서의 텍스트뿐 아니라 레이아웃, 표, 이미지 등의 구조를 분석합니다.
2. **Document Structuring:** 분석한 문서를 Markdown, JSON 등 AI가 활용할 수 있는 형태로 변환합니다.
3. **RAG Integration:** 문서 구조를 고려한 Chunking을 통해 Embedding, Vector DB, RAG와 연계합니다.

### 마무리

AI 시스템을 구축할 때 LLM이나 Agent만큼 중요한 것이 데이터 전처리입니다.

특히 기업에서 사용하는 문서는 PDF, Excel, Word, 스캔 이미지 등 다양한 형태로 존재합니다.

이러한 비정형 문서를 AI가 활용할 수 있는 구조화된 데이터로 변환하는 기술이 필요합니다.

Docling은 이러한 문제를 해결하는 데 활용할 수 있는 문서 처리 프레임워크입니다.

**Docling → HybridChunker → Embedding → Qdrant → LangGraph Agent**

이 전체 흐름을 이해하고 직접 실습해 보면 문서 전처리부터 RAG 기반 AI Agent 구축까지 연결되는 기술을 학습할 수 있습니다.
