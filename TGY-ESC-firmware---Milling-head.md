# What is this?
It is about the firmware that goes on a milling head to control the motor using a servo input

# Firmware

FABtotum published the firmware used in the head for milling here:
https://github.com/Opentotum/FAB-ESC

The firmware does not include any history of development, but it is based on this one:
https://github.com/sim-/tgy

I wanted to see the changes, so I compared the content of the files and managed to get to the common ancestor where development diverged. I created a branch in a fork of the tgy project in the Opentotum repository:

https://github.com/Opentotum/tgy/tree/common-ancestor

Then, I applied the changes by FABtotum to the common-ancestor and created another branch:

https://github.com/Opentotum/tgy/tree/fab-esc

This branch contains the same content of the FABtotum FAB-ESC repository, but including all the development history of tgy.

Finally, as an exercise, I updated the firmware with all the development going on on tgy from 2014 to today and created this branch:

https://github.com/Opentotum/tgy/tree/fab_esc_updated_to_30_04_2017

This should have all the development of tgy and on top all the changes from FABtotum (except commenting out the headers instead of using define). I can say that avra compiles it. I have not tested it.

# Why do I need this?

I am not sure to whom this may serve useful. Maybe to FABtotum themselves, as there might have been improvements in tgy that could improve the milling function of the FAB. Maybe if somebody else decides to make a milling head…