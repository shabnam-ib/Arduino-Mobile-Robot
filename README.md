# Arduino Mobile Robot

How can a two-wheeled robot steer around an obstacle without a camera? Our Arduino robot uses a pair of infrared sensors to decide when to reverse and which way to turn. We also tested touch-sensitive whiskers and steering with light.

## Videos

- [Robot demonstration (1 min 57 s)](https://github.com/shabnam-ib/Arduino-Mobile-Robot/raw/refs/heads/main/videos/robot-demo.mp4) – Watch the robot manoeuvre, respond to its whiskers and follow a light source.
- [Team presentation (4 min 40 s)](https://github.com/shabnam-ib/Arduino-Mobile-Robot/raw/refs/heads/main/videos/team-presentation.mp4) – Hear how we divided the work, tested the robot and solved problems together.

Both links open MP4 files. Your browser may download them automatically.

## My contribution

I led a six-person university team over ten weeks. We shared the work of assembling the robot, programming it and testing it on a physical course.

- I organised team meetings and worked on the Arduino code and debugging.
- I wrote the program that displayed readings from both infrared sensors and coded the whisker challenge.
- I completed and filmed the light sensor test at home so I could control the lighting.
- I wrote the first version of the complex path routine. A teammate reviewed and corrected it, and we got the robot through the challenge.

## What went wrong during testing

**Unstable distance readings.** While testing my display program, I saw the readings fluctuate. We checked the circuit and found that the resistors differed from the specified 2 kΩ value. Once we fitted the correct resistors, the readings stabilised.

**Delayed whisker responses.** Sometimes only one whisker responded, or the second reacted late. While teammates checked the assembly, I worked with two other programmers to revise and test the code. We got both whiskers responding together.

## How obstacle avoidance works

[IR12.ino](https://github.com/shabnam-ib/Arduino-Mobile-Robot/blob/main/IR12.ino) sends 38 kHz infrared pulses and checks for reflections on each side. A low signal means the receiver detected a reflection. The program applies four fixed rules.

| Obstacle detected | Robot response |
| --- | --- |
| Neither side | Drive forwards |
| Left only | Reverse, then steer right |
| Right only | Reverse, then steer left |
| Both sides | Reverse, then pivot right |

For a one-sided detection, the robot reverses for 900 ms and steers for 300 ms. It waits for the manoeuvre to finish before checking the sensors again. A useful next experiment would be to keep reading the sensors during turns and measure how often the robot needs a second correction.

## Run the obstacle avoidance sketch

You need the Arduino IDE, the Servo library, an Arduino-compatible board, two continuous-rotation servos and two infrared emitter and receiver pairs. Check the wiring against the sketch before uploading.

| Component | Left pin | Right pin |
| --- | --- | --- |
| Wheel servo | 13 | 12 |
| Infrared emitter | 9 | 2 |
| Infrared receiver | 10 | 3 |
| Indicator LED | 8 | 7 |

The start-up tone uses pin 4.

1. Create a folder named `IR12` and copy only `IR12.ino` into it. Each sketch in this repository is a separate program with its own `setup()` and `loop()`.
2. Open `IR12/IR12.ino` in the Arduino IDE. Select your board and port, then verify and upload the sketch with the wheels raised.
3. Hold an object in front of each sensor in turn. Check that the wheel directions match the table above before testing on a clear floor.

## Other sketches

| File | Purpose |
| --- | --- |
| [IR.ino](https://github.com/shabnam-ib/Arduino-Mobile-Robot/blob/main/IR.ino) | Alternative obstacle avoidance sketch with the left and right servo pins swapped |
| [arli.ino](https://github.com/shabnam-ib/Arduino-Mobile-Robot/blob/main/arli.ino) and [arwfsdli.ino](https://github.com/shabnam-ib/Arduino-Mobile-Robot/blob/main/arwfsdli.ino) | Sweep 38–42 kHz and print two relative proximity readings. Open the Serial Monitor at 9600 baud. The values are not distances in centimetres. |
| [sketch_feb21agfgf.ino](https://github.com/shabnam-ib/Arduino-Mobile-Robot/blob/main/sketch_feb21agfgf.ino) | Test the left infrared sensor separately |
| [moving_1st_version2fd.ino](https://github.com/shabnam-ib/Arduino-Mobile-Robot/blob/main/moving_1st_version2fd.ino) | Compare two light readings and adjust wheel speeds |
| [moving_1st_version3kk.ino](https://github.com/shabnam-ib/Arduino-Mobile-Robot/blob/main/moving_1st_version3kk.ino) | Run four timed sequences of reversing and turning right |

The repository contains selected experiments from the project. The whisker challenge is documented above, but its sketch is absent from this collection.
