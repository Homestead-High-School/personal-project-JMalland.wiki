### Making A Popup Screen That Requests Input

While I'd finished making `ActionEvent` responses, I knew I needed something to appear over the screen to verify choices at times, like submission, to display options or errors. I ended up looking a lot into `JLayeredPanes` and I even attempted making my own `LayeredPanel` class, which worked but wouldn't repaint, but I ended up settling for a `JLayeredPane` that would layer a `JPanel` on top of the game board (see below). 

While doing this, I ended up redoing all the colors for the game to get the most optimal look, while clearly representing varying importance in color and opacity.

![image](https://user-images.githubusercontent.com/62392847/202928296-65a27650-b58b-489a-a25d-b6771e688786.png)

In order to implement this, I had to take the board I already created, remove it from the JPanel, and add it to a JLayeredPane. After I got that much working, I also needed to resize it manually in the resizing feature of the JFrame.

![image](https://user-images.githubusercontent.com/62392847/202928445-e342d96c-9f31-4e88-9bf9-ec59496337b4.png)

### Creating Custom Dialogue

To make a method that displays dialogue to the screen and waits for varying user interactions, I needed to use Java Swing `Timers` to display the text above everything else. I needed 2 timers, one to consistently redisplay the text, and the other to check when to turn off the display timer.

The timer you see below is the redisplay timer.

![image](https://user-images.githubusercontent.com/62392847/202929961-2064b710-7d01-448c-a824-ef69def5c64d.png)
 