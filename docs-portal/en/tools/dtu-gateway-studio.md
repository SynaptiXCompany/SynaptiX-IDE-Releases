# Dedicated DTU & Industrial Gateway Configuration

<div class="doc-meta-bar">
  <span><strong>Document ID:</strong> SYNX-DOC-TOOL-003</span>
  <span><strong>Device Classes:</strong> <code>SPLC_DeviceClass.DTU</code> &bull; <code>SPLC_DeviceClass.GATEWAY</code></span>
  <span><strong>Target Hardware:</strong> <code>SYNX-DTU-485</code> &bull; <code>SYNX-GW-220</code></span>
  <span><strong>IDE Interface:</strong> <a href="/workspaces/system-tab">System Workspace (Ctrl+1)</a></span>
  <span><strong>Uplinks:</strong> MQTT(s) &bull; HTTP(s) REST &bull; Raw TCP Socket</span>
</div>

The **SynaptiX DTU (`SYNX-DTU-485`)** and **SynaptiX Gateway (`SYNX-GW-220`)** are dedicated communication and protocol conversion hardware families in the SynaptiX ecosystem. Outfitted with up to 4 independent physical RS-485 ports alongside Wi-Fi, Ethernet, and cellular 4G/LTE connectivity, DTU devices are optimized for zero-code telemetry concentration and cloud ingestion without requiring graphical FBD logic programming.

When creating a new project with the **SynaptiX DTU** hardware preset, all fieldbus polling schedules, protocol conversion bridges, and telemetry JSON templates are configured directly within the [System Workspace (`Ctrl+1`)](/workspaces/system-tab). Hybrid edge devices with physical I/O (such as SynaptiX Controllers or networked Remote I/O units) also utilize the same System Workspace to provision their communication channels.

::: tip Quick DTU Gateway & Transfer Commissioning Guide
Follow the guided subsystem sections in the left sidebar of the **System (`Ctrl+1`)** workspace to configure your gateway or pure 1-1 bridge:
1. **RS-485 Modbus (`Section 0`):** Configure serial ports (`1200..115200 bps`), cyclic slave register polling, or serial passthrough mode.
2. **Wi-Fi Network (`Section 1`):** Configure wireless station credentials (`SSID` & Password) with DHCP or Static IPv4 addressing.
3. **Cloud & Socket Channels (`Sections 2..5`):** Configure **MQTT Client**, **TCP Client**, or **Zigbee Wireless** (while **HTTP Client** webhooks are authored via [`HTTP_CLIENT`](/blocks/http-client) blocks in Unified Outbound V3 `0x2000..0x33FF`).
4. **Data Transfer 1-1 (`Section 6`):** Pair `Port A ↔ Port B` directly (`RS-485`, `TCP/UDP Client`, `TCP/UDP Server`, `MQTT`) for zero-logic Port-to-Port forwarding.
:::

---

## 1. Guided Subsystem Navigation (`Sections 0 .. 6`)

The left navigation rail organizes device communication into capability-filtered sections, each displaying a live status pill (`ports`, `Active`, `Disabled`, or `active/total` routes):

### Section `0`: RS-485 Modbus (`ModbusMaster` / `ModbusSlave` / `Transference`)
Configures the physical RS-485 port (`RS-485 #1 .. #4`), framing (`1200 .. 115200 bps`, `8N1` / `8E1` / `8O1` / `8N2`), turnaround timing, and operating mode:
- **Modbus RTU Master (`ModbusMaster`):** Define cyclic sensor channels (`Slave ID`, `FC01..FC04` / `FC05..FC16`, 1-based address, `INT16`/`UINT16`/`INT32`/`REAL`/`BOOL`, endianness `ABCD`/`CDAB`/`BADC`/`DCBA`, linear scale factor, and target tag alias).
- **Modbus RTU Slave (`ModbusSlave`):** Exposes the [Fixed SCADA Slave Register Map](/tools/rs485-and-scada-slave) to external masters on the selected Slave ID (`1..247`).
- **Transparent Serial Passthrough (`Transference`):** Captures arbitrary raw byte or ASCII frames (scales, barcode scanners, legacy printers) delimited by silent `FrameTimeoutDelayMs` (default `20 ms`, max packet `512..2048 bytes`) and forwards them directly over the network.

### Section `1`: Wi-Fi Network (`Wi-Fi`)
Configures onboard 2.4 GHz wireless station connectivity (`WifiEnabled`, `WifiAutoReconnect`, `SSID`, `Password`, nearby network scan list with `dBm` RSSI indicators) alongside **DHCP** or Static IPv4 (`StaticIp`, `SubnetMask`, `Gateway`, `Primary/Secondary DNS`) and hardware MAC inspection.

### Sections `2 .. 5`: MQTT Client, HTTP Client, TCP Client & Zigbee Wireless
Configures IP and wireless protocol channels according to hardware capabilities:

| Section | Key Configuration Parameters | Reliability & Protocol Notes |
| :--- | :--- | :--- |
| `MQTT Client` (`Section 2`) | Broker Host, Port (`1883`/`8883`), Client ID, Username/Password, Publish/Subscribe Topics, `QoS 0/1/2`, `Retain`. | Full X.509 Root CA & Mutual TLS (`mTLS`), SNI override, plus Last Will & Testament (LWT) offline detection. |
| `HTTP Client` (`Section 3`) | Managed via [`HTTP_CLIENT`](/blocks/http-client) blocks in Logic Graph (`POST`/`PUT`, `Url <= 87 chars`, `CustomHeaders <= 95 chars` in `0x3900..0x3BFF`). | Shares the 16-slot **Unified Outbound V3** pool (`0x2000..0x33FF`) with `MQTT_PUB`. |
| `TCP Client` (`Section 4`) | `RemoteHost:RemotePort`, `ReconnectDelaySec`, `HeartbeatPayload` (`PING`), and IEC 62443 Station Registration Packet (`None`, `OnConnect`, `PrependToEveryPacket`). | Supports persistent raw socket streaming or custom macro templates (`<= 128 chars`). |
| `Zigbee Wireless` (`Section 5`) | PAN ID, RF Channel, Coordinator/Router role, and polling nodes (`0x1700..0x173F`). | Available on Zigbee-equipped hardware presets. |

### Section `6`: Data Transfer (`Port-to-Port 1-1`)

![SynaptiX DTU Transfer 1-1 Port-to-Port Workspace](/images/synaptix_dtu_transfer.png)

**Data Transfer (Port-to-Port 1-1)** provides a dedicated, zero-FBD byte-stream router (`SYNX-DTU-485` and Transfer-capable gateways) that pairs serial ports and network channels directly:

- **Master Enable (`Enable DTU Transfer`):** Toggles the entire 1-1 transfer engine; when disabled, the workspace is safely dimmed without losing configured routes.
- **1-1 Routing Table (`Max 8 Routes`):** Click **+ Add Route** to pair `Port A ↔ Port B` across `RS-485 #1..#4`, `Client` (TCP/UDP), `Server` (TCP/UDP), or `MQTT`. Each port can participate in at most **one active route** to prevent bus contention. Configure `Direction` (`Bidirectional` or unidirectional), `PayloadMode` (`Raw`, `JSON`, `Modbus TCP↔RTU`), `FrameTimeoutMs` (default `20 ms`), and `MaxPacketSize` (default `512` bytes).
- **Endpoint Channel Cards:**
  - **Client Channel (TCP / UDP):** Protocol (`TCP` / `UDP`), `Remote Host`, `Port`, `Heartbeat Payload`, `Registration Payload`, plus `Hex Payload` and `Clear serial buffer on connect` options.
  - **Local Server Channel (TCP / UDP):** Protocol (`TCP` / `UDP`), `Listen Port`, `Max (1..4)` concurrent clients, and `Kick old client`.
  - **MQTT Transfer Channel:** `Data Encoding` (`Hex String`, etc.), `Publish Topic`, and `Subscribe Topic` (reusing the global MQTT Broker profile).
- **1-1 Transfer & Traffic Inspector (Right Column):** Displays live per-route `Status` (`Standby`, `Active`, `Disabled`) alongside real-time `TxPackets` and `RxPackets` counters with a manual **Refresh** button.

---

## 2. The 1-2-3 Quick Wizard for Rapid Field Commissioning

When commissioning standard Modbus sensors under tight plant-floor schedules, click **Quick 1-2-3 Wizard** in the top action bar to launch a streamlined 3-step guided flow:

1. **Step 1 — RS-485 Sensor Registers (`FastRegisters`):** Pick serial speed (`9600 8N1`), enter Slave ID, register address, data type, scale factor, and friendly tag name (e.g., `Temp_C`, `ActivePower_kW`). Step validation unlocks **Next** automatically once at least one valid channel is defined.
2. **Step 2 — Target Uplink Endpoint:** Select `MQTT`, `HTTP REST`, or `TCP Socket` and enter the target host/URL and topic/headers.
3. **Step 3 — Cadence, Live Preview & Finish:** Set `PublishIntervalSec` (default `10 s`), verify the rendered `LivePayloadPreview` JSON card, and click **Apply & Generate** to commit the entire pipeline in under 60 seconds.

---

## 3. Modbus RTU Wire Frame Inspector & Live Packet Sniffer

The collapsible right-hand **Device Sensor Diagnostics & Wire Frame Inspector** panel gives field engineers hardware-level visibility into every RS-485 transaction without external USB-to-RS485 dongles or third-party serial terminals:

<div class="synx-proto-card">
<div class="synx-proto-header">
<div class="synx-proto-title">MODBUS RTU WIRE FRAME INSPECTOR</div>
<span class="synx-proto-status">COM4 · 9600-8-N-1</span>
</div>
<div class="synx-proto-body">
<div class="synx-proto-grid">
<div class="synx-proto-item">
<span class="synx-proto-label">Target:</span>
<span class="synx-proto-val">Slave 1 (FC03 · 40001)</span>
</div>
<div class="synx-proto-item">
<span class="synx-proto-label">Latency:</span>
<span class="synx-proto-val">14 ms <span class="synx-proto-badge-ok">GOOD</span></span>
</div>
<div class="synx-proto-item">
<span class="synx-proto-label">Live Scaled Value:</span>
<span class="synx-proto-val font-mono">28.4 °C</span>
</div>
<div class="synx-proto-item">
<span class="synx-proto-label">Raw Register:</span>
<span class="synx-proto-val font-mono">284 (0x011C)</span>
</div>
</div>
<div class="synx-proto-divider"></div>
<div class="synx-proto-stream">
<div class="synx-stream-row">
<span class="synx-stream-tag">TX Request (8B):</span>
<div class="synx-byte-badges">
<div class="synx-byte-group"><span class="synx-byte">01</span><span class="synx-byte-sub">Addr</span></div>
<div class="synx-byte-group"><span class="synx-byte">03</span><span class="synx-byte-sub">FC03</span></div>
<div class="synx-byte-group"><span class="synx-byte">00 00</span><span class="synx-byte-sub">Start</span></div>
<div class="synx-byte-group"><span class="synx-byte">00 01</span><span class="synx-byte-sub">Count</span></div>
<div class="synx-byte-group"><span class="synx-byte">84 0A</span><span class="synx-byte-sub">CRC-16</span></div>
<span class="synx-proto-badge-ok">CRC-16 Valid</span>
</div>
</div>
<div class="synx-stream-row">
<span class="synx-stream-tag">RX Response (7B):</span>
<div class="synx-byte-badges">
<div class="synx-byte-group"><span class="synx-byte">01</span><span class="synx-byte-sub">Addr</span></div>
<div class="synx-byte-group"><span class="synx-byte">03</span><span class="synx-byte-sub">FC03</span></div>
<div class="synx-byte-group"><span class="synx-byte">02</span><span class="synx-byte-sub">Bytes</span></div>
<div class="synx-byte-group"><span class="synx-byte">01 1C</span><span class="synx-byte-sub">Data</span></div>
<div class="synx-byte-group"><span class="synx-byte">B8 49</span><span class="synx-byte-sub">CRC-16</span></div>
<span class="synx-proto-badge-ok">CRC-16 Valid</span>
</div>
</div>
</div>
</div>
</div>

### 3.1 Modbus RTU Wire Frame Inspector
- **On-Demand Frame Breakdown (`ToggleWireFrame`):** Dissects every channel's exact `TX` query and `RX` response into bracketed protocol fields: `[ Slave ID ]`, `[ Function Code ]`, `[ 0-Based Wire Offset ]`, `[ Register/Byte Count ]`, `[ Data Payload ]`, and `[ Little-Endian CRC-16 ]`.
- **Single Probe & Continuous Live Polling:** Click Read Once to execute an immediate diagnostic transaction through the connected SynaptiX unit, or toggle **Continuous Polling** to watch **Live Scaled Value**, **Live Raw Value**, and **Round-Trip Latency (`ms`)** update in real time.
- **Automated Fault Hints:** Color-coded ANSI/ISA-101 status banners (`Good`, `Warning`, `Fault`) translate timeouts, CRC mismatches, and Modbus exception responses (`0x01..0x0B`) into actionable wiring and addressing remedies.

### 3.2 Live Packet Sniffer & Diagnostic Terminal
Switch to the **Live Diagnostic Monitor** tab to test end-to-end serial-to-cloud forwarding interactively:
- **ASCII or Raw HEX Injection (`TerminalSendFormat`):** Inject UTF-8 strings (e.g., `TEMP:28.4,HUM:62.1`) or raw hexadecimal frames (e.g., `01 03 00 00 00 02 C4 0B`) into the pipeline.
- **Full-Duplex Sniffer Log:** Inspect timestamped `[TX RS-485]`, `[RX RS-485]` hex dumps, CRC-16 verification results, JSON template expansion, and `[UPLINK MQTT/HTTP/TCP]` broker acknowledgments (`PUBACK` / `HTTP 200 OK`).

---

## 4. Automatic Logic Graph Synchronization & Hardware Upload

DTU Gateway Studio is **bidirectionally integrated** with the core SynaptiX visual engineering model—never an isolated "black box":

### 4.1 Automatic Function Block Generation (`AutoGenerateFbd`)
When **Auto-Generate FBD Blocks on Logic Graph** is enabled (default `true`), applying your DTU configuration automatically synthesizes and wires the corresponding visual nodes onto the [Logic Graph Canvas (`Ctrl+2`)](/workspaces/logic-graph-tab):
- Allocates typed `VREG` tags in the [Tag Catalog (`Ctrl+3`)](/workspaces/tag-catalog-tab) with your exact aliases and engineering units.
- Drops and configures [`MB_READ`](/blocks/mb-read) poller blocks grouped cleanly by Slave ID and contiguous register spans.
- Wires those tag outputs directly into an [`MQTT_PUB`](/blocks/mqtt-pub), [`HTTP_CLIENT`](/blocks/http-client), or [`TCP_CLIENT`](/blocks/tcp-client) uplink block—allowing you to add local [`COMPARATOR`](/blocks/comparator) alarms, [`SCALE`](/blocks/scale) calibrators, or [`TON`](/blocks/ton) debounce timers on top of your gateway pipeline!

### 4.2 Full Hardware Upload (`F6` / `UploadFromDevice`)
Connecting to an already-deployed `SYNX-DTU-485` unit in the field and pressing `F6` (or clicking **Upload from Device** in the DTU Studio header) reads the complete active configuration image from non-volatile memory, switches automatically to **DTU Gateway Studio**, and reconstructs all RS-485 parameters, Wi-Fi settings, MQTT/HTTP/TCP endpoints, LWT topics, and FBD blocks with 100% fidelity.

---

## Related Documentation

- [RS-485 Config & SCADA Slave Map (`Ctrl+Shift+B`)](/tools/rs485-and-scada-slave)
- [MQTT TLS & Wi-Fi Provisioning (`Ctrl+Shift+M` / `W`)](/tools/mqtt-and-wifi-config)
- [Integration Application Notes (AN-001 & AN-002)](/tools/application-notes)