# Cấu hình Dòng Thiết bị DTU & Gateway Công nghiệp

<div class="doc-meta-bar">
  <span><strong>Mã tài liệu:</strong> SYNX-DOC-TOOL-003</span>
  <span><strong>Lớp Thiết bị:</strong> <code>SPLC_DeviceClass.DTU</code> &bull; <code>SPLC_DeviceClass.GATEWAY</code></span>
  <span><strong>Phần cứng Trọng tâm:</strong> <code>SYNX-DTU-485</code> &bull; <code>SYNX-GW-220</code></span>
  <span><strong>Giao diện IDE:</strong> <a href="/vi/workspaces/system-tab">Không gian Hệ thống (Ctrl+1)</a></span>
  <span><strong>Kênh Uplink:</strong> MQTT(s) &bull; HTTP(s) REST &bull; Raw TCP Socket</span>
</div>

Dòng thiết bị **SynaptiX DTU (`SYNX-DTU-485`)** và **SynaptiX Gateway (`SYNX-GW-220`)** là các giải pháp phần cứng chuyển đổi và truyền nhận dữ liệu chuyên dụng trong hệ sinh thái SynaptiX. Với trang bị tới 4 cổng RS-485 độc lập kết hợp kênh truyền thông Wi-Fi, Ethernet và 4G/LTE, thiết bị DTU tối ưu cho bài toán thu thập dữ liệu từ hàng chục cụm cảm biến hiện trường và đóng gói đẩy lên hạ tầng Cloud / SCADA doanh nghiệp mà không cần viết mã logic FBD phức tạp.

Khi khởi tạo dự án với mẫu thiết bị **SynaptiX DTU**, toàn bộ thông số cầu nối dữ liệu, bảng quét Modbus và định dạng bản tin JSON được cấu hình trực quan ngay trong [Không gian Hệ thống — System Workspace (`Ctrl+1`)](/vi/workspaces/system-tab). Đối với các dòng thiết bị lai có I/O như SynaptiX Controller hay Remote I/O có mạng, kỹ sư cũng dễ dàng cấu hình các phân hệ truyền thông tương tự qua Tab Hệ thống.

::: tip Hướng dẫn Cấu hình Nhanh Cầu nối DTU Gateway & Transfer
Thực hiện theo các phân mục điều hướng bên trái trong không gian **Hệ thống (`Ctrl+1`)** để cấu hình Gateway hoặc cầu nối truyền dẫn 1-1:
1. **RS-485 Modbus (`Mục 0`):** Khai báo cổng nối tiếp (`1200..115200 bps`), bảng quét thanh ghi Slave hoặc chế độ truyền trong suốt.
2. **Mạng Wi-Fi (`Mục 1`):** Nhập thông tin trạm thu (`SSID`, mật khẩu) với DHCP hoặc IPv4 tĩnh.
3. **Kênh Mạng & Đám mây (`Mục 2..5`):** Cấu hình **MQTT Client**, **TCP Client**, hoặc **Zigbee Wireless** (riêng **HTTP Client** cấu hình qua khối [`HTTP_CLIENT`](/vi/blocks/http-client) trong cụm 16 slot Unified Outbound V3 `0x2000..0x33FF`).
4. **Truyền Dữ liệu 1-1 (`Mục 6 — Transfer 1-1`):** Ghép cặp trực tiếp `Port A ↔ Port B` (`RS-485`, `TCP/UDP Client`, `TCP/UDP Server`, `MQTT`) không qua logic FBD.
:::

---

## 1. Các Phân mục Điều hướng Dọc (`Sections 0 .. 6`)

Thanh điều hướng dọc bên trái chia cấu hình thiết bị thành các phân mục tự động lọc theo năng lực phần cứng, kèm huy hiệu trạng thái trực tiếp (`ports`, `Active`, `Disabled`, hoặc `active/total` route):

### Phân mục `0`: RS-485 Modbus (`ModbusMaster` / `ModbusSlave` / `Transference`)
Thiết lập cổng vật lý (`RS-485 #1 .. #4`), thông số khung truyền (`1200 .. 115200 bps`, `8N1` / `8E1` / `8O1` / `8N2`), thời gian chờ phản hồi và chế độ vận hành:
- **Modbus RTU Master (`ModbusMaster`):** Khai báo danh sách thanh ghi cảm biến cần quét định kỳ (`Slave ID`, `FC01..FC04` / `FC05..FC16`, địa chỉ 1-based, kiểu `INT16`/`UINT16`/`INT32`/`REAL`/`BOOL`, thứ tự byte `ABCD`/`CDAB`/`BADC`/`DCBA`, hệ số nhân `Scale` và tên gợi nhớ Tag).
- **Modbus RTU Slave (`ModbusSlave`):** Đưa cổng về vai trò trạm ngoại vi phục vụ [Bản đồ Thanh ghi SCADA Cố định](/vi/tools/rs485-and-scada-slave) theo mã trạm `Slave ID (1..247)`.
- **Truyền Trong suốt (`Transference` / Passthrough):** Thu nhận nguyên vẹn chuỗi byte thô hoặc ký tự ASCII (đầu cân điện tử, máy quét barcode, máy in công nghiệp) dựa trên khoảng lặng ngắt khung `FrameTimeoutDelayMs` (mặc định `20 ms`, gói tối đa `512..2048 bytes`) để chuyển thẳng ra kênh mạng.

### Phân mục `1`: Mạng Wi-Fi (`Wi-Fi Network`)
Cấu hình phân hệ thu phát Wi-Fi 2.4 GHz (`WifiEnabled`, `WifiAutoReconnect`, `SSID`, `Password`, quét danh sách mạng lân cận kèm chỉ số sóng `dBm`) kết hợp chế độ **DHCP** hoặc IP Tĩnh (`StaticIp`, `SubnetMask`, `Gateway`, `Primary/Secondary DNS`) và kiểm tra địa chỉ `MAC` phần cứng.

### Phân mục `2 .. 5`: MQTT Client, HTTP Client, TCP Client & Zigbee Wireless
Thiết lập các kênh truyền thông IP và vô tuyến theo năng lực thiết bị:

| Phân mục | Tham số Cấu hình Trọng tâm | Độ tin cậy & Ghi chú Giao thức |
| :--- | :--- | :--- |
| `MQTT Client` (`Mục 2`) | Broker Host, Port (`1883`/`8883`), Client ID, Username/Password, Publish/Subscribe Topic, `QoS 0/1/2`, `Retain`. | Hỗ trợ đầy đủ chứng chỉ X.509 Root CA & Mutual TLS (`mTLS`), ghi đè SNI, cùng bản tin di chúc Last Will & Testament (LWT). |
| `HTTP Client` (`Mục 3`) | Cấu hình qua khối [`HTTP_CLIENT`](/vi/blocks/http-client) trên Sơ đồ Logic (`POST`/`PUT`, `Url <= 87 ký tự`, `CustomHeaders <= 95 ký tự` tại `0x3900..0x3BFF`). | Dùng chung cụm **16 slot Unified Outbound V3** (`0x2000..0x33FF`) với `MQTT_PUB`. |
| `TCP Client` (`Mục 4`) | `RemoteHost:RemotePort`, `ReconnectDelaySec`, gói giữ phiên `HeartbeatPayload` (`PING`) và Gói Báo danh chuẩn IEC 62443 (`None`, `OnConnect`, `PrependToEveryPacket`). | Hỗ trợ luồng Socket thô liên tục hoặc bản mẫu tùy biến (`<= 128 ký tự`). |
| `Zigbee Wireless` (`Mục 5`) | PAN ID, kênh RF, vai trò Coordinator/Router và các nút cảm biến (`0x1700..0x173F`). | Hiển thị trên các dòng phần cứng có hỗ trợ Zigbee. |

### Phân mục `6`: Truyền Dữ liệu Port-to-Port (`Transfer 1-1`)

![Không gian Cấu hình DTU Transfer 1-1 trên SynaptiX IDE](/images/synaptix_dtu_transfer.png)

**Data Transfer (Port-to-Port 1-1)** là phân hệ định tuyến luồng byte thuần túy dành cho `SYNX-DTU-485` và các Gateway hỗ trợ Transfer, ghép cặp trực tiếp giữa cổng nối tiếp và kênh mạng mà **không cần qua khối logic FBD**:

- **Công tắc Tổng (`Enable DTU Transfer`):** Bật/tắt toàn bộ động cơ chuyển tiếp 1-1; khi tắt, vùng cấu hình được làm mờ an toàn mà không làm mất bảng định tuyến đã khai báo.
- **Bảng Định tuyến 1-1 (`Max 8 Routes`):** Nhấn **+ Add Route** để ghép cặp `Port A ↔ Port B` giữa `RS-485 #1..#4`, `Client` (TCP/UDP), `Server` (TCP/UDP) hoặc `MQTT`. Mỗi cổng chỉ được tham gia tối đa **1 tuyến hoạt động** để chống xung đột bus. Tùy chỉnh `Direction` (hai chiều `Bidirectional` hoặc một chiều), `PayloadMode` (`Raw`, `JSON`, `Modbus TCP↔RTU`), `FrameTimeoutMs` (mặc định `20 ms`) và `MaxPacketSize` (mặc định `512` bytes).
- **Thẻ Cấu hình Kênh Đích (`Endpoint Channels`):**
  - **Client Channel (TCP / UDP):** Giao thức (`TCP` / `UDP`), `Remote Host`, `Port`, `Heartbeat Payload`, `Registration Payload`, kèm tùy chọn `Hex Payload` và `Clear serial buffer on connect`.
  - **Local Server Channel (TCP / UDP):** Giao thức (`TCP` / `UDP`), `Listen Port`, số lượng kết nối tối đa `Max (1..4)` và `Kick old client`.
  - **MQTT Transfer Channel:** Chọn `Data Encoding` (`Hex String`, v.v.), `Publish Topic` và `Subscribe Topic` (dùng chung cấu hình MQTT Broker toàn cục).
- **Cột Giám sát Lưu lượng (`1-1 TRANSFER & TRAFFIC`):** Hiển thị trực tiếp trạng thái từng tuyến (`Standby`, `Active`, `Disabled`) cùng bộ đếm gói tin `TxPackets` / `RxPackets` và nút **Refresh**.

---

## 2. Trình Hướng dẫn Nhanh 1-2-3 (`Quick Wizard`) Cho Hiện trường

Khi cần cấu hình nhanh các cảm biến Modbus tiêu chuẩn ngay tại tủ điện nhà máy, hãy nhấn nút **Hướng dẫn Nhanh 1-2-3 (`Quick Wizard`)** trên thanh công cụ để hoàn tất trong 3 bước gọn nhẹ:

1. **Bước 1 — Khai báo Thanh ghi Cảm biến (`FastRegisters`):** Chọn tốc độ Baud (`9600 8N1`), nhập Slave ID, địa chỉ thanh ghi, kiểu dữ liệu, hệ số nhân `Scale` và tên biến (VD: `NhietDo_C`, `CongSuat_kW`). Nút **Tiếp theo** tự động mở khóa ngay khi có ít nhất 1 kênh hợp lệ.
2. **Bước 2 — Chọn Máy chủ Đích Uplink:** Chọn `MQTT`, `HTTP REST` hoặc `TCP Socket` và điền địa chỉ Host/URL cùng Topic/Header nhận tin.
3. **Bước 3 — Thiết lập Chu kỳ, Xem trước JSON & Hoàn tất:** Chọn chu kỳ đẩy tin `PublishIntervalSec` (mặc định `10 giây`), kiểm tra bản tin mẫu trên thẻ `LivePayloadPreview`, và nhấn **Áp dụng & Sinh Sơ đồ** để hoàn thành trong chưa đầy 60 giây.

---

## 3. Trình Phân tích Khung Wire Modbus RTU & Bộ Bắt Gói tin Trực tiếp

Cột **Chẩn đoán Cảm biến & Phân tích Khung truyền (`Inspector`)** có thể đóng/mở bên phải cung cấp khả năng soi chiếu sâu tới từng byte trên đường dây RS-485 mà không cần dùng thêm cáp chuyển đổi USB-RS485 rời hay phần mềm thử nghiệm bên thứ ba:

<div class="synx-proto-card">
<div class="synx-proto-header">
<div class="synx-proto-title">PHÂN TÍCH KHUNG TRUYỀN MODBUS RTU</div>
<span class="synx-proto-status">COM4 · 9600-8-N-1</span>
</div>
<div class="synx-proto-body">
<div class="synx-proto-grid">
<div class="synx-proto-item">
<span class="synx-proto-label">Trạm đích:</span>
<span class="synx-proto-val">Slave 1 (FC03 · 40001)</span>
</div>
<div class="synx-proto-item">
<span class="synx-proto-label">Độ trễ:</span>
<span class="synx-proto-val">14 ms <span class="synx-proto-badge-ok">TỐT</span></span>
</div>
<div class="synx-proto-item">
<span class="synx-proto-label">Giá trị Kỹ thuật:</span>
<span class="synx-proto-val font-mono">28.4 °C</span>
</div>
<div class="synx-proto-item">
<span class="synx-proto-label">Thanh ghi Thô:</span>
<span class="synx-proto-val font-mono">284 (0x011C)</span>
</div>
</div>
<div class="synx-proto-divider"></div>
<div class="synx-proto-stream">
<div class="synx-stream-row">
<span class="synx-stream-tag">Khung Hỏi TX (8B):</span>
<div class="synx-byte-badges">
<div class="synx-byte-group"><span class="synx-byte">01</span><span class="synx-byte-sub">Addr</span></div>
<div class="synx-byte-group"><span class="synx-byte">03</span><span class="synx-byte-sub">FC03</span></div>
<div class="synx-byte-group"><span class="synx-byte">00 00</span><span class="synx-byte-sub">Start</span></div>
<div class="synx-byte-group"><span class="synx-byte">00 01</span><span class="synx-byte-sub">Count</span></div>
<div class="synx-byte-group"><span class="synx-byte">84 0A</span><span class="synx-byte-sub">CRC-16</span></div>
<span class="synx-proto-badge-ok">CRC-16 Hợp lệ</span>
</div>
</div>
<div class="synx-stream-row">
<span class="synx-stream-tag">Phản hồi RX (7B):</span>
<div class="synx-byte-badges">
<div class="synx-byte-group"><span class="synx-byte">01</span><span class="synx-byte-sub">Addr</span></div>
<div class="synx-byte-group"><span class="synx-byte">03</span><span class="synx-byte-sub">FC03</span></div>
<div class="synx-byte-group"><span class="synx-byte">02</span><span class="synx-byte-sub">Bytes</span></div>
<div class="synx-byte-group"><span class="synx-byte">01 1C</span><span class="synx-byte-sub">Data</span></div>
<div class="synx-byte-group"><span class="synx-byte">B8 49</span><span class="synx-byte-sub">CRC-16</span></div>
<span class="synx-proto-badge-ok">CRC-16 Hợp lệ</span>
</div>
</div>
</div>
</div>
</div>

### 3.1 Trình Phân tích Khung Wire Modbus RTU
- **Bóc tách Cấu trúc Byte (`ToggleWireFrame`):** Tách bạch rõ ràng từng thành phần trong gói hỏi `TX` và gói trả lời `RX`: `[ Slave ID ]`, `[ Mã hàm FC ]`, `[ Địa chỉ Wire 0-Based ]`, `[ Số Thanh ghi / Số Byte ]`, `[ Dữ liệu ]` và `[ Mã kiểm tra CRC-16 ]`.
- **Đọc Thử Đơn lẻ & Quét Liên tục Thời gian thực:** Nhấn Đọc Thử 1 Lần (`Read Once`) để phát lệnh kiểm tra ngay qua bo mạch đang kết nối, hoặc bật **Quét Liên tục (`Continuous Polling`)** để theo dõi **Giá trị Đã Quy đổi**, **Giá trị Thanh ghi Thô** và **Độ trễ Phản hồi (`ms`)** cập nhật trực tiếp.
- **Gợi ý Chẩn đoán Lỗi Tự động:** Các dải băng trạng thái chuẩn màu ANSI/ISA-101 (`Tốt`, `Cảnh báo`, `Lỗi`) tự động giải thích nguyên nhân Timeout, sai mã kiểm tra CRC hoặc mã ngoại lệ Modbus (`0x01..0x0B`) kèm hướng khắc phục đấu nối/địa chỉ.

### 3.2 Bộ Bắt Gói tin & Màn hình Chẩn đoán Trực tiếp (`Diagnostic Terminal`)
Chuyển sang tab **Giám sát & Bắn thử Trực tiếp** để kiểm thử luồng chuyển tiếp từ RS-485 lên Cloud:
- **Bắn thử Chuỗi ASCII hoặc Mã HEX (`TerminalSendFormat`):** Cho phép bơm thử chuỗi văn bản UTF-8 (VD: `TEMP:28.4,HUM:62.1`) hoặc chuỗi byte Hex nhị phân (VD: `01 03 00 00 00 02 C4 0B`).
- **Nhật ký Gói tin Song công:** Ghi vết chi tiết kèm dấu thời gian cho từng khung `[TX RS-485]`, `[RX RS-485]`, kết quả đối chiếu CRC-16, kết quả biên dịch mẫu JSON và phản hồi xác nhận từ máy chủ `[UPLINK MQTT/HTTP/TCP]` (`PUBACK` / `HTTP 200 OK`).

---

## 4. Tự động Đồng bộ Sơ đồ Khối FBD & Đọc Ngược Cấu hình từ Thiết bị

DTU Gateway Studio liên kết **đồng bộ hai chiều** với kiến trúc đồ thị logic của SynaptiX IDE, không bị đóng kín cứng nhắc như các phần mềm cấu hình DTU rời rạc truyền thống:

### 4.1 Tự động Sinh & Nối dây Khối hàm FBD (`AutoGenerateFbd`)
Khi bật tùy chọn **Tự động sinh sơ đồ khối FBD (`AutoGenerateFbd = true`)**, ngay khi lưu/áp dụng cấu hình DTU, hệ thống sẽ tự động kiến tạo toàn bộ mạch truyền thông trên [Sơ đồ Logic (`Ctrl+2`)](/vi/workspaces/logic-graph-tab):
- Khởi tạo các thanh ghi `VREG` đúng kiểu dữ liệu vật lý trong [Danh mục Biến (`Ctrl+3`)](/vi/workspaces/tag-catalog-tab) kèm tên gợi nhớ và đơn vị đo.
- Đặt và cấu hình các khối quét [`MB_READ`](/vi/blocks/mb-read) gom nhóm tối ưu theo từng Slave ID.
- Tự động đi dây từ các chân ngõ ra cảm biến sang khối [`MQTT_PUB`](/vi/blocks/mqtt-pub), [`HTTP_CLIENT`](/vi/blocks/http-client) hoặc [`TCP_CLIENT`](/vi/blocks/tcp-client) — nhờ đó kỹ sư có thể dễ dàng gắn thêm các khối so sánh cảnh báo tại chỗ [`COMPARATOR`](/vi/blocks/comparator), hiệu chuẩn [`SCALE`](/vi/blocks/scale) hoặc trễ chống nhiễu [`TON`](/vi/blocks/ton) ngay trên cùng một lưu đồ!

### 4.2 Đọc Ngược Cấu hình từ Thiết bị Vật lý (`F6` / `UploadFromDevice`)
Khi cắm cáp vào một thiết bị `SYNX-DTU-485` đang vận hành tại nhà máy và nhấn phím `F6` (hoặc nút **Đọc từ Thiết bị** trên thanh tiêu đề DTU Studio), SynaptiX IDE sẽ tải toàn bộ ảnh cấu hình đang hoạt động trong bộ nhớ Flash lên máy tính, tự động chuyển sang giao diện **DTU Gateway Studio** và khôi phục chính xác 100% thông số cổng RS-485, mạng Wi-Fi, cấu hình Uplink MQTT/HTTP/TCP, bản tin di chúc LWT và sơ đồ FBD.

---

## Tài liệu Liên quan

- [Cấu hình RS-485 & Bản đồ SCADA Slave (`Ctrl+Shift+B`)](/vi/tools/rs485-and-scada-slave)
- [Bảo mật MQTT TLS & Cấu hình Wi-Fi (`Ctrl+Shift+M` / `W`)](/vi/tools/mqtt-and-wifi-config)
- [Kịch bản Tích hợp Thực tế (AN-001 & AN-002)](/vi/tools/application-notes)