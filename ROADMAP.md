# Lộ trình 66 Bài từ Con số 0 — Kỹ sư Robot & Robot Công nghiệp

Lộ trình học từ nền tảng **Điện tử & Vi điều khiển** đi lên **Động cơ, Điều khiển, Mạng Công nghiệp, Động học 3D, ROS 2, Thị giác Máy và Triển khai Cell Robot nhà máy**. Mỗi tối **22:00 (Asia/Ho_Chi_Minh)**, một bài học dễ hiểu dành cho người mới được bổ sung vào `notes/<track>/<NN>-<slug>.md` và đánh dấu hoàn thành bên dưới.

> Quy ước trạng thái: `- [ ]` chưa học · `- [x]` đã xuất bản ghi chú

---

## Giai đoạn 1 — Điện tử cơ bản & Vi điều khiển từ con số 0 (`01-electronics-mcu-basics`)

- [x] **01.** `01-electronics-mcu-basics/01-mcu-architecture-from-zero` — Vi điều khiển (MCU) là gì? CPU, Flash, RAM, Clock và vòng đời 1 dòng code C — [Xem bài](notes/01-electronics-mcu-basics/01-mcu-architecture-from-zero.md)
- [x] **02.** `01-electronics-mcu-basics/02-basic-electronics-for-robotics` — Điện tử căn bản cho robot: Điện áp, Dòng điện, Định luật Ohm, Pull-up/Pull-down & bảo vệ chân GPIO — [Xem bài](notes/01-electronics-mcu-basics/02-basic-electronics-for-robotics.md)
- [x] **03.** `01-electronics-mcu-basics/03-c-programming-for-embedded` — Lập trình C cho nhúng từ đầu: Kiểu dữ liệu `uint8_t/int32_t`, Bitwise (`& | ^ << >>`), `volatile` & con trỏ cơ bản — [Xem bài](notes/01-electronics-mcu-basics/03-c-programming-for-embedded.md)
- [ ] **04.** `01-electronics-mcu-basics/04-gpio-digital-io-debouncing` — GPIO Input/Output: Điều khiển LED/Relay, đọc nút nhấn & chống dội phím (Debouncing) bằng phần mềm
- [ ] **05.** `01-electronics-mcu-basics/05-timers-counters-interrupts` — Timer & Ngắt (Interrupt): Tại sao không được dùng `delay()` trong robot và cách tạo chu kỳ lấy mẫu chuẩn
- [ ] **06.** `01-electronics-mcu-basics/06-pwm-signal-and-motor-speed` — Điều chế độ rộng xung (PWM): Nguyên lý Duty Cycle, Tần số PWM & điều khiển tốc độ động cơ DC
- [ ] **07.** `01-electronics-mcu-basics/07-adc-reading-analog-sensors` — Bộ chuyển đổi ADC: Đọc cảm biến analog (biến trở, cảm biến dòng, điện áp pin) & lọc nhiễu trung bình trượt
- [ ] **08.** `01-electronics-mcu-basics/08-uart-serial-debugging` — Giao tiếp UART: Gửi dữ liệu debug lên máy tính, khung truyền dữ liệu (Frame) & chống mất gói tin
- [ ] **09.** `01-electronics-mcu-basics/09-i2c-spi-sensor-buses` — Giao tiếp I2C và SPI: Cách vi điều khiển nói chuyện với cảm biến góc (IMU), màn hình và bộ nhớ ngoài
- [ ] **10.** `01-electronics-mcu-basics/10-dma-and-nonblocking-firmware` — DMA (Direct Memory Access) & kiến trúc firmware không chặn (Non-blocking State Machine)
- [ ] **11.** `01-electronics-mcu-basics/11-stm32-vs-esp32-ecosystem` — Làm quen thực tế STM32 & ESP32: Chọn vi điều khiển nào cho từng bộ phận của robot?
- [ ] **12.** `01-electronics-mcu-basics/12-freertos-basics-for-robots` — Nhập môn FreeRTOS từ con số 0: Task, Delay chuẩn chu kỳ, Queue truyền dữ liệu an toàn giữa các luồng

## Giai đoạn 2 — Động cơ, Cảm biến, Mạch công suất & Cơ khí cơ bản (`02-actuators-sensors-power`)

- [ ] **13.** `02-actuators-sensors-power/13-dc-motor-hbridge-driver` — Động cơ DC & Mạch cầu H (L298N, TB6612, MOSFET): Cách đảo chiều quay và phanh động cơ an toàn
- [ ] **14.** `02-actuators-sensors-power/14-encoders-measuring-speed-position` — Encoder là gì? Đọc xung pha A/B chế độ x4 bằng Timer để đo chính xác vị trí và tốc độ vòng/phút (RPM)
- [ ] **15.** `02-actuators-sensors-power/15-rc-servo-vs-stepper-vs-industrial-servo` — Phân biệt RC Servo, Động cơ Bước (Stepper) và AC/DC Servo công nghiệp — khi nào dùng loại nào?
- [ ] **16.** `02-actuators-sensors-power/16-bldc-pmsm-and-foc-intuitive` — Động cơ không chổi than (BLDC/PMSM) & ý tưởng trực quan về điều khiển FOC
- [ ] **17.** `02-actuators-sensors-power/17-imu-accelerometer-gyroscope-fusion` — Cảm biến IMU (MPU6050/BMI160): Gia tốc kế, Con quay hồi chuyển & bộ lọc bù tính góc nghiêng
- [ ] **18.** `02-actuators-sensors-power/18-distance-sensors-ultrasonic-tof-lidar` — Cảm biến khoảng cách & tránh vật cản: Siêu âm, Hồng ngoại, ToF và LiDAR 2D hoạt động ra sao?
- [ ] **19.** `02-actuators-sensors-power/19-power-supply-battery-protection` — Thiết kế nguồn cho robot: Pin LiPo/24V công nghiệp, mạch hạ áp Buck, tách nguồn logic/động lực & chống sụt áp reset MCU
- [ ] **20.** `02-actuators-sensors-power/20-gearboxes-torque-speed-backlash` — Cơ khí truyền động cho người mới: Tỉ số truyền, Mô-men xoắn, Hộp số hành tinh, Harmonic Drive & độ rơ (Backlash)
- [ ] **21.** `02-actuators-sensors-power/21-industrial-io-24v-relays-optocouplers` — Tín hiệu công nghiệp 24V (PNP/NPN), cách ly quang (Optocoupler) và chống nhiễu điện từ (EMC)
- [ ] **22.** `02-actuators-sensors-power/22-hardware-safety-estop-brakes` — An toàn phần cứng bắt buộc: Nút dừng khẩn cấp E-Stop 2 kênh, phanh cơ (Holding Brake) & Safe Torque Off (STO)

## Giai đoạn 3 — Lý thuyết Điều khiển từ trực quan đến thực chiến (`03-control-theory-from-scratch`)

- [ ] **23.** `03-control-theory-from-scratch/23-open-loop-vs-closed-loop-control` — Điều khiển vòng hở vs vòng kín: Tại sao robot không có phản hồi sẽ luôn chạy lệch?
- [ ] **24.** `03-control-theory-from-scratch/24-pid-intuitive-p-i-d-meaning` — Hiểu PID bằng trực giác đời thường: Vai trò thật sự của P, I, D và cách chỉnh tay (Manual Tuning) từng bước
- [ ] **25.** `03-control-theory-from-scratch/25-digital-pid-on-mcu-anti-windup` — Viết code PID số chạy trên STM32/ESP32: Xử lý bão hòa (Anti-Windup), Derivative Kick & lọc nhiễu khâu D
- [ ] **26.** `03-control-theory-from-scratch/26-cascaded-servo-loops` — Vòng điều khiển Servo 3 tầng (Dòng điện → Vận tốc → Vị trí): Tại sao robot công nghiệp luôn xếp tầng như vậy?
- [ ] **27.** `03-control-theory-from-scratch/27-feedforward-and-friction-comp` — Điều khiển Truyền thẳng (Feedforward) & bù ma sát: Bí quyết giúp robot bám quỹ đạo nhanh mà không bị trễ
- [ ] **28.** `03-control-theory-from-scratch/28-s-curve-trapezoidal-motion-profiles` — Tạo đường cong tăng/giảm tốc mượt: Hình thang (Trapezoidal) & S-Curve giúp robot không giật rung
- [ ] **29.** `03-control-theory-from-scratch/29-system-modeling-transfer-function` — Mô hình hóa động cơ & hàm truyền (Transfer Function) ở mức dễ hiểu cho kỹ sư thực hành
- [ ] **30.** `03-control-theory-from-scratch/30-state-space-and-lqr-basics` — Không gian trạng thái (State-Space) & ý tưởng điều khiển tối ưu LQR cho hệ nhiều biến
- [ ] **31.** `03-control-theory-from-scratch/31-kalman-filter-intuitive-fusion` — Bộ lọc Kalman (KF/EKF) giải thích từ đầu: Ghép Encoder + IMU để ước lượng vị trí mượt và chính xác
- [ ] **32.** `03-control-theory-from-scratch/32-force-impedance-control-intro` — Khi robot chạm vào vật: Điều khiển lực, Impedance Control & Admittance Control

## Giai đoạn 4 — Truyền thông Robot & Mạng Công nghiệp (`04-industrial-communication`)

- [ ] **33.** `04-industrial-communication/33-rs485-and-modbus-rtu` — RS-485 & Modbus RTU từ đầu: Truyền tín hiệu đi xa hàng trăm mét trong nhà máy không sợ nhiễu
- [ ] **34.** `04-industrial-communication/34-can-bus-fundamentals` — CAN Bus căn bản: Khung dữ liệu (ID, DLC, Data), cơ chế phân xử ưu tiên (Arbitration) và điện trở đầu cuối 120 Ω
- [ ] **35.** `04-industrial-communication/35-canopen-cia402-motion` — Giao thức CANopen & chuẩn điều khiển động cơ CiA 402 (Profile Position, CSP/CSV)
- [ ] **36.** `04-industrial-communication/36-ethercat-for-industrial-robots` — EtherCAT là gì? Vì sao gần như mọi robot công nghiệp hiện đại dùng EtherCAT & Distributed Clocks?
- [ ] **37.** `04-industrial-communication/37-ethernet-tcp-udp-mqtt-iot` — Ethernet, TCP/UDP & MQTT: Kết nối robot với phần mềm giám sát PC/Dashboard thời gian thực
- [ ] **38.** `04-industrial-communication/38-profinet-ethernetip-factory-bus` — Truyền thông tầng nhà máy: PROFINET & EtherNet/IP kết nối giữa PLC và Robot Controller
- [ ] **39.** `04-industrial-communication/39-opcua-and-scada-mes-integration` — OPC UA: Chuẩn kết nối dữ liệu từ Robot Cell lên hệ thống giám sát SCADA/MES

## Giai đoạn 5 — Toán học 3D, Động học & Động lực học Robot (`05-math-kinematics-dynamics`)

- [ ] **40.** `05-math-kinematics-dynamics/40-vectors-matrices-2d-3d-frames` — Ôn tập Vector, Ma trận & Khung tọa độ 2D/3D trực quan trước khi học Động học robot
- [ ] **41.** `05-math-kinematics-dynamics/41-homogeneous-transforms-se3` — Phép biến đổi thuần nhất SE(3) & Ma trận quay SO(3): Cách tính tọa độ vật từ Camera sang Tay máy
- [ ] **42.** `05-math-kinematics-dynamics/42-euler-angles-vs-quaternions` — Góc quay Euler, Roll-Pitch-Yaw, hiện tượng khóa khớp (Gimbal Lock) & vì sao Robotics dùng Quaternion
- [ ] **43.** `05-math-kinematics-dynamics/43-forward-kinematics-2dof-to-dh` — Động học thuận (FK) từ tay máy 2 khớp đơn giản đến bảng Denavit-Hartenberg (DH) chuẩn
- [ ] **44.** `05-math-kinematics-dynamics/44-forward-kinematics-poe-screw` — Động học thuận hiện đại bằng Product of Exponentials (PoE) — góc nhìn hình học trực quan
- [ ] **45.** `05-math-kinematics-dynamics/45-inverse-kinematics-geometric-6dof` — Động học ngược (IK) từ hình học phẳng 2 bậc tự do đến tay máy công nghiệp 6 bậc tự do (cổ tay cầu)
- [ ] **46.** `05-math-kinematics-dynamics/46-jacobian-velocity-singularities` — Ma trận Jacobian: Liên hệ vận tốc khớp với đầu kẹp & hiểu điểm kỳ dị (Singularity) làm robot bị khóa
- [ ] **47.** `05-math-kinematics-dynamics/47-numerical-ik-damped-least-squares` — Động học ngược số (Numerical IK) bằng Damped Least Squares khi không có công thức giải tích
- [ ] **48.** `05-math-kinematics-dynamics/48-robot-dynamics-torque-gravity` — Động lực học tay máy (Newton-Euler / Euler-Lagrange): Tính mô-men chọn động cơ & bù trọng lực

## Giai đoạn 6 — ROS 2, Mô phỏng, Thị giác Máy & Hoạch định Đường đi (`06-ros2-perception-planning`)

- [ ] **49.** `06-ros2-perception-planning/49-linux-terminal-cpp-python-setup` — Làm chủ Linux (Ubuntu), CMake & nền tảng C++/Python cần thiết cho kỹ sư phần mềm robot
- [ ] **50.** `06-ros2-perception-planning/50-ros2-concepts-nodes-topics-services` — Nhập môn ROS 2 từ con số 0: Node, Topic, Service, Action và cách các module robot nói chuyện với nhau
- [ ] **51.** `06-ros2-perception-planning/51-urdf-xacro-tf2-visualization` — Tạo mô hình robot bằng URDF/Xacro, hiển thị trên RViz2 và quản lý cây tọa độ TF2
- [ ] **52.** `06-ros2-perception-planning/52-ros2-control-and-simulation` — Framework `ros2_control` & mô phỏng vật lý robot trên Gazebo / MuJoCo trước khi chạy thật
- [ ] **53.** `06-ros2-perception-planning/53-moveit2-arm-motion-planning` — MoveIt 2 cho cánh tay robot: Lập kế hoạch quỹ đạo tránh va chạm tự động
- [ ] **54.** `06-ros2-perception-planning/54-path-planning-astar-rrt` — Thuật toán tìm đường từ trực quan: A* trên bản đồ lưới (AMR) & RRT/RRT* cho tay máy nhiều khớp
- [ ] **55.** `06-ros2-perception-planning/55-mobile-robot-slam-and-nav2` — Robot tự hành AGV/AMR: Nguyên lý SLAM dựng bản đồ 2D & định vị/dẫn đường với Nav2
- [ ] **56.** `06-ros2-perception-planning/56-camera-calibration-opencv-basics` — Thị giác máy công nghiệp từ đầu: Mô hình Pinhole, hiệu chuẩn camera & khử méo ống kính
- [ ] **57.** `06-ros2-perception-planning/57-hand-eye-calibration-pick-place` — Hiệu chuẩn Tay-Mắt (Hand-Eye `AX = XB`) & nhận diện vật thể AprilTag/ArUco cho bài toán gắp thả
- [ ] **58.** `06-ros2-perception-planning/58-conveyor-tracking-3d-pointcloud` — Đám mây điểm 3D (Depth/LiDAR) & bài toán bám băng tải (Conveyor Tracking) trong nhà máy

## Giai đoạn 7 — Robot Công nghiệp, PLC & Triển khai Cell Nhà máy (`07-industrial-robots-plc-cell`)

- [ ] **59.** `07-industrial-robots-plc-cell/59-industrial-robot-types-selection` — Phân loại & chọn robot công nghiệp: 6-Axis Articulated, SCARA, Delta, Cartesian và Cobot
- [ ] **60.** `07-industrial-robots-plc-cell/60-industrial-frames-tcp-calibration` — Hệ tọa độ vận hành thực tế: World, Base, User Frame & quy trình dạy TCP 4 điểm (4-point calibration)
- [ ] **61.** `07-industrial-robots-plc-cell/61-industrial-motion-ptp-lin-circ` — Lệnh chạy robot công nghiệp: PTP/MoveJ, LIN/MoveL, CIRC/MoveC & bo góc mượt (Zone/CNT Blending)
- [ ] **62.** `07-industrial-robots-plc-cell/62-end-of-arm-tooling-eoat` — Thiết kế cơ cấu chấp hành cuối (EOAT): Kẹp khí nén, giác hút chân không, kẹp điện & cảm biến lực 6 trục
- [ ] **63.** `07-industrial-robots-plc-cell/63-plc-basics-ladder-structured-text` — Nhập môn PLC cho kỹ sư robot (IEC 61131-3 Ladder & Structured Text): Bắt tay tín hiệu I/O với Robot
- [ ] **64.** `07-industrial-robots-plc-cell/64-robot-safety-iso10218-15066` — Tiêu chuẩn an toàn nhà máy: ISO 10218, ISO/TS 15066 (Cobot), hàng rào quang (Light Curtain) & PLd/PLe
- [ ] **65.** `07-industrial-robots-plc-cell/65-cycle-time-optimization-interlocking` — Tối ưu Cycle Time dây chuyền: Tìm nút thắt cổ chai, làm mượt quỹ đạo & khóa liên động vùng chung
- [ ] **66.** `07-industrial-robots-plc-cell/66-commissioning-fat-sat-capstone` — Quy trình triển khai thực tế FAT/SAT & bài tổng kết: Thiết kế trọn gói 1 Cell Robot Pick-and-Place công nghiệp
