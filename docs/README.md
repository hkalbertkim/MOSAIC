# MOSAIC 프로젝트 문서 맵

이 문서는 MOSAIC 프로젝트의 핵심 문서 구조를 한눈에 이해할 수 있도록 정리한 인덱스이다.  
팀원, 공동연구자, 컨소시엄 참여기관이 프로젝트의 현재 상태와 문서 위치를 빠르게 파악하는 것을 목표로 한다.

---

## 1. 가장 먼저 읽을 문서

### 1.1 README.md
프로젝트의 전체 목적, 문제 재정의, 시스템 설계 철학, 상위 구조, 1차 및 2차 도메인 전략을 설명하는 최상위 문서

### 1.2 proposal/rfp_analysis/summary.md
RFP의 핵심 요구사항과 현재 해석을 요약한 문서

### 1.3 proposal/system_design/system_overview.md
MOSAIC의 시스템 개요, 문제 재정의, 설계 철학, 상위 구조, 도메인 구조를 정리한 문서

### 1.4 proposal/consortium/consortium_overview.md
왜 AI 및 Agentic AI 팀이 중심이 되어야 하는지, 그리고 권장 컨소시엄 구조가 무엇인지 정리한 문서

---

## 2. 다이어그램 문서

### 2.1 docs/diagrams/README.md
다이어그램 전체 인덱스

### 2.2 docs/diagrams/system_architecture.md
MOSAIC의 전체 시스템 구조도

### 2.3 docs/diagrams/data_flow.md
원시 입력에서 상태표현과 개입정책으로 이어지는 데이터 흐름도

### 2.4 docs/diagrams/module_decomposition.md
코어 엔진을 모듈 단위로 분해한 연결도

### 2.5 docs/diagrams/interaction_sequence.md
에이전트 간 상호작용 시퀀스 다이어그램

### 2.6 docs/diagrams/transfer_architecture.md
직장인 1차 / 노년층 2차 도메인 전이 구조도

---

## 3. 프로젝트 로그 및 작업 기록

### 3.1 docs/notes/project_log.md
현재 핵심 판단, 컨소시엄 방향, 다음 작업을 기록하는 프로젝트 로그

---

## 4. 현재 문서 읽기 권장 순서

1. README.md
2. proposal/rfp_analysis/summary.md
3. proposal/system_design/system_overview.md
4. proposal/consortium/consortium_overview.md
5. docs/diagrams/README.md
6. docs/notes/project_log.md

---

## 5. 현재 문서 구조의 핵심 메시지

- MOSAIC은 정서 앱이 아니라 Agentic AI 코어 엔진 프로젝트이다.
- 핵심 병목은 비침습 일상 데이터 획득과 상태표현 생성이다.
- 정서 및 심리 지원은 첫 번째 대표 응용도메인이다.
- 직장인을 1차 도메인으로, 노년층 생활지원 및 건강관리를 2차 전이 도메인으로 설정한다.
- 컨소시엄은 AI 및 Agentic AI 팀이 중심이 되고, 정서 및 심리 전문기관은 도메인 정책 및 안전성 검증 계층으로 참여한다.

---

## 6. 다음 작업 우선순위

1. RFP 요구사항 상세 분해
2. 시스템 모듈별 입력·출력 정의
3. 기관별 역할표 상세화
4. 컨소시엄 제안용 1페이지 요약본 작성
5. README와 proposal 문서 간 링크 정리
6. 초기 커밋 및 GitHub push
