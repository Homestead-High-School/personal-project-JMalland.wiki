### Making The Properties Behind The Menu
I decided that it would be best if there were some menu, when the application first opened, that gave the user the option to choose how many players they were playing with. To do that, I needed to look into how to switch between JPanel displays, as well as how to use JSliders (The number slider).

I needed some way to add components to a JPanel, while setting their individual location, size, and padding within it. I looked towards a lot of different Layout Managers, but the one that made the most sense was `GridBagLayout`, which essentially allows you to place components on a grid, while specifying their size, and how much to weigh their dimensions by.

Originally, I built a `PaddedPanel` class which used FlowLayout, but I ended up replacing it with my `GridPanel` class, which is much more dynamic and about 200% more code-efficient because it uses `GridBagLayout`. 

This is basically the entire `GridPanel` class:

![Screen Shot 11-20-22 at 01 39 PM](https://user-images.githubusercontent.com/62392847/202922424-53dc91ed-b573-45f7-b79a-8ee933201581.PNG)

### Making The Actual Menu

To make the Menu, however, it got a bit more complicated because there were a few extra steps regarding adding padding to the components. The gist of it was, I had to make separate components to pad to the left, right, up and down of each component.

![Screen Shot 11-20-22 at 01 43 PM](https://user-images.githubusercontent.com/62392847/202922649-a61beb0d-e3e0-4ecd-985e-8371d20ea019.PNG)

With all of that, the menu ends up looking like this:
  
![Screen Shot 11-20-22 at 01 45 PM](https://user-images.githubusercontent.com/62392847/202922702-42f0497d-1c27-4383-9ddd-ffa7de31a847.PNG)
