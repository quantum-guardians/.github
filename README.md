# Quantum Guardians · MR2S

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![D-Wave Advantage](https://img.shields.io/badge/D--Wave-Advantage-52369D?style=flat-square)
![D-Wave Ocean SDK](https://img.shields.io/badge/D--Wave%20Ocean%20SDK-52369D?style=flat-square)
![NetworkX](https://img.shields.io/badge/NetworkX-375A7F?style=flat-square)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-245998?style=flat-square&logo=scipy&logoColor=white)

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Uvicorn](https://img.shields.io/badge/Uvicorn-32556E?style=flat-square)
![React 19](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-111111?style=flat-square&logo=threedotjs&logoColor=white)

![Matplotlib](https://img.shields.io/badge/Matplotlib-245573?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-206C91?style=flat-square&logo=pytest&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-D82C20?style=flat-square&logo=redis&logoColor=white)
![Amazon SQS](https://img.shields.io/badge/Amazon%20SQS-9B286B?style=flat-square)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-3F772C?style=flat-square)
![Boto3](https://img.shields.io/badge/Boto3-855316?style=flat-square)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GHCR](https://img.shields.io/badge/GHCR-24292F?style=flat-square&logo=github&logoColor=white)

**양자 어닐링을 활용한 보행로 방향 최적화 및 군중 흐름 시뮬레이션**

[시뮬레이션](https://mr2s.vercel.app/) · [핵심 설계](#핵심-설계) · [실험 결과](#실험-결과) · [배포 구조](#deployment) · [프로젝트 전체 코드와 실행 방법](https://github.com/quantum-guardians/capstone-2026) · [최종 보고서](https://github.com/quantum-guardians/capstone-2026/blob/main/docs/01.보고서/03.최종보고서.pdf) · [포스터](https://github.com/quantum-guardians/capstone-2026/blob/main/docs/02.포스터/포스터파일.pdf)

## 프로젝트 개요

**MR2S(Metropolitan Ring Road System)** — 교차로와 보행로를 입력하면 일방통행 방향을 제안하고 적용 전후의 이동 경로를 비교하는 시스템

### 핵심 특징

- **연결성 검사** — 모든 교차로 쌍 사이에 이동 경로가 있는지 확인
- **우회 거리 평가** — 일방통행 적용 전후의 최단 거리 비교
- **군중 시뮬레이션** — 출발지와 목적지를 고정하고 보행 방향에 따른 혼잡 구간 비교

## 시스템 아키텍처

![FastAPI에서 최적화 모듈로 전달한 도로망과 D-Wave API의 샘플링 요청 및 응답](profile/images/mr2s-system.svg)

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

![GHCR 이미지로 실행한 FastAPI 컨테이너가 양자 어닐링 요청을 D-Wave API에 전달하는 구조](profile/images/mr2s-deploy.svg)

- **[백엔드 워크플로](https://github.com/quantum-guardians/mr2s-backend/blob/HEAD/.github/workflows/docker-ci.yml)** — `main` 푸시 시 `ghcr.io/quantum-guardians/mr2s`에 `latest`와 커밋 SHA 태그 게시
- **배포 범위** — 컨테이너 기동은 별도 진행
- **로컬 빌드** — [백엔드 저장소](https://github.com/quantum-guardians/mr2s-backend)의 [Dockerfile](https://github.com/quantum-guardians/mr2s-backend/blob/HEAD/Dockerfile) 사용

```sh
docker build -t mr2s-api:local .
docker run --rm -p 127.0.0.1:8000:8000 mr2s-api:local
```

- **옵션과 인증 확인** — 다른 터미널에서 `curl http://127.0.0.1:8000/api/v2/solvers` 실행

### EC2 Spot 기반 분산 실험 설계

![Redis 또는 Amazon SQS의 작업을 각 EC2 Spot 인스턴스에 배치한 Docker 워커가 처리하고 결과를 S3에 저장하는 설계](profile/images/mr2s-batch.svg)

[작업 큐 선택](https://github.com/quantum-guardians/approach-analysis/blob/5e0c8279857abd4579a0697b869785246e6bd91e/src/commands/poster_batch/cli.py#L41-L63) · `--queue-backend redis`(기본값) 또는 `--queue-backend sqs`

- **컨테이너** — [작업 생성기](https://github.com/quantum-guardians/approach-analysis/blob/5e0c8279857abd4579a0697b869785246e6bd91e/Dockerfile.task-maker)와 [워커](https://github.com/quantum-guardians/approach-analysis/blob/5e0c8279857abd4579a0697b869785246e6bd91e/Dockerfile.worker)를 별도 이미지로 빌드
- **[Redis](https://github.com/quantum-guardians/approach-analysis/blob/5e0c8279857abd4579a0697b869785246e6bd91e/src/commands/poster_batch/queue.py#L51-L97)** — 처리 중 예외가 발생하면 시도 횟수 한도 내에서 Redis 큐에 다시 등록
- **[Amazon SQS](https://github.com/quantum-guardians/approach-analysis/blob/5e0c8279857abd4579a0697b869785246e6bd91e/src/commands/poster_batch/sqs.py#L55-L90)** — 처리 중 메시지 가시성 시간을 연장하고 S3 저장 후 메시지 삭제 · [구현 PR](https://github.com/quantum-guardians/approach-analysis/pull/44)
- **[결과 저장](https://github.com/quantum-guardians/approach-analysis/blob/5e0c8279857abd4579a0697b869785246e6bd91e/src/commands/poster_batch/tasks.py#L67-L78)** — 작업별로 S3에 JSON 저장 · [저장 및 재시도 테스트](https://github.com/quantum-guardians/approach-analysis/blob/595d81477e2bd1b7009ed12435cf994ce3cc407d/tests/test_poster_batch_cmd.py#L141-L212)

## 최적화 API

| 요청 | 기능 |
| --- | --- |
| `GET /api/v2/solvers` | 사용할 수 있는 알고리즘과 옵션, D-Wave 인증 필요 여부 조회 |
| `POST /api/v2/solvers/{solver_name}` | 선택한 알고리즘으로 입력 그래프의 통행 방향 계산 |

- [API 구현](https://github.com/quantum-guardians/capstone-2026/blob/044cabacf9c3b2268ee47072fe7820955c9a67a8/mr2s-backend/router/solver_v2_router.py#L28-L59) — 잘못된 옵션은 400, 미등록 알고리즘은 404, 실행 환경 미준비 시 503 반환

## 핵심 설계

![구역별 QUBO를 D-Wave API로 보내 Advantage QPU에서 방향 후보를 얻고 연결성과 우회 거리를 평가하는 과정](profile/images/mr2s-annealing.svg)

### 1. 도로망 분할과 경계 방향 고정

![왼쪽부터 전체 도로망, 인접한 면을 묶은 구역, 순환 방향을 정한 구역 경계](https://raw.githubusercontent.com/quantum-guardians/capstone-2026/044cabacf9c3b2268ee47072fe7820955c9a67a8/docs/figures/macro-face-partition.png)

- **제약** — 도로망 전체를 한 번에 처리하면 정점 200개부터 제한 시간 안에 양자 하드웨어 배치 실패
- **[구역 분할](https://github.com/quantum-guardians/mr2s-module/blob/9bbe6700369e14c5cc5f74347f5c4df452935ea9/mr2s_module/cycle/face_cluster_partition.py#L55-L128)** — 인접한 면을 묶어 구역을 나누고 구역별로 내부 보행로의 방향을 탐색
- **[경계 방향](https://github.com/quantum-guardians/mr2s-module/blob/9bbe6700369e14c5cc5f74347f5c4df452935ea9/mr2s_module/cycle/face_cluster_partition.py#L282-L314)** — 인접한 구역에 서로 반대인 순환 방향을 부여해 공유 경계의 통행 방향을 일치시킴
- **검증** — 정점 500개에서도 모든 구역을 D-Wave Advantage에 배치. 구역당 최대 4,391개 물리 큐비트 사용

### 2. 2-hop·3-hop 경로로 우회 거리 추정

![정점 50개, 간선 137개인 그래프에서 통행 방향 조합 500개의 최단 거리 합과 경로 길이별 도달 가능한 정점 쌍 수](https://raw.githubusercontent.com/quantum-guardians/capstone-2026/044cabacf9c3b2268ee47072fe7820955c9a67a8/docs/figures/nhop-apsp-correlation.png)

- **대리 목적 함수** — 모든 교차로 쌍의 최단 거리 합을 이차식으로 직접 표현하기 어려워 짧은 경로로 연결되는 쌍의 수를 탐색에 사용
- **관찰** — 정점 50개, 간선 137개인 도로망의 방향 조합 500개에서 짧은 경로로 연결된 쌍이 많을수록 최단 거리 합이 작아지는 경향
- **[QUBO 구성](https://github.com/quantum-guardians/mr2s-module/blob/9bbe6700369e14c5cc5f74347f5c4df452935ea9/mr2s_module/qubo/n_hop_poly_generator.py#L47-L98)** — 보행로 방향을 이진 변수로 두고 2-hop·3-hop 경로로 목적 함수 구성
- **[경로 길이 비교](https://github.com/quantum-guardians/capstone-2026/blob/044cabacf9c3b2268ee47072fe7820955c9a67a8/README.md#L189-L196)** — 도로망 200개에서 4-hop을 추가하면 변수 수와 계산 시간이 늘고, 네 가지 밀도 모두에서 3-hop 대비 우회 거리 비율이 개선되지 않음
- **[최종 평가](https://github.com/quantum-guardians/capstone-2026/blob/044cabacf9c3b2268ee47072fe7820955c9a67a8/mr2s-module/mr2s_module/evaluator/apsp_sum_ranker.py#L53-L56)** — 모든 교차로를 오갈 수 있는 후보 중 실제 최단 거리 비율(`stretch`)이 낮은 배치 선택

## 실험 결과

- **비교 대상** — 정점 100~500개인 도로망 15개에서 MR2S와 반복 지역 탐색(ILS) 비교
- **[샘플링](https://github.com/quantum-guardians/mr2s-module/blob/9bbe6700369e14c5cc5f74347f5c4df452935ea9/mr2s_module/qubo/qubo_solver.py#L120-L138)** — D-Wave Advantage에서 부분 그래프별로 100회 실행

![정점 500개에서 MR2S와 ILS의 평균 실행 시간은 각각 4,260초와 44,862초, 평균 최단 거리는 10.25와 9.52](profile/images/mr2s-results.svg)

- **정점 500개** — ILS 대비 MR2S 실행 시간 90.5% 감소, 평균 최단 거리 7.7% 증가
- **MR2S 실행 시간** — 하드웨어 배치 탐색 4,243초 · QUBO 풀이 16.9초

| 전체 도로망 평가 | MR2S | ILS |
| --- | ---: | ---: |
| 일방통행 적용 후 최단 거리 ÷ 적용 전 최단 거리 | 1.25~1.28 | 1.17~1.19 |
| 모든 교차로 사이를 오갈 수 있는 배치 | 14/15 | 15/15 |

[실험 데이터](https://github.com/quantum-guardians/approach-analysis/blob/595d81477e2bd1b7009ed12435cf994ce3cc407d/results/poster_results_v2/poster_results.json) · [실행 시간 집계 코드](https://github.com/quantum-guardians/approach-analysis/blob/595d81477e2bd1b7009ed12435cf994ce3cc407d/src/commands/poster_results/plotting.py#L208-L230) · [전체 기법별 실행 시간](https://raw.githubusercontent.com/quantum-guardians/capstone-2026/main/docs/figures/solver-runtime.png) · [우회 거리 비교](https://raw.githubusercontent.com/quantum-guardians/capstone-2026/main/docs/figures/stretch-by-solver.png)

## 실행 및 평가 자료

[시뮬레이션 페이지](https://mr2s.vercel.app/) · [통합 저장소의 설치 안내](https://github.com/quantum-guardians/capstone-2026#5-설치-및-실행-방법) · [실험 조건과 평가 방법](https://github.com/quantum-guardians/capstone-2026#45-실험-결과-및-평가)
