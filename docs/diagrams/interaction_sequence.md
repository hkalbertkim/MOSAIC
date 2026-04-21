# MOSAIC 인터랙션 다이어그램

사용자 입력에서 개입 실행까지, MOSAIC 멀티에이전트가 협력하여 상태 해석, 의도 추정, 계획, 안전 검토, 도메인 API 호출을 수행하는 상호작용 구조이다.

```mermaid
sequenceDiagram
    participant User as 사용자
    participant Sense as Sensing Agent
    participant Proxy as Proxy Extraction Agent
    participant World as World State Agent
    participant Memory as Memory Agent
    participant Context as Context Agent
    participant Need as Intention and Need Inference Agent
    participant Plan as Planning Agent
    participant Safe as Safety Agent
    participant Action as Interaction Agent
    participant Domain as Domain API

    User->>Sense: 일상 입력 발생
    Sense->>Proxy: 이벤트 및 특징 전달
    Proxy->>World: 상태 추정 지표 및 의도 추정 지표 전달
    World->>Memory: 상태 이력 조회 및 갱신 요청
    World->>Context: 현재 환경 및 상황 해석 요청
    Memory-->>Need: 장기 맥락 반환
    Context-->>Need: 현재 장면 맥락 반환
    Need->>Plan: 현재 필요 상태 및 지원 가능 상태 전달
    Plan->>Safe: 개입 계획 검토 요청
    Safe-->>Plan: 허용 또는 제한 결과 반환
    Plan->>Action: 개입 실행 요청
    Action->>Domain: 도메인별 개입 정책 호출
    Domain-->>Action: 개입 메시지 또는 행동안 반환
    Action-->>User: 텍스트, 음성, 대시보드, 연계 알림 제공
    User-->>Memory: 반응 및 결과 피드백 누적
```
