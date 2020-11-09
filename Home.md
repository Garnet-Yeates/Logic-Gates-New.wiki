Welcome to the Logic-Gates-New wiki!

## What is Logic Gates?
![](https://i.gyazo.com/c42116a2d91d265732b0d0b7c14b4ba9.png)

Logic Gates is an educational tool that can be used to simultaneously design/edit/simulate complex logic gate circuits to gain a better understanding of how computer logic works. With this tool, users can add thousands of objects to the Circuit environment, all of which can interact and rely on each other to propagate and divert power from the inputs to the outputs. 

Users of this application can implement well known digital logic designs from the internet, such as half adders, full adders, encoders, decoders, multiplexers, flip flops and much more. This tool is great for learning because instead of just looking at diagrams to figure out how logical Circuits work, users can build the diagrams themselves and also interact with them to see what the output will be! It is much for fun than just looking at a truth table.

Logic Gates is coded using JavaFX for the GUI. All other aspects of the program were coded from scratch. So far this project has about 10,000 lines of code but the rate at which I'm adding more things is slowing down, so I'm expecting it to peak at around 15,000 lines of code. I am also very busy with school so I won't be adding new features for a while.

## Program Capabilities
### Combinational Logic Circuits
Using this program, you can create almost any combinational logic circuit. Combinational logic circuits are circuits where changing the inputs has an immediate effect on the output. Combinational logic circuits include but are not limited to: half adders, full adders, encoders, decoders and multiplexers. Examples of combinational logic circuits created in this program are shown below.

**Full adder that can compute the sum for 3 bits + 3 bits resulting in a 4 bit sum**

![](https://i.gyazo.com/7cc45e804fb69e5b6053269f1e1c9bde.gif)

**Multiplexer to select 8 options from 3 bits**

![](https://i.gyazo.com/8edaeb22af830d15f9581a6aef8a3b88.gif)

**Encoder to convert base 10 numbers 1-3 into a 2 digit binary number**

![](https://i.gyazo.com/ec6d2198e5b60000f1d9f45795ded1fa.gif)

### Sequential Logic Circuits

In this program, you can also create sequential logic circuits. Sequential logic circuits are circuits where the output state can change depending on the current state of the inputs. Sequential logic circuits consist of logic gates whose power depends on itself in some way. Some examples are shown below.

**JK Flip-Flops built using NOR and AND gates in my program**

 Notice that the one without the pulse detector doesn't work properly (my program detects that there is indefinite propagation). This is my program's detection of a well known phenomenon with flip flops called the race around condition. I thought it was really cool that my program runs into this problem just as real logic gate setups run into this problem because it shows that my program is pretty accurate with its calculations.
![](https://i.gyazo.com/4171b001cb689d643670310cc3304806.gif)

**Master-Slave Flip-Flop**

![](https://i.gyazo.com/f9c13f521d577865e0ba0b33ab8954e1.gif)

## Adding Entities
By clicking on any object in the left side, you can place it on your cursor so that you can left click anywhere in the circuit to add it. It shows a gray display to indicate that it is a preview entity and not actually in the circuit until you left click. Before you actually add the entity, you are able to modify its properties using the table in the bottom left. You can also "re-add", or duplicate entities, by selecting them (left clicking on them) and pressing CTRL+D,

![](https://i.gyazo.com/2083b2d31aef817e58caa1cdffe98aa6.gif)

## Wiring
By left clicking and dragging on any input node, output node, or Wire, you can create new wires. I coded the program to use a recursive path finding algorithm to try and find a best fit solution for connecting two arbitrary locations together, so sometimes multiple wires are created if a straight line isn't drawn. Wires automatically know to not go into invalid locations (invalid entities will be explained later)

![](https://i.gyazo.com/7422513aa5d72352b3c02fb336924683.gif)

(Below) If you press right click while pulling/dragging wires, it will "drop" the currently drawn wires down, and start drawing from the point where you left off! 

![](https://i.gyazo.com/f9e2520d0b97f427950e25283dc31a90.gif)

**A closer look into drawing wires: the color indicator**

If you take a look at the image below, you can see that there is a circular indicator that lets you know that you are able to add/delete wires here. The color of the inner circle of this indicator will change depending on where your cursor is. 
* Red means that you can only delete wires at this location (most likely because the max number of wires is connected here).
* Yellow means that you can either add or delete wires here, depending on which direction you drag. This usually occurs at wire junctions where the end points of 3 or more wires meet. 
* Green means that you can only add wires here. If you start clicking and dragging when the indicator is green, you can 'slide' it around all of the connected wires to move the point of creation around. Note that when doing this, the indicator will stay in the 'create only (green)' state until you let go of the mouse button.

![](https://i.gyazo.com/3e4ce93c6a379573c786b8a9739365dc.gif)

**A closer look into drawing wires: previewing changes**

As you create new wires, before you even 'commit' the changes (haha GitHub pun) by letting go of the mouse button, the result of those changes will be previewed by my program. This is super helpful because you can see how the circuit might change or even break as a result of your changes and it saves you the hassle of having to wait until you actually added the wire to see the result.

![](https://i.gyazo.com/0f1ffb7a89322e87fc940ff336fa9e59.gif)

## Power Statuses and Error Handling

![](https://i.gyazo.com/877fa85d213e8daf2f3b584dfae8865d.png)

**From left to right, the power statuses that are shown: Zero, One, Floating, Discrepancy Error, Race-Around Error, Floating Error, Undetermined**

**Zero, One, and Floating**

The 0 and 1 power statuses are the ones you should be seeing the most when you are using this program. They indicate that your gates have been wired properly with no outstanding errors (although, with sequential circuits, you may run into errors depending on the state of the inputs). These power statuses are there to simply show a difference between the on state and the off state of the wires. If you are using transistors or you have set your gate outputs to floating, then it is also okay to see some floating point (dark blue) wires here and there.

The floating power status occurs when wires are connected to some type of input but they aren't connected to an output. Logic gate inputs without any wires connected are also considered to be in the floating state (which is why the inputs are dark blue before you connect the gate!). Floating wires can also occur if you are using transistors. The output of transistors is either 'floating' or whatever power status is connected to the _collector_ (top_, depending on the current status of the _base_ (left) and whether it is an N or P type transistor

**Example of P-Type transistors outputting the 'floating' status when their base is '0'**

![](https://i.gyazo.com/8b14d0f25ae18673db0dfc67bd4e82c0.gif)

**Discrepancy Error**

The Discrepancy Error (dark red) power status will occur if you have a set up in which 2 different power statuses are capable of being put on the same wire (with the exception of floating). For example, connecting two input blocks together will always result in a discrepancy error. This is because at any time, it is possible for the input blocks to be in two different states (i.e input A could be trying to put '1' on wire C, and input B could be trying to put '0' on wire C, which is a discrepancy). Even if the connected inputs are not _currently_ in disagreeing states, the discrepancy error will still occur because it is _possible_ for them to be in disagreeing states. The reason for this is because I want the errors in this program to be  pre-emptive as opposed to reactive, for the best user experience.

**Race-Around Error**

The Race-Around Error (bright red) power status will occur if the program detects that the power _has_ propagated or _will_ propagate in an infinite loop. If you connect a logic gate output to one of its own inputs, then the program preemptively knows that the power _will_ infinitely propagate. If a you make a more complex set up where it goes through 1 or more other gates before coming back to itself, then it is no longer a preemptive error and it can only be detected when the error is caused. Please note that there are _valid_ set ups in which a logic gate depends on its own state in some way (these are called sequential circuits, and the flip flops shown at the beginning of this page are set up this way). 

**Example of preemptive race around detection (left) and reactive race around detection (right). Notice how the set up on the right 'looks' normal (all green wires) until I poke the input!**

![](https://i.gyazo.com/efa4042135b4677ebacf6f70536a962c.gif)

**Floating Error**

The floating error power status is what occurs on the output of a logic gate if it doesn't have any 'relevant' power statuses affecting its inputs. By 'relevant' power statuses I mean '1' and '0'.

![](https://i.gyazo.com/e46108a29816bba15f9cb639ce5b8868.gif)

In the above image, you can see that this logic gate has 5 inputs connected to it that are considered irrelevant (non 1 or 0). The instant that I make one of the wires relevant by changing it to a 1 or 0, the logic gate output works properly. In essence, you can see that any input that isn't 0 or 1 is completely ignored by the logic gates in this program. 

## Poking Inputs

By pressing P on any Input Block in the circuit, it will 'poke' or toggle its state to the opposite of whatever state it is currently in.

![](https://i.gyazo.com/1ac14436f954d9292828b8206c6eef0e.gif)

**Testing all possible input values**

As us Computer Science enthusiasts know, the number of different values that can be represented with n binary digits is 2 to the power of n. Similarly with logic gates, if you have n binary inputs then there are going to be 2^n possible input combinations in the truth table. How can we look at all of these automatically without doing all the work? In my program, the solution to this is to select the inputs in the order of MSB to LSB (you don't have to select them with order in mind, but if you do, it will look prettier and will 'count up' like a real binary number from 0-2^n). After selecting them, press P anywhere and it will automatically start poking them!  

![](https://i.gyazo.com/f53ee25a3be14f1cbc3f24f54f89d00d.gif)

The above demonstration only shows this with 2 inputs, but like I said this can be expanded and will have exponential numbers of possibilities the more bits you add:

![](https://i.gyazo.com/69e880a9a1df5c05b48e236263860240.gif)

## Selecting Entities | Operations on Selected Entities
Entities can be selected by left clicking on them. You can also select multiple entities by holding shift and left clicking on any entities you want to add to the selection. You may also click and drag on empty space to start creating a selection box. If you hold shift and start creating a selection box, it won't de-select your current selection and instead the newly selected entities will be added to the selection. Pressing escape will de-select the entities. Pressing CTRL+D will duplicate the selection. Left clicking and dragging any entity in the selection will move the entire selection. This can also be done with the arrow keys.
![](https://i.gyazo.com/c5c0e33f2d8ef1ec5d3bb8985d387dab.gif)

**The Property Table**

The Property table on the bottom left will inherit any shared traits of selected entities. For example, the GateAND, GateOR, and GateXOR all have a property called 'num inputs' so if you select multiple logic gates, you can modify this property for all of them at the same time since they share this traits. _All_ entities in the selection must have a given trait in order for it to show up in the property table. Any property modification can be undone with CTRL+Z or using the edit menu.

**Property Table Hotkeys**

The following are shortcuts that you can use on selected entities to quickly change properties
* **R** will rotate anything in the selection with the 'facing' property
* **+/-** will change the size of any entity with the 'size' property
* **2-9** the number keys will change the number of inputs of any entity with the 'num inputs' property
* **N** will negate the input or output of any logic gate in the selection (this isn't technically a visible property)
* **ARROW KEYS** will move the selection (entity location is also not technically a visible property)

Below is a demonstration of the property hotkeys being used (note the property table changing as I press keys)

![](https://i.gyazo.com/17d2abf2a2e4298e415da848a6846473.gif)

# Inspiration for this Project

I could not talk about my inspiration for this project without starting with my Computer Organization class that I took in Freshman year of college. In this class we learned about logic gates and circuit diagrams and how they were implemented in computers to make them do the amazing things that they do. We did not go super in depth in the class, but we learned about the principal logic gates and how they work, as well as learning about simple CLC and SLC circuits. The tool that we used for designing and simulating logic gates in class was Logisim, by Dr. Carl Burch. Logisim is an amazing program that has great capabilities for simulating circuits and looking at the truth diagrams. In Logisim you could even enter a boolean expression and the program will automatically generate logic gates that correspond to that equation. I was very interested in this type of program and I also wanted to find something that would be really hard to code. I thought to myself, "what would be a better than trying to make a logic gate simulator of my own?". So I took everything that I liked and everything that I didn't like about Logisim and I thought of a plan to make my own basic logic gate simulator. There were a lot of things that I wished to do differently than Logisim: I wanted to make it easier to use and feel less clunky. In logisim it was hard to pan the screen over or zoom in and out as there were no hotkeys. And when you adjusted the zoom/scale, it wouldn't center on your screen. I wanted to make a better recursive algorithm for drawing wires and I wanted it to preview changes better when wires were added/deleted. I wanted to utilize JavaFX's antialiasing as much as possible to make the gate drawings look smoother and cleaner. I wanted to have the ability to redo changes. I also really wanted to code a power calculation algorithm that ignored errors as opposed to passing the errors down. All of these quality of life desires that I wanted to exist in a program helped drive me to make a program of my own.

Coding this Logic Gates project was the _perfect_ program for me to test the limits of my programming ability. I would say that I've gotten stumped about 30 different times when coding this project (look at the 56 commits to this repository... half of them are me fixing some efficiency issue that I caused), but every single time I ran into some catastrophic error I found some way to fix it and it has motivated me to keep on adding more and more stuff to the project. This project has been the best learning experience that I've ever had with programming, almost as much as some of my classes at school. The reason why I say this is because I learned the importance of time complexity and efficient algorithms in the hardest way with this program, and that was through failure. Almost every idea I had when I started coding this back in November 2019 did not have efficiency in mind. As a result of that, when I was halfway through coding it, the time complexity started to catch up to me. If I added more than 150 elements to the circuit, there would be catastrophic amounts of lag when creating new wires and objects. I thought to myself, why????? Then I realized that using a ArrayList to track all of your entities, and using an n squared comparison algorithm to find out if they intercept isn't efficient at ALL.... I had to learn as many tricks as I could to get the program to where it is now. I realized how many tedious things I had to do to speed up operations, such as making it so removing entities didn't have to shift elements in the entity list (worse case O(n-1)). I had to find a way to make it so only the on screen entities are rendered, but I couldn't do that using a list, because what, am I supposed to iterate through every entity that exists when I'm only looking at a few? There were so many small but huge issues like that in my program that I had to sit there and think about for hours on end to find a solution. To get rid of the n squared for entity intercepting, I realized that I had to have a 2D array of linked lists 'behind' the grid of my program so that at any grid point, I can find out what entities have interception entries at that location. This made it so that to find out what entities another entity A intercepts, it only has to iterate through A's intercepion points and look at the other entities that have entries in the 2D array at that location. For the rendering of entities, I took inspiration from minecrafts 'chunks'. 'Behind' my 2D array that is 'behind' the grid points of the map, I had to have ANOTHER 2D array that segmented the map into even bigger areas (16x16 grid points) to easily find out what entities are on the screen with a lower time complexity. My power status calculation algorithm used to be global at first, meaning that one change to one wire in the top left of the map would have to reset the power statuses of EVERY wire in the map including the bottom right. I had to find a way to code it locally so a small change in one place didn't cause extreme overhead in the program. These are just a FEW of the efficiency errors that I can think of from the top of my head. Not only did I run into multitudes of efficiency errors that I had to fix, but I also ran into every other error in the book such as null pointers, strange interactions because I didn't code .equals right or used == when I shouldn't (or used .equals when I SHOULD use ==), StackOverflowExceptions up the kazoo because SO MANY of the algorithms in this program use recursion to function. You name the error and I've gotten stumped by it in this program. But I am so happy that I did, because I feel like I have been able to learn SO much in the 13 months that I've been working on this program, which is the reason why I feel like the learning experience is comparable to some of my classes.