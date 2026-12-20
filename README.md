# MOSAIC

**Multimodal Operating System for Adaptive Intent and Care**

비침습 멀티모달 일상 신호와 장기 맥락을 연결하는 일상 동행형 Agentic AI 코어의 연구 및 설계 프로젝트입니다.

## 먼저 읽을 문서

- [시스템 설계 개요](proposal/system_design/system_overview.md) — 연구 목표 및 전체 구조
- [시스템 구조도](docs/diagrams/system_architecture.md) — 에이전트와 계층 연결
- [컨소시엄 개요](proposal/consortium/consortium_overview.md) — 참여 기관 역할 및 계획
- [전체 문서 맵](docs/README.md) — 문서별 읽기 순서

<br />

## 1. 프로젝트 소개

MOSAIC은 비침습 멀티모달 일상 신호로부터 상태표현과 의도 추정 지표를 생성하고, 장기 맥락 이해를 바탕으로 개입 정책을 수행하는 일상 동행형 Agentic AI 코어 프로젝트이다. 이 프로젝트는 특정 정서 지원 애플리케이션 하나를 만드는 것이 아니라, 직장인과 노년층처럼 서로 다른 생활환경에서 발생하는 이질적 입력을 공통 상태공간으로 연결하고, 복수 도메인에 확장 가능한 Agentic AI 운영체계를 설계하는 것을 목표로 한다.

상세 문서: [proposal/system_design/system_overview.md](proposal/system_design/system_overview.md)

## 왜 지금 필요한가

기존 지원 방식은 특정 시점의 상태를 스냅샷처럼 포착하는 데는 유용하지만, 일상 전체의 흐름을 이해하기에는 한계가 있다.
실제 개입은 단발성 점검보다 시간축 위에서 반복되는 패턴, 회복 속도, 도움 필요 시점을 파악할 수 있어야 효과적이다.
MOSAIC은 비침습 일상 신호를 기반으로 사용자의 상태를 흐름으로 이해하고, 그 위에서 개입 정책을 설계하는 구조를 지향한다.

## 2. 이 프로젝트가 푸는 문제

기존의 정서 및 심리 지원 방식은 설문, 면담, 상담 기록, 일회성 self-report에 크게 의존해 왔다. 이러한 방식은 특정 시점의 상태를 포착하는 데는 유용하지만, 사용자의 일상을 시간축 위의 흐름으로 이해하기에는 한계가 있다. MOSAIC은 원시 감정 데이터를 직접 수집하는 대신, 비침습적으로 수집 가능한 일상 신호를 상태표현과 의도 추정 지표로 변환하여 사용자의 삶을 점이 아니라 흐름으로 이해할 수 있는가라는 문제를 푼다.

상세 문서: [proposal/rfp_analysis/summary.md](proposal/rfp_analysis/summary.md)

## 3. 왜 AI 및 Agentic AI 중심 과제인가

이 과제의 핵심 병목은 상담 기법 자체보다 시스템 설계에 있다. 비침습 데이터 획득, 멀티모달 상태표현 학습, 장기 메모리, Planning and Reasoning, 멀티에이전트 오케스트레이션, Safety and Alignment가 모두 중심 기술요소이기 때문이다. 따라서 MOSAIC은 심리 서비스 과제가 아니라, 정서 및 심리 지원을 첫 번째 대표 응용도메인으로 삼는 Agentic AI 코어 기술 과제로 해석하는 것이 타당하다.

상세 문서: [proposal/consortium/consortium_overview.md](proposal/consortium/consortium_overview.md)

<br />

## 4. 시스템 설계 철학

- 비침습 우선: 원본 음성·비디오 상시 수집보다 이벤트, 상태, 상호작용 수준의 추상화된 신호를 중심으로 처리한다.
- 정서 직접 측정보다 개입 필요도 추정: 기분 자체보다 과부하, 회복 부족, 도움 필요 상태, 루틴 이탈 같은 신호를 추정한다.
- 입력 비종속 공통 상태표현: 직장인과 노년층처럼 입력 modality가 달라도 같은 상태공간으로 연결될 수 있어야 한다.
- 코어와 도메인 분리: 코어 엔진은 상태표현, 메모리, 계획, 안전을 담당하고 도메인별 개입정책은 분리한다.
- 점이 아니라 흐름: 스냅샷이 아니라 장기 시간축 위에서 사용자의 변화를 이해한다.

상세 문서: [proposal/system_design/system_overview.md](proposal/system_design/system_overview.md)

## 5. 상위 시스템 구조

- Core Agentic Engine: Sensing Agent, Proxy Extraction Agent, World State Agent, Memory Agent, Context Agent, Intention and Need Inference Agent, Planning Agent, Safety Agent, Interaction Agent
- Domain API Layer: 정서 및 심리 지원, 노인 복지 지원, 건강관리 지원, 가족 지원, 공공복지 연계
- Service Application Layer: 직장인 워크케어, 노년층 생활지원, 보호자 연계, 건강관리 대시보드, 공공서비스 연계형 응용

이 구조는 입력 신호를 직접 서비스별로 처리하는 대신, 코어 엔진을 통해 공통 상태표현과 개입 정책으로 연결하는 계층형 구조를 전제로 한다.

상세 문서: [proposal/system_design/system_overview.md](proposal/system_design/system_overview.md)

## 6. 1차 및 2차 도메인 전략

1차 도메인은 직장인이다. 스마트폰, 캘린더, 메일, 메신저, 스마트워치 등 기존 디지털 도구를 통해 비침습 데이터 획득 구조를 현실적으로 검증할 수 있기 때문이다. 2차 도메인은 노년층 생활지원 및 건강관리이며, WiFi 신호, 공간 센서, 이벤트 기반 카메라, 심박, 활동량 등 생활공간 중심 입력 구조를 통해 비접촉·저침습 상태추정을 수행한다. MOSAIC은 직장인 환경에서 학습한 상태표현과 의도 추정 지표를 노년층 환경으로 전이하는 구조를 목표로 한다.

상세 문서: [proposal/system_design/system_overview.md](proposal/system_design/system_overview.md)

<br />

## 7. 컨소시엄 구조

권장 컨소시엄은 AI 및 Agentic AI 팀이 중심이 되고, 정서 및 심리 전문기관은 도메인 정책과 개입 적절성 검토, 위험 기준 수립, Safety and Alignment 검증 계층으로 참여하는 구조이다. 즉, 과제 전체 리드는 심리 서비스 기관이 아니라 멀티모달 데이터 처리와 코어 엔진 설계를 수행할 수 있는 AI 중심 조직이 맡아야 한다.

상세 문서: [proposal/consortium/consortium_overview.md](proposal/consortium/consortium_overview.md)

## 8. 기관별 역할 요약

- 주관 AI업체: 과제 총괄 운영, 실증 운영, 제품화 및 사업화 총괄
- 엑소노바: Agentic AI 코어 구조 설계, 상태표현 및 의도 추정 지표 설계, 전이 구조 설계
- AI·ML 전문 대학연구소: 멀티모달 추론, 장기 메모리, Planning and Reasoning, 멀티에이전트 협업 구조, 성능평가
- 메인 병원 또는 임상 파트너: 정서 개입 프로토콜, 위험 신호 정의, 고위험군 기준, Safety and Alignment 검증
- 럭션: 개입 콘텐츠, intervention UX, 초기 사용자군 모집 및 파일럿 운영 지원
- 옴니CNS: 생체신호 기반 보조 상태 추론, 일부 실증군 객관 지표 확보, 보정 데이터 지원
- 실증 수요처: 직장인 사용자군 확보, 현장 검증, 도입 가능성 검토

| 기관 | 역할 | 현재 상태 |
|---|---|---|
| 주관 AI업체 | 과제 총괄, 실증 운영, 사업화 총괄 | 미정 |
| 엑소노바 | Agentic AI 코어 구조 설계, 전이 구조 설계 | 확정 |
| AI·ML 전문 대학연구소 | 멀티모달 추론, 장기 메모리, Planning and Reasoning | 미정 |
| 메인 병원 또는 임상 파트너 | 도메인 정책, 위험 기준, Safety and Alignment 검증 | 미정 |
| 럭션 | 개입 콘텐츠, intervention UX, 파일럿 지원 | 확정 |
| 옴니CNS | 생체신호 기반 보조 상태 추론, 보정 데이터 지원 | 확정 |
| 실증 수요처 | 사용자군 확보, 현장 검증 | 미정 |

현재 확정 파트너는 엑소노바, 럭션, 옴니CNS이며, 주관 AI업체, AI·ML 전문 대학연구소, 메인 병원 파트너, 실증 수요처는 추가 확보가 필요하다.

상세 문서: [proposal/consortium/role_matrix.md](proposal/consortium/role_matrix.md)

<br />

## 9. 핵심 다이어그램 바로가기

권장 첫 확인 다이어그램은 [system_architecture.md](docs/diagrams/system_architecture.md)이다.

- [시스템 구조도](docs/diagrams/system_architecture.md): 전체 시스템 계층과 에이전트 연결 구조
- [데이터 흐름도](docs/diagrams/data_flow.md): 원시 입력에서 상태표현과 개입 실행까지의 흐름
- [모듈 분해 연결도](docs/diagrams/module_decomposition.md): 코어 엔진을 모듈 단위로 나눈 연결 구조
- [인터랙션 다이어그램](docs/diagrams/interaction_sequence.md): 에이전트 간 상호작용 시퀀스
- [전이 구조도](docs/diagrams/transfer_architecture.md): 직장인 1차 도메인에서 노년층 2차 도메인으로의 전이 구조

상세 문서: [docs/diagrams/README.md](docs/diagrams/README.md)

## 10. 전체 문서 맵

- [프로젝트 문서 맵](docs/README.md): 전체 문서 구조와 읽기 순서 정리
- [다이어그램 인덱스](docs/diagrams/README.md): 다이어그램 문서별 목적과 읽기 순서
- [프로젝트 로그](docs/notes/project_log.md): 현재 핵심 판단, 컨소시엄 방향, 다음 작업 기록

이 저장소는 README에서 전체 방향을 이해한 뒤, proposal 문서에서 기획과 컨소시엄 구조를 보고, diagrams 문서에서 구조를 시각적으로 확인하는 흐름으로 읽는 것이 가장 효율적이다.

상세 문서: [docs/README.md](docs/README.md)

<br />

## 11. 다음 작업 우선순위

1. RFP 요구사항 상세 분해
2. 시스템 모듈별 입력·출력 정의
3. 기관별 역할표 상세화 및 후보 기관 매핑
4. 컨소시엄 제안용 1페이지 요약본 작성
5. README와 proposal 문서 간 링크 정리 보강
6. 초기 커밋 및 GitHub push

상세 문서: [docs/notes/project_log.md](docs/notes/project_log.md)

## 현재 상태

- 확정 파트너: 엑소노바, 럭션, 옴니CNS
- 미해결 핵심 파트너: 주관 AI업체, AI·ML 전문 대학연구소, 메인 병원 파트너, 실증 수요처
- 현재 단계: 초기 구조 수립 및 핵심 문서·핵심 다이어그램 정리 완료 단계
