# Smart irrigation control with Arduino

[Code.ino](Code.ino) reads a digital input on pin 6 and writes its inverse to pin 3. The loop waits 400 ms between readings. The sketch runs locally and contains no network or cloud integration.

| Input D6 | Output D3 |
| --- | --- |
| LOW | HIGH |
| HIGH | LOW |

## Test the sketch

1. Open `Code.ino` in the Arduino IDE. If prompted, let the IDE create a matching sketch folder.
2. Select the board and serial port. The sketch uses the standard Arduino core.
3. Connect a compatible digital sensor output to D6 with a common ground. The sketch uses plain `INPUT`, so the sensor must provide a defined logic level.
4. Upload the sketch and check D3 against the table with a logic probe before connecting an actuator.

Confirm the sensor's wet/dry polarity and the driver's active level separately. Use a suitable external driver and power supply for a pump. Never power a pump directly from a GPIO pin.
