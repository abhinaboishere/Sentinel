# 🛡️ SENTINEL
### Wireless LoRa Communication System Using ESP32 & RYLR998

**Sentinel** is a wireless communication system built using two independent ESP32 microcontrollers and RYLR998 LoRa transceiver modules. It enables reliable, bidirectional communication between two devices over a LoRa wireless connection.

Each ESP32 operates as an independent node, transmitting and receiving messages through its connected LoRa module. The system also supports local button controls, LED indicators, serial communication, and message acknowledgements.

---

## 📡 System Architecture

Sentinel consists of two physically separate ESP32 devices. Each device communicates with its own RYLR998 module through UART, while the two LoRa modules exchange data wirelessly.

```text
       SENTINEL NODE A                         SENTINEL NODE B

    ┌──────────────────┐                   ┌──────────────────┐
    │      ESP32       │                   │      ESP32       │
    │                  │                   │                  │
    │   UART2 (TX/RX)  │                   │   UART2 (TX/RX)  │
    └────────┬─────────┘                   └────────┬─────────┘
             │                                      │
    ┌────────▼─────────┐       LoRa        ┌────────▼─────────┐
    │     RYLR998      │  ◄────────────►   │     RYLR998      │
    │   Address: 1     │    Wireless      │   Address: 2     │
    └──────────────────┘                  └──────────────────┘

             ◄──── Bidirectional Communication ────►
```

**Important:** The two RYLR998 modules communicate wirelessly. They must NOT be connected to each other using UART wires.

## 1. ⚙️ Device Configuration

The firmware supports two PlatformIO environments, each configured for a different device role.

| Configuration | Node A | Node B |
|---|---|---|
| Device | ESP32 A | ESP32 B |
| PlatformIO Environment | `esp32_node_a` | `esp32_node_b` |
| RYLR998 Address | `1` | `2` |
| Destination Address | `2` | `1` |
| Network ID | `10` | `10` |
| UART Interface | UART2 | UART2 |
| Baud Rate | 115200 | 115200 |

The device addresses are configured through `build_flags` in `platformio.ini`.

- Flash `esp32_node_a` onto the ESP32 connected to LoRa Module A.
- Flash `esp32_node_b` onto the ESP32 connected to LoRa Module B.

Both devices use the same firmware codebase, with different configurations for their respective roles.

## 2. 🔌 Hardware Connections

Each ESP32 must be connected to its own RYLR998 module.

### LoRa Module Wiring

Use the following wiring configuration on both devices:

| ESP32 Pin | RYLR998 Pin | Function |
|---|---|---|
| GPIO 17 | RXD | UART Transmission |
| GPIO 16 | TXD | UART Reception |
| GND | GND | Common Ground |
| Compatible Power Supply | VDD | Module Power |

**UART Connection:**
- ESP32 TX (GPIO 17) → RYLR998 RXD
- ESP32 RX (GPIO 16) → RYLR998 TXD

The firmware communicates with the LoRa module using UART2 at **115200 baud**.

### Optional Local Controls

The following components can be connected to each ESP32 to provide local interaction and status indication.

| ESP32 GPIO | Component | Function |
|---|---|---|
| GPIO 32 | Red LED | Status Indicator |
| GPIO 33 | Green LED | Status Indicator |
| GPIO 25 | Yellow LED | Status Indicator |
| GPIO 18 | Button 1 | User Input |
| GPIO 19 | Button 2 | User Input |
| GPIO 21 | Button 3 | User Input |
| GPIO 22 | Button 4 | User Input |

**Button Configuration:**

All four buttons use the `INPUT_PULLUP` configuration.

Connect each button between its assigned GPIO pin and GND.

Use suitable current-limiting resistors with the LEDs.

### ⚠️ Hardware Safety Guidelines

- Ensure that the ESP32 and RY
