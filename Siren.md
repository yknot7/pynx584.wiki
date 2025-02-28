Setup fire panic button

    From outside of programming type in * + 8 + Programming Code. You will then be asked for the device number. Type 0 and press #. You will then be asked for the location. Type 23 and #. This is done in segment 1 of location 23. You want to make sure that options 5, 6 and 7 are on. You will know that they are on because you will see the numbers being displayed. If they are not displayed then press the corresponding numbers on the keypad to make them show up. The numbers correspond to the explanations below:

        On enables audible keypad panic.

        On enables keypad aux 1 (fire panic).

        On enables keypad aux 2 (emergency panic).

    Press * to move to the next segment. That will save the info you just changed. Then press # to exit


http://yourip:5007/command?cmd=siren&partition=1 will trigger the fire alarm siren or the medical keypad siren depending on what you added to the controller.py!