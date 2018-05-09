Welcome to the ICEN-150-Final--Simon wiki!


**Introduction**


This project involved making an arduino game that was similar to the game of Simon. The game of Simon used a red, blue, green and yellow led that flashes in a random and incrementing a sequence, building off of the last sequence. The user would press the button corresponding to the light and if they got the correct sequence, then the game would increase the sequence. If the user failed to complete the sequence, then the lights would flash in a certain order, showing that a new game was started. This would be followed by a sequence of sounds. Each light also had its own unique sound. If the button was pressed for a specific light, then the light would illuminate and a sound would be played.

**Hardware Configuration**


Here is my diagram of my circuit.


I started with a button and a LED. The button lights up the LED when pressed. the circuit for a button isn't very complicated. It uses a button, a line to ground connected to a resistor (I used 10,000 Ohms) a 5 volt line, and a wire that goes to a digital pin. It also needs a wire going from 5 volts and ground to the breadboard, as shown below. I used Tinkercad for the diagramming.
![button](https://user-images.githubusercontent.com/39034944/39789551-95e2b708-52fe-11e8-8ede-cc84a9701ef0.PNG)

Next, I wanted to play around with the buzzer to see what I could do with the buzzer. This is the diagram that I used. I again used Tinkercad for this. As you can see, the circuit for the buzzer is quite simple, only an output pin and a ground is needed.
![buzzer](https://user-images.githubusercontent.com/39034944/39789652-2b9413dc-52ff-11e8-9592-2bcf5f7e80e4.PNG)

From these two diagrams, I made the final project design. I made the 4 LEDs, 4 buttons, and a buzzer. From this, I connected the LED'S in 2,4,6, and 8 for the digital pins. I made the buttons 3,5,7, and 9 on the Arduino in the digital pins. Finally, I connected the buzzer to the 10 pin on the Arduino. Below is what my final project looked like.
![final](https://user-images.githubusercontent.com/39034944/39790563-d4122be8-5304-11e8-9509-d4a8e6e7dab8.PNG)

**Parts Lists**

These are the parts that I need, according to Fritzing
![partlist1](https://user-images.githubusercontent.com/39034944/39791866-ceb9c64a-530b-11e8-8cb5-566dd255dc9f.PNG)
![partslist2](https://user-images.githubusercontent.com/39034944/39791867-d17bebc4-530b-11e8-9467-13e63247e8a9.PNG)