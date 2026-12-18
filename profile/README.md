# Quantum Guardians · MR2S

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![D-Wave Advantage](https://img.shields.io/badge/D--Wave-Advantage-52369D?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-111111?style=flat-square&logo=threedotjs&logoColor=white)

**Quantum Guardians** — 행사장 보행자의 이동 방향과 혼잡도를 연구하는 팀

[시뮬레이션](https://mr2s.vercel.app/) · [배포 구조](#deployment) · [프로젝트 전체 코드와 실행 방법](https://github.com/quantum-guardians/capstone-2026) · [최종 보고서](https://github.com/quantum-guardians/capstone-2026/blob/main/docs/01.보고서/03.최종보고서.pdf) · [포스터](https://github.com/quantum-guardians/capstone-2026/blob/main/docs/02.포스터/포스터파일.pdf)

## 프로젝트 개요

**MR2S(Metropolitan Ring Road System)** — 교차로와 보행로를 입력하면 일방통행 방향을 제안하고 적용 전후의 이동 경로를 비교하는 시스템

### 핵심 특징

- **연결성 검사** — 모든 교차로 쌍 사이에 이동 경로가 있는지 확인
- **우회 거리 평가** — 일방통행 적용 전후의 최단 거리 비교
- **군중 시뮬레이션** — 출발지와 목적지를 고정하고 보행 방향에 따른 혼잡 구간 비교

## 시스템 아키텍처

![FastAPI에서 최적화 모듈로 전달한 도로망과 D-Wave API의 샘플링 요청 및 응답](images/mr2s-system.svg)

- **[어닐링 방식](https://github.com/quantum-guardians/mr2s-module/blob/9bbe6700369e14c5cc5f74347f5c4df452935ea9/mr2s_module/qubo/qubo_solver.py#L65-L91)** — 모의 어닐링은 로컬에서 실행하고 양자 어닐링은 D-Wave API 호출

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

### 최적화 API 이미지 배포

![GHCR 이미지로 실행한 FastAPI 컨테이너가 양자 어닐링 요청을 D-Wave API에 전달하는 구조](images/mr2s-deploy.svg)

- **[백엔드 워크플로](https://github.com/quantum-guardians/mr2s-backend/blob/HEAD/.github/workflows/docker-ci.yml)** — `main` 푸시 시 `ghcr.io/quantum-guardians/mr2s`에 `latest`와 커밋 SHA 태그 게시
- **배포 범위** — 컨테이너 기동은 별도 진행
- **로컬 빌드** — [백엔드 저장소](https://github.com/quantum-guardians/mr2s-backend)의 [Dockerfile](https://github.com/quantum-guardians/mr2s-backend/blob/HEAD/Dockerfile) 사용

```sh
docker build -t mr2s-api:local .
docker run --rm -p 127.0.0.1:8000:8000 mr2s-api:local
```

- **옵션과 인증 확인** — 다른 터미널에서 `curl http://127.0.0.1:8000/api/v2/solvers` 실행

### 비교 실험 분산 실행 설계

![Redis 작업 큐와 Docker 워커, S3 결과 집계 코드의 구성](images/mr2s-batch.svg)

- **컨테이너** — [작업 생성기](https://github.com/quantum-guardians/capstone-2026/blob/main/approach-analysis/Dockerfile.task-maker)와 [워커](https://github.com/quantum-guardians/capstone-2026/blob/main/approach-analysis/Dockerfile.worker)를 별도 이미지로 빌드
- **[작업 재시도](https://github.com/quantum-guardians/approach-analysis/blob/595d81477e2bd1b7009ed12435cf994ce3cc407d/src/commands/poster_batch/queue.py#L51-L97)** — 처리 중 예외가 발생하면 시도 횟수 한도 내에서 Redis 큐에 다시 등록
- **[결과 저장](https://github.com/quantum-guardians/approach-analysis/blob/595d81477e2bd1b7009ed12435cf994ce3cc407d/src/commands/poster_batch/tasks.py#L67-L78)** — 작업별로 S3에 JSON 저장 · [저장 및 재시도 테스트](https://github.com/quantum-guardians/approach-analysis/blob/595d81477e2bd1b7009ed12435cf994ce3cc407d/tests/test_poster_batch_cmd.py#L141-L212)
- **실험 적용 범위** — [AWS Batch 워커 실행 구성](https://github.com/quantum-guardians/capstone-2026/blob/main/approach-analysis/README.md#L199-L286)과 SQS·EC2 Spot 설계안은 실제 비교 실험에 사용하지 않음

## 최적화 API

| 요청 | 기능 |
| --- | --- |
| `GET /api/v2/solvers` | 사용할 수 있는 알고리즘과 옵션, D-Wave 인증 필요 여부 조회 |
| `POST /api/v2/solvers/{solver_name}` | 선택한 알고리즘으로 입력 그래프의 통행 방향 계산 |

- [API 구현](https://github.com/quantum-guardians/capstone-2026/blob/044cabacf9c3b2268ee47072fe7820955c9a67a8/mr2s-backend/router/solver_v2_router.py#L28-L59) — 잘못된 옵션은 400, 미등록 알고리즘은 404, 실행 환경 미준비 시 503 반환

## 방향을 정할 때 고려한 두 가지 문제

### 1. 가까운 목적지까지 갈 수 없는 경우

- **연결성** — 기본 `stretch` 평가에서 도달할 수 없는 교차로 쌍이 있으면 무한대 점수 부여
- **후보 선택** — 모든 교차로가 연결된 후보 중 우회 거리 비율이 낮은 방향 우선

```python
if not nx.is_strongly_connected(directed):
    return float("inf")
if self.method == "stretch":
    return self._stretch(solution, directed_lengths, vertices)
```

[방향 배치 평가 · apsp_sum_ranker.py L53–56](https://github.com/quantum-guardians/capstone-2026/blob/044cabacf9c3b2268ee47072fe7820955c9a67a8/mr2s-module/mr2s_module/evaluator/apsp_sum_ranker.py#L53-L56)

### 2. 큰 도로망을 양자 하드웨어에 배치하기 어려운 경우

- **목표** — 모든 정점 쌍의 최단 거리 합(APSP) 최소화
- **대리목적 함수** — 각 보행로의 방향을 이진 변수로 표현. [2-hop·3-hop 경로로 연결되는 정점 쌍](https://github.com/quantum-guardians/mr2s-module/blob/9bbe6700369e14c5cc5f74347f5c4df452935ea9/mr2s_module/qubo/n_hop_poly_generator.py#L47-L98)을 활용해 QUBO 구성
- **가설 검증** — 정점 50개, 간선 137개인 그래프에서 강연결 방향 배정 500개 비교. 짧은 경로로 연결되는 쌍이 많을수록 최단 거리 합이 작아지는 경향 확인
- **최종 평가** — 탐색에 사용한 근삿값과 별도로 실제 최단 거리와 연결성 확인
- **분할 전** — 정점 200개부터 제한 시간 안에 양자 하드웨어 배치 실패
- **분할 후** — 구역 경계를 순환하도록 고정하고 내부를 나눠 정점 500개에서도 모든 부분 그래프 배치

## 실험 결과

- **실험 조건** — 졸업과제 보고서의 정점 100~500개 그래프 15개. D-Wave Advantage를 사용한 MR2S와 반복 지역 탐색(ILS) 비교

| 비교 항목 | MR2S | ILS |
| --- | ---: | ---: |
| 정점 500개에서 평균 실행 시간 | 4,260초 | 44,862초 |
| 일방통행 적용 후 최단 거리 ÷ 적용 전 최단 거리 | 1.25~1.28 | 1.17~1.19 |
| 모든 교차로 사이를 오갈 수 있는 배치 | 14/15 | 15/15 |

- **양자 하드웨어 배치 시간** — 정점 500개에서 4,243초(전체의 99.6%)

<details>
<summary>그래프 크기별 실행 시간과 우회 거리 비교</summary>

![기법별 평균 실행 시간](https://raw.githubusercontent.com/quantum-guardians/capstone-2026/main/docs/figures/solver-runtime.png)

![기법별 평균 거리 비율](https://raw.githubusercontent.com/quantum-guardians/capstone-2026/main/docs/figures/stretch-by-solver.png)

</details>

## 실행 및 평가 자료

[시뮬레이션 페이지](https://mr2s.vercel.app/) · [통합 저장소의 설치 안내](https://github.com/quantum-guardians/capstone-2026#5-설치-및-실행-방법) · [실험 조건과 평가 방법](https://github.com/quantum-guardians/capstone-2026#45-실험-결과-및-평가)
