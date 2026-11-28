# 안녕하세요 👋

온디바이스 AI와 임베디드 소프트웨어 개발을 공부하고 있습니다. STM32 보드에서 센서 입력을 읽고 모터와 디스플레이를 제어하는 펌웨어를 만들었습니다.

**교육 과정** · KDT AI캠퍼스 온디바이스AI SW개발 1기

## 관심 분야

- STM32 기반 임베디드 펌웨어
- 센서·액추에이터 연동과 주변장치 제어
- 엣지 디바이스에서의 AI 추론

## 기술 스택

| 분야 | 기술 |
| --- | --- |
| 펌웨어 | C · STM32F411 · STM32 HAL |
| 주변장치 제어 | GPIO · 타이머 PWM · ADC/DMA · I²C · UART |
| 컴퓨터 비전 | YOLO |

## 프로젝트

| 프로젝트 | 주요 내용 | 기술 |
| --- | --- | --- |
| 공공 CCTV 기반 도로 파손 분석 | 공공 CCTV 영상에서 도로 파손 정도를 파악하는 프로젝트 | YOLO |
| [STM32 스마트홈](https://github.com/Bushdoor/smarthome)<br>[구현 정리](https://github.com/SeokHwanKim-98/try/blob/main/README.md) | STM32 보드 한 대에서 온습도·수위·불꽃 센서와 창문·팬·블라인드 등의 장치를 함께 제어하는 스마트홈 모형 | C · STM32 HAL · PWM · ADC/DMA |
| [Smart Alarm](https://github.com/SeokHwanKim-98/Project-SmartAlarm) (비공개) | YOLO로 객체를 탐지하고 서보모터로 카메라를 회전시켜 대상을 추적하는 스마트 CCTV 팀 프로젝트. 출입 센서 이벤트에 따라 영상을 기록하고 웹에서 조회·제어 | YOLO · Jetson Nano · STM32 · Raspberry Pi · 서보모터 |

### 도로 파손 분석에서 확인한 한계

개별 촬영 영상에서는 파손 부위를 비교적 잘 검출했습니다. 공공 CCTV 영상에 적용했을 때는 촬영 각도와 파손 부위까지의 거리 등 촬영 조건이 달라, 파손 정도를 안정적으로 파악하기 어려웠습니다.
