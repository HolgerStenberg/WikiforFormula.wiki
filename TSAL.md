# Introduction
Tractive System Active Lights (TSAL) is a system that is mandatory for the EV-class. The purpose of this system is to provide the car with a light indication of the Tractive System's (TS) state. When the battery is fully disconnected from the vehicle for instance, there's no risk of the vehicle accelerating or for any individual to receive en electrical shock - hence the car is safe. It is TSAL's job to give a clear visual representation of that. It is also designed to detect when there's an error in the system. All this is done by collecting voltages from various places in the car's Tractive system, monitor isolation relays and evaluate these signals with a logic gate structure.<br>

*As of 2019, the colors of the various states are the following:*<br>
**GREEN continuously emitting** - Car is safe.<br>
**RED flashing** - TS is active.<br>
**No light** - System malfunctioning.<br>
# Rules
For FSG 2020, TSAL must comply with the the rules in **EV4.10**<br>
From an electrical design point of view, the important rules are:<br>
EV 4.10.2, EV 4.10.3, EV 4.10.5, EV 4.10.8 and EV 4.10.10-14

# TSAL Systems that have been developed

## TSAL 1.0
TSAL 1.0 is the first tsal design that was being made during the time this wiki system got developed. The system will be used in DEV16 and EV17.  

**System goals:**  
- Design will be simplified compared to past designs
- Redundancy superior to the past designs.
- High priority isolation between HV and LV

**Challenges:**
- Cable fault detection  
- low consumption
- HV/LV separation

### System Architecture overview:
The TSAL system is split into 3 components, the light module TSAL Lights 1.0, the main TSAL board TSAL main 1.0 and the HV guard 1.0. A picture displaying the architecture can be found below. The split of this board is done because of the systems' various dependencies.  
Since TSAL is a **safety critical system**, and therefore has to be "bullet proof", circuitry connection safety have been incorporated into the design. It uses the connection RX/TX protocol 1.0 for that reason.

### System placement: 
**Pics of cad/diagrams are inserted here**

### System schematics:
**Pics of Ecad/diagrams are inserted here**

### Mechanical data:
**Dimensions:**  
**Board design:**

### List of subsystems used:
**TSAL lights 1.0**  
**TSAL main 1.0**   
**HV Guard 1.0**  
**RX/TX Connection protocol 1.0**

### System testing procedure: 

### Change/event log: 

### Problems with suggested solutions: 

### Future design proposals:


  
