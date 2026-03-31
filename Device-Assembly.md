## Items needed

- 3D printed parts
- Soldered PCB
- Stepper motor
- Fan
- Self-healing injection ports
- M2.5 Screws
- male T-plug
- ESP32 microcontroller
- Stepstick
- DRV8874
- Pneumatic connectors (Elbow, straight)

## Tools needed
- Screw driver
- Hex wrench (2.5mm)
- Scissors

## Instructions

### 3D Print

1. Screw the pneumatic male elbow push-to-connect fitting & pneumatic male straight push-to-connect fitting into the chamber housing. 

<div align="center">
<img alt="spinner_with_sponges" src="https://github.com/gobos12/WhirlyBird-Toolkit/blob/main/docs/img/spinner_with_pipes.jpg" width=400px>
</div>

2. Insert the stepper motor into the hole on the bottom of the chamber housing, such that the chamber housing is sitting on top of the stepper motor. Use the M3x8 screws to secure the stepper motor to the chamber housing.

<div align="center">
<img alt="spinner_with_sponges" src="https://github.com/gobos12/WhirlyBird-Toolkit/blob/main/docs/img/spinner_with_stepper.jpg" width=400px>
</div>

3. Slide the spinner onto the stepper motor. A screw hole is located in one of the four compartments of the spinner to secure the spinner to the stepper motor. Use a M3x6mm screw and tighten it to the spinner to ensure it moves with the stepper motor. 

4. For the spinner's top, insert the self-healing injection ports into the four larger holes so they lay flush. Before securing the lid to the spinner, place sponges in three of the four compartments. We leave one compartment empty to act as the clean air channel for filtering out odorants. More detailed instructions are in the [Odorants](url) section below.

5. Slide the stepper motor into the main housing such that the 90 degree push-to-connect fitting is outside the housing, and the straight connector is inside. Make sure the wiring for the stepper motor is accessible inside the housing. 

### Odorants

To hold the odorants in the whirly bird, cut up a sponge so that it fits in the provided inserts in each compartment. The sponge should occupy the inner corners of the compartments, directly beneath the self-healing injection ports. 

<div align="center">
<img alt="spinner_with_sponges" src="https://github.com/gobos12/WhirlyBird-Toolkit/blob/main/docs/img/spinner_with_sponges.jpg" width=400px>
<img alt="spinner_with_lid" src="https://github.com/gobos12/WhirlyBird-Toolkit/blob/main/docs/img/spinner_with_lid.jpg" width=400px>
</div>

### Component Placement

The funnel insert can be pushed into the inner push-to-connect fitting. Before inserting the fan into the funnel, the 3.7V LiPo battery with the [connected toggle switch](https://github.com/gobos12/WhirlyBird-Toolkit/wiki/Soldering#lipo-battery) should be inserted into the hole on the opposite side of the funnel, as shown in the images below. Once secured, the fan and 11.1V battery can be placed inside the housing. 



From here, insert wires from stepper motor, fan, and T-plug connector into appropriate screw terminals on the PCB. Wires must line up with pins:
- 1A/1B/2B/2A from motor driver must match the correct wires on the stepper motor
- Red to power & Black to ground for T-plug
- Black to OUT1 & Red to OUT2 for the fan

Once connected, the PCB and wires can be tucked into the housing. The final assembly should look like this: 
<div align="center">
<img alt="spinner_with_lid" src="https://github.com/user-attachments/assets/e1e5e537-9824-4b77-88c7-14dc020ee0f5" width=400px>
</div>