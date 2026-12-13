# RC Car — Custom Bluetooth-Controlled Car and Remote

A fully custom RC car and handheld remote: 3D-printed body and controller, custom PCB, and bare-metal C firmware on an **AVR128DB28** microcontroller. The car has variable-speed drive, proportional steering, switchable headlights and a turbo mode.

**Solo project:** I designed the chassis and body CAD, the PCB, and all the firmware for both the car and the remote.

<p align="center">
  <img src="images/RC_Car1.jpg" width="49%" alt="RC car and remote">
  <img src="images/RC_Car2.jpg" width="49%" alt="RC car with headlights on">
</p>
<p align="center">
  <img src="images/RC_Car_Inner.jpg" width="60%" alt="Inside the car: PCB, wiring, motor and battery">
</p>

## Features

- **Proportional control:** the remote's joystick gives a variable range of speed and steering, not just on/off.
- **Forward and reverse drive:** a 55T brushed motor driven by PWM through an H-bridge.
- **Steering:** an SG90 servo driven by a bit-banged servo signal (see below).
- **Turbo mode:** a button raises the motor's top-speed limit.
- **Headlights:** toggled from the remote.
- **Power:** 11.4 V Li-ion pack with a buck converter stepping down to 5 V for the logic and servo.

## Firmware

Bare-metal C (no Arduino), written directly against the AVR DB-series registers.

### Remote: [`firmware/Transmit.c`](firmware/Transmit.c)
- Reads the joystick's X and Y axes with the 10-bit ADC, scales them to 0–127, and applies a dead zone around center so the car holds still when the stick is released.
- Turns the lights and turbo buttons into on/off toggles using edge detection.
- Sends a 5-byte packet `[lights, turbo, speed, steering, 0x00]` over UART (9600 baud) to a Bluetooth module, **and only when a value has changed**, which keeps the link quiet.

### Car: [`firmware/Receiver.c`](firmware/Receiver.c)
- An interrupt-driven UART receiver puts the packet back together, using the `0x00` byte to mark where a packet ends.
- **Motor:** TCA0 makes a high-frequency PWM signal on two outputs (one for forward, one for reverse). Duty cycle follows the distance from joystick center, capped lower in normal mode and higher in turbo.
- **Servo (bit-banged):** the chip's only hardware PWM timer was already used for the motor's two directions, so I generated the 50 Hz servo signal in software. A TCB1 interrupt switches the pin between its high and low phases and reloads the compare value each time, giving a 1–2 ms pulse that tracks the joystick.
- Limits the steering range so the servo can't drive past the linkage's mechanical limits.

## Hardware and CAD

| Folder | Contents |
|---|---|
| [`hardware/`](hardware/) | KiCad project: schematic and PCB layout |
| [`cad/`](cad/) | Fusion 360: full chassis (`Full_Chassis.f3z`), remote enclosure (`RC Car Controller.f3d`), spoiler (`Spoiler.f3d`) |
| [`firmware/`](firmware/) | C source for the car (`Receiver.c`) and the remote (`Transmit.c`) |
| [`images/`](images/) | Build photos |

## Skills demonstrated

Embedded C (bare metal) · AVR timers, PWM, ADC, UART and interrupts · wireless communication protocol design · motor and servo control · PCB design (KiCad) · power design · mechanical CAD (Fusion 360) and 3D printing
