Midterm Report
ECE 387 C Fengwei Yu
For the ECE 387 midterm report, I created a calculator for rolling skipping, so that I named it Rolling Skipping Calculator. And I created the diagram with the assistance from Youtube's study guide. The circuits includes one Arduino Uno, one LCD screen, one trim pot and a tilt sensor. For this project, when the tilt sensor tilts one time (90 degrees for the setting value for tilt sensors), the LED will be lighting. After it, the program will count 1 for rolling skipping. And if people stop skipping more than 5 seconds, the program will stop and print out the "final grades" for the person on the LCD screen. The diagram is as follows.
![Midterm Diagram](https://github.com/HarryFengwei/Rolling-Skipper-Calculator/blob/master/Midterm%20Diagram.PNG)
![Midterm Diagram 2](https://github.com/HarryFengwei/Rolling-Skipper-Calculator/blob/master/ECE%20387%20mideterm%20diagram.jpg)
After it I used Arduino code so that they could work together. And the code is as follows.

[https://github.com/HarryFengwei/Rolling-Skipper-Calculator/blob/master/LCD_Represent.ino](Midterm Project Code)

By the way, the push button in the circuit and the "Serial print" in the Arduino code are for debugging the tilt sensor and the outputs.

After it, I would like to introduce the Roadblocks and problems during my process.

References:                                   
https://www.youtube.com/watch?v=Mr9FQKcrGpA&t=204s
https://www.youtube.com/watch?v=feq9sj1AG_I&t=62s                                     
http://www.waveshare.net/study/article-21-1.html