# Introduction
This page serves to house the information regarding what each pin on the main datalogger controls on the circuit board. Each section has a table which corresponds a pin to a function, as well as showing what that functional component is designated from the CAD schematic. This reference should serve to inform software developers on each pin's function. Hence, in the event of an update to the PCBv4 involving different GPIO pins, this reference should update first, and all software shall follow.

# Reference
## Solenoid Pins
To control the flow of water or air through the pipeline or the collection chamber (respectively), we must control the valves. The PCBv4 is wired to take two signals to a MOSFET: open and close. The open and close pins correspond to particular polarity which the MOSFET controls. The polarity of the signal to the valve is what opens and closes it.

The software must provide an impulse of around 30 milliseconds of voltage for the open and close pins. The risk of having the open and close pins on at the entire time is that it may produce unnecessary heat which can burn circuitry.

| Pin | Function | CAD Code |
|----|----------|----------|
| A1 | Close SV1 | PB08 |
| D5 | Open SV1 | PA15 |
| A2 | Close SV2 | PB09 |
| D6 | Open SV2 | PA20 |
| A3 | Close LV1 | PB04 |
| D9 | Open LV1 | PA07 |

## Digital Pressure/Temperature Sensor (DPT) I2C Clock Switching

### DPT GPIO
| GPIO | Bit | 
|----|-------|
| 12 | bit0 |
| 11 | bit1 |
| 10 | bit2 |

### GPIO Combinations
There are 5 DPTs in the entire experiment. One in the collection chamber, and two each in two propellant tanks. These DPTs share the same I2C addresses, which means we cannot read from all of them at the same time. Instead of using an I2C address shifter, which is typical for these sensors, we switch the clock line by using the GPIO combinations above. 

| DPT1 | DPT2 | DPT3 | DPT4 | DPT5 |
|------|------|------|------|------|
| 100  | 011  | 000  | 001  | 010  |

## FTE
Once we reach the beginning of our zero-gravity coast phase, we must tell the datalogger controlling FTE to begin its experiment (start the thruster, control the D'Arsonval, calibrate voltage to force, etc.) From the main PME datalogger, we must use the following pin.

| FTE Signal GPIO |
|:----------:|
|     13     |

## I²C Addresses
Each sensor occupies an I²C Address on the Arduino's I²C Address bus. The I²C addresses of the sensors used in the FEMTA Experiment are tabulated below.
| Sensor | Address |
|--------|---------|
| DPT    |  0x76   |
| HSCM   |  0x28   |
| PVC4   |  0x50   |
| Flow   |  0x08   |