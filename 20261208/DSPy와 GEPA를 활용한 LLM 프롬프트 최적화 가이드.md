# DSPy와 GEPA를 활용한 LLM 프롬프트 최적화 가이드

## 1. DSPy란 무엇인가?

**DSPy(Declarative Self-improving Language Programs)**는 LLM을 사용하는 프로그램을 구조화하고, 평가 결과를 바탕으로 성능을 자동으로 개선할 수 있도록 지원하는 프레임워크입니다.

일반적인 프롬프트 엔지니어링에서는 개발자가 직접 프롬프트를 작성하고 결과를 확인하면서 수정합니다.

DSPy는 조금 다른 접근 방식을 사용합니다.

- LLM에게 어떤 작업을 수행시킬지 정의합니다.
- 입력과 출력 형식을 정의합니다.
- 결과를 평가할 기준을 만듭니다.
- Optimizer를 이용해 더 좋은 프롬프트와 예제를 탐색합니다.

### 쉽게 이해하기

| 구분 | 기존 프롬프트 엔지니어링 | DSPy |
|---|---|---|
| 프롬프트 작성 | 개발자가 직접 작성 | 작업 구조와 목적을 정의 |
| 결과 평가 | 사람이 직접 확인 | Metric으로 평가 |
| 프롬프트 개선 | 개발자가 수동 수정 | Optimizer로 자동 최적화 |
| 예제 관리 | 개발자가 직접 추가 | Optimizer가 예제를 활용 |
| 개선 방식 | 경험과 시행착오 중심 | 평가 데이터 기반 개선 |

**핵심 개념**

> 기존 방식은 사람이 프롬프트를 직접 개선하는 것이고, DSPy는 평가 기준을 바탕으로 LLM 프로그램을 자동으로 개선하는 방식입니다.

---

## 2. DSPy의 핵심 구성 요소

DSPy를 이해하려면 네 가지 개념을 알아야 합니다.

| 구성 요소 | 역할 | 쉽게 설명하면 |
|---|---|---|
| Signature | 입력과 출력 정의 | LLM에게 무엇을 시킬 것인가? |
| Module | LLM 작업 구성 | 어떻게 실행할 것인가? |
| Metric | 결과 평가 기준 | 결과가 얼마나 정확한가? |
| Optimizer | 프로그램 최적화 | 어떻게 더 잘하도록 개선할 것인가? |

### 2.1 Signature: 작업 정의

LLM이 수행할 작업과 입력·출력 항목을 정의합니다.

예를 들어 고객 문의의 감정을 분류한다고 가정하겠습니다.

```python
class CustomerSentiment(dspy.Signature):
    """고객 문의 내용을 분석하여 감정을 분류한다."""

    customer_message = dspy.InputField(
        desc="고객이 작성한 문의 내용"
    )

    sentiment = dspy.OutputField(
        desc="긍정, 부정, 중립 중 하나"
    )
```

개발자가 긴 프롬프트를 직접 작성하기보다 작업의 목적과 입출력 구조를 명확하게 정의하는 것입니다.

### 2.2 Module: 작업 실행

Signature를 실제 실행 가능한 LLM 프로그램으로 구성합니다.

```python
class CustomerClassifier(dspy.Module):

    def __init__(self):
        super().__init__()

        self.classifier = dspy.Predict(
            CustomerSentiment
        )

    def forward(self, customer_message):
        return self.classifier(
            customer_message=customer_message
        )
```

대표적인 Module은 다음과 같습니다.

| Module | 설명 |
|---|---|
| `dspy.Predict` | 입력을 바탕으로 결과 생성 |
| `dspy.ChainOfThought` | 추론 과정을 활용하여 결과 생성 |
| `dspy.ReAct` | 추론과 도구 사용을 결합 |
| `dspy.Retrieve` | 검색을 통해 관련 정보 조회 |

### 2.3 Metric: 결과 평가

LLM이 생성한 결과가 얼마나 정확한지 평가하는 기준입니다.

```python
def sentiment_metric(example, prediction, trace=None):

    return (
        example.sentiment
        == prediction.sentiment
    )
```

정답과 예측 결과가 같으면 통과, 다르면 실패로 평가합니다.

실제 프로젝트에서는 다음과 같은 기준을 사용할 수 있습니다.

- 분류 정확도
- 답변의 사실 일치 여부
- JSON 출력 형식 준수 여부
- SQL 실행 성공 여부
- 검색 근거와 답변의 일치 여부

### 2.4 Optimizer: 자동 최적화

Optimizer는 DSPy에서 프롬프트와 예제를 개선하는 역할을 합니다.

평가 결과를 바탕으로 더 좋은 결과를 낼 수 있는 프롬프트나 예제 구성을 탐색합니다.

대표적인 Optimizer는 다음과 같습니다.

| Optimizer | 주요 기능 | 쉽게 설명하면 |
|---|---|---|
| BootstrapFewShot | Few-shot 예제 자동 구성 | 좋은 답변 사례를 프롬프트에 추가 |
| MIPROv2 | 지시문과 예제 최적화 | 여러 프롬프트와 예제 조합 탐색 |
| GEPA | 피드백 기반 프롬프트 진화 | 실패 원인을 분석하여 지시문 개선 |
| SIMBA | 사례 기반 최적화 | 어려운 사례를 분석하고 개선 |

---

## 3. DSPy와 GEPA의 관계

여기서 가장 중요한 부분입니다.

**DSPy와 GEPA는 서로 대체하는 기술이 아닙니다.**

DSPy는 LLM 프로그램을 구성하고 최적화하는 프레임워크이며, GEPA는 프롬프트 최적화에 사용할 수 있는 알고리즘입니다.

GEPA는 DSPy 내부의 Optimizer로 사용할 수도 있고, DSPy 없이 별도의 `gepa` 패키지를 이용해 독립적으로 사용할 수도 있습니다.

### 3.1 DSPy와 GEPA의 역할 비교

| 구분 | DSPy | GEPA |
|---|---|---|
| 성격 | LLM 프로그래밍 프레임워크 | 프롬프트 최적화 알고리즘 |
| 주요 역할 | LLM 프로그램 구조화 및 실행 | 프롬프트 개선 |
| 입력·출력 정의 | Signature | 최적화 대상 프로그램의 인터페이스 |
| 작업 구성 | Module | 평가 및 최적화 대상 |
| 결과 평가 | Metric | 점수와 자연어 피드백 활용 |
| 활용 방식 | 여러 Optimizer 사용 가능 | DSPy와 함께 또는 독립적으로 사용 가능 |

### 3.2 DSPy와 GEPA의 조합 방식

두 기술을 사용하는 방법은 크게 세 가지입니다.

| 조합 | 가능 여부 | 설명 |
|---|---|---|
| DSPy + GEPA | 가능 | DSPy 프로그램에 GEPA를 Optimizer로 적용 |
| DSPy + 다른 Optimizer | 가능 | BootstrapFewShot, MIPROv2 등 사용 |
| GEPA 단독 (DSPy 없이) | 가능 | `gepa` 패키지를 직접 사용 |

각각의 방식을 자세히 살펴보겠습니다.

---

## 4. 조합 ① DSPy + GEPA

가장 직관적으로 DSPy와 GEPA를 함께 사용하는 방식입니다.

DSPy로 LLM 프로그램을 구성하고 GEPA를 Optimizer로 적용합니다.

### 동작 구조

```text
DSPy
  |
  +-- Signature
  |     입력과 출력 정의
  |
  +-- Module
  |     LLM 프로그램 구성
  |
  +-- Metric
  |     결과 평가 기준 정의
  |
  +-- GEPA
        |
        +-- 실행 결과 분석
        +-- 실패 원인에 대한 피드백
        +-- 프롬프트 개선
        +-- 새로운 후보 평가
        |
        v
    최적화된 DSPy 프로그램
```

### GEPA의 특징

일반적인 최적화는 결과가 맞았는지 틀렸는지 점수를 계산하는 데 집중할 수 있습니다.

GEPA는 점수뿐 아니라 자연어 피드백을 활용해 개선 방향을 찾습니다.

예를 들어 다음과 같은 상황을 생각해 보겠습니다.

**기존 결과**

```text
고객 문의:
인터넷이 자주 끊기고 요금도 너무 비싸네요.

예측 결과:
중립

정답:
부정
```

**GEPA에 전달하는 피드백**

```text
감정 분류가 잘못되었습니다.

고객은 인터넷 서비스의 불안정성과
높은 요금에 대해 불만을 표현하고 있습니다.

따라서 부정으로 분류해야 합니다.

개선 방향:
서비스 불편이나 요금 불만이 포함된 경우
부정 감정을 고려하도록 지시문을 개선하세요.
```

GEPA는 이와 같은 피드백을 활용해 프롬프트 후보를 개선하고 다시 평가합니다.

### 간단한 코드 예제

아래는 DSPy 프로그램에 GEPA를 적용하는 기본적인 코드 구조입니다.

```python
import dspy

# 1. LLM 설정
lm = dspy.LM("openai/gpt-4o-mini")
dspy.configure(lm=lm)


# 2. Signature 정의
class CustomerSentiment(dspy.Signature):
    """고객 문의 내용을 분석하여 감정을 분류한다."""

    customer_message = dspy.InputField(
        desc="고객 문의 내용"
    )

    sentiment = dspy.OutputField(
        desc="긍정, 부정, 중립 중 하나"
    )


# 3. Module 정의
class CustomerClassifier(dspy.Module):

    def __init__(self):
        super().__init__()

        self.classifier = dspy.Predict(
            CustomerSentiment
        )

    def forward(self, customer_message):
        return self.classifier(
            customer_message=customer_message
        )


# 4. 평가 데이터
trainset = [
    dspy.Example(
        customer_message="인터넷 속도가 빨라서 만족합니다.",
        sentiment="긍정"
    ).with_inputs("customer_message"),

    dspy.Example(
        customer_message="인터넷이 계속 끊겨서 불편합니다.",
        sentiment="부정"
    ).with_inputs("customer_message"),

    dspy.Example(
        customer_message="인터넷 요금제를 변경하고 싶습니다.",
        sentiment="중립"
    ).with_inputs("customer_message"),
]


# 5. GEPA 평가 함수
def gepa_metric(
    example,
    prediction,
    trace=None,
    pred_name=None,
    pred_trace=None
):
    correct = (
        example.sentiment.strip()
        == prediction.sentiment.strip()
    )

    if correct:
        return dspy.Prediction(
            score=1.0,
            feedback="감정 분류가 정확합니다."
        )

    return dspy.Prediction(
        score=0.0,
        feedback=(
            f"정답은 {example.sentiment}입니다. "
            f"모델은 {prediction.sentiment}로 분류했습니다. "
            "고객 문의의 불만, 만족, 단순 요청 표현을 "
            "구분하도록 지시문을 개선하세요."
        )
    )


# 6. GEPA Optimizer
gepa_optimizer = dspy.GEPA(
    metric=gepa_metric,
    auto="light"
)


# 7. 최적화 실행
optimized_classifier = gepa_optimizer.compile(
    student=CustomerClassifier(),
    trainset=trainset
)


# 8. 최적화된 프로그램 실행
result = optimized_classifier(
    customer_message="인터넷이 자주 끊기고 서비스가 불안정합니다."
)

print("분류 결과:", result.sentiment)
```

※ 위 코드는 GEPA의 개념과 사용 흐름을 설명하기 위한 예제입니다. DSPy 및 GEPA 버전에 따라 Metric의 피드백 반환 규약과 Optimizer 옵션이 달라질 수 있으므로 실제 실행 전 공식 문서를 확인해야 합니다.

---

## 5. 조합 ② DSPy + 다른 Optimizer

DSPy는 GEPA만 사용할 수 있는 프레임워크가 아닙니다.

다양한 Optimizer를 제공하므로 작업의 특성과 평가 데이터에 따라 적절한 방법을 선택할 수 있습니다.

### 5.1 BootstrapFewShot

좋은 답변 사례를 자동으로 선별해 프롬프트에 예제로 추가하는 방식입니다.

예를 들어 고객 문의를 분류하는 작업에서 다음과 같은 사례를 활용합니다.

```text
입력:
인터넷이 자주 끊겨서 불편합니다.

정답:
부정
```

이러한 예제를 프롬프트에 추가하여 LLM이 비슷한 유형의 문제를 더 잘 처리하도록 돕습니다.

**핵심:** 좋은 예제를 활용해 LLM의 답변 품질을 개선합니다.

### 5.2 MIPROv2

MIPROv2는 다양한 지시문과 예제 조합을 탐색하여 더 좋은 성능을 내는 프롬프트를 찾는 방식입니다.

예를 들어 다음과 같은 지시문을 비교할 수 있습니다.

```text
프롬프트 A:
고객의 감정을 분류하세요.

프롬프트 B:
고객의 불만, 만족, 단순 요청 표현을 구분하여
긍정, 부정, 중립 중 하나로 분류하세요.

프롬프트 C:
고객의 감정과 문의 의도를 함께 고려하여
가장 적절한 감정으로 분류하세요.
```

이러한 후보를 평가 데이터로 비교하고 더 좋은 조합을 탐색합니다.

**핵심:** 다양한 프롬프트와 예제 조합을 탐색하여 성능을 개선합니다.

### 5.3 Optimizer 비교

| 구분 | BootstrapFewShot | MIPROv2 | GEPA |
|---|---|---|---|
| 주요 방법 | 예제 자동 구성 | 지시문 및 예제 탐색 | 피드백 기반 진화 |
| 평가 결과 활용 | 사용 | 사용 | 사용 |
| 자연어 피드백 활용 | 핵심 기능 아님 | 핵심 기능 아님 | 주요 특징 |
| 주요 목적 | 좋은 예제 확보 | 프롬프트 조합 최적화 | 실패 원인 분석 및 개선 |
| 적합한 상황 | 예제 중심 작업 | 지시문과 예제 조합 탐색 | 복잡한 추론 및 설명 작업 |

**중요:** 세 가지 중 무조건 가장 좋은 Optimizer가 있는 것은 아닙니다. 같은 데이터와 평가 기준으로 실험하여 성능, 비용, 실행 시간을 비교해야 합니다.

---

## 6. 조합 ③ GEPA 단독 사용(DSPy 없이)

GEPA는 DSPy에만 종속된 기술이 아닙니다.

별도의 `gepa` 패키지를 사용하면 DSPy 없이도 프롬프트 최적화에 활용할 수 있습니다.

이 방식에서는 DSPy가 제공하는 Signature나 Module 대신, GEPA가 요구하는 프로그램 인터페이스와 평가·실행 환경을 직접 준비해야 합니다.

### 동작 구조

```text
사용자 프로그램
  |
  +-- 입력 데이터
  |
  +-- LLM 호출
  |
  +-- 출력 결과
  |
  v
GEPA
  |
  +-- 평가 점수
  +-- 자연어 피드백
  +-- 프롬프트 후보 개선
  |
  v
최적화된 프로그램
```

### DSPy를 사용하지 않는 이유는?

다음과 같은 경우 GEPA 단독 사용을 고려할 수 있습니다.

- 이미 자체 LLM 프로그램이 구현되어 있는 경우
- DSPy 프레임워크를 도입하고 싶지 않은 경우
- 기존 프로그램에 프롬프트 최적화 기능만 추가하고 싶은 경우
- GEPA의 독립적인 최적화 인터페이스를 활용하고 싶은 경우

다만 독립 패키지 방식은 DSPy가 제공하는 Signature, Module 등의 편의 기능을 직접 구현하거나 다른 도구로 대체해야 합니다.

**핵심:** DSPy는 필수 조건이 아닙니다. GEPA를 독립적으로 사용할 수 있지만, 프로그램과 평가 환경을 직접 연결해야 합니다.

---

## 7. 세 가지 조합 방식 한눈에 비교

| 비교 항목 | DSPy + GEPA | DSPy + 다른 Optimizer | GEPA 단독 |
|---|---|---|---|
| DSPy 필요 여부 | 필요 | 필요 | 불필요 |
| GEPA 사용 | 사용 | 사용하지 않음 | 사용 |
| Signature | DSPy 사용 | DSPy 사용 | 직접 구현 또는 다른 방식 |
| Module | DSPy 사용 | DSPy 사용 | 직접 구현 또는 다른 방식 |
| 평가 기준 | Metric | Metric | GEPA 인터페이스에 맞춰 구현 |
| 프롬프트 최적화 | GEPA | 선택한 Optimizer | GEPA |
| 주요 장점 | DSPy 구조와 GEPA 피드백 결합 | 다양한 최적화 방법 선택 | 기존 프로그램에 독립적으로 적용 |

### 어떤 방식을 선택하면 좋을까?

| 상황 | 추천 방식 |
|---|---|
| DSPy를 처음 배우는 경우 | DSPy + BootstrapFewShot |
| 프롬프트와 예제 조합을 개선하려는 경우 | DSPy + MIPROv2 |
| 실패 원인을 분석해 프롬프트를 개선하려는 경우 | DSPy + GEPA |
| 기존 자체 프로그램에 GEPA만 적용하려는 경우 | GEPA 단독 |

---

## 8. DSPy와 LangGraph는 함께 사용할 수 있을까?

네. 두 기술은 역할이 다르므로 함께 사용할 수 있습니다.

| 구분 | DSPy | LangGraph |
|---|---|---|
| 주요 역할 | LLM 프로그램 최적화 | Agent 실행 흐름 관리 |
| 핵심 기능 | Signature, Module, Metric, Optimizer | State, Node, Edge, 조건 분기 |
| 관심 영역 | LLM 작업의 품질 | Agent의 실행 과정 |
| 대표 활용 | 분류, 추출, 요약, 답변 생성 | 멀티 Agent, 도구 호출, HITL |

### 함께 사용하는 구조

```text
              사용자 요청
                   |
                   v
              LangGraph
                   |
          Agent 실행 흐름 관리
                   |
          +--------+--------+
          |                 |
          v                 v
     데이터 조회        LLM 작업
                            |
                            v
                       DSPy Module
                            |
                     GEPA로 최적화
                            |
                            v
                       LLM 결과 생성
                            |
                            v
                      결과 검증
                            |
                            v
                      최종 응답
```

예를 들어 LangGraph로 TMS의 멀티 Agent 실행 흐름을 관리하고, DSPy + GEPA로 Root Cause Agent의 원인 분석 프롬프트를 최적화할 수 있습니다.

---

## 9. TMS 프로젝트 적용 예시

TMS에서는 DSPy를 모든 AI 모델에 적용하기보다 LLM이 담당하는 업무에 적용하는 것이 적절합니다.

| 적용 대상 | DSPy 적용 업무 | 기대 효과 |
|---|---|---|
| Root Cause Agent | 이상 원인 후보 분석 | 원인 분석의 일관성 향상 |
| Report Agent | 이상 탐지 결과 보고서 생성 | 보고서 품질 향상 |
| Query Agent | 자연어를 SQL 조건으로 변환 | SQL 생성 정확도 향상 |
| Data Quality Agent | 데이터 품질 문제 설명 | 오류 분석 및 설명 개선 |
| Anomaly 설명 Agent | 이상 탐지 결과를 자연어로 설명 | 분석 결과 이해도 향상 |

### Root Cause Agent 적용 예시

NOx 농도가 급격하게 상승했다고 가정하겠습니다.

**입력 데이터**

```text
현재 NOx 농도: 95ppm
직전 구간 NOx 농도: 65ppm
전주 동시간 NOx 농도: 70ppm

설비 상태: 정상
연료 사용량: 증가
```

**기존 LLM의 문제**

```text
NOx 농도가 상승했으므로
설비 고장이 발생한 것으로 판단됩니다.
```

관측된 데이터만으로 설비 고장을 단정하는 것은 적절하지 않습니다.

**DSPy + GEPA 적용 목표**

```text
1. 실제 관측된 사실과 추정 원인을 구분한다.
2. 근거가 부족한 경우 고장으로 단정하지 않는다.
3. 원인 후보와 관련 데이터를 연결한다.
4. 추가로 확인해야 할 데이터를 제시한다.
5. 근거가 없는 수치나 원인을 만들어 내지 않는다.
```

이러한 항목을 Metric으로 평가하고, 잘못된 분석 결과에 대한 피드백을 GEPA에 제공할 수 있습니다.

**권장 아키텍처**

```text
TMS 데이터 수집
       |
       v
Rule Engine + AI 모델
       |
       v
이상 여부 및 확률 산출
       |
       v
LangGraph Agent
       |
       +---- 데이터 조회
       |
       +---- Root Cause Agent
       |          |
       |          +---- DSPy + GEPA
       |
       +---- Report Agent
                  |
                  +---- DSPy + GEPA
       |
       v
결과 검증 및 최종 보고
```

여기서 반드시 구분해야 할 사항이 있습니다.

- CatBoost, LightGBM: 수치 기반 이상 탐지 및 예측
- YOLO, U-Net: 영상 기반 객체 탐지 및 분할
- DSPy + GEPA: LLM의 분석, 설명, 요약, 질의 변환 품질 개선
- LangGraph: 각 Agent와 도구의 실행 흐름 관리

DSPy + GEPA가 수치 모델이나 영상 모델 자체의 학습 성능을 직접 개선하는 것은 아닙니다.

---

## 10. 멘티 실습 추천

다음 순서로 실습하면 DSPy와 GEPA의 차이를 이해하기 쉽습니다.

### 실습 1. DSPy 기본 사용

- 고객 문의 감정 분류 프로그램 작성
- Signature와 Module 구성
- LLM 실행 결과 확인

### 실습 2. Metric 구성

- 정답 데이터 준비
- 예측 결과와 정답 비교
- 정확도 계산

### 실습 3. BootstrapFewShot 적용

- 기본 프로그램의 결과 확인
- 좋은 예제 자동 구성
- 최적화 전후 성능 비교

### 실습 4. MIPROv2 적용

- 다양한 지시문과 예제 조합 탐색
- 최적화 결과 비교
- 실행 비용과 시간 확인

### 실습 5. GEPA 적용

- 잘못 분류한 사례 수집
- 실패 원인에 대한 자연어 피드백 작성
- GEPA로 프롬프트 개선
- 최적화 전후 성능 비교

### 실습 시 평가 항목

| 평가 항목 | 확인 내용 |
|---|---|
| 정확도 | 감정 분류가 정확한가? |
| 일관성 | 유사한 문의에 동일한 기준을 적용하는가? |
| 출력 형식 | 지정된 형식으로 결과를 반환하는가? |
| 사실성 | 입력에 없는 내용을 만들어 내지 않는가? |
| 응답 시간 | 최적화 후 실행 시간이 증가하지 않았는가? |
| 비용 | 최적화 및 운영 비용이 적절한가? |

최적화에 사용하지 않은 독립 테스트 데이터로 최종 성능을 비교해야 합니다.

---

## 11. 핵심 내용 정리

이번 내용을 세 문장으로 정리하면 다음과 같습니다.

1. **DSPy**는 LLM 프로그램을 구조화하고 다양한 Optimizer를 활용할 수 있는 프레임워크입니다.
2. **GEPA**는 점수뿐 아니라 자연어 피드백을 활용해 프롬프트를 개선하는 최적화 알고리즘입니다.
3. **DSPy와 GEPA는 함께 사용할 수도 있고, GEPA는 DSPy 없이 독립적으로 사용할 수도 있습니다.**

가장 중요한 것은 두 기술이 서로 경쟁하는 관계가 아니라는 점입니다.

```text
DSPy = LLM 프로그램을 구성하고 최적화하는 프레임워크

GEPA = 피드백을 활용해 프롬프트를 개선하는 알고리즘

LangGraph = Agent의 실행 흐름을 관리하는 프레임워크
```

따라서 실무에서는 다음과 같은 구조를 고려할 수 있습니다.

**LangGraph로 Agent를 구성하고, DSPy로 LLM 작업을 구조화하며, GEPA로 프롬프트를 개선하는 방식입니다.**

## 12. 참고 자료

- DSPy 공식 홈페이지: https://dspy.ai/
- DSPy GitHub: https://github.com/stanfordnlp/dspy
- DSPy Optimizers: https://dspy.ai/current/api/optimizers/
- GEPA 논문: https://arxiv.org/abs/2507.19457
- GEPA GitHub: https://github.com/gepa-ai/gepa

