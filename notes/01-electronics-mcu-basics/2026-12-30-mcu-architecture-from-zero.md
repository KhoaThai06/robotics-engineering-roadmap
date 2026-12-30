# 01. Vi điều khiển (MCU) là gì? CPU, Flash, RAM, Clock và vòng đời 1 dòng code C

- **Ngày:** 2026-12-30
- **Giai đoạn 1:** `01-electronics-mcu-basics` — Điện tử cơ bản & Vi điều khiển từ con số 0
- **Thời lượng đọc:** ~15 phút

---

## Mục tiêu bài học

- Hiểu rõ **vi điều khiển (Microcontroller / MCU)** là gì và nó khác máy tính cá nhân (PC) hay PLC ở điểm nào.
- Nắm vững 5 bộ phận chính bên trong một con chip vi điều khiển (**CPU, Flash, RAM, Clock, Ngoại vi**) thông qua ví dụ đời thường.
- Hình dung trọn vẹn hành trình của **1 dòng code C** từ màn hình máy tính cho tới khi chân chip bật/tắt điện ngoài đời thật.
- Nhận diện được 4 hiểu nhầm phổ biến nhất của người mới khi mới bắt đầu học STM32 / ESP32 / Arduino.

---

## 1. Hiểu từ con số 0: Vi điều khiển là gì?

Hãy tưởng tượng một con robot giống như cơ thể người:
- **Động cơ, bánh xe, tay kẹp** là *cơ bắp*.
- **Cảm biến (encoder, siêu âm, camera)** là *mắt và da*.
- **Vi điều khiển (MCU)** chính là *bộ não thu nhỏ* nằm gọn trong 1 con chip đen bé bằng đầu ngón tay.

Điểm đặc biệt của MCU là nó **tích hợp sẵn tất cả trong 1 con chip**: bộ xử lý, bộ nhớ lưu chương trình, bộ nhớ tạm và các chân nối ra thế giới bên ngoài (đọc cảm biến, xuất điện điều khiển động cơ).

| So sánh | Vi điều khiển (STM32, ESP32, ATmega) | Máy tính / Raspberry Pi | PLC công nghiệp |
| :--- | :--- | :--- | :--- |
| **Vai trò chính trong robot** | Điều khiển động cơ, đọc cảm biến, phản xạ cực nhanh (mili-giây / micro-giây) | Xử lý camera AI, bản đồ SLAM, chạy ROS 2, giao diện đẹp | Điều khiển dây chuyền nhà máy, băng tải, cảm biến 24V siêu bền |
| **Hệ điều hành** | Thường chạy trực tiếp code (*bare-metal*) hoặc RTOS nhẹ | Chạy Windows / Linux | Chạy firmware chuyên dụng của hãng (Siemens, Mitsubishi...) |
| **Mức điện áp chân** | Thường `3.3V` hoặc `5V` (dễ cháy nếu đấu nhầm điện lớn) | `3.3V` (không có chân chịu tải) | Chuẩn công nghiệp `24V DC`, cách ly chống nhiễu sẵn |
| **Thời gian khởi động** | Vài mili-giây (gần như tức thì) | 15–60 giây | Vài giây |

> **Tóm lại:** Một con robot công nghiệp hay xe tự hành hiện đại thường dùng **kết hợp cả ba**: MCU lo vòng điều khiển nhanh ở dưới cùng, PC/Linux lo suy luận AI và lập đường đi ở trên, còn PLC lo an toàn và phối hợp cả dây chuyền.

---

## 2. Giải phẫu bên trong con chip MCU (Ví dụ căn bếp)

Để khỏi bị choáng bởi thuật ngữ phần cứng, hãy coi con chip MCU như **một đầu bếp trong căn bếp nhỏ**:

1. **CPU (Central Processing Unit — Bộ xử lý trung tâm):** Chính là **đầu bếp**. Nhiệm vụ duy nhất của nó là đọc từng lệnh (*"cộng hai số", "so sánh cảm biến", "bật chân đèn"*) và làm theo cực nhanh.
2. **Flash Memory (Bộ nhớ chương trình):** Giống như **cuốn sách công thức nấu ăn**. Code bạn nạp vào chip nằm ở đây. **Tắt nguồn điện, dữ liệu trong Flash vẫn còn nguyên.**
3. **SRAM (RAM — Bộ nhớ tạm):** Giống như **mặt bàn sơ chế**. Khi chương trình đang chạy, các biến tạm (như `toc_do`, `so_xung_encoder`) đặt ở đây để đầu bếp thao tác nhanh. **Tắt nguồn điện, RAM mất sạch dữ liệu.**
4. **Clock (Bộ tạo xung nhịp / Thạch anh):** Giống như **người đánh nhịp trống** (*tíc - tắc - tíc - tắc*). Mỗi tiếng trống (*1 chu kỳ xung*), CPU thực hiện được một thao tác cơ bản. Nhịp càng nhanh thì đầu bếp làm càng nhanh — nhưng cũng tốn điện và nóng hơn.
5. **Peripherals (Ngoại vi):** Giống như **đôi tay và tai mắt** nối ra ngoài vỏ chip:
   - **GPIO** (*General Purpose Input/Output*): chân bật/tắt mức điện `0V` hoặc `3.3V` (như công tắc đèn).
   - **Timer / PWM**: bộ đếm thời gian chính xác và tạo xung điều khiển tốc độ động cơ.
   - **ADC**: đo mức điện áp thay đổi liên tục (ví dụ đo pin còn bao nhiêu V).
   - **UART / I2C / SPI / CAN**: các "ngôn ngữ" để MCU nói chuyện với máy tính, cảm biến hoặc MCU khác.

### Công thức đầu tiên cần biết: Chu kỳ xung nhịp

Nếu con chip chạy ở tần số `f_clk` (số nhịp trong 1 giây, đơn vị Hz), thì thời gian của **1 nhịp trống** (`T_clk`) được tính bằng:

```math
T_{\text{clk}} = \frac{1}{f_{\text{clk}}}
```

Ví dụ thực tế với **STM32F103** (con chip rất phổ biến trong đồ án robot):
- Tần số chạy: `72 MHz` = `72,000,000` nhịp/giây.
- Thời gian của 1 nhịp:

```math
T_{\text{clk}} = \frac{1}{72 \times 10^{6}} \approx 13.89 \times 10^{-9}\text{ s} = 13.89\text{ ns}
```

Tức là chỉ trong **1 phần nghìn giây (1 ms)**, chip có thể gõ tới **72.000 nhịp**! Vì vậy một vi điều khiển nhỏ bé vẫn đủ sức điều khiển chính xác động cơ đang quay hàng nghìn vòng/phút.

---

## 3. Vòng đời của 1 dòng code C chạy trên phần cứng

Bạn không thể copy thẳng file `.c` vào chip vì CPU chỉ hiểu số nhị phân `0` và `1` (gọi là **mã máy**). Hành trình thực sự diễn ra như sau:

```mermaid
flowchart LR
    A["File code C (main.c)"] --> B["Compiler (Trình biên dịch)"]
    B --> C["File mã máy (.bin / .hex / .elf)"]
    C --> D["Mạch nạp (ST-Link / USB-UART)"]
    D --> E["Bộ nhớ Flash bên trong MCU"]
    E --> F["Cấp nguồn / Nhấn Reset"]
    F --> G["CPU đọc lệnh từ Reset Vector -> main() -> while(1)"]
```

Cụ thể bên trong chip khi bạn vừa cắm điện:
1. **Reset Vector:** MCU tự động nhảy tới một địa chỉ cố định ở đầu Flash để chạy đoạn mã khởi động ngắn (*Startup code*).
2. **Chuẩn bị RAM:** Copy các biến toàn cục có giá trị khởi tạo từ Flash sang RAM và xóa vùng biến chưa gán về `0`.
3. **Vào hàm `main()`:** Cấu hình xung nhịp (`Clock`), bật các ngoại vi cần dùng (GPIO, Timer, UART...).
4. **Chạy vòng lặp vô tận `while (1)`:** Khác với chương trình máy tính chạy xong rồi tự thoát, firmware của robot **không bao giờ thoát** — nó cứ lặp đi lặp lại: *đọc cảm biến → tính toán → xuất lệnh điều khiển*.

---

## 4. Ví dụ code C đầu tiên (chú thích từng dòng cho người mới)

Đoạn code dưới đây minh họa cấu trúc kinh điển của một chương trình vi điều khiển (ví dụ nháy đèn LED báo robot còn sống — *heartbeat LED*):

```c
#include <stdint.h> // Thư viện cung cấp kiểu số nguyên rõ kích thước (uint8_t, uint32_t...)

// Hàm giả lập bật/tắt chân LED (khi học STM32/ESP32 sẽ thay bằng hàm phần cứng thật)
void set_led_pin(uint8_t state);
void delay_ms(uint32_t ms);

// Biến toàn cục đặt ngoài hàm main -> được cấp phát trong RAM
uint32_t blink_count = 0;

int main(void) {
    // --- BƯỚC 1: KHỞI TẠO (chỉ chạy 1 lần khi vừa bật nguồn) ---
    // Sau này ở bài GPIO & Clock, bạn sẽ bật Clock và đặt chân LED là OUTPUT tại đây.

    // --- BƯỚC 2: VÒNG LẶP VÔ TẬN (robot sống bao lâu chạy bấy lâu) ---
    while (1) {
        set_led_pin(1);      // Xuất điện 3.3V ra chân -> LED sáng
        delay_ms(500);       // Chờ 500 ms (nửa giây)

        set_led_pin(0);      // Kéo chân về 0V -> LED tắt
        delay_ms(500);       // Chờ 500 ms

        blink_count++;       // Tăng bộ đếm trong RAM (mất khi tắt nguồn)
    }

    // Không bao giờ chạy xuống đây trên vi điều khiển
}
```

**Quan sát quan trọng:** Biến `blink_count` nằm trên **RAM** nên mỗi lần rút điện cắm lại, nó tự quay về `0`. Còn bản thân **câu lệnh chương trình** nằm trong **Flash** nên rút điện cắm lại LED vẫn tự động nháy!

---

## 5. 4 lỗi người mới hay gặp nhất

1. **Quên bật Clock cho ngoại vi (đặc biệt trên STM32):**
   - Để tiết kiệm điện, STM32 mặc định **tắt nhịp trống (Clock)** của từng bộ ngoại vi (GPIO, Timer, UART...). Bạn có viết lệnh xuất chân `1` hay `0` mà quên bật Clock thì chân vẫn im lìm.
2. **Hiểu nhầm Flash và RAM nên khai báo mảng quá lớn:**
   - Ví dụ STM32F103C8T6 có **64 KB Flash** nhưng chỉ có **20 KB RAM**. Nếu bạn khai báo một mảng log `int data[10000]` (tốn `40 KB` RAM), chip sẽ báo lỗi tràn bộ nhớ (*RAM overflow*) ngay khi biên dịch.
3. **Nối dây tín hiệu nhưng quên nối chung mass (`GND`):**
   - Khi nối 2 mạch (ví dụ ESP32 nói chuyện với STM32 hoặc mạch cảm biến), điện áp luôn được đo *so với `GND`*. Quên nối `GND` chung khiến tín hiệu bị thả nổi, đọc sai lung tung dù code hoàn toàn đúng.
4. **Nghĩ rằng `while (1)` và `delay_ms()` giống code máy tính:**
   - Khi MCU kẹt trong `delay_ms(500)`, nó đứng đơ gần như không làm gì khác suốt nửa giây. Với robot đang chạy nhanh, `500 ms` là đủ lao vào tường! Bài 05 (*Timer & Ngắt*) sẽ giải quyết triệt để vấn đề này.

---

## 6. 3 câu hỏi tự kiểm tra

1. Bạn nạp code cho robot xong, rút điện ra rồi cắm lại thì chương trình có mất không? Biến đếm `so_vong_quay` đang lưu trong RAM thì sao?
   <details>
   <summary>Gợi ý đáp án</summary>
   Chương trình vẫn <strong>còn nguyên</strong> vì nó được lưu trong <strong>Flash</strong>. Ngược lại, biến <code>so_vong_quay</code> nằm trong <strong>RAM</strong> sẽ <strong>bị mất và khởi tạo lại từ đầu</strong> khi bật nguồn.
   </details>

2. Tại sao gần như mọi chương trình vi điều khiển đều kết thúc bằng vòng lặp vô tận `while (1)` thay vì `return 0;` như bài tập C trên máy tính?
   <details>
   <summary>Gợi ý đáp án</summary>
   Vì MCU không có hệ điều hành phía sau để quay về. Robot phải liên tục lặp chu trình đọc cảm biến → xử lý → xuất lệnh điều khiển trong suốt thời gian được cấp nguồn.
   </details>

3. Một con chip chạy ở xung nhịp `16 MHz` (như Arduino Uno) thì 1 chu kỳ xung nhịp dài bao nhiêu nano-giây (`ns`)?
   <details>
   <summary>Gợi ý đáp án</summary>
   <code>T = 1 / 16,000,000 = 62.5 × 10⁻⁹ s = 62.5 ns</code> (chậm hơn STM32 72 MHz khoảng 4,5 lần).
   </details>

---

## Tài liệu tham khảo cho người mới

- Elecia White, *Making Embedded Systems*, Chapter 1: Introduction & Chapter 2: Creating a System Architecture.
- STMicroelectronics — *Getting Started with STM32 MCU* ([wiki.st.com](https://wiki.st.com/stm32mcu/wiki/Category:Getting_started_with_STM32)).
- Espressif — *ESP-IDF Get Started Guide* ([docs.espressif.com](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html)).

> **Bài tiếp theo (Bài 02):** Điện tử căn bản cho robot — Điện áp, Dòng điện, Định luật Ohm, Pull-up/Pull-down và cách không làm cháy chân GPIO.
