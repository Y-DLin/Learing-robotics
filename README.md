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

### (2) control 3 LED (2026/11/14)
https://github.com/user-attachments/assets/2adfede1-618a-4a66-a243-cb7ed3d9e1c7


* **Overview:** Let red LED blink 5 times, yellow for 10 times ,and blue for 15 times.
* **What I learned:**
  1. Placing the loops inside `setup()` makes the sequence run only once.
  2. **Hardware Debugging:**Observe the Built-in LED (Pin 13) and recognizing the Arduino bootloader's initial startup blinks.  
  3. `for(Initialization,Condition,Increment) `
* **Note:** My circuit didn't work on the first try. To troubleshoot, I observed the onboard LED (Pin 13) to verify that the code was running properly, and then tested each external LED individually. I eventually found out it was a wiring mistake caused by my `unfamiliarity with breadboard connections`, which helped me better understand how breadboard rows and power rails work.
* **Key Vocabulary & Concepts**

  #### Hardware & Circuit
  * **Breadboard:** A solderless board used for building temporary circuits.
  * **Common Ground (GND):** The shared negative reference point for all components in a circuit.
  * **Polarity (Anode / Cathode):** The positive (long leg) and negative (short leg) direction of an LED.
  * **Current-limiting Resistor:** A resistor used to protect the LED from excessive current.
  * **Onboard / Built-in LED:** The small LED integrated onto the Arduino board, linked to Pin 13.

  #### Coding & Debugging
  * **Initialization / Condition / Increment:** The three control parameters inside a `for()` loop.
  * **Sequential Execution:** Running instructions one after another in order.
  * **Troubleshooting:** A systematic process to find and fix problems.
  * **Isolate the Issue:** Separating software bugs from hardware wiring mistakes during testing.
  * **Bootloader:** The built-in startup program that makes the onboard LED blink briefly upon reset.

