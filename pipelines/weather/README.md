# 기상 데이터 (weather)

기상 관측 자료와 관측지점 정보를 탐색하고, 품질을 확인한 뒤 재현 가능한 데이터 처리 방법을 설계한다. 이 도메인은 Pandas와 NumPy를 활용한 데이터 엔지니어링 실습의 출발점이다.

## 원천 데이터와 출처

| 보유 자료 | 로컬 보관 경로 | 제공처 참고 |
| --- | --- | --- |
| 2023년, 2024년, 2025년 종관기상관측(ASOS) 자료 | `data/raw/asos/` | [기상청 기상자료개방포털 종관기상관측 파일셋](https://data.kma.go.kr/data/grnd/selectAsosList.do?pgmNo=36) |
| 관측지점 정보 (Station Metadata) | `data/raw/stations/` | [기상청 기상자료개방포털 관측지점정보](https://data.kma.go.kr/tmeta/stn/selectStnList.do) |

원천 파일을 추가할 때는 원본 파일명을 유지하고 실제 다운로드 출처와 자료 선택 조건을 확인한다.

## 현재 범위

이번 단계에서는 개발 환경과 데이터 보관 위치를 마련한다. 이후 학습용 Notebook에서 데이터 탐색(Data Exploration)과 프로파일링(Data Profiling)을 진행한다.

## 디렉터리 구성

```text
weather/
├── README.md
├── notebooks/    # 탐색 및 학습용 Notebook
├── docs/         # 데이터 특성 및 설계 기록
└── data/         # 로컬 데이터, Git 제외
    └── raw/
        ├── asos/
        └── stations/
```

## 처리 계획

1. 원천 파일의 형식과 구조를 확인하고, 결측값과 중복 등 데이터 품질을 점검한다.
2. 관측 자료와 지점 정보를 연결할 수 있는 기준을 확인하고, 데이터 모델과 변환 규칙을 설계한다.
3. 처리 전후의 품질을 검증한 뒤, 재사용 가능한 처리 코드와 파이프라인으로 전환한다.
