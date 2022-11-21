### Redesigning The Hand
I realized on Thursday (11/17) that I needed to have Quit, Skip, and Swap buttons in addition to the Submit, Shuffle, and Recall buttons. To make this work efficiently, I needed to redesign the layout of the Hand. 

Originally, the Hand had the 7 tiles all displayed in the middle, with a Recall and Shuffle button to the left, on top of each other, with a combined height the size of the tiles, with the Submit button on the right, the size of one tile.

![Screen Shot 11-20-22 at 03 42 PM 001](https://user-images.githubusercontent.com/62392847/202927691-c77d3d3f-2470-472a-9c74-466625d13a4a.PNG)

The new design I needed was such that the Quit button was to the left of the tiles, with the Submit button on the opposite side, both the size of a tile. The Recall, Shuffle, Skip, and Swap buttons needed to be moved below the tiles, with each button the size of two of them.

![image](https://user-images.githubusercontent.com/62392847/202927873-f453a05b-a1fd-4651-afb5-ffd49de1d471.png)

### Designing Beneath The Hand

To make the buttons beneath the Hand, I needed to make a new JPanel to hold them and offset them.

![image](https://user-images.githubusercontent.com/62392847/202927950-be7b3d5f-be38-4cc5-902a-2336af0c105c.png)

My end result ended up looking like this, and while I'm not completely sure about my color choice, it seems to work with what I've done. The most irritating problem of this development is that it completely screwed up the resizing and component positioning on Apple computers.

![Screen Shot 2022-11-21 at 9 56 23 AM](https://user-images.githubusercontent.com/62392847/203100265-b4bb881e-bfb3-45b6-9787-12935177fefb.png)

