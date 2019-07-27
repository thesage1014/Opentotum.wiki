# Objective

This guide is focused to bypass the spring loaded connectors (aka pogo pins) on the heated bed v1 PCB, after this mod swapping between heated bed and milling bed isn't very fast but printing at high bed temp it's much more reliable compared with the bed with spring loaded contacts, if the heating started in a cold room it's very fast, no more sparks :)

# Disclaimer
The electrical currents on play are high, CAUTION!!! The author of the article on this wiki (Alessio Cavalieri) assumes no responsibility for any damage caused by the failure of the mod, and consequent damages to things and persons, MOD AT YOUR OWN RISK!

# Process
1. Unscrew the PCB from the Z axis arm
2. Unsolder one of the three connectors on the PCB, this connector will become the bed connector
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-remove_connectors_from_PCB1.jpg]]
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-remove_connectors_from_PCB2.jpg]]
3. Unsolder all the two spring loaded connectors on the heated bed, clean the solder pads
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-remove_connectors_from_bed1.jpg]]
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-remove_connectors_from_bed2.jpg]]
4. Solder the heater, the LEDs and the thermistor wires, for heater i have used two 1,5 mm<sup>2</sup> wires
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-solder_heater_wires.jpg]]
5. Intermediate check of functionality: i have connected a temporary 100 kOhm resistor to the thermistor wires (white) and a multimeter for voltage read to the heater wires (big black wires)
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-check_functionality1.jpg]]
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-check_functionality2.jpg]]
6. If the check goes ok, put some heat shrink tube on the wires and lock them all with a cable ties and another big heat shrink on all
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-cable_ties_heat_shrink_tube1.jpg]]
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-cable_ties_heat_shrink_tube2.jpg]]
7. With sandpaper, remove the solder mask from heater PCB, in order to expose the copper tracks of the heater terminals
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-sandpaper_PCB_soldermask1.jpg]]
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-sandpaper_PCB_soldermask2.jpg]]
8. Solder the heater wires
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-solder_heater_wires1.jpg]]
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-solder_heater_wires2.jpg]]
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-solder_heater_wires3.jpg]]
9. Solder the LEDs and the thermistor wires
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-solder_led_thermistor_wires1.jpg]]
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-solder_led_thermistor_wires2.jpg]]
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-solder_led_thermistor_wires3.jpg]]
10. Put the bed on the magnet holders and connect the terminals
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-connect_the_terminals1.jpg]]
[[images/heated_bed_v1_pogo_mod/heated_bed_v1_pogo_mod-connect_the_terminals2.jpg]]

If all went right, after powering on the FABtotum should be read in FABui the bed temperature and works both the heating and the red LEDs on the bed.