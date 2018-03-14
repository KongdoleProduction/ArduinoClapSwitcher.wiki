This is English Manual.

## Usage
1. Press green `clone or download` button on the right top to download the zip file.
1. Open `clap_switcher.ino` using Arduino IDE.
1. Connect Arduino to PC and press upload!

## Calibration
* If it's too sensitive for sound, increase `sensor_threshold_high`.
* If you don't like servo rotation angle, modify `servo_on` and `servo_off`.
* If servo stops before it rotates to desired angle, increase `servo_on_time`.

## Materials
Names | Roles
--- | ---
Arduino Nano | A microprocessor
Microphone Amp Module \* | Converts sound to analog signal
M-M Jumper Wire | Connects servo to Arduino
Micro Servo | Presses or pulls light switch

> \* I used MAX9812 in my video.  
> You can use any amp module, but be careful not to use **sound switch** which outputs **digital** signal.


## Wiring Diagram

Arduino | Servo
--- | ---
digital pin 2 | yellow
Vcc | red
Gnd | brown

Arduino | Microphone Amp Module
--- | ---
analog pin 0 | Vcc
analog pin 1 | Gnd
analog pin 2 | Vout