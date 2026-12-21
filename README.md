# Arduino CAN Bus – Two-Way Button Communication (`Button_Rx_Tx`)

![Platform](https://img.shields.io/badge/Platform-Arduino%20Mega%202560-00979D?logo=arduino) ![Protocol](https://img.shields.io/badge/Protocol-CAN%20Bus%20\(500%20kbps\)-007EC6) ![Controller](https://img.shields.io/badge/Controller-MCP2515%20\(8%20MHz\)-E05D44) ![Serial](https://img.shields.io/badge/Serial-9600%20Baud-4C1)

---

## 📌 Project Overview

**`Button_Rx_Tx`** is a **bidirectional (two-way) CAN Bus communication system** built with **Arduino Mega 2560** boards and **MCP2515 CAN Bus Modules**. Each node uses a debounced push button to trigger CAN message transmission to the peer node while simultaneously listening for incoming messages and displaying both sent and received logs on the **Arduino Serial Monitor**.

Messages use a lightweight **1-byte target node prefix** (`data[0]`) followed by up to **7 bytes of payload**, allowing automatic multi-frame chunking for messages longer than 7 characters.

---

## ✨ Features

* **Two-Way (Bidirectional) Communication:** Both Node 1 (`0x101`) and Node 2 (`0x102`) can transmit and receive messages.
* **Debounced Push-Button Trigger:** Uses `INPUT_PULLUP` on Pin `2` with a `30 ms` software debounce to prevent false or duplicate triggers.
* **Target-Addressed Frame Format:** Embeds the lower byte of `TARGET_ID` in `data[0]` so each node filters messages explicitly addressed to it.
* **Multi-Chunk Payload Support:** Automatically splits messages longer than 7 bytes across consecutive 8-byte CAN frames.
* **Serial Monitor Logging:** Displays sender ID, receiver ID, and decoded message text in real time at `9600` baud.

---

## 🛠️ Hardware Requirements

| Sr. No. | Component | Quantity | Function |
| :---: | :--- | :---: | :--- |
| 1 | Arduino Mega 2560 (or compatible) | 2 | Main microcontroller for Node 1 and Node 2 |
| 2 | MCP2515 CAN Bus Module | 2 | SPI-to-CAN controller and transceiver |
| 3 | Push Button | 2 | Triggers outgoing CAN message on press |
| 4 | 120Ω Termination Resistor | 2 | Bus impedance matching at both ends of the CAN bus |
| 5 | USB Cables | 2 | Power and Serial Monitor interface |
| 6 | Jumper & Connecting Wires | As required | SPI, button, and CANH/CANL interconnections |

---

## ⚙️ Communication Parameters

| Parameter | Node 1 Configuration | Node 2 Configuration |
| :--- | :--- | :--- |
| **CAN Controller** | MCP2515 | MCP2515 |
| **CAN Speed** | `500 kbps` | `500 kbps` |
| **Crystal Frequency** | `8 MHz` | `8 MHz` |
| **Serial Baud Rate** | `9600` | `9600` |
| **My Node ID (`MY_NODE_ID`)** | `0x101` | `0x102` |
| **Target ID (`TARGET_ID`)** | `0x102` | `0x101` |
| **Button Pin (`BUTTON_PIN`)** | `Pin 2` (`INPUT_PULLUP`) | `Pin 2` (`INPUT_PULLUP`) |
| **Debounce Delay** | `30 ms` | `30 ms` |
| **Max Chunk Payload** | `7 Bytes` (+ 1-byte target byte) | `7 Bytes` (+ 1-byte target byte) |

---

## 🔌 Circuit Connections

### Arduino Mega 2560 ↔ MCP2515 & Push Button (Both Nodes)

| Component Pin | Arduino Mega 2560 Pin | Description |
| :--- | :--- | :--- |
| **MCP2515** `VCC` | `5V` | Power supply |
| **MCP2515** `GND` | `GND` | Common ground |
| **MCP2515** `CS` | `Pin 53` | SPI Chip Select (`CAN_CS`) |
| **MCP2515** `SCK` | `Pin 52` | SPI Serial Clock |
| **MCP2515** `SI` (MOSI) | `Pin 51` | SPI Master Out Slave In |
| **MCP2515** `SO` (MISO) | `Pin 50` | SPI Master In Slave Out |
| **Push Button** (Terminal 1) | `Pin 2` | Configured as `INPUT_PULLUP` (active `LOW`) |
| **Push Button** (Terminal 2) | `GND` | Connects pin to `LOW` when pressed |

### CAN Bus Interconnection

| Node 1 (MCP2515) | Node 2 (MCP2515) | Note |
| :--- | :--- | :--- |
| `CANH` | `CANH` | High-level differential bus line |
| `CANL` | `CANL` | Low-level differential bus line |
| `GND` | `GND` | Shared ground reference |

> **Important Notes:**
>
> * Both MCP2515 modules must use matching **500 kbps** and **8 MHz** settings.
> * Enable or connect **120Ω termination resistors** across `CANH` and `CANL` at both ends of the bus.
> * Ensure both Arduino Mega boards share a **common ground (`GND`)**.

---

## 🔄 Frame Format & Working Principle

Each 8-byte CAN frame uses the following layout:

| Byte Index | `data[0]` | `data[1] .. data[7]` |
| :--- | :--- | :--- |
| **Contents** | Target Node ID LSB (`TARGET_ID & 0xFF`) | Up to 7 ASCII message characters |

1. **Initialization:** Both nodes configure `CAN_CS` (Pin `53`), enable `INPUT_PULLUP` on `BUTTON_PIN` (Pin `2`), initialize SPI, and start the MCP2515 in `MCP_NORMAL` mode at `500 kbps` (`MCP_8MHZ`).
2. **Button Press (Transmit):** `checkButton()` polls Pin `2` with a `30 ms` debounce timer. When pressed (`LOW`), `sendMessage()` splits the message into 7-byte chunks, sets `data[0] = TARGET_ID & 0xFF`, transmits each frame using `MY_NODE_ID`, and logs the transmission to the Serial Monitor.
3. **Message Reception:** `receiveMessage()` checks `CAN.checkReceive() == CAN_MSGAVAIL`, validates that `receivedID == TARGET_ID` and `data[0] == (MY_NODE_ID & 0xFF)`, and prints the payload characters (`data[1..len-1]`) to the Serial Monitor.

---

## 💻 Serial Monitor Output

* **Baud Rate:** `9600`

### Startup Output (Node 1)

```text
NODE 1 READY
NODE ID: 0x101
```

### Transmit Output (Node 1 Button Pressed)

```text
SENDER ID: 0x101
RECEIVER ID: 0x102
Hey N1
```

### Receive Output (Node 2)

```text
--------------------
MESSAGE RECEIVED
RECEIVER ID: 0x102
SENDER ID: 0x101
MESSAGE: Hey N1
```

---

## 📂 Suggested Repository Structure

```text
Button_Rx_Tx/
├── node1/
│   └── node1.ino       # Node 1 firmware (MY_NODE_ID: 0x101, TARGET_ID: 0x102)
├── node2/
│   └── node2.ino       # Node 2 firmware (MY_NODE_ID: 0x102, TARGET_ID: 0x101)
├── docs/
│   └── wiring.png      # Wiring & termination diagram
└── README.md
```

---

## 🚀 How to Run

1. Open the **Arduino IDE** and install the **`mcp_can`** library (`coryjfowler/MCP_CAN_lib`).
2. Wire both **Arduino Mega 2560** boards to their **MCP2515** modules and push buttons as shown above.
3. Upload the **Node 1** sketch (`MY_NODE_ID 0x101`, `TARGET_ID 0x102`) to the first Arduino Mega.
4. For **Node 2**, swap the IDs (`MY_NODE_ID 0x102`, `TARGET_ID 0x101`) and update the message string (e.g., `"Hey N2"`), then upload to the second Arduino Mega.
5. Open a Serial Monitor window for each board at **9600 baud**.
6. Press the push button on either node to send a message and confirm it appears on the other node's Serial Monitor.

---

## 🔮 Future Improvements

* Add hardware/LCD display support for standalone status viewing without a PC.
* Implement automatic acknowledgment (ACK) frames and retry handling on `TRANSMISSION FAILED`.
* Add frame sequence numbering for guaranteed reassembly of very long multi-frame messages.
* Expand to a multi-node CAN network with dynamic ID filtering and fault diagnostics.

---

## 📄 License

This project is open-source and intended for educational and academic use.