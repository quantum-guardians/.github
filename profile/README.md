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

![편집기에서 입력한 도로망을 FastAPI가 최적화 모듈로 전달합니다. 방향 후보의 연결성과 우회 거리를 평가한 뒤 편집기와 Twin World에서 결과를 비교합니다.](images/mr2s-system.svg)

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

- **최적화 API** — 편집기에서 받은 도로망의 방향을 계산해 응답
- **비교 실험** — 그래프와 알고리즘별로 작업을 나눠 실행하고 결과 파일 저장

### 최적화 API 이미지 배포

![백엔드 main에 푸시하면 GitHub Actions가 Docker 이미지를 GHCR에 게시합니다. 실행할 버전을 선택해 FastAPI 컨테이너를 시작합니다.](images/mr2s-deploy.svg)

- **[백엔드 워크플로](https://github.com/quantum-guardians/mr2s-backend/blob/HEAD/.github/workflows/docker-ci.yml)** — `main` 푸시 시 `ghcr.io/quantum-guardians/mr2s`에 `latest`와 커밋 SHA 태그 게시
- **실행** — 게시한 이미지 중 사용할 버전을 선택해 별도로 실행
- **로컬 빌드** — [백엔드 저장소](https://github.com/quantum-guardians/mr2s-backend)의 [Dockerfile](https://github.com/quantum-guardians/mr2s-backend/blob/HEAD/Dockerfile) 사용

```sh
docker build -t mr2s-api:local .
docker run --rm -p 127.0.0.1:8000:8000 mr2s-api:local
```

- **옵션과 인증 확인** — 다른 터미널에서 `curl http://127.0.0.1:8000/api/v2/solvers` 실행

### 비교 실험용 컨테이너 구성

![작업 생성기가 Redis 큐에 실험을 등록하면 AWS Batch 워커가 결과를 JSON으로 S3에 저장합니다. 결과 파일을 모아 탐색 방법을 비교합니다.](images/mr2s-batch.svg)

- **공개 실행 구성** — [작업 생성기](https://github.com/quantum-guardians/capstone-2026/blob/main/approach-analysis/Dockerfile.task-maker)와 [워커](https://github.com/quantum-guardians/capstone-2026/blob/main/approach-analysis/Dockerfile.worker)를 별도 명령으로 실행. Redis 큐에서 작업을 가져와 S3에 결과 저장
- **실행 순서** — [배치 실행 안내](https://github.com/quantum-guardians/capstone-2026/blob/main/approach-analysis/README.md#L199-L286)에 따라 작업 등록, 워커 실행, 결과 수집
- **중단 대응** — 장기 실험의 중간 결과를 저장해 실패한 작업부터 재실행
- **별도 설계안** — SQS로 작업을 전달하고 수요에 따라 Spot 인스턴스의 워커 수를 조절하는 구조

## 최적화 API

| 요청 | 기능 |
| --- | --- |
| `GET /api/v2/solvers` | 사용할 수 있는 알고리즘과 옵션, D-Wave 인증 필요 여부 조회 |
| `POST /api/v2/solvers/{solver_name}` | 선택한 알고리즘으로 입력 그래프의 통행 방향 계산 |

- [API 구현](https://github.com/quantum-guardians/capstone-2026/blob/044cabacf9c3b2268ee47072fe7820955c9a67a8/mr2s-backend/router/solver_v2_router.py#L28-L59) — 잘못된 옵션은 400, 미등록 알고리즘은 404, 실행 환경 미준비 시 503 반환

## 방향을 정할 때 고려한 두 가지 문제

### 1. 가까운 목적지까지 갈 수 없는 경우

- **문제** — 일방통행 전환 후 특정 교차로에 들어가거나 빠져나갈 경로가 사라질 수 있음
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
- **실행 시간** — 정점 500개 그래프의 평균

| 비교 항목 | MR2S | ILS |
| --- | ---: | ---: |
| 정점 500개에서 평균 실행 시간 | 4,260초 | 44,862초 |
| 일방통행 적용 후 최단 거리 ÷ 적용 전 최단 거리 | 1.25~1.28 | 1.17~1.19 |
| 모든 교차로 사이를 오갈 수 있는 배치 | 14/15 | 15/15 |

- **비교 결과** — MR2S는 실행 시간, ILS는 우회 거리에서 우세
- **시간 분석** — MR2S의 4,260초 중 4,243초를 양자 하드웨어 배치에 사용
- **측정 범위** — 경로와 계산 시간 비교. 실제 행사장의 사고 감소 효과는 미측정

<details>
<summary>그래프 크기별 실행 시간과 우회 거리 비교</summary>

![기법별 평균 실행 시간](https://raw.githubusercontent.com/quantum-guardians/capstone-2026/main/docs/figures/solver-runtime.png)

![기법별 평균 거리 비율](https://raw.githubusercontent.com/quantum-guardians/capstone-2026/main/docs/figures/stretch-by-solver.png)

</details>

## 시작하기

1. [시뮬레이션 페이지](https://mr2s.vercel.app/)에서 보행로와 이동 방향 확인
2. 로컬 실행 시 [통합 저장소의 설치 안내](https://github.com/quantum-guardians/capstone-2026#5-설치-및-실행-방법) 참고
3. [실험 조건과 평가 방법](https://github.com/quantum-guardians/capstone-2026#45-실험-결과-및-평가)에서 결과 비교
