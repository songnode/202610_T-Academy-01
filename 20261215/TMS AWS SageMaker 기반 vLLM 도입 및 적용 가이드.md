# TMS AWS SageMaker 기반 vLLM 도입 및 적용 가이드

## 1. 문서 개요

### 1.1 작성 목적

본 문서는 TMS(Telemetry Monitoring System) 프로젝트의 AI 서비스 운영 환경에 vLLM을 도입하는 방안을 설명합니다.

TMS는 시계열 데이터 기반 이상 탐지 및 예측, 굴뚝 영상 분석, AI Agent를 활용한 분석 결과 설명 등의 기능을 제공합니다.

이러한 서비스에서 LLM을 활용하는 경우 여러 사용자의 요청이 동시에 발생할 수 있으며, LLM 모델의 GPU 메모리 사용량과 추론 처리량이 서비스 성능에 영향을 미칩니다.

vLLM은 이러한 문제를 개선하기 위한 LLM 추론 및 서빙 엔진입니다.

본 문서에서는 다음 세 가지 핵심 기술을 중심으로 설명합니다.

1. **PagedAttention**: GPU 메모리와 KV Cache 관리 효율화
2. **Continuous Batching**: 동시 요청을 동적으로 배치하여 처리량 개선
3. **Tensor Parallel**: 하나의 LLM 모델을 여러 GPU에 분산하여 실행

또한 TMS가 AWS SageMaker 환경에서 운영되고 있다는 점을 고려하여 실제 도입 구조, 설정, 비용 및 성능 검증 방법을 설명합니다.

### 1.2 TMS 현재 운영 환경

현재 확인된 환경은 다음과 같습니다.

| 항목 | 확인 상태 |
|---|---|
| 클라우드 | AWS |
| 모델 서빙 플랫폼 | Amazon SageMaker |
| GPU 인스턴스 유형 | 미확인 |
| GPU 모델 및 개수 | 미확인 |
| GPU VRAM | 미확인 |
| 현재 LLM 모델 | 미확인 |
| 모델 배포 방식 | SageMaker |

현재 GPU 사양과 LLM 모델이 확인되지 않았으므로 특정 인스턴스나 모델을 전제로 최종 설정을 확정하지 않습니다.

먼저 SageMaker 환경을 확인하고, 기존 운영 환경을 최대한 유지하면서 vLLM을 추가하는 방향으로 설계합니다.

---

## 2. vLLM의 이해

### 2.1 vLLM이란?

vLLM은 대규모 언어 모델(LLM)을 빠르고 효율적으로 실행하기 위한 오픈소스 추론 및 서빙 엔진입니다.

LLM을 학습시키는 도구라기보다는 이미 학습된 모델을 실제 서비스에서 효율적으로 실행하는 데 목적이 있습니다.

예를 들어 다음과 같은 모델을 서비스할 수 있습니다.

- Qwen
- Llama
- Mistral
- Gemma 등

vLLM의 주요 특징은 다음과 같습니다.

| 특징 | 설명 |
|---|---|
| PagedAttention | KV Cache를 블록 단위로 관리 |
| Continuous Batching | 요청을 동적으로 배치 |
| Tensor Parallel | 여러 GPU에 모델 연산 분산 |
| Automatic Prefix Caching | 반복되는 프롬프트의 KV Cache 재사용 |
| OpenAI Compatible API | OpenAI 호환 API 제공 |
| Quantization | 지원 모델에 대해 양자화 추론 지원 |

### 2.2 TMS에서 vLLM이 필요한 이유

TMS에는 서로 다른 역할을 담당하는 AI 모델이 존재합니다.

| 구분 | 기술 | 역할 |
|---|---|---|
| 시계열 AI | CatBoost, LightGBM, XGBoost | NOx·SO2 예측 및 이상 탐지 |
| 영상 AI | Detection, Segmentation | 굴뚝 연기 탐지 및 영역 분할 |
| LLM | Qwen, Llama 등 | 분석 결과 설명 및 요약 |
| AI Agent | LangGraph | 분석 도구 실행 및 결과 통합 |
| LLM Serving | vLLM | LLM 추론 및 GPU 자원 관리 |

여기서 중요한 점은 vLLM이 CatBoost, LightGBM, YOLO 등의 모델을 직접 실행하기 위한 도구는 아니라는 것입니다.

vLLM은 LLM 전용 서빙 엔진으로 사용합니다.

TMS에서 vLLM을 적용하면 다음과 같은 기능을 효율적으로 제공할 수 있습니다.

- 사업장별 이상 탐지 결과 설명
- NOx·SO2 예측 결과 자연어 요약
- 시간대별 이상 발생 현황 분석
- 굴뚝 영상 분석 결과 설명
- 일간·주간·월간 AI 보고서 생성
- LangGraph Agent의 LLM 추론 처리

---

## 3. PagedAttention: GPU 메모리 효율화

### 3.1 KV Cache란?

LLM은 문장을 생성할 때 이전에 처리한 토큰의 Key와 Value를 저장합니다.

이를 KV Cache(Key-Value Cache)라고 합니다.

예를 들어 다음과 같은 질문이 들어왔다고 가정하겠습니다.

> 최근 24시간 동안 NOx 농도가 급격히 상승한 사업장을 분석하고 원인을 설명해 줘.

LLM은 입력 문장을 토큰으로 변환하고 다음 토큰을 생성합니다.

이때 이전에 계산한 Key와 Value를 다시 활용하면 매번 모든 입력을 처음부터 계산할 필요가 없습니다.

이 정보를 저장하는 공간이 KV Cache입니다.

### 3.2 기존 KV Cache 관리 방식의 문제

기존 방식에서는 요청별 KV Cache를 저장하기 위해 연속된 메모리 공간을 확보해야 하는 경우가 있습니다.

하지만 실제 LLM 요청은 다음과 같은 특성이 있습니다.

- 사용자마다 입력 문장 길이가 다릅니다.
- 생성되는 답변 길이도 다릅니다.
- 요청이 종료되는 시점이 서로 다릅니다.
- 동시 요청 수가 계속 변합니다.

이로 인해 GPU 메모리의 낭비와 단편화가 발생할 수 있습니다.

### 3.3 PagedAttention의 동작 원리

PagedAttention은 운영체제의 가상 메모리 관리 방식인 Paging에서 아이디어를 가져왔습니다.

GPU 메모리를 일정한 크기의 블록(Block)으로 나누고, 각 요청의 KV Cache를 필요한 만큼 할당합니다.

기존 방식과 PagedAttention을 비교하면 다음과 같습니다.

| 구분 | 기존 연속 메모리 방식 | PagedAttention |
|---|---|---|
| 메모리 할당 | 연속 공간 확보 | 블록 단위 할당 |
| 할당 시점 | 상대적으로 큰 공간 선점 | 필요한 만큼 할당 |
| 메모리 단편화 | 발생 가능 | 크게 감소 |
| 메모리 활용 | 비효율적일 수 있음 | 효율적인 관리 |
| 동시 요청 | 메모리 제약 | 더 많은 요청 수용 가능 |

예를 들어 GPU 메모리에 KV Cache를 저장할 수 있는 공간이 100개 블록 있다고 가정하겠습니다.

| 요청 | 사용 블록 |
|---|---:|
| 사용자 A | 10 |
| 사용자 B | 20 |
| 사용자 C | 5 |
| 사용자 D | 15 |
| 합계 | 50 |

전체 100개 중 50개를 사용하고 나머지 50개는 다른 요청에 사용할 수 있습니다.

사용자 A의 요청이 종료되면 A가 사용하던 10개 블록을 반환하여 다른 요청이 활용할 수 있습니다.

이처럼 필요한 메모리를 블록 단위로 할당하고 반환하는 방식입니다.

### 3.4 TMS 적용

TMS에서 다음과 같은 LLM 기능을 제공할 때 유용합니다.

1. 사업장별 이상 탐지 결과 설명
2. NOx·SO2 예측 결과 요약
3. 여러 사업장의 이상 현황 비교
4. 굴뚝 영상 분석 결과 설명
5. AI 분석 보고서 생성

특히 여러 사업장 담당자가 동시에 분석을 요청한다면 KV Cache 관리 효율이 중요합니다.

**적용 판단**

- vLLM을 도입하면 PagedAttention을 활용할 수 있습니다.
- 별도로 PagedAttention 알고리즘을 구현할 필요는 없습니다.
- KV Cache 사용률, GPU 메모리 사용량, OOM 발생 여부를 측정해야 합니다.

---

## 4. Continuous Batching: 동적 배치 처리

### 4.1 Batching이란?

Batching은 여러 개의 요청을 하나의 묶음으로 처리하는 방식입니다.

GPU는 여러 요청을 함께 처리할 때 연산 자원을 효율적으로 사용할 수 있습니다.

하지만 LLM 요청은 입력과 출력 길이가 서로 다릅니다.

예를 들어 다음과 같은 요청이 들어온다고 가정하겠습니다.

| 요청 | 입력 토큰 | 예상 출력 토큰 |
|---|---:|---:|
| A | 100 | 50 |
| B | 200 | 300 |
| C | 150 | 30 |
| D | 300 | 100 |

요청마다 처리 완료 시점이 다릅니다.

기존 Static Batching에서는 배치에 포함된 요청들이 함께 처리되기 때문에 먼저 완료된 요청이 있어도 나머지 요청의 종료를 기다려야 하는 비효율이 발생할 수 있습니다.

### 4.2 Continuous Batching의 동작 원리

Continuous Batching은 요청이 종료될 때마다 새로운 요청을 동적으로 배치에 투입하는 방식입니다.

예를 들어 다음과 같이 작동합니다.

1. A, B, C, D 요청이 GPU에 전달됩니다.
2. C 요청이 먼저 완료됩니다.
3. C가 사용하던 처리 슬롯에 E 요청을 투입합니다.
4. A 요청이 완료되면 F 요청을 투입합니다.
5. 나머지 요청도 종료되는 순서에 따라 새로운 요청을 투입합니다.

즉, 기존 요청이 모두 종료될 때까지 기다리지 않습니다.

| 구분 | Static Batching | Continuous Batching |
|---|---|---|
| 배치 구성 | 처음 구성한 배치 유지 | 실행 중 동적 변경 |
| 신규 요청 | 다음 배치에서 처리 | 빈 슬롯에 투입 |
| 완료된 요청 | 배치 전체 종료까지 대기 가능 | 즉시 처리 대상에서 제외 |
| GPU 활용 | 유휴 구간 발생 가능 | 유휴 구간 감소 |
| 처리량 | 상대적으로 제한적 | 개선 가능 |

Continuous Batching은 모든 요청의 개별 응답시간을 반드시 줄이는 기술은 아닙니다.

주요 목적은 여러 요청이 동시에 들어오는 상황에서 GPU 활용률과 전체 처리량(Throughput)을 개선하는 것입니다.

### 4.3 TMS 적용

TMS에서는 다음과 같은 상황에 적용할 수 있습니다.

- 여러 사업장에서 동시에 이상 분석 보고서 요청
- 운영자가 여러 굴뚝의 이상 현황 조회
- 여러 Agent가 LLM 호출
- 다수 사용자가 자연어 기반 데이터 조회

다만 Agent가 LLM을 호출하고 데이터베이스 조회 후 다시 LLM을 호출한다면 각 호출은 별개의 요청입니다.

Continuous Batching이 Agent의 전체 워크플로를 하나의 배치로 묶는 것은 아닙니다.

---

## 5. Tensor Parallel: 여러 GPU에 모델 분산

### 5.1 Tensor Parallel이 필요한 이유

PagedAttention과 Continuous Batching은 주로 메모리 활용과 요청 처리 효율을 개선합니다.

Tensor Parallel은 다른 문제를 해결합니다.

하나의 LLM 모델이 GPU 한 장의 메모리에 들어가지 않거나, 여러 GPU를 활용해 모델 연산을 분산해야 할 때 사용합니다.

예를 들어 70B 파라미터 모델의 가중치 메모리는 다음과 같습니다.

| 데이터 타입 | 가중치 메모리 |
|---|---:|
| FP32 | 약 280GB |
| FP16 / BF16 | 약 140GB |
| INT8 | 약 70GB |
| INT4 | 약 35GB |

이는 가중치만 계산한 값입니다.

실제 서비스에서는 KV Cache, CUDA 작업 공간 등 추가 메모리가 필요합니다.

### 5.2 Tensor Parallel의 동작 원리

Tensor Parallel은 하나의 Transformer 모델을 구성하는 행렬 연산을 여러 GPU에 분할하는 방식입니다.

예를 들어 GPU 4개를 사용한다면 모델의 행렬 연산을 나누어 수행합니다.

| GPU | 역할 |
|---|---|
| GPU 1 | 모델 연산 일부 |
| GPU 2 | 모델 연산 일부 |
| GPU 3 | 모델 연산 일부 |
| GPU 4 | 모델 연산 일부 |

각 GPU가 모델의 일부를 담당하고 GPU 간 통신을 통해 결과를 결합합니다.

가중치를 균등하게 나눈다면 GPU별 가중치 메모리 부담은 이론적으로 약 1/4이 됩니다.

하지만 실제 성능은 GPU 간 통신 속도와 모델 구조에 영향을 받습니다.

### 5.3 Tensor Parallel과 Data Parallel의 차이

두 개념은 반드시 구분해야 합니다.

| 구분 | Tensor Parallel | Data Parallel |
|---|---|---|
| 목적 | 하나의 모델을 여러 GPU로 분할 | 모델 복제본을 여러 GPU에서 실행 |
| 모델 가중치 | GPU마다 일부 보유 | GPU마다 전체 보유 |
| 입력 요청 | 여러 GPU가 하나의 요청 연산에 참여 | GPU별로 다른 요청 처리 |
| 주요 목적 | 대형 모델 실행 | 동시 요청 처리량 확대 |
| 주요 비용 | GPU 간 통신 | 모델 복제에 필요한 메모리 |

TMS에서 7B~8B 정도의 양자화 모델을 사용하고 GPU 한 장에 충분히 적재할 수 있다면 Tensor Parallel보다 Data Parallel 방식의 확장이 적합할 수 있습니다.

반면 대형 모델을 사용하거나 단일 GPU의 VRAM이 부족하다면 Tensor Parallel을 검토합니다.

### 5.4 TMS 적용 판단

Tensor Parallel은 다음 상황에서 검토합니다.

- 30B 이상의 대형 LLM 도입
- GPU 한 장의 VRAM으로 모델 실행이 어려운 경우
- 대형 모델의 추론 성능을 개선하려는 경우

GPU가 4개라고 해서 반드시 처리 성능이 4배가 되는 것은 아닙니다.

GPU 간 통신 오버헤드가 발생하기 때문입니다.

---

## 6. Automatic Prefix Caching

### 6.1 Automatic Prefix Caching이란?

Automatic Prefix Caching은 이전에 처리한 공통 프롬프트의 KV Cache를 재사용하는 기술입니다.

예를 들어 TMS의 모든 사용자 요청에 다음과 같은 공통 지침이 포함될 수 있습니다.

- TMS 데이터 분석 기준
- NOx·SO2 이상 판정 기준
- 사업장별 데이터 구조
- 보고서 작성 규칙
- Agent 도구 설명

이러한 공통 프롬프트를 매번 처음부터 처리하면 불필요한 Prefill 연산이 발생합니다.

Automatic Prefix Caching은 동일한 Prefix의 KV Cache를 재사용하여 반복적인 Prefill 연산을 줄일 수 있습니다.

### 6.2 TMS 적용

TMS는 공통 시스템 프롬프트를 사용하는 Agent 구조이므로 적용 가치가 있습니다.

| 항목 | 적용 효과 |
|---|---|
| 공통 시스템 프롬프트 | 반복 연산 감소 |
| TMS 분석 지침 | Prefix 재사용 |
| 보고서 작성 규칙 | 반복 처리 효율화 |
| 동일한 Agent 도구 설명 | Prefill 비용 절감 가능 |

단, 사용자별 사업장 정보나 권한 정보가 포함된 프롬프트는 보안 경계를 확인해야 합니다.

또한 Prefix Cache가 재사용된다고 해서 사용자별 데이터나 권한 검증을 생략할 수 있는 것은 아닙니다.

---

## 7. AWS SageMaker 기반 vLLM 도입

### 7.1 SageMaker에서 vLLM 사용 가능 여부

TMS가 AWS SageMaker에서 운영되고 있다면 vLLM을 별도 EC2나 EKS로 이전하지 않고도 도입할 수 있습니다.

AWS Deep Learning Containers에서 제공하는 SageMaker용 vLLM 컨테이너를 활용하는 방법이 있습니다.

권장 방식은 다음과 같습니다.

1. AWS 공식 SageMaker vLLM 컨테이너 확인
2. 현재 SageMaker GPU 인스턴스 확인
3. 지원 모델과 컨테이너 버전 확인
4. vLLM 기반 별도 Endpoint 생성
5. 기존 AI Endpoint와 연동

공식 참고 문서:

- https://docs.aws.amazon.com/deep-learning-containers/latest/devguide/tutorial-inference-vllm.html
- https://docs.aws.amazon.com/sagemaker/latest/dg/realtime-endpoints.html

### 7.2 TMS 전체 아키텍처

```text
                    TMS Frontend
                    React UI
                        |
                        v
                FastAPI Backend
                        |
                        v
                 LangGraph Agent
                        |
          +-------------+-------------+
          |                           |
          v                           v
   기존 AI Endpoint             신규 LLM Endpoint
   ----------------             ----------------
   CatBoost                     SageMaker
   LightGBM                     vLLM
   XGBoost                      PagedAttention
   Detection                    Continuous Batching
   Segmentation                 Prefix Caching
          |                           |
          +-------------+-------------+
                        |
                        v
                 분석 결과 통합
                        |
                        v
                  TMS 데이터 계층
            S3 / Iceberg / PostgreSQL
                  OpenSearch
```

### 7.3 권장 아키텍처 원칙

- 기존 시계열 AI 모델의 서빙 구조는 유지합니다.
- 기존 영상 AI 모델의 서빙 구조도 유지합니다.
- LLM 전용 SageMaker Endpoint를 별도로 구축합니다.
- LangGraph Agent에서 각 Endpoint를 호출합니다.
- LLM과 기존 AI 모델의 GPU 자원을 논리적으로 분리합니다.

이렇게 하면 LLM 요청이 많아져도 기존 이상 탐지 및 영상 분석 서비스에 직접적인 자원 경합이 발생하는 것을 줄일 수 있습니다.

### 7.4 SageMaker 배포 방식 비교

| 방식 | 특징 | TMS 적합성 |
|---|---|---|
| Real-time Endpoint | 항상 실행, 낮은 지연시간 | 자연어 질의 및 Agent |
| Asynchronous Inference | 요청 큐잉, 장시간 작업 | 대량 보고서 생성 |
| Serverless Inference | 사용량 기반 자원 관리 | GPU vLLM은 지원 조건 확인 필요 |
| Batch Transform | 대량 오프라인 추론 | 정기 보고서 |

TMS의 자연어 질의와 Agent 응답에는 Real-time Endpoint를 우선 권장합니다.

일간·주간 보고서처럼 장시간 처리되는 작업은 비동기 방식으로 분리하는 것이 좋습니다.

---

## 8. AWS GPU 인스턴스 선택

현재 TMS의 GPU 인스턴스 유형은 확인되지 않았습니다.

따라서 다음은 인스턴스 선정 시 참고할 수 있는 대표적인 GPU 구성입니다.

| AWS 인스턴스 계열 | GPU | 대표 VRAM | 주요 활용 |
|---|---|---:|---|
| G5 | NVIDIA A10G | 24GB/GPU | 중소형 LLM 추론 |
| G6 | NVIDIA L4 | 24GB/GPU | 비용 효율적인 추론 |
| G6e | NVIDIA L40S | 48GB/GPU | 중대형 모델 추론 |
| P4d | NVIDIA A100 | 40GB/GPU | 다중 GPU 추론 |
| P5 | NVIDIA H100 | 80GB/GPU | 대형 LLM 및 고성능 추론 |

※ 실제 GPU 개수와 인스턴스별 구성은 세부 인스턴스 타입에 따라 다릅니다.

### 8.1 TMS 적용 시나리오

#### 시나리오 A. G5 단일 GPU

- A10G GPU 24GB
- 소형·중형 LLM
- Tensor Parallel = 1
- PagedAttention 및 Continuous Batching

초기 기술 검증 후보입니다.

#### 시나리오 B. G6e

- L40S GPU 48GB
- 더 큰 VRAM이 필요한 모델
- 단일 GPU 추론 또는 지원 구성의 Tensor Parallel
- 멀티모달 확장 검토

#### 시나리오 C. P4d / A100

- 다중 GPU 환경
- Tensor Parallel = 2 또는 4 검토
- 대형 LLM 실행
- GPU 간 통신 성능 검증

#### 시나리오 D. P5 / H100

- 대형 LLM
- 높은 추론 처리량
- Tensor Parallel
- 대규모 동시 요청

TMS에서는 우선 현재 사용 중인 GPU 사양을 확인하고 단일 GPU 환경에서 vLLM을 검증하는 것이 합리적입니다.

처음부터 다중 GPU 환경으로 확대할 필요는 없습니다.

---

## 9. vLLM 주요 설정

### 9.1 핵심 설정 항목

| 설정 | 의미 | TMS 적용 목적 |
|---|---|---|
| gpu-memory-utilization | GPU 메모리 사용 비율 | KV Cache 메모리 확보 |
| max-model-len | 최대 시퀀스 길이 | 프롬프트 및 응답 길이 관리 |
| max-num-seqs | 최대 동시 시퀀스 수 | 동시 요청 제어 |
| max-num-batched-tokens | 배치당 처리 토큰 예산 | Prefill 및 Decode 균형 |
| tensor-parallel-size | GPU 분산 수 | 대형 모델 실행 |
| enable-prefix-caching | Prefix Cache 활성화 | 공통 프롬프트 재사용 |

### 9.2 초기 설정 예시

```bash
vllm serve <MODEL_ID> \
    --dtype auto \
    --max-model-len 4096 \
    --gpu-memory-utilization 0.85 \
    --max-num-seqs 8 \
    --max-num-batched-tokens 4096 \
    --tensor-parallel-size 1 \
    --enable-prefix-caching
```

위 명령은 일반적인 vLLM 실행 예시이며, SageMaker 전용 컨테이너에서는 해당 컨테이너가 요구하는 실행 진입점과 설정 전달 방식을 사용해야 합니다.

초기값은 실제 GPU와 모델을 확인한 후 조정해야 합니다.

특히 `max-num-seqs=8`과 `max-num-batched-tokens=4096`은 검증을 위한 시작값이지 최적값이 아닙니다.

### 9.3 설정값 조정 순서

1. 모델이 GPU 메모리에 정상적으로 적재되는지 확인합니다.
2. 최대 시퀀스 길이를 4096부터 테스트합니다.
3. 동시 시퀀스 수를 단계적으로 높입니다.
4. KV Cache 사용량과 GPU 메모리를 확인합니다.
5. 배치 토큰 수를 조정합니다.
6. Prefix Caching 활성화 전후를 비교합니다.
7. 실제 TMS 업무 프롬프트로 성능을 측정합니다.

---

## 10. SageMaker vLLM 배포 예시

다음은 SageMaker Python SDK를 활용한 개념적인 배포 예시입니다.

```python
from sagemaker.model import Model
from sagemaker.predictor import Predictor
from sagemaker.serializers import JSONSerializer

model = Model(
    image_uri="<SAGEMAKER_VLLM_IMAGE_URI>",
    role="<SAGEMAKER_EXECUTION_ROLE>",
    predictor_cls=Predictor,
    env={
        "SM_VLLM_MODEL": "<MODEL_ID>",
        "SM_VLLM_TENSOR_PARALLEL_SIZE": "1",
        "SM_VLLM_MAX_MODEL_LEN": "4096",
        "SM_VLLM_GPU_MEMORY_UTILIZATION": "0.85"
    }
)

predictor = model.deploy(
    instance_type="<GPU_INSTANCE_TYPE>",
    initial_instance_count=1,
    serializer=JSONSerializer()
)
```

위 코드는 구조 이해를 위한 예시입니다.

실제 배포 전에는 다음 항목을 확인해야 합니다.

- AWS 리전별 컨테이너 이미지 URI
- SageMaker Execution Role 권한
- 모델 다운로드 및 저장 위치
- 컨테이너 버전과 CUDA 호환성
- GPU 인스턴스 지원 여부
- 환경변수와 CLI 옵션 지원 여부
- 모델 라이선스 및 사용 조건

### 10.1 Tensor Parallel 설정 예시

GPU 4개로 모델을 분산하는 경우 다음과 같이 설정할 수 있습니다.

```python
env = {
    "SM_VLLM_MODEL": "<MODEL_ID>",
    "SM_VLLM_TENSOR_PARALLEL_SIZE": "4"
}
```

이 설정은 하나의 모델을 4개 GPU에 분산하는 방식입니다.

실제로 사용하려면 해당 SageMaker 인스턴스에 GPU 4개가 있어야 하고, 선택한 vLLM 컨테이너 및 모델이 Tensor Parallel을 지원해야 합니다.

---

## 11. TMS 성능 검증 계획

vLLM 도입 효과는 기존 LLM 서빙과 동일한 조건에서 비교해야 합니다.

### 11.1 성능 테스트 시나리오

| 테스트 | 입력 내용 | 검증 목적 |
|---|---|---|
| TC-01 | 단일 사업장 이상 현황 설명 | 기본 응답시간 |
| TC-02 | 여러 사업장 이상 현황 비교 | 긴 입력 처리 |
| TC-03 | NOx·SO2 예측 결과 설명 | Agent 연계 |
| TC-04 | 영상 분석 및 시계열 결과 통합 설명 | 복합 추론 |

실제 TMS에서 사용하는 프롬프트와 비슷한 입력을 만들어 테스트합니다.

### 11.2 동시 요청 테스트

| 테스트 단계 | 동시 요청 수 |
|---|---:|
| 1단계 | 1 |
| 2단계 | 5 |
| 3단계 | 10 |
| 4단계 | 20 |
| 5단계 | 50 |

위 수치는 실제 사용자 수가 아니라 부하 테스트를 위한 단계입니다.

각 단계에서 응답시간, 처리량, GPU 메모리 사용량을 기록합니다.

### 11.3 핵심 평가 지표

| 지표 | 의미 | 평가 목적 |
|---|---|---|
| TTFT | 첫 토큰 생성까지 걸리는 시간 | 사용자 체감 속도 |
| ITL | 출력 토큰 사이의 간격 | 생성 속도 안정성 |
| TPOT | 출력 토큰당 평균 생성 시간 | 토큰 생성 효율 |
| E2E Latency | 전체 응답시간 | 실제 서비스 성능 |
| Throughput | 초당 생성 토큰 수 | 처리량 |
| Requests/sec | 초당 처리 요청 수 | 동시 요청 처리 |
| GPU Utilization | GPU 사용률 | GPU 자원 효율 |
| KV Cache Usage | KV Cache 사용량 | 메모리 효율 |
| Error Rate | 요청 실패율 | 서비스 안정성 |
| Cost/1K Tokens | 1,000토큰당 비용 | 비용 효율 |

특히 평균 응답시간뿐 아니라 P95 응답시간도 측정해야 합니다.

### 11.4 기존 서빙과 vLLM 비교

```text
[실험군 A: 기존 LLM 서빙]

기존 LLM 서버
       |
       v
  성능 측정


[실험군 B: vLLM 서빙]

SageMaker + vLLM
       |
       +-- PagedAttention
       +-- Continuous Batching
       +-- Prefix Caching
       |
       v
  성능 측정


[동일 조건 비교]

- 동일 모델
- 동일 모델 버전
- 동일 정밀도 및 양자화 조건
- 동일 입력 데이터
- 동일 최대 출력 토큰
- 동일 GPU 사양
- 동일 동시 요청 수
```

가능하면 동일 GPU에서 순차적으로 테스트하여 하드웨어 차이로 인한 영향을 제거합니다.

### 11.5 초기 성능 목표

아래는 실제 측정 결과가 아닌 프로젝트의 초기 검증 목표입니다.

| 평가 항목 | 초기 목표 |
|---|---|
| 단일 요청 E2E Latency | 기존 대비 악화되지 않을 것 |
| 동시 요청 Throughput | 기존 대비 20% 이상 개선 목표 |
| P95 응답시간 | 서비스 SLA 이내 유지 |
| 요청 실패율 | 1% 이하 |
| GPU 메모리 | OOM 없이 안정적 운영 |
| 분석 결과 정확성 | 기존 모델과 동일 수준 유지 |
| 요청당 추론비용 | 기존 대비 감소 목표 |

처리량 개선 목표를 달성하지 못하더라도 비용이나 안정성이 개선되었다면 도입 효과가 있을 수 있습니다.

---

## 12. AWS 비용 최적화

### 12.1 월간 비용 계산

SageMaker Real-time Endpoint는 인스턴스가 실행 중인 시간에 따라 비용이 발생합니다.

기본 계산식은 다음과 같습니다.

```text
월간 비용 =
인스턴스 시간당 요금
× 실행 인스턴스 수
× 월간 실행시간
```

예를 들어 동일 인스턴스를 사용하는 경우 다음과 같습니다.

| 운영 형태 | 월간 실행시간 |
|---|---:|
| 24시간 상시 운영 | 약 730시간 |
| 하루 12시간 | 약 365시간 |
| 하루 8시간 | 약 243시간 |

실제 비용에는 다음 항목도 포함될 수 있습니다.

- SageMaker Endpoint 비용
- 모델 스토리지
- S3 저장 및 요청 비용
- 데이터 전송 비용
- CloudWatch 로그 및 모니터링 비용

실제 요금은 AWS 리전과 인스턴스 타입에 따라 달라집니다.

### 12.2 비용 최적화 방법

| 기술 | 비용 최적화 효과 |
|---|---|
| PagedAttention | GPU 메모리 활용 개선 |
| Continuous Batching | 요청 처리량 개선 |
| Automatic Prefix Caching | 반복 Prefill 연산 감소 |
| 모델 양자화 | 모델 메모리 절감 |
| SageMaker Auto Scaling | 트래픽에 따른 인스턴스 조정 |
| Asynchronous Inference | 장시간 작업 분리 |
| Data Parallel | 여러 인스턴스로 요청 분산 |

### 12.3 비용 효율성 평가

다음 두 지표를 활용합니다.

```text
Cost per Request =
총 추론 비용 / 성공한 요청 수
```

```text
Cost per 1K Tokens =
총 추론 비용 / 생성 토큰 수 × 1,000
```

TMS Agent는 하나의 사용자 요청에 여러 번 LLM을 호출할 수 있으므로 사용자 요청당 비용과 LLM 호출당 비용을 함께 측정하는 것이 좋습니다.

---

## 13. 모니터링 및 운영 관리

TMS에서는 기존 OpenSearch 기반 Agent Observability와 AWS CloudWatch를 함께 사용하는 것을 권장합니다.

| 모니터링 영역 | 주요 지표 |
|---|---|
| SageMaker | Invocation, ModelLatency, 오류율 |
| GPU | GPU Utilization, VRAM |
| vLLM | TTFT, TPOT, Throughput, KV Cache |
| Agent | LLM 호출 횟수, Tool Call, 전체 수행시간 |
| 비용 | 인스턴스 실행시간, 토큰당 비용 |

특히 다음 정보를 함께 기록해야 합니다.

- 사용자 요청 ID
- Agent 실행 ID
- LLM 모델명 및 버전
- 입력 토큰 수
- 출력 토큰 수
- LLM 호출 횟수
- TTFT
- 전체 응답시간
- GPU 사용량
- 요청 성공 및 실패 여부

이렇게 하면 특정 사용자 요청이 느려진 원인이 LLM 추론인지, 데이터베이스 조회인지, Agent 도구 실행인지 구분할 수 있습니다.

---

## 14. TMS 적용 우선순위

현재 TMS 환경을 기준으로 판단한 권장 적용 순서입니다.

| 기술 | 적용 여부 | 우선순위 | 목적 |
|---|---|---|---|
| SageMaker vLLM DLC | 도입 검토 | 높음 | LLM 서빙 최적화 |
| PagedAttention | 활용 | 높음 | KV Cache 메모리 효율화 |
| Continuous Batching | 활용 | 높음 | 동시 요청 처리 |
| Automatic Prefix Caching | 테스트 | 높음 | 공통 프롬프트 재사용 |
| Tensor Parallel | 조건부 | 낮음 | 대형 모델 분산 |
| SageMaker Auto Scaling | 검토 | 중간 | 요청량에 따른 확장 |
| CloudWatch Observability | 적용 | 높음 | 운영 모니터링 |

### 14.1 권장 운영 구조

```text
TMS AI Platform
       |
       +-- Time Series AI
       |      +-- CatBoost
       |      +-- LightGBM
       |      +-- XGBoost
       |
       +-- Vision AI
       |      +-- Detection
       |      +-- Segmentation
       |
       +-- Agent AI
       |      +-- LangGraph
       |      +-- MCP
       |
       +-- LLM Serving
              +-- SageMaker
              +-- vLLM
              +-- PagedAttention
              +-- Continuous Batching
              +-- Automatic Prefix Caching
              +-- Tensor Parallel (선택)
```

---

## 15. 단계별 도입 일정

실제 TMS 적용을 위한 3주 기술 검증 일정을 제안합니다.

| 주차 | 수행 내용 | 산출물 |
|---|---|---|
| 1주차 | AWS GPU 및 현재 LLM 환경 분석 | 현행 환경 분석서 |
| 1주차 | vLLM 컨테이너 및 모델 호환성 확인 | 기술 검토서 |
| 2주차 | SageMaker vLLM Endpoint 구축 | vLLM 서빙 환경 |
| 2주차 | PagedAttention 및 Continuous Batching 검증 | 설정 및 테스트 결과 |
| 3주차 | 동시 요청 부하 테스트 | 성능 비교 보고서 |
| 3주차 | 비용 및 Auto Scaling 검증 | 비용 분석서 |
| 3주차 | 운영 적용 여부 결정 | 최종 적용 방안 |

### 15.1 최종 산출물

- AWS SageMaker vLLM 아키텍처
- GPU 인스턴스 선정 근거
- vLLM 환경변수 및 설정 파일
- 기존 서빙 대비 성능 비교표
- 동시 요청 부하 테스트 결과
- GPU 메모리 및 KV Cache 분석
- 월간 운영비용 추정
- 운영 및 장애 대응 가이드

---

## 16. 최종 결론

TMS의 AWS SageMaker 운영 환경에 vLLM을 도입하는 것은 기술적으로 가능합니다.

다만 모든 기술을 한꺼번에 적용할 필요는 없습니다.

우선순위는 다음과 같습니다.

### 1순위: PagedAttention

KV Cache를 효율적으로 관리하여 GPU 메모리 활용도를 개선합니다.

### 2순위: Continuous Batching

여러 사용자의 LLM 요청을 동적으로 배치하여 GPU 처리량을 개선합니다.

### 3순위: Automatic Prefix Caching

TMS Agent에서 반복적으로 사용하는 공통 프롬프트의 KV Cache를 재사용합니다.

### 4순위: Tensor Parallel

GPU 한 장에 모델을 적재하기 어렵거나 대형 LLM을 도입할 때 적용합니다.

**핵심은 TMS의 기존 AI 분석 모델과 LLM 서빙을 분리하는 것입니다.**

TMS의 시계열 예측과 이상 탐지는 기존 ML 모델이 담당하고, 영상 분석은 Detection과 Segmentation 모델이 담당합니다.

LLM은 이러한 분석 결과를 자연어로 설명하고, Agent가 필요한 데이터를 조회하거나 보고서를 생성하는 역할을 담당합니다.

vLLM은 이 LLM의 추론을 효율적으로 처리합니다.

따라서 TMS에서는 다음과 같은 구조가 적합합니다.

> 기존 AI 모델은 분석을 담당하고, LangGraph Agent는 업무 흐름을 제어하며, vLLM은 LLM 추론을 효율적으로 수행한다.

---

## 17. 추가 학습 및 공식 참고 자료

### vLLM

- https://docs.vllm.ai/
- https://docs.vllm.ai/en/latest/design/paged_attention/
- https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/
- https://docs.vllm.ai/en/latest/serving/parallelism_scaling/

### AWS SageMaker

- https://docs.aws.amazon.com/deep-learning-containers/latest/devguide/tutorial-inference-vllm.html
- https://docs.aws.amazon.com/sagemaker/latest/dg/realtime-endpoints.html
- https://docs.aws.amazon.com/sagemaker/latest/dg/async-inference.html
- https://docs.aws.amazon.com/sagemaker/latest/dg/endpoint-auto-scaling.html

### 학습 시 기억할 핵심 개념

| 개념 | 핵심 키워드 |
|---|---|
| PagedAttention | KV Cache, Memory Block, Paging |
| Continuous Batching | Dynamic Scheduling, Throughput |
| Tensor Parallel | Model Sharding, Multi-GPU |
| Data Parallel | Model Replication, Request Distribution |
| Prefix Caching | KV Cache Reuse, Prefill |
| vLLM | LLM Inference, Serving |
| SageMaker | Managed Endpoint, Auto Scaling |
