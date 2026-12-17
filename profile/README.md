# Quantum Guardians · MR2S

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![D-Wave Advantage](https://img.shields.io/badge/D--Wave-Advantage-52369D?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-111111?style=flat-square&logo=threedotjs&logoColor=white)

**Quantum Guardians**는 사람이 많이 모이는 행사장에서 보행자들이 서로 마주치는 구간을 줄이고, 목적지까지 이동할 수 있는 동선을 연구하는 팀입니다.

[시뮬레이션](https://mr2s.vercel.app/) · [배포 구조](#deployment) · [프로젝트 전체 코드와 실행 방법](https://github.com/quantum-guardians/capstone-2026) · [최종 보고서](https://github.com/quantum-guardians/capstone-2026/blob/main/docs/01.보고서/03.최종보고서.pdf) · [포스터](https://github.com/quantum-guardians/capstone-2026/blob/main/docs/02.포스터/포스터파일.pdf)

## 프로젝트 개요

**MR2S(Metropolitan Ring Road System)**는 교차로와 보행로를 지도에 그리면 각 보행로의 일방통행 방향을 제안하고, 적용 전후의 이동 경로를 비교하는 시스템입니다.

### 핵심 특징

- **연결성 검사** — 어느 교차로에서 출발해도 다른 모든 교차로에 갈 수 있는지 확인합니다.
- **우회 거리 평가** — 보행로에 방향을 부여하기 전과 후의 최단 경로를 비교합니다.
- **군중 시뮬레이션** — 같은 출발지와 목적지 조건에서 이동 방향에 따라 혼잡 구간이 어떻게 달라지는지 살펴봅니다.

## 시스템 아키텍처

```mermaid
flowchart LR
    A["보행로 편집기"] -->|교차로와 보행로| B["FastAPI 서버"]
    B --> C["그래프 분할"]
    C --> D["QUBO 구성과 방향 탐색"]
    D --> E["연결성과 우회 거리 평가"]
    E -->|방향을 정한 도로망| A
    E -->|시뮬레이션 입력| F["Twin World"]
```

## 기술 스택과 저장소

| 영역 | 저장소 | 역할 |
| --- | --- | --- |
| 웹 편집기 | [mr2s-frontend](https://github.com/quantum-guardians/mr2s-frontend) | React와 TypeScript로 도로망 입력과 결과 시각화 |
| API | [mr2s-backend](https://github.com/quantum-guardians/mr2s-backend) | FastAPI로 그래프 입력을 받아 최적화 요청 처리 |
| 최적화 | [mr2s-module](https://github.com/quantum-guardians/mr2s-module) | Python으로 그래프 분할, QUBO 생성, 후보 평가 |
| 비교 실험 | [approach-analysis](https://github.com/quantum-guardians/approach-analysis) | 탐색 방법별 실행 시간과 경로 길이 분석 |
| 시뮬레이션 | [Twin World](https://github.com/quantum-guardians/capstone-2026/tree/main/twin-world) · [2D 모형](https://github.com/quantum-guardians/capstone-2026/tree/main/simulation-react) · [Unity 모형](https://github.com/quantum-guardians/simulation) | 보행자 이동과 혼잡도 비교 |
| 연구 자료 | [documents](https://github.com/quantum-guardians/documents) · [전체 프로젝트](https://github.com/quantum-guardians/capstone-2026) | 논문, 포스터, 졸업과제 보고서와 통합 실행 환경 |

<a id="deployment"></a>

## 배포 아키텍처

웹 편집기에서 호출하는 최적화 API와 여러 그래프를 반복 계산하는 비교 실험은 실행 방식이 다릅니다.<br>
API 서버는 요청을 받아 결과를 반환하고, 실험용 컨테이너는 작업을 나눠 결과 파일을 남깁니다.

### 최적화 API 이미지 배포

```mermaid
flowchart LR
    A["mr2s-backend · main"] --> B["GitHub Actions"]
    B -->|Docker 빌드| C["GHCR · mr2s"]
    C -->|이미지 선택 후 실행| D["FastAPI · 8000"]
    E["웹 편집기"] -->|도로망과 알고리즘| D
    D -->|최적화 결과| E
```

[백엔드 워크플로](https://github.com/quantum-guardians/mr2s-backend/blob/HEAD/.github/workflows/docker-ci.yml)는 `main`에 푸시하면 `ghcr.io/quantum-guardians/mr2s`에 `latest`와 커밋 SHA 태그를 게시합니다.<br>
이 워크플로는 이미지 게시까지 담당합니다.

[백엔드 저장소](https://github.com/quantum-guardians/mr2s-backend)의 [Dockerfile](https://github.com/quantum-guardians/mr2s-backend/blob/HEAD/Dockerfile)을 사용해 로컬에서 API를 확인할 수 있습니다.

```sh
docker build -t mr2s-api:local .
docker run --rm -p 127.0.0.1:8000:8000 mr2s-api:local
```

다른 터미널에서 `curl http://127.0.0.1:8000/api/v2/solvers`를 실행하면 알고리즘별 옵션과 인증 필요 여부를 확인할 수 있습니다.

### 비교 실험용 컨테이너 구성

```mermaid
flowchart LR
    T["실험 작업 생성기"] --> Q[("Redis 작업 큐")]
    Q --> W["AWS Batch 워커"]
    W -->|JSON 결과 저장| S[("Amazon S3")]
    S --> V["결과 집계와 시각화"]
```

[작업 생성기](https://github.com/quantum-guardians/capstone-2026/blob/main/approach-analysis/Dockerfile.task-maker)와 [워커](https://github.com/quantum-guardians/capstone-2026/blob/main/approach-analysis/Dockerfile.worker)는 각각 다른 진입 명령을 사용합니다.<br>
[배치 실행 안내](https://github.com/quantum-guardians/capstone-2026/blob/main/approach-analysis/README.md#L199-L286)에 작업 등록, 워커 실행, 결과 수집 방법이 정리돼 있습니다.<br>
아래 실험 수치는 졸업과제 보고서에서 인용했습니다.

## 최적화 API

| 요청 | 기능 |
| --- | --- |
| `GET /api/v2/solvers` | 사용할 수 있는 알고리즘과 옵션, D-Wave 인증 필요 여부 조회 |
| `POST /api/v2/solvers/{solver_name}` | 선택한 알고리즘으로 입력 그래프의 통행 방향 계산 |

[API 구현](https://github.com/quantum-guardians/capstone-2026/blob/044cabacf9c3b2268ee47072fe7820955c9a67a8/mr2s-backend/router/solver_v2_router.py#L28-L59)에서 잘못된 옵션은 400, 등록되지 않은 알고리즘은 404, 실행 환경이 준비되지 않은 경우는 503으로 구분합니다.

## 방향을 정할 때 고려한 두 가지 문제

### 1. 가까운 목적지까지 갈 수 없는 경우

일방통행을 적용하면 일부 교차로에서 빠져나갈 수 없거나 특정 목적지에 들어갈 수 없는 경로가 생깁니다.<br>
기본 평가 방식인 `stretch`는 모든 교차로 쌍이 서로 연결되지 않은 후보에 무한대 점수를 부여합니다.<br>
연결된 후보끼리는 우회 거리 비율이 낮은 쪽을 우선합니다.

```python
if not nx.is_strongly_connected(directed):
    return float("inf")
if self.method == "stretch":
    return self._stretch(solution, directed_lengths, vertices)
```

[방향 배치 평가 · apsp_sum_ranker.py L53–56](https://github.com/quantum-guardians/capstone-2026/blob/044cabacf9c3b2268ee47072fe7820955c9a67a8/mr2s-module/mr2s_module/evaluator/apsp_sum_ranker.py#L53-L56)

### 2. 큰 도로망을 양자 하드웨어에 배치하기 어려운 경우

각 보행로의 방향을 이진 변수로 두고, 교차로에 들어오고 나가는 흐름과 짧은 경로로 연결되는 교차로 쌍을 이차식(QUBO)으로 표현합니다.<br>
도로망이 커지면 변수 간 관계를 실제 양자 하드웨어에 배치하는 작업이 어려워집니다.

실험에서는 그래프를 나누지 않았을 때 정점 200개부터 정해진 시간 안에 배치를 찾지 못했습니다.<br>
큰 구역의 경계를 순환하도록 고정하고 내부를 나눠 풀자 정점 500개에서도 모든 부분 그래프를 배치할 수 있었습니다.

## 실험 결과

정점 100~500개의 그래프 15개에서 D-Wave Advantage를 사용한 MR2S와 반복 지역 탐색(ILS)을 비교했습니다.<br>
실행 시간은 정점 500개에서 측정한 평균입니다.

| 비교 항목 | MR2S | ILS |
| --- | ---: | ---: |
| 정점 500개에서 평균 실행 시간 | 4,260초 | 44,862초 |
| 일방통행 적용 후 최단 거리 ÷ 적용 전 최단 거리 | 1.25~1.28 | 1.17~1.19 |
| 모든 교차로 사이를 오갈 수 있는 배치 | 14/15 | 15/15 |

**MR2S는 탐색 시간이 짧았고, ILS는 우회 거리가 짧았습니다.** MR2S의 4,260초 가운데 4,243초는 양자 하드웨어에 문제를 배치하는 데 들었습니다.<br>
이 비교는 도로망의 경로와 계산 시간에 관한 결과이며 실제 행사장의 사고 감소 효과는 측정하지 않았습니다.

<details>
<summary>그래프 크기별 실행 시간과 우회 거리 비교</summary>

![기법별 평균 실행 시간](https://raw.githubusercontent.com/quantum-guardians/capstone-2026/main/docs/figures/solver-runtime.png)

![기법별 평균 거리 비율](https://raw.githubusercontent.com/quantum-guardians/capstone-2026/main/docs/figures/stretch-by-solver.png)

</details>

## 시작하기

1. [시뮬레이션 페이지](https://mr2s.vercel.app/)에서 보행로와 이동 방향을 살펴봅니다.
2. 로컬에서 실행하려면 [통합 저장소의 설치 안내](https://github.com/quantum-guardians/capstone-2026#5-설치-및-실행-방법)를 확인합니다.
3. [실험 조건과 평가 방법](https://github.com/quantum-guardians/capstone-2026#45-실험-결과-및-평가)에서 각 방법의 결과를 비교합니다.
