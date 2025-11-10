# Nudge: Empathetic Conversation Coach
---
## 프로젝트 개요
---
**Nudge**는 남녀 사이나 친구 사이처럼 타인과 대화가 어색하거나
흔히 ‘눈치가 없다’는 말을 듣는 사람들을 위해 만들어진 **공감형 대화 AI 코치**입니다.

이 모델은 사용자의 감정과 발화를 분석해
- 상대의 기분에 맞는 반응을 제안하고,
- 공감 표현 방법을 학습시키며,
- 더 자연스럽고 따뜻한 대화를 이끌어가는 법을 훈련시킵니다.

즉, Nudge는 **대화 습관을 부드럽게 변화시켜주는 ‘사회적 감정 코치’**를 목표로 합니다.

## 주요 기능
---
| 기능 | 설명 |
|------|------|
| 🧠 감정 인식 (Emotion Recognition) | KoBERT 기반으로 사용자의 발화 감정 상태를 분류합니다. |
| 💬 공감 응답 생성 (Empathetic Response Generation) | 감정 상황에 맞는 자연스러운 대화 반응을 생성합니다. |
| 🪞 대화 피드백 (Dialogue Feedback) | 사용자의 발화가 적절했는지 실시간 피드백을 제공합니다. |
| 💡 공감 노하우 추천 (Empathy Skill Suggestion) | 상황에 맞는 공감 표현법, 말투, 태도 팁을 제시합니다. |

## 데이터셋 정보
---
### 📘 데이터명
**AI Hub 심리상담 대화 데이터셋**

### 📍 출처
- [AI Hub 공식 페이지](https://www.aihub.or.kr/aihubdata/data/view.do?pageIndex=1&currMenu=115&topMenu=100&srchOptnCnd=OPTNCND001&searchKeyword=%EC%8B%AC%EB%A6%AC&srchDetailCnd=DETAILCND001&srchOrder=ORDER001&srchPagePer=20&aihubDataSe=data&dataSetSn=71305)
- 제공 기관: 한국지능정보사회진흥원(NIA)

### 📋 데이터 구성 요약
| 항목 | 설명 |
|------|------|
| 발화자 | 상담사 / 내담자 구분 |
| 발화 내용 | 실제 심리상담 대화 텍스트 |
| 감정 태그 | 행복, 불안, 분노, 슬픔 등 |
| 발화 의도 | 위로, 질문, 공감, 조언 등 |
| 주제 분류 | 우울, 대인관계, 진로, 자존감 등 |

## 프로젝트 구조
---
```bash
Nudge/
├── data/
│   ├── raw/                # 원본 AI Hub 데이터
│   ├── processed/          # 전처리된 텍스트 및 라벨 데이터
│   └── samples/            # 학습 샘플 예시
├── src/
│   ├── preprocessing.py    # 텍스트 정제 및 감정 라벨 매핑
│   ├── model.py            # 감정 인식 및 공감 응답 생성 모델 정의
│   ├── trainer.py          # 학습 및 검증 로직
│   └── inference.py        # 실시간 대화 테스트 스크립트
├── notebooks/
│   ├── EDA.ipynb           # 데이터 탐색 분석
│   ├── FineTuning.ipynb    # 감정 분류 모델 파인튜닝
│   └── ChatSim.ipynb       # 대화 시뮬레이션 실험
├── requirements.txt
└── README.md
```

## 기술 스택
---
- **언어:** Python 3.10+
- **프레임워크:** PyTorch / TensorFlow (선택)
- **모델:** KoBERT, KLUE-RoBERTa, GPT 기반 LLM
- **UI/시각화:** Streamlit, Gradio, Matplotlib
- **데이터 전처리:** pandas, scikit-learn, konlpy

## 실행 방법
---
### 1️⃣ 가상환경 설정
```bash
python -m venv venv
source venv/bin/activate    # (Windows: venv\Scripts\activate)
```

### 2️⃣ 라이브러리 설치
```bash
pip install -r requirements.txt
```

### 3️⃣ 데이터 다운로드
AI Hub에서 데이터셋을 다운로드 후 `data/raw/` 디렉토리에 압축 해제합니다.

### 4️⃣ 모델 학습
```bash
python src/trainer.py --epochs 5 --batch_size 16
```

### 5️⃣ 실시간 테스트
```bash
python src/inference.py
```

## 대화 흐름 예시
---
```mermaid
flowchart TD
    A[사용자 입력] --> B[감정 분석]
    B --> C[공감 응답 생성]
    C --> D[대화 피드백 및 공감 팁 추천]
    D --> E[사용자 학습 및 행동 개선]
```

## 향후 계획
---
- 감정 표현 다양화 및 미세 감정 분류
- 음성 감정 인식(Speech Emotion Recognition) 통합
- 사용자별 대화 패턴 학습 및 맞춤형 코칭
- 관계 유형별 시나리오 학습 (연인, 친구, 직장 등)
- 모바일 인터페이스 개발 (Gradio / Streamlit 기반)

## 라이선스
---
- 데이터셋: **AI Hub 사용 정책 준수**
- 코드: **MIT License**

## Reference
---
- [AI Hub. (2023). *공감형형 대화 데이터셋 (Dataset ID: 71305)*](https://www.aihub.or.kr/aihubdata/data/view.do?pageIndex=1&currMenu=115&topMenu=100&srchOptnCnd=OPTNCND001&searchKeyword=%EC%8B%AC%EB%A6%AC&srchDetailCnd=DETAILCND001&srchOrder=ORDER001&srchPagePer=20&aihubDataSe=data&dataSetSn=71305)
