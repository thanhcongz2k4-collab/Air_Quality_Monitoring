
# Air Quality Monitoring (ESP32)

Hệ thống giám sát chất lượng không khí sử dụng **ESP32** + các cảm biến môi trường. Thiết bị đọc dữ liệu cảm biến theo chu kỳ, **gửi dữ liệu lên Google Sheets** (thông qua Google Apps Script Web App) và hỗ trợ **điều khiển từ xa qua MQTT** để:

- **OTA Update**: cập nhật firmware qua Internet bằng cách tải `firmware.bin` từ GitHub.
- **WiFi Re-config**: xoá WiFi đã lưu để thiết bị tự bật AP cấu hình lại.

---

## Mục lục

- [1. Tổng quan hệ thống](#1-tổng-quan-hệ-thống)
- [2. Kiến trúc & luồng dữ liệu](#2-kiến-trúc--luồng-dữ-liệu)
- [3. Phần cứng](#3-phần-cứng)
- [4. Firmware (ESP32)](#4-firmware-esp32)
- [5. Định dạng dữ liệu (payload)](#5-định-dạng-dữ-liệu-payload)
- [6. Thiết lập Google Sheets + Apps Script](#6-thiết-lập-google-sheets--apps-script)
- [7. Cấu hình WiFi cho thiết bị](#7-cấu-hình-wifi-cho-thiết-bị)
- [8. MQTT điều khiển OTA / WiFi Config](#8-mqtt-điều-khiển-ota--wifi-config)
- [9. Quy trình OTA qua GitHub (Windows)](#9-quy-trình-ota-qua-github-windows)
- [10. Tuỳ chỉnh nhanh](#10-tuỳ-chỉnh-nhanh)
- [11. Troubleshooting (lỗi thường gặp)](#11-troubleshooting-lỗi-thường-gặp)

---

## 1. Tổng quan hệ thống

Thiết bị ESP32 chạy Arduino + FreeRTOS tasks:

- **Đọc cảm biến** mỗi 1 giây (DHT11, MQ2, PM2.5/dust).
- **Gửi dữ liệu HTTP (JSON)** lên Google Apps Script theo chu kỳ (mặc định trong code: **30 phút**).
- **Giữ kết nối MQTT** để nhận lệnh `update_firmware` hoặc `wifi_config`.
- **LED trạng thái WiFi/OTA** để quan sát nhanh tình trạng.

Thành phần chính trong repo:

- `src/`: chương trình chính chạy trên ESP32.
- `lib/firmware/`: thư viện đọc cảm biến + device id + LED.
- `lib/server/`: WiFi connect + web cấu hình WiFi + HTTP gửi data + MQTT + OTA.
- `update_firmware/`: script và batch file hỗ trợ đẩy `firmware.bin` lên GitHub + gửi lệnh OTA qua MQTT.

---

## 2. Kiến trúc & luồng dữ liệu

### 2.1 Sơ đồ tổng thể

```mermaid
flowchart LR
	subgraph Device[ESP32 Device]
		S1[DHT11\nTemp/Humidity]
		S2[MQ2\nGas ppm]
		S3[GP2Y1010/MP25\nDust density]
		FW[Firmware\nFreeRTOS tasks]
		S1 --> FW
		S2 --> FW
		S3 --> FW
	end

	FW -->|HTTP POST JSON| GAS[Google Apps Script Web App]
	GAS -->|Append Row| GSheet[Google Sheets]

	PC[PC/Server\nScripts] -->|MQTT publish| Broker[(test.mosquitto.org)]
	Broker -->|MQTT subscribe\nota/<deviceId>/#| FW

	FW -->|HTTP GET firmware.bin| GH[GitHub Raw\nfirmware.bin]
```

### 2.2 Luồng chạy chính (trong `src/main.cpp`)

- **ReadSensorsTask** (core 0): đọc cảm biến mỗi 1 giây và lưu vào biến toàn cục có mutex.
- **SendHTTPTask** (core 0): định kỳ lấy dữ liệu + tạo JSON payload + gửi lên Apps Script.
- **CheckUpdateFirmwareTask** (core 1): chạy `MQTTLoop()` liên tục; nếu có lệnh update thì gọi `OtaUpdate()`.
- **LedTask** (core 1): nháy LED theo trạng thái WiFi / update.

---

## 3. Phần cứng

### 3.1 Danh sách

- ESP32 DevKit (PlatformIO board: `esp32dev`)
- Cảm biến nhiệt độ/độ ẩm: **DHT11**
- Cảm biến khí gas: **MQ2** (đọc ADC)
- Cảm biến bụi: **GP2Y1010AU0F** (thư viện `MP25`)
- 1 LED báo trạng thái (mặc định LED **active LOW**)

### 3.2 Mapping chân (theo `src/all_header.h`)

| Thiết bị | Chân ESP32 | Ghi chú |
|---|---:|---|
| MQ2 (ADC) | GPIO34 | ADC1 (khuyến nghị dùng ADC1 khi WiFi hoạt động) |
| DHT11 (data) | GPIO21 | 1-wire |
| GP2Y1010 LED | GPIO23 | điều khiển LED của cảm biến bụi |
| GP2Y1010 Vo (ADC) | GPIO32 | ADC1 |
| LED WiFi/Status | GPIO27 | active LOW (LOW = sáng) |

### 3.3 Lưu ý phần cứng quan trọng

- **MQ2 thường cấp 5V** và output analog có thể >3.3V → nên dùng **mạch chia áp** trước khi đưa vào ADC ESP32.
	- Trong code, class `MQ2` có tham số `divider` để bù lại hệ số chia áp (nếu có).
- **GP2Y1010** thường hoạt động tốt ở 5V; tuy nhiên project đang cấu hình `MP25(..., Vcc=3.3)` trong `src/main.cpp`. Hãy đảm bảo giá trị `Vcc` khớp với thực tế bạn cấp cho module.

---

## 4. Firmware (ESP32)

### 4.1 Công nghệ/ thư viện

- PlatformIO + Arduino framework
- FreeRTOS tasks (trên ESP32)
- MQTT: `PubSubClient` (khai báo trong `platformio.ini`)
- HTTP client + OTA Update: `HTTPClient`, `Update`

### 4.2 Thông tin cấu hình chính

- Board/Env: xem `platformio.ini` (`[env:esp32dev]`)
- Baudrate Serial: `115200`
- URL Apps Script nhận dữ liệu: khai báo tại `src/all_header.h` biến `scriptURL`

### 4.3 Build / Upload / Monitor

Yêu cầu:

- Cài VS Code + PlatformIO extension (hoặc PlatformIO Core CLI)

Lệnh CLI (Windows PowerShell/CMD) tại thư mục project:

```bash
pio run
pio run -t upload
pio device monitor -b 115200
```

### 4.4 LED trạng thái

LED status được điều khiển ở `lib/firmware/src/led.cpp` (LED **active LOW**). Pattern hiện tại:

| Trạng thái | Ý nghĩa | Nháy LED (xấp xỉ) |
|---|---|---|
| `WIFI_CONNECTING` | đang thử kết nối WiFi | ON 80ms / OFF 100ms (lặp) |
| `WIFI_CONNECTED` | đã kết nối WiFi | 2 nháy nhanh (80/100), rồi 1 nháy và OFF ~3s |
| `WIFI_DISCONNECTED` | mất WiFi | ON 500ms / OFF 500ms (lặp) |
| `UPDATE_AVAILABLE` | có lệnh OTA | ON 80ms / OFF 500ms (lặp) |

---

## 5. Định dạng dữ liệu (payload)

Thiết bị gửi JSON theo format trong `lib/server/src/payload_format.cpp`:

```json
{
	"location": "A101",
	"temp": 27.3,
	"humid": 55.1,
	"pm25": 12.4,
	"gas": 310.0
}
```

Giải thích trường dữ liệu:

- `location`: ID thiết bị (lấy từ MAC theo bảng mapping trong `lib/firmware/src/device_id.cpp`).
- `temp`: nhiệt độ (°C)
- `humid`: độ ẩm (%)
- `pm25`: mật độ bụi (µg/m³) đọc từ cảm biến bụi (thư viện `MP25`).
- `gas`: nồng độ khí (ppm) tính từ MQ2 (theo đường cong log-log).

---

## 6. Thiết lập Google Sheets + Apps Script

Mục tiêu: tạo 1 Google Sheet + Apps Script Web App để nhận **HTTP POST JSON** và ghi thành từng dòng.

### 6.1 Tạo Google Sheet

Tạo sheet và đặt header gợi ý:

`Timestamp | location | temp | humid | pm25 | gas`

### 6.2 Tạo Apps Script Web App

Trong Google Sheet: `Extensions` → `Apps Script` → dán code ví dụ dưới đây vào `Code.gs`.

> Gợi ý: đoạn script dưới đây chấp nhận cả key "cũ" và "mới" để dễ tương thích (nếu bạn từng dùng format khác).

```javascript
function doPost(e) {
	const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();

	try {
		const data = JSON.parse(e.postData.contents);

		const location = data.location || data.Node || '';
		const temp = (data.temp !== undefined) ? data.temp : (data.Temperature !== undefined ? data.Temperature : '');
		const humid = (data.humid !== undefined) ? data.humid : (data.Humidity !== undefined ? data.Humidity : '');
		const pm25 = (data.pm25 !== undefined) ? data.pm25 : (data.FineDust !== undefined ? data.FineDust : '');
		const gas = (data.gas !== undefined) ? data.gas : '';

		sheet.appendRow([new Date(), location, temp, humid, pm25, gas]);
		return ContentService.createTextOutput('OK');
	} catch (err) {
		return ContentService.createTextOutput('ERROR: ' + err.message);
	}
}
```

Deploy Web App:

1. `Deploy` → `New deployment`
2. `Type`: Web app
3. `Execute as`: Me
4. `Who has access`: Anyone
5. Deploy và copy **Web app URL**

### 6.3 Cập nhật URL vào firmware

Thay `scriptURL` trong `src/all_header.h` bằng URL Web app bạn vừa deploy.

### 6.4 Ghi chú về HTTP response

Trong `lib/server/src/server.cpp`, thiết bị đang coi **HTTP status 302** là gửi thành công (Apps Script đôi khi redirect). Vì vậy nếu Web App trả về 200/OK thì Serial có thể log “Lỗi khi gửi dữ liệu!” dù dữ liệu vẫn đã được append.

---

## 7. Cấu hình WiFi cho thiết bị

Thiết bị tự lưu WiFi vào flash (NVS Preferences). Cơ chế:

1. Nếu đã có SSID/PASS trong flash → thử kết nối tối đa ~30 giây.
2. Nếu thất bại hoặc chưa có WiFi → bật **AP mode cấu hình WiFi** trong tối đa **5 phút**.

### 7.1 AP mode (WiFi Config Portal)

- SSID AP: `ESP32_<DeviceId>` (VD: `ESP32_A101`)
- Password AP: `12345678`
- IP portal: `http://192.168.4.2/`
- (Tuỳ máy) mDNS: `http://wificonfig.local/`

Sau khi nhập SSID/PASS và bấm lưu, thiết bị sẽ restart và thử kết nối vào WiFi mới.

### 7.2 Ép cấu hình lại WiFi từ xa (bằng script)

Nếu thiết bị đang online (đã vào WiFi + MQTT OK), bạn có thể gửi lệnh để **xoá WiFi đã lưu** và buộc thiết bị bật lại AP portal cấu hình:

```bash
pip install paho-mqtt
python wifi_config.py
```

Script sẽ publish MQTT retained message tới `ota/<deviceId>/wifi_config`.

---

## 8. MQTT điều khiển OTA / WiFi Config

### 8.1 Broker

- Broker: `test.mosquitto.org`
- Port: `1883`

### 8.2 Topic

Thiết bị tự lấy `deviceId` bằng hàm `GetDeviceId()`.

- OTA update:
	- Topic: `ota/<deviceId>/update_firmware`
	- Payload: `true` (retained)
- Yêu cầu xoá WiFi (để cấu hình lại):
	- Topic: `ota/<deviceId>/wifi_config`
	- Payload: `true` (retained)

Khi xử lý xong, firmware sẽ publish lại `false` (retained) để “xoá lệnh”.

---

## 9. Quy trình OTA qua GitHub (Windows)

OTA trong project hoạt động theo mô hình:

1. Build firmware → tạo `.pio/build/esp32dev/firmware.bin`
2. Script copy `firmware.bin` vào repo OTA `update_firmware/firmware/` và `git push` lên GitHub
3. Script publish MQTT retained message `true` để các thiết bị tự OTA
4. Thiết bị tải firmware từ URL hard-code trong `lib/server/src/server.cpp`:


### 9.1 Chuẩn bị

- Cài Git + đăng nhập GitHub trên máy
- Cài Python 3
- Cài thư viện MQTT cho Python:

```bash
pip install paho-mqtt
```

- Clone repo OTA vào đúng thư mục (chỉ làm 1 lần):


### 9.2 Chạy update

1) Build firmware:

```bash
pio run
```

2) Chạy batch update:

- Chạy `start_update_firmware.bat` (ở thư mục gốc project).

Script sẽ:

- Copy firmware.bin mới
- Tăng version trong `ver.txt`
- Commit + push lên GitHub
- Chạy `update_firmware/mqtt_start.py` để gửi lệnh OTA tới danh sách thiết bị

> Lưu ý: danh sách thiết bị trong `update_firmware/mqtt_start.py` cần khớp với ID mà thiết bị đang dùng (xem `lib/firmware/src/device_id.cpp`).

---

## 10. Tuỳ chỉnh nhanh

- Thay chân GPIO: `src/all_header.h`
- Thay URL Google Apps Script: `src/all_header.h` (`scriptURL`)
- Thay chu kỳ gửi dữ liệu:
	- `src/main.cpp` trong `SendHTTPTTask` (hiện đang đặt `1800000 ms` ≈ 30 phút)
- Thêm/sửa mapping device ID:
	- `lib/firmware/src/device_id.cpp` (mapping MAC → "A101"/"B202"/"C303"...)
- Thay broker MQTT / firmware URL OTA:
	- `lib/server/src/server.cpp` (`mqtt_server`, `firmware_url`)

---

## 11. Troubleshooting (lỗi thường gặp)

### 11.1 Thiết bị không kết nối được WiFi

- Kiểm tra Serial Monitor: có log “Không kết nối được WiFi -> Bật AP config mode”.
- Kết nối vào AP `ESP32_<DeviceId>` (pass `12345678`) và mở `http://192.168.4.2/` để cấu hình lại.

### 11.2 Không mở được trang cấu hình WiFi

- IP portal mặc định của project là **192.168.4.2** (không phải 192.168.4.1).
- Thử tắt 4G/5G trên điện thoại khi đang kết nối WiFi AP (để tránh tự chuyển mạng).
- Nếu mDNS không chạy, dùng URL IP trực tiếp.

### 11.3 MQTT không nhận lệnh OTA

- Broker `test.mosquitto.org` là public broker, đôi khi không ổn định.
- Đảm bảo thiết bị đã kết nối WiFi Internet và log có “MQTT kết nối thành công!”
- Đảm bảo topic đúng: `ota/<deviceId>/update_firmware`.

### 11.4 OTA bị lỗi HTTP

- Kiểm tra URL `firmware.bin` có truy cập được từ mạng đang dùng.
- Đảm bảo repo firmware là public, và file `firmware.bin` tồn tại ở nhánh `main`.

### 11.5 Dữ liệu không lên Google Sheets

- Kiểm tra `scriptURL` trong firmware.
- Xem Serial: có in `HTTP Response: ...`.
- Kiểm tra Apps Script phần `Executions`/Logs để xem lỗi parse JSON.

---

### Tài liệu con (tham khảo)

- `lib/server/README.md`: hướng dẫn tạo Apps Script (có thể cần chỉnh key theo payload hiện tại).
- `lib/firmware/README.md`: mô tả thư viện cảm biến.

