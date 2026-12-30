# Quy chuẩn Kiến trúc Firmware STM32F1 (`MY_LIB` + SPL V3.6.0)

Tài liệu này cố định cấu trúc dự án và quy ước viết code cho **mọi bài học dùng STM32F103** trong lộ trình này, bám sát kiến trúc thực tế của dự án **Đồ án 1** (`slave1_stm32` / `slave2_stm32`).

- **IDE:** Keil MDK-ARM (`uVision`)
- **Thư viện ngoại vi:** **STM32F10x Standard Peripheral Library (SPL V3.6.0)** (`stm32f10x.h`) — *không* dùng HAL/CubeMX làm mặc định (trừ bài so sánh hệ sinh thái).
- **Xung nhịp chuẩn:** `72 MHz` (`SystemCoreClockUpdate()`), nhịp hệ thống `SysTick` `1 ms` (`1 kHz`).

---

## 1. Cấu trúc thư mục chuẩn

```text
<ten_project_stm32>/
├── KeilC/
│   └── Driver stm32f1/
│       ├── Libraries/
│       │   ├── CMSIS/                      # core_cm3, stm32f10x.h, startup_stm32f10x_md.s
│       │   └── STM32F10x_StdPeriph_Driver/ # rcc, gpio, tim, adc, usart, can, misc...
│       ├── stm32f10x_conf.h
│       ├── stm32f10x_it.h                  # Khai báo trình phục vụ ngắt
│       ├── stm32f10x_it.c                  # Ngắt MỎNG (chỉ gọi callback từ MY_LIB)
│       └── system_stm32f10x.c
├── MDK_ARM/
│   ├── main.h                              # Ánh xạ chân CONG_*, CHAN_* & cấu hình Node
│   ├── main.c                              # Chỉ gọi BSP_KhoiTao(), *_KhoiTao(), while (1)
│   ├── <project>.uvprojx
│   └── <project>.uvoptx
└── MY_LIB/                                 # TOÀN BỘ file chức năng đặt tại đây
    ├── bsp/
    │   ├── bsp_config.h                    # Khởi tạo ngoại vi tập trung (Clock, NVIC, SysTick, GPIO...)
    │   └── bsp_config.c
    ├── led/                                # Ví dụ module đơn giản (bài cơ bản)
    │   ├── led.h
    │   └── led.c
    ├── motor/                              # Ví dụ driver động cơ L298N / cầu H
    │   ├── motor.h
    │   └── motor.c
    ├── encoder/                            # Đọc Encoder TIMx chế độ x4
    │   ├── encoder.h
    │   └── encoder.c
    ├── pid/                                # Thuật toán PID số thuần túy
    │   ├── pid.h
    │   └── pid.c
    ├── control_loop/                       # Vòng kín chạy trong ngắt TIM4
    │   ├── control_loop.h
    │   └── control_loop.c
    └── can_bus/                            # Giao tiếp CAN1
        ├── can_bus.h
        └── can_bus.c
```

### Nguyên tắc tách lớp
1. **`MDK_ARM/main.h`:** Chỉ chứa `#include "stm32f10x.h"`, `<stdint.h>`, định danh Node (`NODE_SLAVE`) và macro ánh xạ chân (`CONG_*`, `CHAN_*`).
2. **`MY_LIB/bsp/bsp_config.*`:** Nơi duy nhất cấu hình phần cứng cấp thấp (`RCC`, `NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2)`, `SysTick_Config`, `GPIO_PinRemapConfig(GPIO_Remap_SWJ_JTAGDisable, ENABLE)`, `TIM`, `ADC`, `USART`, `CAN`).
3. **`MY_LIB/<ten_module>/`:** Mỗi chức năng / driver là **1 thư mục con riêng** gồm cặp file `<ten_module>.h` và `<ten_module>.c`. Không nhét logic xử lý trực tiếp vào `main.c`.
4. **`KeilC/Driver stm32f1/stm32f10x_it.c`:** Ngắt phải **mỏng** — chỉ gọi duy nhất hàm xử lý tương ứng (ví dụ `BSP_TangMs()`, `CAN_NgatNhan()`, `VongPID_NgatTIM4()`).
5. **`MDK_ARM/main.c`:** Ngắn gọn, dễ đọc — chỉ khởi tạo hệ thống và chạy vòng lặp nền không chặn trong `while (1)`.

---

## 2. Quy ước đặt tên & phong cách code

| Thành phần | Quy ước | Ví dụ thực tế (`Do_an_1`) |
| :--- | :--- | :--- |
| Macro cổng GPIO | `CONG_<TEN>` | `CONG_PWM GPIOA`, `CONG_LED GPIOB` |
| Macro chân GPIO | `CHAN_<TEN>` | `CHAN_PWM GPIO_Pin_0`, `CHAN_LED GPIO_Pin_12` |
| Hàm BSP | `BSP_<HanhDong>` | `BSP_KhoiTao()`, `BSP_KhoiTaoGPIO()`, `BSP_LayMs()`, `BSP_TreMs()`, `BSP_BaoLoi()` |
| Kiểu struct module | `<TenModule>_t` | `Motor_t`, `Led_t`, `Encoder_t`, `PID_t` |
| Kiểu enum | `<TenNghia>_t` | `ChieuQuay_t` (`CHIEU_PHANH`, `CHIEU_THUAN`, `CHIEU_NGHICH`) |
| Hàm public module | `<TenModule>_<HanhDong>` | `Motor_KhoiTao()`, `Motor_DatTrangThai()`, `Motor_DatPWM()`, `Motor_Phanh()` |
| Hàm nội bộ trong `.c` | `static` | `static void GhiCCR(...)`, `static uint8_t TinhDuty(...)` |
| Biến toàn cục nội bộ / ngắt | `static` + tiền tố `s_` (`volatile` nếu dùng trong ISR) | `static volatile uint32_t s_he_thong_ms = 0;` |
| Header guard | `#ifndef __<TEN_FILE>_H` | `#ifndef __BSP_CONFIG_H` ... `#endif` |
| Tương thích C++ | Bọc `#ifdef __cplusplus extern "C" { #endif` | Có ở mọi file `.h` |
| Comment trong `.c`/`.h` | **Tiếng Việt không dấu (ASCII)** + Doxygen `/** @file ... @brief ... */` | Tránh lỗi font/encoding khi biên dịch trên Keil C |

---

## 3. Khung `MDK_ARM/main.c` mẫu

```c
/**
 * @file    main.c
 * @brief   Chuong trinh chinh STM32F103: khoi tao he thong va chay vong nen khong chan.
 */

#include "main.h"
#include "bsp_config.h"
#include "control_loop.h"
#include "can_bus.h"

int main(void)
{
    BSP_KhoiTao();
    VongPID_KhoiTao();
    CAN_KhoiTao();

    while (1)
    {
        CAN_XuLyDinhKy();
    }
}
```
