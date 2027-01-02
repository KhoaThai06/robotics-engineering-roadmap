# Robotics & Industrial Robotics Engineering Roadmap (From Zero)

Kho ghi chú học tập **từ con số 0** dành cho **Kỹ sư Robot & Robot Công nghiệp (Robotics & Industrial Robotics Engineer)** — bắt đầu từ **điện tử cơ bản & vi điều khiển (MCU)**, đi dần qua động cơ, cảm biến, điều khiển PID, truyền thông công nghiệp (CAN/EtherCAT/PLC), toán 3D & động học, ROS 2, thị giác máy cho đến triển khai cell robot thực tế trong nhà máy.

Mỗi tối **22:00 (giờ Việt Nam)** sẽ có 1 bài học mới (15–20 phút đọc), ưu tiên giải thích trực quan bằng ví dụ đời thường trước khi đi vào công thức và code mẫu.

## Tiến độ tổng quan

- **Hoàn thành:** `3 / 66` bài
- **Lộ trình chi tiết:** Xem [ROADMAP.md](ROADMAP.md)

| Giai đoạn | Track | Nội dung chính | Tiến độ |
| :---: | :--- | :--- | :---: |
| 1 | `01-electronics-mcu-basics` | Điện tử cơ bản & Vi điều khiển từ con số 0 | 3 / 12 |
| 2 | `02-actuators-sensors-power` | Động cơ, Cảm biến, Mạch công suất & Cơ khí cơ bản | 0 / 10 |
| 3 | `03-control-theory-from-scratch` | Lý thuyết Điều khiển từ trực quan đến thực chiến | 0 / 10 |
| 4 | `04-industrial-communication` | Truyền thông Robot & Mạng Công nghiệp | 0 / 7 |
| 5 | `05-math-kinematics-dynamics` | Toán học 3D, Động học & Động lực học Robot | 0 / 9 |
| 6 | `06-ros2-perception-planning` | ROS 2, Mô phỏng, Thị giác Máy & Hoạch định Đường đi | 0 / 10 |
| 7 | `07-industrial-robots-plc-cell` | Robot Công nghiệp, PLC & Triển khai Cell Nhà máy | 0 / 8 |

## Cấu trúc thư mục

```text
robotics-engineering-roadmap/
├── README.md
├── ROADMAP.md
├── STM32F1_STANDARD.md
└── notes/
    ├── 01-electronics-mcu-basics/
    ├── 02-actuators-sensors-power/
    ├── 03-control-theory-from-scratch/
    ├── 04-industrial-communication/
    ├── 05-math-kinematics-dynamics/
    ├── 06-ros2-perception-planning/
    └── 07-industrial-robots-plc-cell/
```

## Quy chuẩn kiến trúc STM32F1 (`MY_LIB`)

Mọi bài học và đoạn code thực hành trên **STM32F103** trong lộ trình này đều thống nhất dùng kiến trúc từ **Đồ án 1** (Keil MDK-ARM + **STM32F10x SPL V3.6.0**, tách `KeilC/Driver stm32f1/`, `MDK_ARM/`, và toàn bộ file chức năng đặt trong `MY_LIB/`). Xem chi tiết tại [STM32F1_STANDARD.md](STM32F1_STANDARD.md).

## Phương pháp học mỗi tối (15–20 phút)

1. Đọc phần **Ví dụ đời thường & Giải thích trực quan** để hiểu *tại sao cần khái niệm này*.
2. Xem **Sơ đồ khối** và **Code mẫu** từng dòng (mọi thuật ngữ đều được giải thích ngay lần đầu xuất hiện).
3. Ghi nhớ **Lỗi người mới hay gặp** khi làm mạch/code thật.
4. Tự trả lời **3 câu hỏi tự kiểm tra** trước khi bấm mở gợi ý đáp án.

## Bài học gần nhất

| Bài | Track | Chủ đề | Ghi chú |
| :--- | :--- | :--- | :--- |
| 03 | `01-electronics-mcu-basics` | Lập trình C cho nhúng từ đầu: Kiểu dữ liệu `uint8_t/int32_t`, Bitwise (`& \| ^ << >>`), `volatile` & con trỏ cơ bản | [Xem bài](notes/01-electronics-mcu-basics/03-c-programming-for-embedded.md) |
| 02 | `01-electronics-mcu-basics` | Điện tử căn bản cho robot: Điện áp, Dòng điện, Định luật Ohm, Pull-up/Pull-down & bảo vệ chân GPIO | [Xem bài](notes/01-electronics-mcu-basics/02-basic-electronics-for-robotics.md) |
| 01 | `01-electronics-mcu-basics` | Vi điều khiển (MCU) là gì? CPU, Flash, RAM, Clock và vòng đời 1 dòng code C | [Xem bài](notes/01-electronics-mcu-basics/01-mcu-architecture-from-zero.md) |

## Tài liệu tham khảo xuyên suốt

- STMicroelectronics Reference Manuals & Application Notes (STM32)
- Espressif ESP-IDF Programming Guide (ESP32)
- Elecia White — *Making Embedded Systems*
- Kevin M. Lynch & Frank C. Park — *Modern Robotics* (dùng ở Giai đoạn 5)
- ROS 2 Documentation & ISO 10218-1/2 (dùng ở Giai đoạn 6–7)
