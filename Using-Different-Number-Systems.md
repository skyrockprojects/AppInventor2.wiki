In this project, we will build an app that can covert a number between different number systems: binary to hex, decimal to binary etc.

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

1. Fetch the text from `TextBox2` and convert it into a number.
2. Convert the number from binary into decimal format.
3. Convert it back into text and set it as the text of `TextBox1`

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/ConvertNumber/image7.png)

