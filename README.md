# Blister Pack Vision Inspection AI

## 1. 프로젝트 개요

의약품 블리스터 포장에서 약품의 유무를 자동으로 판별하기 위한 딥러닝 기반 객체탐지 프로젝트입니다.

YOLO26n 모델을 활용하여 약품이 있는 영역(Pill)과 약품이 없는 영역(Empty)을 탐지합니다.

## 2. 프로젝트 목표

- 블리스터 포장 이미지 데이터 수집 및 라벨링
- Pill / Empty 객체탐지 데이터셋 구축
- YOLO 기반 딥러닝 모델 학습
- 학습 모델의 성능 검증
- 신규 이미지에 대한 자동 객체탐지 구현

## 3. 개발 환경

| 항목 | 사용 기술 |
|---|---|
| OS | Windows 11 |
| Language | Python 3.10 |
| AI Framework | PyTorch |
| Object Detection | YOLO26n |
| AI Library | Ultralytics |
| Image Processing | OpenCV |
| Data Labeling | Label Studio |

## 4. 데이터셋 구성

- 전체 라벨링 이미지: 39장
- 학습 데이터(Train): 31장
- 검증 데이터(Validation): 8장
- 객체 클래스: 2개
  - Class 0: Empty
  - Class 1: Pill
- Bounding Box 기반 객체 라벨링
- 총 객체 라벨: 453개

## 5. 모델 학습 설정

| 항목 | 설정 |
|---|---|
| Model | YOLO26n |
| Epochs | 50 |
| Image Size | 640 |
| Batch Size | 4 |
| Training Images | 31 |
| Validation Images | 8 |

## 6. 모델 검증 결과

| Metric | Result |
|---|---:|
| Precision | 0.991 |
| Recall | 1.000 |
| mAP50 | 1.000 |
| mAP50-95 | 0.490 |

※ 검증 이미지 8장 기준의 초기 실험 결과입니다. 데이터 규모가 작아 실제 제품 검사 성능을 보장하지 않습니다.

### Training Results

![Training Results](results/training_results.svg)

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.svg)

## 7. 신규 이미지 자동 탐지 결과

학습 및 검증에 사용하지 않은 별도 블리스터 이미지에 대해 AI 추론을 수행했습니다.

![AI Prediction](results/prediction_test01.jpg)

**탐지 결과**

- Empty: 8개
- Pill: 2개
- Total: 10개
- Inference Time: 약 99.5ms (CPU)

### Validation Prediction

![Validation Prediction](results/validation_prediction.jpg)

### Validation Ground Truth

![Validation Labels](results/validation_labels.jpg)

## 8. 실행 방법

### 모델 학습

```powershell
yolo detect train model=yolo26n.pt data=dataset/data.yaml epochs=50 imgsz=640 batch=4
```

### 신규 이미지 추론

```powershell
yolo detect predict model=runs/detect/train/weights/best.pt source=test_images save=True conf=0.25
```

### 학습 모델 위치

```text
runs/detect/train/weights/best.pt
```

## 9. 프로젝트 수행 내용 및 성과

- Label Studio를 이용한 객체 데이터 라벨링 수행
- YOLO 학습 데이터셋 구성 및 전처리
- PyTorch 기반 딥러닝 학습 환경 구축
- YOLO26n 객체탐지 모델 학습 및 성능 평가
- 신규 이미지 대상 Pill / Empty 자동 탐지 구현
- 탐지 결과 Bounding Box 시각화 확인

데이터 준비부터 모델 학습, 검증, 신규 이미지 추론까지 AI 객체탐지 개발의 전체 과정을 수행했습니다.

## 10. 향후 개선 방향

- 학습 이미지 데이터 확대
- 다양한 조명 및 촬영 각도에 대한 학습
- 객체탐지 정확도 및 위치 정밀도 개선
- 실제 생산라인 검사 환경 적용 검토