# Welcome to the wiki of `Mini Wolke`

![MiniWolke](https://github.com/philenius/MiniWolke/wiki/pictures/MiniWolke.jpg)

# How to build your own `Mini Wolke`

1. Make sure you have all needed [tools and materials](https://github.com/philenius/MiniWolke/wiki/ToolsAndMaterials).

2. Connect the RGB LED ring to the Arduino using a soldering iron and tin-solder.

  On the Arduino side:
  * Power on `+` (white wire)
  * Ground on `-` (brown wire)
  * Data on pin `5` (green wire)

  ![Arduino](https://github.com/philenius/MiniWolke/wiki/pictures/Arduino.JPG)

  The RGB LED ring has 4 pins of which you need only 3:
  * The green wire goes to the pin `DI` which stands for digital input.
  * The white wire goes to `5V` pin.
  * The brown wire goes to `GND` which stands for GROUND.

  ![LED Ring](https://github.com/philenius/MiniWolke/wiki/pictures/LEDRing.jpg)

3. Connect your Arduino with your PC. Open the Arduino sketch `ArduinoSketch.ino` from the repository in your Arduino IDE. Finally, upload the sketch to your Arduino.

4. Glue the polyester fiberfill onto your lampion to make it look like a real cloud.

5. Attach the Arduino to the inside of the lampion.

6. Connect the charger to the Arduino respectively to the TTL adapter (if you use an Arduino LilyPad). The microcontroller should start running the sketch you uploaded before and light up.

**Now, you should see your shiny blinking cloud ...**

![MiniWolke](https://github.com/philenius/MiniWolke/wiki/pictures/MiniWolke.gif)

By the way, you can string together many many RGB LED rings using the `DO` pin connecting it to the `DI` of another ring.
