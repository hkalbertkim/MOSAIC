# MOSAIC 다이어그램 인덱스

이 디렉토리는 MOSAIC의 상위 시스템 구조, 데이터 흐름, 에이전트 상호작용, 모듈 분해 구조, 도메인 전이 구조를 정리한 Mermaid 다이어그램 문서 모음이다.

## 1. 문서 목록

- system_architecture.md  
  MOSAIC의 전체 시스템 구조도  
  직장인 및 노년층 환경에서 이질적 입력을 수집하고, 공통 상태표현과 의도 추정 지표를 생성하여 개입 정책을 수행하는 상위 구조를 설명한다.

- data_flow.md  
  MOSAIC의 데이터 흐름도  
  원시 입력 데이터를 직접 저장·해석하지 않고, 이벤트·상태·의도 추정 지표로 변환한 뒤 개입 전략을 수행하는 데이터 흐름을 설명한다.

- interaction_sequence.md  
  MOSAIC의 인터랙션 다이어그램  
  사용자 입력에서 개입 실행까지, 멀티에이전트가 협력하여 상태 해석, 의도 추정, 계획, 안전 검토, 도메인 API 호출을 수행하는 상호작용 구조를 설명한다.

- module_decomposition.md  
  MOSAIC의 모듈 분해 연결도  
  입력 계층, 추상화 계층, 추론 및 기억 계층, 안전 및 실행 계층으로 나눈 코어 모듈 구조를 설명한다.

- transfer_architecture.md  
  MOSAIC의 직장인 1차 / 노년층 2차 전이 구조도  
  입력 modality가 달라도 공통 상태공간과 개입 정책 엔진을 공유하는 도메인 전이 구조를 설명한다.

## 2. 읽는 순서

1. system_architecture.md
2. data_flow.md
3. module_decomposition.md
4. interaction_sequence.md
5. transfer_architecture.md

## 3. 활용 목적

- 팀 내부 기술 토론
- 컨소시엄 참여기관 설명
- 제안서용 구조 정리
- 시스템 설계 철학 문서화
- 후속 README 및 proposal 문서 연계
