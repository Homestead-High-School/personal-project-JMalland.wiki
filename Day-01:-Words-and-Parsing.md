### Getting Words & Understanding Parsing
To make the game Scrabble, the first thing I looked into was getting a list of valid Scrabble words and parsing it into a `TreeMap<>` for easy access. The word list is 279,000 words long, and took forever to load into Github, because I screwed up the file a few times, and needed to wait for it to load, so I could delete it and try again once more. 

Once I got it though, I started working on my `Main.java` program which parses the file. My original thought, for speed efficiency, was to store the words in a `TreeMap<>` of Characters split up per each letter, which would then be stored in a `HashMap<String, String>` which stores each word as the key, and its definition as the value. The end result ended up being structured like this: `TreeMap<Character, HashMap<String, String>>`.

While it should be more efficient to store all the words in a map not split by each letter, it ends up being faster overall because of the sheer number of words that it would have to parse on average every time to get to the right one. I ended up testing a lot of different `TreeMap<>` structures, and this is what was fastest overall.

![Screen Shot 11-20-22 at 12 51 PM](https://user-images.githubusercontent.com/62392847/202920526-90270bca-91be-444d-baa7-0b4e8ec6cc94.PNG)

**NOTE:** _The words list I chose is from a free online dictionary that was pasted into a google doc. Don't go looking for non-school-appropriate words..._
