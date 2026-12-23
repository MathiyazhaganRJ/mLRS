# mLRS Airborne Cross-Band Relay Firmware Set (`relay`)

Verified 2-hop airborne relay firmware binaries for:
- **Hop 1 (Ground <-> Relay):** Seeed Studio Wio-E5 Mini (`STM32WLE5JC`, Sub-GHz, `v1.4.04`)
- **Hop 2 (Relay <-> Far Aircraft):** In-house E28-F103 (`STM32F103CB` + `SX1280`, 2.4 GHz, `Karshak-e28-f103`, `v1.4.01`)

## Included Binaries

| File | Role | Notes |
| :--- | :--- | :--- |
| `tx-Wio-E5-Mini-wle5jc-v1.4.04-usb-mavlink-cli.hex` | Hop 1 Ground TX | Custom `DEVICE_HAS_COM_ON_SERIAL`: shares onboard USB-C (`PB6/PB7`) for MAVLink (`115200`) and CLI (`###` or hold `BOOT PB13` at power-on). |
| `tx-diy-e28-board01-rj-f103cb-v1.4.01-Karshak-e28-f103-@98a269f9.hex` | Hop 2 Relay TX | `UART2` (`PA2/PA3`) at `115200` baud; hold `PC13` at boot for CLI. |
| `rx-diy-e28-board01-rj-f103cb-v1.4.01-Karshak-e28-f103-@98a269f9.hex` | Hop 2 Far RX | `UART2` (`PA2/PA3`) at `57600` baud; `PB6` (`OUT`). |

## Quick Notes
- Set Wio-E5 `BIND_PHRASE = mlrs.1` and `p RX_MAV_SYSTEM_ID = 1` (`52`) via CLI (`pstore`), keeping E28-F103 on `mlrs.0` / `51`.
- Separate Wio-E5 HAL: `mLRS/Common/hal/stm32/tx-hal-WioE5-Mini-usb-mavlink-wle5jc.h` (`TX_WIO_E5_MINI_USB_MAVLINK_WLE5JC`).
- Full architecture, SITL, TCP/UDP, and hardware guide: `docs/mLRS_Airborne_Relay_SITL_Reference.pdf`.
