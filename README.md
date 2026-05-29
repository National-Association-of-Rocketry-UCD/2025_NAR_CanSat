# 2025_NAR_CanSat_Payload
KiCAD quickstart documentation: https://docs.google.com/document/d/1Df6GEhM4DZDB1AcLu7g11JGGqkqmJPZqR1j5-N6t-EY/edit?usp=sharing

PCB and schematic files can be accesed by downloading ``KiCAD_Camsat_PCB`` as a zip file and then opening the KiCAD project file.

## Design Summary
This PCB is designed as a compact CanSat flight computer and data logging system. It uses an ESP32 microcontroller to collect and store flight data from onboard sensors during launch and recovery.

### Design Features
- ESP32 microcontroller 
- 9V battery input with voltage regulation
- 5V and 3.3V power rails
- USB-to-UART programming and debugging
- BMP280 pressure sensor for altitude, pressure and temperature data
- ISM330DHCX IMU for acceleration, magnetometer and gyroscope data
- DHT11 sensor for temperature and humidity data
- microSD card interface for  data logging
- power and debug LEDs



### Prototype Assembly instructions 
microsd pin orientation: 
-top view with pins pointing towards person and L to R- 
GND, VCC, MISO, MOSI, Sck, cs

9dof board
black wire - GND
Red - 3.3v 
blue- SDA
Yellow - SCL
order: BlaRBY

humidity - 
L to R with pins facing south
-GND, VCC, Signal
