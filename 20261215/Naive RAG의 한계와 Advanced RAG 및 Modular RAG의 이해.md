# Naive RAG의 한계와 Advanced RAG 및 Modular RAG의 이해

## 1. RAG의 개념과 발전 배경

### 1.1 RAG란?

RAG(Retrieval-Augmented Generation)는 LLM(Large Language Model)이 답변을 생성할 때 외부 데이터나 문서를 검색하여 참고하도록 하는 기술입니다.

일반적인 LLM은 학습 과정에서 습득한 지식을 바탕으로 답변합니다. 하지만 학습 데이터에 없는 최신 정보나 특정 기업의 내부 업무 지식에 대해서는 정확한 답변을 제공하기 어렵습니다.

RAG는 이러한 문제를 해결하기 위해 외부 지식 저장소에서 관련 정보를 검색하고, 검색된 정보를 LLM에 전달하여 답변을 생성합니다.

예를 들어 사용자가 다음과 같이 질문한다고 가정하겠습니다.

> 굴뚝 TMS에서 NOx 농도가 급격하게 상승하는 원인은 무엇인가?

일반적인 LLM은 학습된 일반 지식을 바탕으로 답변합니다.

반면 RAG는 다음과 같은 자료를 먼저 검색합니다.

- TMS 운영 매뉴얼
- NOx 센서 관련 기술 문서
- 과거 이상 발생 사례
- 설비 운전 이력
- 관련 기술 보고서

검색된 정보를 근거로 답변을 생성하므로 특정 업무 영역에 특화된 정보를 제공할 수 있습니다.

### 1.2 RAG의 기본 동작 원리

RAG는 크게 문서 수집 및 색인 과정과 질문에 대한 검색 및 답변 생성 과정으로 구분합니다.

#### ① 문서 수집 및 색인(Indexing)

| 단계 | 설명 |
|---|---|
| Document Loading | PDF, Word, TXT 등 문서 수집 |
| Document Parsing | 문서의 텍스트, 표, 구조 추출 |
| Chunking | 문서를 검색하기 적절한 크기로 분할 |
| Embedding | 문서를 벡터 형태로 변환 |
| Indexing | 벡터 데이터베이스에 저장 |

#### ② 검색 및 답변 생성(Retrieval & Generation)

| 단계 | 설명 |
|---|---|
| User Query | 사용자가 질문 입력 |
| Query Embedding | 질문을 벡터로 변환 |
| Retrieval | 질문과 관련된 문서 검색 |
| Context Construction | 검색 결과를 LLM 입력 문맥으로 구성 |
| Generation | 검색된 정보를 바탕으로 답변 생성 |

### 1.3 RAG의 전체 구조

```text
              [문서 수집 및 색인]

       PDF / Word / TXT / Database
                    |
                    v
             Document Parsing
                    |
                    v
                Chunking
                    |
                    v
                Embedding
                    |
                    v
              Vector Database
                    |
                    |
                    v
              [검색 및 생성]

                User Query
                    |
                    v
             Query Embedding
                    |
                    v
                Retrieval
                    |
                    v
             Retrieved Context
                    |
                    v
                   LLM
                    |
                    v
               Final Answer
```

RAG의 핵심은 LLM이 모든 정보를 기억하도록 만드는 것이 아니라, 필요한 정보를 외부에서 검색하여 활용하도록 하는 것입니다.

---

## 2. Naive RAG (기본 RAG)

### 2.1 개념

Naive RAG는 문서를 일정한 크기로 분할하고 임베딩한 다음, 벡터 데이터베이스에 저장하여 사용자 질문과 유사한 문서를 검색하는 가장 기본적인 RAG 구조입니다.

별도의 복잡한 질문 분석이나 검색 결과 검증 없이 벡터 유사도 검색 결과를 LLM에 전달하는 방식입니다.

### 2.2 Naive RAG 처리 과정

```text
          [문서 수집]
               |
               v
          [문서 분할]
           Chunking
               |
               v
           [임베딩]
          Embedding
               |
               v
         [Vector DB]
               |
               |
               v
          [사용자 질문]
               |
               v
          Query Embedding
               |
               v
           [유사도 검색]
            Retrieval
               |
               v
          [검색 결과 전달]
               |
               v
              [LLM]
               |
               v
           [답변 생성]
```

### 2.3 주요 구성 기술

| 구성 요소 | 설명 | 대표 기술 |
|---|---|---|
| Document Loader | 문서 수집 | LangChain Loader |
| Document Parser | 문서 내용 추출 | Docling, PyMuPDF |
| Chunking | 문서 분할 | RecursiveCharacterTextSplitter |
| Embedding | 텍스트 벡터화 | BGE, E5, OpenAI Embedding |
| Vector DB | 벡터 저장 및 검색 | ChromaDB, Qdrant |
| Retriever | 유사 문서 검색 | Vector Similarity Search |
| LLM | 답변 생성 | GPT, Claude, Llama |

### 2.4 Chunking이란?

Chunking은 긴 문서를 검색하기 적절한 작은 단위로 나누는 작업입니다.

예를 들어 10,000자 분량의 TMS 운영 매뉴얼이 있다고 가정하겠습니다.

전체 문서를 하나의 벡터로 변환하면 특정 질문과 관련된 내용을 정확하게 찾기 어려울 수 있습니다.

따라서 다음과 같이 분할합니다.

```text
TMS 운영 매뉴얼
       |
       +-- Chunk 1 : TMS 시스템 개요
       |
       +-- Chunk 2 : NOx 측정 원리
       |
       +-- Chunk 3 : SO2 측정 원리
       |
       +-- Chunk 4 : 센서 이상 발생 시 조치 방법
       |
       +-- Chunk 5 : 데이터 수집 및 관리 방법
```

각 Chunk를 개별적으로 임베딩하여 벡터 DB에 저장하면 질문과 관련된 문서 조각을 검색할 수 있습니다.

**주의할 점**

Chunk를 너무 크게 설정하면 불필요한 정보까지 함께 검색될 수 있습니다.

반대로 너무 작게 설정하면 문맥이 분리되어 원래 문서의 의미가 손실될 수 있습니다.

따라서 문서의 종류와 내용에 따라 적절한 Chunk 크기와 Overlap을 설정해야 합니다.

### 2.5 Naive RAG의 한계

Naive RAG는 구조가 단순하고 구현하기 쉽지만 실제 업무 시스템에 적용하면 여러 문제가 발생할 수 있습니다.

| 한계 | 설명 | 발생 가능한 문제 |
|---|---|---|
| 검색 정확도 | 단순 벡터 유사도에 의존 | 질문과 정확하게 일치하지 않는 문서 검색 |
| Chunking 문제 | 고정 크기로 문서 분할 | 문맥이나 표의 의미가 잘림 |
| 검색 문맥 부족 | 검색된 문서의 전후 관계 부족 | 답변에 필요한 정보 누락 |
| 검색 노이즈 | 관련성이 낮은 문서도 검색 | 잘못된 근거로 답변 생성 |
| 질문 이해 부족 | 원본 질문을 그대로 검색 | 복잡하거나 모호한 질문에 취약 |
| Hallucination | 검색 결과가 부족해도 답변 생성 가능 | 사실과 다른 답변 발생 |
| 검색 전략 제한 | 단일 검색 방식에 의존 | 키워드 및 구조화 데이터 검색 활용 부족 |

#### 문제 1. 질문의 의미를 충분히 이해하지 못함

다음 두 질문을 비교해 보겠습니다.

- NOx 농도가 상승한 원인은?
- NOx 농도가 지난주 같은 시간대보다 상승한 원인은?

두 질문은 유사해 보이지만 두 번째 질문에는 시간적 비교 조건이 포함되어 있습니다.

Naive RAG는 이러한 조건을 별도로 분석하지 않고 질문 전체를 임베딩하여 검색하므로 원하는 정보를 정확하게 찾지 못할 수 있습니다.

#### 문제 2. 관련성이 낮은 문서가 검색됨

질문과 단어 또는 의미가 유사하다는 이유만으로 실제 답변에 필요한 문서가 아닌 자료가 검색될 수 있습니다.

이러한 문서가 LLM에 전달되면 답변의 정확도가 떨어질 수 있습니다.

#### 문제 3. 검색 결과를 검증하지 않음

Naive RAG는 일반적으로 검색된 문서를 그대로 LLM에 전달합니다.

검색 결과가 질문과 얼마나 관련성이 높은지, 중복된 내용은 없는지, 불필요한 정보가 포함되어 있는지를 별도로 검증하지 않습니다.

### 2.6 Naive RAG의 핵심 정리

Naive RAG의 가장 큰 특징은 구현이 간단하다는 것입니다.

하지만 실제 업무 시스템에서는 검색 정확도, 문맥 보존, 데이터의 다양성, 답변 신뢰성 측면에서 한계가 발생할 수 있습니다.

이러한 문제를 해결하기 위해 등장한 접근 방식이 Advanced RAG입니다.

---

## 3. Advanced RAG (고급 RAG)

### 3.1 개념

Advanced RAG는 Naive RAG의 검색 정확도와 답변 품질을 개선하기 위해 검색 이전, 검색 과정, 검색 이후에 다양한 처리 기술을 추가한 구조입니다.

단순히 질문을 벡터 DB에 전달하는 것이 아니라 질문을 분석하고, 검색 방법을 개선하고, 검색 결과를 검증하거나 재정렬합니다.

Advanced RAG는 일반적으로 다음 세 단계로 구분하여 이해할 수 있습니다.

1. Pre-Retrieval : 검색 전 처리
2. Retrieval : 검색 단계
3. Post-Retrieval : 검색 후 처리

### 3.2 Advanced RAG 전체 구조

```text
                [사용자 질문]
                      |
                      v
             [Pre-Retrieval]
                검색 전 처리
                      |
              +-------+-------+
              |               |
              v               v
         Query Rewrite   Query Expansion
              |               |
              +-------+-------+
                      |
                      v
                [Retrieval]
                  검색 단계
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Dense       Sparse      Metadata
      Retrieval   Retrieval     Filter
          |           |           |
          +-----------+-----------+
                      |
                      v
                 Hybrid Search
                      |
                      v
              [Post-Retrieval]
                  검색 후 처리
                      |
              +-------+-------+
              |               |
              v               v
           Reranking      Context
                         Compression
              |               |
              +-------+-------+
                      |
                      v
                     LLM
                      |
                      v
                 Final Answer
```

### 3.3 Pre-Retrieval (검색 전 처리)

검색을 실행하기 전에 사용자 질문과 문서의 품질을 개선하는 단계입니다.

| 기술 | 설명 | 목적 |
|---|---|---|
| Query Rewriting | 질문을 검색에 적합한 문장으로 재작성 | 검색 정확도 향상 |
| Query Expansion | 관련 키워드 및 유사 질문 추가 | 검색 범위 확대 |
| Query Decomposition | 복잡한 질문을 여러 개의 질문으로 분리 | 복합 질문 처리 |
| Metadata Filtering | 날짜, 설비, 지역 등의 조건 적용 | 검색 대상 제한 |
| Advanced Chunking | 문맥과 문서 구조를 고려한 분할 | 문서 의미 보존 |

#### ① Query Rewriting (질문 재작성)

사용자가 입력한 질문을 검색하기 적합한 형태로 변환하는 기술입니다.

예시:

```text
[사용자 질문]

지난주보다 NOx가 많이 증가한 이유는?

              |
              v

[Query Rewriting]

1. NOx 농도의 주간 동시간대 변화
2. NOx 농도 상승 관련 운전 조건
3. NOx 농도 상승 관련 설비 이상 이력
```

질문의 의도를 분석하여 검색에 적합한 형태로 변경하면 검색 정확도를 높일 수 있습니다.

#### ② Query Expansion (질문 확장)

사용자의 질문에 관련 키워드나 동의어 등을 추가하여 검색 범위를 확대하는 기술입니다.

예시:

```text
원본 질문:
NOx 센서 이상 원인은?

확장된 검색어:
- NOx 센서 이상
- 질소산화물 측정 오류
- NOx 계측기 오작동
- 센서 교정 및 보정
- 측정값 급변 현상
```

원본 질문에 포함되지 않은 관련 표현까지 검색할 수 있습니다.

#### ③ Query Decomposition (질문 분해)

복잡한 질문을 여러 개의 작은 질문으로 나누어 검색하는 기술입니다.

예시:

```text
원본 질문:

최근 NOx 농도가 상승한 원인과
과거 유사 사례 및 조치 방법을 분석해 줘.

              |
              v

질문 분해:

Q1. 최근 NOx 농도 변화는?
Q2. NOx 농도 상승 시점의 운전 조건은?
Q3. 과거 유사한 이상 사례가 있었는가?
Q4. 과거 사례에서는 어떤 조치를 수행했는가?
```

각 질문을 개별적으로 검색한 후 결과를 통합하여 답변을 생성합니다.

### 3.4 Retrieval (검색 단계)

검색 단계에서는 다양한 검색 방법을 활용하여 질문과 관련된 정보를 확보합니다.

| 검색 방식 | 설명 | 특징 |
|---|---|---|
| Dense Retrieval | 임베딩 벡터 기반 검색 | 의미적 유사성 검색 |
| Sparse Retrieval | BM25 등 키워드 기반 검색 | 정확한 단어 검색 |
| Hybrid Search | Dense와 Sparse 검색 결합 | 의미와 키워드 동시 활용 |
| Multi-Query Retrieval | 여러 형태의 질문으로 검색 | 검색 범위 확대 |
| Knowledge Graph Retrieval | 개체와 관계 기반 검색 | 관계 중심 정보 검색 |

#### ① Dense Retrieval (밀집 검색)

문서와 질문을 임베딩 모델을 이용하여 벡터로 변환하고 벡터 간 유사도를 계산하는 방식입니다.

예를 들어 다음 두 문장은 단어가 다르지만 의미가 유사합니다.

- 굴뚝에서 배출되는 질소산화물 농도
- NOx 배출 측정값

Dense Retrieval은 이러한 의미적 유사성을 활용하여 문서를 검색합니다.

#### ② Sparse Retrieval (희소 검색)

문서에 포함된 키워드의 중요도와 출현 빈도 등을 활용하여 검색하는 방식입니다.

대표적인 알고리즘은 BM25입니다.

예를 들어 다음 질문에서 특정 키워드를 정확하게 검색할 수 있습니다.

```text
설비 ID : A-101
측정 항목 : NOx
이상 코드 : E-102
```

설비 ID나 이상 코드처럼 정확한 문자열이 중요한 경우 Sparse Retrieval이 유용합니다.

#### ③ Hybrid Search (하이브리드 검색)

Dense Retrieval과 Sparse Retrieval을 결합하는 검색 방식입니다.

| 구분 | Dense Search | Sparse Search |
|---|---|---|
| 검색 기준 | 의미적 유사성 | 키워드 일치 |
| 장점 | 문맥과 의미 파악 | 정확한 단어 검색 |
| 단점 | 고유 코드나 특정 용어 검색에 취약할 수 있음 | 의미가 유사한 다른 표현 검색에 한계 |
| 적합한 데이터 | 설명 문서, 자연어 문장 | 설비 ID, 코드, 제품명 |

Hybrid Search는 두 방식의 장점을 함께 활용할 수 있습니다.

일반적으로 각각의 검색 결과를 RRF(Reciprocal Rank Fusion) 등의 방법으로 결합할 수 있습니다.

```text
               사용자 질문
                    |
          +---------+---------+
          |                   |
          v                   v
      Dense Search        Sparse Search
      Vector Search       BM25 Search
          |                   |
          v                   v
       결과 A                결과 B
          |                   |
          +---------+---------+
                    |
                    v
              Result Fusion
                 (RRF)
                    |
                    v
               통합 검색 결과
```

### 3.5 Post-Retrieval (검색 후 처리)

검색된 결과를 LLM에 전달하기 전에 관련성과 품질을 개선하는 단계입니다.

| 기술 | 설명 | 목적 |
|---|---|---|
| Reranking | 검색 결과를 관련성에 따라 재정렬 | 검색 정확도 향상 |
| Context Compression | 불필요한 문장과 정보를 제거 | 토큰 사용량 절감 |
| Deduplication | 중복 문서 제거 | 중복 정보 방지 |
| Context Filtering | 관련성이 낮은 문서 제거 | 검색 노이즈 감소 |

#### ① Reranking (재정렬)

1차 검색 결과를 질문과 문서의 실제 관련성을 기준으로 다시 평가하고 순서를 변경하는 기술입니다.

예를 들어 Vector Search로 10개 문서를 검색했다고 가정하겠습니다.

```text
[1차 검색 결과]

문서 A : 유사도 0.91
문서 B : 유사도 0.88
문서 C : 유사도 0.85
문서 D : 유사도 0.82
...
문서 J : 유사도 0.61

              |
              v

[Reranker 적용]

질문과 각 문서의 관련성을 정밀하게 평가

              |
              v

[최종 결과]

문서 D
문서 A
문서 F
```

1차 검색의 유사도 순위와 Reranker의 관련성 평가 순위는 다를 수 있습니다.

Reranker는 질문과 문서를 함께 입력받아 두 내용의 관련성을 평가하는 Cross-Encoder 방식 등을 활용할 수 있습니다.

대표 기술:

- BGE Reranker
- Cohere Rerank
- Cross-Encoder 기반 모델

#### ② Context Compression (문맥 압축)

검색된 문서에서 질문과 직접 관련된 정보만 추출하여 LLM에 전달하는 기술입니다.

예를 들어 5,000자 분량의 문서가 검색되었더라도 실제 질문에 필요한 내용이 500자라면 관련 내용을 중심으로 압축할 수 있습니다.

이를 통해 불필요한 정보 전달을 줄이고 LLM의 입력 토큰을 절약할 수 있습니다.

### 3.6 Advanced RAG의 특징

| 비교 항목 | Naive RAG | Advanced RAG |
|---|---|---|
| 질문 처리 | 원본 질문 사용 | 질문 재작성 및 분해 |
| 문서 분할 | 고정 크기 중심 | 문맥 기반 Chunking |
| 검색 방식 | Dense Retrieval 중심 | Hybrid Search 등 |
| 검색 결과 | 유사도 순위 | Reranking 적용 |
| 문맥 처리 | 검색 결과 그대로 사용 | 압축 및 필터링 |
| 검색 품질 | 상대적으로 제한적 | 검색 품질 개선 |
| 구현 복잡도 | 낮음 | 중간~높음 |

**핵심은 검색 전처리, 다양한 검색 방식, 검색 후처리를 통해 RAG의 품질을 개선하는 것입니다.**

---

## 4. Modular RAG (모듈형 RAG)

### 4.1 개념

Modular RAG는 RAG의 각 기능을 독립적인 모듈로 분리하고, 질문이나 업무의 특성에 따라 필요한 모듈을 선택하거나 조합하는 아키텍처입니다.

Advanced RAG가 검색 전·중·후 처리의 품질 개선에 중점을 둔다면, Modular RAG는 RAG 전체의 실행 구조와 확장성을 높이는 데 중점을 둡니다.

즉, 모든 질문에 동일한 검색 과정을 적용하는 것이 아니라 질문의 유형에 따라 적절한 검색 및 처리 모듈을 선택할 수 있습니다.

### 4.2 Modular RAG의 기본 구조

```text
                  [사용자 질문]
                        |
                        v
                 Query Analysis
                        |
                        v
                   Query Router
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
      Vector DB       SQL DB      Knowledge Graph
       Search         Search          Search
          |             |             |
          +-------------+-------------+
                        |
                        v
                    Reranking
                        |
                        v
                  Context Fusion
                        |
                        v
                    LLM Engine
                        |
                        v
                   Evaluation
                        |
                        v
                   Final Answer
```

각 기능은 독립적으로 설계할 수 있으며 필요에 따라 추가하거나 교체할 수 있습니다.

### 4.3 주요 구성 모듈

| 모듈 | 주요 역할 | 적용 기술 |
|---|---|---|
| Query Module | 질문 분석 및 변환 | Query Rewriting, Decomposition |
| Routing Module | 적합한 검색 경로 결정 | Semantic Router, LLM Router |
| Retrieval Module | 외부 데이터 검색 | Vector DB, BM25, SQL |
| Ranking Module | 검색 결과 평가 및 재정렬 | Cross-Encoder, Reranker |
| Generation Module | 최종 답변 생성 | GPT, Claude, Llama |
| Memory Module | 대화 이력과 맥락 관리 | Conversation Memory |
| Knowledge Module | 지식 및 관계 정보 관리 | Knowledge Graph |
| Evaluation Module | 검색 및 답변 품질 평가 | RAGAS, 자체 평가 로직 |

### 4.4 Modular RAG의 주요 실행 패턴

Modular RAG는 업무 특성에 따라 다양한 실행 패턴을 조합할 수 있습니다.

#### ① Sequential (순차 실행)

각 모듈을 정해진 순서대로 실행하는 방식입니다.

```text
질문
 |
 v
검색
 |
 v
Reranking
 |
 v
Context 구성
 |
 v
LLM 답변 생성
```

검색 결과의 재정렬과 답변 생성처럼 순서가 중요한 작업에 적합합니다.

#### ② Branching (분기 실행)

질문 유형에 따라 서로 다른 실행 경로를 선택하는 방식입니다.

```text
           사용자 질문
                |
                v
           질문 유형 분석
                |
        +-------+-------+
        |               |
        v               v
     수치 조회         문서 검색
        |               |
        v               v
      SQL             Vector DB
        |               |
        +-------+-------+
                |
                v
             최종 답변
```

단순 수치 조회와 문서 기반 질의응답을 구분하여 처리할 수 있습니다.

#### ③ Parallel (병렬 실행)

여러 검색 모듈을 동시에 실행하는 방식입니다.

```text
             사용자 질문
                  |
          +-------+-------+
          |       |       |
          v       v       v
         SQL    Vector   Graph
         DB       DB     DB
          |       |       |
          +-------+-------+
                  |
                  v
              결과 통합
                  |
                  v
                  LLM
```

여러 데이터 소스를 동시에 검색하여 응답 시간을 줄이고 다양한 정보를 확보할 수 있습니다.

단, 병렬 실행이 항상 더 빠른 것은 아니며 각 검색 시스템의 응답 시간과 결과 통합 비용을 고려해야 합니다.

#### ④ Looping (반복 실행)

검색 결과가 충분하지 않을 경우 검색을 반복하거나 질문을 수정하는 방식입니다.

```text
       사용자 질문
            |
            v
          검색
            |
            v
       결과 품질 평가
            |
       +----+----+
       |         |
       v         v
    충분함     부족함
       |         |
       v         v
     답변 생성  질문 수정
                 |
                 v
               재검색
```

검색 결과의 관련성이 낮거나 근거가 부족한 경우 추가 검색을 수행할 수 있습니다.

#### ⑤ Adaptive (적응형 실행)

질문의 복잡도나 데이터 유형에 따라 검색 전략을 동적으로 선택하는 방식입니다.

예를 들어 다음과 같이 처리할 수 있습니다.

| 질문 | 선택하는 실행 방식 |
|---|---|
| 현재 NOx 농도는? | SQL 조회 |
| NOx 측정 원리는? | Vector DB 검색 |
| 과거 유사 이상 사례는? | Vector DB + Reranking |
| NOx 상승 원인과 과거 사례를 비교해 줘 | SQL + Vector DB 병렬 검색 |

### 4.5 Modular RAG의 특징

| 구분 | 설명 |
|---|---|
| 독립성 | 각 기능을 별도 모듈로 구성 |
| 유연성 | 질문에 따라 실행 모듈 변경 |
| 확장성 | 새로운 데이터 소스와 기능 추가 |
| 재사용성 | 기존 검색 및 분석 모듈 재활용 |
| 유지보수성 | 특정 모듈만 독립적으로 수정 가능 |
| 복잡성 | 모듈 간 연결 및 실행 흐름 관리 필요 |

**핵심은 RAG를 하나의 고정된 검색 파이프라인이 아닌 여러 기능을 조합하는 시스템으로 설계하는 것입니다.**

---

## 5. Naive RAG, Advanced RAG, Modular RAG 비교

세 가지 RAG의 가장 큰 차이는 시스템을 설계하고 실행하는 방식에 있습니다.

| 비교 항목 | Naive RAG | Advanced RAG | Modular RAG |
|---|---|---|---|
| 핵심 목적 | 기본 검색 및 답변 | 검색 품질 개선 | 유연한 시스템 구성 |
| 질문 분석 | 제한적 | 적극적 | 독립 모듈화 |
| 검색 방식 | Dense 중심 | Dense, Sparse, Hybrid | 다양한 검색 모듈 조합 |
| 검색 전 처리 | 거의 없음 | Query 개선 | 필요한 모듈 선택 |
| 검색 후 처리 | 제한적 | Reranking, Compression | 필요한 모듈 조합 |
| 데이터 소스 | 주로 Vector DB | 다양한 검색 방식 | SQL, API, Graph 등 |
| 실행 구조 | 고정 파이프라인 | 개선된 파이프라인 | 동적 실행 흐름 |
| 확장성 | 상대적으로 낮음 | 중간~높음 | 높음 |
| 구현 난이도 | 낮음 | 중간~높음 | 높음 |

### 5.1 한눈에 이해하기

- **Naive RAG:** 질문과 유사한 문서를 찾아 LLM에 전달한다.
- **Advanced RAG:** 질문을 개선하고 검색 방법과 검색 결과의 품질을 높인다.
- **Modular RAG:** 필요한 검색 및 처리 기능을 모듈로 구성하고 상황에 맞게 조합한다.

### 5.2 세 가지 구조의 관계

세 가지 RAG는 서로 완전히 분리된 기술이 아닙니다.

Advanced RAG에서 사용하는 Query Rewriting, Hybrid Search, Reranking 등의 기술을 Modular RAG의 개별 모듈로 구성할 수 있습니다.

예를 들어 Modular RAG 시스템 내부에 Advanced RAG의 검색 파이프라인을 하나의 모듈로 배치할 수 있습니다.

따라서 세 가지를 반드시 순서대로 교체해야 하는 기술 버전으로 이해하기보다는 RAG의 검색 고도화와 아키텍처 설계 관점에서 이해하는 것이 좋습니다.

---

## 6. RAG 구현에 활용되는 주요 기술

RAG를 구현할 때 사용하는 대표적인 기술을 기능별로 정리했습니다.

| 구분 | 기술 | 주요 역할 |
|---|---|---|
| Document Parsing | Docling | PDF, 표, 문서 구조 추출 |
| Chunking | Recursive Character Splitter | 문서 분할 |
| Embedding | BGE, E5 | 문서 및 질문 벡터화 |
| Vector DB | Qdrant, ChromaDB | 벡터 저장 및 검색 |
| Keyword Search | Elasticsearch, BM25 | 키워드 기반 검색 |
| Hybrid Search | Qdrant Hybrid Search | 벡터 및 키워드 검색 결합 |
| Reranking | BGE Reranker, Cohere Rerank | 검색 결과 재정렬 |
| Knowledge Graph | Neo4j | 개체와 관계 검색 |
| Orchestration | LangChain, LangGraph | RAG 실행 흐름 관리 |
| Evaluation | RAGAS | 검색 및 답변 품질 평가 |

### 6.1 LangChain과 LangGraph의 활용

**LangChain**

RAG에 필요한 문서 수집, 분할, 임베딩, 검색, LLM 연결 등의 기능을 구성하는 데 활용할 수 있는 프레임워크입니다.

**LangGraph**

각 처리 단계를 Node로 정의하고 Edge로 연결하여 복잡한 실행 흐름을 구성하는 프레임워크입니다.

조건 분기, 병렬 실행, 반복 실행, 상태 관리, Human-in-the-Loop 등의 기능을 활용할 수 있습니다.

두 기술은 상호 배타적인 관계가 아니며 함께 사용할 수도 있습니다.

---

## 7. RAG 성능 평가

RAG 시스템은 단순히 답변이 자연스러운지만 평가해서는 안 됩니다.

검색이 정확했는지, 검색된 정보가 답변에 적절하게 활용되었는지, 실제 답변이 질문에 부합하는지를 함께 평가해야 합니다.

### 7.1 주요 평가 지표

| 평가 영역 | 평가 지표 | 설명 |
|---|---|---|
| Retrieval | Context Precision | 검색된 문서 중 관련 문서의 비율과 순위 품질 |
| Retrieval | Context Recall | 필요한 근거 문서를 얼마나 검색했는지 |
| Generation | Faithfulness | 답변이 검색된 근거에 충실한 정도 |
| Generation | Answer Relevancy | 답변이 질문과 관련된 정도 |
| Overall | Answer Correctness | 정답 또는 기준 답변과의 일치 정도 |

### 7.2 평가 도구

대표적으로 RAGAS를 활용할 수 있습니다.

RAGAS는 RAG 시스템의 검색 품질과 답변 생성 품질을 평가하는 프레임워크입니다.

평가할 때는 다음 사항을 구분해야 합니다.

- 검색 결과가 정확한가?
- 필요한 정보가 충분히 검색되었는가?
- 답변이 검색된 근거를 벗어나지 않았는가?
- 답변이 사용자의 질문에 적절한가?

RAGAS 외에도 검색 결과의 정답률, 응답 시간, 토큰 사용량, 사용자 평가 등을 함께 활용할 수 있습니다.

---

## 8. 학습 및 실습 권장 순서

RAG를 처음 학습하는 경우 복잡한 아키텍처부터 구현하기보다는 단계적으로 확장하는 것이 좋습니다.

| 단계 | 학습 주제 | 실습 내용 |
|---|---|---|
| 1단계 | RAG 기본 개념 | RAG 동작 원리 이해 |
| 2단계 | Naive RAG | 문서 수집, Chunking, Embedding, Vector Search |
| 3단계 | Advanced RAG | Query Rewriting, Hybrid Search |
| 4단계 | 검색 고도화 | Reranking, Context Compression |
| 5단계 | Modular RAG | Router, SQL, Vector DB 모듈 구성 |
| 6단계 | Workflow | LangGraph 기반 조건 분기 및 병렬 실행 |
| 7단계 | Evaluation | RAGAS 기반 성능 평가 |

### 8.1 단계별 학습 목표

**Naive RAG**

- 문서를 임베딩하는 이유를 이해한다.
- Chunking의 필요성과 적절한 크기를 이해한다.
- Vector DB의 검색 원리를 이해한다.
- 검색 결과가 LLM의 답변에 미치는 영향을 확인한다.

**Advanced RAG**

- Query Rewriting과 Query Decomposition의 차이를 이해한다.
- Dense Search와 Sparse Search의 차이를 이해한다.
- Hybrid Search가 필요한 이유를 이해한다.
- Reranking을 통해 검색 품질이 어떻게 개선되는지 확인한다.

**Modular RAG**

- RAG 기능을 독립적인 모듈로 분리한다.
- 질문에 따라 검색 경로를 다르게 구성한다.
- SQL과 Vector DB 등 여러 데이터 소스를 통합한다.
- LangGraph를 활용하여 조건 분기와 병렬 실행을 구현한다.

---

## 9. 최종 정리

RAG는 LLM이 외부 지식을 검색하여 활용하도록 하는 기술이며, 검색 품질과 시스템 구조를 개선하는 방향으로 발전하고 있습니다.

| 구분 | 핵심 키워드 | 기억해야 할 내용 |
|---|---|---|
| Naive RAG | Basic Retrieval | 검색해서 LLM에 전달 |
| Advanced RAG | Retrieval Optimization | 검색 전·중·후 품질 개선 |
| Modular RAG | Modular Architecture | 독립적인 모듈을 조합하여 실행 |

### 반드시 기억해야 할 핵심 내용

1. Naive RAG는 기본적인 검색 및 답변 생성 구조입니다.
2. Advanced RAG는 검색 정확도와 답변 품질을 개선하기 위한 다양한 기술을 적용합니다.
3. Modular RAG는 검색, 분석, 생성 등의 기능을 독립적인 모듈로 구성하여 유연하게 실행합니다.
4. Hybrid Search는 의미 기반 검색과 키워드 기반 검색을 결합합니다.
5. Reranking은 1차 검색 결과를 질문과 문서의 관련성에 따라 재정렬합니다.
6. LangGraph는 Modular RAG의 복잡한 실행 흐름을 구성하는 데 활용할 수 있습니다.
7. RAG의 성능은 검색 정확도뿐 아니라 근거의 충분성, 답변의 신뢰성까지 함께 평가해야 합니다.

> **최종적으로 RAG의 핵심은 단순히 문서를 검색하는 것이 아니라, 질문에 적합한 데이터를 찾아 정확한 근거를 확보하고 이를 바탕으로 신뢰할 수 있는 답변을 생성하는 것입니다.**
