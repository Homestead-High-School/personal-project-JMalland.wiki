### The Main Problems With Reactivity

Now that the board displays properly and the menu is slightly interactive, I wanted to make it so the user could select tiles from the Hand and place them on the board. The most difficult part about this is that the tiles needed to have the ability to:

1. Be recalled
2. Be played from the hand onto an empty tile.
3. Be played from the hand onto an already played tile (without overwriting it)
4. Be played from the board onto a different, empty tile
5. Be played from the board onto a different, already played tile (without overwriting it)

To ensure the tiles couldn't be overwritten, I needed to make separate methods to tell **A:** _What tile is selected_, **B:** _Where was it directed to_, and **C:** _What needs to be swapped_. With this, I also needed to figure out how to throw `ActionEvents` from the JFrame so the Main program can respond accordingly, because I wanted the class interactions to be as distinctly separate as possible.

### Understanding What Tile Selection And What's Happening
To tell which tile was selected, I created a variable to hold the index of the tile, and a `selectTile()` method to clearly mark the selected tile by changing its border color. The handy thing about this method is that it works both ways, so if a tile gets recalled, it can run `selectTile()` to deselect the tile after recalling it.

![Screen Shot 11-20-22 at 02 10 PM](https://user-images.githubusercontent.com/62392847/202923844-411b9b59-5e4f-4419-a06d-e55996780bbf.PNG)

After I had the tile selection working, I needed to make it so tiles could be placed, meaning it needed to be clear if a tile were being placed from the hand to the board or vice versa. I created the `placeTile()` method to determine what to do with tiles the user attempted to place.

![Screen Shot 11-20-22 at 02 19 PM](https://user-images.githubusercontent.com/62392847/202924322-54d3a9e3-43c3-454f-95dd-f61593b07cfd.PNG)

### Creating Custom ActionEvents & Responding From The Client

Like I realized earlier, to keep the class interactions as separate as possible, I needed to make my own `ActionListener` and `ActionEvent` classes to respond to dispatched events. 

The `ActionListener` class was the easiest ever, because all it consists of it a single, empty method:

![Screen Shot 11-20-22 at 02 26 PM](https://user-images.githubusercontent.com/62392847/202924496-608e431d-d222-4a5e-a8bc-14671d51234c.PNG)

The `ActionEvent` class was still pretty simple, but I needed a variety of constructors because of the different uses I had for them.

![image](https://user-images.githubusercontent.com/62392847/202924591-fca3bbb7-18c8-449a-bbf3-99d4651ce48e.png)

Now, all I had left to do was create the ability to add the `ActionListener` to the window and allow for `ActionEvents` to be triggered:

![image](https://user-images.githubusercontent.com/62392847/202924710-057cd852-04d2-4041-b128-4ed75c0a9410.png)

![Screen Shot 11-20-22 at 02 30 PM](https://user-images.githubusercontent.com/62392847/202924722-9d5afa2b-e1d6-4e36-977e-05f6da43e32a.PNG)

While all of these methods worked quite well, it was still a few more days before I got to the point that the `Main.java` program would respond to the events.


