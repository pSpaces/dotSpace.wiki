This section will contain the three advanced examples.

## Getting started
To try the examples you can either download the complete source and recompile them, or download the compiled versions from the following link: <a href="https://github.com/pSpaces/dotSpace/releases">Latest-release</a>.
However, please note that the compiled versions might not run using mono, and running on Mac or Linux might require additional setup (See below).

#### Mac / Linux environment requirements
The terminal window size should be set to a **minimum** of 80 columns and 24 rows.

<br/>

## Custom Tuples
While the default [Tuple](Tuple-Class) class is versatile, it does not necessarily promote understanding of the domain its being used under. Developing more advanced programs than illustrated by the provided examples in sections [Basic Examples](basic-examples) and [Networked Examples](networked-examples), it often usefull to create domain objects that relate to the domain more clearly. In dotSpace, it is possible to create custom Tuple's that allows one to wrap the required properties of a tuple as domain properties. Please see section [ITupleFactory](ITupleFactory-Interface) for an example.

<br/>

## Pong 2.0
![alttext](Images/pong.png)
Pong 2.0 is a deriviation of the original [PONG](https://en.wikipedia.org/wiki/Pong). The game only implements a simple AI that plays against itself, leaving you to implement a playercontroller.
The rules are simple:
* One point is awarded for getting the pong behind the opponent's pad.
* The pong will change direction when hitting a surface.
* When changing direction, the outbound angle is the inverse of the inbound angle.
* Upon changing direction of the pong, a small random variation will be added.

The game can be run as either a local game or as a networked play with two opponents.

#### Syntax
The local version is found [here](https://github.com/pSpaces/dotSpace/tree/master/LocalPong).
* Using .NET type the following in the command line: *LocalPong.exe*.
* Using Mono type the following in the command line: *mono LocalPongs.exe*.

The networked version consists of a client found [here](https://github.com/pSpaces/dotSpace/tree/master/PongPlayer), and a server found [here](https://github.com/pSpaces/dotSpace/tree/master/PongServer).
* Using .NET type the following in the command line: *PongPlayer.exe \<param>* or *PongServer.exe*.
* Using Mono type the following in the command line: *mono PongPlayer.exe \<param>* or *mono PongServer.exe*.¨

<br/>where \<param> is either '1' or '2'.

*Please note, that mono might have problems running this program.*

<br/>Running the program:
```bash
LocalPong.exe
```
will show a similar view of the following:

![alttext](Images/pong2.png)
*The red o represent the pong, while the green | represent the player pad.*

#### Domain objects
The program(s) uses a class library [Pong](https://github.com/pSpaces/dotSpace/tree/master/Pong) containing multiple classes:
* [AIPlayer](https://github.com/pSpaces/dotSpace/blob/master/Pong/AIPlayer.cs), is the AI player controlling the pad.
* [EntityFactory](https://github.com/pSpaces/dotSpace/blob/master/Pong/EntityFactory.cs), creates custom tuples based on the entity type. See the example in [ITupleFactory](ITupleFactory-Interface).
* [EntityType](https://github.com/pSpaces/dotSpace/blob/master/Pong/EntityType.cs) is a definition of tuple types.
* [PongController](https://github.com/pSpaces/dotSpace/blob/master/Pong/PongController.cs), is the agent controlling the pong movement, and trajectory calculations.
* [PlayerInfo](https://github.com/pSpaces/dotSpace/blob/master/Pong/PlayerInfo.cs), [Position](https://github.com/pSpaces/dotSpace/blob/master/Pong/Position.cs), [Pong](https://github.com/pSpaces/dotSpace/blob/master/Pong/Pong.cs), are custom tuples.
* [View](https://github.com/pSpaces/dotSpace/blob/master/Pong/View.cs), is a console based presenter.

#### Remarks
While the local version run both the visual presentation, the execution of the individual players and the pong, the networked version does not.
In the networked version, the server is only responsible for the pong controller, while the clients both display the visual presentation and govern the AI player.

<br/>

## LifeForms
![alttext](Images/lifeforms.png)
Lifeforms is a small evolution game, based on the concept of John Conway's [Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life).
The concept is however expanded as each lifeform carries four genes, *Life*, *Visual Range*, *Maximum number of children*, and *Speed* that allows its offspring to evolve when mating.
The rules are simple:
* Gather food until a sufficient amount is reached, then find a mate.
* A lifeform is only a valid mate if its not directly related.
* A lifeform can only see other lifeforms and food within the *Visual Range*.
* For every action consume one food. If all food has been consumed, then reduce *Life* by 1.
* When *Life* is 0, the lifeform dies.
* If no mate or food is within the *Visual Range* then roam randomly.
* In order to eat food, the lifeform must be within a distance of 1.
* In order to mate with another lifeform B, the lifeform A must be within a distance of 1 with B.
* When mating with another lifeform, the offspring will derrive its genes from the parents paired with a mutation. This mutation can be either positive or negative.
* A lifeform may only reproduce the number of times specified by *Maximum number of children*.


The game itself can be run as a local or distributed application.

#### Syntax
The local version is found [here](https://github.com/pSpaces/dotSpace/tree/master/LocalLifeforms).
* Using .NET type the following in the command line: *LocalLifeforms.exe*.
* Using Mono type the following in the command line: *mono LocalLifeforms.exe*.

The networked version consists of a client found [here](https://github.com/pSpaces/dotSpace/tree/master/LifeformsClient), and a server found [here](https://github.com/pSpaces/dotSpace/tree/master/LifeformsServer).
* Using .NET type the following in the command line: *LifeformsClient.exe* or *LifeformsServer.exe*.
* Using Mono type the following in the command line: *mono LifeformsClient.exe* or *mono LifeformsServer.exe*.

*Please note, that mono might have problems running this program.*

<br/>Running the program:
```bash
LocalLifeforms.exe
```
will show a similar view of the following:

![alttext](Images/lifeforms2.png)
*The purple ¤ represent a lifeform, while the green @ represent food.*

#### Domain objects 
The program(s) uses a class library [Lifeforms](https://github.com/pSpaces/dotSpace/tree/master/Lifeforms) containing multiple classes:
* [View](https://github.com/pSpaces/dotSpace/blob/master/Lifeforms/View.cs), is a console based presenter.
* [LifeformDispatcher](https://github.com/pSpaces/dotSpace/blob/master/Lifeforms/LifeformDispatcher.cs), creates new offspring when lifeforms mate.
* [FoodDispenser](https://github.com/pSpaces/dotSpace/blob/master/Lifeforms/FoodDispenser.cs), creates new food when a given food item has been fully eaten, or spoil.
* [Lifeform](https://github.com/pSpaces/dotSpace/blob/master/Lifeforms/Lifeform.cs), governs AI of a given lifeform.
* [EntityFactory](https://github.com/pSpaces/dotSpace/blob/master/Lifeforms/EntityFactory.cs), creates custom tuples based on the entity type. See the example in [ITupleFactory](ITupleFactory-Interface).
* [Food](https://github.com/pSpaces/dotSpace/blob/master/Lifeforms/Food.cs), [LifeformStats](https://github.com/pSpaces/dotSpace/blob/master/Lifeforms/LifeformStats.cs), [Position](https://github.com/pSpaces/dotSpace/blob/master/Lifeforms/Position.cs), and [SpawnLifeform](https://github.com/pSpaces/dotSpace/blob/master/Lifeforms/SpawnLifeform.cs) are custom tuples.
* [EntityType](https://github.com/pSpaces/dotSpace/blob/master/Lifeforms/EntityType.cs) is a definition of tuple types.

#### Remarks
While the local version run both the visual presentation and the execution of the individual lifeforms, the networked version does not.
In the networked version, the server is responsible for the visual presentation while the clients merely govern the underlying lifeforms AI.


<br/>