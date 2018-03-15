Midterm Report
ECE 387 C Fengwei Yu
For the ECE 387 midterm report, I created a calculator for rolling skipping, so that I named it Rolling Skipping Calculator. And I created the diagram with the assistance from Youtube's study guide. The circuits includes one Arduino Uno, one LCD screen, one trim pot and a tilt sensor. For this project, when the tilt sensor tilts one time (90 degrees for the setting value for tilt sensors), the LED will be lighting. After it, the program will count 1 for rolling skipping. And if people stop skipping more than 5 seconds, the program will stop and print out the "final grades" for the person on the LCD screen. The diagram is as follows.
![Midterm Diagram](https://github.com/HarryFengwei/Rolling-Skipper-Calculator/blob/master/Midterm%20Diagram.PNG)
![Midterm Diagram 2](https://github.com/HarryFengwei/Rolling-Skipper-Calculator/blob/master/ECE%20387%20mideterm%20diagram.jpg)
After it I used Arduino code so that they could work together. And the code is as follows.

[https://github.com/HarryFengwei/Rolling-Skipper-Calculator/blob/master/LCD_Represent.ino](Midterm Project Code)

By the way, the push button in the circuit and the "Serial print" in the Arduino code are for debugging the tilt sensor and the outputs.

My purpose for this project is that when I do the morning exercise and during the process, I usually forgot how many times I have skipped the rolling, because I was listening to music. At the time, I remembered that this application was used in China. Many of the rolling skippers could count for times people skipped. So, it is my purpose and inspiration.
And for the function part, I would like to recommend that with the improvement of the tilt sensor, this project could be applied into some cycling machines. It could count the times per minute even per second for their cycling.
For the procedure, I, at first, connect the LCD screen and the trim pot, which is for controlling the brightness of the LCD screen, with the assistance from the video guide on YouTube. After it, I studied how I can use the tilt sensor and I connect them into the circuit. Moreover, I add a push button for debugging the tilt sensor, based on sometimes it would be out of work. By the way, the Arduino Uno's pin numbers connected with the electronic components are shown in the picture above.

After it, I would like to introduce the Roadblocks and problems during my process. The first problem, for sure, should be that the pins did not come up with the LCD screen. Based on the bad contact, the LCD screen did not show anything. I welded them so that they could work perfectly. The second problem is very bad. The tilt sensor could not work very well. The metal inside it could not sense very wonderfully. It is also the reason why I added the push button to test my Arduino code. The most difficult problem must be my Arduino code. Specifically, I need to set the time difference if user stop skipping over 5 seconds, the program will stop. And the time difference counting should begin when the first skipping starts. Even worse, the signal for the program that the user skips once is that the LED lights, which means the this should be cycling in one "if" element. At the beginning, the counter could only count the cycling times instead of the skipping time. This problem makes me confused until Wednesday, just one night before the demo. Luckily, I solved it finally with setting another counter, which is named "flag" in my Arduino code.

Conclusively, I successfully finished my program. The only disappointed point for me is that my tilt sensor could not work well and influenced my success rate during the process. And the tilt sensor could not be set for 360 degrees and counted, which means one skipping for rolling. I hope that I could find a more suitable sensor and improve my code in the future.

Eventually, the following is my demo video.
[https://github.com/HarryFengwei/Rolling-Skipper-Calculator/blob/master/Miderm%20Project%20video.mp4](Midterm Project Demo)
References:                                   
https://www.youtube.com/watch?v=Mr9FQKcrGpA&t=204s
https://www.youtube.com/watch?v=feq9sj1AG_I&t=62s                                     
http://www.waveshare.net/study/article-21-1.html