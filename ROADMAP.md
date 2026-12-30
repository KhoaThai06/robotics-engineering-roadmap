# Lộ trình 60 Bài — Kỹ sư Robot & Robot Công nghiệp

Mỗi tối **22:00 (Asia/Ho_Chi_Minh)**, một bài học chuyên sâu được bổ sung vào `notes/<track>/YYYY-MM-DD-<slug>.md` và đánh dấu hoàn thành bên dưới.

> Quy ước trạng thái: `- [ ]` chưa học · `- [x]` đã xuất bản ghi chú

---

## Track 01 — Toán học, Động học & Động lực học Robot (`01-kinematics-dynamics`)

- [x] **01.** `01-kinematics-dynamics/01-homogeneous-transforms-se3` — Phép biến đổi thuần nhất SE(3), khung tọa độ & ma trận quay SO(3) *(2026-12-30)* — [Xem bài](notes/01-kinematics-dynamics/2026-12-30-homogeneous-transforms-se3.md)
- [ ] **02.** `01-kinematics-dynamics/02-rotation-representations-quaternions` — Biểu diễn góc quay: Euler, Roll-Pitch-Yaw, Axis-Angle & Quaternion (tránh Gimbal Lock)
- [ ] **03.** `01-kinematics-dynamics/03-forward-kinematics-dh-parameters` — Động học thuận (Forward Kinematics) với bảng Denavit-Hartenberg (Standard & Modified DH)
- [ ] **04.** `01-kinematics-dynamics/04-forward-kinematics-poe-screw-theory` — Động học thuận bằng Product of Exponentials (PoE) & Screw Theory
- [ ] **05.** `01-kinematics-dynamics/05-inverse-kinematics-analytical-6dof` — Động học ngược giải tích (Analytical IK) cho tay máy 6 bậc tự do & cổ tay cầu (Pieper's Solution)
- [ ] **06.** `01-kinematics-dynamics/06-inverse-kinematics-numerical-jacobian` — Động học ngược số: Ma trận Jacobian, Newton-Raphson & Damped Least Squares (Levenberg-Marquardt)
- [ ] **07.** `01-kinematics-dynamics/07-velocity-kinematics-singularities` — Động học vận tốc, phân tích điểm kỳ dị (Singularities) & Manipulability Ellipsoid
- [ ] **08.** `01-kinematics-dynamics/08-trajectory-generation-scurve-splines` — Quy hoạch quỹ đạo khớp & không gian Descartes: Trapezoidal, S-Curve (Jerk-limited) & Cubic/Quintic Splines
- [ ] **09.** `01-kinematics-dynamics/09-robot-dynamics-euler-lagrange` — Động lực học tay máy (Euler-Lagrange & Recursive Newton-Euler): Quán tính, Coriolis & Bù trọng lực

## Track 02 — Điều khiển Chuyển động & Ước lượng Trạng thái (`02-motion-control`)

- [ ] **10.** `02-motion-control/10-cascaded-servo-control-architecture` — Kiến trúc vòng điều khiển Servo 3 tầng: Dòng điện (Torque) → Vận tốc → Vị trí
- [ ] **11.** `02-motion-control/11-pid-anti-windup-derivative-kick` — PID thực chiến trong công nghiệp: Anti-Windup, Derivative-on-Measurement & Lọc thông thấp khâu D
- [ ] **12.** `02-motion-control/12-feedforward-friction-compensation` — Điều khiển Truyền thẳng (Velocity/Acceleration Feedforward) & Bù ma sát tĩnh/động
- [ ] **13.** `02-motion-control/13-state-space-modeling-controllability` — Mô hình hóa Không gian trạng thái (State-Space), tính điều khiển được & quan sát được
- [ ] **14.** `02-motion-control/14-lqr-optimal-control-robotics` — Điều khiển tối ưu LQR (Linear Quadratic Regulator) & chọn ma trận trọng số Q, R
- [ ] **15.** `02-motion-control/15-kalman-filter-sensor-fusion` — Bộ lọc Kalman (KF) tuyến tính: Dung hợp Encoder + IMU giảm nhiễu
- [ ] **16.** `02-motion-control/16-extended-kalman-filter-ekf` — Extended Kalman Filter (EKF) & Unscented Kalman Filter (UKF) cho định vị robot di động
- [ ] **17.** `02-motion-control/17-impedance-admittance-force-control` — Điều khiển lực/mô-men: Impedance Control, Admittance Control & Hybrid Position/Force Control
- [ ] **18.** `02-motion-control/18-model-predictive-control-mpc` — Nhập môn Model Predictive Control (MPC) có ràng buộc cho robot công nghiệp & AMR

## Track 03 — Nhúng, Truyền động & Mạng Truyền thông Công nghiệp (`03-embedded-fieldbus`)

- [ ] **19.** `03-embedded-fieldbus/19-bldc-pmsm-foc-fundamentals` — Động cơ BLDC/PMSM & Điều khiển định hướng từ trường (FOC: Clarke, Park, SVPWM)
- [ ] **20.** `03-embedded-fieldbus/20-industrial-encoders-resolvers` — Cảm biến phản hồi vị trí: Incremental Encoder (x4), Absolute BiSS-C/SSI & Resolver
- [ ] **21.** `03-embedded-fieldbus/21-gearboxes-harmonic-cycloidal-backlash` — Hộp giảm tốc robot công nghiệp: Harmonic Drive, Cycloidal (RV), Planetary & xử lý Backlash
- [ ] **22.** `03-embedded-fieldbus/22-stm32-realtime-control-timers-dma` — Thiết kế vòng điều khiển thời gian thực trên STM32: Timer Interrupt, ADC-DMA & Fixed-Point/FPU
- [ ] **23.** `03-embedded-fieldbus/23-freertos-hard-realtime-patterns` — FreeRTOS cho hệ thống nhúng robot: Priority Inversion, Queue/StreamBuffer & Watchdog an toàn
- [ ] **24.** `03-embedded-fieldbus/24-can-bus-canopen-cia402` — CAN Bus & CANopen CiA 402 (Profile Position, Cyclic Synchronous Position/Velocity/Torque)
- [ ] **25.** `03-embedded-fieldbus/25-ethercat-distributed-clocks` — EtherCAT trong robot công nghiệp: PDO/SDO, cơ chế Frame-on-the-fly & Distributed Clocks (DC)
- [ ] **26.** `03-embedded-fieldbus/26-modbus-rs485-industrial-noise` — RS-485, Modbus RTU/TCP, chống nhiễu EMC, nối đất (Grounding) & cách ly quang/nguồn
- [ ] **27.** `03-embedded-fieldbus/27-industrial-power-braking-regenerative` — Nguồn công suất cho robot: Servo Drive, phanh cơ (Holding Brake) & điện trở xả (Regenerative Braking)
- [ ] **28.** `03-embedded-fieldbus/28-hardware-safety-estop-sto` — An toàn phần cứng: Mạch E-Stop 2 kênh (Dual-Channel), Safety Relay & STO (Safe Torque Off)

## Track 04 — ROS 2 & Mô phỏng Vật lý (`04-ros2-simulation`)

- [ ] **29.** `04-ros2-simulation/29-ros2-dds-architecture-qos` — Kiến trúc ROS 2 & DDS: Nodes, Topics, Services, Actions & cấu hình QoS (Reliability/Durability)
- [ ] **30.** `04-ros2-simulation/30-urdf-xacro-tf2-trees` — Mô tả robot bằng URDF/Xacro & quản lý cây tọa độ động TF2
- [ ] **31.** `04-ros2-simulation/31-ros2-control-hardware-interfaces` — Framework `ros2_control`: Hardware Interface, Controller Manager & Joint Trajectory Controller
- [ ] **32.** `04-ros2-simulation/32-moveit2-motion-planning-pipeline` — MoveIt 2 cho tay máy công nghiệp: SRDF, Planning Scene, OMPL & tránh va chạm tự động
- [ ] **33.** `04-ros2-simulation/33-nav2-autonomous-mobile-robots` — Nav2 Stack cho AGV/AMR: Costmap 2D, Global/Local Planner (Smac/MPPI) & Recovery Behaviors
- [ ] **34.** `04-ros2-simulation/34-simulation-gazebo-mujoco-isaac` — Mô phỏng vật lý robot: So sánh Gazebo, MuJoCo & NVIDIA Isaac Sim (Sim-to-Real Gap)
- [ ] **35.** `04-ros2-simulation/35-ros2-lifecycle-nodes-diagnostics` — ROS 2 Managed Lifecycle Nodes, Parameter Server & giám sát sức khỏe hệ thống
- [ ] **36.** `04-ros2-simulation/36-ros2-realtime-executors-bag` — Tối ưu độ trễ ROS 2: Intra-process Comms, Single/Multi-threaded Executor & debug với `ros2 bag`

## Track 05 — Thị giác Máy, SLAM & Hoạch định Đường đi (`05-perception-slam`)

- [ ] **37.** `05-perception-slam/37-camera-calibration-pinhole-distortion` — Hiệu chuẩn camera công nghiệp: Mô hình Pinhole, thông số nội/ngoại & khử méo ống kính
- [ ] **38.** `05-perception-slam/38-hand-eye-calibration-ax-xb` — Hiệu chuẩn Tay-Mắt (Hand-Eye Calibration `AX = XB`): Eye-in-Hand vs Eye-to-Hand
- [ ] **39.** `05-perception-slam/39-3d-point-clouds-icp-registration` — Xử lý đám mây điểm 3D (Depth Camera/LiDAR): Voxel Filtering, RANSAC & ICP Registration
- [ ] **40.** `05-perception-slam/40-lidar-2d-3d-graph-slam` — Nguyên lý SLAM 2D/3D: Scan Matching, Loop Closure & Pose Graph Optimization
- [ ] **41.** `05-perception-slam/41-graph-search-astar-dstar-lite` — Tìm đường trên lưới/đồ thị: Dijkstra, A*, Weighted A* & D* Lite cho môi trường động
- [ ] **42.** `05-perception-slam/42-sampling-planning-rrt-star-prm` — Hoạch định trong không gian cấu hình (C-Space): PRM, RRT, RRT* & Bi-directional RRT-Connect
- [ ] **43.** `05-perception-slam/43-vision-guided-pick-and-place` — Hệ thống Vision-Guided Robotics (VGR): Fiducial Markers (AprilTag/ArUco), 6D Pose & Bin Picking
- [ ] **44.** `05-perception-slam/44-conveyor-tracking-dynamic-grasping` — Bám băng tải (Conveyor Tracking): Đồng bộ Encoder băng tải với quỹ đạo tay máy công nghiệp

## Track 06 — Robot Công nghiệp, PLC & Tích hợp Cell Tự động (`06-industrial-robotics`)

- [ ] **45.** `06-industrial-robotics/45-industrial-robot-topologies` — So sánh cấu hình robot công nghiệp: 6-Axis Articulated, SCARA, Delta, Cartesian & Cobot
- [ ] **46.** `06-industrial-robotics/46-robot-frames-world-base-tool-user` — Hệ tọa độ vận hành công nghiệp: World, Base, User/WorkObject & Tool Center Point (TCP 4-point calibration)
- [ ] **47.** `06-industrial-robotics/47-motion-types-ptp-lin-circ-blending` — Các lệnh di chuyển công nghiệp: PTP/MoveJ, LIN/MoveL, CIRC/MoveC & Zone/CNT Blending
- [ ] **48.** `06-industrial-robotics/48-plc-integration-iec61131-st` — Tích hợp PLC (IEC 61131-3 Ladder & Structured Text): Handshaking I/O giữa PLC và Robot Controller
- [ ] **49.** `06-industrial-robotics/49-profinet-ethernetip-opcua` — Truyền thông tầng nhà máy: PROFINET, EtherNet/IP & OPC UA cho giám sát MES/SCADA
- [ ] **50.** `06-industrial-robotics/50-end-of-arm-tooling-eoat` — Thiết kế End-of-Arm Tooling (EOAT): Kẹp khí nén, giác hút chân không, kẹp điện & cảm biến lực 6 trục (F/T)
- [ ] **51.** `06-industrial-robotics/51-industrial-safety-iso10218-15066` — Tiêu chuẩn an toàn robot: ISO 10218-1/2, ISO/TS 15066 (Cobot), Performance Level (PLd/PLe) & Light Curtain
- [ ] **52.** `06-industrial-robotics/52-robot-cell-cycle-time-optimization` — Tối ưu thời gian chu kỳ (Cycle Time) Cell robot: Bottleneck, Path Smoothing & Zone Interlocking
- [ ] **53.** `06-industrial-robotics/53-commissioning-fat-sat-checklist` — Quy trình triển khai thực tế: Đánh giá rủi ro, FAT (Factory Acceptance Test), SAT & bảo trì dự đoán

## Track 07 — Phần mềm Robot C++/Python & Hệ thống Thời gian thực (`07-robotics-software`)

- [ ] **54.** `07-robotics-software/54-modern-cpp-eigen-robotics` — C++ hiện đại cho Robotics: RAII, Smart Pointers, `Eigen` cho đại số tuyến tính & tối ưu bộ nhớ
- [ ] **55.** `07-robotics-software/55-lockfree-ringbuffer-deterministic-memory` — Lập trình Real-Time không cấp phát động: Lock-Free Ring Buffer, Memory Pool & tránh Jitter
- [ ] **56.** `07-robotics-software/56-realtime-linux-preempt-rt` — Linux thời gian thực (`PREEMPT_RT`): `SCHED_FIFO`, CPU Isolation, Pinning & đo Latency bằng `cyclictest`
- [ ] **57.** `07-robotics-software/57-behavior-trees-state-machines` — Kiến trúc điều phối tác vụ robot: Finite State Machine (FSM) vs Behavior Trees (`BehaviorTree.CPP`)
- [ ] **58.** `07-robotics-software/58-robot-testing-sil-hil-validation` — Kiểm thử hệ thống robot: Unit Test động học, SIL (Software-in-the-Loop) & HIL (Hardware-in-the-Loop)
- [ ] **59.** `07-robotics-software/59-telemetry-logging-fault-recovery` — Ghi log đen (Black-box Telemetry), chẩn đoán lỗi Servo/Fieldbus & cơ chế phục hồi an toàn
- [ ] **60.** `07-robotics-software/60-capstone-industrial-cell-architecture` — Tổng kết kiến trúc hệ thống trọn gói: Thiết kế 1 Robotic Pick-and-Place Cell hoàn chỉnh từ A–Z
