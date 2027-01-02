# 03. Lập trình C cho nhúng từ đầu: Kiểu dữ liệu `uint8_t/int32_t`, Bitwise (`& | ^ << >>`), `volatile` & con trỏ cơ bản

- **Giai đoạn 1:** `01-electronics-mcu-basics` — Điện tử cơ bản & Vi điều khiển từ con số 0
- **Thời lượng đọc:** ~18 phút

---

## Mục tiêu bài học

- Hiểu vì sao lập trình nhúng (*Embedded C*) dùng kiểu dữ liệu cố định độ rộng (`uint8_t`, `int16_t`, `uint32_t`) thay vì dùng `int` chung chung như khi học C trên máy tính.
- Thành thạo 6 phép toán thao tác bit (**Bitwise**: `&`, `|`, `^`, `~`, `<<`, `>>`) và **4 công thức vàng** để bật, tắt, đảo và đọc từng bit trong thanh ghi hoặc biến cờ trạng thái.
- Hiểu bản chất của từ khóa **`volatile`** để trình biên dịch không tối ưu hóa nhầm biến dùng chung với ngắt (**ISR**) hoặc phần cứng.
- Nắm vững **con trỏ cơ bản (`&`, `*`, `->`)** để đọc hiểu và tự viết các driver chuẩn `MY_LIB` trên STM32F103.

---

## 1. Hiểu từ con số 0: Tại sao code C cho Robot khác code C trên máy tính?

Khi viết chương trình C trên máy tính PC (*"Hello World"*, giải phương trình), máy tính có tới hàng **GB RAM** (hàng tỷ byte) và hệ điều hành Windows/Linux đứng sau lo liệu mọi thứ. Bạn khai báo `int x = 5;` thì mất 4 byte hay 8 byte cũng chẳng ai để ý.

Nhưng trên vi điều khiển cho robot như **STM32F103C8T6**, toàn bộ bộ nhớ RAM chỉ có **20 KB** (20.480 byte — nhỏ hơn cả một bức ảnh chụp màn hình!). Hơn nữa, code C trên MCU còn phải làm 3 việc mà code PC ít khi đụng tới:
1. **Tiết kiệm từng byte RAM** và biết chính xác giới hạn số học để không bị **tràn số (Overflow)** khi đếm xung encoder hay đo thời gian.
2. **Bật/tắt từng công tắc điện nhỏ xíu (`1 bit`)** bên trong các **Thanh ghi (Register)** điều khiển chân chip.
3. **Làm việc với ngắt phần cứng** — nơi giá trị biến có thể tự động thay đổi bất ngờ bên ngoài luồng chạy chính của hàm `main()`.

---

## 2. Kiểu dữ liệu cố định trong `<stdint.h>` (`uint8_t`, `int16_t`, `uint32_t`)

### 2.1. Vấn đề của `int` truyền thống

Trong chuẩn ngôn ngữ C, kiểu `int` **không cố định kích thước**:
- Trên chip 8-bit như Arduino Uno (`ATmega328P`), `int` chỉ có **2 byte (16 bit)** (từ `-32.768` đến `32.767`).
- Trên chip 32-bit như **STM32F103**, `int` lại có **4 byte (32 bit)** (từ khoảng `-2,14 tỷ` đến `+2,14 tỷ`).

Nếu bạn viết một đoạn code đọc cảm biến dùng `int` rồi mang từ STM32 sang chip khác (hoặc truyền gói tin qua UART/CAN giữa hai bo mạch khác nhau), dữ liệu rất dễ bị lệch kích thước hoặc tràn số âm dương.

### 2.2. Giải pháp chuẩn công nghiệp: Thư viện `<stdint.h>`

Thay vì đoán kích thước của `int`, kỹ sư nhúng luôn `#include <stdint.h>` để dùng tên kiểu dữ liệu **nói thẳng số bit và dấu ngay trong tên gọi**:
- **`u`** (*unsigned*): Không dấu (chỉ lưu số dương từ `0` trở lên). Không có `u` nghĩa là **có dấu (*signed*)** (lưu được cả số âm lẫn số dương).
- **`8 / 16 / 32`**: Độ rộng chính xác theo **bit** (`1 byte = 8 bit`).
- **`_t`**: Ký hiệu chuẩn (*type*) của kiểu dữ liệu.

Với `N` là số bit, miền giá trị biểu diễn được tính theo công thức:

```math
\text{Unsigned (không dấu): } [0,\ 2^{N} - 1]
```

```math
\text{Signed (có dấu, bù 2): } [-2^{N-1},\ 2^{N-1} - 1]
```

| Kiểu dữ liệu | Kích thước | Miền giá trị chính xác | Ví dụ ứng dụng thực tế trên Robot |
| :--- | :--- | :--- | :--- |
| `uint8_t` | 1 byte (8 bit) | `0` đến `255` | Độ sáng LED (`0..100%`), byte dữ liệu UART/CAN, biến chứa 8 cờ trạng thái |
| `int8_t` | 1 byte (8 bit) | `-128` đến `+127` | Lệnh tốc độ nhỏ có chiều âm/dương (`-100%` đến `+100%`) |
| `uint16_t` | 2 byte (16 bit) | `0` đến `65.535` | Giá trị **ADC 12-bit** (`0..4095`), giá trị thanh ghi **PWM Timer** (`ARR`/`CCR`) |
| `int16_t` | 2 byte (16 bit) | `-32.768` đến `+32.767` | Dữ liệu thô từ cảm biến góc **IMU** (gia tốc kế, con quay hồi chuyển) |
| `uint32_t` | 4 byte (32 bit) | `0` đến `4.294.967.295` | Bộ đếm thời gian hệ thống `s_he_thong_ms` (đếm được ~49,7 ngày không tràn!) |
| `int32_t` | 4 byte (32 bit) | `-2.147.483.648` đến `+2.147.483.647` | Tổng xung **Encoder** tích lũy nhiều vòng (quay tiến cộng, quay lùi trừ) |

### 2.3. Hiện tượng Tràn số (Integer Overflow) & Mẹo trừ thời gian không lỗi

Hãy tưởng tượng **đồng hồ công-tơ-mét xe máy** chỉ có 4 chữ số (`0000` đến `9999`): khi đi đến `9999` mà chạy thêm `1 km`, nó quay vòng về `0000`. Kiểu số nguyên trong MCU hoạt động y hệt vậy!
- Nếu biến `uint8_t x = 255;` rồi bạn cộng `x = x + 1;`, kết quả sẽ nhảy về **`0`** (không báo lỗi!).
- Nếu biến `uint8_t dem = 0;` rồi bạn trừ `dem = dem - 1;`, kết quả nhảy vọt lên **`255`**! (Rất nguy hiểm nếu bạn dùng biến `uint` để tính sai số vị trí khi robot chạy lùi).

> **Mẹo vàng đo thời gian bằng `uint32_t`:** Khi kiểm tra xem đã trôi qua `100 ms` chưa bằng bộ đếm `s_he_thong_ms` (`uint32_t`), luôn viết phép trừ không dấu `(uint32_t)(hien_tai - moc_thoi_gian) >= 100U` thay vì `hien_tai >= moc_thoi_gian + 100U`. Nhờ tính chất quay vòng của phép trừ không dấu 32-bit, ngay cả ở giây phút `s_he_thong_ms` tràn từ `0xFFFFFFFF` về `0` sau 49,7 ngày chạy liên tục, phép trừ hiệu số vẫn cho kết quả chính xác tuyệt đối!

---

## 3. Thao tác Bitwise (`&`, `|`, `^`, `~`, `<<`, `>>`) — Bảng cầu dao của vi điều khiển

### 3.1. Ví dụ trực quan: Bảng cầu dao 8 công tắc

Hãy hình dung một biến `uint8_t trang_thai` (8 bit) hay một **thanh ghi 32-bit** của STM32 giống như **một bảng điện có 8 (hoặc 32) công tắc đánh số từ phải sang trái (`Bit 0` đến `Bit 7`)**:
- `Bit 0` gọi là **LSB** (*Least Significant Bit* — bit thấp nhất, nằm ngoài cùng bên phải).
- `Bit 7` (với byte) gọi là **MSB** (*Most Significant Bit* — bit cao nhất, nằm ngoài cùng bên trái).

Trong hệ nhị phân (`0b...`) và hệ thập lục phân (`0x...` — cứ **4 bit** gom thành **1 ký tự Hex** từ `0..9, A..F`):

```text
Bit thu:       7   6   5   4     3   2   1   0
Nhi phan:    [ 0   0   0   1     0   1   0   1 ]   -> 0b00010101
He Hex:      [       1       ] [       5       ]   -> 0x15  (gia tri thap phan = 16 + 4 + 1 = 21)
```

**Vấn đề thực tế:** Trên bảng điện có 8 thiết bị (Bit 0 = LED nguồn, Bit 1 = Quạt, Bit 2 = Còi...). Giả sử quạt (Bit 1) đang bật (`0b00000010`). Bây giờ bạn muốn bật thêm còi (Bit 2).
- Nếu bạn viết `trang_thai = 0b00000100;`, còi bật lên nhưng **quạt bị tắt mất** vì bạn ghi đè cả 8 công tắc!
- Ta cần các phép toán **Bitwise** để sửa **chỉ đúng 1 bit mong muốn** mà **giữ nguyên 7 bit còn lại**.

### 3.2. 6 phép toán Bitwise cơ bản

| Phép toán | Tên gọi | Quy tắc dễ nhớ trên từng cặp bit | Ví dụ (`a = 0b1010`, `b = 0b1100`) |
| :--- | :--- | :--- | :--- |
| `&` | **AND** (Và) | Cả hai cùng bằng `1` mới ra `1` (dùng để **xóa bit** hoặc **đọc bit**) | `a & b = 0b1000` |
| `\|` | **OR** (Hoặc) | Chỉ cần một bên bằng `1` là ra `1` (dùng để **bật bit**) | `a \| b = 0b1110` |
| `^` | **XOR** (Hoặc loại trừ) | Hai bit khác nhau ra `1`, giống nhau ra `0` (dùng để **đảo bit**) | `a ^ b = 0b0110` |
| `~` | **NOT** (Đảo bit) | Lật ngược toàn bộ `0 -> 1` và `1 -> 0` | `~0b00001010 = 0b11110101` |
| `<<` | **Dịch trái** (Left Shift) | Đẩy các bit sang trái `k` bước, thêm `0` vào bên phải (tương đương nhân `2^k`) | `1U << 3 = 0b00001000` (`0x08`) |
| `>>` | **Dịch phải** (Right Shift) | Đẩy các bit sang phải `k` bước (tương đương chia `2^k` với số không dấu) | `0b1000 >> 2 = 0b0010` (`2`) |

> **Phân biệt cực kỳ quan trọng:** `&` / `|` (1 ký tự) là **Bitwise** thao tác từng bit; còn `&&` / `||` (2 ký tự) là **Logic** dùng trong `if (a > 0 && b > 0)` chỉ trả về Đúng (`1`) hoặc Sai (`0`). Nhầm `&` thành `&&` là lỗi kinh điển của người mới!

### 3.3. 4 công thức vàng thao tác Bit (Mọi kỹ sư nhúng đều thuộc lòng)

Gọi `k` là vị trí bit cần thao tác (tính từ `0`), ta tạo mặt nạ (*Bitmask*) chỉ có đúng bit `k` bằng `1` là `(1U << k)`:

1. **Bật bit `k` lên `1` (Set bit):** Dùng phép OR `|=`
   ```c
   reg |= (1U << k);    /* Bit k thanh 1, cac bit khac giu nguyen */
   ```
2. **Tắt bit `k` về `0` (Clear bit):** Dùng phép AND `&=` với đảo bit `~`
   ```c
   reg &= ~(1U << k);   /* ~(1U << k) co bit k = 0, cac bit khac = 1 -> chi xoa bit k */
   ```
3. **Đảo trạng thái bit `k` (Toggle bit):** Dùng phép XOR `^=`
   ```c
   reg ^= (1U << k);    /* Dang 0 thanh 1, dang 1 thanh 0 */
   ```
4. **Kiểm tra bit `k` đang là `1` hay `0` (Read/Check bit):** Dùng phép AND `&`
   ```c
   if ((reg & (1U << k)) != 0U)
   {
       /* Bit k dang bat (muc 1) */
   }
   ```

Trên thực tế, chính thư viện **STM32F10x SPL V3.6.0** cũng dùng đúng kỹ thuật dịch bit này! Khi bạn viết `CHAN_LED_CANH_BAO` là `GPIO_Pin_12`, bên trong file `stm32f10x_gpio.h` hãng ST định nghĩa:
`#define GPIO_Pin_12 ((uint16_t)0x1000)` — chính xác là `1 << 12` (bit thứ 12 bằng `1`)! Vì vậy bạn thậm chí có thể bật cùng lúc 2 chân bằng phép OR: `GPIO_SetBits(GPIOB, GPIO_Pin_12 | GPIO_Pin_13);`.

---

## 4. Từ khóa `volatile` — Khi trình biên dịch "thông minh quá mức"

### 4.1. Ví dụ trực quan: Người bảo vệ hay nhớ tắt

Khi bạn nhấn nút **Build** trên Keil MDK-ARM, trình biên dịch (*Compiler*) có nhiệm vụ biến code C thành mã máy chạy thật nhanh (**Tối ưu hóa — Optimization**).

Hãy tưởng tượng trong chương trình robot có đoạn code chờ cờ báo từ ngắt `SysTick` (`1 ms` tăng 1 lần):

```c
static uint32_t s_he_thong_ms = 0;   /* THIEU tu khoa volatile! */

/* Ham nay nam trong ngat SysTick (chay ngam moi 1 ms) */
void BSP_TangMs(void)
{
    s_he_thong_ms++;
}

/* Ham nay chay trong main() */
void ChoDu100Ms(void)
{
    uint32_t moc = s_he_thong_ms;
    while ((s_he_thong_ms - moc) < 100U)
    {
        /* Cho doi... */
    }
}
```

Khi bật tối ưu hóa (ví dụ `-O2`), **Compiler** chỉ nhìn vào hàm `ChoDu100Ms()` và thấy: *"Ủa, trong vòng `while` này không hề có dòng code nào sửa biến `s_he_thong_ms` cả! Tội gì mỗi vòng lặp phải chạy ra tận RAM đọc lại cho chậm?"*. Thế là Compiler tạo mã máy chỉ đọc `s_he_thong_ms` **đúng 1 lần đầu tiên**, cất vào thanh ghi nội của CPU rồi lặp vô tận mãi mãi với giá trị cũ — dù bên ngoài ngắt `SysTick` vẫn tăng biến `s_he_thong_ms` trong RAM đều đặn mỗi `1 ms`! **Robot bị treo cứng ngay tại chỗ.**

### 4.2. Sức mạnh của `volatile`

Khi thêm `volatile` (*"dễ bay hơi / có thể biến đổi bất ngờ"*):

```c
static volatile uint32_t s_he_thong_ms = 0;
```

Từ khóa `volatile` là lời dặn dò nghiêm khắc gửi tới Compiler:
> **"Biến này có thể bị phần cứng hoặc ngắt thay đổi bất cứ lúc nào mà dòng code hiện tại không biết. Cấm tuyệt đối không cache giá trị cũ — mỗi lần nhắc tới nó, BẮT BUỘC phải đọc/ghi trực tiếp vào ô nhớ RAM hoặc thanh ghi thực!"**

### 4.3. 3 trường hợp BẮT BUỘC phải dùng `volatile`

1. **Biến toàn cục / biến `static` dùng chung giữa Ngắt (ISR) và `main()`** (như `s_he_thong_ms`, bộ đếm xung phần mềm, cờ báo nhận xong gói tin UART/CAN).
2. **Thanh ghi phần cứng ánh xạ bộ nhớ (Memory-Mapped I/O):** Trong thư viện `core_cm3.h` của STM32, ST định nghĩa `#define __IO volatile`. Mọi thanh ghi ngoại vi như `GPIOA->IDR` (đọc chân vào) hay `TIM2->CNT` (bộ đếm encoder) đều mang chữ `__IO` (`volatile`) để CPU luôn đọc tín hiệu điện thật chứ không đọc bản lưu cũ.
3. **Biến dùng để tạo vòng lặp trễ thủ công hoặc chia sẻ giữa nhiều luồng** (khi chưa dùng mutex/queue của RTOS).

---

## 5. Con trỏ cơ bản (`&`, `*`, `->`) trong Driver STM32 (`MY_LIB`)

Đừng sợ con trỏ! Hãy nhìn con trỏ bằng một ví dụ cực kỳ đời thường:

- Mỗi biến trong RAM giống như **một ngôi nhà** nằm trên dãy phố đánh số địa chỉ (`0x20000000`, `0x20000004`...).
- **Toán tử `&` (Lấy địa chỉ):** Trả về **số nhà** nơi biến đang ở.
- **Biến con trỏ (`uint8_t *p`):** Là một tờ giấy **chỉ ghi số nhà** (trên STM32F103 kiến trúc 32-bit, mọi con trỏ đều chiếm `4 byte` để lưu địa chỉ 32-bit).
- **Toán tử `*` (Giải tham chiếu — Dereference):** Đi theo số nhà ghi trên tờ giấy, **mở cửa bước vào xem hoặc sửa đồ bên trong ngôi nhà đó**.

### 5.1. Tại sao driver `MY_LIB` luôn truyền con trỏ (`Motor_t *`, `Led_t *`)?

So sánh 2 cách viết hàm tăng biến đếm:

- **Truyền tham trị (Pass-by-Value — Photo tờ giấy):**
  Bạn photo giá trị biến `so_xung` đưa cho hàm. Hàm sửa trên bản photo xong vứt đi, biến `so_xung` gốc **không hề thay đổi**.
- **Truyền con trỏ (Pass-by-Pointer — Đưa chìa khóa nhà):**
  Bạn đưa địa chỉ `&so_xung` cho hàm (`int32_t *p_xung`). Hàm dùng `*p_xung = *p_xung + 1;` để sửa thẳng vào bản gốc trong RAM.

Khi điều khiển nhiều động cơ hoặc nhiều đèn LED trên robot, ta gom thông tin của mỗi thiết bị vào một **Struct** (ví dụ `TrangThaiRobot_t` gồm cổng GPIO, chân GPIO, biến bitmask cờ lỗi). Khi truyền con trỏ struct `TrangThaiRobot_t *tt` vào hàm:
1. **Không phải copy** cả cục struct nặng nề vào Stack (tiết kiệm RAM và thời gian CPU).
2. **Sửa được trực tiếp** trạng thái của đúng thiết bị đó (`tt->co_trang_thai |= ...`). Lưu ý: với biến struct thường ta dùng dấu chấm (`.`), còn với **con trỏ trỏ tới struct** ta dùng mũi tên **`->`** (viết tắt của `(*tt).co_trang_thai`).
3. **Nói chuyện thẳng với thanh ghi phần cứng:** Trong STM32, tên cổng `GPIOB` thực chất chính là một **con trỏ trỏ tới địa chỉ vật lý cố định** của khối phần cứng Port B trong chip (`#define GPIOB ((GPIO_TypeDef *) 0x40010C00)`).

```mermaid
flowchart LR
    A["Con tro trong main: &s_trang_thai"] -->|"Truyen dia chi (4 byte)"| B["Ham driver: TrangThai_BatCo(tt, co)"]
    B -->|"Toan tu -> sua du lieu goc"| C["Bien struct s_trang_thai trong SRAM"]
    B -->|"Goi ham SPL voi cong = GPIOB"| D["Con tro thanh ghi cung (0x40010C00)"]
    D -->|"Ghi bit vao thanh ghi BSRR/ODR"| E["Chan vat ly PB12 xuat dien 3.3V / 0V"]
```

---

## 6. Ví dụ code thực chiến trên STM32F103 (`MY_LIB` + SPL V3.6.0)

Trong bài thực hành này, ta áp dụng toàn bộ 4 kiến thức vừa học (**`<stdint.h>` + Bitwise + `volatile` + Con trỏ struct**) để viết một **Module Quản lý Cờ Trạng thái Robot (`trang_thai`)**:
- Đóng gói 4 trạng thái/cảnh báo của robot (*Pin yếu, Chạm giới hạn Home, Lỗi quá dòng, Dừng khẩn cấp E-Stop*) vào **duy nhất 1 byte (`uint8_t`)** dùng Bitmask (`1U << 0` .. `1U << 3`).
- Dùng **`volatile uint32_t s_he_thong_ms`** tăng trong ngắt `SysTick_Handler` (`1 ms`) để tạo nhịp nháy đèn cảnh báo **không chặn (`non-blocking`)** bằng phép trừ an toàn tràn số 32-bit.
- Tổ chức chuẩn 3 lớp theo [STM32F1_STANDARD.md](../../STM32F1_STANDARD.md):

```text
bai03_embedded_c_bitwise_pointer/
├── KeilC/Driver stm32f1/
│   └── stm32f10x_it.c              # Ngat SysTick mong (1 ms)
├── MDK_ARM/
│   ├── main.h                      # Anh xa CONG_*, CHAN_* va hang so thoi gian
│   └── main.c                      # Khoi tao va dieu khien non-blocking trong while (1)
└── MY_LIB/
    ├── bsp/
    │   ├── bsp_config.h            # Khoi tao Clock, SysTick, GPIO (SPL V3.6.0)
    │   └── bsp_config.c
    └── trang_thai/
        ├── trang_thai.h            # Kieu du lieu stdint, bitmask co loi & API con tro
        └── trang_thai.c            # Thao tac Bitwise, kiem tra con tro NULL
```

### (a) `MDK_ARM/main.h` — Ánh xạ chân phần cứng

```c
/**
 * @file    main.h
 * @brief   Anh xa chan GPIO va thong so he thong cho bai hoc Embedded C.
 */

#ifndef __MAIN_H
#define __MAIN_H

#ifdef __cplusplus
extern "C" {
#endif

#include "stm32f10x.h"
#include <stdint.h>

/* LED bao loi he thong tren chan PB12 (noi tiep dien tro 330 Ohm xuong GND) */
#define CONG_LED_LOI        GPIOB
#define CHAN_LED_LOI        GPIO_Pin_12

/* Nut gia lap tin hieu E-Stop tren chan PA0 (Pull-up noi, nhan keo xuong GND) */
#define CONG_NUT_ESTOP      GPIOA
#define CHAN_NUT_ESTOP      GPIO_Pin_0

#define CHU_KY_NHAY_LOI_MS  200U

#ifdef __cplusplus
}
#endif

#endif
```

### (b) `MY_LIB/bsp/bsp_config.h` và `bsp_config.c` — `volatile uint32_t` cho bộ đếm `1 ms`

```c
/**
 * @file    bsp_config.h
 * @brief   Khai bao khoi tao phan cung co ban cho STM32F103 (SPL V3.6.0).
 */

#ifndef __BSP_CONFIG_H
#define __BSP_CONFIG_H

#ifdef __cplusplus
extern "C" {
#endif

#include "main.h"

void     BSP_KhoiTao(void);
void     BSP_KhoiTaoSysTick(void);
void     BSP_TangMs(void);
uint32_t BSP_LayMs(void);
void     BSP_KhoiTaoGPIO(void);
void     BSP_BaoLoi(void);

#ifdef __cplusplus
}
#endif

#endif
```

```c
/**
 * @file    bsp_config.c
 * @brief   Cai dat Clock 72 MHz, SysTick 1 kHz (volatile) va GPIO Input/Output.
 */

#include "bsp_config.h"

#define TAN_SO_SYSTICK_HZ   1000U

/* Bat buoc co 'volatile' vi bien nay duoc tang trong ngat SysTick_Handler */
static volatile uint32_t s_he_thong_ms = 0U;

void BSP_KhoiTao(void)
{
    NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);
    BSP_KhoiTaoSysTick();
    BSP_KhoiTaoGPIO();
}

void BSP_KhoiTaoSysTick(void)
{
    SystemCoreClockUpdate();
    if (SysTick_Config(SystemCoreClock / TAN_SO_SYSTICK_HZ) != 0U)
    {
        BSP_BaoLoi();
    }
}

void BSP_TangMs(void)
{
    s_he_thong_ms = s_he_thong_ms + 1U;
}

uint32_t BSP_LayMs(void)
{
    return s_he_thong_ms;
}

void BSP_KhoiTaoGPIO(void)
{
    GPIO_InitTypeDef gpio;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_AFIO |
                           RCC_APB2Periph_GPIOA |
                           RCC_APB2Periph_GPIOB, ENABLE);
    GPIO_PinRemapConfig(GPIO_Remap_SWJ_JTAGDisable, ENABLE);

    /* PB12: Push-Pull Output cho LED bao loi */
    GPIO_ResetBits(CONG_LED_LOI, CHAN_LED_LOI);
    gpio.GPIO_Pin   = CHAN_LED_LOI;
    gpio.GPIO_Mode  = GPIO_Mode_Out_PP;
    gpio.GPIO_Speed = GPIO_Speed_2MHz;
    GPIO_Init(CONG_LED_LOI, &gpio);

    /* PA0: Input Pull-up doc tin hieu E-Stop */
    gpio.GPIO_Pin  = CHAN_NUT_ESTOP;
    gpio.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_Init(CONG_NUT_ESTOP, &gpio);
}

void BSP_BaoLoi(void)
{
    __disable_irq();
    while (1)
    {
    }
}
```

### (c) `MY_LIB/trang_thai/trang_thai.h` và `trang_thai.c` — Bitmask + Con trỏ Struct

```c
/**
 * @file    trang_thai.h
 * @brief   Quan ly cac co trang thai/loi robot bang Bitwise va con tro struct.
 */

#ifndef __TRANG_THAI_H
#define __TRANG_THAI_H

#ifdef __cplusplus
extern "C" {
#endif

#include "main.h"
#include <stdint.h>

/* Dinh nghia Bitmask: moi co trang thai chiem dung 1 bit trong byte uint8_t */
#define CO_PIN_YEU          ((uint8_t)(1U << 0))   /* 0x01 = 0b00000001 */
#define CO_CHAM_HOME        ((uint8_t)(1U << 1))   /* 0x02 = 0b00000010 */
#define CO_QUA_DONG         ((uint8_t)(1U << 2))   /* 0x04 = 0b00000100 */
#define CO_ESTOP            ((uint8_t)(1U << 3))   /* 0x08 = 0b00001000 */
#define MAT_NA_LOI_NGUY_HIEM ((uint8_t)(CO_QUA_DONG | CO_ESTOP))

typedef struct {
    uint8_t       thanh_ghi_co;   /* 1 byte luu toi da 8 co trang thai doc lap */
    GPIO_TypeDef *cong_led;       /* Con tro tro toi thanh ghi phan cung GPIOB */
    uint16_t      chan_led;       /* Bitmask chan LED (vi du GPIO_Pin_12 = 1 << 12) */
    uint8_t       led_dang_bat;   /* Trang thai hien tai cua LED (0 hoac 1) */
} TrangThaiRobot_t;

void    TrangThai_KhoiTao(TrangThaiRobot_t *tt, GPIO_TypeDef *cong_led, uint16_t chan_led);
void    TrangThai_BatCo(TrangThaiRobot_t *tt, uint8_t mat_na_co);
void    TrangThai_TatCo(TrangThaiRobot_t *tt, uint8_t mat_na_co);
uint8_t TrangThai_KiemTraCo(const TrangThaiRobot_t *tt, uint8_t mat_na_co);
void    TrangThai_DaoDenLoi(TrangThaiRobot_t *tt);
void    TrangThai_TatDenLoi(TrangThaiRobot_t *tt);

#ifdef __cplusplus
}
#endif

#endif
```

```c
/**
 * @file    trang_thai.c
 * @brief   Cai dat cac ham thao tac bit co trang thai va dieu khien LED qua con tro.
 */

#include "trang_thai.h"

/* Ham noi bo static: chi dung ben trong file trang_thai.c */
static void XuatChanLed(TrangThaiRobot_t *tt, uint8_t bat)
{
    if (tt == 0 || tt->cong_led == 0)
    {
        return;
    }

    if (bat != 0U)
    {
        GPIO_SetBits(tt->cong_led, tt->chan_led);
        tt->led_dang_bat = 1U;
    }
    else
    {
        GPIO_ResetBits(tt->cong_led, tt->chan_led);
        tt->led_dang_bat = 0U;
    }
}

void TrangThai_KhoiTao(TrangThaiRobot_t *tt, GPIO_TypeDef *cong_led, uint16_t chan_led)
{
    if (tt == 0 || cong_led == 0)
    {
        return;
    }

    tt->thanh_ghi_co = 0U;
    tt->cong_led     = cong_led;
    tt->chan_led     = chan_led;
    XuatChanLed(tt, 0U);
}

void TrangThai_BatCo(TrangThaiRobot_t *tt, uint8_t mat_na_co)
{
    if (tt == 0)
    {
        return;
    }

    /* Phep OR (|=): bat cac bit trong mat_na_co len 1, giu nguyen cac bit khac */
    tt->thanh_ghi_co |= mat_na_co;
}

void TrangThai_TatCo(TrangThaiRobot_t *tt, uint8_t mat_na_co)
{
    if (tt == 0)
    {
        return;
    }

    /* Phep AND voi dao bit (&= ~): chi xoa cac bit trong mat_na_co ve 0 */
    tt->thanh_ghi_co &= (uint8_t)(~mat_na_co);
}

uint8_t TrangThai_KiemTraCo(const TrangThaiRobot_t *tt, uint8_t mat_na_co)
{
    if (tt == 0)
    {
        return 0U;
    }

    /* Phep AND (&): neu it nhat 1 bit trung voi mat_na_co dang bat thi tra ve 1 */
    return ((tt->thanh_ghi_co & mat_na_co) != 0U) ? 1U : 0U;
}

void TrangThai_DaoDenLoi(TrangThaiRobot_t *tt)
{
    if (tt == 0)
    {
        return;
    }

    /* Phep XOR (^= 1U): dao bit trang thai giua 0 va 1 */
    tt->led_dang_bat ^= 1U;
    XuatChanLed(tt, tt->led_dang_bat);
}

void TrangThai_TatDenLoi(TrangThaiRobot_t *tt)
{
    XuatChanLed(tt, 0U);
}
```

### (d) `KeilC/Driver stm32f1/stm32f10x_it.c` — Ngắt SysTick mỏng

```c
#include "stm32f10x_it.h"
#include "bsp_config.h"

/** @brief Ngat SysTick moi 1 ms cap nhat bien volatile s_he_thong_ms. */
void SysTick_Handler(void)
{
    BSP_TangMs();
}
```

### (e) `MDK_ARM/main.c` — Ghép nối hoàn chỉnh (Non-blocking)

```c
/**
 * @file    main.c
 * @brief   Doc nut E-Stop, cap nhat co trang thai bang Bitwise va nhay LED non-blocking.
 */

#include "main.h"
#include "bsp_config.h"
#include "trang_thai.h"

static TrangThaiRobot_t s_robot;
static uint32_t         s_moc_nhay_led_ms = 0U;

int main(void)
{
    uint32_t bay_gio_ms;

    BSP_KhoiTao();

    /* Truyen dia chi &s_robot de driver thao tac truc tiep len du lieu goc */
    TrangThai_KhoiTao(&s_robot, CONG_LED_LOI, CHAN_LED_LOI);

    /* Gia su luc khoi dong robot dang o vi tri Home */
    TrangThai_BatCo(&s_robot, CO_CHAM_HOME);
    s_moc_nhay_led_ms = BSP_LayMs();

    while (1)
    {
        /* 1. Doc nut E-Stop (Pull-up: nhan xuong GND la Bit_RESET) */
        if (GPIO_ReadInputDataBit(CONG_NUT_ESTOP, CHAN_NUT_ESTOP) == Bit_RESET)
        {
            TrangThai_BatCo(&s_robot, CO_ESTOP);   /* Chi bat bit 3, bit CO_CHAM_HOME van giu nguyen */
        }
        else
        {
            TrangThai_TatCo(&s_robot, CO_ESTOP);   /* Chi tat bit 3, cac co khac khong bi anh huong */
        }

        /* 2. Neu co bat ky loi nguy hiem nao (CO_QUA_DONG | CO_ESTOP), nhay LED moi 200 ms */
        if (TrangThai_KiemTraCo(&s_robot, MAT_NA_LOI_NGUY_HIEM) != 0U)
        {
            bay_gio_ms = BSP_LayMs();
            /* Phep tru uint32_t an toan ngay ca khi bo dem quay vong sau 49.7 ngay */
            if ((uint32_t)(bay_gio_ms - s_moc_nhay_led_ms) >= CHU_KY_NHAY_LOI_MS)
            {
                s_moc_nhay_led_ms = bay_gio_ms;
                TrangThai_DaoDenLoi(&s_robot);
            }
        }
        else
        {
            TrangThai_TatDenLoi(&s_robot);
        }
    }
}
```

---

## 7. 4 lỗi người mới hay gặp nhất

1. **Quên `volatile` cho biến cập nhật trong ngắt (ISR):**
   - Để mức biên dịch mặc định (`-O0`) thì chạy bình thường, nhưng vừa bật tối ưu hóa (`-O2` / `-O3`) để nộp sản phẩm là vòng lặp chờ cờ hoặc đọc thời gian bị **treo đứng hoàn toàn**. Hãy đặt quy tắc cứng: *hễ biến nào đụng tới trong ISR là phải có `volatile`*.
2. **Dùng dấu `=` hoặc nhầm `&` thành `&&` khi thao tác thanh ghi/cờ bit:**
   - Viết `reg = (1U << 3);` sẽ xóa sạch các bit đang bật từ `0..2` và `4..7`. Luôn dùng `|=` để bật, `&= ~` để tắt, `^=` để đảo và `&` để kiểm tra.
3. **Chọn sai kiểu dữ liệu có dấu / không dấu gây tràn số âm thầm:**
   - Dùng `uint16_t` lưu tổng xung Encoder quay hai chiều khiến khi bánh xe quay lùi từ `0` xuống `-1`, biến bỗng nhảy vọt thành `65535` làm động cơ giật mạnh ngược chiều! Luôn dùng `int32_t` cho giá trị có chiều âm/dương (vị trí, sai số PID, vận tốc) và `uint32_t` cho bộ đếm thời gian tăng đơn điệu.
4. **Quên toán tử `&` khi gọi hàm nhận con trỏ, hoặc truyền con trỏ `NULL` chưa kiểm tra:**
   - Gọi `TrangThai_KhoiTao(s_robot, ...)` thay vì `&s_robot` sẽ báo lỗi kiểu dữ liệu, còn nếu truy cập vào một con trỏ bằng `0` (`NULL`) trong C nhúng sẽ khiến CPU nhảy thẳng vào ngắt lỗi nghiêm trọng **`HardFault_Handler`** và dừng toàn bộ robot. Vì thế mọi hàm trong `MY_LIB` luôn có bước kiểm tra `if (tt == 0) return;` ở ngay đầu hàm.

---

## 8. 3 câu hỏi tự kiểm tra

1. Giả sử biến `uint8_t co = 0x05;` (tức `0b00000101`). Sau khi thực hiện `co &= ~(1U << 0);` và `co |= (1U << 1);`, giá trị nhị phân và thập lục phân của `co` là bao nhiêu?
   <details>
   <summary>Gợi ý đáp án</summary>
   Ban đầu <code>co = 0b00000101</code> (bit 0 và bit 2 đang bật). Lệnh <code>co &= ~(1U << 0)</code> xóa bit 0 về <code>0</code> thành <code>0b00000100</code>. Lệnh <code>co |= (1U << 1)</code> bật bit 1 lên <code>1</code> thành <strong><code>0b00000110</code></strong>, tức <strong><code>0x06</code></strong>.
   </details>

2. Tại sao trong `bsp_config.c`, biến `s_he_thong_ms` được khai báo là `static volatile uint32_t`? Mỗi từ khóa `static`, `volatile`, `uint32_t` đóng vai trò gì?
   <details>
   <summary>Gợi ý đáp án</summary>
   <ul>
     <li><code>static</code>: Giữ biến kín bên trong file <code>bsp_config.c</code>, ngăn file khác sửa bậy trực tiếp (chỉ đọc qua hàm <code>BSP_LayMs()</code>).</li>
     <li><code>volatile</code>: Báo cho trình biên dịch biết biến có thể bị ngắt <code>SysTick_Handler</code> thay đổi bất cứ lúc nào, bắt buộc phải đọc giá trị thật từ RAM mỗi lần gọi.</li>
     <li><code>uint32_t</code>: Kiểu số nguyên không dấu cố định 32 bit (<code>0</code> đến ~4,29 tỷ ms ≈ 49,7 ngày), đảm bảo không tràn nhanh và thực hiện phép trừ thời gian quay vòng an toàn.</li>
   </ul>
   </details>

3. Trong câu lệnh `TrangThai_KhoiTao(&s_robot, CONG_LED_LOI, CHAN_LED_LOI);`, tại sao ta phải truyền `&s_robot` thay vì truyền thẳng `s_robot`?
   <details>
   <summary>Gợi ý đáp án</summary>
   Vì hàm <code>TrangThai_KhoiTao</code> nhận tham số đầu tiên là con trỏ <code>TrangThaiRobot_t *tt</code>. Truyền địa chỉ <code>&s_robot</code> (4 byte) giúp hàm dùng toán tử <code>-&gt;</code> sửa trực tiếp các trường dữ liệu bên trong biến gốc <code>s_robot</code> thay vì tạo bản sao tốn RAM và mất tác dụng khi thoát hàm.
   </details>

---

## Tài liệu tham khảo chuẩn

- ISO/IEC 9899 (C99 Standard) — Header `<stdint.h>` (*Exact-width integer types*) & Qualifier `volatile`.
- Elecia White — *Making Embedded Systems*, Chapter 3 & 4 (Bit Manipulation, Volatile, Memory & Pointers).
- Michael Barr — *Embedded C Coding Standard* (Barr Group — Fixed-Width Integers & Bitwise Rules).
- STMicroelectronics — *STM32F10x Standard Peripheral Library V3.6.0* (`stm32f10x_gpio.h`, `core_cm3.h`).

> **Bài tiếp theo (Bài 04):** GPIO Input/Output — Điều khiển LED/Relay, đọc nút nhấn & chống dội phím (Debouncing) bằng phần mềm.
