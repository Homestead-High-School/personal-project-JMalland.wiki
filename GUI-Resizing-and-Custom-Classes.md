To make the window auto-resize, I learned I needed to use a `ComponentListener` to detect when the window gets adjusted. Using that, I then took the adjusted dimension and recalculated it to fit within a 1% margin of the aspect ratio. 

In the beginning, though, it just set the dimensions equal to each other because it was easier to keep a 1 : 1 ratio.

![Screen Shot 11-20-22 at 01 17 PM](https://user-images.githubusercontent.com/62392847/202921471-2d274bb0-6e9e-4b1b-adb9-0c2d296b89ef.PNG)

As to my custom classes, I needed to make specific JButtons and JLabels that could have background colors, as well as colored text, and/or curved corners. The basics of it was to make new files extending the JButton and JLabel classes, and `@Override` the `paintComponent(Graphics g)` methods, which determine how the buttons get painted. 

![Screen Shot 11-20-22 at 01 20 PM](https://user-images.githubusercontent.com/62392847/202921634-210e794c-bbd4-49cd-9ad9-3085b21de707.PNG)
