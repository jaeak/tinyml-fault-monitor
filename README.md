# TinyML Fault Monitor [WIP]

An on-device vibration anomaly detection system on an STM32, tested on a small desk fan, with CAN alerts to a Raspberry Pi dashboard.

### Why I Created This
I created this project because fans, pumps, and motors usually fail without any warning, and these unplanned breakdowns are often costly. Most faults, such as unbalanced blades, loose mounts, and worn bearings usually change how a machine vibrates long before it actually breaks. This device listens for those changes and runs the neural network on the microcontroller itself, with no PC, no internet, and almost no power.

### The Challenge
The STM32F446RE has 512 KB of flash and 128 KB of RAM. The FFT, the autoencoder, the alert logic and CAN all have to fit and run in real time, so the model is quantized to 8-bit and kept small by design. The autoencoder is also compared against a simple threshold baseline, to show what the neural network actually adds.

## How It All Works

<table>
  <tr>
    <td align="center"><b>Hardware Flow</b></td>
    <td align="center"><b>Data Flow</b></td>
  </tr>
  <tr>
    <td><img src="docs/diagrams/hardwareflow.drawio.svg" alt="Hardware diagram" /></td>
    <td><img src="docs/diagrams/dataflow.drawio.svg" alt="Data flow diagram" /></td>
  </tr>
</table>

Wiring and pin assignments are in [docs/pinout.md](docs/pinout.md).

## Tech Stack

| Layer | Hardware | Software |
|---|---|---|
| Sensing | MPU6050 | I2C, 1 kHz sampling |
| Node | STM32 Nucleo-F446RE | Embedded C + HAL<br>CMSIS-DSP (FFT) |
| ML | Laptop (training) | PyTorch/Keras<br>X-CUBE-AI (INT8) |
| Communication | SN65HVD230<br>MCP2515 CAN HAT | CAN bus |
| Gateway | Raspberry Pi 5 | python-can |

## Requirements
Targets for detection rate, false alarms, delay and on-chip performance are in [docs/requirements.md](docs/requirements.md).

## Roadmap

- [x] Phase 0: Requirements and repo setup
- [x] Phase 1: STM32 bring-up (blink, UART)
- [ ] Phase 2: Read the MPU6050 at a steady 1 kHz
- [ ] Phase 3: Collect a labelled dataset over several days
- [ ] Phase 4: FFT analysis and threshold baseline
- [ ] Phase 5: Train the autoencoder and compare with the baseline
- [ ] Phase 6: Quantize and run the model on the STM32
- [ ] Phase 7: CAN bus and Raspberry Pi dashboard
- [ ] Phase 8: Move to FreeRTOS
- [ ] Phase 9: Full testing and write-up

### Future Improvements

**Real-world test on a car:** record engine vibration in normal conditions (cold vs warm, idle vs revving, AC on/off) to check the model doesn't false-alarm on real equipment, and read engine RPM from the car's own CAN bus through the OBD-II port to label each recording.
