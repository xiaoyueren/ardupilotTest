# Lectron Pi5 Autopilot

![Lectron Pi5 Autopilot](lectron_pi5_autopilot.png)

The Lectron Pi5 Autopilot is an integrated flight control and companion computing platform that combines a Pixhawk FMUv6X compatible flight controller with a Raspberry Pi Compute Module 5 on a single unified board. Designed by [Lectron](https://lectrontech.com/), it maintains a clear separation between safety-critical real-time control and high-level computing workloads.

The FMU follows the Pixhawk FMUv6X open standard with triple-redundant IMUs and dual barometers on separate buses, enabling seamless sensor failover. An independent STM32F103 IO processor handles R/C and PWM outputs in isolation from the main FMU core.

## Features

- STM32H753 FMU processor (Arm Cortex-M7, 480 MHz, 2 MB flash, 1 MB RAM)
- STM32F103 IO processor for R/C and PWM output handling
- Triple redundancy: 3x IMU sensors and 2x barometers on separate buses
- Isolated sensor domains with independent power control per sensor set
- Integrated Raspberry Pi Compute Module 5 (CM5)
- Dedicated 100-Mbps FMU Ethernet (LAN8742AI PHY) and 1-Gbps CM5 Ethernet
- M.2 Key-M (2230/2242) slot for NVMe SSD or AI accelerator
- 8-position DIP switch for boot mode and peripheral configuration
- Reverse polarity protection and shared power regulation bus
- INA238 onboard voltage monitoring

## Processors and Sensors

- **FMU Processor:** STM32H753IIK6TR (32-bit Arm Cortex-M7, 480 MHz, 2 MB flash, 1 MB RAM)
- **IO Processor:** STM32F103 (32-bit Arm Cortex-M3, 72 MHz, 64 KB SRAM)
- **Onboard sensors:**
  - Accel/Gyro: ICM-42670-P (SPI)
  - Barometer: BMP390 (I2C)
  - FRAM (SPI)
  - EEPROM (I2C)
- **Sensor board (IMU-01, included with Lectron Pi5 Autopilot bundle):**
  - Accel/Gyro: ICM-42670-P (SPI)
  - Accel/Gyro: BMI270 (SPI)
  - Barometer: BMP390 (I2C)
  - Magnetometer: BMM350 (I2C)
  - EEPROM (I2C)

### Companion Computer

- **Supported module:** Raspberry Pi Compute Module 5 (CM5 / CM5 Lite)
- **Connection:** CM5 board-to-board connector

## Electrical Specifications

- **Power input:** 12-26 VDC (3S-6S LiPo), XT30 connector
- **Overcurrent protection:** 5 A maximum
- **FMU and CM5 shared rail:** 5 V regulated bus
- **Per-port output limit:** 1.5 A total across FMU and CM5 peripheral 5 V rails
- **Protection:** reverse polarity, overcurrent
- **Voltage monitoring:** INA238 (I2C)
- **Servo rail sensing limit:** 16 VDC

## Pinout

Unless noted otherwise, FMU-side and CM5-side connectors are JST-GH 1.25 mm pitch.Full connector diagrams are available in the [Lectron Pi5 Autopilot Pinout Reference](https://lectronuser.github.io/Lectron-Doc-Center/md/raspberry/pinout/).

### FMU Connectors

![pinout](jst_gh_connector.png)

#### GPS1 (full, 10-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | PERIPHERAL 5V | +5V |
| 2 | USART1 TX | +3.3V |
| 3 | USART1 RX | +3.3V |
| 4 | I2C1 SCL | +3.3V |
| 5 | I2C1 SDA | +3.3V |
| 6 | SAFETY SWITCH IN | +3.3V |
| 7 | SAFETY LED OUT | +3.3V |
| 8 | FMU 3.3V | +3.3V |
| 9 | BUZZER- | +3.3V |
| 10 | GROUND | GND |

#### GPS2 (basic, 6-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | PERIPHERAL 5V | +5V |
| 2 | UART8 TX | +3.3V |
| 3 | UART8 RX | +3.3V |
| 4 | I2C2 SCL | +3.3V |
| 5 | I2C2 SDA | +3.3V |
| 6 | GROUND | GND |

#### TELEM1 (6-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | PERIPHERAL 5V | +5V |
| 2 | UART7 TX | +3.3V |
| 3 | UART7 RX | +3.3V |
| 4 | UART7 CTS | +3.3V |
| 5 | UART7 RTS | +3.3V |
| 6 | GROUND | GND |

#### TELEM2 (6-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | PERIPHERAL 5V | +5V |
| 2 | UART5 TX | +3.3V |
| 3 | UART5 RX | +3.3V |
| 4 | UART5 CTS | +3.3V |
| 5 | UART5 RTS | +3.3V |
| 6 | GROUND | GND |

TELEM3 (USART2) is not brought out to an external connector; it is bridged internally to CM5 UART3 by default (see [UART Mapping](#uart-mapping)).

#### UART4 / I2C3 (combined, 6-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | PERIPHERAL 5V | +5V |
| 2 | UART4 TX | +3.3V |
| 3 | UART4 RX | +3.3V |
| 4 | I2C3 SCL | +3.3V |
| 5 | I2C3 SDA | +3.3V |
| 6 | GROUND | GND |

#### I2C2 external (4-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | PERIPHERAL 5V | +5V |
| 2 | I2C2 SCL | +3.3V |
| 3 | I2C2 SDA | +3.3V |
| 4 | GROUND | GND |

#### SPI6 (11-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | PERIPHERAL 5V | +5V |
| 2 | SPI6 SCK | +3.3V |
| 3 | SPI6 MISO (RX) | +3.3V |
| 4 | SPI6 MOSI (TX) | +3.3V |
| 5 | SPI6 NCS-1 | +3.3V |
| 6 | SPI6 NCS-2 | +3.3V |
| 7 | SPIX SYNC | +3.3V |
| 8 | SPI6 DRDY-1 | +3.3V |
| 9 | SPI6 DRDY-2 | +3.3V |
| 10 | SPI6 NRST | +3.3V |
| 11 | GROUND | GND |

#### CAN (4-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | PERIPHERAL 5V | +5V |
| 2 | CAN HIGH | +3.3V |
| 3 | CAN LOW | +3.3V |
| 4 | GROUND | GND |

#### SBUS / RC input (5-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | PERIPHERAL 5V | +5V |
| 2 | PPM / SBUS INPUT | +3.3V |
| 3 | NC | --- |
| 4 | RSSI IN / SBUS OUT | +3.3V |
| 5 | GROUND | GND |

#### IO PWM / MAIN outputs (10-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | VDD SERVO SENS | 0-16V |
| 2 | IO PWM CH1 | +3.3V |
| 3 | IO PWM CH2 | +3.3V |
| 4 | IO PWM CH3 | +3.3V |
| 5 | IO PWM CH4 | +3.3V |
| 6 | IO PWM CH5 | +3.3V |
| 7 | IO PWM CH6 | +3.3V |
| 8 | IO PWM CH7 | +3.3V |
| 9 | IO PWM CH8 | +3.3V |
| 10 | GROUND | GND |

#### FMU PWM / AUX outputs (10-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | VDD SERVO SENS | 0-16V |
| 2 | FMU PWM CH1 | +3.3V |
| 3 | FMU PWM CH2 | +3.3V |
| 4 | FMU PWM CH3 | +3.3V |
| 5 | FMU PWM CH4 | +3.3V |
| 6 | FMU PWM CH5 | +3.3V |
| 7 | FMU PWM CH6 | +3.3V |
| 8 | FMU PWM CH7 | +3.3V |
| 9 | FMU PWM CH8 | +3.3V |
| 10 | GROUND | GND |

#### FMU Debug (JST-SM SM10B-SRSS, 10-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | FMU VDD 3.3V | +3.3V |
| 2 | USART3 TX (DEBUG) | +3.3V |
| 3 | USART3 RX (DEBUG) | +3.3V |
| 4 | FMU SWDIO | +3.3V |
| 5 | FMU SWCLK | +3.3V |
| 6 | SPI6 SCK EXTERNAL1 | +3.3V |
| 7 | NFC GPIO | +3.3V |
| 8 | PH11 | +3.3V |
| 9 | FMU NRST | +3.3V |
| 10 | GROUND | GND |

USART3 (the FMU debug console) is exposed on `/dev/ttyS2`.

#### IO Debug (JST-SM SM10B-SRSS, 10-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | IO VDD 3.3V | +3.3V |
| 2 | IO USART1 TX (DEBUG) | +3.3V |
| 3 | NC | --- |
| 4 | IO SWDIO | +3.3V |
| 5 | IO SWCLK | +3.3V |
| 6 | IO SWO | +3.3V |
| 7 | IO SPARE GPIO1 | +3.3V |
| 8 | IO SPARE GPIO2 | +3.3V |
| 9 | IO NRST | +3.3V |
| 10 | GROUND | GND |

#### External Power Monitoring (4-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | SYSTEM 5V | +5V |
| 2 | I2C1 SCL | +3.3V |
| 3 | I2C1 SDA | +3.3V |
| 4 | GROUND | GND |

#### Ethernet (4-pin)

| Pin | Signal |
| --- | --- |
| 1 | ETH TX-N |
| 2 | ETH TX-P |
| 3 | ETH RX-N |
| 4 | ETH RX-P |

USB (Type-C) and the microSD card slot use standard pinouts and are not detailed here.

### CM5 Connectors

#### GPIO - SPI / PWM (JST-SM SM10B-GHS, 10-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | SYSTEM 5V | +5V |
| 2 | CM5 SPI1 SCLK | +3.3V |
| 3 | CM5 SPI1 SIO1 (MISO) | +3.3V |
| 4 | CM5 SPI1 SIO0 (MOSI) | +3.3V |
| 5 | CM5 SPI1 CS1 | +3.3V |
| 6 | CM5 PWM CH1 | +3.3V |
| 7 | CM5 PWM CH2 | +3.3V |
| 8 | CM5 PWM CH3 | +3.3V |
| 9 | CM5 PWM CH4 | +3.3V |
| 10 | GROUND | GND |

#### GPIO / UART (JST-SM SM10B-GHS, 10-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | SYSTEM 5V | +5V |
| 2 | CM5 GPIO22 | +3.3V |
| 3 | CM5 GPIO23 | +3.3V |
| 4 | CM5 GPIO24 | +3.3V |
| 5 | CM5 GPIO25 | +3.3V |
| 6 | CM5 GPIO26 | +3.3V |
| 7 | CM5 GPIO27 | +3.3V |
| 8 | CM5 UART2 TX | +3.3V |
| 9 | CM5 UART2 RX | +3.3V |
| 10 | GROUND | GND |

#### I2C1 / I2C3 (JST-SM SM06B-GHS, 6-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | SYSTEM 5V | +5V |
| 2 | CM5 I2C1 SCL | +3.3V |
| 3 | CM5 I2C1 SDA | +3.3V |
| 4 | CM5 I2C3 SCL | +3.3V |
| 5 | CM5 I2C3 SDA | +3.3V |
| 6 | GROUND | GND |

#### CAN, SPI interfaced (JST-SM SM04B-GHS, 4-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | SYSTEM 5V | +5V |
| 2 | CAN HIGH | +3.3V |
| 3 | CAN LOW | +3.3V |
| 4 | GROUND | GND |

CM5 CAN is provided by an MCP2515 controller on SPI1-CS0, independent of the FMU CAN bus.

#### Fan (JST-SM SM04B-SRSS, 4-pin)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | SYSTEM 5V | +5V |
| 2 | FAN PWM | +3.3V |
| 3 | GND | GND |
| 4 | FAN TACHO | +3.3V |

CSI-1/CSI-2 camera connectors (22-pin FFC, 0.5 mm pitch, 4-lane MIPI), the M.2 Key-M slot, micro HDMI, USB 3.0/2.0 ports, and the CM5 microSD slot use standard pinouts and are not detailed here; see the [pinout reference](https://lectronuser.github.io/Lectron-Doc-Center/md/raspberry/pinout/) for full FFC pin assignments.

### Power Input (XT30)

| Pin | Signal | Volt |
| --- | --- | --- |
| 1 | VIN | 12-26V |
| 2 | GROUND | GND |

### DIP Switch (8-position)

| # | Function |
| --- | --- |
| 1 | WiFi disable (active low) |
| 2 | Bluetooth disable (active low) |
| 3 | RPi boot (eMMC boot disable) |
| 4 | EEPROM write protect (active low) |
| 5 | Ethernet sync out |
| 6 | USB OTG ID |
| 7 | PMIC enable |
| 8 | Power button |

## Flight Controller UART Mapping

| UART   | Port                                        |
| ------ | ------------------------------------------- |
| USART1 | GPS1 - GPS, Mag, Buzzer, Safety Switch, LED |
| USART2 | TELEM3 - bridged to CM5 UART3 by default    |
| UART3  | FMU Debug Console                           |
| UART4  | UART4 / I2C3 (external)                     |
| UART5  | TELEM2 - hardware flow control              |
| USART6 | IO Chip (STM32F103 communication)           |
| UART7  | TELEM1 - hardware flow control              |
| UART8  | GPS2 - GPS, Mag                             |

## RC Input

RC input is accepted on the SBUS connector, which auto-detects PPM or S.BUS. DSM/Spektrum satellite receivers are not supported. The same connector carries an RSSI analog input, shared with the SBUS servo output.

## PWM Output

The board has 16 PWM outputs: 8 IO (MAIN) outputs driven by the STM32F103C8T6 IO co-processor and 8 FMU (AUX) outputs driven by the STM32H753IIK6 FMU.

### MAIN - STM32F103C8T6

IO outputs support PWM only. DShot is not supported on any IO output. All outputs within the same timer group must use the same protocol and update rate.

| IO Channel | MCU Pin | Timer / Channel | DShot |
| ---------- | ------- | --------------- | ----- |
| IO_CH 1    | PA0     | TIM2_CH1        | No    |
| IO_CH 2    | PA1     | TIM2_CH2        | No    |
| IO_CH 3    | PB8     | TIM4_CH3        | No    |
| IO_CH 4    | PB9     | TIM4_CH4        | No    |
| IO_CH 5    | PA6     | TIM3_CH1        | No    |
| IO_CH 6    | PA7     | TIM3_CH2        | No    |
| IO_CH 7    | PB0     | TIM3_CH3        | No    |
| IO_CH 8    | PB1     | TIM3_CH4        | No    |

### AUX - STM32H753IIK6

FMU_CH 1-6 support DShot. FMU_CH 7-8 do not support DShot (TIM12 has no DMA). All outputs within the same timer group must use the same protocol and update rate.

| FMU Channel | MCU Pin | Timer / Channel | DShot |
| ----------- | ------- | --------------- | ----- |
| FMU_CH 1    | PI0     | TIM5_CH4        | Yes   |
| FMU_CH 2    | PH12    | TIM5_CH3        | Yes   |
| FMU_CH 3    | PH11    | TIM5_CH2        | Yes   |
| FMU_CH 4    | PH10    | TIM5_CH1        | Yes   |
| FMU_CH 5    | PD13    | TIM4_CH2        | Yes   |
| FMU_CH 6    | PD14    | TIM4_CH3        | Yes   |
| FMU_CH 7    | PH6     | TIM12_CH1       | No    |
| FMU_CH 8    | PH9     | TIM12_CH2       | No    |

## Battery Monitoring

The board defaults to an INA238 I2C battery monitor on I2C1, matching the onboard voltage/current sensor. An analog battery voltage input is also available. The correct battery monitor parameters depend on the power module connected; see `BATT_MONITOR` and related `BATT_*` parameters.

## Compass

There is no compass on the Flight controller board. A BMM350 I2C magnetometer is provided on the Lectron IMU-01 sensor board bundled with the Lectron Pi5 Autopilot.

## IMU Heater

The IMU heater can be controlled with the `BRD_HEAT_TARG` parameter, in degrees C.

## Where to Buy

Shop [here](https://www.ozdisan.com/p/otopilot-sistemleri-1005816/lectron-pi5-autopilot-1595027)

## Assembly

The Lectron Pi5 Autopilot ships as a kit. Assembly requires the following components:

- CM5-FMU baseboard
- Raspberry Pi Compute Module 5 (CM5 or CM5 Lite)
- MicroSD card(s)
- M.2 Key-M module (2230/2242, optional: Hailo or SSD)
- Bottom case
- Top case (heatsink + fan)
- IMU sensor board (IMU-01)
- Fasteners: 4x M2x4 mm (IMU board), 5x M2x10 mm (case)

For full photo-illustrated steps, see the [Lectron Pi5 Assembly Guide](https://lectronuser.github.io/Lectron-Doc-Center/md/raspberry/assembly/).

## Further Information

- [Lectron-Doc-Center](https://lectronuser.github.io/Lectron-Doc-Center/md/raspberry/)
