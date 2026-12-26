# Requirements

The node judges the fan once per window: 512 samples (about 0.5 s) at 1 kHz.

| Requirement | Target |
|---|---|
| Sample Rate | 1000 Hz  |
| Detection Rate | ≥ 90% |
| Detection Delay | ≤ 3s |
| False Alarms |  ≤ 1 per hour |
| Beats baseline | fewer false alarms at the same detection rate |
| Inference time | ≤ 50 ms per window (FFT + model) |
| Model size | ≤ 100 KB flash, ≤ 32 KB RAM |

Results are tested on recordings the model never saw during training, from different days, and reported for each fault seperately.

Targets are set so the node catches most faults quickly without nuisance alarms and so the model runs well within one 0.5s window and fits comfortably in the STM32F446RE's 512 KB flash and 128KB RAM.