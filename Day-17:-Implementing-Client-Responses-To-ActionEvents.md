### Granting Access To Methods For ActionEvents

Because I've already implemented the `ActionEvents` and `ActionListeners` I just needed to add the listener to the `Board` object created in the main program, and use the public methods to respond accordingly.

![image](https://user-images.githubusercontent.com/62392847/202925990-d6dc7aa2-6765-498e-8af1-42c7047d0b41.png)

### Creating IDs For ActionEvents

Each specific `CustomEvent` case is represented by an Integer ID, created in the `Board` class. Each ID uses the `.hashCode()` feature from `String` to be an Integer that is unique enough. Because I'm not repeating too many characters often enough, I haven't run into the problem of multiple equal hashcodes.

![image](https://user-images.githubusercontent.com/62392847/202926047-b6125886-3521-4444-98e9-029becb3a17b.png)
