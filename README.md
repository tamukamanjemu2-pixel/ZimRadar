# ZimRadar
**Low-cost rotating ultrasonic radar** for real-time short-range obstacle awareness. Designed and built for Zimbabwe’s harsh realities — affordable, dust-resistant, easy to repair with locally available parts, and practical for daily use on kombis, delivery bikes, and smallholder farms.

## 1. Problem Definition (Zimbabwe Context)
Every day, thousands of kombis weave through congested streets in Harare, Bulawayo, and Mutare, while delivery motorbikes dodge potholes and pedestrians on narrow roads. Smallholder farmers reverse tractors and ox-carts near homesteads, livestock, playing children, and hidden obstacles on dusty rural paths. Poor rear and side visibility, combined with heavy loads and chaotic environments, leads to frequent low-speed collisions, injuries, and vehicle damage.

High-end automotive radars, cameras, or parking sensors are far too expensive, require foreign currency, attract heavy import duties, and are nearly impossible to repair when they fail due to dust, heat, or vibration. Most operators are left operating completely “blind” during critical manoeuvres like reversing, parking at ranks, or navigating tight farm spaces.

**ZimRadar** offers an innovative, ultra-affordable solution: a sub-US$40 mechanical-scanning ultrasonic radar that sweeps like a real radar system and creates a live 2D visual map of nearby obstacles. It gives drivers and farmers spatial awareness — showing not just *that* something is close, but *where* it is — using simple, robust, locally serviceable components. This bridges the gap between no assistance and unaffordable high-tech safety systems.

## 2. Research Objectives
1. Validate whether a single HC-SR04 ultrasonic sensor mounted on a rotating servo can reliably generate usable polar distance readings across 15–165° within a practical 0–40 cm short-range zone.
2. Evaluate accuracy, blind zones, repeatability, and robustness under real Zimbabwean conditions (20–35°C, moderate to high dust, vibration from rough roads, and variable power sources).
3. Document a fully reproducible build using parts commonly stocked by local electronics vendors to empower mechanics, students, and makers to build and maintain their own units.

## 3. System Overview
- **Sensor head**: HC-SR04 ultrasonic module mounted on an SG90 servo that performs continuous sweeps (15° → 165° and back), mimicking professional radar behaviour at extremely low cost.
- **Controller**: Arduino Uno (clones work perfectly); triggers pulses, measures echoes, and streams structured data over Serial.
- **Visualization**: Processing sketch renders an intuitive radar-style display (PPI) with sweeping line, concentric range rings, and clear color-coded obstacle markers — easy to read even on basic laptops used in the field.
- **Power**: Standard 5 V USB from a laptop or power bank. Vehicle/farm-ready using a simple 12 V → 5 V buck converter (common in Zimbabwe’s car audio and solar setups).

**Innovation highlight**: Instead of simple beeps or single-point sensors, this mechanical scan delivers a real-time angular “awareness map,” helping users understand obstacle position and movement in chaotic, low-visibility environments.

## 4. Bill of Materials (Harare-friendly)
- Arduino Uno R3 clone
- HC-SR04 ultrasonic sensor
- SG90 micro servo
- Breadboard + jumper wires
- Optional: 1 kΩ + 2 kΩ resistors for voltage divider
- USB A–B cable + basic mounting materials (foam, cardboard, or zip ties)
- **Estimated total cost**: Under US$40 when sourced locally.

## 5. Wiring
- HC-SR04: VCC → 5 V, GND → GND, TRIG → D10, ECHO → D11
- SG90: Signal → D12, VCC → 5 V, GND → GND
- Keep all grounds common.

## 6. Firmware (Arduino Code)
**File**: `ZimRadar_Arduino.ino`

- Bidirectional sweep with sufficient dwell time for stable readings.
- Distance calculated using `duration * 0.034 / 2` (cm).
- Simple serial output protocol: `angle,distance.` (e.g., `57,23.`)

## 7. Visualization (Processing)
**File**: `ZimRadar_Processing.pde`

- 1200×700 radar display (adjustable).
- Set correct serial port for your Arduino.
- Classic sweeping line, range arcs, angle ticks, and red markers for detected obstacles.
- Automatically clamps to 40 cm range with “Out of Range” feedback.

## 8. Data Format
Each frame: `angle,distance.` (angle in degrees [15–165], distance in whole cm).  
Easy to log to CSV using any serial terminal.

## 9. Experimental Method (Recommended)
1. Indoor baseline (25°C): Test flat targets at 10, 20, 30, 40 cm over multiple sweeps. Calculate mean error and standard deviation.
2. Outdoor/dusty test: Simulate rural or urban conditions with light dust or crosswind; record missed detections.
3. Angular resolution: Place two objects 10 cm apart at 30 cm range to find minimum distinguishable separation.
4. Real-world simulation: Mount on a bike or small cart and test reversing near walls, people, or livestock.

## 10. Results (To be completed after testing)
- Accuracy at 10/20/30/40 cm: ___ cm error (mean ± SD)
- Detection rate indoor vs. outdoor/dusty: ___ / ___
- Minimum resolvable angular separation: ___ degrees
- Qualitative feedback from simulated kombi/farm use

## 11. Limitations
- Effective range limited to ~40 cm in this prototype (suitable for close manoeuvring).
- Performance drops in strong wind, heavy rain, or on soft/angled surfaces (e.g., clothing or foliage).
- Servo has mechanical wear over time (but very cheap to replace locally).
- No temperature compensation yet.

## 12. Future Work
- Add a low-cost temperature sensor (DHT22 or DS18B20) for automatic distance correction.
- Develop a mobile-friendly web version (p5.js) or Android app for phone mounting in vehicles.
- Add SD card logging and median filtering for noisy dusty environments.
- Integrate simple audio or LED alerts for hands-free use.
- Explore multi-sensor or longer-range configurations for better vehicle coverage.

## 13. Build and Run Instructions
1. Upload `ZimRadar_Arduino.ino` to the Arduino Uno.
2. Open `ZimRadar_Processing.pde` in Processing IDE, update the serial port, and run the sketch.
3. Place objects within 40 cm and observe the live radar sweep.

## 14. Deployment Notes for Zimbabwe
- All major components are readily available from electronics shops in Harare CBD, Bulawayo, or Gweru.
- Clones and basic tools keep costs low and support the local repair economy.
- For kombis and bikes: Mount with vibration-damping foam and protect the sensor with a simple plastic hood against dust and rain.
- Power easily from vehicle 12 V battery via buck converter or small solar setup.
- Encourage local innovation: Share builds in maker groups, polytechnics, and WhatsApp communities.

## 15. License and Attribution
- License: MIT (see `LICENSE` file).
- **Proudly Zimbabwean** — affordable safety technology designed for our roads and farms.

---

**ZimRadar: Giving kombi drivers, bike riders, and farmers “eyes” where they need them most — because seeing what’s behind you shouldn’t be a luxury.**
