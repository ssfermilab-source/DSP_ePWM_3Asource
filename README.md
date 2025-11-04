# DSP_ePWM_3Asource
Here is I am trying to make code with F28388D unit which control ePWM of pulse source based on Fullbridge schematic.
ePWM goal parameters - 100kHz, High Resolution ePWM
Feedback - ADC measure  output current from shunt, located after 2-order LC type filter. Based on the current value followed correction of ePWM duty.
ADC - insulated type connected to SPI interface of DSP
external control coming from Ethernet MAC of wich located on microcontroller F2838x

