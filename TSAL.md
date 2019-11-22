# Introduction
Tractive System Active Lights (TSAL) is a system that is mandatory for the EV-class. The purpose of this system is to provide the car with a light indication of the electrical HV state. It is designed to detect when the desired state differs from the actual state(or if something else is wrong), when the car is "active" and when the car is safe to touch. This is done by collecting voltage values from various places in the car's Tractive system architecture and evaluate these signals with a logic gate structure.  

*As of 2019, the colors of the various states are the following:*    
**GREEN continuously emitting** - Car is safe to touch.   
**RED flashing** - Car is desired to, and is active.  
**No light** - System failure, proceed action.  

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


  
