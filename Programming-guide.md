# Programming guide

### Funifi CiiVii uses Digispark breakout board
The microcontroller board is a clone of discontinued open hardware project Digispark (by Digistump), which uses the popular Attiny85 microcontroller. These clones are easily available eg from Aliexpress. There are two versions of the board with either male USB A type plug, that plugs directly to your computer or female Micro B type, which you need to connect with USB micro cable.

### Funifi CiiVii uses Arduino IDE for programming
You should be somewhat familiar with Arduino IDE and programming with it to change or develop the code on your FuniFi CiiVii controller. If you are new to this, please learn the basics first from Arduino website and from the Digispark Wiki links below

### Prepare your computer with Arduino IDE and Digispark
1. Download Arduino IDE to your computer or update your version if you have one.
https://www.arduino.cc/en/Main/Software

2. Follow the guide from Digispark wiki for adding Digispark board to the Arduino IDE
http://digistump.com/wiki/digispark/tutorials/connecting

3. Download the FuniFi CiiVii patch from this repository and open it in Arduino IDE
https://github.com/funi-fi/ciivii/tree/master/Code/Funifi_CIiVIi_v01_alpha

4. Change your target board to Digispark
>> Tools/Board/Digispark(default-16.5mhz)

5. Compile the code to check there is no error messages

6. Disconnect the board from your computer (if you plugged it in)

7. Upload the code

8. Plug the Digispark board in and the code upload begins

9. Check the debug window for success message

10. The power led should be on and the gate out led should blink

--------------------

### Resources

***Arduino website***
https://www.arduino.cc/

***Digispark Wiki***
http://digistump.com/wiki/digispark