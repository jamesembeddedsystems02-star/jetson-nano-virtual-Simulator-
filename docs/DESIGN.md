# JetSim: Jetson Nano virtual simulator design

JetSim is a PC-hosted virtual Jetson Nano. It runs **unmodified** Jetson application code (Jetson.GPIO, smbus2, spidev, pyserial, SocketCAN, GStreamer camera, TensorRT-style inference) against simulated hardware, so SDV and ADAS apps can be built, demoed and tested without the board.

The browser bench in `index.html` is phase 0: a JavaScript behavioural model of the same board, used for training and demos.

## 1. Purpose and scope

**Goals**

- Same code on the sim and on the board: no `if SIMULATION:` branches in user apps.
- Board-faithful environment: arm64 userspace, L4T r32.7 paths, the J41 40-pin map, Nano device names.
- Observable: every pin change, I2C transaction, CAN frame and camera frame is visible and recordable.
- Testable: deterministic sim clock, scenario files, fault injection, CI-friendly headless mode.
- Extensible: device models are Python plugins configured in YAML; an Orin Nano profile follows later.

**Non-goals**

- Cycle-accurate Tegra X1 or Maxwell GPU emulation.
- Bootloader, UEFI, flashing or kernel bring-up (full-system mode covers only basic kernel and driver work).
- Real-time or timing guarantees: performance figures are estimates, never validation evidence.

**Users:** course learners without hardware, developers working before the board arrives, and CI pipelines for Jetson apps.

## 2. Architecture

```text
┌──────────────────────────────────────────────────────────────────┐
│ Jetson app container · arm64, L4T r32.7 userspace                │
│  [Your application]   [Drop-in shims]        [Camera + inference]│
│  unmodified Py 3.6    Jetson.GPIO, smbus2,   nvarguscamerasrc,   │
│                       spidev, pyserial       detectNet           │
└───────────────────────────────┬──────────────────────────────────┘
                                │ IPC over ZeroMQ, driven by sim time
┌───────────────────────────────▼──────────────────────────────────┐
│ JetSim core · host process, Python 3.11                          │
│  Sim clock + bus │ GPIO + pin map │ Bus devices    │ CAN + vehicle│
│  Camera source   │ Inference svc  │ Power + thermal│ Fault inject │
└───────┬──────────────────────┬──────────────────────┬────────────┘
        ▼                      ▼                      ▼
     Web UI              Test runner          SDV + real hardware
  board view, traces   pytest, scenarios     Kuksa, Ankaios, USB-CAN
```

The app calls the same libraries as on the board. The shims forward each call to device models in the core, where the sim clock orders every event so runs can be repeated and replayed.

## 3. CPU and OS emulation

| Mode | How it runs | Use it for |
| --- | --- | --- |
| Container (default) | arm64 Ubuntu 18.04 image under `qemu-user-static` binfmt on x86, or native on an ARM host (Apple silicon, Graviton, Raspberry Pi 5) | Apps, Python, ROS, SDV workloads |
| Full system | `qemu-system-aarch64 -M virt -cpu cortex-a57 -smp 4 -m 4G` booting a kernel 4.9 build with the L4T rootfs | Kernel modules, device-tree overlays, the `mcp251x` CAN driver |

Board identity, so detection code behaves as on hardware:

- `/proc/device-tree/model` reads `NVIDIA Jetson Nano Developer Kit`; `/etc/nv_tegra_release` reports R32.7.x.
- Same toolchain versions: glibc 2.27, Python 3.6, GStreamer 1.14.
- 4 CPUs and a 4 GB memory cap, so out-of-memory behaviour is close to the real board.

Open question: whether NVIDIA's `l4t-base` image may be redistributed in a paid product, or whether users must pull it from NGC themselves.

## 4. GPU and AI inference

The Maxwell GPU is not emulated. Inference moves to a host-side service behind a Jetson-compatible API.

| Backend | How | When |
| --- | --- | --- |
| Host GPU | x86 sidecar with TensorRT or ONNX Runtime CUDA; gRPC + shared-memory frames | Fast functional runs, demos |
| CPU fallback | ONNX Runtime CPU or OpenVINO in the same sidecar | Laptops without NVIDIA, CI |
| Native arm64 | ONNX Runtime CPU inside the app container | Fully offline, slowest |

- Shims: drop-in `jetson_inference` classes (`detectNet`, `imageNet`, `segNet`) and a small TensorRT engine-runner API that accepts ONNX.
- Performance model: optional latency injection per model and precision, from a table measured on a real Nano by a benchmark script. The table starts empty; no guessed numbers.
- GPU allocations count against the shared 4 GB budget. Every performance figure is tagged `estimated`.

## 5. Peripheral models

| Interface | J41 pins | App sees | First device models |
| --- | --- | --- | --- |
| GPIO / PWM | All GPIO-capable pins; PWM on 32, 33 | `Jetson.GPIO` drop-in (BOARD, BCM, TEGRA_SOC, CVM; events; PWM) | Buttons, LEDs, relays, HC-SR04 |
| I2C | 3/5 (bus 1), 27/28 (bus 0) | `/dev/i2c-0`, `/dev/i2c-1` via CUSE, plus `smbus2` shim | MPU6050, BME280, INA219/INA3221, PCA9685, SSD1306 |
| SPI | 19/21/23/24/26 (SPI0) | `spidev` shim | MCP2515 (register-level), MCP3008 |
| UART | 8/10 | `/dev/ttyTHS1` as a PTY pair | NMEA GPS, RPLidar protocol, AT modem |
| CAN | none on the devkit | SocketCAN `can0` (host `vcan`) | DBC-driven ECU models, BLF/ASC replay |

The pin model enforces electrical checks (5 V into a 3.3 V pin, output contention) and mux checks (pin 19 as GPIO while SPI0 is enabled fails). A YAML harness declares what is wired where, e.g. `imu: {model: mpu6050, bus: i2c1, addr: 0x68}`.

## 6. Camera and sensor feeds

- A shim GStreamer element registered as `nvarguscamerasrc` outputs from an `appsrc`; `nvvidconv` is aliased to `videoconvert`, so `cv2.VideoCapture(gst_string)` code runs unchanged.
- Sources: video file, image folder, webcam, RTSP, or a CARLA/Gazebo bridge for closed-loop ADAS.
- Frames carry sim-clock timestamps; drops, exposure changes and black frames are injectable. IMU, GPS and lidar can follow the same scenario.

## 7. Power, thermal and system tools

- `nvpmodel` modes 0 (MAXN, 10 W) and 1 (5 W, 2 cores) change the visible CPU count and clock caps.
- `jetson_clocks` and `tegrastats` keep the same CLI and output format; `jtop` works where it reads `/sys`.
- Power: rail power = idle + CPU-load term + GPU-load term, exposed through an INA3221 model.
- Thermal: first-order RC model per zone with throttling at the trip point; fan PWM as a cooling term.
- A calibration script on the real board fits the constants; until then values are marked `uncalibrated`.

## 8. SDV integration

- Vehicle model: kinematic bicycle model driven by scenarios, or CARLA when a camera scene is needed.
- Zonal ECUs: DBC-defined CAN nodes publish wheel speed, steering and brake status and accept actuator commands.
- Data layer: Kuksa Databroker plus the Kuksa CAN provider maps DBC signals to VSS paths, unchanged from the real deployment.
- Orchestration: the same Ankaios manifest deploys to the sim and to the board.
- Services: vsomeip over the container network for SOME/IP tests beside the VSS layer.
- Hardware in the loop: swap virtual `can0` for a USB-CAN adapter so a bench AURIX or STM32 ECU talks to the virtual Jetson.

Reference demo: perception on the virtual camera → YOLO via the inference service → obstacle signal in VSS → braking app sends a CAN brake request that the vehicle model obeys.

## 9. Control UI and test automation

- Web UI (FastAPI + WebSocket, Svelte or React): live 40-pin header, I2C/SPI/UART/CAN monitors with DBC decode, camera preview, tegrastats panel, scenario and fault controls.
- `pytest-jetsim` fixtures: `board`, `can_bus`, `camera`, `vehicle`, `clock`; YAML scenarios; fault injection; MCAP record and replay; headless Docker mode with JUnit XML.

```python
def test_brake_on_obstacle(vehicle, camera, can_bus, clock):
    camera.play("scenes/pedestrian_30m.mp4")
    vehicle.set_speed_kph(40)
    clock.run(seconds=3)
    assert can_bus.last("BrakeRequest").decel_mps2 > 3.0
```

## 10. Tech stack and repo layout (full tool)

The core is Python 3.11; the shims run inside the container and must stay Python 3.6 compatible for JetPack 4.6.

```text
jetsim/
  core/          sim clock, event bus, pin map, harness loader
  devices/       gpio/ i2c/ spi/ uart/ can/ camera/ (one plugin per model)
  shims/         Jetson/GPIO, smbus2, spidev, jetson_inference, gst nvarguscamerasrc
  gpu/           inference service, latency model, benchmark script
  power/         nvpmodel, tegrastats, thermal + INA3221 models, calibration
  sdv/           vehicle model, ECU models, Kuksa and Ankaios configs
  ui/            backend/ frontend/
  testing/       pytest plugin, scenarios/, fault injectors
  images/        Dockerfiles: nano-r32 (Ubuntu 18.04), orin-r36 (Ubuntu 22.04)
  examples/      blink, i2c-imu, can-dbc, yolo-camera, sdv-brake-demo
```

## 11. Roadmap

0. **Browser bench** (this repo's `index.html`): JS behavioural model, Ubuntu and Windows OS screens, performance levels, AEB demo.
1. **Core + GPIO/I2C/UART**: container mode, sim clock, `Jetson.GPIO` and `smbus2` shims. Exit: NVIDIA's `jetson-gpio` samples run unchanged.
2. **CAN, camera, inference**: SocketCAN + DBC ECUs, `nvarguscamerasrc` shim, inference sidecar. Exit: YOLO on a video file sending CAN frames.
3. **UI + testing**: web UI, pytest plugin, scenarios, faults, MCAP. Exit: CI job running five scenarios headless.
4. **SDV pack**: vehicle model, Kuksa, Ankaios, vsomeip, USB-CAN bridge. Exit: closed-loop obstacle-to-brake demo.
5. **Calibration + Orin profile**: models fitted on real boards; Orin Nano on JetPack 6. Exit: sim-versus-board report.
6. **Productize**: licensing checks, installer, course labs, docs.

## 12. Fidelity limits and risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| No Maxwell or CUDA emulation | Real GPU kernels untested | Host-GPU sidecar; calibrated latency model; final check on hardware |
| Non-deterministic host timing | Not usable as real-time or ISO 26262 evidence | Sim clock for deterministic tests; documented non-goal |
| NVIDIA licence terms for L4T images | May block shipping NVIDIA binaries | Users pull base images from NGC; ship only JetSim code (to be verified) |
| Python 3.6 in JetPack 4 | Modern syntax breaks shims | Separate shim package with a 3.6 test matrix |
| Kernel drivers unavailable in container mode | `mcp251x` and overlays untestable | Full-system QEMU mode |
| QEMU user-mode slowness | Heavy NumPy/OpenCV is slow | Native ARM hosts or inference offload |
| JetPack 4 end of life | Shrinking Nano user base | Orin Nano profile in phase 5 |
