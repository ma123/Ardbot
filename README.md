# Ardbot

Ardbot connects an Arduino robot to a Java program over Bluetooth. The robot drives, turns, and reads its sensors; the Java side uses those readings to work out where the robot is on a known map (particle filter localisation) and to plan a path to a destination (A* search). A Swing GUI shows the map, the particles, and the planned route, and lets you drive the robot by hand.

A built-in dummy robot lets you try the localisation and navigation without any hardware.

## Features

- **Bluetooth link** to the robot over classic Bluetooth serial (RFCOMM / SPP), with device discovery and service search through BlueCove.
- **Robot commands**: move (each wheel's direction and speed, for a time or a number of wheel rotations), rotate by an angle, toggle the LED, read the compass, read the ultrasonic sensors.
- **Particle filter localisation** (Monte Carlo localisation) against a line map, with 100, 1,000, or 10,000 particles.
- **A\* navigation** from the estimated position to a destination on the map.
- **Swing GUI**: map selection, particle count, Bluetooth or dummy mode, manual arrow-key-style controls, a command log, and live drawing of the particles, robot pose, and A* path.
- **Dummy robot** that simulates sensor readings, for development without hardware.

## Hardware

The Arduino sketch in `Arduino/` was written for:

| Part | Used for | Pins in the sketch |
| --- | --- | --- |
| Arduino Mega 2560 | Main board (uses pins above 13 and interrupt pins 18/19) | — |
| Adafruit Motor Shield v1 (74HC595 latch) | Two DC motors on outputs M3 and M4 | Latch 12, clock 4, enable 7, data 8 |
| Bluetooth serial module (HC-05/HC-06) | Link to the computer, 9600 baud | RX 50, TX 51 (SoftwareSerial) |
| 4× HC-SR04 ultrasonic sensors | Front, left, right, rear distances (max 500 cm) | Trig/echo 25/24, 29/28, 31/30, 33/32 |
| HMC5883L compass (I²C) | Heading | SDA/SCL |
| 2× wheel encoders | Counting wheel rotations | 18 (left), 19 (right) |
| LED | Status | 22 |

To build without a sensor, comment out its `#define` at the top of `Arduino.ino` (`HAVE_COMPASS`, `HAVE_ULTRASONIC`, `HAVE_MOTORS`, `HAVE_HC02` for the encoders).

## Protocol

The computer sends short ASCII commands. The first character selects the command; most commands end with a dot.

| Command | Format | Example | Meaning |
| --- | --- | --- | --- |
| LED | `L` + `T`/`F` | `LT` | LED on (`T`) or off (`F`) |
| Move | `M` dir1 speed1 dir2 speed2 waitType amount `.` | `MF200F200T1000.` | Each motor `F`orward, `B`ackward, or `R`elease, speed 0–255; wait by `T`ime (ms) or `R`otations |
| Rotate | `R` angle `.` | `R90.` | Turn by an angle in degrees (negative turns the other way) |
| Compass | `K` | `K` | Robot answers with the heading in degrees |
| Ultrasonic | `U` | `U` | Robot answers with the four distances in cm |

## Project structure

```text
Arduino/                 Arduino sketch, motor shield driver, NewPing
Core/                    Java library (Maven module ArdbotCore)
  .../bt/                Bluetooth discovery, service search, RFCOMM connection
  .../robot/             Robot, connection interface, and commands
  .../particle_filter/   Particles, poses, sensor model, particle set
  .../astar/             A* path finding on a grid map
  .../navigate/          Drives the robot along the A* path
  .../world/             Map, lines, points, destination
  .../dummy/             Simulated robot and streams
Gui/Swing/               Swing application (Maven module ArdbotGuiSwing)
  src/main/resources/maps/   Map01–Map05
Docs/notes.txt           Development notes
```

### Map format

Maps are plain text files in `Gui/Swing/src/main/resources/maps/`. Each line is one wall segment, `x1,y1,x2,y2`, in centimetres. For example, a 200 × 150 cm box:

```text
0,0,200,0
200,0,200,150
200,150,0,150
0,150,0,0
```

## Getting started

### Requirements

- **JDK 8.** The build targets Java 1.6 and BlueCove 2.1.0 is old; newer JDKs no longer compile for 1.6.
- Maven 3
- For the real robot: a computer with Bluetooth. On Linux, BlueCove needs the BlueZ development library (`libbluetooth-dev` on Debian/Ubuntu).
- Arduino IDE with the `HMC5883L_Simple` library for the sketch.

### 1. Build the Java modules

```bash
mvn clean install
```

This builds `ArdbotCore` and `ArdbotGuiSwing`.

### 2. Run the GUI

Run the main class `sk.kamil.gui.Main` from your IDE (the project includes Eclipse/m2e settings), or with Maven:

```bash
cd Gui/Swing
mvn exec:java -Dexec.mainClass=sk.kamil.gui.Main
```

In the window:

1. Pick a map and a number of particles.
2. Choose **Dummy** to try it without hardware, or **BT** for the real robot, then press **Connect**.
3. Use **Read**, **Compass**, and **Particles** to take measurements and update the particle filter.
4. Press **A\* navigate** to plan and drive a path to the destination.

The arrow buttons and **Stop** drive the robot by hand.

### 3. Run the command-line test (optional)

`sk.umb.projekty.ardbot.Hlavna` discovers the robot over Bluetooth and runs a simple connection test. You can pass the connection URL directly to skip discovery:

```bash
java -cp Core/target/classes:<bluecove jars> sk.umb.projekty.ardbot.Hlavna "btspp://<robot-mac>:1;authenticate=false;encrypt=false;master=false"
```

### 4. Upload the Arduino sketch

Open `Arduino/Arduino.ino` in the Arduino IDE, select **Arduino Mega 2560**, install `HMC5883L_Simple` from the Library Manager, and upload. Pair the computer with the Bluetooth module (usual PIN `1234` or `0000`) before connecting from the GUI.

## Notes

- This was a university robotics project; comments and some identifiers are in Slovak.
- Compiled `.class` files under `Core/bin`, `Core/target`, and `Gui/Swing/target` are committed. `mvn clean install` regenerates them.
- The LED button does not work with the real robot (noted in the code).
