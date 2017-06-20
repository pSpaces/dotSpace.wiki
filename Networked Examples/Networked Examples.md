This section will contain the basic examples, covering usage of the tuple space as a networked datastructure and agents as lightweight processes that access the shared resource.

### Getting started
To try the examples you can either download the complete source and recompile them, or download the compiled versions from the following link: <a href="https://github.com/pSpaces/dotSpace/releases">Latest-release</a>.
However, please note that the compiled versions might not run using mono.

<br/>

## Example5 - Hello
This example show how to setup a networked application using a [SpaceRepository](SpaceRepository-Class) and a [RemoteSpace](RemoteSpace-Class). The agent then obtains access to the space through a connection.

#### Syntax
* Using .NET type the following in the command line: *Example5.exe <name>*, where \<name> is a single parameter.
* Using Mono type the following in the command line: *mono Example5.exe <name>*, where \<name> is a single parameter.

<br/>Running the program with the following parameters:
```bash
Example5.exe Turing
```
will give the following output:

```bash
Hello student!
Turing, you are attending course 02148
```

<br/>

## Example6 - Dining Philosophers
This example show how to implement a solution to the [Dining philosophers problem](https://en.wikipedia.org/wiki/Dining_philosophers_problem).

#### Syntax
* Using .NET type the following in the command line: *Example6.exe*.
* Using Mono type the following in the command line: *mono Example6.exe*.

<br/>Running the program:
```bash
Example6.exe
```
will give the following output:

```bash
...
Bob: I AM EATING WITH BOTH MY HANDS: 3
Done eating: 3
Bob: I AM EATING WITH BOTH MY HANDS: 3
Done eating: 3
Bob: I AM EATING WITH BOTH MY HANDS: 3
Done eating: 3
Bob: I AM EATING WITH BOTH MY HANDS: 3
Done eating: 3
Bob: I AM EATING WITH BOTH MY HANDS: 3
Done eating: 3
Alice: I AM EATING WITH BOTH MY HANDS: 1
Done eating: 1
Homer: I AM EATING WITH BOTH MY HANDS: 5
Done eating: 5
Alice: I AM EATING WITH BOTH MY HANDS: 1
Done eating: 1
Bob: I AM EATING WITH BOTH MY HANDS: 3
Done eating: 3
Bob: I AM EATING WITH BOTH MY HANDS: 3
Homer: I AM EATING WITH BOTH MY HANDS: 5
Done eating: 5
Done eating: 3
Bob: I AM EATING WITH BOTH MY HANDS: 3
Done eating: 3
Alice: I AM EATING WITH BOTH MY HANDS: 1
Done eating: 1
Alice: I AM EATING WITH BOTH MY HANDS: 1
Dave: I AM EATING WITH BOTH MY HANDS: 4
Done eating: 4
...
```

<br/>

## Example7 - Ping Pong
This example shows how to pass a tuple back and forth between two agents. In this case the tuple holds the string value "ping" or "pong" and the number of times the tuple has been exchanged.

#### Syntax
* Using .NET type the following in the command line: *Example7.exe*.
* Using Mono type the following in the command line: *mono Example7.exe*.

<br/>Running the program with the following parameters:
```bash
Example7.exe
```
will give the following output:

```bash
<pong,1>
<ping,2>
<pong,3>
<ping,4>
<pong,5>
<ping,6>
<pong,7>
<ping,8>
<pong,9>
<ping,10>
<pong,11>
<ping,12>
<pong,13>
<ping,14>
<pong,15>
<ping,16>
...
```

## Example8 - Producer Consumer
This example show how to implement a solution to the [Producer-Consumer problem](https://en.wikipedia.org/wiki/Producer%E2%80%93consumer_problem).
The program implements one producer agent, and three types of consumer agents: Food, Drug and Any.

#### Syntax
* Using .NET type the following in the command line: *Example8.exe*.
* Using Mono type the following in the command line: *mono Example8.exe*.

<br/>Running the program:
```bash
Example8.exe
```
will give the following output:

```bash
Alice adding items to the grocery list...
Alice adding milk(1)
Alice adding soap(2)
Alice adding butter(3)
Dave shopping 2 units of soap...
GOING SHOPPING:
Bob shopping 1 units of milk...
Bob shopping 3 units of butter...
```