# MCU Data Logger with Memory and Clock  

A compact data logger built around the **ATmega328P**, with real-time clock (**DS1337S**) and external EEPROM (**24LC1025**). Supports **I²C, UART, and ICSP** for easy expansion and programming.  

## Features  
- ATmega328P MCU @ 16 MHz  
- DS1337S RTC with battery backup  
- Dual 24LC1025 EEPROM for extended storage  
- UART, I²C, ICSP, and GPIO headers  
- Status LEDs + decoupling capacitors  
- Two-layer PCB with mounting holes  

## Hardware  
- **MCU:** ATmega328P  
- **RTC:** DS1337S + 32.768 kHz crystal  
- **Memory:** 24LC1025 (x2)  
- **Power:** +5V input + RTC battery backup  

## PCB  
- 2-layer PCB, compact layout  
- Ground plane + decoupling caps  
- Mounting holes for enclosure  

## Images  
### Schematic  
<img width="1037" height="705" alt="Screenshot 2025-09-13 at 12 46 07 AM" src="https://github.com/user-attachments/assets/65f501f0-4862-48ae-868f-cb6ab725add2" />


### PCB Layout  
 <img width="934" height="574" alt="Screenshot 2025-09-13 at 12 47 43 AM" src="https://github.com/user-attachments/assets/9b292f47-2aff-4a0d-8311-1bed9593851e" />


### 3D Render  
<img width="960" height="568" alt="Screenshot 2025-09-13 at 12 48 09 AM" src="https://github.com/user-attachments/assets/c699d336-aa99-4166-9aad-4310077c9d31" />
