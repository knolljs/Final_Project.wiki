**Intro:**
For our final project, we chose to create a slide puzzle game using the VGA port of the ALTERA FPGA board. The game has a 3 by 3 grid of different colored squares, with one black square that represents the "empty" space. The colored squares have to be arranged in a particular order to match the given patter. You use the push buttons on the FPGA to move the black square around the board. If you move the black square to the right, for example, it will swap places with the square currently to the right of it, so the black square can only move in a direction that has a square to swap with. 

**Design:** 
For the design of this project, we started by trying to get very basic VGA up and running. We wanted a basic screen up on the VGA display and then from there we would start adding to the code and changing things to get it to look and act the way we wanted. Fist we got a 3 x 3 grid of different colors to appear. And from there we were able to come up with a method for swapping the black square based on the button press and the surrounding squares.
	

**Contributions: **
·	Austin Zimmers: We both worked on the code every time we met for the project. Jack did most of the actual writing of the code but we both thought through the logic of it and contributed ideas. We also were both involved in troubleshooting and trying to fix errors. If there was a problem we didn't know how to solve, I would try doing some research to find a solution if I couldn't come up with a solution on my own. I also took the lead on creating the Wiki since Jack had typed more of the code. We were both involved in all steps of the process.


·	Jack Knoll:

__________________________________________________________________________________________________________________________

Known Issues:  One minor issue we had was that because of the way our counter works, you sometimes have to hold the push button down for a second to get the square to move. It doesn't always move the instant the button is pressed. A possible solution for this would be changing the counter time until it's just fast enough to move the square immediately but not so fast that it moves the square multiple spaces.

**Intellectual Property:** 

**Conclusion:** 
Overall this project was a pretty interesting and valuable learning experience. We didn't have very much familiarity with VHDL or hardware programming, but this project allowed us to start learning how to do some more advanced stuff in VHDL and illustrated some other applications of an FPGA board. We are both more familiar with software programming, so one of the biggest challenges for this project was changing our thinking to be more hardware programming oriented and also just figuring out some of the tricks in both VHDL and Quartus. 
	It was also a challenge to learn how the VGA connection worked and how to use the FPGA board to display things on the monitor. We ran into a lot of issues that stemmed from just not being familiar with this type of programming or VGA. For example, we forgot to include a clock in our process at first which resulted in some pretty troubling run-time errors. Another issue we had was the push buttons were registering as being pressed multiple times because of how quickly the code would recheck the statuses of the button. It was difficult to get only one move because of this, but we were able to fix it by adding in a counter so it would check the button every half-second instead of as quickly as the clock cycled.
	This project was both challenging and interesting, and it allowed us to freely choose a topic that was interesting to us. We had to apply things we learned in class with things we had to learn outside of class to create this game from scratch, and it was very satisfying to finally get things working correctly in the end.

**References: **
https://.neeewikit/pages/viewpage.action?pageId=15925278
> This is where we got the code that got VGA working initially 

