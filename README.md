# 온디바이스 AI · 임베디드 SW

안녕하세요. 카메라로 얻은 정보를 보드의 제어 동작으로 연결하는 온디바이스 AI와 임베디드 소프트웨어를 공부하고 있습니다.

**교육 과정** · KDT AI캠퍼스 온디바이스AI SW개발 1기  
**관심 분야** · 엣지 AI 추론, STM32 펌웨어, 센서·액추에이터 연동

## 주요 프로젝트

### 공공 CCTV 기반 도로 파손 분석

YOLO로 영상 속 도로 파손을 탐지하고 파손 정도를 파악하는 프로젝트입니다. 개별 촬영 영상에서는 파손 부위를 비교적 잘 검출했지만, 공공 CCTV에서는 촬영 각도와 파손 부위까지의 거리가 달라 안정적으로 파악하기 어려웠습니다.

### [STM32 스마트홈](https://github.com/Bushdoor/smarthome)

STM32 보드 한 대에서 온습도·수위·불꽃 센서를 읽고 창문·팬·블라인드 등을 제어하는 스마트홈 모형입니다. [시스템 구성과 구현 정리](https://github.com/SeokHwanKim-98/try/blob/main/README.md)

### [Smart Alarm](https://github.com/SeokHwanKim-98/Project-SmartAlarm) · 비공개

Jetson Nano의 YOLO 탐지 결과에 맞춰 서보모터로 카메라를 움직이는 스마트 CCTV 팀 프로젝트입니다. STM32의 출입 이벤트를 영상과 함께 기록하고, Raspberry Pi 웹 화면에서 실시간 영상과 저장 기록을 확인할 수 있습니다.

## 기술 스택

![C](https://img.shields.io/badge/C-24577C?style=flat&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-24577C?style=flat&logo=python&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-24577C?style=flat)
![YOLO](https://img.shields.io/badge/YOLO-24577C?style=flat)
![OpenCV](https://img.shields.io/badge/OpenCV-24577C?style=flat&logo=opencv&logoColor=white)

- **펌웨어** · STM32F411, STM32 HAL, GPIO, PWM, ADC/DMA, I²C, UART
- **엣지 비전** · Jetson Nano, 객체 탐지와 추적, MJPEG 스트리밍
- **웹·데이터** · Raspberry Pi, PHP, MariaDB
