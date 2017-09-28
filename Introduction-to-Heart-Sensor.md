We will using a pulse sensor to measure pulse rate. After reading this wiki, you will:

* know how pulse sensor works
* be able to use PulseSensor (https://pulsesensor.com/) with Arduino

Before we start, here is how it looks like:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/PulseSensor/pulse_sensor.jpg)

---

### How it works

* __Basic Principle__: PulseSensor contains a red LED and an optical detector. When you place it on your skin, the light emitted by the LED is reflected off by blood cells under the skin. The reflected light is received by the optical detector.

So how is it related to heartbeat in any way?

The amount of light reflected by the blood changes with the amount of oxygen in the blood. The amount of oxygen in the blood increases and then decreases with every heartbeat. Hence, the amount of light reflected by the blood also increases and then decreases with every heartbeat. Thus you get a graph with peaks and troughs having the same frequency as your heartbeat.

---

### A Closer Look at PulseSensor

A PulseSensor as a red LED and an optical detector. The circuit has three outlets which can be used to connect to an Arduino:

* Signal (S)
* Power (+)
* Ground (-)

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/PulseSensor/three_signals.jpg)

---

### Connecting PulseSensor to Arduino

| PulseSensor Outlet | Connected to Arduino Pin    |
| :------------- | :------------- |
| S       | A0       |
| +       | 5V      |
| -       | GND      |

The below image shows connections close-up:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/PulseSensor/connection_to_arduino.jpg)
