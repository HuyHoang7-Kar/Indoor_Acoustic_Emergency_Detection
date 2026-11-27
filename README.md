# 🚨 Indoor Acoustic Emergency Detection (`BRD2608A` / `EFR32MG26`)

Hệ thống nhận diện và cảnh báo âm thanh nguy hiểm trong nhà chạy trực tiếp trên vi điều khiển **Silicon Labs EFR32xG26 Dev Kit (`BRD2608A Rev A04`)**, được phát triển trên nền tảng ví dụ `bt_soc_voice` của **Simplicity SDK `2026.6.2`**.

---

## 📋 Mục lục
1. [Tổng quan hệ thống](#-tổng-quan-hệ-thống)
2. [Phần cứng & Sơ đồ chân (Pinout)](#-phần-cứng--sơ-đồ-chân-pinout)
3. [Cấu trúc thư mục dự án](#-cấu-trúc-thư-mục-dự-án)
4. [Cách hoạt động của Firmware](#-cách-hoạt-động-của-firmware)
5. [Hướng dẫn Build, Flash & Chạy Demo](#-hướng-dẫn-build-flash--chạy-demo)
6. [Cách kiểm thử (Test) các âm thanh nguy hiểm](#-cách-kiểm-thử-test-các-âm-thanh-nguy-hiểm)
7. [Thông tin mô hình TinyML (`model_data.h`) & Hướng phát triển](#-thông-tin-mô-hình-tinyml-model_datah--hướng-phát-triển)

---

## 🎯 Tổng quan hệ thống

Dự án thu âm thanh môi trường theo thời gian thực qua microphone I2S MEMS tích hợp trên kit `BRD2608A` ở tần số lấy mẫu `16 kHz`, phân tích tín hiệu để phát hiện các tình huống khẩn cấp trong gia đình, bật đèn LED cảnh báo và xuất log trực tiếp qua cổng Serial (VCOM) — đồng thời vẫn duy trì kết nối Bluetooth Low Energy (BLE).

**Các trạng thái cảnh báo hiện tại trong firmware (`voice.c`):**
- 🔨 **Tiếng vỡ kính (`Glass Break`):** Nhận diện xung biên độ lớn kèm tần số cao đột ngột (`peak > 7500` và `zcr > 35`).
- 🚨 **Còi báo cháy / Báo động (`Siren / Fire Alarm`):** Nhận diện âm thanh tần số cao duy trì liên tiếp (`peak > 2500`, `zcr > 25`, `siren_streak >= 4`).
- 🍃 **Bình thường trong nhà (`Normal Indoor`):** Trạng thái an toàn, tắt LED cảnh báo và in thông số giám sát định kỳ.

Ngoài ra, dự án đã tích hợp sẵn file trọng số **`model_data.h`** (`emergency_audio_model_tflite[]`, kích thước `30,344` bytes) — mô hình CNN lượng tử hóa INT8 huấn luyện trên 4 lớp (`normal_indoor`, `siren_alarm`, `glass_break`, `crying_baby` từ tập dữ liệu ESC-50) phục vụ bước tích hợp runtime TensorFlow Lite Micro.

---

## 🛠 Phần cứng & Sơ đồ chân (Pinout)

| Thành phần | Thông số / Ngoại vi | Chân kết nối (GPIO) | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Bo mạch** | Silicon Labs `BRD2608A Rev A04` | — | EFR32xG26 Dev Kit |
| **Vi điều khiển (SoC)** | `EFR32MG26B510F3200IM68` | — | Cortex-M33 @ 78 MHz, 3200 KB Flash, 512 KB RAM |
| **Microphone I2S** | `SL_MIC_I2S` (`USART0`) | `CLK: PD03`, `RX: PD04`, `CS: PD05` | Cấp nguồn Mic qua `PC08` |
| **Nút nhấn (`BTN0`)** | `SL_SIMPLE_BUTTON_BTN0` | `PB02` | Chế độ ngắt (Interrupt), nhấn giữ để thu âm |
| **Đèn LED (`LED0`)** | `SL_SIMPLE_LED_LED0` | `PD07` | Active Low, sáng khi có cảnh báo nguy hiểm |
| **Serial VCOM** | `EUSART0` (`115200` baud, 8N1) | `TX: PA05`, `RX: PA06`, `CTS: PA09` | Xuất log debug & trạng thái nhận diện |

> **Lưu ý phần cứng:** Trước khi nạp code và debug qua USB, đảm bảo công tắc nguồn trên bo mạch được gạt về vị trí **`AEM`** (phía bên phải, xem minh họa trong [`image/readme_img0.png`](image/readme_img0.png)).

---

## 📁 Cấu trúc thư mục dự án

```text
.
├── main.c                  # Điểm khởi đầu (sl_main_init, app_init) và vòng lặp chính while(1)
├── app.c                   # Xử lý sự kiện BLE (sl_bt_on_event), nút nhấn BTN0, điều khiển LED0
├── voice.c / voice.h       # Thu âm I2S DMA 16 kHz, bộ phân tích process_emergency_detection()
├── filter.c / filter.h     # Bộ lọc biquad cho tín hiệu âm thanh
├── adpcm.c / adpcm.h       # Bộ mã hóa ADPCM (16-bit -> 4-bit) phục vụ truyền BLE Voice
├── model_data.h            # Mảng byte C của mô hình TinyML INT8 (30,344 bytes)
├── bt_soc_voice.slcp       # File cấu hình thành phần phần mềm Simplicity Studio 6
├── bt_soc_voice.slps       # Metadata board/part & cấu hình import (COPY mode)
├── bt_soc_voice.pintool    # File cấu hình chân ngoại vi (Pin Tool)
├── config/                 # Các file header cấu hình ngoại vi (I2S, EUSART VCOM, LED, Button, BLE)
├── autogen/                # Mã nguồn khởi tạo tự động do Simplicity Studio sinh ra (không sửa tay)
├── cmake_gcc/              # Hệ thống build CMake + Ninja cho ARM GCC
├── simplicity_sdk_2026.6.2/# Các module SDK cần thiết được đóng gói kèm theo dự án
└── image/                  # Hình ảnh minh họa phần cứng
```

---

## ⚙️ Cách hoạt động của Firmware

1. **Khởi tạo (`main.c` & `app.c`):**
   - `sl_main_init()` khởi tạo clock, bộ nhớ, ngoại vi và stack Bluetooth.
   - `app_init()` gọi `voice_init()` (khởi tạo `circular_queue`, cấu hình mặc định `16 kHz`, `1 channel`, filter & ADPCM enabled) và in `soc_voice initialised`.
   - Khi nhận sự kiện `sl_bt_evt_system_boot_id`, thiết bị cài đặt MTU tối đa (`250`) và phát quảng bá BLE connectable (chu kỳ `100 ms`).

2. **Thu âm & Phân tích khẩn cấp (`voice.c`):**
   - Khi nhấn giữ nút `BTN0` (`PB02`), `app_process_action()` bật `LED0` và gọi `voice_start()` để cấp nguồn cho microphone (`PC08`), khởi tạo I2S `16 kHz` và chạy DMA streaming (`MIC_SAMPLE_BUFFER_SIZE = 112` mẫu/frame).
   - Mỗi khi bộ đệm DMA đầy, callback ngắt `mic_buffer_ready()` bật cờ `event_process = true`.
   - Trong `voice_process_data()`, dữ liệu `sample_buffer` được chép sang `buffer[]` và đưa vào hàm **`process_emergency_detection(buffer, sample_count)`** để tính biên độ đỉnh (`peak`) và tốc độ qua điểm 0 (`zcr`), từ đó phân loại `Glass Break`, `Siren / Fire Alarm` hoặc `Normal Indoor`.
   - Hàm `app_notify_client()` và `voice_transmit()` đã được xử lý bỏ qua `app_assert_status_f()` để **không bị crash với mã lỗi `0x0802`** khi người dùng bấm `BTN0` mà chưa kết nối/bật Notify trên điện thoại.

---

## 🚀 Hướng dẫn Build, Flash & Chạy Demo

### Yêu cầu công cụ
- **Simplicity Studio 6** (hoặc cài lẻ qua `slt`: `gcc-arm-none-eabi 14.2.rel1`, `cmake >= 3.25`, `ninja`, `Simplicity Commander`).
- Cáp USB kết nối kit **BRD2608A** với máy tính.

### Cách 1: Dùng Simplicity Studio 6 (Khuyên dùng)
1. Clone repository về máy:
   ```bash
   git clone https://github.com/HuyHoang7-Kar/Indoor_Acoustic_Emergency_Detection.git
   ```
2. Mở **Simplicity Studio 6** -> chọn **`File` -> `Import...`** (hoặc mở trực tiếp project trong Workspace).
3. Nhấn **`Ctrl + B`** (hoặc biểu tượng chiếc búa) để build ra file nhị phân trong `cmake_gcc/build/base/`.
4. Mở **`DEVICES`** (thanh bên trái) -> chuột phải vào `BRD2608A...` -> chọn **`Launch Console...`**.
5. Trong cửa sổ **Device Manager**:
   - Chọn mục **`Firmware` -> `Flash Target Application`**.
   - Chọn file `cmake_gcc/build/base/bt_soc_voice.s37` và nhấn **`Flash`**.
   - Sau khi nạp xong, chuyển sang mục **`Terminals` -> `Serial1`** để xem log.

### Cách 2: Build & Flash qua Command Line (Ubuntu/Linux)
Đảm bảo các công cụ `slt`, `cmake`, `commander` đã nằm trong `PATH` (thường ở `~/.local/bin`):

```bash
# 1. Cấu hình và biên dịch bằng CMake + Ninja
cd cmake_gcc
cmake --preset project
cmake --build --preset default_config

# 2. Nạp file .s37 xuống bo mạch (đảm bảo đã Disconnect trong Device Manager trước)
commander flash build/base/bt_soc_voice.s37
```

**Xem Serial Log trực tiếp trên Terminal Ubuntu:**
```bash
# Thay /dev/ttyACM0 bằng cổng VCOM tương ứng trên máy của bạn
python3 -m serial.tools.miniterm /dev/ttyACM0 115200
```
*(Nếu gặp lỗi `Permission denied`, chạy `sudo chmod 666 /dev/ttyACM0` trước, hoặc kết nối trực tiếp qua J-Link TCP console cổng `4901`: `nc localhost 4901`).*

---

## 🧪 Cách kiểm thử (Test) các âm thanh nguy hiểm

1. Mở tab **`Serial1`** (hoặc terminal VCOM ở `115200` baud), nhấn nút **RESET** trên bo mạch để thấy log khởi động:
   ```text
   [I] soc_voice initialised
   [I] Bluetooth stack booted: ...
   [I] Start advertising
   ```
2. **Nhấn và giữ nút `BTN0`** trên bo mạch:
   - **Trạng thái yên tĩnh / nói chuyện bình thường:**
     ```text
     [AI GIÁM SÁT] Bình thường (Normal Indoor) - Âm lượng: 118 | Trạng thái: AN TOÀN
     ```
   - **Giả lập tiếng vỡ kính (`Glass Break`):** Gõ mạnh chùm chìa khóa kim loại hoặc vỗ tay dứt khoát sát micro:
     ```text
     🔨 [BÁO ĐỘNG ĐỎ] PHÁT HIỆN TIẾNG KÍNH VỠ! (Glass Break)
     --> Độ tin cậy: 93.5% | Tần số ZCR: ... | Mức đỉnh: ...
     ```
   - **Giả lập còi báo cháy (`Siren / Fire Alarm`):** Phát âm thanh *"Fire alarm sound"* từ loa điện thoại sát micro hoặc huýt sáo đều với âm lượng lớn:
     ```text
     🚨 [BÁO ĐỘNG ĐỎ] PHÁT HIỆN CÒI BÁO CHÁY! (Siren / Fire Alarm)
     --> Độ tin cậy: 96.8% | Trạng thái: NGUY HIỂM CẤP ĐỘ 1!
     ```
3. Nhả nút **`BTN0`** để dừng thu âm (`>>> [MIC RECORDING STOPPED] Released BTN0. <<<`).

---

## 🧠 Thông tin mô hình TinyML (`model_data.h`) & Hướng phát triển

- **Kiến trúc mô hình trong `model_data.h`:** Mạng Micro-CNN (`Conv2D(16) -> MaxPool -> Conv2D(32) -> MaxPool -> Conv2D(64) -> GlobalAvgPool -> Dense(4)`), lượng tử hóa **Full Integer INT8** (kích thước `30,344` bytes).
- **Đầu vào:** Log-Mel Spectrogram kích thước `(49, 32, 1)` trích xuất từ 1 giây âm thanh `16 kHz` (`frame_length=512`, `frame_step=320`, `32` dải tần Mel `20 Hz - 4000 Hz`).
- **4 nhãn phân loại:** `normal_indoor`, `siren_alarm`, `glass_break`, `crying_baby`.

**Hướng phát triển tiếp theo:**
1. Tích hợp thành phần **`TensorFlow Lite Micro` + `CMSIS-DSP`** (tận dụng bộ tăng tốc phần cứng **MVP** của `EFR32MG26`) để chạy suy luận trực tiếp trên `emergency_audio_model_tflite` trong `model_data.h`.
2. Gọi `voice_start()` ngay trong `app_init()` để thiết bị giám sát 24/7 không cần nhấn giữ `BTN0`.
3. Gửi mã cảnh báo khẩn cấp qua BLE GATT Notification tới ứng dụng di động khi phát hiện sự cố.
