# 국내 총 발전량 및 전원별 발전 비중 분석

> **📊 라이브 대시보드 바로가기**: [국내 총 발전량 및 전원별 발전 비중 대시보드 보기](https://hsc-class02.github.io/SC_kr_power_generation_stats/)

한국전력공사 **전력통계속보** 데이터를 활용하여 국내 총 발전량 변화 추이와 전원별(원자력, 석탄, LNG/가스, 신재생 등) 발전 비중을 분석하고 웹 대시보드로 시각화하는 프로젝트입니다.

## 데이터 출처
- **기관**: 한국전력공사 (KEPCO)
- **자료명**: 전력통계속보 (월간·연간)
- **주요 항목**: 국내 총 발전량(GWh), 전원별 발전량 및 발전 비중(%)

## 프로젝트 구조
```text
├── data/
│   ├── raw/          # 전력통계속보 원본 파일 (xlsx, csv)
│   └── processed/    # 전처리 완료 데이터 (발전량, 전원별 비중)
├── notebooks/        # 탐색적 데이터 분석(EDA) 및 시각화 노트북 (.ipynb)
├── src/
│   ├── preprocess.py # 데이터 정제 및 전원별 비중 계산 스크립트
│   └── visualize.py  # 총 발전량 추이 및 전원별 비중 차트 생성
├── outputs/
│   └── figures/      # 생성된 그래프 이미지 (.png)
├── index.html        # GitHub Pages 인터랙티브 웹 대시보드
├── .gitignore
├── requirements.txt
└── README.md
