# HC-SR04 Ultrasonic Distance Controller on FPGA (Verilog FSM)

![HDL](https://img.shields.io/badge/HDL-Verilog-blue?style=flat-square)
![Clock](https://img.shields.io/badge/clock-50%20MHz-informational?style=flat-square)
![Sim](https://img.shields.io/badge/ModelSim-0%20errors-success?style=flat-square)

A hardware controller for the HC-SR04 ultrasonic sensor, built for the obstacle-sensing front end of a **Maze Solver Bot**.
It triggers the sensor, times the echo with a 50 MHz counter and outputs distance in millimetres plus an obstacle flag, all without a CPU.

## Results

| | |
|---|---|
| **Verification** | ModelSim testbench compared `distance_out` with the expected distance over several measurements: **"No errors encountered"** |
| **Timing resolution** | 20 ns per count, i.e. **3.4 µm** of distance per tick (rounded to 1 mm at the output) |
| **Output** | 16-bit distance in mm, plus `op` (obstacle) when distance < 70 mm |
| **Update rate** | ~80 measurements/s (12 ms recovery between pings, as the sensor datasheet requires) |
| **Resources** | 1 FSM, 1 counter, 1 multiply-divide; no IP cores |

![Simulation: trig, echo, distance_out vs exp_distance_out](simulation.png)

## How it works

```
 IDLE ──1 µs──► TRIG_ON ──10 µs──► ECHO_COUNT ──echo falls──► WAIT_12MS ──12 ms──► IDLE
                (trig = 1)         (count while echo high)    (latch distance)
```

Distance from echo time, using 340 m/s and halving for the round trip:

```
distance_mm = counter × 20 ns × 340 m/s / 2 = counter × 34 / 10000
```

## Interface (`t1b_ultrasonic`)

| Signal | Dir | Width | Description |
|---|---|---|---|
| `clk_50M` | in | 1 | 50 MHz clock |
| `reset` | in | 1 | Active-low reset |
| `echo_rx` | in | 1 | Echo pin from the HC-SR04 |
| `trig` | out | 1 | Trigger pin to the HC-SR04 (10 µs pulse) |
| `op` | out | 1 | High when an object is closer than 70 mm |
| `distance_out` | out | 16 | Distance in millimetres |

## Files

| File | Description |
|---|---|
| `DistCalc.v` | Controller RTL |
| `simulation.png` | ModelSim waveform + transcript |

## Roadmap

- [ ] Temperature-compensated speed of sound
- [ ] Median filter over the last N readings to reject spurious echoes
- [ ] Timeout for no-echo (out-of-range) cases
