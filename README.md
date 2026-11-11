# Arduino practice

#### All this practice are according to [New tutorials - Paul McWhorter](https://www.youtube.com/playlist?list=PLGs0VKk2DiYw-L-RibttcvK-WBZm8WLEP)


## 1. Control the light

### (1) control Built-in LED (2026/11/11)
https://github.com/user-attachments/assets/a052e785-bdc9-4e2d-88a6-1cd7a5d16221

* **Overview:** Use Arduino's built-in LED (Pin 13) to blink every 1 second.
* **What I learned:**
  1. `digitalWrite(pin, value)`: Turns a digital pin ON (`HIGH`) or OFF (`LOW`).
  2. `delay(ms)`: Pauses the program for a set time in milliseconds (`1000 ms = 1 second`).
* **Note:** Tutorial 1 started by controlling built-in LED and teaching the basic knowledge about Arduino.The assignment for this tutorial is to test how fast an LED must blink before the human eye can no longer perceive the flickering.In my test, `delay(10)` is too fast to tell the difference due to persistence of vision.

#### Code
```cpp
void setup() {
  pinMode(13, OUTPUT);
}

void loop() {
  digitalWrite(13, HIGH);  // turn on pin13
  delay(1000);                      //  wait for a second
  digitalWrite(13, LOW);   // turn off pin13
  delay(1000);                      // wait for a second
}

```


