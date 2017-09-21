### Overview

This is a game based app. A random number between 1 and 100 is chosen by the app. You have to guess the number. If you guess it incorrectly, the range of all possible numbers (currently 1-100) will be reduced so that it gets easier to guess the number. The process repeats until you guess the number correctly.

---

### Setting up the layout

We want to have the following elements in the layout:

| Component     | Name    | Value/Use |
| :------------- | :------------- | :--------- |
| Label       | Label1       |    Please enter a number (1~100)    |
| TextBox       | txbNum       |    Number will be input here    |
| Button       | btnEnter       |    Enter    |
| Label       | lblResult       |    To display result    |
| HorizontalArrangement       | HorizontalArrangement1       |    To put two components in a row    |

Images for adding the above components are shown below:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image1.png)

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image2.png)

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image3.png)

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image4.png)

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image5.png)

Settings for the second label button:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image7.png)

---

### Setting up the blocks

* **Declare variables** <br>
`password` should be between 1 and 100.
`guess` is the number entered by user.
`min` and `max` are lower and upper limits of range.

  ![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image8.png)

* **Select a random number**<br>
When the screen launches, the app should select a random number and set it as final password.

  ![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image9.png)

* **Logic to deal with number guessed by user**<br>

  ![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image10.png)
  * Before everything else, set the text box to empty string:

  ![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image11.png)

  * There are three possible scenarios: number guessed is less than, equal to or greater than the password. To handle with each scenario, we will use an `if else` code block:

  ![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image13.png)

  * **If guess is equal to password**: Set `Label2` text to `Congratulations!`

  ![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image14.png)

  * **If guess is greater than password**: Set `max` to the number guessed. Display the range.

  ![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image15.png)

  * **If guess is smaller than password**: Set `min` to the number guessed. Display the range.

  ![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image16.png)

---

### Testing the app

Congratulations on completing third app of this program!

Let's test the app using the emulator now:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image18.png)

My guess is 44 here:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image20.png)

The password is greater than 44 it seems:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/GuessaNumber/image21.png)

Keep on trying until you get the password right. 
