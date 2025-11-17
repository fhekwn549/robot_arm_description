# Simple Robot Arm Description

ROS2 Humble 기반 간단한 로봇 팔 시각화 프로젝트

## 프로젝트 구조
- `urdf/`: 로봇 모델 정의 파일
- `launch/`: RViz 실행 파일
- `rviz/`: RViz 설정 파일

## 설치 및 실행 방법

### 1. 필수 요구사항
- ROS2 Humble
- Ubuntu 22.04

### 2. 필요한 패키지 설치
```bash
sudo apt install ros-humble-joint-state-publisher-gui ros-humble-xacro -y
```

### 3. 작업 공간 생성 및 빌드
```bash
mkdir -p ~/robot_arm_ws/src
cd ~/robot_arm_ws/src
git clone https://github.com/fhekwn549/robot_arm_description.git
cd ~/robot_arm_ws
colcon build --symlink-install
source install/setup.bash
```

### 4. 실행
```bash
ros2 launch robot_arm_description display.launch.py
```

## 기능
- 3개의 링크(link1, link2, link3)로 구성된 로봇 팔
- 3개의 회전 관절(joint1, joint2, joint3)
- RViz에서 실시간 3D 시각화
- Joint State Publisher GUI로 각 관절 제어 가능

## RViz 사용법
1. 실행 후 RViz 창에서 **Fixed Frame**을 `base_link`로 설정
2. **Add** 버튼 클릭 > **RobotModel** 추가
3. **RobotModel** > **Description Topic**을  `/robot_description`로 설정
4. Joint State Publisher GUI 창의 슬라이더로 로봇 팔 움직이기

## 구성 요소
- **base_link**: 파란색 원통형 베이스
- **link1**: 빨간색 원통 (joint1으로 Z축 회전)
- **link2**: 초록색 원통 (joint2로 Y축 회전)
- **link3**: 파란색 원통 (joint3으로 Y축 회전)

## 작성자
- 이름: 김민준
- 날짜: 2025.11.18
- 과제: 2주차 과제 - 링크의 간단한 로봇 팔 제작 및 RViz 시각화
