In this project, we will create a BMI calculator. Before we proceed to creating a layout, let's talk about what components we need for the layout.

### Initial Planning

Here are a few questions to help you with the thought process:

* How many input variables are needed to calculate the BMI?
* What is the total number of variables whose values need to be stored in the program?
* Where from do these variables come from? Which ones are provided by a user and which ones are calculated?
* When does the calculation take place?

Think about answers to the above questions for a while before you scroll down to see the answers below.

...

...

...

...

Below are the answers to the above questions:

* We need two input variables to calculate BMI: height and weight.
* We need to store three variables: height, weight and BMI.
* Height and weight come as user inputs, BMI is calculated.
* Calculation takes place after a button saying 'Calculate BMI' is pressed by the user.

Now that we know how the process works, let's decide the layout needed for this app.

---

### Layout

We will need:

* Two text boxes for inputting weight and height respectively.

**Question**: How can a user know which text box is meant for inputting weight and which one is for inputting height?

**Answer**: We need to use labels alongwith these text boxes.

By now you should have learnt how to create a layout. Create a layout using the above logic. You should end up with something like:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image4.png)

---

### Blocks

Again, before we start arranging blocks, take a step back and think about what are the steps needed and what kind of blocks are needed to implement those steps.

You should ask questions like:

* What kind of input is allowed from user? Alphanumeric? Numbers only? Alphabets only? Email?

In this case, we need numbers as inputs for our text boxes. Hence we use the following block scheme:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image6.png)

* What happens when the button is clicked? We need a block to handle the logic for when the button is clicked like so:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image7.png)

We will fill this block later.

* We need to create three variables to store the three values. Let's initialize those variables and set them all to a default value for now:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image10.png)

* We also need a code block to handle the calculation for BMI:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image8.png)

* We also need to make sure that the input entered is actually a number and not a non-numeric string. Hence, we need an `if` block for the same:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image9.png)

* How do we change height into meters?

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image11.png)

* We also need to square the height (in meters):

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image12.png)

---

### Putting it all together:

* Remember the empty block to calculate BMI? Let's add some logic to it. It is still not complete but we are getting there.

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image13.png)

* Let's fill the empty spaces with the blocks we created in the last section:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image14.png)

This completes our block to calculate the BMI. The block is named `Calculate`. But we need to call the block so that it does all the calculation for us. How and when do we call the block?

We call the block after we have made sure we have clean values for our height and weight variables:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image15.png)

* So `Calculate` block did all the calculation for us. What do we do next? **We need to display the value we just calculated in the app.**:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image16.png)

That completes our BMI calculator. Let's check it out using the emulator.

---

### Launching in emulator

Here's what the completed app should look like:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image18.png)

Punch in the weight and height. Click `Calculate BMI` and you should see something like:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/BMI_Calculator/image21.png)

---
