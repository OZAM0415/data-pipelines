# data-pipelines

여러 원천 데이터를 탐색하고, 정제·변환 방법을 설계하며, 데이터 모델링과 검증을 거쳐 자동화된 파이프라인을 개발하는 프로젝트다. 현재는 기상 데이터(`weather`)를 대상으로 Pandas와 NumPy를 활용한 데이터 엔지니어링을 학습하기 위한 환경을 구성한다.

## 저장소 구조

하나의 저장소(Monorepo)에서 데이터 도메인별로 작업을 관리한다. 각 도메인에 원천 데이터, 실습 Notebook, 설계 문서를 두고, 처리 코드와 테스트는 필요해질 때 같은 도메인에 추가한다. Python 의존성은 저장소 최상위의 `pyproject.toml`에서 공통 관리한다.

- `pipelines/weather/`는 첫 번째 데이터 도메인이다. 2023~2025년 종관기상관측(ASOS) 자료와 관측지점 정보를 다룰 예정이다. [기상 데이터 도메인 안내](pipelines/weather/README.md)

## 기술 스택

| 용도 | 도구 |
| --- | --- |
| 개발 환경과 의존성 관리 | Python 3.14, venv, pip |
| 데이터 처리 | Pandas, NumPy, PyArrow |
| 실습과 시각화 | JupyterLab, ipykernel, Matplotlib |
| 테스트 | pytest |

## 데이터 처리 개발 흐름

원천 데이터 발굴(Source Discovery) → 데이터 탐색(Data Exploration) → 데이터 프로파일링(Data Profiling) → 데이터 모델링(Data Modeling) → 변환(Transformation) → 검증(Validation) → 파이프라인 구현(Pipeline Implementation) → 자동화(Automation)

## 개발 환경 실행

Python 3.14가 설치된 상태에서 저장소 최상위에서 다음 명령을 실행한다. `pip install --group dev`는 `.venv`에 기본 의존성(`base`)과 개발·학습 의존성(`dev`)을 함께 설치한다.

```sh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --group dev
python3 -c 'import pandas, numpy; print(pandas.__version__, numpy.__version__)'
python3 -m jupyterlab
```

JupyterLab에서 `pipelines/weather/notebooks/`를 열어 실습한다.

`requirement.txt`에는 macOS arm64와 Python 3.14.7 환경에 설치된 패키지 버전을 기록했다. 같은 환경에서 해당 버전으로 설치하려면 활성화된 가상환경에서 `python3 -m pip install -r requirement.txt`를 실행한다.

## 원천 데이터 관리

원천 파일은 도메인의 `data/raw/` 아래에 원래 파일명과 내용 그대로 보관한다. 처리 결과는 같은 도메인의 `data/` 아래에 원천 파일과 구분해 저장한다. 모든 도메인의 `data/`는 Git에서 제외하고, Notebook·설계 문서·처리 코드·테스트는 Git으로 관리한다.

## 확장 방향

기상 데이터를 시작으로 교통, 공간, 환경 등 도메인을 추가하고, 이후 PySpark와 Hadoop HDFS 기반의 분산 데이터 처리로 확장할 예정이다.
