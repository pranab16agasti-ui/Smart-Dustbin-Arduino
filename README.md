# 🗑️ Smart Dustbin with Automated Lid Control

An IoT-based automation project that simulates a touchless, smart dustbin using an Arduino Uno. The system utilizes an ultrasonic sensor to detect approaching objects, automatically opens the bin lid using a servo motor, and displays the real-time status on a 16x2 LCD screen. 

This project is fully designed and simulated on the **Wokwi** platform.

---

## 🛠️ Components & Hardware Architecture

The circuit relies on a standard microcontroller architecture interfacing with timing-sensitive peripherals:

* **Microcontroller:** Arduino Uno R3
* **Sensor:** HC-SR04 Ultrasonic Distance Sensor (for distance measurement via pulse timing)
* **Actuator:** TowerPro SG90 Servo Motor (for physical lid actuation)
* **Display:** 16x2 Liquid Crystal Display (parallel interface configuration)

### Pin Mapping Configuration

| Component | Component Pin | Arduino Pin | Description |
| :--- | :--- | :--- | :--- |
| **HC-SR04** | Trig | `Pin 7` | Digital Output (Trigger pulse) |
| **HC-SR04** | Echo | `Pin 6` | Digital Input (Echo time measurement) |
| **Servo Motor**| PWM/Signal | `Pin 10` | Servo Control Signal |
| **LCD 16x2** | RS, E, D4, D5, D6, D7 | `12, 11, 5, 4, 3, 2` | Parallel Data & Control Lines |

---

## 🔬 Mathematical Logic & Working Principle

The system continuously loops through a distance calculation cycle. The HC-SR04 sensor operates by emitting an ultrasonic burst and measuring the time it takes for the echo to return.

### Distance Formula

The distance is computed using the speed of sound ($0.0343 \text{ cm/}\mu\text{s}$) and the round-trip duration measured by the `pulseIn()` function:

$$\text{Distance} = \frac{\text{Duration} \times 0.0343}{2}$$

### Firmware Control Flow

1.  **Triggering:** The microcontroller pulls the `trig` pin `HIGH` for $10\mu\text{s}$ to send an ultrasonic pulse wave.
2.  **Timing:** The `echo` pin listens for the return wave, capturing the duration in microseconds.
3.  **Threshold Detection:** * If an object/hand is detected within a **$100\text{ cm}$ threshold**, the LCD clears to print `"open"`, and the Servo sweeps to **$90^\circ$** to open the lid.
    * If the distance exceeds **$100\text{ cm}$**, the LCD updates to `"closed"`, and the Servo returns to **$0^\circ$**, keeping the lid shut.
4.  **Sampling Rate:** The loop executes every $500\text{ ms}$ to ensure stable reading transitions without overloading the microcontroller.

---

## 💻 Firmware Implementation (`smart_dustbin.ino`)

The source code utilizes the native `<LiquidCrystal.h>` and `<Servo.h>` libraries to manage peripheral registers efficiently. 

* **Baud Rate:** `9600` (for serial monitoring and hardware debugging)
* **Threshold Parameter:** `< 100 cm`

---

## 🚀 How to Run the Simulation

1. Copy the source code file `smart_dustbin.ino` from this repository.
2. Head over to [Wokwi Simulation Platform](https://wokwi.com/).
3. Create a new **Arduino Uno** project.
4. Replace the default code in the editor with this project's code.
5. Wire the components according to the **Pin Mapping Configuration** table above.
6. Hit the **Start Simulation** button. Click on the HC-SR04 sensor during simulation to manually adjust the distance slider and watch the servo and LCD react!
