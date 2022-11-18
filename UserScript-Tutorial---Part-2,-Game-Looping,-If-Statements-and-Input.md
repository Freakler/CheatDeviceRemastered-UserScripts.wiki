# UserScript Tutorial - Part 2, Game Looping, If Statements and Input

Welcome to the **2nd part** of **UserScript's Tutorial**!

In this tutorial, you'll learn on how to **loop**, which can be useful for **time** purposes, make **IF Statements** to check numbers, buttons and more, and with that, get **Input** from User (*PSP* Buttons)!

By the end of this lesson, you will be able to make much more complex UserScripts, believe me!

OK, let's start!

Well, the first thing you'll need to do is to **setup** your script, you should be able to do this without help, go back to the **part 1** if you have any questions. This time we will do a UserScript for VCS, don't worry, only the opcodes change!

After you setup your Userscript (creating the .txt file, identifying it...), let me introduce you to **Labels**!

## Labels

In a nutshell, they behave just like functions on other programming languages.
To create one, you need to simply type: ``:LOOP`` (you can change "LOOP" for anything you like, but keep the ``:``), should look like this:

![imagem](https://user-images.githubusercontent.com/88230635/194771627-66b041cd-8e7f-434d-be60-51a055015013.png)

Oh and also, you can make comments by typing ``//`` and then your comment.

To jump to "labels", you can use this opcode:
``0002: goto @LOOP``

And that's what we'll use to make a loop! It's really easy, just jump to current label you're executing, let me explain with code:

![imagem](https://user-images.githubusercontent.com/88230635/194771839-61f63fb4-5865-4a89-841a-0fce42b079a9.png)

Ta da!! A loop! Just like that! But there a problem with this, if you execute this, your game will **freeze** (or even crash!)
That's because we need to make our loop wait before actually "restart" it, we can even make it **wait 0 ms**!
Just type this right after your label: ``0001: wait 0``

![imagem](https://user-images.githubusercontent.com/88230635/194772064-6ae515a5-c9d9-4e98-841d-3264cac5f818.png)

Now it doesn't freeze and it actually works! If you put a print statement inside that loop, the game will **print your text forever**!
Let's use it to display the current **game time of the day** to the screen!

To get the time of the day you will need this opcode:
``005A: get_time_of_day $1 $2``

Simply copy and paste under the ``wait`` instruction!

Now, the **variables** $1 and $2 have the current **game time**, like 15:30, which would be something like ``$1 = 15`` and ``$2 = 30``.

Now to print it, you need to print the time to the screen, using the **print with 2 numbers**, which this opcode does: ``01D9: print_with_2_numbers_now 'Time: ~1~:~1~' numbers $1 $2 time 1 flag 1``

As you can see, you first specify the **text**, then the **numbers**, then the **time** (you need to set it to **1** when using it on a label) and the **flag** (style of text).

Now your code should look something like this:

![imagem](https://user-images.githubusercontent.com/88230635/202778749-a08a0184-cd30-4ea9-a8fc-6998e412b046.png)

![ULUS10160_00003](https://user-images.githubusercontent.com/88230635/202778792-02d0a03a-5720-481b-9317-54e9aa83ab46.jpg)

It works, kinda...
As you can see, in the game it shows ``20:07`` but in our text it shows ``20:7``, because our text isn't "formatted", so when the minutes are **less than 10**, the game will only **show 1 digit**.

We can fix it by **adding a 0 before the number thats less than 10**. To do this we will need to implement an **IF Statement**.

## IF Statements

Oh boy, these are horrible, because there's an opcode for every different statement like:

``000F:   $1448 > 0 // (int) var > num``

``0015:   0@ >= 14 // (int) var >= num``

``001B:   $2 == 1 // (int) var == num``

And to add to the pain, there isn't any "is less than" statements, only "bigger than" or "equal to"!
And also, to "continue" from an if statement we need to create a **label**, that will be executed when a if statement returns true or false, depending on the case. More on that later.
  
Yes, UserScripts are still very primitive in terms of opcodes to use. But hey it can only go better from here!

Well, to check if we need to make a "double digit" string we need to check if the number is **smaller than 10**.

To do that, we can do this, which does the same thing with the "primitive" tools (You need to put this **before the print statement you made** and **after you check the time**, between these two):

``000F:   $2 > 9``

``0022: goto_if_false @DOUBLE_DIGIT``

With this we are basically saying to the game something along these words: "If the number stored in the variable $2 **ISN'T** bigger than 9, then go to this label called ``DOUBLE_DIGIT``.

Yeah it's a bit complicated, but eventually you'll learn how to use them in efficent ways.

Well, now create the ``DOUBLE_DIGIT`` label, you can go back to remember yourself how to create one if you forgot.

In that label, add these opcodes, first the **print one** (to print the "formatted" string) and then the **goto one** (to jump back in to the loop):

``01D9: print_with_2_numbers_now 'Time: ~1~:0~1~' numbers $1 $2 time 1 flag 1``

``0002: goto @LOOP``

OK! Your script is **almost done**, it should look something this:

![imagem](https://user-images.githubusercontent.com/88230635/202783654-24c7b568-651a-46f6-8886-523a8f7cbc27.png)

If you run it, as you can see, it solves the **single digit problem** we had!

![ULUS10160_00004](https://user-images.githubusercontent.com/88230635/202783783-12948e23-66ab-47a3-be7c-146d99f7866f.jpg)

Congratulations! You've made your **first loop script**, which updates with the time and prints everything correctly!

But there's still one problem left, the script **can't terminate**! It will print the time forever and ever, and you can't stop!

Well, the best to terminate the script would be if the **user pressed a certain button and the script ended**.
And that's what we're going to do! We will wait for the user to press **UP** to end the script!

To detect **if a button has been pressed**, you need to put this after your ``wait 0`` instruction:

``007F:   is_button_pressed 0 button 8``

You can see that there's 2 parameters in that opcode, but you only need to change the **last one**.
That last statement is a number, which represents a **PSP Button**. Here's a list with every button you can use:

* 4  - L-Trigger

* 6  - R-Trigger

* 8  - Up

* 9  - Down

* 10 - Left

* 11 - Right

* 13 - Select

* 14 - Square

* 15 - Triangle

* 16 - Cross

* 17 - Circle

So, if we put an 8 as the last parameter, the game will read it as "UP".

Now, we need to check if the game detected that we pressed **UP** and end the script with: ``0021: goto_if_true @END_SCRIPT``

Put it under the **button statement**!

Now create the ``END_SCRIPT`` label in the end of the script and put in the **terminate opcode**: ``0023: terminate_this_script``

And finally your script should look like this:

![imagem](https://user-images.githubusercontent.com/88230635/202786278-188f6b99-f3c6-4a84-a131-2a98fb209a6a.png)

Now run it and be amazed on how you've already made a **great script** with **simple SCM tools**! It's really awesome!

Well, that's everything I can teach you in this lesson, in the next one, you'll learn more about **variables and cool opcodes to use**!

That's everything for now! Thank you for keeping up with these tutorials, I like a lot seeing new people in **CDR** making such creative UserScripts! :)