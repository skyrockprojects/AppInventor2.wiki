In this project, we will build an app that can covert a number between different number systems: binary to hex, decimal to binary etc.

---

### Part I: Setting the entire project up

* Just like the last project, create a new project and give it an appropriate name. We will call it `ConvertNumber`.

* Add components to the screen as shown in the image below:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image2.png)

Note that the `Listpicker1` will have three strings: Binary, Decimal and Hexadecimal.

* Add the following blocks to implement the above step:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image3.png)

* **Setting up the blocks after an option is picked**: Note that we have three options under the list. To handle three options we need to have three _blocks_. In other words, we need to have three `if` statements. Drag new blogs and arrange them in the following fashion:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image4.png)

* Fill up the empty blocks:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image5.png)

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image6.png)

* **Setting up the logic for first condition**: If the number is displayed in binary format, we need to display it in decimal and hex formats in the two text boxes. For the first text box, we take the following steps:

#### Binary to decimal

1. Fetch the text from `TextBox1` and convert it into a number.
2. Convert the number from binary into decimal format.
3. Convert it back into text and set it as the text of `TextBox2`

#### Binary to hex - the process is almost the same 

1. Fetch the text from `TextBox1` and convert it into a number.
2. Convert the number from binary into hexadecimal format.
3. Convert it back into text and set it as the text of `TextBox3`

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image7.png)

Write the logic for the remaining two conditions:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image8.png)

and 

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image9.png)

---

### Part II: Testing and launching the app

Here's what the app should look like:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image10.png)

Below are the settings for individual components:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image11.png)

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image12.png)

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image13.png)

#### Launching on emulator

* Launch the app on emulator and you should see something like this:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image15.png)

* Type in a number in the topmost text box and choose the number system like so:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image16.png)

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image17.png)

* The app should display the results in the remaining two boxes instantly:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image18.png)

---

Congratulations for completing another app using MIT AppInventor2!
