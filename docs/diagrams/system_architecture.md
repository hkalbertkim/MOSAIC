# MOSAIC 시스템 구조도

MOSAIC의 상위 시스템 구조를 나타낸다. 직장인 및 노년층 환경에서 이질적 입력을 수집하고, 공통 상태표현과 의도 추정 지표를 생성하여 개입 정책을 수행하는 전체 구조이다.

```mermaid
flowchart TB
    U["사용자 계층"]
    U1["직장인 사용자"]
    U2["노년층 사용자"]

    I["입력 계층"]
    I1["직장인 입력 (스마트폰, 캘린더, 메일, 메신저, 체크인, 워치)"]
    I2["노년층 입력 (WiFi 시그널, 공간 센서, 이벤트 카메라, 심박, 활동량)"]

    C["MOSAIC Core Agentic Engine"]

    S["Sensing Agent"]
    P["Proxy Extraction Agent"]
    W["World State Agent"]
    M["Memory Agent"]
    X["Context Agent"]
    N["Intention and Need Inference Agent"]
    R["Planning Agent"]
    F["Safety Agent"]
    A["Interaction Agent"]

    D["Domain API Layer"]
    D1["정서 및 심리 지원 API"]
    D2["노인 복지 지원 API"]
    D3["건강관리 지원 API"]
    D4["가족 지원 API"]

    O["Service Application Layer"]
    O1["직장인 워크케어"]
    O2["노년층 생활지원"]
    O3["보호자 연계"]
    O4["건강관리 대시보드"]

    U --> U1
    U --> U2

    U1 --> I1
    U2 --> I2

    I --> I1
    I --> I2

    I1 --> S
    I2 --> S

    S --> P
    P --> W
    W --> M
    W --> X
    M --> N
    X --> N
    N --> R
    R --> F
    F --> A

    C --> S
    C --> P
    C --> W
    C --> M
    C --> X
    C --> N
    C --> R
    C --> F
    C --> A

    A --> D
    D --> D1
    D --> D2
    D --> D3
    D --> D4

    D1 --> O1
    D2 --> O2
    D2 --> O3
    D3 --> O4
    D4 --> O3

    A --> U
```
