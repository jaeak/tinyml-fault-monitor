# Pinout

Pin plan for the STM32 Nucleo-F446RE. Peripherals are set up one phase at a time in CubeMX, so some pins are planned but not configured yet.

| Item | STM32 pin | Nucleo header pin | Status |
|---|---|---|---|
| MPU6050 SCL (I2C1) | PB8 | CN5 D15 | Done (Phase 2) |
| MPU6050 SDA (I2C1) | PB9 | CN5 D14 | Done (Phase 2) |
| MPU6050 VCC | - | CN6 pin 4 (3V3) | Done (Phase 2) |
| MPU6050 GND | - | CN6 pin 6 (GND) | Done (Phase 2) |
| UART to laptop (USART2) | PA2 (TX) / PA3 (RX) | USB (ST-LINK virtual COM port) | Done (Phase 1) |
| Status LED | PA5 | On board (LD2) | Done (Phase 1) |
| Buzzer | PA10 | CN9 D2 | Planned (Phase 6) |
| CAN RX (CAN1) | PA11 | CN10 pin 14 | Planned (Phase 7) |
| CAN TX (CAN1) | PA12 | CN10 pin 12 | Planned (Phase 7) |

**Reserved, do not use:** PA13 / PA14 (SWD debug pins used by the ST-LINK for flashing).

## References

- [Nucleo-64 user manual (UM1724)](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf): header pinouts (Arduino and ST morpho tables)
- [STM32F446RE datasheet](https://www.st.com/resource/en/datasheet/stm32f446re.pdf): pin alternate functions
- [MPU-6000/MPU-6050 register map](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Register-Map1.pdf): register addresses (WHO_AM_I, PWR_MGMT_1, ACCEL_XOUT_H)
