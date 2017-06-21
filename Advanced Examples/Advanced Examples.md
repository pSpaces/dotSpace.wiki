This section will contain the three advanced examples.

## Getting started
To try the examples you can either download the complete source and recompile them, or download the compiled versions from the following link: <a href="https://github.com/pSpaces/dotSpace/releases">Latest-release</a>.
However, please note that the compiled versions might not run using mono.

<br/>

## Custom Tuples
While the default [Tuple](Tuple-Class) class is versatile, it does not necessarily promote understanding of the domain its being used under. Developing more advanced programs than illustrated by the provided examples in sections [Basic Examples](basic-examples) and [Advanced Examples](advanced-examples), it often usefull to create domain objects that relate to the domain more clearly. In dotSpace, it is possible to create custom Tuple's that allows one to wrap the required properties of a tuple as domain properties. Please see section [ITupleFactory](ITupleFactory-Interface) for an example.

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

![alttext](Images/lifeforms2.png)
*The purple ¤ represent a lifeform, while the green @ represent food.*

The game itself can be run as a local or distributed application.
To run the game locally

