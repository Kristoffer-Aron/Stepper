# ULN2003 / 28BYJ-48 Stepper control

This folder contains a small Python controller for a 4-wire ULN2003-driven stepper motor (commonly the 28BYJ-48).

Wiring (recommended defaults used by the script):
- ULN2003 board IN1 -> BCM 17
- ULN2003 board IN2 -> BCM 18
- ULN2003 board IN3 -> BCM 27
- ULN2003 board IN4 -> BCM 22
- ULN2003 VCC -> external 5V supply (or Raspberry Pi 5V if you understand current limits)
- ULN2003 GND -> Raspberry Pi GND (COMMON GROUND REQUIRED)

Important safety notes:
- Use an external 5V power supply for the motor if the motor draws significant current. Always connect grounds together.
- Do not rely on the Raspberry Pi 5V rail if you are unsure about current draw; it can damage the Pi.
- Run the script with root privileges (e.g., `sudo`) because `RPi.GPIO` typically requires them.

Usage (on Raspberry Pi):

```bash
cd c:/VSCodePython/LysmålerPython/Stepper
sudo python3 Stepper.py --degrees 90 --direction cw --speed 0.002
```

Options:
- `--pins P1 P2 P3 P4` : BCM pins for IN1 IN2 IN3 IN4 (default: `17 18 27 22`).
- `--degrees D` : Degrees to rotate (float). Default `360`.
- `--direction cw|ccw` : Rotation direction. Default `cw`.
- `--speed S` : Delay between micro-steps in seconds (lower = faster). Default `0.002`.
- `--steps-per-rev N` : Micro-steps per 360°. Default `4096` for common 28BYJ-48 gearboxes.

Example: rotate 180° counter-clockwise faster:

```bash
sudo python3 Stepper.py --degrees 180 --direction ccw --speed 0.001
```

Using as a module:

```python
from Stepper import Stepper
s = Stepper([17,18,27,22], step_sleep=0.002)
s.rotate_degrees(90, clockwise=True)
s.cleanup()
```

Limitations / testing:
- This code cannot be fully tested on a non-Raspberry Pi system. If `RPi.GPIO` is not available, the module will raise an error when constructing `Stepper`.
- If you want to test on a desktop, pass a mock `gpio_module` implementing `setmode`, `setup`, `output`, and `cleanup`.

If you want, I can add a small test harness or a mocked example for desktop testing.
