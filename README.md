# TurtleBot3 4WD Firmware

TurtleBot3 Burger 기반 모바일 매니퓰레이터의 구동력과 주행 안정성 확보를 목표로, 기존 2륜 차동 구동 펌웨어를 4륜 차동 구동 구조로 확장한 OpenCR 기반 펌웨어 개발 프로젝트입니다.

## 1. Project Overview

- **목적:** TurtleBot3 Burger 기반 4WD 모바일 매니퓰레이터 구동 펌웨어 개발
- **개발 언어:** C/C++ (Arduino)
- **주요 기술:** OpenCR, DYNAMIXEL SDK, DynamixelWorkbench, ROS 통신, Differential Drive, Odometry
- **주요 하드웨어:** TurtleBot3 Burger 커스텀 4WD 베이스, OpenCR, DYNAMIXEL 모터 4개, OpenMANIPULATOR-X
- **적용 환경:** ROS 기반 UROP 연구용 모바일 매니퓰레이터

## 2. Key Features

- **4WD Motor Control**
  - 기존 좌우 구동축에 전륜 모터 2개를 추가한 4륜 차동 구동
  - 선속도와 각속도를 좌우 구동 모터의 속도 명령으로 변환
  - DYNAMIXEL GroupSyncWrite 기반 전·후륜 속도 명령 동기 전송
  - 4개 모터의 개별 엔코더 및 토크 상태 제어
- **Odometry & Feedback**
  - GroupSyncRead 기반 4개 바퀴의 엔코더 위치 읽기
  - 좌우 바퀴별 전·후륜 회전량 평균을 활용한 이동 거리 및 오도메트리 계산
  - 바퀴별 위치·속도 및 매니퓰레이터 관절 상태 발행
- **Mobile Manipulator Integration**
  - OpenMANIPULATOR의 관절 및 그리퍼 제어
  - 구동부와 매니퓰레이터를 단일 OpenCR 펌웨어에서 제어
  - ROS 속도 명령, 관절 명령, 오도메트리 및 JointState 인터페이스

## 3. Source Code

- [`turtlebot3_with_open_manipulator_core.tar.bz2`](turtlebot3_with_open_manipulator_core.tar.bz2): 수정된 OpenCR 펌웨어 소스코드 압축 파일

### Firmware Structure

압축 파일 내부의 주요 소스코드는 다음과 같습니다.

- `turtlebot3_with_open_manipulator_core.ino`: 메인 펌웨어, ROS 통신, 오도메트리 및 관절 상태 관리
- `turtlebot3_motor_driver.cpp / .h`: 4륜 DYNAMIXEL 속도 제어, 엔코더 읽기 및 구동 모터 설정
- `open_manipulator_driver.cpp / .h`: 매니퓰레이터 관절 및 그리퍼 제어
- `turtlebot3_with_open_manipulator_core_config.h`: 바퀴 수, ROS 인터페이스 및 시스템 설정
- `turtlebot3_with_open_manipulator.h`: 매니퓰레이터 관련 설정 및 헤더

## 4. Development Notes

- 압축 파일을 해제한 후 OpenCR 개발 환경 및 DYNAMIXEL 관련 라이브러리 설치 필요
- 모터 ID, 바퀴 직경, 좌우 바퀴 간격 및 회전 방향은 실제 커스텀 플랫폼과 일치하도록 확인 필요
- 저장소의 펌웨어는 `ros.h`, `ros::NodeHandle` 등 ROS 1 rosserial 기반 인터페이스를 사용하므로, ROS 2 환경에서는 별도 호환 계층 또는 펌웨어 포팅 및 통신 검증 필요
- 실제 적재 상태의 주행 안정성 및 4륜 구동 성능은 실물 플랫폼에서 별도 검증 필요
- 기존 ROBOTIS TurtleBot3 및 OpenMANIPULATOR 펌웨어를 기반으로 수정·확장한 코드임
