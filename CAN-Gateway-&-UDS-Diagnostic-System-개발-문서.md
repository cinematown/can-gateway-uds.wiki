문서 상태: 초안  
작성 기준: 2026-05-01  
대상 프로젝트: `can-gateway-uds`  
대상 하드웨어: STM32F429ZI 기반 Board A/B/C/D/E, VW Golf 6 PQ35 계기판, CAN 500 kbps

## 1. 문서 목적

이 문서는 CAN Gateway & UDS Diagnostic System을 V-Model 흐름에 맞춰 요구사항, 기본설계, 상세설계, 검증 전략, 테스트 케이스로 정리한 GitHub Wiki용 문서이다.

## 2. V-Model 적용 범위

```mermaid
flowchart LR
    R["요구사항 정의<br/>시스템/기능/비기능 요구사항"] --> B["기본설계<br/>보드 구성, CAN 버스, 데이터 흐름"]
    B --> D["상세설계<br/>모듈 API, CAN payload, UDS, Task"]
    D --> I["구현<br/>Board A/B/C/D/E firmware, common BSP"]
    I --> UT["단위 테스트<br/>인코더, 패킹, UDS, 판단 로직"]
    UT --> IT["통합 테스트<br/>CAN1/CAN2, Gateway, UDS 연동"]
    IT --> ST["시스템 테스트<br/>실계기판, 전체 시나리오"]
    ST --> AT["인수 테스트<br/>데모 요구사항 충족 확인"]

    R -.검증.-> AT
    B -.검증.-> ST
    D -.검증.-> IT
    I -.검증.-> UT
```

| V-Model 단계 | 본 프로젝트 산출물 | 검증 활동 |
|---|---|---|
| 요구사항 정의 | 시스템 요구사항, 기능 요구사항, 비기능 요구사항 | 요구사항 리뷰, 추적성 확인 |
| 기본설계 | 보드별 책임, CAN1/CAN2 분리, 시스템 데이터 흐름 | 아키텍처 리뷰, 인터페이스 리뷰 |
| 상세설계 | 모듈 API, CAN ID/payload, UDS DID/NRC, FreeRTOS Task | 상세설계 리뷰, 정적 분석, 단위 테스트 설계 |
| 구현 | STM32 펌웨어, 공통 CAN/UART/CLI, DBC 변환 도구 | 빌드, 정적 분석, 코드 리뷰 |
| 단위 테스트 | 패킹/언패킹, ADAS 판단, UDS 응답 생성 | Host 테스트, loopback 테스트 |
| 통합 테스트 | Board A/B/C/D/E CAN 연동 | CAN monitor, UART log, bus traffic 확인 |
| 시스템 테스트 | 계기판 바늘/경고등/UDS CLI 전체 시나리오 | HIL 테스트, 실계기판 데모 |
| 인수 테스트 | 교육용 데모 성공 기준 | 최종 시연 체크리스트 |

## 3. 시스템 개요

본 프로젝트는 5개의 STM32 보드와 VW Golf 6 PQ35 계기판을 CAN으로 연결해 차량 ECU 네트워크를 교육용으로 모사한다.

| 구성품 | 역할 | 주요 입출력 |
|---|---|---|
| Board A Engine ECU | 스로틀/브레이크 입력 기반 엔진 시뮬레이션 | CAN1 `0x100` EngineData |
| Board B Central Gateway | CAN1/CAN2 중계, 계기판 메시지 변환, ADAS 경고, UDS 서버 | CAN1 RX, CAN2 TX/RX |
| Board C UDS Client | UART CLI 기반 진단 요청 송신 및 응답 표시 | UDS `0x714/0x77E`, CLI |
| Board D Body/BCM | 도어, 방향지시등, 하이빔, 안개등 상태 생성 | CAN1 `0x390` Body |
| Board E Safety/ADAS | 거리, 차선, 급제동, 센서고장 기반 위험 판단 | CAN1 `0x3A0` ADAS_Status |
| VW Golf 6 Cluster | RPM, Speed, Body, Warning 표시 | CAN2 cluster frames |

```mermaid
flowchart LR
    A["Board A<br/>Engine ECU"] -->|CAN1 0x100| B["Board B<br/>Central Gateway"]
    D["Board D<br/>Body/BCM"] -->|CAN1 0x390| B
    E["Board E<br/>Safety/ADAS"] -->|CAN1 0x3A0| B
    B -->|CAN2 0x280/0x1A0/0x390/0x480| K["VW Golf 6 Cluster"]
    C["Board C<br/>UDS Client"] -->|CAN2 0x714 or 0x7E0| B
    B -->|CAN2 0x77E or 0x7E8| C
```

## 4. 요구사항 정의

### 4.1 시스템 요구사항

| ID | 요구사항 | 우선순위 | 검증 방법 |
|---|---|---:|---|
| SYS-REQ-001 | 시스템은 Board A/B/C/D/E와 VW 계기판으로 구성되어야 한다. | 필수 | 설계 리뷰, 시스템 테스트 |
| SYS-REQ-002 | CAN1은 Powertrain/Body/Safety 버스, CAN2는 Diagnostic/Cluster 버스로 분리해야 한다. | 필수 | 설계 리뷰, 통합 테스트 |
| SYS-REQ-003 | CAN1과 CAN2는 500 kbps 기준으로 동작해야 한다. | 필수 | 정적 설정 리뷰, CAN analyzer |
| SYS-REQ-004 | Board B Gateway는 CAN1 메시지를 수신해 필요한 정보만 CAN2로 전달하거나 변환해야 한다. | 필수 | 통합 테스트 |
| SYS-REQ-005 | 실계기판에는 프로젝트 내부 ADAS `0x3A0` 프레임을 기본 포워딩하지 않아야 한다. | 필수 | 코드 리뷰, CAN2 모니터 |
| SYS-REQ-006 | 각 보드는 UART CLI 또는 UART log를 통해 디버깅 가능한 상태를 제공해야 한다. | 권장 | 통합 테스트 |

### 4.2 기능 요구사항

| ID | 기능 요구사항 | 관련 보드 | 검증 방법 |
|---|---|---|---|
| FR-ENG-001 | Board A는 throttle/brake 입력을 기반으로 RPM, speed, coolant를 계산해야 한다. | A | 단위/통합 테스트 |
| FR-ENG-002 | Board A는 `0x100` EngineData를 50 ms 주기로 CAN1에 송신해야 한다. | A | CAN monitor |
| FR-ENG-003 | `0x100` payload는 RPM, Speed, Coolant, IGN bit, alive counter를 포함해야 한다. | A/B/D/E | 단위 테스트, 코드 리뷰 |
| FR-BCM-001 | Board D는 IGN ON 수신 전에는 Body 상태 송신을 억제해야 한다. | D | 통합 테스트 |
| FR-BCM-002 | Board D는 도어/방향지시등/하이빔/안개등 입력을 Golf 6 `0x390 mGate_Komf_1`로 패킹해야 한다. | D | 단위/통합 테스트 |
| FR-ADAS-001 | Board E는 전방/후방 거리, 차선 이탈, 급제동, 센서 고장을 판단해야 한다. | E | 단위/통합 테스트 |
| FR-ADAS-002 | Board E는 `0x3A0 ADAS_Status`를 100 ms 주기로 CAN1에 송신해야 한다. | E | CAN monitor |
| FR-GW-001 | Board B는 Board A `0x100`을 VW 계기판용 `0x280 Motor_1`, `0x1A0 Bremse_1`로 변환해야 한다. | B | 통합/시스템 테스트 |
| FR-GW-002 | Board B는 Board D `0x390`을 CAN2로 포워딩하고 최근 값은 100 ms 주기로 재송신해야 한다. | B/D | 통합 테스트 |
| FR-GW-003 | Board B는 Board E `0x3A0`의 `risk_level >= 2` 또는 fault 상태를 `0x480 mMotor_5` warning bit로 변환해야 한다. | B/E | 통합/시스템 테스트 |
| FR-GW-004 | Board B는 ADAS 상태가 500 ms 이상 갱신되지 않으면 경고 상태를 비활성화해야 한다. | B | 단위/통합 테스트 |
| FR-UDS-001 | Board C는 UART CLI로 `read adas`, `read front`, `read rear`, `read fault`, `clear dtc` 명령을 제공해야 한다. | C | 통합 테스트 |
| FR-UDS-002 | Board B는 SID `0x22` ReadDataByIdentifier 요청에 ADAS DID 응답을 제공해야 한다. | B/C | 통합 테스트 |
| FR-UDS-003 | Board B는 SID `0x14` ClearDiagnosticInformation 요청 시 latched DTC를 clear해야 한다. | B/C | 통합 테스트 |
| FR-UDS-004 | 지원하지 않는 SID 또는 DID는 ISO-TP Single Frame Negative Response로 응답해야 한다. | B/C | 단위/통합 테스트 |

### 4.3 비기능 요구사항

| ID | 비기능 요구사항 | 목표 기준 | 검증 방법 |
|---|---|---|---|
| NFR-TIM-001 | EngineData 송신 주기 | 50 ms, 허용 오차 ±20% | CAN analyzer |
| NFR-TIM-002 | Body/ADAS/Warning 송신 주기 | 100 ms, 허용 오차 ±20% | CAN analyzer |
| NFR-TIM-003 | UDS 단일 프레임 응답 시간 | 요청 후 300 ms 이내 | UDS CLI log |
| NFR-REL-001 | CAN TX mailbox full 상황에서 오류 카운터를 증가시키고 시스템을 멈추지 않아야 한다. | `canTxBusyCount`, `canTxErrorCount` 확인 | fault injection |
| NFR-REL-002 | 입력 메시지 timeout 시 계기판 출력은 안전한 값으로 내려가야 한다. | RPM/Speed 0, warning off | 통합 테스트 |
| NFR-MNT-001 | CAN ID, DID, payload index는 공통 헤더로 관리해야 한다. | `protocol_ids.h` 사용 | 코드 리뷰 |
| NFR-MNT-002 | DBC 기반 신호는 문서와 코드 인코딩이 일치해야 한다. | bit/scale 매칭 | 정적 리뷰 |
| NFR-TST-001 | 핵심 로직은 하드웨어 없이 검토 가능한 단위 테스트 대상이어야 한다. | encoder/decoder 분리 | 설계 리뷰 |

## 5. 인터페이스 요구사항

### 5.1 CAN 네트워크

| 버스 | 속도 | 연결 대상 | 목적 |
|---|---:|---|---|
| CAN1 | 500 kbps | Board A, Board B CAN1, Board D, Board E | Powertrain/Body/Safety 내부 버스 |
| CAN2 | 500 kbps | Board B CAN2, Board C, VW 계기판 | Diagnostic/Cluster 버스 |

주의: 여기서 CAN1/CAN2는 시스템 네트워크 도메인 이름이다. Board C 펌웨어는 MCU의 CAN1 peripheral을 사용하지만, 물리 배선상으로는 Board B의 CAN2 Diagnostic/Cluster 버스에 연결된다.

### 5.2 CAN ID 및 Payload

| CAN ID | DLC | 송신 | 수신 | 주기 | 설명 |
|---:|---:|---|---|---:|---|
| `0x100` | 8 | Board A | Board B/D/E | 50 ms | 프로젝트 EngineData |
| `0x390` | 8 | Board D | Board B, 계기판 via Gateway | 100 ms | Golf 6 `mGate_Komf_1` |
| `0x3A0` | 8 | Board E | Board B | 100 ms | 프로젝트 내부 `ADAS_Status` |
| `0x280` | 8 | Board B | 계기판 | 50 ms | Golf 6 `Motor_1`, RPM |
| `0x1A0` | 8 | Board B | 계기판 | 500 ms 현재 구현 | Golf 6 `Bremse_1`, Speed |
| `0x480` | 8 | Board B | 계기판 | 100 ms while recent | Golf 6 `mMotor_5`, warning |
| `0x714` | 8 | Board C | Board B | 이벤트 | UDS request |
| `0x77E` | 8 | Board B | Board C | 이벤트 | UDS response |
| `0x7E0` | 8 | Board C/Tester | Board B | 이벤트 | OBD 표준 request 후보 |
| `0x7E8` | 8 | Board B | Board C/Tester | 이벤트 | OBD 표준 response 후보 |

### 5.3 UDS DID

| DID | 이름 | 응답 길이 | 설명 |
|---:|---|---:|---|
| `0xF410` | ADAS Status | 4 | flags, risk, front cm, rear cm |
| `0xF411` | Front Distance | 2 | 전방 거리 cm, big-endian |
| `0xF412` | Rear Distance | 2 | 후방 거리 cm, big-endian |
| `0xF413` | ADAS Fault Bitmap | 2 | active fault, latched DTC |

## 6. 기본설계

### 6.1 보드별 책임

| 보드 | 책임 | 주요 모듈 |
|---|---|---|
| Board A | 엔진 상태 생성, `0x100` 송신, CLI/GUI 제어 | `MyApp/engine_sim.c`, `adc_driver.c`, `cli_cmd.c` |
| Board B | Gateway, VW cluster 변환, ADAS warning, UDS server, CAN logger | `gateway_tasks.c`, `gateway_engine_bridge.c`, `gateway_body_bridge.c`, `gateway_safety_bridge.c`, `gateway_uds_server.c` |
| Board C | UDS client, ISO-TP Single/Multi Frame 수신, UART CLI | `board_c_uds/uds_client.c`, `cli_cmd.c` |
| Board D | Body 입력 수집, Golf 6 body frame 패킹, IGN 수신 | `bcm_input.c`, `bcm_signal.c`, `bcm_can.c` |
| Board E | ADAS 입력 수집, 위험 판단, ADAS status 패킹 | `adas_input.c`, `adas_main.c`, `adas_signal.c`, `adas_can.c` |
| Common | CAN/UART/CLI 공통 BSP, 공통 protocol 정의 | `common/can_bsp.c`, `common/uart.c`, `common/cli.c`, `common/protocol_ids.h` |

### 6.2 데이터 흐름

#### Engine to Cluster

1. Board A가 ADC 또는 UART/GUI 입력으로 throttle/brake를 갱신한다.
2. Board A가 RPM/speed/coolant/IGN/alive를 `0x100`에 담아 CAN1에 송신한다.
3. Board B `GatewayEngineBridge_OnRx()`가 `0x100`을 저장한다.
4. Board B `GatewayEngineBridge_Task10ms()`가 최신 입력을 기반으로 CAN2 `0x280`, `0x1A0`을 주기 송신한다.
5. VW 계기판이 RPM/Speed 바늘을 표시한다.

#### Body to Cluster

1. Board D가 `0x100 byte5 bit0` 또는 Golf 6 Klemme 15 메시지로 IGN ON을 판단한다.
2. Board D가 GPIO 입력을 읽고 `0x390 mGate_Komf_1`을 CAN1에 송신한다.
3. Board B `GatewayBodyBridge_OnRx()`가 `0x390`을 저장하고 CAN2로 즉시 포워딩한다.
4. 최근 `0x390` 상태는 500 ms timeout 전까지 100 ms 주기로 CAN2에 재송신된다.

#### ADAS to Warning and UDS

1. Board E가 거리/차선/급제동/센서고장 입력과 Board A speed를 기반으로 위험 상태를 판단한다.
2. Board E가 `0x3A0 ADAS_Status`를 CAN1에 송신한다.
3. Board B `GatewaySafetyBridge_OnRx()`가 최신 ADAS 상태와 latched DTC를 저장한다.
4. 위험 또는 fault 상태면 Board B가 CAN2 `0x480 mMotor_5` warning bit를 송신한다.
5. Board C가 UDS CLI로 ADAS DID를 조회하면 Board B `GatewayUdsServer_OnRx()`가 `0x77E`로 응답한다.

### 6.3 FreeRTOS Task 기본 구조

| 보드 | Task | 기능 | 주기/이벤트 |
|---|---|---|---|
| A | DefaultTask | UART CLI, 초기화 | loop |
| A | EngSimTask | 엔진 모델 갱신 및 CAN TX | 50 ms 기준 |
| B | StartDefaultTask | UART CLI, Gateway 초기화 | loop |
| B | GatewayTask | CAN RX queue 처리 | event |
| B | ClusterTask | Engine/Body/Safety bridge 주기 송신 | 10 ms tick |
| B | LoggerTask | Gateway 상태 UART log | 1000 ms |
| C | DefaultTask | CLI, UDS 응답 polling | loop |
| D | BcmInputTask | GPIO polling | 20 ms |
| D | BcmIgnRxTask | CAN RX 기반 IGN 갱신 | event |
| D | Body task | `0x390` 송신 | 100 ms |
| E | ADAS task | 입력 polling, 판단, `0x3A0` 송신 | 20/100 ms |

## 7. 상세설계

### 7.1 Common CAN BSP

파일: `common/can_bsp.c`, `common/can_bsp.h`

| 항목 | 설계 내용 |
|---|---|
| 초기화 | `CAN_BSP_Init()`에서 RX queue 생성, CAN filter 설정, CAN start, RX interrupt 활성화 |
| 송신 | `CAN_BSP_Send()`는 CAN1, `CAN_BSP_SendTo()`는 지정 CAN handle로 송신 |
| 수신 | HAL RX FIFO0 callback에서 `CAN_RxMessage_t`를 queue에 push |
| Gateway dual CAN | `BOARD_B_GATEWAY` 빌드 정의 시 CAN1/CAN2 모두 활성화 |
| UDS filter | `BOARD_C_UDS` 빌드 정의 시 `0x77E` 응답 필터 설정 |
| 진단 카운터 | `can1TxCount`, `can1RxCount`, `can2TxCount`, `can2RxCount`, `canTxBusyCount`, `canTxErrorCount` |

주요 제약:

- 표준 11-bit CAN ID만 사용한다.
- DLC는 최대 8바이트로 제한한다.
- mailbox free level이 0이면 `HAL_BUSY`를 반환하고 busy count를 증가시킨다.

### 7.2 Board A Engine 상세설계

| 항목 | 설계 내용 |
|---|---|
| 입력 | PA0 throttle ADC, PA3 brake ADC, UART CLI/GUI |
| 출력 | CAN1 `0x100`, UART monitor line |
| 프레임 | RPM uint16 LE, Speed uint16 LE, Coolant uint8, Status byte |
| 상태 byte | bit0 IGN ON, bit1-7 alive counter |
| 운용 모드 | `mode adc`, `mode uart`, `pedal`, `stop`, `status`, `monitor` |

`0x100` payload:

| Byte | Field | Type |
|---:|---|---|
| 0-1 | RPM | uint16 little-endian |
| 2-3 | Speed | uint16 little-endian |
| 4 | Coolant | uint8 |
| 5 bit0 | IGN ON | bit |
| 5 bit1-7 | Alive counter | 7-bit |
| 6-7 | Reserved | uint8 |

### 7.3 Board B Gateway 상세설계

#### Gateway Task

파일: `firmware/board_b_gateway/app/gateway_tasks.c`

- CAN RX queue에서 모든 수신 메시지를 pop한다.
- `CanCliMonitor_LogRx()`로 수신 로그를 남긴다.
- Engine/Body/Safety/UDS bridge에 동일 RX 메시지를 전달한다.
- `0x100` 수신 시 legacy forwarding으로 원본 `0x100`도 CAN2에 송신한다.
- RPM 5000 이상이면 warning 상태를 set하고, 4500 미만이면 clear한다.

#### Engine Bridge

파일: `gateway_engine_bridge.c`

| 입력 | 처리 | 출력 |
|---|---|---|
| CAN1 `0x100` | RPM/speed/coolant/IGN/alive 저장 | CAN2 `0x280`, `0x1A0` |

인코딩:

- `0x280 Motor_1`: `raw = rpm * 4`, start bit 16, length 16, little-endian
- `0x1A0 Bremse_1`: `raw = speed_kmh * 100`, start bit 17, length 15, little-endian
- IGN OFF 또는 input timeout 1000 ms 초과 시 RPM/Speed는 0으로 송신한다.
- `0x1A0` byte7 하위 4bit alive counter를 0-15 순환 증가시킨다.

현재 주기:

- `0x280`: 50 ms
- `0x1A0`: 500 ms

#### Body Bridge

파일: `gateway_body_bridge.c`

| 입력 | 처리 | 출력 |
|---|---|---|
| CAN1 `0x390` | payload 저장, timeout 관리 | CAN2 `0x390` |

설계 기준:

- `0x390` 수신 직후 CAN2로 즉시 포워딩한다.
- 최근 상태가 500 ms 이내이면 100 ms 주기로 재송신한다.
- timeout 이후에는 재송신을 중단한다.

#### Safety Bridge

파일: `gateway_safety_bridge.c`

| 입력 | 처리 | 출력 |
|---|---|---|
| CAN1 `0x3A0` | ADAS diagnostic 상태 저장, latched DTC 갱신 | CAN2 `0x480` |

warning 조건:

- ADAS status가 500 ms 이내에 갱신되었고,
- `risk_level >= 2` 또는 sensor fault 또는 active fault가 존재해야 한다.

`0x480 mMotor_5` mapping:

| Signal | Bit | 조건 |
|---|---:|---|
| `MO5_HLeuchte` | 40 | warning active |
| `MO5_Heissl` | 12 | `risk_level >= 3` |
| `MO5_TDE_Lampe` | 44 | sensor fault 또는 active fault |
| `MO5_Motortext3` | 54 | sensor fault 또는 active fault |

#### UDS Server

파일: `gateway_uds_server.c`

| SID | 서비스 | 처리 |
|---:|---|---|
| `0x22` | ReadDataByIdentifier | ADAS DID 응답 |
| `0x14` | ClearDiagnosticInformation | latched DTC clear |
| 기타 | Unsupported | NRC `0x11` |

Negative Response:

| NRC | 의미 | 조건 |
|---:|---|---|
| `0x11` | Service Not Supported | 지원하지 않는 SID |
| `0x13` | Incorrect Message Length | PCI length 부족 |
| `0x31` | Request Out Of Range | 지원하지 않는 DID |

### 7.4 Board C UDS Client 상세설계

파일: `firmware/board_c_uds/board_c_uds/uds_client.c`

| 항목 | 설계 내용 |
|---|---|
| 기본 request ID | `0x714` |
| 기본 response ID | `0x77E` |
| CLI 명령 | `read vin`, `read adas`, `read front`, `read rear`, `read fault`, `clear dtc` 등 |
| Single Frame | PCI type `0x0`, 길이 검증 후 payload decode |
| First Frame | 총 길이 파싱 후 Flow Control CTS 자동 송신 |
| Consecutive Frame | sequence number 검증 후 payload assemble |
| 출력 | raw payload, DID value, ASCII 가능 시 문자열 |

### 7.5 Board D Body/BCM 상세설계

| 항목 | 설계 내용 |
|---|---|
| 입력 | PE2-PE5 door, PE6 left turn, PF6 right turn, PF7 high beam, PF8 fog |
| IGN 수신 | `0x100 byte5 bit0`, `0x570/0x572 byte0 bit1` |
| 출력 | CAN1 `0x390 mGate_Komf_1`, 100 ms |
| 패킹 | `bcm_signal.c`에서 Golf 6 DBC bit mapping 사용 |

### 7.6 Board E Safety/ADAS 상세설계

| 항목 | 설계 내용 |
|---|---|
| 입력 | PA0 front distance ADC, PA3 rear distance ADC, PE6 lane, PF6 harsh brake, PF7 sensor fault |
| 거리 변환 | ADC 0-4095를 5-250 cm로 변환 |
| 출력 | CAN1 `0x3A0 ADAS_Status`, 100 ms |
| speed 참조 | Board A `0x100` speed |

판단 규칙:

| 조건 | 결과 |
|---|---|
| speed >= 40 km/h and front <= 30 cm | front collision, risk 3 |
| speed >= 20 km/h and front <= 50 cm | front collision, risk 2 |
| lane button active | lane departure, risk 2 |
| harsh brake button active and speed >= 30 km/h | harsh brake, risk 2 |
| rear <= 25 cm | rear obstacle, risk 1 |
| sensor fault button active | sensor fault, fault bitmap, risk 2 |

`0x3A0` payload:

| Byte | Field |
|---:|---|
| 0 | flags |
| 1 | risk level |
| 2 | front distance cm |
| 3 | rear distance cm |
| 4 | active fault bitmap |
| 5 | speed km/h |
| 6 | input bitmap |
| 7 | alive counter |

## 8. 정적 테스트 전략

정적 테스트는 코드를 실행하지 않고 결함을 찾는 활동이다. 이 프로젝트에서는 임베디드 보드 통합 비용이 크기 때문에 정적 검증을 먼저 통과한 변경만 실보드 테스트로 넘긴다.

### 8.1 정적 테스트 항목

| 분류 | 활동 | 대상 | 합격 기준 |
|---|---|---|---|
| 요구사항 리뷰 | 요구사항 ID, 우선순위, 검증 방법 누락 확인 | 본 문서 | 모든 필수 요구사항에 테스트 ID 존재 |
| 설계 리뷰 | CAN ID 충돌, 버스 경계, timeout, task 주기 확인 | 기본/상세설계 | CAN1 내부 프레임이 CAN2 실계기판 프레임과 충돌하지 않음 |
| 인터페이스 리뷰 | `protocol_ids.h`, `docs/can_db.md`, 코드 상수 일치 확인 | 공통 헤더/문서 | ID, DLC, byte index 일치 |
| DBC 리뷰 | Golf 6 DBC bit start/scale/offset 확인 | `docs/Golf_6_PQ35.dbc`, encoder | RPM/Speed/Body/Warning bit mapping 일치 |
| 코드 리뷰 | NULL check, DLC check, timeout, counter overflow 확인 | `common/`, `firmware/` | 방어 코드 존재, magic number는 공통화 |
| 빌드 검증 | 각 보드 CMake Debug 빌드 | Board A/B/C/D/E | warning/error 없이 빌드 |
| 정적 분석 | clang-tidy/cppcheck 또는 STM32CubeIDE analyzer | 사용자 작성 C 코드 | critical/high issue 0건 |
| 문서 검증 | 링크, 테이블, Mermaid 렌더링 확인 | Wiki 문서 | GitHub Wiki에서 깨지지 않음 |

### 8.2 정적 테스트 체크리스트

| ID | 체크 항목 | 방법 |
|---|---|---|
| ST-REQ-001 | 모든 기능 요구사항이 테스트 케이스와 연결되어 있는가 | 추적성 매트릭스 리뷰 |
| ST-REQ-002 | 요구사항이 측정 가능한 문장인가 | "주기", "ID", "응답" 기준 확인 |
| ST-ARCH-001 | CAN1/CAN2 역할이 코드와 문서에서 일치하는가 | `architecture.md`, `can_bsp.c` 비교 |
| ST-ARCH-002 | `0x3A0` ADAS 내부 프레임이 CAN2로 기본 포워딩되지 않는가 | `GATEWAY_SAFETY_FORWARD_ADAS_STATUS` 확인 |
| ST-IF-001 | CAN ID/DLC가 `protocol_ids.h`와 `can_db.md`에서 일치하는가 | 상수/문서 비교 |
| ST-IF-002 | UDS DID/NRC가 `uds_did_map.md`와 `gateway_uds_server.c`에서 일치하는가 | DID switch case 리뷰 |
| ST-CODE-001 | 모든 `CAN_BSP_SendTo()` 호출이 len <= 8을 보장하는가 | 코드 리뷰 |
| ST-CODE-002 | 모든 RX handler가 bus, id, dlc를 검증하는가 | 코드 리뷰 |
| ST-CODE-003 | timeout 시 안전한 출력으로 전환되는가 | bridge 코드 리뷰 |
| ST-CODE-004 | latched DTC clear가 active fault까지 무조건 삭제하지 않는가 | `GatewaySafetyBridge_ClearDtc()` 리뷰 |
| ST-BUILD-001 | Board A Debug 빌드 성공 | CMake build |
| ST-BUILD-002 | Board B Debug 빌드 성공 | CMake build |
| ST-BUILD-003 | Board C Debug 빌드 성공 | CMake build |
| ST-BUILD-004 | Board D Debug 빌드 성공 | CMake build |
| ST-BUILD-005 | Board E Debug 빌드 성공 | CMake build |

### 8.3 권장 정적 분석 명령

보드별 빌드:

```bash
cmake --preset Debug --fresh -S firmware/board_a_engine
cmake --build firmware/board_a_engine/build/Debug --parallel

cmake --preset Debug --fresh -S firmware/board_b_gateway
cmake --build firmware/board_b_gateway/build/Debug --parallel

cmake --preset Debug --fresh -S firmware/board_c_uds
cmake --build firmware/board_c_uds/build/Debug --parallel

cmake --preset Debug --fresh -S firmware/board_d_body
cmake --build firmware/board_d_body/build/Debug --parallel

cmake --preset Debug --fresh -S firmware/board_e_safety
cmake --build firmware/board_e_safety/build/Debug --parallel
```

정적 분석은 우선 사용자 작성 코드만 대상으로 시작한다.

```bash
cppcheck --enable=warning,style,performance,portability \
  --std=c99 \
  common firmware/board_b_gateway/app firmware/board_d_body/src firmware/board_e_safety/src
```

## 9. 동적 테스트 전략

동적 테스트는 실제 코드 실행, 보드 구동, CAN traffic 관측을 통해 요구사항 충족 여부를 확인한다.

### 9.1 동적 테스트 레벨

| 레벨 | 목적 | 환경 | 주요 도구 |
|---|---|---|---|
| 단위 테스트 | 로직 단위 결함 검출 | Host 또는 loopback | C test harness, Unity/CMock, 자체 assert |
| 모듈 테스트 | 보드 내부 모듈 연동 확인 | STM32 단일 보드 | UART CLI, CAN loopback |
| 통합 테스트 | 여러 보드 간 CAN 연동 확인 | 2-5개 보드 + CAN transceiver | CAN analyzer, UART log |
| 시스템 테스트 | 계기판 포함 end-to-end 확인 | 전체 벤치 | VW cluster, CAN analyzer |
| 회귀 테스트 | 변경 후 기존 기능 유지 확인 | 자동 빌드 + 핵심 HIL | CI, smoke test |

### 9.2 테스트 환경

| 환경 | 구성 | 사용 목적 |
|---|---|---|
| Host static/unit | PC, C compiler, test harness | payload pack/unpack, UDS parser, ADAS rule |
| CAN loopback | STM32 1대, CAN loopback mode | CAN_BSP TX/RX queue 검증 |
| 2-board CAN | STM32 2대, TJA1050/SN65HVD230, 120 ohm 2개 | CAN physical layer 검증 |
| Gateway bench | Board A/B/C/D/E, CAN1/CAN2 분리 | Gateway integration |
| Cluster HIL | Gateway bench + VW Golf 6 cluster + bench power | 최종 시스템 검증 |

### 9.3 측정 기준

| 항목 | 목표 |
|---|---|
| CAN bitrate | 500 kbps |
| EngineData period | 50 ms ±20% |
| Body/ADAS period | 100 ms ±20% |
| UDS response time | 300 ms 이내 |
| Gateway timeout | Engine 1000 ms, Body 500 ms, ADAS 500 ms |
| CAN error | 정상 시 bus-off 0회, TX busy/error 지속 증가 없음 |
| 계기판 반응 | RPM/Speed/Body/Warning 육안 확인 가능 |

## 10. 테스트 케이스

### 10.1 단위 테스트

| TC ID | 요구사항 | 목적 | 입력 | 기대 결과 |
|---|---|---|---|---|
| TC-UT-CAN-001 | NFR-REL-001 | `CAN_BSP_SendTo()` invalid parameter 처리 | `hcan=NULL`, `data=NULL`, `len=9` | `HAL_ERROR`, `canTxErrorCount` 증가 |
| TC-UT-CAN-002 | NFR-REL-001 | TX mailbox full 처리 | free mailbox 0 mock | `HAL_BUSY`, `canTxBusyCount` 증가 |
| TC-UT-ENG-001 | FR-ENG-003 | `0x100` little-endian payload 검증 | rpm 3500, speed 80, coolant 90, IGN on | byte0-5가 정의와 일치 |
| TC-UT-GW-001 | FR-GW-001 | RPM DBC 인코딩 검증 | rpm 1350 | `raw=5400`, `0x280` start bit 16에 반영 |
| TC-UT-GW-002 | FR-GW-001 | Speed DBC 인코딩 검증 | speed 100 | `raw=10000`, `0x1A0` start bit 17에 반영 |
| TC-UT-GW-003 | NFR-REL-002 | Engine input timeout 처리 | 마지막 RX 후 1001 ms | RPM/Speed 0 송신 |
| TC-UT-BCM-001 | FR-BCM-002 | Body bit 패킹 검증 | left turn/high beam/door open | `0x390` 지정 bit set |
| TC-UT-ADAS-001 | FR-ADAS-001 | 전방 충돌 risk 3 판단 | speed 40, front 30 | front collision flag, risk 3 |
| TC-UT-ADAS-002 | FR-ADAS-001 | 전방 충돌 risk 2 판단 | speed 20, front 50 | front collision flag, risk 2 |
| TC-UT-ADAS-003 | FR-ADAS-001 | 후방 장애물 risk 1 판단 | rear 25 | rear obstacle flag, risk 1 |
| TC-UT-ADAS-004 | FR-ADAS-001 | 센서고장 판단 | sensor fault active | sensor fault flag, fault bitmap, risk 2 |
| TC-UT-SAF-001 | FR-GW-003 | ADAS warning mapping | risk 2 | `0x480` bit 40 set |
| TC-UT-SAF-002 | FR-GW-003 | ADAS high-risk mapping | risk 3 | `0x480` bit 40, bit 12 set |
| TC-UT-SAF-003 | FR-GW-003 | fault warning mapping | sensor fault | `0x480` bit 44, bit 54 set |
| TC-UT-UDS-001 | FR-UDS-002 | DID `0xF410` positive response | ADAS diag set | `07 62 F4 10 flags risk front rear` |
| TC-UT-UDS-002 | FR-UDS-004 | Unknown DID NRC | DID `0x9999` | `03 7F 22 31` |
| TC-UT-UDS-003 | FR-UDS-004 | Unsupported SID NRC | SID `0x10` | `03 7F 10 11` |
| TC-UT-UDS-004 | FR-UDS-003 | Clear DTC response | SID `0x14` | `01 54`, dtc bitmap clear |

### 10.2 모듈 테스트

| TC ID | 대상 | 절차 | 기대 결과 |
|---|---|---|---|
| TC-MT-A-001 | Board A CLI | UART 접속 후 `mode uart`, `pedal 50 0`, `status` 입력 | throttle 50, rpm/speed 증가 |
| TC-MT-A-002 | Board A CAN | Board A 단독 CAN monitor 연결 | CAN1 `0x100` 50 ms 송신 |
| TC-MT-B-001 | Board B init | Board B 부팅 | UART `[GW] Gateway init complete` 출력 |
| TC-MT-B-002 | Board B logger | `log stat`, `log off`, `log on` | 상태 log on/off 동작 |
| TC-MT-C-001 | Board C CLI | UART에서 `read adas` 입력 | `0x714 03 22 F4 10` 송신 |
| TC-MT-C-002 | Board C ISO-TP | First Frame 응답 주입 | Flow Control CTS `30 00 00` 자동 송신 |
| TC-MT-D-001 | Board D IGN | IGN off 상태 | `0x390` 송신 없음 |
| TC-MT-D-002 | Board D Body | IGN on 후 입력 스위치 조작 | `0x390` bit 변화 |
| TC-MT-E-001 | Board E ADAS | 전방 거리 가변저항 close 방향 조작 | `0x3A0` front cm 감소 |
| TC-MT-E-002 | Board E fault | sensor fault 버튼 active | `0x3A0` sensor fault flag set |

### 10.3 통합 테스트

| TC ID | 요구사항 | 구성 | 절차 | 기대 결과 |
|---|---|---|---|---|
| TC-IT-CAN-001 | SYS-REQ-003 | Board A + CAN analyzer | Board A 전원 ON | `0x100` 500 kbps, 50 ms |
| TC-IT-CAN-002 | FR-BCM-001 | Board A + D | Board A IGN on 송신 | Board D `0x390` 송신 시작 |
| TC-IT-CAN-003 | FR-BCM-002 | Board A + D + analyzer | door/turn/high beam 입력 변경 | `0x390` 지정 bit 변경 |
| TC-IT-GW-001 | FR-GW-001 | Board A + B + analyzer | throttle 증가 | CAN2 `0x280` RPM raw 증가 |
| TC-IT-GW-002 | FR-GW-001 | Board A + B + analyzer | speed 증가 | CAN2 `0x1A0` speed raw 증가, alive counter 증가 |
| TC-IT-GW-003 | FR-GW-002 | Board D + B + analyzer | `0x390` 수신 | CAN2 `0x390` 즉시 포워딩 및 100 ms 재송신 |
| TC-IT-GW-004 | FR-GW-002 | Board D + B + analyzer | Board D 송신 중단 | 500 ms 후 CAN2 `0x390` 재송신 중단 |
| TC-IT-ADAS-001 | FR-ADAS-002 | Board E + analyzer | Board E 전원 ON | CAN1 `0x3A0` 100 ms |
| TC-IT-ADAS-002 | FR-GW-003 | Board E + B + analyzer | risk 2 조건 생성 | CAN2 `0x480` warning bit 40 set |
| TC-IT-ADAS-003 | FR-GW-003 | Board E + B + analyzer | sensor fault 조건 생성 | CAN2 `0x480` fault bits set, DTC latched |
| TC-IT-ADAS-004 | FR-GW-004 | Board E + B + analyzer | ADAS 송신 중단 | 500 ms 후 warning 비활성 |
| TC-IT-UDS-001 | FR-UDS-001/002 | Board B + C | Board C `read adas` | `0x77E 07 62 F4 10 ...` 응답 |
| TC-IT-UDS-002 | FR-UDS-002 | Board B + C | Board C `read front` | `0x77E 05 62 F4 11 00 xx` 응답 |
| TC-IT-UDS-003 | FR-UDS-002 | Board B + C | Board C `read rear` | `0x77E 05 62 F4 12 00 xx` 응답 |
| TC-IT-UDS-004 | FR-UDS-003 | Board B + C | fault 발생 후 `clear dtc` | `0x77E 01 54`, latched DTC clear |
| TC-IT-UDS-005 | FR-UDS-004 | Board B + C | 미지원 DID 요청 | NRC `0x31` |

### 10.4 시스템 테스트

| TC ID | 요구사항 | 구성 | 절차 | 기대 결과 |
|---|---|---|---|---|
| TC-SYS-001 | SYS-REQ-001 | 전체 보드 + 계기판 | 모든 보드 전원 ON | Gateway log 정상, CAN1/CAN2 traffic 정상 |
| TC-SYS-002 | FR-GW-001 | 전체 보드 + 계기판 | Board A throttle 증가 | RPM 바늘 상승 |
| TC-SYS-003 | FR-GW-001 | 전체 보드 + 계기판 | Board A speed 증가 | Speed 바늘 상승 |
| TC-SYS-004 | FR-BCM-002 | 전체 보드 + 계기판 | 방향지시등 입력 | 계기판 방향지시등 표시 |
| TC-SYS-005 | FR-BCM-002 | 전체 보드 + 계기판 | 도어 입력 | 계기판 door 상태 표시 |
| TC-SYS-006 | FR-GW-003 | 전체 보드 + 계기판 | ADAS risk 3 조건 생성 | 경고등 또는 경고 텍스트 표시 |
| TC-SYS-007 | FR-UDS-001 | 전체 보드 + PC CLI | `read adas`, `read fault` | 현재 ADAS 상태와 fault bitmap 출력 |
| TC-SYS-008 | NFR-REL-002 | 전체 보드 + 계기판 | Board A 송신 중단 | 1초 후 RPM/Speed 안전값으로 하강 |
| TC-SYS-009 | SYS-REQ-005 | 전체 보드 + analyzer | ADAS active 상태에서 CAN2 확인 | CAN2에 원본 `0x3A0` 없음, `0x480`만 존재 |

### 10.5 인수 테스트

| ID | 시나리오 | 합격 기준 |
|---|---|---|
| AT-001 | 엔진 시뮬레이션 데모 | throttle 조작에 따라 `0x100`, `0x280`, 계기판 RPM이 모두 변한다. |
| AT-002 | Body 데모 | IGN ON 후 도어/방향지시등/하이빔/안개등 입력이 CAN `0x390`과 계기판 표시에 반영된다. |
| AT-003 | ADAS 경고 데모 | 전방거리 위험 또는 sensor fault 조건에서 `0x3A0`과 `0x480`이 생성되고 계기판 경고가 켜진다. |
| AT-004 | UDS 진단 데모 | Board C CLI에서 ADAS DID 조회와 clear DTC가 성공한다. |
| AT-005 | Gateway 안정성 데모 | 전체 구동 5분 동안 bus-off 없이 통계 카운터가 정상 증가한다. |

## 11. 요구사항 추적성 매트릭스

| 요구사항 ID | 기본설계 | 상세설계 | 테스트 케이스 |
|---|---|---|---|
| SYS-REQ-001 | 3, 6.1 | 7 | TC-SYS-001, AT-005 |
| SYS-REQ-002 | 5.1, 6.2 | 7.1, 7.3 | TC-IT-CAN-001, TC-SYS-001 |
| SYS-REQ-003 | 5.1 | 7.1 | TC-IT-CAN-001 |
| SYS-REQ-004 | 6.2 | 7.3 | TC-IT-GW-001, TC-IT-GW-003 |
| SYS-REQ-005 | 6.2 | 7.3 Safety Bridge | ST-ARCH-002, TC-SYS-009 |
| FR-ENG-001 | 6.2 Engine to Cluster | 7.2 | TC-MT-A-001 |
| FR-ENG-002 | 5.2 | 7.2 | TC-MT-A-002, TC-IT-CAN-001 |
| FR-ENG-003 | 5.2 | 7.2 | TC-UT-ENG-001, ST-IF-001 |
| FR-BCM-001 | 6.2 Body to Cluster | 7.5 | TC-MT-D-001, TC-IT-CAN-002 |
| FR-BCM-002 | 6.2 Body to Cluster | 7.5 | TC-UT-BCM-001, TC-SYS-004, TC-SYS-005 |
| FR-ADAS-001 | 6.2 ADAS to Warning and UDS | 7.6 | TC-UT-ADAS-001~004 |
| FR-ADAS-002 | 5.2 | 7.6 | TC-MT-E-001, TC-IT-ADAS-001 |
| FR-GW-001 | 6.2 Engine to Cluster | 7.3 Engine Bridge | TC-UT-GW-001, TC-IT-GW-001, TC-SYS-002 |
| FR-GW-002 | 6.2 Body to Cluster | 7.3 Body Bridge | TC-IT-GW-003, TC-IT-GW-004 |
| FR-GW-003 | 6.2 ADAS to Warning and UDS | 7.3 Safety Bridge | TC-UT-SAF-001~003, TC-SYS-006 |
| FR-GW-004 | 6.2 ADAS to Warning and UDS | 7.3 Safety Bridge | TC-IT-ADAS-004 |
| FR-UDS-001 | 6.2 ADAS to Warning and UDS | 7.4 | TC-MT-C-001, TC-SYS-007 |
| FR-UDS-002 | 5.3 | 7.3 UDS Server | TC-UT-UDS-001, TC-IT-UDS-001~003 |
| FR-UDS-003 | 5.3 | 7.3 UDS Server | TC-UT-UDS-004, TC-IT-UDS-004 |
| FR-UDS-004 | 5.3 | 7.3 UDS Server | TC-UT-UDS-002, TC-UT-UDS-003, TC-IT-UDS-005 |
| NFR-TIM-001 | 5.2 | 7.2 | TC-MT-A-002 |
| NFR-TIM-002 | 5.2 | 7.3, 7.5, 7.6 | TC-IT-GW-003, TC-IT-ADAS-001 |
| NFR-TIM-003 | 5.3 | 7.3, 7.4 | TC-IT-UDS-001 |
| NFR-REL-001 | 7.1 | 7.1 | TC-UT-CAN-001, TC-UT-CAN-002 |
| NFR-REL-002 | 6.2 | 7.3 | TC-UT-GW-003, TC-SYS-008 |

## 12. 테스트 수행 기록 양식

~~~markdown
## 테스트 기록

- 날짜:
- 수행자:
- 보드/펌웨어 commit:
- 테스트 환경:
- CAN analyzer:
- 전원:

| TC ID | 결과 | 측정값/로그 | 이슈 링크 |
|---|---|---|---|
| TC-IT-GW-001 | PASS/FAIL | | |
| TC-IT-UDS-001 | PASS/FAIL | | |

### 첨부 로그

```text
CAN/UART log 붙여넣기
```
~~~

## 13. 이슈 및 개선 후보

| ID | 항목 | 영향 | 제안 |
|---|---|---|---|
| IMP-001 | `docs/can_db.md`는 Engine을 `0x280/0x1A0/0x288` 기준으로 설명하지만 현재 Board A README는 `0x100` 송신 기준이다. | 문서 혼동 | "Board A 내부 포맷 `0x100`, Gateway 출력 `0x280/0x1A0`"로 명확히 분리 |
| IMP-002 | `0x1A0` speed 출력 주기가 현재 코드에서 500 ms이다. | 계기판 반응성 | 필요 시 100 ms로 조정하고 테스트 기준 갱신 |
| IMP-003 | VIN 전체 응답은 ISO-TP multi-frame scope가 일부만 구현/문서화되어 있다. | UDS 확장 | VIN은 향후 sprint 항목으로 관리 |
| IMP-004 | Host 단위 테스트 프로젝트가 아직 없다. | 회귀 자동화 부족 | `tests/unit`에 encoder/decoder/UDS/risk test harness 추가 |
| IMP-005 | CAN bus-off 복구 정책이 명시되어 있지 않다. | 장시간 안정성 | HAL CAN error callback, bus-off recovery 설계 추가 |

## 14. GitHub Wiki 구성 제안

이 문서를 Wiki에 그대로 올릴 경우 페이지명은 다음 중 하나를 권장한다.

- `V-Model-Requirements-Design-Test`
- `V-Model-Development-Document`
- `Requirements-Design-Test-Plan`

Wiki 페이지를 분리할 경우 다음 구조가 적합하다.

| Wiki Page | 내용 |
|---|---|
| `Home` | 프로젝트 개요와 링크 |
| `Requirements` | 4장 요구사항 |
| `Basic-Design` | 5-6장 인터페이스/기본설계 |
| `Detailed-Design` | 7장 상세설계 |
| `Test-Strategy` | 8-9장 정적/동적 테스트 전략 |
| `Test-Cases` | 10-12장 테스트 케이스와 수행 기록 |
