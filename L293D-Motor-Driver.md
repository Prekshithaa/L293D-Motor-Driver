# L293D Motor Driver IC – Technical Datasheet Report

## 1. Abstract

The L293D is a motor driver integrated circuit (IC) commonly used in robotics and electronic control systems. It allows microcontrollers and other low-power digital circuits to control DC motors and stepper motors.

This report explains the L293D IC, its internal architecture, pin configuration, H-bridge operation, Pulse Width Modulation (PWM), electrical specifications, applications, advantages and limitations.

## 2. Introduction

A microcontroller cannot directly drive most DC motors because motors generally require more current than a microcontroller output pin can safely provide.

A motor driver acts as an interface between the microcontroller and the motor. The L293D is a popular motor driver IC designed for this purpose.

It contains four half-H drivers that can be configured as two full H-bridges. Therefore, it can independently control two DC motors or one bipolar stepper motor.

## 3. Overview of L293D

The L293D is a 16-pin motor driver IC manufactured by companies including Texas Instruments and STMicroelectronics.

### Key Features

- Contains four half-H driver channels.
- Can drive two DC motors independently.
- Supports bidirectional motor control.
- Has separate logic and motor power supplies.
- Includes internal clamp diodes for inductive-load protection.
- Supports PWM-based speed control.
- Provides thermal shutdown protection.

### Electrical Specifications

| Parameter | Specification |
|---|---|
| IC type | Quadruple half-H driver |
| Number of output channels | 4 |
| Number of DC motors | 2 |
| Logic supply voltage | 4.5 V to 7 V |
| Motor supply voltage | 4.5 V to 36 V |
| Continuous output current | 600 mA per channel |
| Peak output current | 1.2 A per channel (non-repetitive) |
| Operating temperature | 0°C to 70°C |

*Note: Always verify electrical limits against the exact manufacturer's datasheet and operating conditions.*

## 4. Internal Architecture of L293D

The L293D consists of several internal electronic components and circuits that control the flow of current to motors.

### 4.1 Bipolar Junction Transistors (BJTs)

The L293D uses bipolar junction transistors as switching elements in its output stages.

These transistors control the current supplied to the motor according to the input signals.

### 4.2 Darlington Transistor Configuration

A Darlington configuration uses two transistors connected together to provide high current gain.

It is used in the output stage to help control the current flowing through the motor.

### 4.3 Pseudo-Darlington Configuration

The L293D uses a pseudo-Darlington arrangement in its source output stage.

This arrangement helps the IC supply current to the motor while controlling the output switching operation.

### 4.4 Logic Control Circuit

The internal logic circuit receives signals from the input pins and controls the output stages.

It determines the direction of motor rotation based on the input logic combinations.

### 4.5 Clamp Diodes

Motors are inductive loads. When current through an inductive load changes suddenly, voltage spikes can occur.

The L293D includes internal clamp diodes to provide a path for these induced currents and protect the output circuitry.

### 4.6 Thermal Shutdown Protection

The IC includes thermal protection that helps prevent damage caused by excessive internal temperature.

## 5. Pin Configuration

The L293D is available in a 16-pin package.

| Pin | Name | Function |
|---|---|---|
| 1 | 1,2EN | Enables motor driver 1 |
| 2 | 1A | Input for motor driver 1 |
| 3 | 1Y | Output for motor driver 1 |
| 4 | GND | Ground |
| 5 | GND | Ground |
| 6 | 2Y | Output for motor driver 2 |
| 7 | 2A | Input for motor driver 2 |
| 8 | VCC2 | Motor power supply |
| 9 | 3,4EN | Enables motor driver 3 and 4 |
| 10 | 3A | Input for motor driver 3 |
| 11 | 3Y | Output for motor driver 3 |
| 12 | GND | Ground |
| 13 | GND | Ground |
| 14 | 4Y | Output for motor driver 4 |
| 15 | 4A | Input for motor driver 4 |
| 16 | VCC1 | Logic power supply |

### Important Supply Pins

- **VCC1:** Supplies power to the internal logic circuit.
- **VCC2:** Supplies power to the motor output stages.
- **GND:** Provides a common ground reference.

The separate supply pins allow the logic circuit and motor circuit to operate at different voltage levels.

## 6. H-Bridge Circuit

An H-bridge is an electronic circuit used to control the direction of rotation of a DC motor.

It consists of four switching elements arranged in a configuration resembling the letter H.

The motor is connected between the two output branches of the circuit.

### Working of an H-Bridge

- When one diagonal pair of switches is activated, current flows through the motor in one direction.
- When the opposite diagonal pair is activated, current flows in the reverse direction.
- When both motor terminals are at the same logic level, the motor is electrically braked.
- When the driver outputs are disabled, the motor can coast.

### H-Bridge in L293D

The L293D contains two full H-bridge circuits.

- The first H-bridge controls one DC motor.
- The second H-bridge controls another DC motor.

This arrangement allows two motors to rotate independently in forward or reverse directions.

## 7. Working Principle of L293D

The L293D receives control signals from a microcontroller and uses them to control the direction of connected motors.

The working process involves the following steps:

1. The microcontroller sends logic signals to the input pins.
2. The enable pin activates the corresponding driver channel.
3. The internal H-bridge controls the direction of current through the motor.
4. Changing the input logic signals reverses the direction of current.
5. PWM signals applied to the enable pin can control motor speed.

### Motor Direction Control Truth Table

For the first motor, assuming the enable pin is HIGH:

| Input 1A | Input 2A | Motor Operation |
|---|---|---|
| LOW | LOW | Electrical braking |
| LOW | HIGH | Rotation in one direction |
| HIGH | LOW | Rotation in the opposite direction |
| HIGH | HIGH | Electrical braking |

When the enable pin is LOW, the corresponding outputs are disabled and the motor can coast.

## 8. Pulse Width Modulation (PWM)

Pulse Width Modulation (PWM) is a technique used to control the average power supplied to an electrical load.

It works by switching a digital signal ON and OFF at a particular frequency.

The percentage of time the signal remains ON during one complete cycle is called the duty cycle.

### Duty Cycle Formula

Duty Cycle (%) = (ON Time / Total Time Period) × 100

### Example

- 25% duty cycle: The signal is ON for 25% of the cycle.
- 50% duty cycle: The signal is ON for half of the cycle.
- 75% duty cycle: The signal is ON for 75% of the cycle.

### PWM in L293D

PWM can be applied to the enable pins of the L293D to control motor speed.

- A lower duty cycle generally results in lower average motor power.
- A higher duty cycle generally results in higher average motor power.
- A 100% duty cycle keeps the enable signal continuously HIGH.

The direction of rotation is controlled through the input pins, while PWM controls the motor's speed.

## 9. Applications of L293D

The L293D motor driver IC is used in several electronic and automation applications.

1. **Robotics:** Used to control the movement of robotic vehicles.
2. **DC Motor Control:** Controls the direction and speed of DC motors.
3. **Stepper Motor Control:** Can drive suitable bipolar stepper motors.
4. **Automation Systems:** Used in small automated machines.
5. **Electronic Projects:** Commonly used in microcontroller-based projects.
6. **Relay and Solenoid Control:** Can drive suitable inductive loads within its electrical ratings.

## 10. Advantages of L293D

- Simple interface with microcontrollers.
- Supports bidirectional motor control.
- Can control two DC motors independently.
- Separate logic and motor power supplies.
- Internal clamp diodes provide inductive-load protection.
- Supports PWM-based speed control.
- Available in a compact 16-pin package.

## 11. Limitations of L293D

- Limited continuous output current of 600 mA per channel.
- Has voltage losses across its bipolar output stages.
- Not suitable for high-current motors.
- Can generate heat during operation.
- Requires proper power supply and thermal considerations.

## 12. Conclusion

The L293D is a useful motor driver IC that provides an interface between low-power microcontrollers and DC motors.

Its internal H-bridge circuits allow bidirectional motor control, while PWM enables speed regulation. Features such as separate logic and motor supplies and internal clamp diodes make it suitable for various small robotics and automation projects.

Understanding the L293D helps in learning motor control, switching circuits, H-bridge operation and embedded system interfacing.

## 13. References

1. Texas Instruments – L293D Quadruple Half-H Driver Datasheet: https://www.ti.com/lit/ds/symlink/l293d.pdf
2. Texas Instruments – L293D Product Page: https://www.ti.com/product/L293D
3. STMicroelectronics – L293D Product Information: https://www.st.com/en/motor-drivers/l293d.html
4.
