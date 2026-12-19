# JetSim · Jetson Nano virtual simulator

A browser-based virtual **NVIDIA Jetson Nano Developer Kit**. Drive the 40-pin J41 header, type real Jetson commands, work on a simulated Ubuntu desktop or a Windows host over SSH, and run a camera-to-CAN emergency-braking (AEB) scenario. You don't need a board, a server or an install: it is one self-contained `index.html`.

> This is a **behavioural simulation written in JavaScript**. It reproduces how the board, its tools and its buses respond. It does not execute arm64 binaries or real Python. Inference latency, power and thermal figures are **uncalibrated placeholders**, not measurements from a real Nano.

## Run it

- **Locally:** download `index.html` and open it in Chrome, Edge or Firefox. It works offline (it falls back to system fonts).
- **GitHub Pages:** Settings → Pages → Deploy from branch → `main` / root. The simulator is then served at `https://<user>.github.io/<repo>/`.

## What's inside

| Area | What you can do |
| --- | --- |
| **J41 40-pin header** | Tap any pin to inspect it (BOARD/BCM/sysfs numbers, alt function). Set it as input, output or PWM and see the equivalent Jetson.GPIO code. Pins are muxed: 19/21/23/24 belong to SPI0 (MCP2515 CAN) and 31 is the CAN interrupt. |
| **Sample wiring harness** | Red LED on pin 12, push button with pull-up on pin 18 (press and hold), servo on PWM pin 33, MCP2515 on SPI0. Contention warnings appear if you drive an output against the button. |
| **Terminal** | Jetson.GPIO (`setmode`, `setup`, `output`, `input`, `PWM`, `cleanup`), `i2cdetect`, `i2cget`, `candump`, `cansend`, `ip -details link show can0`, `tegrastats`, `nvpmodel`, `jetson_clocks`, `cat /dev/ttyTHS1`, `jtop`, `gedit`, `gst-launch-1.0`, history and Ctrl+C. |
| **OS screens: Ubuntu 18.04** | The Jetson's own desktop: top bar with the nvpmodel power-mode menu and a dock. Draggable, resizable windows for Terminal, **jtop with four performance levels**, a script editor and the CAM0 preview. |
| **OS screens: Windows 11 host** | A host PC connected over SSH to `jetson@192.168.55.1` (the USB device-mode address): Windows Terminal, jtop over SSH, a Remote-SSH editor and an RTSP camera viewer. |
| **Performance levels** | Power saver (5W), 5W locked, Balanced (MAXN) and Maximum (MAXN + jetson_clocks). Each changes the core count, clocks, inference latency, power, temperature and AEB frame rate. |
| **Script editor** | Runs `blink.py`-style scripts on the virtual board: Jetson.GPIO calls, `time.sleep`, `for … in range` loops, tracebacks on error, Ctrl+C to stop. |
| **AEB scenario** | Simulated front camera with a YOLO-style detector → TTC estimate → CAN `BrakeRequest 0x1F0` → kinematic vehicle model. There are three scenarios, plus set speed and TTC threshold controls, and a VSS signal table as Kuksa Databroker would show it. |
| **Buses** | I2C devices (MPU6050, BME280, INA3221, PCA9685), a CAN trace decoded with a sample DBC, and NMEA GPS on `/dev/ttyTHS1`. |
| **System and faults** | Power mode, jetson_clocks, fan and ambient temperature feed a first-order power and thermal model with throttling. Injectable faults: I2C NACK, CAN bus-off, lens blocked, frame drops, stuck wheel speed. |

## Try this

```text
i2cdetect -y -r 1
i2cget -y 1 0x68 0x75          # MPU6050 WHO_AM_I → 0x68
candump can0                   # live trace, Ctrl+C to stop
cansend can0 1F0#013C          # external 6.0 m/s² brake request
nvpmodel -m 1                  # drop to 5W and watch latency and temperature change
GPIO.output(12, GPIO.LOW)      # LED off
servo.ChangeDutyCycle(10)      # servo to 135°
jtop                           # open the performance-level window
```

Then tick **Camera lens blocked** under Fault injection and restart the scenario to watch AEB fail.

## Repository layout

```text
index.html        the whole simulator (HTML, CSS, JS in one file)
docs/DESIGN.md    design for the full container-based JetSim (real arm64 apps against simulated hardware)
```

## Roadmap

The browser bench is phase 0. `docs/DESIGN.md` describes the full tool: an arm64 L4T container running **unmodified** Jetson apps, with drop-in shims (Jetson.GPIO, smbus2, spidev, nvarguscamerasrc, jetson_inference) wired to Python device models. It adds a host-side inference service, SocketCAN with DBC ECU models, Kuksa and Ankaios integration, a pytest plugin with fault injection, and an Orin Nano profile.

## Notes

- Ubuntu and Windows screens are look-alike simulations for training. They are not affiliated with or endorsed by NVIDIA, Canonical or Microsoft.
- Jetson, Jetson Nano, JetPack and TensorRT are trademarks of NVIDIA Corporation.
