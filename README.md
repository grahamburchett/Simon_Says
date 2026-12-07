# Simon_Says

**Comp120 Project 2**

By Graham and Aiden

## Overview

This is a basic replication of the game Simon Says on an Arduino Uno. It is a two input version in which the Arduino will output a sequence of blinking lights then you, the player, presses the buttons in the same sequence.

The game adds more inputs to each subsequent sequence each time you win a round.

#### TinkerCAD Simulation
https://www.tinkercad.com/things/09RTaKdh2HJ-fantabulous-curcan-bruticus?sharecode=GKQFjALNSe1bd5PRH9_QLvlSMbHzMSpT6qP59EWEdAI 

<img width="1375" height="628" alt="image" src="https://github.com/user-attachments/assets/32872551-129d-431c-8d1b-adcc6ee8b1fc" />

*Note that the version of the code in the TinkerCAD simulation is missing the functionality of pressing both buttons to begin since it is impossible to press both buttons simultaneously on TinkerCAD*

### Some Unique Features 
- Customizable max level by changing the const on line 12
- Buzzer beeps whenever an input is detected or an output is given 
- We have a countdown sequence for starting the game so you are not surprised by the game starting.
- Waits for the user to press both buttons to start the game

## Components Used 
- 1 Arduino Uno 
- 1 Breadboard 
- 2 Pushbuttons 
- 1 Green LED
- 1 Red LED
- 2 330 Ohm Resistors
- 2 1k Ohm Resistors 
- 1 Piezoelectric Buzzer 
- 13 Jumper-Wires

| Pin | Connections |
|:---|---:|
| Left LED | -13 |
| Right LED | 12 |
| Piezo | 8 | 
| Left Button | 5 | 
| Right Button | 2 |

## How to Play 
1. Assemble the circuit as shown below, or refer to TinkerCAD simulation
2. Upload and run the code to your Arduino Uno through the Arduino IDE
3. Press both buttons simultaneously, a countdown will start and the game will begin
4. Gameplay Loop:
   - The LEDs will flash in a random pattern, and it is your job to remember the order that they lit up in
     - The length of the sequence will start at 1 and increase as you progress through the levels
   - Press the buttons corresponding to each LED in the order they were pressed
     - If the correct sequence is pressed, a sound is made and the same sequence will flash with an extra flash at the end, as to increase the length of the sequence by 1 each level
     - If the LEDS are pressed in an incorrect order, a sound will be made and the game will restart 

As you progress through the game, you will see text in the Serial Monitor printing the pattern, and the buttons inputed.

<img width="492" height="561" alt="image" src="https://github.com/user-attachments/assets/527e66c0-e818-4826-8b80-431d7fdccae7" />

 
If you find the game to easy try you can change the constants at the start of the file. Line 12 controls the max sequence size and modifying will add more levels, and the constants below that can be used to shorten the led pulse rate. Experiment and have fun!

## Circuit Assembly
<img width="4032" height="3024" alt="IMG_1184" src="https://github.com/user-attachments/assets/43e064ca-be6a-461f-af8a-f427474f5415" />


## Functions 
- configureHardware()
    - Configures the LEDs, buttons, and buzzer.

- runCountdown()
    - Plays the three-second countdown.

- pulseIndicator()
    - Activates one LED and its corresponding buzzer tone.

- pulseBothIndicators()
    - Activates both LEDs and the buzzer.

- readPlayerInput()
  - Reads and identifies player button presses.

- printSequenceLine()
   - Displays the generated sequence in the Serial Monitor.

- playSequence()
   - Displays the current sequence using LEDs and sounds.

- evaluatePlayerRound()
   - Checks whether the player's input matches the sequence.

- handleGameOver()
   - Displays the game-over feedback.

- playSimonSaysSession()
   - Controls the overall game progression.


## Possible Improvements 

- Adding 4 LED's to make it a proper Simon says game. 

- Getting it to play a little song instead of just tones 

- Adding a simple time limit to limit how long the player has to react
