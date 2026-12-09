# AUTOMATIC MOTION-ACTIVATED SECURITY SYSTEM USING PIR SENSOR

## AIM

To interface a PIR (Passive Infrared) sensor with the Arduino Uno R3 and detect human motion. The built-in LED connected to digital pin 13 is programmed to turn ON when motion is detected and turn OFF when no motion is detected.

## COMPONENTS REQUIRED

### Hardware

- Arduino Uno R3
- PIR (Passive Infrared) sensor
- Built-in LED (Arduino pin 13)
- 220-ohm resistor (for optional external LED)
- Breadboard
- Jumper wires
- USB cable

### Software

- Arduino IDE or Tinkercad Circuits
- Arduino C/C++ programming environment
- Computer or laptop

## PROCEDURE

1. Open Tinkercad Circuits (https://www.tinkercad.com) or Arduino IDE.
2. Log in to Tinkercad and navigate to the Circuits section.
3. Select **Create New Circuit** to open a new simulation workspace.
4. Place the Arduino Uno R3 board in the workspace.
5. Add a PIR sensor from the components panel.
6. Connect the VCC pin of the PIR sensor to the 5V pin of the Arduino.
7. Connect the GND pin of the PIR sensor to the GND pin of the Arduino.
8. Connect the OUT pin of the PIR sensor to digital pin 2 of the Arduino.
9. Open the Code Editor and select **Text** mode.
10. Write the Arduino program to monitor the PIR sensor output.
11. Configure digital pin 13 as an output to control the built-in LED.
12. Upload the program to the Arduino or start the Tinkercad simulation.
13. Allow the PIR sensor to complete its initial stabilization period.
14. Move the virtual motion object within the detection range of the PIR sensor.
15. Observe the built-in LED turning ON when motion is detected.
16. Verify that the LED turns OFF when the sensor output returns to LOW.
17. Stop the simulation and save the circuit.

## CONNECTION DETAILS

### PIR Sensor to Arduino Uno R3

| PIR Sensor Pin | Arduino Uno Pin |
|---|---|
| VCC | 5V |
| GND | GND |
| OUT | Digital Pin 2 |

### Built-in LED Connection

| Arduino Pin | Function |
|---|---|
| Digital Pin 13 | Built-in LED control |

**Note:** The Arduino Uno R3 has an onboard LED connected to digital pin 13. Therefore, an external LED and 220-ohm resistor are not required for this experiment.

## PROGRAM

### Arduino Code

```cpp
#define PIR_PIN 2
#define LED_PIN 13

int motionState = LOW;

void setup()
{
    pinMode(PIR_PIN, INPUT);

    pinMode(LED_PIN, OUTPUT);

    digitalWrite(LED_PIN, LOW);

    Serial.begin(9600);
}

void loop()
{
    motionState = digitalRead(PIR_PIN);

    if (motionState == HIGH)
    {
        digitalWrite(LED_PIN, HIGH);
        Serial.println("Motion Detected!");
    }
    else
    {

        digitalWrite(LED_PIN, LOW);
        Serial.println("No Motion");
    }

    delay(200);
}
```
### Tinkercad Code
<img width="313" height="217" alt="image" src="https://github.com/user-attachments/assets/a5e783bf-312f-41c1-bde6-0267afd4e37f" />

## WORKING PRINCIPLE

1. The PIR sensor detects changes in infrared radiation emitted by warm objects such as the human body.
2. The Fresnel lens focuses the infrared radiation onto the pyroelectric sensing elements inside the sensor.
3. When a person moves within the detection range, the infrared radiation pattern changes.
4. The PIR sensor generates a HIGH signal at its OUT pin when motion is detected.
5. The Arduino Uno continuously reads the sensor output through digital pin 2.
6. When the input becomes HIGH, the Arduino switches ON the built-in LED connected to pin 13.
7. When the input becomes LOW, the Arduino switches OFF the LED.
8. This process repeats continuously to provide automatic motion detection.

**Note:** PIR sensors detect changes in infrared radiation rather than directly identifying people or objects. The sensor may require an initial warm-up or stabilization period after power-up. Its output can also remain HIGH briefly after motion detection, depending on its delay setting.

## OUTPUT
### Hardware Output
<img width="1600" height="897" alt="PIR" src="https://github.com/user-attachments/assets/746927d1-bc6e-4850-9045-5b96569a9923" />


### Software Output
<img width="1253" height="792" alt="image" src="https://github.com/user-attachments/assets/5f948eab-fb7b-44fe-9455-52684b4d1777" />

Tinkercad Design Output: 

https://www.tinkercad.com/things/fTwwYQjzbZP-pir-motion-sensor-212224060115/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard%2Fdesigns%2Fall&sharecode=ejsBQ8Yo6wAkiIA02fIOyKvHwMxUwzcJz5n4Podjjwo

## RESULT

The PIR sensor was successfully interfaced with the Arduino Uno R3. Motion was detected using infrared radiation changes, and the built-in LED was automatically switched ON when motion was detected and OFF when no motion was detected. Thus, the automatic motion-activated security system was successfully implemented.
