### Board GUI Structure

To make the appearance of the Scrabble board, I ended up making a 2D array in the Scrabble class, where each tile is represented by a number. I tried to find the most efficient way to generate the board, which ultimately ended up being two nested for-loops, creating each Tile and adding them into the JPanel. 

![Screen Shot 11-20-22 at 01 10 PM](https://user-images.githubusercontent.com/62392847/202921138-04918338-7a66-4a79-8d74-adcdc0ab5324.PNG)

I ran into a lot of problems regarding window resizing, font sizes, and button curvature. I needed to make the window auto-resizing, as well as the fonts. My solution to making the tiles curved, however, was making my own custom class to paint the graphics as I needed them to look. 

The board first looked like this, but without the letters: 

![Screen Shot 11-20-22 at 01 07 PM](https://user-images.githubusercontent.com/62392847/202921035-3f2af91b-722f-452d-b1e0-3361bcb9dd05.PNG)
 