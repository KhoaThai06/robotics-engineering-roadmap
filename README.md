# Robotics & Industrial Robotics Engineering Roadmap

Kho ghi chú học tập có cấu trúc dành cho **Kỹ sư Robot & Robot Công nghiệp (Robotics & Industrial Robotics Engineer)** — mỗi ngày một chủ đề thực chiến (15–20 phút đọc), bao gồm lý thuyết nền tảng, công thức toán học, sơ đồ kiến trúc, code mẫu (C++ / Python / STM32 / ROS 2 / IEC 61131-3 ST), lỗi thường gặp ngoài nhà máy và câu hỏi tự kiểm tra.

## Tiến độ tổng quan

- **Hoàn thành:** `1 / 60` bài
- **Lộ trình chi tiết:** Xem [ROADMAP.md](ROADMAP.md)

| Track | Chủ đề | Tiến độ |
| :--- | :--- | :---: |
| `01-kinematics-dynamics` | Toán học, Động học & Động lực học Robot | 1 / 9 |
| `02-motion-control` | Điều khiển Chuyển động & Ước lượng Trạng thái | 0 / 9 |
| `03-embedded-fieldbus` | Nhúng, Truyền động & Mạng Truyền thông Công nghiệp | 0 / 10 |
| `04-ros2-simulation` | ROS 2 & Mô phỏng Vật lý | 0 / 8 |
| `05-perception-slam` | Thị giác Máy, SLAM & Hoạch định Đường đi | 0 / 8 |
| `06-industrial-robotics` | Robot Công nghiệp, PLC & Tích hợp Cell Tự động | 0 / 9 |
| `07-robotics-software` | Phần mềm Robot C++/Python & Hệ thống Thời gian thực | 0 / 7 |

## Cấu trúc thư mục

```text
robotics-engineering-roadmap/
├── README.md
├── ROADMAP.md
└── notes/
    ├── 01-kinematics-dynamics/
    ├── 02-motion-control/
    ├── 03-embedded-fieldbus/
    ├── 04-ros2-simulation/
    ├── 05-perception-slam/
    ├── 06-industrial-robotics/
    └── 07-robotics-software/
```

## Phương pháp học mỗi tối (15–20 phút)

1. Đọc phần **Mục tiêu & Lý thuyết** để nắm bản chất vật lý và phương trình chính.
2. Chạy thử hoặc phân tích **Ví dụ code thực chiến** để hiểu cách triển khai trên phần cứng / ROS 2.
3. Đọc kỹ mục **Lỗi thường gặp trên robot công nghiệp thực tế** để tránh bẫy khi làm đồ án hoặc đi làm.
4. Tự trả lời **3 câu hỏi kiểm tra** trước khi mở gợi ý đáp án.

## Bài học gần nhất

| Ngày | Track | Chủ đề | Ghi chú |
| :--- | :--- | :--- | :--- |
| 2026-12-30 | `01-kinematics-dynamics` | Phép biến đổi thuần nhất SE(3), khung tọa độ & ma trận quay SO(3) | [Xem bài](notes/01-kinematics-dynamics/2026-12-30-homogeneous-transforms-se3.md) |

## Tài liệu tham khảo xuyên suốt

- Kevin M. Lynch & Frank C. Park — *Modern Robotics: Mechanics, Planning, and Control*
- Bruno Siciliano et al. — *Robotics: Modelling, Planning and Control*
- John J. Craig — *Introduction to Robotics: Mechanics and Control*
- ROS 2 Documentation & MoveIt 2 / Nav2 Documentation
- ISO 10218-1/2 & ISO/TS 15066 (Industrial & Collaborative Robot Safety)
