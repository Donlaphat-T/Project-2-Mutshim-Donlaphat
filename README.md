# Project-2-Mutshim-Donlaphat

### Team:
1. Donlaphat Trakarnpol
2. Majimah Tienchai
##  Project design
This project uses a NE555 timer powered by a 5 V supply to make an LED blink repeatedly. The timer is configured in astable mode, which means it switches continuously between HIGH and LOW without needing a separate trigger. A capacitor charges and discharges through resistors. When its voltage crosses the timer’s internal thresholds—about one-third and two-thirds of the supply voltage—the NE555 changes its output state. The output at pin 3 turns the LED on and off, while a series resistor limits the LED current. The resistor and capacitor values set how quickly it blinks.

<img width="1208" height="550" alt="image" src="https://github.com/user-attachments/assets/7a3e6108-6c90-4c75-ba82-5bcc929aae76" />

<p align="center"><em>Figure 1. NE555 LED blinker circuit.</em></p>

## Build and Test record
https://github.com/user-attachments/assets/c75b2662-38b6-455f-b3a8-4405e1716710

## BOM
- 3x PCB Fabrication 685 Baht
- NE555:
https://www.ti.com/lit/ds/symlink/ne555.pdf
- Resistors: 1kΩ , 10kΩ , 330Ω 
- Capacitors: 47μF, 10nF , 100nF
- Red LED
  
*Note: The resistors and capacitors values can be changed but the blinking speed with vary.*
## Evidence , faults, and contributions
### Contributions:
Majimah:
- PCB design.
- PCB fabrication and assembly.
- Circuit calculations and assigning footprints.
Donlaphat:
- Schematic design and making block diagram.
- Troubleshooting and documentation.
- PCB assembly.


### Evidences and faults:
<img width="1080" height="608" alt="image" src="https://github.com/user-attachments/assets/c77f153b-a630-4e8e-b1d7-b950fe8bb86b" />
<p align="center"><em>Figure 2. Junction for supply being blocked by capacitors.</em></p>
<img width="1000" height="683" alt="image" src="https://github.com/user-attachments/assets/bb8586d4-03f7-41be-8cfa-6be78973dd17" />
<p align="center"><em>Figure 3. Fixed junction rotation.</em></p>
<img width="1000" height="772" alt="image" src="https://github.com/user-attachments/assets/561400c7-fa77-47d1-927f-273d4a8644ae" />
<p align="center"><em>Figure 4. Voltage and current measurement.</em></p>
