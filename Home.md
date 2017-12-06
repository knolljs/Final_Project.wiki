**Intro:**
For our final project, we chose to create a slide puzzle game using the VGA port of the ALTERA FPGA board. The game has a 3 by 3 grid of different colored squares, with one black square that represents the "empty" space. The colored squares have to be arranged in a particular order to match the given patter. You use the push buttons on the FPGA to move the black square around the board. If you move the black square to the right, for example, it will swap places with the square currently to the right of it, so the black square can only move in a direction that has a square to swap with. 

**Design:** 
Top Level Block Diagram
![Block design](https://i.imgur.com/rLW3Ncm.png)

pll


vga_controller


hw_image_generator


**Contributions:**
·	Austin Zimmers: We both worked on the code every time we met for the project. Jack did most of the actual writing of the code but we both thought through the logic of it and contributed ideas. We also were both involved in troubleshooting and trying to fix errors. If there was a problem we didn't know how to solve, I would try doing some research to find a solution if I couldn't come up with a solution on my own. I also took the lead on creating the Wiki since Jack had typed more of the code. We were both involved in all steps of the process.


·	Jack Knoll: We only worked on the project in the lab together so both of us were involved in all steps of the project. While I did physically type most of the code, I give Austin credit for approximately half of the logic. Both of us worked to trouble shoot any problems we had and Austin was very good at coming up with various solutions to a problem even when I was ready to give up. Austin did do a lot of the wiki page while I was finishing up the code in order to save time. I believe the work on this project was split very evenly and both of us put in a lot of time.

**Known Issues:**
One minor issue we had was that because of the way our counter works, you sometimes have to hold the push button down for a second to get the square to move. It doesn't always move the instant the button is pressed. A possible solution for this would be changing the counter time until it's just fast enough to move the square immediately but not so fast that it moves the square multiple spaces.

**Intellectual Property:**
The majority of the code in the hw_image_generator.vhd file we wrote from scratch. We wrote all the signals, most of the inputs and outputs, and every process except the SETCOLOR process. The SETCOLOR process is mostly our code but we drew inspiration from the link in our references section. We edited some of the numeric values in the other vhd files but we didn't modify anything significant. 

**Conclusion:** 
Overall this project was a pretty interesting and valuable learning experience. We didn't have very much familiarity with VHDL or hardware programming, but this project allowed us to start learning how to do some more advanced stuff in VHDL and illustrated some other applications of an FPGA board. We are both more familiar with software programming, so one of the biggest challenges for this project was changing our thinking to be more hardware programming oriented and also just figuring out some of the tricks in both VHDL and Quartus. 
	It was also a challenge to learn how the VGA connection worked and how to use the FPGA board to display things on the monitor. We ran into a lot of issues that stemmed from just not being familiar with this type of programming or VGA. For example, we forgot to include a clock in our process at first which resulted in some pretty troubling run-time errors. Another issue we had was the push buttons were registering as being pressed multiple times because of how quickly the code would recheck the statuses of the button. It was difficult to get only one move because of this, but we were able to fix it by adding in a counter so it would check the button every half-second instead of as quickly as the clock cycled.
	This project was both challenging and interesting, and it allowed us to freely choose a topic that was interesting to us. We had to apply things we learned in class with things we had to learn outside of class to create this game from scratch, and it was very satisfying to finally get things working correctly in the end.

**References:**
https://.neeewikit/pages/viewpage.action?pageId=15925278
> This is where we got the code that got VGA working initially 

