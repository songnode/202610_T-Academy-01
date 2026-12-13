# TMS 프로젝트 후속 연구: 전이학습(Transfer Learning)과 Freeze/Unfreeze 전략

## 1. 개요

TMS 프로젝트에서는 굴뚝에서 발생하는 연기를 분석하기 위해 다음 두 가지 딥러닝 모델을 사용했습니다.

| 모델 | 주요 기능 | 분석 방식 |
|---|---|---|
| YOLO11n | 굴뚝 연기 객체 탐지 | Detection |
| U-Net | 굴뚝 연기 영역 분할 | Segmentation |

현재 구현된 기능은 이미지에서 연기를 탐지하고 연기 영역을 분할하는 것입니다.

향후에는 기존 모델의 성능을 개선하거나 연기의 형태, 면적, 이동 방향, 확산 및 시간에 따른 변화까지 분석하는 방향으로 발전시킬 수 있습니다.

이때 활용할 수 있는 대표적인 방법이 **전이학습(Transfer Learning)**과 **Fine-Tuning**입니다.

특히 사전학습된 모델을 활용하는 경우 다음과 같은 학습 전략을 적용할 수 있습니다.

```text
전체 Freeze
    ↓
Backbone 일부 Unfreeze
    ↓
전체 Fine-Tuning
```

이 문서에서는 해당 개념을 YOLO11n과 U-Net에 적용하는 방법을 설명합니다.

---

## 2. 전이학습(Transfer Learning)이란?

### 2.1 개념

전이학습은 이미 다른 데이터로 학습된 모델의 지식과 가중치를 새로운 문제에 활용하는 방법입니다.

예를 들어 대규모 일반 이미지 데이터셋으로 학습된 모델은 다음과 같은 이미지 특징을 이미 학습하고 있습니다.

- 선과 모서리
- 색상과 질감
- 형태와 윤곽
- 복잡한 이미지 패턴

이러한 특징 추출 능력을 활용하면 새로운 데이터셋으로 모델을 처음부터 학습하는 것보다 효율적으로 학습할 수 있습니다.

### 2.2 TMS 프로젝트 적용 예시

다음과 같은 상황을 가정할 수 있습니다.

| 구분 | 학습 데이터 | 목적 |
|---|---|---|
| Source Domain | COCO 등 일반 이미지 데이터 | 일반적인 이미지 특징 학습 |
| Target Domain | TMS 굴뚝 연기 이미지 | 굴뚝 연기 탐지 및 분할 |

기존에 학습된 이미지 특징을 활용하고, 새로운 굴뚝 연기 이미지에 맞게 모델을 추가 학습하는 것이 전이학습입니다.

```text
일반 이미지 데이터
        ↓
사전학습 모델
        ↓
기본 이미지 특징 학습
        ↓
TMS 굴뚝 연기 이미지
        ↓
전이학습 및 Fine-Tuning
        ↓
TMS 연기 탐지·분할 모델
```

### 2.3 전이학습과 Fine-Tuning의 차이

두 개념은 밀접하게 관련되어 있지만 의미가 다릅니다.

| 구분 | 전이학습 | Fine-Tuning |
|---|---|---|
| 의미 | 기존 학습 지식을 새로운 문제에 활용 | 기존 모델의 가중치를 새로운 데이터에 맞게 조정 |
| 범위 | 학습 전략 전체 | 전이학습을 구현하는 대표적인 방법 |
| 가중치 | 기존 가중치 활용 | 기존 가중치를 추가 학습 |
| 목적 | 학습 효율 및 성능 개선 | 새로운 데이터 도메인에 적응 |

즉, 전이학습은 기존 지식을 활용하는 전체적인 접근 방법이고, Fine-Tuning은 그 과정에서 모델의 가중치를 조정하는 방법입니다.

---

## 3. Freeze와 Unfreeze의 개념

### 3.1 Freeze란?

Freeze는 신경망의 특정 계층 또는 모듈의 가중치를 고정하는 것입니다.

고정된 영역은 역전파를 통한 가중치 업데이트가 발생하지 않습니다.

예를 들어 이미지 특징을 추출하는 Backbone을 Freeze하면 기존에 학습된 이미지 특징을 유지하면서 다른 영역을 학습할 수 있습니다.

### 3.2 Unfreeze란?

Unfreeze는 기존에 고정했던 계층의 가중치 업데이트를 허용하는 것입니다.

이를 통해 사전학습된 모델의 특징 추출 능력을 새로운 데이터에 맞게 조정할 수 있습니다.

### 3.3 Freeze와 Unfreeze 비교

| 구분 | Freeze | Unfreeze |
|---|---|---|
| 가중치 업데이트 | 하지 않음 | 수행함 |
| 학습 대상 | 고정된 영역 제외 | 해제된 영역 포함 |
| 학습 시간 | 상대적으로 짧음 | 상대적으로 길어질 수 있음 |
| 데이터 요구량 | 비교적 적은 데이터에서도 활용 가능 | 데이터와 정규화 전략에 더 주의 필요 |
| 과적합 위험 | 상대적으로 낮을 수 있음 | 상대적으로 높아질 수 있음 |

주의할 점은 Freeze가 모델의 모든 계산을 중단한다는 의미는 아니라는 것입니다.

고정된 계층도 입력 데이터를 처리하여 특징을 전달하지만, 해당 계층의 학습 가능한 가중치는 업데이트하지 않습니다.

---

## 4. 핵심 학습 전략: 전체 Freeze → 일부 Unfreeze → 전체 Fine-Tuning

전이학습에서 많이 활용하는 단계적 학습 전략입니다.

모델 전체를 한 번에 학습하기보다는 사전학습된 특징을 먼저 활용하고, 이후 학습 범위를 점진적으로 확대합니다.

### 4.1 전체 Freeze

**목적: 기존에 학습된 이미지 특징을 최대한 유지**

- Backbone의 가중치를 고정합니다.
- Neck, Head 또는 Decoder 등 새로운 데이터에 적응해야 하는 영역을 학습합니다.
- 사전학습된 이미지 특징을 활용합니다.

예를 들어 COCO 데이터로 사전학습된 YOLO11n을 활용한다면 Backbone을 고정하고 Detection에 필요한 영역을 학습하는 방식입니다.

### 4.2 Backbone 일부 Unfreeze

**목적: 새로운 데이터의 특징에 맞게 기존 특징 추출 능력을 조정**

- Backbone의 후반부 일부를 학습 대상으로 전환합니다.
- 기존 이미지 특징을 유지하면서 새로운 도메인의 특징을 학습합니다.
- 일반적으로 사전학습 가중치를 보존하기 위해 낮은 Learning Rate를 사용합니다.

TMS에서는 일반 이미지와 굴뚝 연기 이미지의 차이를 고려해야 합니다.

예를 들어 연기의 경계, 불규칙한 형태, 농도에 따른 질감 등은 일반적인 객체 이미지와 다른 특징을 가질 수 있습니다.

따라서 Backbone 일부를 추가 학습하여 이러한 특징에 적응하도록 할 수 있습니다.

### 4.3 전체 Fine-Tuning

**목적: 모델 전체를 새로운 데이터 도메인에 맞게 최적화**

- Backbone 전체를 학습 대상으로 전환합니다.
- Neck, Head 또는 Decoder도 함께 학습합니다.
- 모델 전체의 가중치를 TMS 데이터에 맞게 조정합니다.

다만 전체 Fine-Tuning이 항상 가장 좋은 결과를 보장하는 것은 아닙니다.

데이터가 부족하거나 학습률이 너무 높으면 기존에 학습한 특징을 잃거나 과적합이 발생할 수 있습니다.

따라서 단계별 성능을 비교하고 최종 모델을 선택해야 합니다.

### 4.4 전체 학습 흐름

```text
        사전학습 모델
              |
              v
      1단계: 전체 Freeze
              |
       Backbone 고정
       나머지 영역 학습
              |
              v
    2단계: 일부 Unfreeze
              |
   Backbone 후반부 일부 학습
       나머지 영역 함께 학습
              |
              v
    3단계: 전체 Fine-Tuning
              |
      Backbone 전체 학습
      나머지 영역 함께 학습
              |
              v
       최종 성능 비교
```

핵심은 학습 범위를 점진적으로 넓히는 것입니다.

---

## 5. YOLO11n에 적용하는 방법

### 5.1 YOLO11n의 기본 구조

YOLO11n은 객체 탐지(Object Detection)를 수행하는 CNN 기반 모델입니다.

대표적인 구성은 다음과 같습니다.

| 구성 요소 | 역할 |
|---|---|
| Backbone | 이미지에서 특징 추출 |
| Neck | 다양한 크기의 특징을 통합 |
| Detection Head | 객체의 위치와 클래스를 예측 |

```text
입력 이미지
    |
    v
Backbone
(이미지 특징 추출)
    |
    v
Neck
(다중 스케일 특징 통합)
    |
    v
Detection Head
(객체 위치 및 클래스 예측)
    |
    v
탐지 결과
```

### 5.2 TMS 적용 전략

| 단계 | 학습 대상 | 적용 방법 |
|---|---|---|
| 1단계 | Neck + Detection Head | Backbone Freeze |
| 2단계 | Backbone 후반부 + Neck + Head | 일부 Unfreeze |
| 3단계 | 전체 모델 | 전체 Fine-Tuning |

**1단계: Backbone Freeze**

일반 이미지로 학습된 Backbone의 특징 추출 능력을 유지하고, 굴뚝 연기 탐지에 필요한 영역을 학습합니다.

**2단계: Backbone 일부 Unfreeze**

Backbone 후반부의 일부 블록을 학습하여 연기의 형태, 질감 및 경계 특징에 적응하도록 합니다.

**3단계: 전체 Fine-Tuning**

Backbone 전체와 나머지 영역을 함께 학습하여 TMS 데이터에 최적화합니다.

### 5.3 실험 시 주의 사항

- YOLO11n의 실제 모델 구조와 레이어 구성을 먼저 확인합니다.
- Backbone과 Neck의 경계를 확인한 후 Freeze 범위를 결정합니다.
- 부분 Unfreeze 범위는 모델 구성에 따라 달라질 수 있습니다.
- 단계가 진행될수록 Learning Rate를 낮추는 전략을 검토합니다.
- 전체 Fine-Tuning 후 기존 검증 데이터에서 성능이 저하되지 않았는지 확인합니다.

Ultralytics에서는 `freeze` 설정을 이용해 특정 레이어를 고정할 수 있습니다. 단, 정확한 레이어 번호는 사용하는 YOLO11n 모델 구성과 구현 버전에 맞춰 확인해야 합니다.

---

## 6. U-Net에 적용하는 방법

### 6.1 U-Net의 기본 구조

U-Net은 이미지 분할(Semantic Segmentation)을 수행하는 CNN 기반 모델입니다.

이미지의 각 픽셀이 어떤 영역에 해당하는지 예측합니다.

대표적인 구조는 다음과 같습니다.

| 구성 요소 | 역할 |
|---|---|
| Encoder | 이미지 특징 추출 및 압축 |
| Decoder | 특징을 원래 이미지 크기로 복원 |
| Skip Connection | Encoder의 공간 정보를 Decoder에 전달 |

```text
입력 이미지
    |
    v
Encoder
(특징 추출 및 Downsampling)
    |
    v
Bottleneck
(고수준 특징 학습)
    |
    v
Decoder
(Upsampling 및 특징 복원)
    |
    v
Segmentation Output
(픽셀 단위 영역 분할)
```

Skip Connection은 Encoder에서 추출한 공간 정보를 Decoder에 전달하여 세밀한 경계와 위치 정보를 복원하는 데 도움을 줍니다.

### 6.2 TMS 적용 전략

| 단계 | 학습 대상 | 적용 방법 |
|---|---|---|
| 1단계 | Decoder | Encoder Freeze |
| 2단계 | Encoder 후반부 + Decoder | 일부 Unfreeze |
| 3단계 | Encoder + Decoder | 전체 Fine-Tuning |

**1단계: Encoder Freeze**

사전학습된 Encoder를 고정하고 Decoder를 학습합니다.

기존 이미지 특징을 활용하여 굴뚝 연기 영역을 분할하도록 합니다.

**2단계: Encoder 일부 Unfreeze**

Encoder 후반부의 일부를 학습 대상으로 전환합니다.

연기의 경계, 질감, 불규칙한 형태 등 TMS 데이터의 특징에 적응하도록 합니다.

**3단계: 전체 Fine-Tuning**

Encoder와 Decoder 전체를 학습하여 연기 영역 분할 성능을 최적화합니다.

### 6.3 중요한 전제 조건

U-Net은 Encoder가 반드시 사전학습되어 있는 것은 아닙니다.

다음 두 가지 경우를 구분해야 합니다.

| 구분 | 사전학습 Encoder | 학습 전략 |
|---|---|---|
| 경우 1 | ImageNet 등으로 사전학습 | Encoder Freeze → 일부 Unfreeze → 전체 Fine-Tuning |
| 경우 2 | 사전학습 가중치 없음 | 전체 모델 학습 또는 별도 사전학습 수행 |

따라서 기존 TMS에서 사용한 U-Net이 어떤 Encoder와 초기 가중치를 사용했는지 확인하는 것이 중요합니다.

사전학습 가중치가 없다면 기존 U-Net에 Freeze/Unfreeze를 적용하는 것만으로 전이학습이 되는 것은 아닙니다.

---

## 7. YOLO11n과 U-Net 비교

두 모델 모두 CNN 기반이지만 해결하려는 문제가 다릅니다.

| 구분 | YOLO11n | U-Net |
|---|---|---|
| AI 작업 | 객체 탐지 | 이미지 분할 |
| 주요 목적 | 연기의 위치 및 객체 탐지 | 연기 영역의 픽셀 단위 분할 |
| 특징 추출 영역 | Backbone | Encoder |
| 특징 통합 및 복원 | Neck | Decoder |
| 예측 영역 | Detection Head | Segmentation Output |
| Freeze 대상 | Backbone | Encoder |
| 일부 Unfreeze | Backbone 후반부 일부 | Encoder 후반부 일부 |
| 전체 학습 | 전체 모델 | Encoder + Decoder |
| 주요 평가 지표 | Precision, Recall, mAP | IoU, Dice |

**핵심 차이**

- YOLO11n은 연기가 어디에 있는지 탐지합니다.
- U-Net은 연기가 실제로 차지하는 영역을 픽셀 단위로 구분합니다.

두 모델을 함께 활용하면 연기의 위치와 영역을 동시에 분석할 수 있습니다.

---

## 8. CNN을 추가로 적용할 필요가 있는가?

### 8.1 현재 모델에 대한 판단

현재 TMS에서 사용한 YOLO11n과 U-Net은 모두 CNN 기반 모델입니다.

따라서 전이학습을 위해 별도의 CNN 모델을 반드시 추가할 필요는 없습니다.

우선적으로 검토할 사항은 다음과 같습니다.

1. YOLO11n의 사전학습 가중치 활용 여부 확인
2. YOLO11n의 Backbone Freeze/Unfreeze 실험
3. U-Net Encoder의 사전학습 여부 확인
4. 사전학습 Encoder를 적용한 U-Net과 기존 U-Net 비교
5. 기존 모델과 Fine-Tuning 모델의 성능 비교

### 8.2 향후 CNN 기반 모델 확장

다만 현재 구현된 Detection과 Segmentation은 기본적으로 개별 이미지의 공간적 특징을 분석합니다.

연속 영상에서 연기의 움직임과 시간적 변화를 분석하려면 시간 정보를 처리하는 모델을 추가할 필요가 있습니다.

이때 CNN과 다른 딥러닝 모델을 결합할 수 있습니다.

| 모델 | 주요 기능 | TMS 적용 |
|---|---|---|
| CNN | 이미지 특징 추출 | 연기 형태 및 질감 분석 |
| CNN + LSTM | 이미지 특징의 시간적 변화 분석 | 연기 이동 및 확산 패턴 분석 |
| 3D CNN | 공간과 시간 특징 동시 추출 | 연속 영상의 움직임 분석 |
| CNN + Transformer | 장기적인 시공간 관계 분석 | 복잡한 연기 변화 패턴 분석 |

**CNN + LSTM을 우선 검토할 수 있습니다.**

CNN이 각 프레임에서 연기의 특징을 추출하고, LSTM이 여러 프레임의 특징을 순서대로 분석하는 구조입니다.

---

## 9. TMS 영상 분석의 발전 방향

현재의 YOLO11n과 U-Net을 활용하면 다음과 같은 단계적 확장이 가능합니다.

### 9.1 현재 구현 기능

| 기능 | 모델 | 분석 결과 |
|---|---|---|
| 연기 탐지 | YOLO11n | 연기 위치 및 Bounding Box |
| 연기 분할 | U-Net | 연기 영역의 픽셀 단위 Mask |

### 9.2 후속 개발 기능

| 기능 | 설명 | 활용 기술 |
|---|---|---|
| Smoke Area Analysis | 연기 영역의 면적 측정 | Segmentation |
| Smoke Shape Analysis | 연기 형태와 윤곽 분석 | CNN, Image Processing |
| Smoke Direction Analysis | 연기 이동 방향 분석 | Optical Flow |
| Smoke Expansion Analysis | 연기 확산 및 면적 변화 분석 | Segmentation, Time Series |
| Temporal Analysis | 시간에 따른 연기 변화 분석 | CNN + LSTM |
| Anomaly Analysis | 평소와 다른 연기 패턴 탐지 | Anomaly Detection |

### 9.3 확장 아키텍처

```text
굴뚝 연속 영상
      |
      v
프레임 추출 및 전처리
      |
      v
YOLO11n
(연기 탐지)
      |
      v
U-Net
(연기 영역 분할)
      |
      v
CNN Feature Extraction
(연기 형태 및 특징 추출)
      |
      v
Temporal Model
(CNN + LSTM 등)
      |
      v
연기 변화 분석
      |
      +-----------------------+
      |                       |
      v                       v
형태 및 면적 분석       이동 및 확산 분석
      |                       |
      +-----------+-----------+
                  |
                  v
           이상 패턴 분석
```

이 구조는 기존 모델을 폐기하고 새로 만드는 것이 아니라, 기존 탐지 및 분할 결과를 활용하여 시간적 분석 기능을 추가하는 접근입니다.

주의할 점은 영상에서 측정한 연기 면적이나 움직임만으로 실제 NOx, SO2 등 배출 농도를 직접 계산할 수는 없다는 것입니다.

실제 배출 농도와 연결하려면 영상 특징과 TMS 계측값을 시간적으로 정렬하고, 별도의 학습 및 검증을 수행해야 합니다.

---

## 10. 성능 비교 및 평가 방법

Freeze/Unfreeze 실험에서는 단순히 최종 모델의 정확도만 비교해서는 안 됩니다.

각 단계의 성능과 학습 비용을 함께 비교해야 합니다.

### 10.1 YOLO11n 평가 지표

| 평가 지표 | 의미 |
|---|---|
| Precision | 탐지한 객체 중 실제 객체의 비율 |
| Recall | 실제 객체 중 탐지에 성공한 비율 |
| mAP@50 | IoU 0.5 기준 평균 정밀도 |
| mAP@50:95 | 여러 IoU 기준에서 계산한 평균 정밀도 |
| FPS | 초당 처리 가능한 프레임 수 |
| Inference Latency | 이미지 1장을 처리하는 데 걸리는 시간 |

### 10.2 U-Net 평가 지표

| 평가 지표 | 의미 |
|---|---|
| IoU | 예측 영역과 실제 영역의 겹치는 정도 |
| Dice | 예측 영역과 실제 영역의 유사도 |
| Precision | 연기로 예측한 픽셀 중 실제 연기 픽셀 비율 |
| Recall | 실제 연기 픽셀 중 탐지한 픽셀 비율 |
| Inference Latency | 이미지 1장을 처리하는 데 걸리는 시간 |

### 10.3 실험 비교표 예시

실제 성능 수치는 실험을 통해 측정해야 하며, 아래 표는 비교를 위한 양식입니다.

| 실험 | 학습 방식 | Precision | Recall | mAP 또는 IoU | 학습 시간 |
|---|---|---|---|---|---|
| A | 전체 Freeze | 측정 | 측정 | 측정 | 측정 |
| B | 일부 Unfreeze | 측정 | 측정 | 측정 | 측정 |
| C | 전체 Fine-Tuning | 측정 | 측정 | 측정 | 측정 |

YOLO11n은 mAP를, U-Net은 IoU와 Dice를 중심으로 비교합니다.

가능하면 동일한 데이터 분할, 입력 이미지 크기, 평가 환경 및 전처리 조건을 유지해야 공정한 비교가 가능합니다.

---

## 11. 전이학습 실험 시 주의 사항

### 11.1 데이터 분할

연속 영상의 프레임을 무작위로 학습 데이터와 검증 데이터에 나누면 데이터 누수가 발생할 수 있습니다.

예를 들어 동일한 굴뚝 영상에서 추출한 연속 프레임이 학습 데이터와 검증 데이터에 동시에 포함되면 실제보다 높은 성능이 측정될 수 있습니다.

따라서 다음 기준으로 데이터 분할을 권장합니다.

- 촬영 영상 단위
- 굴뚝 또는 설비 단위
- 촬영 기간 단위

### 11.2 Learning Rate 조정

전체 Freeze 단계와 전체 Fine-Tuning 단계에서 동일한 Learning Rate를 사용하는 것은 적절하지 않을 수 있습니다.

일반적으로 기존 사전학습 가중치를 크게 변경하지 않도록 Fine-Tuning 단계에서 낮은 Learning Rate를 검토합니다.

### 11.3 과적합 방지

전체 Fine-Tuning은 학습 가능한 파라미터가 많아지므로 과적합 가능성이 높아질 수 있습니다.

다음 방법을 함께 검토합니다.

- Data Augmentation
- Early Stopping
- Weight Decay
- Learning Rate Scheduler
- 독립적인 검증 데이터 확보

### 11.4 기존 모델과의 성능 비교

새로운 모델이 기존 모델보다 반드시 우수한 것은 아닙니다.

따라서 다음 세 가지를 비교하는 것이 중요합니다.

1. 기존 학습 방식
2. Freeze → 일부 Unfreeze
3. 전체 Fine-Tuning

최종적으로 성능, 학습 시간, 추론 속도, 데이터 요구량을 종합적으로 판단해야 합니다.

---

## 12. 최종 정리

이번 TMS 프로젝트에서 사용한 YOLO11n과 U-Net은 모두 CNN 기반 모델이므로 전이학습과 Freeze/Unfreeze 전략을 적용할 수 있습니다.

다만 실제 적용 여부는 사전학습 가중치를 사용했는지에 따라 달라집니다.

| 구분 | 적용 가능성 | 권장 방향 |
|---|---|---|
| YOLO11n | 높음 | Backbone Freeze → 일부 Unfreeze → 전체 Fine-Tuning |
| U-Net | 사전학습 Encoder 사용 시 높음 | Encoder Freeze → 일부 Unfreeze → 전체 Fine-Tuning |
| CNN + LSTM | 후속 연구로 적합 | 연속 영상의 시간적 변화 분석 |
| 기존 CatBoost / LightGBM | 직접 적용 불가 | 기존 시계열 기준 모델로 유지 |

**핵심적으로 기억해야 할 내용**

1. 전이학습은 기존에 학습된 모델의 지식을 새로운 문제에 활용하는 방법입니다.
2. Freeze는 특정 계층의 가중치를 고정하는 것이고, Unfreeze는 가중치 업데이트를 허용하는 것입니다.
3. Backbone Freeze → Backbone 일부 Unfreeze → 전체 Fine-Tuning은 학습 범위를 점진적으로 넓히는 전략입니다.
4. YOLO11n은 Backbone을 중심으로, U-Net은 Encoder를 중심으로 적용합니다.
5. 사전학습 가중치가 없다면 Freeze/Unfreeze 기반 전이학습을 적용할 근거가 없습니다.
6. 기존 CNN 모델을 활용하면서 CNN + LSTM 등으로 확장하면 연기의 시간적 변화까지 분석할 수 있습니다.

### 추천 후속 연구 주제

**TMS 굴뚝 영상의 전이학습 기반 연기 탐지·분할 성능 고도화 및 시간적 변화 분석**

기존 YOLO11n과 U-Net을 기반으로 전이학습 실험을 수행하고, 이후 연속 영상의 시간적 특징을 분석하는 모델로 확장하는 방향을 권장합니다.

---

## 참고 자료

- Ultralytics YOLO11 문서: https://docs.ultralytics.com/models/yolo11/
- Ultralytics Train 문서: https://docs.ultralytics.com/modes/train/
- TensorFlow Transfer Learning 가이드: https://www.tensorflow.org/guide/keras/transfer_learning
- PyTorch Transfer Learning Tutorial: https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html
