# Sensors-actuators-cheatsheet
[sensors_and_actuators_15_minute_master_cram_sheet.md](https://github.com/user-attachments/files/36989536/sensors_and_actuators_15_minute_master_cram_sheet.md)
# 15-Minute Master Cram Sheet -- Sensors & Actuators (15 Lectures)

Every lecture is summarized here with its core chain, formulas, comparisons, and ready-to-write exam points. Technical terminology is kept as is, and explanations use simple (B1) English.

---

### L1. Sensors & Actuators: Purpose, Structure, Principles, Areas
* **Sensor:** Detects a physical or chemical change and turns it into an electrical signal (`Physical quantity -> Sensor -> Electrical signal -> Controller`).
* **Actuator:** Takes a control signal from the controller and turns it into physical motion, force, or heat (`Control signal -> Actuator -> Motion / force / heat`).
* **6 Steps:** Measure -> Condition -> Analyse -> Decide -> Command -> Act.
* **Transducer:** Changes one form of energy or information into another; a sensor is a special transducer (`Sensing element -> Converter -> Transmitter -> ADC -> Controller`).
* **Classification:**
  * By measured quantity: temperature, pressure, position, distance, light.
  * By output signal: analog ($0\text{--}5\text{ V}$, $0\text{--}10\text{ V}$); digital ($0/1$, $\text{I}^2\text{C}$, $\text{SPI}$, $\text{UART}$).
  * By contact: contact vs non-contact.
* **Ready Exam Text:** In an automatic door, a motion sensor detects a person, the PLC decides, and a motor opens the door. In a fan example, when $T > 30^\circ\text{C}$, the motor turns ON.

### L2. Classification & Key Metrological Parameters
* **Main Criteria:** Measured quantity (mechanical, thermal, optical, electrical, magnetic), operating principle, output signal, energy source, contact type, measurement method, and application.
* **Formulas:**
  * Range: $D = \text{max} - \text{min}$ (example: $-40$ to $+125^\circ\text{C} \rightarrow 165^\circ\text{C}$).
  * Sensitivity: $S = \frac{\Delta Y}{\Delta X}$ (example: $\frac{5\text{ V}}{100^\circ\text{C}} = 0.05\text{ V/}^\circ\text{C}$).
  * Absolute and Relative Error: $\Delta X = X_m - X_r$, $\delta = \frac{|\Delta X|}{X_r} \times 100\%$.
  * Resolution: $\frac{360^\circ}{1000\text{ PPR}} = 0.36^\circ$.
* **Key Parameters:** Accuracy, repeatability (similar results under the same conditions), linearity ($Y = aX + b$), hysteresis (different output going up vs down), response time, bandwidth, drift, calibration (comparing with reference) vs adjustment (fixing the instrument).
* **Ready Exam Text:** The sensor closes the loop in an automatic system (feedback). When selecting a sensor, we check not only its name, but also its range, environment, accuracy, and drift.

### L3. Measurement Systems, Signals, PLC I/O, Smart Sensors
* **Analog vs Digital:** Analog is continuous ($0\text{--}5\text{ V}$, needs an ADC). Digital is discrete (generally higher noise immunity; $\text{I}^2\text{C}$, $\text{SPI}$, $\text{UART}$, $\text{1-Wire}$).
* **ADC / DAC:** An $n$-bit ADC has $2^n$ levels (10-bit = 1024; at $5\text{ V}$, $\Delta V \approx 4.88\text{ mV}$).
* **4--20 mA (Live Zero):** $X = X_{\min} + \frac{I - 4}{16} \cdot (X_{\max} - X_{\min})$. A reading of $0\text{ mA}$ shows a broken cable or power fault.
* **PLC I/O:** `DI` (buttons, sensors), `DO` (relays, solenoids, contactors), `AI` ($0\text{--}10\text{ V}$ or $4\text{--}20\text{ mA}$), `AO` (VFDs, proportional valves).
* **3-Wire Connection:** Brown = $+24\text{ V}$, Blue = $0\text{ V}$, Black = `OUT`.
  * **PNP (sourcing):** Gives $+24\text{ V}$ when active.
  * **NPN (sinking):** Pulls output to $0\text{ V}$ when active.
* **DO Types:** Relay (AC/DC, slow), Transistor (DC/PWM, fast), Triac (AC only).
* **Smart Sensors & Network:** `Sensor -> Transmitter -> PLC -> SCADA / HMI`.

### L4. Resistive, Potentiometric, Strain Sensors, Bridges, Load Cells
* **Core Formula:** $R = \rho \cdot \frac{L}{A}$. Voltage divider: $V_{\text{out}} = V_{cc} \cdot \frac{R_2}{R_1 + R_2}$.
* **Potentiometer:** 3-terminal variable resistor with a moving wiper (`1: Vcc`, `3: GND`, `2: Vout`). Simple and cheap, but has mechanical wear.
* **Strain Gauge:** $\varepsilon = \frac{\Delta L}{L}$, $\text{GF} = \frac{\Delta R / R}{\varepsilon}$, $\Delta R = R \cdot \text{GF} \cdot \varepsilon$. Output is very small ($\le 10\text{ mV}$).
* **Wheatstone Bridge:** Converts small $\Delta R$ into a voltage difference. Balance condition: $\frac{R_1}{R_x} = \frac{R_3}{R_2}$.
* **Load Cell:** `Weight -> Deformation -> Strain gauge -> Wheatstone bridge -> Amplifier/ADC -> Controller`.

### L5. Temperature Sensors
* **NTC / PTC Thermistors:** In NTC, $T\uparrow \rightarrow R\downarrow$ (non-linear, Beta model; home appliances, HVAC). In PTC, $T\uparrow \rightarrow R\uparrow$ (overcurrent and motor protection).
* **RTD (Pt100 / Pt1000):** $R_T = R_0 (1 + \alpha T)$, $\alpha \approx 0.00385\text{ /}^\circ\text{C}$. At $100^\circ\text{C}$: Pt100 $\approx 138.5\ \Omega$, Pt1000 $\approx 1385\ \Omega$. Connections: 2-, 3-, 4-wire (4-wire is most accurate).
* **Thermocouple:** Seebeck effect (two different metals produce $\text{mV}$ signal; Type K is very common). Needs **CJC** (Cold Junction Compensation) and an amplifier.
* **Semiconductor / Digital:** Analog voltage or digital data ($\text{I}^2\text{C}$, $\text{SPI}$, $\text{1-Wire}$). In an automatic oven, if $T > 150^\circ\text{C}$, the heater turns OFF.

### L6. Optical & Photoelectric Sensors
* **LDR (Photoresistor):** More light gives lower resistance; read with a voltage divider and ADC.
* **Photodiode vs Phototransistor:** Photodiode is fast (communication, measurement). Phototransistor has internal amplification (simple object detection).
* **3 Photoelectric Modes:**
  * *Through-beam:* Separate Tx and Rx face each other (long distance, high reliability).
  * *Retro-reflective:* Tx and Rx in one housing, reflector opposite (conveyors).
  * *Diffuse:* Reads light reflected from the object itself (affected by surface and colour).
* **Optical Encoder:** Channels A and B give direction; Z is the index pulse. $\theta = \frac{N}{\text{PPR}} \times 360^\circ$. Dust, ambient light, and misalignment cause errors.

### L7. Inductive, Capacitive, Magnetic Sensors & NPN/PNP PLC
* **Inductive:** High-frequency coil creates eddy currents. Detects **only metals**; works well in dirty environments.
* **Capacitive:** Electric field changes capacitance. Detects **metals and non-metals** (plastic, glass, liquid, level).
* **Magnetic:** Reed switch (contacts close near a magnet). Hall sensor (Hall voltage; speed: $n = f \times 60$).
* **NO / NC:** Normally Open / Normally Closed. Always check `COM` and NPN/PNP compatibility with the PLC input.

### L8. Pressure, Force, Strain & 4--20 mA Transmitters
* **Formulas:** $P = \frac{F}{A}$ ($1\text{ bar} = 100\,000\text{ Pa}$). Hydrostatic pressure: $P = \rho \cdot g \cdot h$.
* **Pressure Types:** Atmospheric, Absolute ($P_{\text{abs}} = P_{\text{atm}} + P_g$), Gauge, Vacuum, Differential ($\Delta P = P_1 - P_2$).
* **Elements:** Diaphragm + strain gauge or piezoresistive (common in MEMS) -> Wheatstone bridge -> $4\text{--}20\text{ mA}$ transmitter.
* **Scaling:** $I = 4 + 16 \cdot \frac{P - P_{\min}}{P_{\max} - P_{\min}}$. Closed-loop pump station: `4--20 mA -> PLC -> VFD`.

### L9. Level & Ultrasonic/Radar Measurement
* **Level Types:** Float (simple, moving parts), Hydrostatic ($h = \frac{P}{\rho g}$), Capacitive (depends on dielectric properties), Ultrasonic ($d = \frac{v \cdot t}{2}$, $h = H - d$), Radar (EM wave).
* **Ultrasonic vs Radar:** Foam, vapour, and temperature affect ultrasonic sensors more. Radar is better in difficult industrial environments.
* **Control:** If $\text{Level} < 30\%$, $\text{PUMP ON}$ (real systems often use hysteresis or PID).

### L10. Motion, Speed, Position, Vibration & Encoders
* **Speed:** $n = \frac{f}{\text{PPR}} \times 60$ (example: $5000\text{ Hz}, 1000\text{ PPR} \rightarrow 300\text{ rpm}$).
* **Accelerometer vs Gyroscope:** Linear acceleration ($\text{m/s}^2$ or $g$) vs angular speed ($^\circ/\text{s}$ or $\text{rad/s}$). An **IMU** combines both.
* **Vibration:** Caused by unbalance, bearing faults, or misalignment. Piezoelectric accelerometer is widely used. $x_{\text{RMS}} = \frac{x_{\text{peak}}}{\sqrt{2}}$.
* **Encoder:** Incremental (pulses, position can be lost on power cut) vs Absolute (unique code, keeps position).

### L11. Flow Sensors & Liquid/Gas Flow Measurement
* **Formulas:** $Q = \frac{V}{t}$, $\dot{m} = \rho \cdot Q$, $Q = v \cdot A$ ($A = \frac{\pi D^2}{4}$). Totalizer: $V = Q \cdot t$.
* **Flowmeters:** Orifice/Venturi ($\Delta P$, $Q \propto \sqrt{\Delta P}$), Rotameter (float), Electromagnetic (Faraday law, conductive liquids), Vortex (liquid/gas/steam), Coriolis (direct mass flow), Ultrasonic (transit-time, clamp-on).
* **Control:** `Flowmeter -> 4--20 mA -> PLC -> PID -> Control valve`.

### L12. Humidity, Gas & Chemical Sensors
* **Humidity:** $\text{RH} = \frac{p_v}{p_{\text{sat}}} \times 100\%$, $\text{AH} = \frac{m_v}{V}$. Capacitive ($\text{RH}\uparrow \rightarrow C$ changes) and resistive; temperature compensation is important.
* **Gas Technologies:** MOS/MQ (resistance changes), Electrochemical ($I \propto C$), Infrared ($A = \varepsilon \cdot c \cdot l$, Beer--Lambert, $\text{CO}_2$), Catalytic (oxidation heat), Photoionization.
* **Calibration & Safety:** Use a reference gas for zero and span. Chain: `4--20 mA -> PLC -> Alarm/HMI`. Do not treat an MQ sensor as an accurate industrial gas analyser without proper calibration.

### L13. Introduction to Actuators & Electric Actuators
* **Chain:** `Process -> Sensor -> PLC -> Actuator -> Mechanism -> Process`.
* **Electric Types:** Relay (small/medium loads), Contactor (large loads/motors), Solenoid (linear motion), DC motor (PWM for speed, H-bridge for direction), AC induction motor (VFD, $n_s = \frac{120 \cdot f}{P}$).
* **PLC Interface & Protection:** Interposing relay or VFD; flyback diode, RC snubber, varistor, overload relay.

### L14. Electric Motors (DC, AC, Stepper, Servo) & Context Note
* **Document Note:** In the provided `EXAM_ANSWERS.docx`, Questions 53--56 under Topic 14 are about **pneumatic and hydraulic actuators** and point to Lecture 15. There is no separate lecture section for stepper/servo motors in that file.
* **Ready Exam Text:** If the exam asks Questions 53--56, write the pneumatic/hydraulic answer from L15. If it asks about electric motors in general, use the DC (`PWM` / `H-bridge`) and AC (`VFD`, $n_s = \frac{120 \cdot f}{P}$) points from L13.

### L15. Pneumatic, Hydraulic Actuators & Control Valves
* **Pneumatic:** `Compressor -> Air tank -> FRL -> Valve -> Cylinder`. Fast, clean, low cost; positioning accuracy is limited because air is compressible. Single-acting (spring return) vs Double-acting.
* **Hydraulic:** `Reservoir -> Pump -> Valve -> Cylinder -> Load`. Very high force ($F = P \cdot A$, $A = \frac{\pi D^2}{4}$), but oil leaks are possible.
* **Valves (`ports/positions`):** `2/2`, `3/2` (single-acting), `4/2`, `5/2` (double-acting, ports A and B). A flow control valve sets cylinder speed (meter-out is often more stable).
* **Electro-pneumatic & Proportional:** `Sensor -> PLC -> DO -> Solenoid -> 5/2 Valve -> Cylinder` (using timers and counters). A proportional valve is controlled by an analog signal (`AO`, $4\text{--}20\text{ mA}$).
