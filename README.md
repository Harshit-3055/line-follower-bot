<img src="docs/banner.svg" alt="Line follower. A small robot that keeps itself on a line." width="100%">

An Arduino robot that follows a line on the floor using two infrared sensors.

## How it decides

| Left sensor | Right sensor | The robot |
|---|---|---|
| on the line | on the line | goes straight |
| on the line | off | turns left |
| off | on the line | turns right |
| off | off | stops |

A sensor counts as "on the line" when its reading is below 500.

## Wiring

| Part | Arduino pins |
|---|---|
| Left and right sensors | A2, A1 |
| Motor 1 direction (IN1, IN2) and speed (EN1) | 7, 8 and 6 |
| Motor 2 direction (IN3, IN4) and speed (EN2) | 9, 10 and 5 |

The pin names match a two-motor driver such as the L298N.

## Run it

1. Open `line_follower.ino` in the Arduino IDE, choose your board and port, and upload it.
2. Put the robot on the line.
3. If it doesn't react, change `threshold`. The right value depends on your sensors, the floor and the light.

If the robot is too fast for tight curves, lower the `255` values, which are the motor speeds.
