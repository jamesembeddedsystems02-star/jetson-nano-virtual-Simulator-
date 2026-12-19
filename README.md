# Jetson Nano Simulator Online: JetSim

**Learn and test the NVIDIA Jetson Nano without the hardware.** JetSim is a free, browser-based Jetson Nano simulator. Practise Jetson.GPIO on the 40-pin header, work with I2C, PWM, UART and CAN bus, use `tegrastats`, `nvpmodel` and `jetson_clocks`, and work on Ubuntu or Windows-over-SSH desktops. You can also run an ADAS emergency-braking demo, and eight guided labs walk you through it all. It is one HTML file: no board, no install, no server.

[![Live demo](https://img.shields.io/badge/Live%20demo-Open%20JetSim-76b900?style=for-the-badge)](https://jamesembeddedsystems02-star.github.io/jetson-nano-virtual-Simulator-/)
![Runs in any browser](https://img.shields.io/badge/runs%20in-any%20browser-153526?style=for-the-badge)
![No hardware needed](https://img.shields.io/badge/hardware-not%20needed-153526?style=for-the-badge)

**▶ Try it now: [jamesembeddedsystems02-star.github.io/jetson-nano-virtual-Simulator-](https://jamesembeddedsystems02-star.github.io/jetson-nano-virtual-Simulator-/)**

![JetSim Jetson Nano simulator: 40-pin J41 header, live terminal with i2cdetect, candump and tegrastats](docs/images/board-terminal.png)

## Who it is for

- **Students and beginners** who want to learn Jetson Nano GPIO, I2C and embedded Linux before buying a board.
- **Trainers and course creators** teaching embedded systems, edge AI or automotive software to a whole class at once.
- **Automotive and ADAS engineers** exploring camera-to-CAN braking, VSS signals and software-defined vehicle (SDV) concepts.
- **Developers waiting for hardware** who want to rehearse commands and scripts.

## Features

### Guided labs for learners
Eight hands-on labs, each with live auto-checked steps, "Type it" buttons, hints and a quiz:

1. First light: blink an LED with Jetson.GPIO
2. Read a push button (pull-up logic)
3. PWM and a servo motor
4. Discover I2C devices (`i2cdetect`, WHO_AM_I)
5. CAN bus basics (`candump`, `cansend`, DBC decoding)
6. Power modes and thermal throttling (`nvpmodel`, `jetson_clocks`)
7. ADAS AEB and fault injection
8. Desktop, scripts and remote SSH access

Progress is saved in the browser. A searchable **learner help** section adds a feature guide, a command reference with Try buttons and a glossary (BOARD vs BCM, pinmux, DVFS, bus-off, TTC, VSS and more).

![Guided Jetson Nano labs with auto-checked steps and quizzes](docs/images/guided-labs.png)

### Jetson Nano 40-pin header (J41) and GPIO
- Clickable J41 pinout with BOARD, BCM and sysfs numbers and the alternate function of every pin.
- Set pins as input, output or PWM and see the matching **Jetson.GPIO** Python code.
- Sample wiring: LED (pin 12), push button with pull-up (pin 18), servo on PWM (pin 33), MCP2515 CAN controller on SPI0.
- Pinmux rules and electrical warnings, such as output contention against the button.

### Real Jetson commands in a terminal
`GPIO.setmode` · `GPIO.setup` · `GPIO.output` · `GPIO.input` · `GPIO.PWM` · `i2cdetect` · `i2cget` · `candump` · `cansend` · `ip -details link show can0` · `tegrastats` · `nvpmodel` · `jetson_clocks` · `cat /dev/ttyTHS1` · `jtop` · `gst-launch-1.0`

### Ubuntu desktop and Windows SSH host
- **Jetson Ubuntu 18.04 desktop:** draggable, resizable windows for Terminal, jtop, a Python script editor and the CAM0 camera preview, plus the nvpmodel power-mode menu.
- **Windows 11 host over SSH** to `jetson@192.168.55.1` (USB device mode): Windows Terminal, jtop over SSH, a Remote-SSH editor and an RTSP camera viewer.

![Jetson Nano Ubuntu desktop simulator with terminal, jtop and script editor](docs/images/ubuntu-desktop.png)
![Windows host connected to the Jetson Nano over SSH, with jtop performance levels](docs/images/windows-ssh.png)

### Performance levels, power and thermal model
Choose **Power saver (5W)**, **5W locked**, **Balanced (MAXN)** or **Maximum (MAXN + jetson_clocks)**. Each level changes the active cores and clocks, inference latency, power rails (POM_5V_IN/GPU/CPU), temperature and thermal throttling, with fan and ambient controls.

### ADAS AEB demo: camera to CAN brake request
A simulated front camera with a YOLO-style detector estimates time to collision (TTC) and sends a CAN `BrakeRequest (0x1F0)` to a vehicle model. It includes three scenarios, adjustable speed and TTC threshold, and a **VSS signal table as Kuksa Databroker** would show it.

![ADAS AEB scenario: Jetson camera detection, TTC and CAN brake request](docs/images/aeb-scenario.png)

### Buses and fault injection
- I2C devices (MPU6050, BME280, INA3221, PCA9685), a CAN trace decoded with a sample DBC, and NMEA GPS on `/dev/ttyTHS1`.
- Faults: I2C NACK, CAN bus-off, camera lens blocked, frame drops, stuck wheel-speed signal.

## Quick start

- **Online:** open the [live demo](https://jamesembeddedsystems02-star.github.io/jetson-nano-virtual-Simulator-/).
- **Offline:** download [`index.html`](index.html) and open it in Chrome, Edge or Firefox.

Commands to try first:

```text
i2cdetect -y -r 1
i2cget -y 1 0x68 0x75          # MPU6050 WHO_AM_I → 0x68
candump can0                   # live CAN trace, Ctrl+C to stop
cansend can0 1F0#013C          # external 6.0 m/s² brake request
nvpmodel -m 1                  # 5W mode: watch latency and temperature change
GPIO.output(12, GPIO.LOW)      # LED off
servo.ChangeDutyCycle(10)      # servo to 135°
jtop                           # performance levels window
```

## FAQ

**Can I learn Jetson Nano GPIO without buying a board?**
Yes. JetSim reproduces the J41 pinout and the Jetson.GPIO API behaviour, so you can practise `setmode`, `setup`, `output`, `input` and PWM, then move the same code to real hardware.

**Is this a real Jetson Nano emulator?**
No. It is a behavioural simulator written in JavaScript: it shows how the board, its Linux tools and buses respond, but it does not run arm64 binaries or real Python. Latency, power and thermal numbers are illustrative placeholders, not measurements. [`docs/DESIGN.md`](docs/DESIGN.md) describes a container-based version that runs unmodified Jetson apps.

**Does it support the Jetson Orin Nano?**
The pinout and tools follow the original Jetson Nano (JetPack 4, L4T R32.7). An Orin Nano profile is on the roadmap.

**Can I use it to teach a class?**
Yes. It runs in any browser, needs no install, and the guided labs check each student's progress automatically.

## Roadmap

- [x] Browser simulator: J41 header, terminal, I2C/CAN/UART, AEB demo, power/thermal model
- [x] Ubuntu and Windows SSH desktops, performance levels, script editor
- [x] Guided labs and learner help
- [ ] Orin Nano profile (JetPack 6, Ubuntu 22.04)
- [ ] Container-based JetSim running unmodified Jetson apps ([design](docs/DESIGN.md))
- [ ] pytest plugin and scenario files for CI

## Repository layout

```text
index.html          the whole simulator (HTML, CSS and JavaScript in one file)
docs/DESIGN.md      design for the full container-based JetSim
docs/images/        screenshots and social preview image
robots.txt, sitemap.xml   search-engine files for GitHub Pages
```

## Author

Built by **James Garapati**, an automotive embedded systems engineer (AUTOSAR, ISO 26262, SOME/IP), as a training tool for embedded, edge AI and automotive learners. If it helps you, please ⭐ star the repo so others can find it.

## Disclaimer

JetSim is an independent educational project, not affiliated with or endorsed by NVIDIA, Canonical or Microsoft. Jetson, Jetson Nano, JetPack and TensorRT are trademarks of NVIDIA Corporation. The Ubuntu and Windows screens are look-alike simulations.

<!-- Keywords: Jetson Nano simulator, Jetson Nano emulator, NVIDIA Jetson simulator online, virtual Jetson Nano, Jetson Nano without hardware, Jetson.GPIO tutorial, Jetson Nano pinout, Jetson Nano GPIO, I2C simulator, CAN bus simulator, SocketCAN tutorial, nvpmodel, jetson_clocks, tegrastats, jtop, embedded Linux training, edge AI education, ADAS AEB simulation, software-defined vehicle, Kuksa VSS demo -->

## Related projects

- [YOLO26 Object Detection Course on Google Colab](https://github.com/jamesembeddedsystems02-star/colab-yolo-object-detection)
- [Adaptive AUTOSAR over Ethernet: SOME/IP Radar Demo (C++17)](https://github.com/jamesembeddedsystems02-star/adaptive-autosar-)
