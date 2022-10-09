# UserScript Tutorial - Part 1, Getting Started

Welcome to the first **UserScript's Tutorial**!

Here you'll learn how to start making **UserScripts**, believe me you can do a lot of cool things with it!

![UserScript Example](https://user-images.githubusercontent.com/88230635/192801550-96ef089f-95ca-4bba-9164-f24e5baeb46a.jpg)

Well, let's start, get your keyboard ready cause there's going to be a lot of trial and error!

## Creating a file

First of all, start by creating a .txt inside *ms0:/CDR/SCRIPTS/LCS* (we are going to do a **UserScript** for LCS).
Name it whatever you want, I'm going to name mine "First UserScript.txt".

Then, open it with either [Sanny Builder 3](https://sannybuilder.com "Download it from Here") (recommended) or with your favourite Text Editor (like Notepad++).

## UserScript Identification

Well, the first thing you need to do when you create a **UserScript**, is to identify it.
So, in order to do that, you'll need to write these 5 lines of code:

```
#Game: Liberty City Stories
#Author: (put your name here)
#Version: 1.0
#Category: Misc
#Date: AAAA-MM-DD
#Description: My First UserScript!
```

Like this:

![5LinesCode](https://user-images.githubusercontent.com/88230635/192803066-d41fee8c-8498-46f4-adf6-1cdcbc9ddc57.png)

These 5 lines are used by *CheatDeviceRemastered* to identify your **UserScript** in addition to the name.
Now that you've identified it, let's start with the actual script, here comes the fun part!

## Writing Messages to Screen

Let's write "Hello, World!" to the user's screen.
For that to happen, you will need to write this **Opcode** to print something to the screen:

``00BB: print 'Hello, World!' time 5000 flag 1``

Has you can see, in addition to the text, there's other settings that you have to include too, like time (in miliseconds) and flag (style of print), that you can play around it!
And that's it, you only need 1 line to write something to the screen! But, we need to define when the Script Terminates, or the game will crash!

## End Your Script

Simply type below:

``004E: terminate_this_script``

Simple as that!

Your final script should look something like this:

![FullCode](https://user-images.githubusercontent.com/88230635/192804132-04d0aeb7-3c67-480e-9a80-e8513ba1146d.png)

Now save it and go to LCS, go to "UserScript" in CheatDeviceRemastered's Menu and find your script!

![Finding Script](https://user-images.githubusercontent.com/88230635/192801812-c7fc7bfb-d110-46a9-b26c-458f2f1295db.jpg)

Has you can see, those first 5 lines of code are now part of the script, pretty nice!

Now press the X button to run the Script, and there should be a "Hello, World!" printed to the screen!

![HelloWorld](https://user-images.githubusercontent.com/88230635/192801868-7b4a43ba-db97-47fb-abf5-2c425894c0fb.jpg)

Congratulations! You've made your first **UserScript**! And from here you can create your own **UserScripts**!
But, you probably still need some guidance on the opcodes you can use!

## Search Opcodes (Sanny Builder 3 Feature)

If you have Sanny Builder 3 installed, make sure the bottom right game is set to "GTA LCS", and then you can find LCS opcodes in Tools > IDE Tools > Opcode Search...

![OpcodesSearch](https://user-images.githubusercontent.com/88230635/192804204-9573ddee-32f5-46ef-83cc-4d5584963029.png)

There you have every opcode that you can use for LCS, very useful indeed!

In the next tutorial, you are going to learn how to use loop functions, so that you can do something over time.
That's it for now, thank you for your attention! :)