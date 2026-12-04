# STM32 ADC-PWM-UART 제어 시스템

ADC로 입력받은 아날로그 전압을 DMA로 수집하고, 입력 전압에 따라 PWM 듀티비, LED 상태 및 UART 출력 정보를 제어하는 임베디드 시스템이다.

## 1. 개발 환경

- MCU: STM32F103RB (NUCLEO-F103RB)
- IDE: Visual Studio Code + PlatformIO
- Framework: STM32Cube HAL
- 시뮬레이션: Proteus (STM32F103C8)
- 측정 장비: Analog Discovery 2
- 시스템 클럭: 64 MHz

## 2. 사용 주변장치 및 주요 설정

| 주변장치 | 주요 설정 | 기능 |
|---|---|---|
| ADC | 12-bit, 2채널, 채널당 1 kHz | 아날로그 입력 측정 |
| PWM | TIM1, 20 kHz, PSC=0, ARR=3199 | 입력 전압에 따른 듀티비 제어 |
| UART | USART2, 115200 bps, 8N1 | ADC 값, PWM 듀티비, 상태 출력 |
| DMA | Circular Mode, 128개 데이터 버퍼 | ADC 데이터 자동 수집 |
| GPIO | PA5, PA6 | 경고 LED 및 샘플링 주기 측정 |
| TIM3 | PSC=63, ARR=999 | 1 kHz ADC 변환 트리거 |

## 3. 동작 요약

1. TIM3에서 1 ms 주기로 ADC 변환을 트리거한다.
2. ADC는 PA0 및 PA1의 아날로그 입력을 측정하고 DMA를 통해 데이터를 저장한다.
3. DMA Half/Full Complete Callback에서 채널별 ADC 평균값을 계산한다.
4. PA0의 ADC 평균값에 비례하여 PA8의 PWM 듀티비를 제어한다.
5. ADC 평균값이 3103 이상이면 PA5의 경고 LED를 점등한다.
6. UART를 통해 ADC 값, PWM 듀티비 및 NORMAL/WARNING 상태를 출력한다.
7. PA6의 토글 신호를 이용하여 ADC 트리거 주기를 검증한다.

## 4. 핀 구성

| 핀 | 기능 |
|---|---|
| PA0 | ADC 입력 CH0 및 제어 입력 |
| PA1 | ADC 입력 CH1 |
| PA2 | USART2 TX |
| PA3 | USART2 RX |
| PA5 | 경고 LED |
| PA6 | ADC 트리거 주기 측정 |
| PA8 | TIM1 PWM 출력 |

## 5. 실보드 및 Proteus 코드 구분

| 구분 | 파일 위치 | PWM 극성 |
|---|---|---|
| 실보드용 | Core/Src/main.c | TIM_OCPOLARITY_HIGH |
| 시뮬레이션용 | Proteus/main.c | TIM_OCPOLARITY_LOW |

실보드와 Proteus에서 PWM 출력 극성 차이가 발생하여 각각의 환경에 맞는 코드를 분리하였다.

최신 Proteus 회로도는 Proteus 폴더에 포함되어 있다.

## 6. 빌드 및 실행 방법

### 실보드

- PlatformIO에서 기본 프로젝트를 빌드한다.
- ST-LINK를 이용하여 NUCLEO-F103RB에 업로드한다.
- 시리얼 모니터에서 115200 bps로 UART 출력을 확인한다.

### Proteus

- 기존 Core/Src/main.c를 백업한다.
- Proteus/main.c를 Core/Src/main.c에 적용한 후 빌드한다.
- Proteus 폴더의 STM32F103R_ArduinoPinmap.pdsprj를 실행한다.
- STM32F103C8의 Program File에 빌드된 firmware.elf를 지정한다.
- 시뮬레이션 완료 후 실보드용 HIGH 코드를 복원한다.

빌드 산출물은 GitHub 저장소에 포함하지 않았다. Proteus 시뮬레이션은 STM32 모델을 지원하는 실행 환경이 필요하다.

## 7. 실보드 측정 결과

| 입력 전압 설정값 | PWM 주파수 | PWM 듀티비 | LED 상태 |
|---|---:|---:|---|
| 0.99 V | 19.995 kHz | 31.523% | OFF |
| 1.98 V | 19.993 kHz | 61.527% | OFF |
| 2.97 V | 19.994 kHz | 91.500% | ON |

- ADC 트리거 주기: 약 1.00055 ms
- ADC 트리거 주파수: 약 999.46 Hz
- UART 통신 및 경고 LED 연동 동작 확인 완료

## 8. 개발 이력

| 커밋 ID | 구현 내용 |
|---|---|
| c24f874 | 초기 ADC, DMA, PWM, UART, GPIO 기능 연동 |
| 7704cd0 | Proteus 시뮬레이션 검증 및 PWM 극성 수정 |
| d806c0c | ADC 샘플링 주기 측정 및 실보드용 PWM 극성 복원 |
| e1b6d81 | 최신 Proteus 회로 및 시뮬레이션용 코드 등록 |

## 9. 시연 동영상

- YouTube 링크: https://youtu.be/mHjmYD-nXwA
- 영상 길이: 4분 51초
- 공개 방식: 비공개 (담당 교수님에게 시청 권한 공유)
