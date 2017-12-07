**Intro:**

For our final project, we chose to create a slide puzzle game using the VGA port of the ALTERA FPGA board. The game has a 3 by 3 grid of different colored squares, with one black square that represents the "empty" space. The colored squares have to be arranged in a particular order to match the given pattern. You use the four push buttons on the FPGA to move the black square around the board (up, down, left right). If you move the black square to the right, for example, it will swap places with the square currently to the right of it, so the black square can only move in a direction that has a square to swap with. There is also a switch that, when on, shows you the solution. We included three 7 segment displays that shows the number of legal moves you have made from 000 to 999.

**Design:** 

**Top Level Block Diagram**
![Block design](https://i.imgur.com/rLW3Ncm.png)

**altpll0**

![pll](https://i.imgur.com/QPemIdH.png)

The altpll0 takes in the 50MHz clock that the board provides and outputs the 108MHz clock that we need for the monitor we were using. We borrowed all of this code from the link in references. The only thing we changed was the frequency of the output clock. We did this by right clicking on the symbol and clicking the bold option and clicked through till we found the output clock section, changing the value to 108 and clicking finish.

**vga_controller**

![vga_controller](https://i.imgur.com/CUvbg8O.png)

The vga_controller takes in the clock that the altpll0 outputted and does various things to allow for VGA output. It sends the h_sync, v_sync, n_blank, and n_sync to their respective vga output pins and disp_ena, column[31...0], and row[31...0] to hw_image_generator. We borrowed all of this code from the link in references but changed a few of the values according to the parameters of the monitor we are using. The website we used to get the code also has a table of parameter values for different monitor types. After initially downloading the code and running it without changing anything, our monitor displayed a message telling us the optimal pixel dimensions (for us it was 1280X1024) and from there we were able to get the other values that we needed.

**hw_image_generator**
![hw_image_generator](https://i.imgur.com/ePGGinK.png)
The hw_image_generator contains the bulk of the code that we wrote. It takes in the disp_ena, column[31...0], and row[31...0] from the vga_controller and uses them for displaying on the screen. VGA's display line by line so that is what the row and column are for. When the disp_ena is '0', this is called blanking time and the screen is set to black. When disp_ena is '1' it displays what we want it to (this will be explained in more detail later). 

When disp_ena is ‘0’ the SETCOLOR process in hw_image_generator sets the entire screen to black(this is called blanking time). When disp_ena is ‘1’ and s (which is a switch) is ‘0’, the SETCOLOR process subdivides the screen into nine colored squares based on input from the signals R0-R8, G0-G8, and B0-B8 (all of which are either ‘0’ or ‘1’).  It redraws the screen any time those values change so that the nine squares are always the right color. When disp_ena is ‘1’ and s is ‘1’, the SETCOLOR process again subdivides the screen into nine even squares but sets the colors to the arrangement of the solution (this is so the user can check how close they are). 

The GETNEWPOSITION process checks to see if a button is pressed when a counter is at a certain time and then, if it is, it checks to see which color is in the position that the black square is going to and swaps that color and the black squares positions. If there is no color with a position relative to the black square in the direction the button indicates, nothing is done. If a legal move is made, one is added to the move counter called “moves” which is used in the three DISPLAYMOVES processes. The counter is there to make sure you only move if you intend to. For example, if you are at the bottom and press the up button, without the counter it is likely the black square would end up at the top of the screen and the “moves” counter would have two added to it. R0-R8, G0-G8, and B0-B8 reset themselves using  when/else statements any time the color positions change.

All three DISPLAYMOVES processes do approximately the same thing but output to a different seven segment display. They each control a finite state machine with 10 states each of which display a digit 0-9. They all start at 0 and move on to the next state if the counter equals the number that is the next state. For example, if it’s in the 0 state and moves becomes 1, it moves to state one and displays a 1. They all take a clock and the “moves” counter as input but use “moves” slightly differently. The first one displays the ones place so takes the remainder of moves/10. This is done by doing “moves rem 10”. The second one divides “moves” by 10 and then takes the remainder of that new number divided by ten ((moves/10) rem 10). And the third divides “moves” by 100 and takes the remainder of that new number divided by ten ((moves/100) rem 10). The outputs A-G, A0, B10, C1-F1, G10, A2, B20, C2-F2, and G20 are appropriately set to the correct seven segment display outputs to light up the correct numbers.


**Contributions:**

·	Austin Zimmers: We both worked on the code every time we met for the project. Jack did most of the actual writing of the code but we both thought through the logic of it and contributed ideas. We also were both involved in troubleshooting and trying to fix errors. If there was a problem we didn't know how to solve, I would try doing some research to find a solution if I couldn't come up with a solution on my own. I also took the lead on creating the Wiki since Jack had typed more of the code. We were both involved in all steps of the process.


·	Jack Knoll: We only worked on the project in the lab together so both of us were involved in all steps of the project. While I did physically type most of the code, I give Austin credit for approximately half of the logic. The only reason it may be a little less is because while we were finishing up the program, he wrote the wiki. Both of us worked to trouble shoot any problems we had and Austin was very good at coming up with various solutions to a problem even when I was ready to give up. Austin did do a lot of the wiki page while I was finishing up the code in order to save time. I believe the work on this project was split very evenly and both of us put in a lot of time.

**Known Issues:**

One minor issue we had was that because of the way our counter works, you sometimes have to hold the push button down for a second to get the square to move. It doesn't always move the instant the button is pressed. A possible solution for this would be changing the counter time until it's just fast enough to move the square immediately but not so fast that it moves the square multiple spaces.

Sometimes there are white lines that appear in the middle of colored squares. This only occurs on the playable version (not when the switch is on and the solution is on the screen). We aren't completely sure why this is but it could have something to do with having the colors being control by signals. Retrieving the color could just take too long while the screen is redrawing itself. This is a total guess, however, and it could just be a glitch in the monitor.

This isn't really an issue, but we only have 8 colors and 9 squares so we have two blues. Making the R0-R8, G0-G8, and B0-B8 signals vectors and rewriting the code to make it accept those as vectors would solve this issue but we decided to spend our time adding more important aspects to our project like the seven segment displays.

**Intellectual Property:**

The majority of the code in the hw_image_generator.vhd file we wrote from scratch. We wrote all the signals, most of the inputs and outputs, and every process except the SETCOLOR process. The SETCOLOR process is mostly our code but we drew inspiration from the link in our references section. We edited some of the numeric values in the other vhd files but we didn't modify anything significant. 

**Conclusion:**

Overall this project was a pretty interesting and valuable learning experience. We didn't have very much familiarity with VHDL or hardware programming, but this project allowed us to start learning how to do some more advanced stuff in VHDL and illustrated some other applications of an FPGA board. We are both more familiar with software programming, so one of the biggest challenges for this project was changing our thinking to be more hardware programming oriented and also just figuring out some of the tricks in both VHDL and Quartus. 

	It was also a challenge to learn how the VGA connection worked and how to use the FPGA board to display things on the monitor. We ran into a lot of issues that stemmed from just not being familiar with this type of programming or VGA. For example, we forgot to include a clock in our process at first which resulted in some pretty troubling run-time errors. Another issue we had was the push buttons were registering as being pressed multiple times because of how quickly the code would recheck the statuses of the button. It was difficult to get only one move because of this, but we were able to fix it by adding in a counter so it would check the button every half-second instead of as quickly as the clock cycled.

	This project was both challenging and interesting, and it allowed us to freely choose a topic that was interesting to us. We had to apply things we learned in class with things we had to learn outside of class to create this game from scratch, and it was very satisfying to finally get things working correctly in the end.

**References:**

https://.neeewikit/pages/viewpage.action?pageId=15925278
> This is where we got the code that got VGA working initially 

