# EMGauntlet

Based on project at https://hackaday.io/project/8823-super-simple-muscle-emg-sensor/details

Muscles create many action potentials during a movement, like moving your arm or closing your hands. This creates a measurable signal, which shows an increase in signal due to different fingers moving. (Hackaday)

This project extends the Hackaday project to wirelessly communicate the EMG signals to another device.

### Known Issues

The device has no filtering to handle 60Hz signal, other than relying on CMRR. For this reason, a proper electrode contact is necessary (gel electrodes recommended). A future revision will incorporate a driven right leg circuit. 

Proper contact is critical. Recommended to use a wristband with cylindrical electrodes that push into the skin for maximum contact reliability. (To be implemented)

# Firmware

Just used the analog read program built into Arduino IDE to collect data

![Data gif](https://github.com/Omegon0/emg/blob/main/emg.gif?raw=true)
![Schematic](https://github.com/Omegon0/emg/blob/main/schematic.jpg?raw=true)
![PCB](https://github.com/Omegon0/emg/blob/main/pcb.jpg?raw=true)
![render1](https://github.com/Omegon0/emg/blob/main/render1.jpg?raw=true)
![render2](https://github.com/Omegon0/emg/blob/main/render2.jpg?raw=true)

# CAD

This depends HEAVILY on the person and its strongly recommended to use photogrammetry to figure it out properly. Also the electrode placement will vary from person to person. Included anyway!  
