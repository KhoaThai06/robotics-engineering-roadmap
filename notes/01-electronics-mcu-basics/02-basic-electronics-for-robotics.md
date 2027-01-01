# 02. Điện tử căn bản cho robot: Điện áp, Dòng điện, Định luật Ohm, Pull-up/Pull-down & bảo vệ chân GPIO

- **Giai đoạn 1:** `01-electronics-mcu-basics` — Điện tử cơ bản & Vi điều khiển từ con số 0
- **Thời lượng đọc:** ~18 phút

---

## Mục tiêu bài học

- Hiểu trực quan 3 đại lượng nền tảng nhất trong mạch robot: **Điện áp (`V`)**, **Dòng điện (`I`)** và **Điện trở (`R`)** qua hình ảnh đường ống nước.
- Áp dụng **Định luật Ohm** và **công thức công suất** để tính điện trở hạn dòng cho đèn LED, cầu chia áp đọc cảm biến `5V` trên chip `3.3V`.
- Hiểu rõ tại sao chân nhận tín hiệu (*Input*) không được phép để **"thả nổi" (Floating)** và cách dùng **Pull-up / Pull-down**.
- Nắm vững các quy tắc sống còn để **không làm cháy chân GPIO** của STM32F103 khi đấu nối với cảm biến và công tắc hành trình thật.

---

## 1. Hiểu từ con số 0: Điện áp, Dòng điện và Điện trở là gì?

Trước khi cầm mỏ hàn hay cắm dây lên breadboard, hãy hình dung điện chạy trong dây dẫn giống hệt **nước chảy trong một hệ thống ống nước**:

1. **Điện áp (`V` — Voltage, đơn vị Volt `V`):**
   - Giống như **áp lực nước** (hoặc độ chênh lệch độ cao giữa bồn nước trên mái nhà và vòi nước dưới sân).
   - Điện áp luôn đo giữa **hai điểm**: ví dụ giữa chân nguồn dương (`VCC`, thường là `3.3V` hoặc `5V` trên mạch logic) và cực âm tham chiếu (`GND` — *Ground*, quy ước là `0V`). Không có `GND` thì không có mốc để đo áp!
2. **Dòng điện (`I` — Current, đơn vị Ampere `A` hoặc mili-Ampere `mA`):**
   - Giống như **lưu lượng nước chảy qua ống** trong một giây (`1 A = 1000 mA`).
   - Dòng điện là thứ **trực tiếp làm động cơ quay, làm đèn LED sáng**, và cũng là thứ **làm cháy chip** nếu chạy quá lớn qua một chân nhỏ bé.
3. **Điện trở (`R` — Resistance, đơn vị Ohm `Ω` hoặc `kΩ`):**
   - Giống như **đoạn ống bị bóp hẹp** hoặc **cái van vặn bớt lại**.
   - Điện trở càng lớn thì càng cản trở dòng điện mạnh, giúp giảm dòng chảy qua linh kiện để bảo vệ nó.

| Khái niệm | Ví dụ đường ống nước | Ký hiệu & Đơn vị | Ý nghĩa thực tế trên robot |
| :--- | :--- | :--- | :--- |
| **Điện áp** | Áp lực từ bồn nước cao | `U` hoặc `V` (`V`, `mV`) | Pin LiPo `11.1V`, nguồn công nghiệp `24V`, chân STM32 `3.3V` |
| **Dòng điện** | Lượng nước chảy mỗi giây | `I` (`A`, `mA`) | Chân GPIO chịu tối đa vài chục `mA`; động cơ ăn vài `A` |
| **Điện trở** | Độ hẹp của van cản nước | `R` (`Ω`, `kΩ`, `MΩ`) | Hạn dòng cho LED, tạo điện trở kéo Pull-up/Pull-down |

> **Quy tắc vàng dễ nhớ:** Nguồn điện cung cấp *điện áp cố định* (ví dụ pin `12V`, mạch ổn áp `3.3V`), còn thiết bị hoặc điện trở nối vào sẽ quyết định *dòng điện rút ra* bao nhiêu. Đừng nhầm lẫn câu *"nguồn `3.3V 2A` sẽ ép `2A` vào làm cháy chip"* — `2A` chỉ là *khả năng cung cấp tối đa* của nguồn; chip chỉ rút đúng lượng dòng nó cần (trừ khi bạn nối sai áp hoặc chập mạch!).

---

## 2. Lý thuyết & công thức cốt lõi cho kỹ sư robot

### 2.1. Định luật Ohm và Công thức Công suất

Mối quan hệ giữa Điện áp (`V`), Dòng điện (`I`) và Điện trở (`R`) được gói gọn trong **Định luật Ohm**:

```math
V = I \times R \quad \Longleftrightarrow \quad I = \frac{V}{R} \quad \Longleftrightarrow \quad R = \frac{V}{I}
```

Và khi dòng điện đi qua điện trở, một phần năng lượng biến thành **nhiệt**. Công suất tỏa nhiệt (`P`, đơn vị Watt `W`) là:

```math
P = V \times I = I^{2} \times R = \frac{V^{2}}{R}
```

> **Mẹo chọn công suất điện trở:** Điện trở cắm chân thông thường bán ngoài tiệm có công suất định mức `0.25 W` (`1/4 W`). Luôn chọn điện trở có mức chịu đựng **lớn hơn ít nhất 2 lần** công suất `P` tính được để không bị nóng khét.

### 2.2. Bài toán thực hành 1: Tính điện trở hạn dòng cho đèn LED

Trên robot, đèn LED báo trạng thái cực kỳ quan trọng để biết mạch có nguồn, đang lỗi hay đã vào chế độ chạy. Nhưng nếu bạn cắm thẳng LED vào chân `3.3V` của STM32, LED gần như không có điện trở nội nên dòng tăng vọt và **cháy LED hoặc chết luôn chân GPIO**.

Giả sử:
- Chân GPIO STM32F103 xuất mức cao: `V_GPIO = 3.3 V`.
- Đèn LED xanh lá thông thường có sụt áp rơi trên nó là `V_LED = 2.0 V` (LED đỏ khoảng `1.8 V`, LED xanh dương/trắng khoảng `3.0 V`).
- Ta muốn dòng qua LED vừa đủ sáng êm và an toàn cho chân chip: `I_LED = 5 mA = 0.005 A`.

Phần điện áp còn lại rơi trên điện trở hạn dòng `R`:

```math
R = \frac{V_{\text{GPIO}} - V_{\text{LED}}}{I_{\text{LED}}} = \frac{3.3 - 2.0}{0.005} = \frac{1.3}{0.005} = 260\ \Omega
```

Giá trị điện trở tiêu chuẩn gần nhất là `270 Ω` hoặc `330 Ω` (hoặc `470 Ω` nếu LED siêu sáng). Kiểm tra công suất tỏa nhiệt trên điện trở `330 Ω`:

```math
I_{\text{thực}} = \frac{1.3}{330} \approx 3.94\text{ mA}, \qquad P = 1.3 \times 0.00394 \approx 0.0051\text{ W} \ll 0.25\text{ W}
```

Hoàn toàn mát rượi và an toàn tuyệt đối cho chân STM32!

### 2.3. Bài toán thực hành 2: Cầu chia áp (Voltage Divider) đọc tín hiệu 5V vào chân 3.3V

Rất nhiều cảm biến giá rẻ (như cảm biến siêu âm HC-SR04, công tắc tiệm cận, hoặc đọc điện áp pin) xuất ra mức `5V` hoặc cao hơn, trong khi chip hiện đại (STM32, ESP32) chạy ở `3.3V`. Cách đơn giản nhất để hạ áp tín hiệu số/analog là **mắc nối tiếp 2 điện trở `R1` và `R2`** xuống `GND`:

```math
V_{\text{out}} = V_{\text{in}} \times \frac{R_{2}}{R_{1} + R_{2}}
```

Ví dụ hạ tín hiệu `5V` xuống gần `3.3V`: chọn `R1 = 1 kΩ` (nối từ tín hiệu `5V` vào chân giữa) và `R2 = 2 kΩ` (nối từ chân giữa xuống `GND`):

```math
V_{\text{out}} = 5 \times \frac{2000}{1000 + 2000} = 5 \times \frac{2}{3} \approx 3.33\text{ V}
```

*(Lưu ý: Cầu chia áp chỉ dùng cho **tín hiệu đọc vào** có dòng rất nhỏ, tuyệt đối không dùng cầu chia áp để cấp nguồn nuôi cho mạch hay động cơ!)*

---

## 3. Pull-up, Pull-down & Bóng ma "Thả nổi" (Floating Pin)

### 3.1. Tại sao chân Input bị thả nổi lại nguy hiểm?

Hãy tưởng tượng một cánh cửa chưa lắp chốt hay lò xo: chỉ cần một cơn gió nhẹ thổi qua là cánh cửa đập lạch cạch lúc đóng lúc mở.

Chân **GPIO Input** (*General Purpose Input/Output* ở chế độ đọc tín hiệu vào) của vi điều khiển có trở kháng cực lớn — nó nhạy tới mức chỉ cần **nhiễu điện từ** từ động cơ đang quay, hoặc tay bạn chạm nhẹ vào dây nối dài cũng đủ làm điện áp trên chân nhảy loạn xạ giữa `0V` (mức `0`) và `3.3V` (mức `1`)!

Tình trạng không nối rõ ràng về `VCC` hay `GND` khi công tắc hở mạch được gọi là **Thả nổi (Floating)**. Trên robot, một chân công tắc hành trình bị thả nổi có thể khiến robot *tưởng nhầm* đã đụng tường và dừng đột ngột dù chưa chạm gì.

### 3.2. Cách giải quyết: Pull-up và Pull-down

Để "cánh cửa" luôn đứng yên ở một vị trí xác định khi chưa có ai tác động, ta gắn thêm một sợi **dây chun** kéo nhẹ nó về một phía — đó chính là **điện trở kéo lên (`Pull-up`)** hoặc **điện trở kéo xuống (`Pull-down`)** (thường `4.7 kΩ` – `10 kΩ`, hoặc dùng điện trở tích hợp sẵn bên trong chip STM32 khoảng `30 kΩ – 50 kΩ`):

```mermaid
flowchart LR
    subgraph PU["Che do Pull-up (mac dinh muc 1)"]
        direction TB
        P1["VCC 3.3V qua dien tro R_pu"] --> P2["Chan GPIO Input"]
        P2 --> P3["Cong tac noi xuong GND"]
        P4["Chua nhan: doc = 1 | Nhan: doc = 0"]
    end

    subgraph PD["Che do Pull-down (mac dinh muc 0)"]
        direction TB
        D1["Cong tac noi len VCC 3.3V"] --> D2["Chan GPIO Input"]
        D2 --> D3["Chan GPIO qua dien tro R_pd xuong GND"]
        D4["Chua nhan: doc = 0 | Nhan: doc = 1"]
    end
```

- **Tại sao phải qua điện trở chứ không nối thẳng `VCC` hay `GND`?**
  - Nếu nối thẳng chân vào `3.3V`, khi bạn bấm nút nối xuống `GND` sẽ tạo ra **đoản mạch (Short Circuit)**: `3.3V` nối trực tiếp với `GND`, dòng tăng cực lớn gây cháy dây hoặc sập nguồn toàn robot!
  - Có điện trở `R = 10 kΩ` cản lại, khi bấm nút dòng chảy qua điện trở chỉ là `3.3V / 10,000 Ω = 0.33 mA` — cực kỳ nhẹ nhàng.
- **Mẹo kỹ sư robot:** Trong thực tế công nghiệp và mạch nhúng, kiểu **Pull-up (nút nhấn nối xuống `GND`, tích cực mức thấp `Active-Low`)** được ưa chuộng hơn vì:
  1. Dây `GND` có sẵn khắp khung sườn kim loại/tủ điện, đi dây nút nhấn ra xa chỉ cần kéo dây tín hiệu + `GND` mà không sợ chập dây nguồn dương `VCC` ra vỏ máy.
  2. Hầu hết vi điều khiển (bao gồm STM32F103) đều hỗ trợ bật Pull-up/Pull-down nội bằng phần mềm mà không cần hàn thêm linh kiện (tuy nhiên với dây dài trên `20–30 cm` gần động cơ nhiễu mạnh, vẫn nên hàn thêm **Pull-up ngoài `4.7 kΩ`** để chống nhiễu cứng hơn).

---

## 4. Bảo vệ chân GPIO trên STM32F103 để không cháy chip

Chân GPIO của vi điều khiển được thiết kế để **truyền thông tin**, không phải để **gánh công suất**. Dưới đây là 4 giới hạn vật lý bạn phải đọc kỹ trong Datasheet của **STM32F103**:

1. **Giới hạn dòng điện mỗi chân:**
   - Giá trị chịu đựng tối đa tuyệt đối (*Absolute Maximum Rating*) của 1 chân GPIO là `25 mA`, nhưng ngưỡng khuyến nghị thiết kế an toàn là **tối đa `8 mA – 10 mA` mỗi chân** và tổng dòng toàn chip không quá `150 mA`.
   - **Hệ quả:** Không bao giờ nối trực tiếp cuộn hút Relay, còi công suất lớn hay động cơ DC vào chân GPIO — phải dùng **Transistor / MOSFET / IC cầu H / Optocoupler** (sẽ học kỹ ở Bài 13 và Bài 21).
2. **Giới hạn điện áp (`3.3V` vs chân `5V-tolerant`):**
   - Trong bảng chân (*Pinout*) của STM32F103, các chân được ghi chú **`FT` (*Five-volt Tolerant*)** có thể chịu được tín hiệu số `5V` đưa vào ở chế độ Input (nhưng *không* kéo chân lên `5V` khi dùng ADC hay chế độ Analog!).
   - Các chân **không có `FT`** (đặc biệt các chân **ADC `PA0..PA7`, `PB0..PB1`**) chỉ chịu tối đa khoảng `VDD + 0.3V = 3.6V`. Đưa `5V` thẳng vào chân không có `FT` sẽ làm hỏng diode bảo vệ nội và chết cổng đó.
3. **Chống phóng tĩnh điện (`ESD`) & gai điện áp khi chạm tay / đi dây dài:**
   - Mùa hanh khô hoặc dây công tắc hành trình chạy dọc cánh tay robot dễ tích tụ xung nhiễu áp cao.
   - Các giải pháp bảo vệ phổ biến tăng dần theo mức độ khắc nghiệt:
     - **Mức cơ bản (mạch thử nghiệm):** Mắc nối tiếp một điện trở `220 Ω – 1 kΩ` trước chân GPIO Input để hạn dòng nếu lỡ cắm nhầm áp nhẹ, kết hợp tụ gốm `100 nF` xuống `GND` để lọc nhiễu cao tần.
     - **Mức chắc chắn:** Thêm **Diode Zener `3.3V`** hoặc **Diode TVS (*Transient Voltage Suppressor*)** kẹp áp dư xuống `GND`.
     - **Mức công nghiệp (`24V`):** Dùng **Optocoupler (cách ly quang)** tách hoàn toàn điện áp ngoài khỏi chip MCU (Bài 21).
4. **Cẩn thận chân Boot & JTAG/SWD trên STM32F103:**
   - Chân `PB3`, `PB4`, `PA15` mặc định sau khi Reset là chân gỡ lỗi **JTAG** nên nếu muốn dùng làm GPIO thường phải tắt JTAG (giữ lại **SWD** ở `PA13/PA14` để nạp code).

```mermaid
flowchart TD
    A["Tin hieu / Tai ngoai vi muon noi vao STM32"] --> B{"La chan Input hay Output?"}
    B -- "Output (LED, Relay, Motor)" --> C{"Dong tieu thu <= 10 mA?"}
    C -- "Co (LED bao trang thai)" --> D["Noi qua dien tro han dong (220 - 470 Ohm)"]
    C -- "Khong (Motor, Relay)" --> E["Dung Transistor / MOSFET / Cau H / Opto"]
    B -- "Input (Cam bien, Cong tac)" --> F{"Dien ap ngoai > 3.3V?"}
    F -- "Co (5V / 12V / 24V)" --> G["Ha ap bang Cau chia ap hoac Optocoupler"]
    F -- "Khong (0V - 3.3V)" --> H["Bat Pull-up / Pull-down (tranh Floating)"]
```

---

## 5. Ví dụ code thực chiến trên STM32F103 (`MY_LIB` + SPL V3.6.0)

Trong ví dụ này, ta xây dựng một module đọc **Công tắc hành trình (Limit Switch)** trên cánh tay robot sử dụng **điện trở kéo lên nội (`GPIO_Mode_IPU` — Pull-up)** kết hợp **đèn LED báo trạng thái** (đã mắc nối tiếp điện trở hạn dòng `330 Ω`).

Cấu trúc dự án tuân thủ tuyệt đối chuẩn `Do_an_1` trong [STM32F1_STANDARD.md](../../STM32F1_STANDARD.md):

```text
bai02_gpio_pullup_baove/
├── KeilC/Driver stm32f1/
│   └── stm32f10x_it.c              # Ngat SysTick mong (1 ms)
├── MDK_ARM/
│   ├── main.h                      # Dinh nghia CONG_* va CHAN_*
│   └── main.c                      # Khoi tao va dieu khien vong nen
└── MY_LIB/
    ├── bsp/
    │   ├── bsp_config.h            # Khoi tao Clock, SysTick, GPIO
    │   └── bsp_config.c
    ├── led/
    │   ├── led.h                   # Driver LED bao trang thai
    │   └── led.c
    └── cong_tac/
        ├── cong_tac.h              # Driver doc cong tac hanh trinh (Pull-up)
        └── cong_tac.c
```

### (a) `MDK_ARM/main.h` — Ánh xạ chân phần cứng

```c
/**
 * @file    main.h
 * @brief   Anh xa chan GPIO cho LED bao trang thai va cong tac hanh trinh.
 */

#ifndef __MAIN_H
#define __MAIN_H

#ifdef __cplusplus
extern "C" {
#endif

#include "stm32f10x.h"
#include <stdint.h>

/* LED bao trang thai (mac noi tiep dien tro han dong 330 Ohm xuong GND) */
#define CONG_LED_CANH_BAO       GPIOB
#define CHAN_LED_CANH_BAO       GPIO_Pin_12

/* Cong tac hanh trinh (noi tu chan PA0 xuong GND, bat Pull-up noi) */
#define CONG_CONG_TAC_HOME      GPIOA
#define CHAN_CONG_TAC_HOME      GPIO_Pin_0

#ifdef __cplusplus
}
#endif

#endif
```

### (b) `MY_LIB/bsp/bsp_config.h` và `bsp_config.c` — Cấu hình `GPIO_Mode_Out_PP` và `GPIO_Mode_IPU`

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
 * @brief   Cai dat Clock SysTick 1 kHz va cau hinh GPIO Output / Input Pull-up.
 */

#include "bsp_config.h"

#define TAN_SO_SYSTICK_HZ   1000

static volatile uint32_t s_he_thong_ms = 0;

void BSP_KhoiTao(void)
{
    NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2);
    BSP_KhoiTaoSysTick();
    BSP_KhoiTaoGPIO();
}

void BSP_KhoiTaoSysTick(void)
{
    SystemCoreClockUpdate();
    if (SysTick_Config(SystemCoreClock / TAN_SO_SYSTICK_HZ) != 0)
    {
        BSP_BaoLoi();
    }
}

void BSP_TangMs(void)
{
    s_he_thong_ms = s_he_thong_ms + 1;
}

uint32_t BSP_LayMs(void)
{
    return s_he_thong_ms;
}

void BSP_KhoiTaoGPIO(void)
{
    GPIO_InitTypeDef gpio;

    /* Bat Clock cho AFIO, GPIOA (cong tac) va GPIOB (LED) */
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_AFIO |
                           RCC_APB2Periph_GPIOA |
                           RCC_APB2Periph_GPIOB, ENABLE);
    GPIO_PinRemapConfig(GPIO_Remap_SWJ_JTAGDisable, ENABLE);

    /* 1. Chan PB12: Push-Pull Output dieu khien LED qua dien tro 330 Ohm */
    GPIO_ResetBits(CONG_LED_CANH_BAO, CHAN_LED_CANH_BAO);
    gpio.GPIO_Pin   = CHAN_LED_CANH_BAO;
    gpio.GPIO_Mode  = GPIO_Mode_Out_PP;
    gpio.GPIO_Speed = GPIO_Speed_2MHz;
    GPIO_Init(CONG_LED_CANH_BAO, &gpio);

    /* 2. Chan PA0: Input Pull-up noi (IPU) doc cong tac hanh trinh */
    /* Nho co dien tro keo len ben trong (~40 kOhm), PA0 khong bi tha noi */
    gpio.GPIO_Pin  = CHAN_CONG_TAC_HOME;
    gpio.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_Init(CONG_CONG_TAC_HOME, &gpio);
}

void BSP_BaoLoi(void)
{
    __disable_irq();
    while (1)
    {
    }
}
```

> **Ghi chú:** Nếu bạn dùng mạch nút nhấn nối lên `3.3V` thay vì nối xuống `GND`, chỉ cần đổi `GPIO_Mode_IPU` thành `GPIO_Mode_IPD` (*Input Pull-down*) và điều chỉnh mức kích hoạt trong driver `cong_tac`.

### (c) `MY_LIB/cong_tac/cong_tac.h` và `cong_tac.c` — Module đọc công tắc an toàn

```c
/**
 * @file    cong_tac.h
 * @brief   Driver doc cong tac hanh trinh / nut nhan tren STM32F103.
 */

#ifndef __CONG_TAC_H
#define __CONG_TAC_H

#ifdef __cplusplus
extern "C" {
#endif

#include "main.h"
#include <stdint.h>

typedef enum {
    TAC_DONG_MUC_THAP = 0, /* Pull-up: nhan cong tac keo chan xuong 0V */
    TAC_DONG_MUC_CAO  = 1  /* Pull-down: nhan cong tac noi chan len 3.3V */
} MucTacDong_t;

typedef struct {
    GPIO_TypeDef *cong;
    uint16_t      chan;
    MucTacDong_t  muc_tac_dong;
} CongTac_t;

void    CongTac_KhoiTao(CongTac_t *ct, GPIO_TypeDef *cong, uint16_t chan, MucTacDong_t muc);
uint8_t CongTac_DaCham(const CongTac_t *ct);

#ifdef __cplusplus
}
#endif

#endif
```

```c
/**
 * @file    cong_tac.c
 * @brief   Cai dat ham doc trang thai logic cua cong tac (ho tro Pull-up/Pull-down).
 */

#include "cong_tac.h"

void CongTac_KhoiTao(CongTac_t *ct, GPIO_TypeDef *cong, uint16_t chan, MucTacDong_t muc)
{
    if (ct == 0 || cong == 0)
    {
        return;
    }
    ct->cong         = cong;
    ct->chan         = chan;
    ct->muc_tac_dong = muc;
}

uint8_t CongTac_DaCham(const CongTac_t *ct)
{
    uint8_t muc_dien_ap;

    if (ct == 0 || ct->cong == 0)
    {
        return 0;
    }

    /* Doc gia tri thuc te tren chan: Bit_RESET (0) la 0V, Bit_SET (1) la 3.3V */
    muc_dien_ap = GPIO_ReadInputDataBit(ct->cong, ct->chan);

    if (ct->muc_tac_dong == TAC_DONG_MUC_THAP)
    {
        /* Voi Pull-up: binh thuong la 1 (3.3V), cham cong tac keo ve 0 (0V) */
        return (muc_dien_ap == Bit_RESET) ? 1 : 0;
    }

    /* Voi Pull-down: binh thuong la 0 (0V), cham cong tac len 1 (3.3V) */
    return (muc_dien_ap == Bit_SET) ? 1 : 0;
}
```

### (d) `KeilC/Driver stm32f1/stm32f10x_it.c` — Ngắt mỏng (và tái sử dụng `MY_LIB/led/`)

Module `led.h/.c` được tái sử dụng trực tiếp từ Bài 01 theo chuẩn `MY_LIB`. Trong `stm32f10x_it.c`, trình phục vụ ngắt chỉ gọi đúng 1 dòng sang `BSP`:

```c
#include "stm32f10x_it.h"
#include "bsp_config.h"

/** @brief Ngat SysTick 1 ms cap nhat bo dem thoi gian he thong. */
void SysTick_Handler(void)
{
    BSP_TangMs();
}
```

### (e) `MDK_ARM/main.c` — Khớp nối công tắc và đèn cảnh báo

```c
/**
 * @file    main.c
 * @brief   Doc cong tac hanh trinh (Pull-up) va bat LED canh bao qua dien tro han dong.
 */

#include "main.h"
#include "bsp_config.h"
#include "led.h"
#include "cong_tac.h"

static Led_t     s_led_canh_bao;
static CongTac_t s_cong_tac_home;

int main(void)
{
    BSP_KhoiTao();
    Led_KhoiTao(&s_led_canh_bao, CONG_LED_CANH_BAO, CHAN_LED_CANH_BAO);
    CongTac_KhoiTao(&s_cong_tac_home, CONG_CONG_TAC_HOME, CHAN_CONG_TAC_HOME, TAC_DONG_MUC_THAP);

    while (1)
    {
        if (CongTac_DaCham(&s_cong_tac_home) != 0)
        {
            Led_DatTrangThai(&s_led_canh_bao, 1); /* Bat LED khi cham diem Home */
        }
        else
        {
            Led_DatTrangThai(&s_led_canh_bao, 0); /* Tat LED khi nha cong tac */
        }
    }
}
```

---

## 6. 4 lỗi người mới hay gặp nhất

1. **Cắm đèn LED thẳng vào chân GPIO mà quên điện trở hạn dòng:**
   - Lúc mới cắm có thể thấy LED lóe sáng rực rồi tối sầm — hoặc tệ hơn là làm hỏng tầng bán dẫn bên trong chân GPIO của STM32. Luôn mắc nối tiếp điện trở `220 Ω – 1 kΩ`.
2. **Để chân đọc nút nhấn/công tắc ở chế độ `GPIO_Mode_IN_FLOATING` khi không có điện trở ngoài:**
   - Đọc kết quả thấy đèn nhấp nháy điên loạn mỗi khi đưa tay lại gần hoặc khi động cơ bắt đầu quay. Hãy luôn chọn `GPIO_Mode_IPU` / `GPIO_Mode_IPD`, hoặc hàn điện trở kéo `4.7 kΩ – 10 kΩ` bên ngoài.
3. **Đưa thẳng tín hiệu `5V` hoặc `12V` vào chân không chịu `5V` (ví dụ chân ADC `PA0`):**
   - Dù chỉ chạm thử 1 giây, điện áp cao vượt ngưỡng `3.6V` cũng đủ đánh thủng mạch bảo vệ nội và làm nóng rực con chip. Luôn kiểm tra chữ **`FT`** trong Datasheet hoặc dùng cầu chia áp trước khi đấu.
4. **Tính nhầm công suất hoặc chọn điện trở Pull-up quá nhỏ (ví dụ `100 Ω`):**
   - Nếu chọn Pull-up `100 Ω` nối lên `3.3V`, mỗi lần nhấn nút dòng qua điện trở là `33 mA` (lớn gấp 100 lần mức cần thiết), vừa tốn pin vừa dễ nóng điện trở nếu kéo áp lớn (`24V`). Pull-up thông dụng trên mạch `3.3V / 5V` là `4.7 kΩ` hoặc `10 kΩ`.

---

## 7. 3 câu hỏi tự kiểm tra

1. Bạn muốn mắc một LED đỏ (`V_LED = 1.8 V`) vào chân `PB12` (`3.3 V`) của STM32F103 với dòng mong muốn `5 mA`. Điện trở hạn dòng cần tính ra là bao nhiêu Ohm?
   <details>
   <summary>Gợi ý đáp án</summary>
   <code>R = (3.3 - 1.8) / 0.005 = 1.5 / 0.005 = 300 Ω</code>. Trong thực tế bạn chọn giá trị chuẩn gần nhất là <strong>330 Ω</strong> (dòng thực tế khoảng <code>4.5 mA</code>, rất an toàn).
   </details>

2. Tại sao khi cấu hình chân `PA0` đọc công tắc hành trình nối xuống `GND`, trong code ta phải chọn `GPIO_Mode_IPU` thay vì `GPIO_Mode_IN_FLOATING`?
   <details>
   <summary>Gợi ý đáp án</summary>
   Vì khi công tắc chưa chạm (hở mạch), nếu dùng <code>IN_FLOATING</code> thì chân <code>PA0</code> bị thả nổi và dễ bắt nhiễu điện từ từ động cơ/môi trường làm đọc sai trạng thái. Chọn <code>IPU</code> (Pull-up nội) giúp giữ chân ổn định ở mức <code>1 (3.3V)</code> khi chưa nhấn, và xuống <code>0 (0V)</code> khi chạm công tắc.
   </details>

3. Một cảm biến công nghiệp xuất mức tín hiệu `12V`, bạn cần hạ về `3.0V` để đưa vào chân ADC của vi điều khiển. Nếu chọn `R2 = 1 kΩ` nối xuống `GND`, bạn cần chọn `R1` (nối từ `12V` vào điểm giữa) bằng bao nhiêu?
   <details>
   <summary>Gợi ý đáp án</summary>
   Áp dụng công thức cầu chia áp: <code>3.0 = 12 * 1 / (R1 + 1)</code> suy ra <code>R1 + 1 = 4</code>, vậy <strong><code>R1 = 3 kΩ</code></strong> (thực tế có thể chọn cặp tỉ lệ chuẩn như <code>R1 = 30 kΩ</code> và <code>R2 = 10 kΩ</code> để dòng rò qua cầu chia áp nhỏ hơn).
   </details>

---

## Tài liệu tham khảo chuẩn

- STMicroelectronics — *STM32F103xx Datasheet* (Mục *Absolute Maximum Ratings* & *I/O Port Characteristics*) & *RM0008 Reference Manual* (Chương 9: *General-purpose and alternate-function I/Os*).
- Paul Scherz & Simon Monk — *Practical Electronics for Inventors*, Chapter 2: Theory (Ohm's Law, Voltage Dividers, Resistors).
- SparkFun Electronics — *Pull-up Resistors & Switch Basics* ([learn.sparkfun.com/tutorials/pull-up-resistors](https://learn.sparkfun.com/tutorials/pull-up-resistors)).

> **Bài tiếp theo (Bài 03):** Lập trình C cho nhúng từ đầu — Kiểu dữ liệu `uint8_t/int32_t`, phép toán Bitwise (`& | ^ << >>`), từ khóa `volatile` và con trỏ cơ bản trong driver phần cứng.
