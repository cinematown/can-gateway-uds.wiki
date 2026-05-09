# CAN Gateway & UDS Diagnostic System V-Model 문서

작성 기준: 2026-05-09  
대상 프로젝트: `can-gateway-uds`  
대상 하드웨어: STM32F429ZI 기반 Board A/B/C/D/E, VW Golf 6 PQ35 계기판, CAN 500 kbps  
기준 소스: 현재 저장소의 `common/`, `firmware/board_a_engine`, `firmware/board_b_gateway`, `firmware/board_c_uds`, `firmware/board_d_body`, `firmware/board_e_safety`

## 1. 문서 목적

이 문서는 CAN Gateway & UDS Diagnostic System을 V-Model 흐름에 맞춰 요구사항, 기본설계, 상세설계, 검증 전략, 테스트 케이스로 정리한 GitHub Wiki용 문서이다.

2026-05-01 초안 대비 최신 구현에서 바뀐 핵심은 다음과 같다.

| 항목 | 2026-05-01 초안 | 2026-05-09 현재 구현 기준 |
|---|---|---|
| Board A 엔진 프레임 | `0x100` 단일 EngineData | `0x100`은 IGN 전용, RPM/Speed/Coolant는 `0x280`, `0x1A0`, `0x5A0`, `0x288`, 경고는 `0x481` |
| Board B 엔진 처리 | `0x100` 해석 후 `0x280/0x1A0` 생성 | 라우팅 테이블 기반 CAN1 -> CAN2 포워딩, 엔진 payload 재생성 없음 |
| Board D Body | `0x390` door/turn/lamp | 현재는 turn/brightness ECU: `0x531` Turn Status, `0x635` Brightness |
| Board E ADAS 입력 | ADC 거리, lane, harsh brake, fault button | HC-SR04 front/rear 거리 + CAN speed/IGN, lane/harsh brake는 flag만 예약 |
| ADAS warning 출력 | `0x480 mMotor_5` bit mapping | 현재 소스는 `0x5D6` parking assist gong 송신. `0x480` 상수와 DBC bit는 있으나 TX 구현 없음 |
| UDS Gateway | ADAS DID server | 현재 코드에 `gateway_uds_server.c` 존재, CAN2 `0x714/0x77E`로 ADAS DID 응답 |
| UDS front/rear DID | 2-byte big-endian | 현재 Gateway 응답은 front/rear 각각 1-byte cm. Board C pretty decoder는 2-byte 기대라 raw 확인 필요 |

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
| 시스템 테스트 | 계기판 바늘/경고음/UDS CLI 전체 시나리오 | HIL 테스트, 실계기판 데모 |
| 인수 테스트 | 교육용 데모 성공 기준 | 최종 시연 체크리스트 |

## 3. 시스템 개요

본 프로젝트는 5개의 STM32 보드와 VW Golf 6 PQ35 계기판을 CAN으로 연결해 차량 ECU 네트워크를 교육용으로 모사한다.

```mermaid
flowchart LR
    A["Board A<br/>Engine ECU<br/>0x100 IGN<br/>0x280/0x1A0/0x5A0/0x288/0x481"]
    D["Board D<br/>Turn/Body ECU<br/>RX 0x100<br/>TX 0x531/0x635"]
    E["Board E<br/>Safety/ADAS ECU<br/>RX 0x100, 0x1A0, 0x5A0<br/>TX 0x3A0"]
    B["Board B<br/>Central Gateway<br/>CAN1->CAN2 router<br/>ADAS safety bridge<br/>UDS server"]
    C["Board C<br/>UDS Client<br/>UART CLI"]
    K["VW Golf 6<br/>PQ35 Cluster"]

    subgraph CAN1["CAN1 Powertrain / Body / Safety, 500 kbps"]
        A
        D
        E
        B
    end

    subgraph CAN2["CAN2 Diagnostic / Cluster, 500 kbps"]
        C
        K
    end

    A -->|0x100 IGN| D
    A -->|0x100 IGN, 0x1A0/0x5A0 speed| E
    A -->|0x100/0x280/0x1A0/0x5A0/0x288/0x481| B
    D -->|0x531/0x635| B
    E -->|0x3A0 ADAS_Status| B
    B -->|Routed frames| K
    B -->|0x5D6 ADAS gong| K
    C <-->|0x714/0x77E UDS| B
```

| 구성품 | 역할 | 주요 입출력 |
|---|---|---|
| Board A Engine ECU | 스로틀/브레이크 입력 기반 엔진 시뮬레이션, 계기판용 엔진 프레임 생성 | CAN1 `0x100`, `0x280`, `0x1A0`, `0x5A0`, `0x288`, `0x481` |
| Board B Central Gateway | CAN1/CAN2 라우팅, ADAS 진단 상태 저장, ADAS gong, UDS server, CAN logger | CAN1 RX, CAN2 TX/RX, UART CLI |
| Board C UDS Client | UART CLI 기반 진단 요청 송신 및 응답 표시 | CAN1 peripheral로 CAN2 진단 버스 접속, UDS `0x714/0x77E` |
| Board D Turn/Body ECU | IGN 기반 방향지시등 및 계기판 밝기 프레임 생성 | CAN1 RX `0x100`, TX `0x531`, `0x635` |
| Board E Safety/ADAS | HC-SR04 거리, CAN speed/IGN 기반 위험 판단 | CAN1 RX `0x100`, `0x1A0`, `0x5A0`, TX `0x3A0` |
| VW Golf 6 Cluster | RPM, Speed, Coolant, Turn, Warning/Gong 표시 | CAN2 routed cluster frames |

## 4. 요구사항 정의

### 4.1 시스템 요구사항

| ID | 요구사항 | 우선순위 | 검증 방법 |
|---|---|---:|---|
| SYS-REQ-001 | 시스템은 Board A/B/C/D/E와 VW Golf 6 PQ35 계기판으로 구성되어야 한다. | 필수 | 설계 리뷰, 시스템 테스트 |
| SYS-REQ-002 | CAN1은 Powertrain/Body/Safety 버스, CAN2는 Diagnostic/Cluster 버스로 분리해야 한다. | 필수 | 설계 리뷰, 통합 테스트 |
| SYS-REQ-003 | CAN1과 CAN2는 500 kbps 기준으로 동작해야 한다. | 필수 | CAN 설정 리뷰, CAN analyzer |
| SYS-REQ-004 | Board B Gateway는 CAN1 라우팅 테이블에 등록된 프레임만 CAN2로 전달해야 한다. | 필수 | 코드 리뷰, 통합 테스트 |
| SYS-REQ-005 | Board B는 Board E 내부 ADAS `0x3A0` 프레임을 CAN2로 기본 포워딩하지 않아야 한다. | 필수 | 코드 리뷰, CAN2 모니터 |
| SYS-REQ-006 | 각 보드는 UART CLI 또는 UART log를 통해 디버깅 가능한 상태를 제공해야 한다. | 권장 | 모듈 테스트 |

### 4.2 기능 요구사항

| ID | 기능 요구사항 | 관련 보드 | 검증 방법 |
|---|---|---|---|
| FR-ENG-001 | Board A는 throttle/brake 입력을 기반으로 RPM, speed, coolant를 계산해야 한다. | A | 단위/모듈 테스트 |
| FR-ENG-002 | Board A는 `0x100` IGN Status를 50 ms 주기로 송신해야 한다. | A/D/E/B | CAN monitor |
| FR-ENG-003 | Board A는 RPM 계기판 프레임 `0x280`을 50 ms 주기로 송신해야 한다. | A/B | CAN monitor |
| FR-ENG-004 | Board A는 Speed 관련 `0x1A0`, `0x5A0`을 50 ms 주기로 송신해야 한다. | A/B/E | CAN monitor |
| FR-ENG-005 | Board A는 Coolant `0x288`과 Engine Warning `0x481`을 100 ms 주기로 송신해야 한다. | A/B | CAN monitor |
| FR-BCM-001 | Board D는 IGN ON 수신 전에는 `0x531` Turn Status 송신을 억제해야 한다. | D | 통합 테스트 |
| FR-BCM-002 | Board D는 left/right/hazard 입력을 `0x531 byte[2] bit0..2`로 패킹해야 한다. | D | 단위/통합 테스트 |
| FR-BCM-003 | Board D는 IGN ON edge에서 `0x635` brightness를 0x00에서 0x64까지 fade 후 100 ms hold해야 한다. | D/B | 통합 테스트 |
| FR-ADAS-001 | Board E는 front/rear HC-SR04 거리와 CAN speed/IGN으로 risk level을 판단해야 한다. | E | 단위/통합 테스트 |
| FR-ADAS-002 | Board E는 `0x3A0 ADAS_Status`를 100 ms 주기로 CAN1에 송신해야 한다. | E | CAN monitor |
| FR-GW-001 | Board B는 `0x100`, `0x280`, `0x1A0`, `0x5A0`, `0x288`, `0x481`, `0x531`, `0x635`를 CAN1에서 CAN2로 라우팅해야 한다. | B | 통합 테스트 |
| FR-GW-002 | Board B는 `0x3A0` ADAS 상태를 진단 상태로 저장하고 latched DTC를 갱신해야 한다. | B/E | 통합 테스트 |
| FR-GW-003 | Board B는 ADAS `risk_level >= 2` 동안 CAN2 `0x5D6` Parking Assist gong을 주기적으로 송신해야 한다. | B/E | 시스템 테스트 |
| FR-GW-004 | Board B는 `GATEWAY_SAFETY_FORWARD_ADAS_STATUS`가 비활성일 때 CAN2에 원본 `0x3A0`을 보내지 않아야 한다. | B | 코드 리뷰, CAN2 모니터 |
| FR-UDS-001 | Board C는 UART CLI로 `read adas`, `read front`, `read rear`, `read fault`, `clear dtc` 명령을 제공해야 한다. | C | 모듈/통합 테스트 |
| FR-UDS-002 | Board B는 SID `0x22` ReadDataByIdentifier 요청에 ADAS DID 응답을 제공해야 한다. | B/C | 통합 테스트 |
| FR-UDS-003 | Board B는 SID `0x14` ClearDiagnosticInformation 요청 시 latched DTC를 clear해야 한다. | B/C | 통합 테스트 |
| FR-UDS-004 | 지원하지 않는 SID 또는 DID는 ISO-TP Single Frame Negative Response로 응답해야 한다. | B/C | 단위/통합 테스트 |

### 4.3 비기능 요구사항

| ID | 비기능 요구사항 | 목표 기준 | 검증 방법 |
|---|---|---|---|
| NFR-TIM-001 | Engine/IGN/RPM/Speed 송신 주기 | 50 ms, 허용 오차 +/-20% | CAN analyzer |
| NFR-TIM-002 | Coolant/Engine warning/Turn/ADAS 송신 주기 | 100 ms, 허용 오차 +/-20% | CAN analyzer |
| NFR-TIM-003 | UDS 단일 프레임 응답 시간 | 요청 후 300 ms 이내 | UDS CLI log |
| NFR-REL-001 | CAN TX mailbox full 상황에서 오류 카운터를 증가시키고 시스템을 멈추지 않아야 한다. | `canTxBusyCount`, `canTxErrorCount` 확인 | fault injection |
| NFR-REL-002 | 참조 입력 timeout 시 안전한 상태로 내려가야 한다. | Board D IGN off, Board E speed 0, ADAS gong off | 통합 테스트 |
| NFR-MNT-001 | CAN ID, DID, payload index는 공통 또는 보드별 protocol header에서 관리해야 한다. | `protocol_ids.h` 사용 | 코드 리뷰 |
| NFR-MNT-002 | Wiki 문서는 현재 소스와 불일치하는 legacy 설계를 명시적으로 구분해야 한다. | 변경 이력/개선 후보 관리 | 문서 리뷰 |
| NFR-TST-001 | 핵심 로직은 하드웨어 없이 검토 가능한 단위 테스트 대상이어야 한다. | encoder/decoder/risk/UDS 분리 | 설계 리뷰 |

## 5. 인터페이스 요구사항

### 5.1 CAN 네트워크

| 버스 | 속도 | 연결 대상 | 목적 |
|---|---:|---|---|
| CAN1 | 500 kbps | Board A, Board B CAN1, Board D, Board E | Powertrain/Body/Safety 내부 버스 |
| CAN2 | 500 kbps | Board B CAN2, Board C, VW 계기판 | Diagnostic/Cluster 버스 |

주의: 여기서 CAN1/CAN2는 시스템 네트워크 도메인 이름이다. Board C 펌웨어는 MCU의 CAN1 peripheral을 사용하지만, 물리 배선상으로는 Board B의 CAN2 Diagnostic/Cluster 버스에 연결된다.

### 5.2 CAN ID 및 Payload

| CAN ID | DLC | 송신 | 수신 | 주기 | 현재 상태 | 설명 |
|---:|---:|---|---|---:|---|---|
| `0x100` | 8 | Board A | Board B/D/E | 50 ms | 구현 | IGN Status, `byte[5] bit0` |
| `0x280` | 8 | Board A -> B | Cluster via B | 50 ms | 구현 | RPM, `byte[2..3]` LE raw, `rpm = raw / 4` |
| `0x1A0` | 8 | Board A -> B/E | Cluster via B, E | 50 ms | 구현 | 현재 EngineSim은 zero keepalive. legacy/SimBridge path는 speed raw 사용 가능 |
| `0x5A0` | 8 | Board A -> B/E | Cluster via B, E | 50 ms | 구현 | Speed needle/reference, `byte[2] * 2 km/h`, warning chime bits 후보 |
| `0x288` | 8 | Board A -> B | Cluster via B | 100 ms | 구현 | Coolant, `byte[1]` raw |
| `0x481` | 8 | Board A -> B | Cluster/monitor via B | 100 ms | 구현 | Engine warning status |
| `0x531` | 8 | Board D -> B | Cluster via B | 100 ms | 구현 | Turn Status, `byte[2] bit0..2` |
| `0x635` | 8 | Board D -> B | Cluster via B | fade 20 ms, hold 100 ms | 구현 | Cluster brightness, `byte[0] 0..100` |
| `0x390` | 8 | legacy Body | Board B route table | 100 ms 후보 | 호환 경로 | Gateway route table에 남아 있으나 현재 Board D는 송신하지 않음 |
| `0x3A0` | 8 | Board E | Board B | 100 ms | 구현 | 내부 ADAS_Status, CAN2 기본 포워딩 금지 |
| `0x5D6` | 8 | Board B | Cluster | risk active 중 sweep/pulse | 구현 | Parking Assist gong, bit0 pulse 및 byte1 sweep |
| `0x480` | 8 | Board B | Cluster | 100 ms 후보 | 미구현/후보 | `mMotor_5` warning bit 상수는 있으나 현재 TX 구현 없음 |
| `0x714` | 8 | Board C | Board B | 이벤트 | 구현 | UDS request |
| `0x77E` | 8 | Board B | Board C | 이벤트 | 구현 | UDS response |
| `0x7E0` | 8 | 외부 tester 후보 | Board B | 이벤트 | 미구현/후보 | Board B 현재 UDS server는 `0x714`만 처리 |
| `0x7E8` | 8 | Board B 후보 | tester | 이벤트 | 미구현/후보 | Board B 현재 UDS response는 `0x77E` |

### 5.3 주요 Payload

#### Board A `0x100` IGN Status

| Byte | Field | Type |
|---:|---|---|
| 0-4 | Reserved | uint8 |
| 5 bit0 | IGN ON | bit |
| 5 bit1-7 | Reserved | bit |
| 6-7 | Reserved | uint8 |

#### Board A `0x280` RPM

| Byte | Field | Type | Scaling |
|---:|---|---|---|
| 2-3 | RPM raw | uint16 little-endian | `rpm = raw / 4` |

#### Board A `0x5A0` Speed Reference

| Byte | Field | Type | Scaling |
|---:|---|---|---|
| 2 | Speed needle/reference | uint8 | current ADAS decode: `speed = raw * 2` |
| 4 bit4-5 | warning chime request 후보 | bit | Board A warning 발생 시 set |

#### Board D `0x531` Turn Status

| Byte/Bit | Field |
|---|---|
| byte2 bit0 | left turn blink on |
| byte2 bit1 | right turn blink on |
| byte2 bit2 | hazard on |

#### Board E `0x3A0` ADAS_Status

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

Flags:

| Bit | Meaning | 현재 구현 |
|---:|---|---|
| 0 | front collision | 사용 |
| 1 | lane departure | 예약 |
| 2 | harsh brake | 예약 |
| 3 | rear obstacle | 사용 |
| 4 | sensor fault | 사용 |
| 5 | ADAS active | 사용 |

### 5.4 UDS DID

Board B Gateway UDS server가 현재 처리하는 DID는 ADAS 계열이다.

| DID | 이름 | 현재 응답 payload | 설명 |
|---:|---|---|---|
| `0xF410` | ADAS Status | `62 F4 10 flags risk front rear` | 4-byte value |
| `0xF411` | Front Distance | `62 F4 11 front` | 현재 1-byte cm |
| `0xF412` | Rear Distance | `62 F4 12 rear` | 현재 1-byte cm |
| `0xF413` | ADAS Fault Bitmap | `62 F4 13 active_fault dtc` | 2-byte value |

Negative Response:

| NRC | 의미 | 조건 |
|---:|---|---|
| `0x11` | Service Not Supported | 지원하지 않는 SID |
| `0x13` | Incorrect Message Length | PCI length 또는 서비스 길이 오류 |
| `0x31` | Request Out Of Range | 지원하지 않는 DID |

Board C CLI에는 실계기판용 DID 명령도 남아 있다.

| DID | 이름 | CLI |
|---:|---|---|
| `0xF187` | Part Number | `read part`, `cl_part` |
| `0xF188` | SW Number | `read sw`, `cl_sw` |
| `0xF189` | SW Version | `read swver`, `cl_swver` |
| `0xF18C` | Serial Number | `read serial`, `cl_serial` |
| `0xF190` | VIN | `read vin`, `cl_vin` |
| `0xF191` | HW Number | `read hw`, `cl_hw` |
| `0xF197` | System Name | `read system`, `cl_system` |

## 6. 기본설계

### 6.1 보드별 책임

| 보드 | 책임 | 주요 모듈 |
|---|---|---|
| Board A | 엔진 상태 생성, 계기판용 엔진/경고 프레임 송신, CLI/GUI 제어 | `MyApp/engine_sim.c`, `adc_driver.c`, `cli_cmd.c`, `sim_bridge.c` |
| Board B | 라우팅 테이블 기반 Gateway, ADAS diagnostic state, `0x5D6` gong, UDS server, CAN logger | `gateway_tasks.c`, `gateway_router.c`, `gateway_safety_bridge.c`, `gateway_uds_server.c` |
| Board C | UDS client, ISO-TP Single/First/Consecutive Frame 수신, Flow Control CTS, UART CLI | `board_c_uds/uds_client.c`, `cli_cmd.c`, `ap_main.c` |
| Board D | IGN 기반 방향지시등/밝기 프레임 생성 | `bcm_input.c`, `bcm_signal.c`, `bcm_can.c`, `bcm_main.c` |
| Board E | HC-SR04 거리 측정, CAN speed/IGN 기반 ADAS 판단, `0x3A0` 송신 | `adas_input.c`, `adas_main.c`, `adas_signal.c`, `adas_can.c` |
| Common | CAN/UART/CLI 공통 BSP, 공통 protocol 정의 | `common/can_bsp.c`, `common/uart.c`, `common/cli.c`, `common/protocol_ids.h` |

### 6.2 데이터 흐름

#### Engine to Cluster

1. Board A가 ADC 또는 UART/GUI 입력으로 throttle/brake를 갱신한다.
2. Board A가 RPM/speed/coolant/warning을 계산한다.
3. Board A가 CAN1에 `0x100`, `0x280`, `0x1A0`, `0x5A0`, `0x288`, `0x481`을 송신한다.
4. Board B `GatewayRouter_OnRx()`가 라우팅 테이블에 등록된 프레임을 CAN2로 그대로 포워딩한다.
5. VW 계기판이 RPM/Speed/Coolant 및 관련 warning/gong 후보 프레임에 반응한다.

#### Turn and Brightness to Cluster

1. Board D가 CAN1 `0x100 byte5 bit0` 또는 `0x570/0x572 byte0 bit1`로 IGN ON을 판단한다.
2. IGN ON이면 Board D가 turn input을 읽어 `0x531`을 100 ms 주기로 송신한다.
3. IGN OFF -> ON edge에서는 Board D가 `0x635` brightness를 20 ms step으로 fade하고, 이후 100 ms hold한다.
4. Board B가 `0x531`, `0x635`를 CAN2로 포워딩한다.

#### ADAS to Gong and UDS

1. Board E가 `0x100` IGN과 `0x1A0/0x5A0` speed를 CAN1에서 수신한다.
2. Board E가 HC-SR04 front/rear 거리로 risk/fault를 판단한다.
3. Board E가 `0x3A0 ADAS_Status`를 CAN1에 100 ms 주기로 송신한다.
4. Board B `GatewaySafetyBridge_OnRx()`가 최신 ADAS 상태와 latched DTC를 저장한다.
5. `risk_level >= 2`이면 Board B가 CAN2 `0x5D6` parking assist gong을 pulse/sweep한다.
6. Board C가 `read adas`, `read fault`, `clear dtc`를 실행하면 Board B `GatewayUdsServer_OnRx()`가 `0x77E`로 응답한다.

### 6.3 FreeRTOS Task 기본 구조

| 보드 | Task | 기능 | 주기/이벤트 |
|---|---|---|---|
| A | `defaultTask` | UART CLI, 초기화 | loop |
| A | `EngSimTask` | 엔진 모델 갱신 및 CAN TX | 5 ms loop, frame별 50/100 ms |
| B | `StartDefaultTask` | UART CLI, Gateway 초기화 | loop |
| B | `GatewayTask_` | CAN RX queue 처리, router/safety/UDS dispatch | event |
| B | `ClusterTask_` | Safety bridge 10 ms tick | 10 ms |
| B | `LoggerTask_` | Gateway 상태 UART log | 1000 ms |
| C | `UDSDefaultTask` | CLI, UDS 응답 polling | loop |
| D | `EngineSim_Task` slot | BCM Body task로 재사용 | 1 ms loop |
| D | `bcmInput` | GPIO polling | 20 ms |
| D | `bcmIgnRx` | CAN RX 기반 IGN 갱신 | 100 ms wait |
| E | `EngineSim_Task` slot | ADAS Safety task로 재사용 | 5 ms loop |
| E | `adasInput` | HC-SR04 polling | 60 ms |

## 7. 상세설계

### 7.1 Common CAN BSP

파일: `common/can_bsp.c`, `common/can_bsp.h`, 보드별 복사본 또는 app-local BSP

| 항목 | 설계 내용 |
|---|---|
| 초기화 | `CAN_BSP_Init()`에서 RX queue 생성, CAN filter 설정, CAN start, RX interrupt 활성화 |
| 송신 | `CAN_BSP_Send()`는 기본 CAN1, `CAN_BSP_SendTo()`는 지정 CAN handle로 송신 |
| 수신 | HAL RX FIFO0 callback에서 `CAN_RxMessage_t`를 queue에 push |
| Gateway dual CAN | Board B 빌드 정의 `BOARD_B_GATEWAY`에서 CAN1/CAN2 모두 활성화 |
| 필터 | 현재 대부분 open filter로 모든 Standard ID 수신 |
| 진단 카운터 | `can1TxCount`, `can1RxCount`, `can2TxCount`, `can2RxCount`, `canTxBusyCount`, `canTxErrorCount` |

주요 제약:

- 표준 11-bit CAN ID만 사용한다.
- DLC는 최대 8바이트로 제한한다.
- mailbox free level이 0이면 `HAL_BUSY`를 반환하고 busy count를 증가시킨다.
- 일부 보드별 BSP는 `hcan == NULL` 체크가 다르므로 정적 리뷰 대상이다.

### 7.2 Board A Engine 상세설계

파일: `firmware/board_a_engine/MyApp/engine_sim.c`, `protocol_ids.h`

| 항목 | 설계 내용 |
|---|---|
| 입력 | PA0 throttle ADC, PA1 brake ADC, UART CLI/GUI |
| 출력 | CAN1 계기판용 frame, UART monitor line |
| 운용 모드 | `mode adc`, `mode uart`, `pedal`, `stop`, `status`, `monitor` |
| 모델 주기 | engine model 50 ms, coolant model 1000 ms |
| 경고 조건 | RPM >= 5000, coolant >= 115 |

현재 송신 프레임:

| CAN ID | 주기 | Payload |
|---:|---:|---|
| `0x100` | 50 ms | `byte[5] bit0 = IGN ON` |
| `0x280` | 50 ms | `byte[2..3] = rpm * 4`, little-endian |
| `0x1A0` | 50 ms | 현재 EngineSim path는 zero-filled keepalive |
| `0x5A0` | 50 ms | `byte[2] = speed / 2`, `byte[4] bit4..5` warning chime 후보 |
| `0x288` | 100 ms | `byte[1] = ((coolant + 48) * 4) / 3` |
| `0x481` | 100 ms | warning flags, coolant, rpm LE, alive |

### 7.3 Board B Gateway 상세설계

#### Gateway Task

파일: `firmware/board_b_gateway/app/gateway_tasks.c`

- `StartDefaultTask()`가 UART/CLI, CAN BSP, Router, Safety Bridge를 초기화한다.
- `GatewayTask()`는 CAN RX queue에서 모든 수신 메시지를 pop한다.
- 수신 메시지는 `CanCliMonitor_LogRx()`, `GatewayRouter_OnRx()`, `GatewaySafetyBridge_OnRx()`, `GatewayUdsServer_OnRx()`로 전달된다.
- `ClusterTask()`는 `GatewaySafetyBridge_Task10ms()`만 호출한다.
- `LoggerTask()`는 router/safety/monitor 통계를 1초 주기로 출력한다.

#### Router

파일: `gateway_router.c`

현재 라우팅 테이블은 CAN1 -> CAN2 단방향이다.

| CAN ID | 목적 |
|---:|---|
| `0x100` | IGN Status |
| `0x280` | RPM |
| `0x1A0` | Speed/keepalive |
| `0x5A0` | Speed needle/reference |
| `0x288` | Coolant |
| `0x481` | Engine warning |
| `0x390` | legacy body 호환 |
| `0x531` | Turn Status |
| `0x635` | Brightness |

Router monitor는 `0x280`, `0x1A0`, `0x5A0`, `0x288`, `0x100`, `0x531`, `0x481`을 디코딩해 UART log에 요약한다.

#### Safety Bridge

파일: `gateway_safety_bridge.c`

| 입력 | 처리 | 출력 |
|---|---|---|
| CAN1 `0x3A0` | ADAS 상태 저장, active fault 기반 latched DTC 갱신 | CAN2 `0x5D6` gong |

warning/gong 조건:

- ADAS status가 500 ms 이내에 갱신되었고,
- `risk_level >= 2`여야 한다.

현재 출력:

| CAN ID | Field | 조건 |
|---:|---|---|
| `0x5D6` | bit0 gong pulse | `risk_level >= 2` |
| `0x5D6` | byte1 sweep | risk active 동안 00..FF sweep |

`0x480 mMotor_5` mapping은 `protocol_ids.h`에 bit 상수가 있지만, 현재 `gateway_safety_bridge.c`에는 TX 구현이 없다. 따라서 시스템 테스트 기준은 현재 구현인 `0x5D6`을 우선으로 두고, `0x480`은 개선 후보로 관리한다.

#### UDS Server

파일: `gateway_uds_server.c`

| SID | 서비스 | 처리 |
|---:|---|---|
| `0x22` | ReadDataByIdentifier | ADAS DID 응답 |
| `0x14` | ClearDiagnosticInformation | latched DTC clear |
| 기타 | Unsupported | NRC `0x11` |

요청/응답:

| 항목 | 값 |
|---|---|
| Request ID | `0x714` |
| Response ID | `0x77E` |
| ISO-TP scope | Single Frame request/response |

### 7.4 Board C UDS Client 상세설계

파일: `firmware/board_c_uds/board_c_uds/uds_client.c`, `cli_cmd.c`

| 항목 | 설계 내용 |
|---|---|
| 기본 request ID | `0x714` |
| 기본 response ID | `0x77E` |
| CLI 명령 | `read vin`, `read adas`, `read front`, `read rear`, `read fault`, `clear dtc`, `cl_read`, `cl_target`, `can_tx`, `can_stat` |
| Single Frame | PCI type `0x0`, 길이 검증 후 payload decode |
| First Frame | 총 길이 파싱 후 Flow Control CTS 자동 송신 |
| Consecutive Frame | sequence number 검증 후 payload assemble |
| 출력 | raw payload, DID value, ASCII 가능 시 문자열 |

주의:

- `read rpm`, `read speed`, `read temp`는 현재 코드에서 UDS 요청이 아니라 passive CAN listen path로 동작한다.
- `read front`, `read rear`의 pretty decoder는 2-byte 값을 기대하지만, Gateway server는 현재 1-byte cm 값을 반환한다. raw response 확인이 필요하다.

### 7.5 Board D Turn/Body 상세설계

파일: `bcm_input.c`, `bcm_signal.c`, `bcm_can.c`, `bcm_main.c`

| 항목 | 설계 내용 |
|---|---|
| 입력 | active-low left/right/hazard GPIO 또는 UART override |
| IGN 수신 | `0x100 byte5 bit0`, `0x570/0x572 byte0 bit1` |
| 출력 | CAN1 `0x531` Turn Status, `0x635` Brightness |
| 송신 조건 | 기본은 IGN ON일 때만 `0x531` 송신 |
| timeout | IGN frame 500 ms timeout 시 OFF 취급 |

현재 Board D는 door/high-beam/fog/`0x390 mGate_Komf_1`을 생성하지 않는다.

### 7.6 Board E Safety/ADAS 상세설계

파일: `adas_input.c`, `adas_can.c`, `adas_main.c`, `adas_signal.c`

| 항목 | 설계 내용 |
|---|---|
| 입력 | HC-SR04 front/rear distance, CAN speed/IGN |
| 기본 sensor pin | front TRIG `PF15`, front ECHO `PF14`, rear TRIG `PE11`, rear ECHO `PE9` |
| 거리 변환 | echo pulse us를 약 `cm = (us + 29) / 58`로 변환 |
| 출력 | CAN1 `0x3A0 ADAS_Status`, 100 ms |
| speed 참조 | `0x5A0 byte[2] * 2`, legacy `0x1A0 byte[2..3] / 80` |
| timeout | IGN/speed 500 ms timeout 시 speed 0 |

판단 규칙:

| 조건 | 결과 |
|---|---|
| speed >= 40 km/h and front <= 30 cm | front collision, risk 3 |
| speed >= 20 km/h and front <= 50 cm | front collision, risk 2 |
| rear <= 25 cm | rear obstacle, risk 1 |
| HC-SR04 timeout | sensor fault, front/rear fault bitmap, risk 2 |

## 8. 정적 테스트 전략

정적 테스트는 코드를 실행하지 않고 결함을 찾는 활동이다. 이 프로젝트에서는 임베디드 보드 통합 비용이 크기 때문에 정적 검증을 먼저 통과한 변경만 실보드 테스트로 넘긴다.

### 8.1 정적 테스트 항목

| 분류 | 활동 | 대상 | 합격 기준 |
|---|---|---|---|
| 요구사항 리뷰 | 요구사항 ID, 우선순위, 검증 방법 누락 확인 | 본 문서 | 모든 필수 요구사항에 테스트 ID 존재 |
| 설계 리뷰 | CAN ID 충돌, 버스 경계, timeout, task 주기 확인 | 기본/상세설계 | 내부 프레임과 cluster frame 경계가 명확함 |
| 인터페이스 리뷰 | `protocol_ids.h`, `docs/can_db.md`, 코드 상수 일치 확인 | 공통/보드별 헤더/문서 | ID, DLC, byte index 일치 |
| DBC 리뷰 | Golf 6 DBC bit start/scale/offset 확인 | `docs/Golf_6_PQ35.dbc`, encoder | RPM/Speed/Coolant/Turn/Warning mapping 일치 |
| 코드 리뷰 | NULL check, DLC check, timeout, counter overflow 확인 | `common/`, `firmware/` | 방어 코드 존재, magic number는 공통화 |
| 빌드 검증 | 각 보드 CMake Debug 빌드 | Board A/B/C/D/E | warning/error 없이 빌드 |
| 정적 분석 | clang-tidy/cppcheck 또는 STM32CubeIDE analyzer | 사용자 작성 C 코드 | critical/high issue 0건 |
| 문서 검증 | 링크, 테이블, Mermaid 렌더링 확인 | Wiki 문서 | GitHub Wiki에서 깨지지 않음 |

### 8.2 정적 테스트 체크리스트

| ID | 체크 항목 | 방법 |
|---|---|---|
| ST-REQ-001 | 모든 기능 요구사항이 테스트 케이스와 연결되어 있는가 | 추적성 매트릭스 리뷰 |
| ST-ARCH-001 | CAN1/CAN2 역할이 코드와 문서에서 일치하는가 | `README.md`, `architecture.md`, `gateway_router.c` 비교 |
| ST-ARCH-002 | `0x3A0` ADAS 내부 프레임이 CAN2로 기본 포워딩되지 않는가 | `GATEWAY_SAFETY_FORWARD_ADAS_STATUS` 확인 |
| ST-IF-001 | Board A current protocol과 Gateway route table이 일치하는가 | `board_a_engine/MyApp/protocol_ids.h`, `gateway_router.c` 비교 |
| ST-IF-002 | Board D current protocol이 `0x531/0x635` 기준으로 문서화되어 있는가 | `bcm_signal.c`, README 비교 |
| ST-IF-003 | UDS DID 응답 길이가 Board C decoder 기대와 일치하는가 | `gateway_uds_server.c`, `uds_client.c` 리뷰 |
| ST-CODE-001 | 모든 `CAN_BSP_SendTo()` 호출이 len <= 8을 보장하는가 | 코드 리뷰 |
| ST-CODE-002 | 모든 RX handler가 bus, id, dlc를 검증하는가 | 코드 리뷰 |
| ST-CODE-003 | timeout 시 안전한 출력으로 전환되는가 | Board D/E/B timeout 코드 리뷰 |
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
  common \
  firmware/board_a_engine/MyApp \
  firmware/board_b_gateway/app \
  firmware/board_c_uds/board_c_uds \
  firmware/board_d_body/src \
  firmware/board_e_safety/src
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
| 2-board CAN | STM32 2대, CAN transceiver, 120 ohm 2개 | CAN physical layer 검증 |
| Gateway bench | Board A/B/C/D/E, CAN1/CAN2 분리 | Gateway integration |
| Cluster HIL | Gateway bench + VW Golf 6 cluster + bench power | 최종 시스템 검증 |

### 9.3 측정 기준

| 항목 | 목표 |
|---|---|
| CAN bitrate | 500 kbps |
| Engine/IGN/RPM/Speed period | 50 ms +/-20% |
| Coolant/Engine warning/Turn/ADAS period | 100 ms +/-20% |
| UDS response time | 300 ms 이내 |
| Gateway timeout | ADAS 500 ms, Board D/E IGN reference 500 ms |
| CAN error | 정상 시 bus-off 0회, TX busy/error 지속 증가 없음 |
| 계기판 반응 | RPM/Speed/Coolant/Turn/Gong 육안 또는 청각 확인 가능 |

## 10. 테스트 케이스

### 10.1 단위 테스트

| TC ID | 요구사항 | 목적 | 입력 | 기대 결과 |
|---|---|---|---|---|
| TC-UT-CAN-001 | NFR-REL-001 | `CAN_BSP_SendTo()` invalid parameter 처리 | `hcan=NULL`, `data=NULL`, `len=9` | `HAL_ERROR`, error count 증가 |
| TC-UT-CAN-002 | NFR-REL-001 | TX mailbox full 처리 | free mailbox 0 mock | `HAL_BUSY`, busy count 증가 |
| TC-UT-ENG-001 | FR-ENG-003 | `0x280` RPM little-endian payload 검증 | rpm 3500 | byte2-3 raw 14000 LE |
| TC-UT-ENG-002 | FR-ENG-004 | `0x5A0` speed reference 검증 | speed 80 | byte2 = 40 |
| TC-UT-ENG-003 | FR-ENG-005 | `0x288` coolant raw 검증 | coolant 90 | byte1 = 184 |
| TC-UT-ENG-004 | FR-ENG-005 | `0x481` warning bit 검증 | rpm 5000, coolant 115 | bit0, bit1, bit2 set |
| TC-UT-BCM-001 | FR-BCM-002 | `0x531` Turn bit 패킹 검증 | left/right/hazard | byte2 bit0/1/2 set |
| TC-UT-ADAS-001 | FR-ADAS-001 | 전방 충돌 risk 3 판단 | speed 40, front 30 | front collision flag, risk 3 |
| TC-UT-ADAS-002 | FR-ADAS-001 | 전방 충돌 risk 2 판단 | speed 20, front 50 | front collision flag, risk 2 |
| TC-UT-ADAS-003 | FR-ADAS-001 | 후방 장애물 risk 1 판단 | rear 25 | rear obstacle flag, risk 1 |
| TC-UT-ADAS-004 | FR-ADAS-001 | sensor timeout 판단 | front/rear timeout | sensor fault flag, fault bitmap, risk 2 |
| TC-UT-SAF-001 | FR-GW-002 | ADAS diagnostic 저장 | `0x3A0` risk 2 | diag valid, risk/front/rear 저장 |
| TC-UT-SAF-002 | FR-GW-003 | ADAS gong 활성 조건 | recent risk 2 | `0x5D6` bit0 pulse scheduling |
| TC-UT-SAF-003 | FR-GW-004 | 원본 ADAS 포워딩 기본 비활성 | `GATEWAY_SAFETY_FORWARD_ADAS_STATUS=0` | CAN2 `0x3A0` TX 없음 |
| TC-UT-UDS-001 | FR-UDS-002 | DID `0xF410` positive response | ADAS diag set | `07 62 F4 10 flags risk front rear` |
| TC-UT-UDS-002 | FR-UDS-002 | DID `0xF411` current response length | front 30 | `04 62 F4 11 1E` |
| TC-UT-UDS-003 | FR-UDS-004 | Unknown DID NRC | DID `0x9999` | `03 7F 22 31` |
| TC-UT-UDS-004 | FR-UDS-004 | Unsupported SID NRC | SID `0x10` | `03 7F 10 11` |
| TC-UT-UDS-005 | FR-UDS-003 | Clear DTC response | SID `0x14` | `01 54`, dtc bitmap clear |

### 10.2 모듈 테스트

| TC ID | 대상 | 절차 | 기대 결과 |
|---|---|---|---|
| TC-MT-A-001 | Board A CLI | UART 접속 후 `mode uart`, `pedal 50 0`, `status` 입력 | throttle 50, rpm/speed 증가 |
| TC-MT-A-002 | Board A CAN | Board A 단독 CAN monitor 연결 | `0x100/0x280/0x1A0/0x5A0` 50 ms, `0x288/0x481` 100 ms |
| TC-MT-B-001 | Board B init | Board B 부팅 | UART `[GW] Gateway init complete` 출력 |
| TC-MT-B-002 | Board B logger | `log stat`, `log off`, `log on` | 상태 log on/off 동작 |
| TC-MT-B-003 | Board B canlog | `canlog id 280`, `canlog on` | 지정 ID 로그 출력 |
| TC-MT-C-001 | Board C CLI | UART에서 `read adas` 입력 | `0x714 03 22 F4 10` 송신 |
| TC-MT-C-002 | Board C ISO-TP | First Frame 응답 주입 | Flow Control CTS `30 00 00` 자동 송신 |
| TC-MT-D-001 | Board D IGN | IGN off 상태 | `0x531` 송신 없음 |
| TC-MT-D-002 | Board D Turn | `body ign on`, left/right 입력 조작 | `0x531 byte2` bit 변화 |
| TC-MT-D-003 | Board D Brightness | IGN OFF -> ON | `0x635 byte0` 0x00..0x64 fade |
| TC-MT-E-001 | Board E ADAS | front sensor close 조건 생성 | `0x3A0` front cm 감소 |
| TC-MT-E-002 | Board E fault | sensor echo timeout 유도 | `0x3A0` sensor fault flag set |

### 10.3 통합 테스트

| TC ID | 요구사항 | 구성 | 절차 | 기대 결과 |
|---|---|---|---|---|
| TC-IT-CAN-001 | SYS-REQ-003 | Board A + CAN analyzer | Board A 전원 ON | CAN1 500 kbps, Engine frames 주기 정상 |
| TC-IT-CAN-002 | FR-BCM-001 | Board A + D | Board A IGN on 송신 | Board D `0x531` 송신 시작 |
| TC-IT-CAN-003 | FR-BCM-002 | Board A + D + analyzer | left/right/hazard 입력 변경 | `0x531 byte2` 지정 bit 변경 |
| TC-IT-GW-001 | FR-GW-001 | Board A + B + analyzer | throttle 증가 | CAN2 `0x280` RPM raw 증가 |
| TC-IT-GW-002 | FR-GW-001 | Board A + B + analyzer | speed 증가 | CAN2 `0x5A0 byte2` 변화 |
| TC-IT-GW-003 | FR-GW-001 | Board D + B + analyzer | `0x531`, `0x635` 송신 | CAN2 동일 ID 포워딩 |
| TC-IT-ADAS-001 | FR-ADAS-002 | Board E + analyzer | Board E 전원 ON | CAN1 `0x3A0` 100 ms |
| TC-IT-ADAS-002 | FR-GW-002 | Board E + B + analyzer | risk 2 조건 생성 | Gateway safety diag risk 2 |
| TC-IT-ADAS-003 | FR-GW-003 | Board E + B + analyzer | risk 2 조건 생성 | CAN2 `0x5D6` gong pulse/sweep |
| TC-IT-ADAS-004 | FR-GW-004 | Board E + B + analyzer | ADAS active 상태에서 CAN2 확인 | 원본 `0x3A0` 없음 |
| TC-IT-UDS-001 | FR-UDS-001/002 | Board B + C | Board C `read adas` | `0x77E 07 62 F4 10 ...` 응답 |
| TC-IT-UDS-002 | FR-UDS-002 | Board B + C | Board C `read front` | `0x77E 04 62 F4 11 xx` raw 응답 |
| TC-IT-UDS-003 | FR-UDS-002 | Board B + C | Board C `read rear` | `0x77E 04 62 F4 12 xx` raw 응답 |
| TC-IT-UDS-004 | FR-UDS-003 | Board B + C | fault 발생 후 `clear dtc` | `0x77E 01 54`, latched DTC clear |
| TC-IT-UDS-005 | FR-UDS-004 | Board B + C | 미지원 DID 요청 | NRC `0x31` |

### 10.4 시스템 테스트

| TC ID | 요구사항 | 구성 | 절차 | 기대 결과 |
|---|---|---|---|---|
| TC-SYS-001 | SYS-REQ-001 | 전체 보드 + 계기판 | 모든 보드 전원 ON | Gateway log 정상, CAN1/CAN2 traffic 정상 |
| TC-SYS-002 | FR-ENG-003 | 전체 보드 + 계기판 | Board A throttle 증가 | RPM 바늘 상승 |
| TC-SYS-003 | FR-ENG-004 | 전체 보드 + 계기판 | Board A speed 증가 | Speed 관련 계기판 반응 또는 CAN2 `0x5A0` 변화 |
| TC-SYS-004 | FR-BCM-002 | 전체 보드 + 계기판 | 방향지시등 입력 | 계기판 방향지시등 표시 |
| TC-SYS-005 | FR-BCM-003 | 전체 보드 + 계기판 | IGN OFF -> ON | 밝기 frame `0x635` fade/hold |
| TC-SYS-006 | FR-GW-003 | 전체 보드 + 계기판 | ADAS risk 2/3 조건 생성 | `0x5D6` gong 또는 계기판 청각 반응 |
| TC-SYS-007 | FR-UDS-001 | 전체 보드 + PC CLI | `read adas`, `read fault` | 현재 ADAS 상태와 fault bitmap 출력 |
| TC-SYS-008 | NFR-REL-002 | 전체 보드 + 계기판 | Board A 송신 중단 | 500 ms 후 D/E 참조 안전 상태 |
| TC-SYS-009 | SYS-REQ-005 | 전체 보드 + analyzer | ADAS active 상태에서 CAN2 확인 | CAN2에 원본 `0x3A0` 없음 |

### 10.5 인수 테스트

| ID | 시나리오 | 합격 기준 |
|---|---|---|
| AT-001 | 엔진 시뮬레이션 데모 | throttle 조작에 따라 `0x280`, `0x5A0`, 계기판 RPM/Speed 관련 반응이 변한다. |
| AT-002 | Turn/brightness 데모 | IGN ON 후 방향지시등 입력이 CAN `0x531`과 계기판 표시에 반영되고, `0x635` brightness fade가 확인된다. |
| AT-003 | ADAS 경고 데모 | 전방거리 위험 또는 sensor fault 조건에서 `0x3A0`과 `0x5D6`이 생성되고 계기판 gong 또는 warning 반응이 확인된다. |
| AT-004 | UDS 진단 데모 | Board C CLI에서 ADAS DID 조회와 clear DTC가 성공한다. |
| AT-005 | Gateway 안정성 데모 | 전체 구동 5분 동안 bus-off 없이 통계 카운터가 정상 증가한다. |

## 11. 요구사항 추적성 매트릭스

| 요구사항 ID | 기본설계 | 상세설계 | 테스트 케이스 |
|---|---|---|---|
| SYS-REQ-001 | 3, 6.1 | 7 | TC-SYS-001, AT-005 |
| SYS-REQ-002 | 5.1, 6.2 | 7.1, 7.3 | TC-IT-CAN-001, TC-SYS-001 |
| SYS-REQ-003 | 5.1 | 7.1 | TC-IT-CAN-001 |
| SYS-REQ-004 | 6.2 | 7.3 Router | TC-IT-GW-001, TC-IT-GW-003 |
| SYS-REQ-005 | 6.2 | 7.3 Safety Bridge | ST-ARCH-002, TC-SYS-009 |
| FR-ENG-001 | 6.2 Engine to Cluster | 7.2 | TC-MT-A-001 |
| FR-ENG-002 | 5.2 | 7.2 | TC-MT-A-002, TC-IT-CAN-001 |
| FR-ENG-003 | 5.2 | 7.2 | TC-UT-ENG-001, TC-IT-GW-001, TC-SYS-002 |
| FR-ENG-004 | 5.2 | 7.2 | TC-UT-ENG-002, TC-IT-GW-002, TC-SYS-003 |
| FR-ENG-005 | 5.2 | 7.2 | TC-UT-ENG-003, TC-UT-ENG-004 |
| FR-BCM-001 | 6.2 Turn and Brightness | 7.5 | TC-MT-D-001, TC-IT-CAN-002 |
| FR-BCM-002 | 6.2 Turn and Brightness | 7.5 | TC-UT-BCM-001, TC-SYS-004 |
| FR-BCM-003 | 6.2 Turn and Brightness | 7.5 | TC-MT-D-003, TC-SYS-005 |
| FR-ADAS-001 | 6.2 ADAS to Gong and UDS | 7.6 | TC-UT-ADAS-001~004 |
| FR-ADAS-002 | 5.2 | 7.6 | TC-MT-E-001, TC-IT-ADAS-001 |
| FR-GW-001 | 6.2 Engine/Turn to Cluster | 7.3 Router | TC-IT-GW-001~003 |
| FR-GW-002 | 6.2 ADAS to Gong and UDS | 7.3 Safety Bridge | TC-UT-SAF-001, TC-IT-ADAS-002 |
| FR-GW-003 | 6.2 ADAS to Gong and UDS | 7.3 Safety Bridge | TC-UT-SAF-002, TC-IT-ADAS-003, TC-SYS-006 |
| FR-GW-004 | 6.2 ADAS to Gong and UDS | 7.3 Safety Bridge | TC-UT-SAF-003, TC-IT-ADAS-004 |
| FR-UDS-001 | 6.2 ADAS to Gong and UDS | 7.4 | TC-MT-C-001, TC-SYS-007 |
| FR-UDS-002 | 5.4 | 7.3 UDS Server | TC-UT-UDS-001~003, TC-IT-UDS-001~003 |
| FR-UDS-003 | 5.4 | 7.3 UDS Server | TC-UT-UDS-005, TC-IT-UDS-004 |
| FR-UDS-004 | 5.4 | 7.3 UDS Server | TC-UT-UDS-003, TC-UT-UDS-004, TC-IT-UDS-005 |
| NFR-TIM-001 | 5.2 | 7.2 | TC-MT-A-002 |
| NFR-TIM-002 | 5.2 | 7.2, 7.5, 7.6 | TC-IT-GW-003, TC-IT-ADAS-001 |
| NFR-TIM-003 | 5.4 | 7.3, 7.4 | TC-IT-UDS-001 |
| NFR-REL-001 | 7.1 | 7.1 | TC-UT-CAN-001, TC-UT-CAN-002 |
| NFR-REL-002 | 6.2 | 7.3, 7.5, 7.6 | TC-SYS-008 |

## 12. 테스트 수행 기록 양식

~~~~markdown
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
~~~~

## 13. 이슈 및 개선 후보

| ID | 항목 | 영향 | 제안 |
|---|---|---|---|
| IMP-001 | `docs/can_db.md`, `docs/interface_spec.md`, 일부 README가 `0x100` EngineData 또는 `0x390` Body 기준을 포함한다. | 문서 혼동 | 최신 계약을 이 문서 기준으로 통일하고 legacy 항목은 별도 표기 |
| IMP-002 | Board B `protocol_ids.h`에는 `0x480 mMotor_5` bit 상수가 있지만 현재 TX 구현이 없다. | ADAS visual warning 기대와 구현 불일치 | `gateway_safety_bridge.c`에 `0x480` build/send 함수 추가 또는 요구사항을 `0x5D6` 중심으로 조정 |
| IMP-003 | Board A `EngineSim_EncodeSpeed1A0Raw()`와 `speed_1a0_alive`가 현재 main TX path에서 사용되지 않는다. | 문서/코드 가독성 저하 | `0x1A0`을 keepalive로 명시하거나 raw speed 전송으로 복구 |
| IMP-004 | Board C `read front/rear` pretty decoder는 2-byte 값을 기대하지만 Gateway server는 1-byte를 반환한다. | CLI 해석 누락 | Gateway를 2-byte big-endian으로 바꾸거나 Board C decoder를 1-byte로 맞춤 |
| IMP-005 | Board E README의 HC-SR04 pin 설명과 코드 default pin이 다르다. | 배선 실수 가능 | `adas_input.c` 기준 PF15/PF14, PE11/PE9로 문서 통일 또는 compile define으로 명시 |
| IMP-006 | Board D 현재 구현은 door/high-beam/fog/`0x390`을 생성하지 않는다. | 기존 Body 요구사항과 구현 불일치 | `0x531/0x635` 중심으로 요구사항 변경, `0x390`은 향후 확장 |
| IMP-007 | Board B app README는 UDS server 제거라고 설명하지만 실제 `GatewayUdsServer_OnRx()`가 호출된다. | 문서 혼동 | Board B README 업데이트 |
| IMP-008 | Host 단위 테스트 프로젝트가 아직 없다. | 회귀 자동화 부족 | `tests/unit`에 encoder/decoder/UDS/risk test harness 추가 |
| IMP-009 | CAN bus-off 복구 정책이 명시되어 있지 않다. | 장시간 안정성 | HAL CAN error callback, bus-off recovery 설계 추가 |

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
| `Known-Issues` | 13장 이슈 및 개선 후보 |
