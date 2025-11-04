# DSP_ePWM_3Asource
Here is I am newcomer:first project on github, first code with C2000 core DSP.
Trying to make code with F28388D unit which control ePWM of pulse source based on Fullbridge schematic.
ePWM goal parameters - 100kHz, High Resolution ePWM.
Feedback - ADC measure  output current from shunt, located after 2-order LC type filter. Based on the current value followed correction of ePWM duty.
ADC - insulated type connected to SPI interface of DSP.
External control coming from Ethernet MAC of wich located on microcontroller F2838x
keywords: 3A, pulse bridge, insulated, shunt, ADC, Ethernet,  control, power,source, F2838x
