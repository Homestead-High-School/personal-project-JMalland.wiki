### Creating The Scrabble Class

Now that I had Tile placement and interactivity working well enough, I needed to start working on scoring and validating plays. To do this, I needed to keep a `HashMap<>` of each character played, and the location it was played. Once I had that, I needed to check that the play was valid either by row or column, which meant I had to put it into a `TreeMap<>` and custom sort it two different ways.

To test all of this, because the client couldn't respond yet to `ActionEvents`, I built a test case in `Main.java` program, that looks like this:

![image](https://user-images.githubusercontent.com/62392847/202925111-a7011939-b43e-4654-babd-00d75c90769b.png)

To start, I had it only verify that the words played were correct. My custom sort method sorted by the `Point` values. Honestly, it looks really confusing, but it was either this, or about 50 extra lines of unneeded code.

![image](https://user-images.githubusercontent.com/62392847/202925172-67285a39-10d2-4f78-b8e1-705fc2396ddd.png)

Now, to determine whether or not a play was valid in either row or column, I needed to keep track of the current position of the placement to watch for unexpected gaps, verifying each word as I went. I used the same basic method structure as this to determine whether or not all the words are connected properly, which helps tell whether or not a play is valid.

![image](https://user-images.githubusercontent.com/62392847/202925299-96f03815-b9d2-4c82-881d-b2dbbe695a50.png)

The next thing I needed to do was be able to determine any words that were extended from the play to **A:** _Count them in the scoring_, and **B:** _Verify they make up real words_. To do this, I added each surrounding point that was already placed into a `HashMap<>` of points to be checked, and followed them in whatever direction, verifying each word as I went.

![image](https://user-images.githubusercontent.com/62392847/202925478-3ed64cfd-ff8a-4853-b98b-4f195e4c19b0.png)

From my original test case in the `Main.java` program, the output is always something similar to this:

![Screen Shot 11-02-22 at 07 12 PM](https://user-images.githubusercontent.com/62392847/202925559-14281bf9-01d7-4314-9932-ed4808720547.PNG)
