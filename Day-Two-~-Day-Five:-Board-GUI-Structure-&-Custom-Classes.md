### Board GUI Structure

To make the appearance of the Scrabble board, I ended up making a 2D array in the Scrabble class, where each tile is represented by a number. I tried to find the most efficient way to generate the board, which ultimately ended up being two nested for-loops, creating each Tile and adding them into the JPanel. 

![Screen Shot 11-20-22 at 01 10 PM](https://user-images.githubusercontent.com/62392847/202921138-04918338-7a66-4a79-8d74-adcdc0ab5324.PNG)

I ran into a lot of problems regarding window resizing, font sizes, and button curvature. I needed to make the window auto-resizing, as well as the fonts. My solution to making the tiles curved, however, was making my own custom class to paint the graphics as I needed them to look. 

The board first looked like this, but without the letters: 

![Screen Shot 11-20-22 at 01 07 PM](https://user-images.githubusercontent.com/62392847/202921035-3f2af91b-722f-452d-b1e0-3361bcb9dd05.PNG)

### Custom Classes & Window Resizing

To make the window auto-resize, I learned I needed to use a `ComponentListener` to detect when the window gets adjusted. Using that, I then took the adjusted dimension and recalculated it to fit within a 1% margin of the aspect ratio. 

In the beginning, though, it just set the dimensions equal to each other because it was easier to keep a 1 : 1 ratio.

![Screen Shot 11-20-22 at 01 29 PM](https://user-images.githubusercontent.com/62392847/202922019-684ab302-d7f0-4842-98d2-75a7ead11d21.PNG)

As to my custom classes, I needed to make specific JButtons and JLabels that could have background colors, as well as colored text, and/or curved corners. The basics of it was to make new files extending the JButton and JLabel classes, and `@Override` the `paintComponent(Graphics g)` methods, which determine how the buttons get painted. 

![Screen Shot 11-20-22 at 01 28 PM](https://user-images.githubusercontent.com/62392847/202921960-ca385e93-8293-42c5-9a0e-6307f8393798.PNG)
