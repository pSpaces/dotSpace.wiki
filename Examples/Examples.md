This tutorial will elaborate on the provided examples.

### Getting started
To try the examples you can either download the complete source and recompile them, or download the compiled versions from the following link: <a href="https://github.com/pSpaces/dotSpace/releases">Latest-release</a>.
However, please note that the compiled versions might not run using mono.

<br/>

### Example1 - Hello
This example show how to setup a simple application using an agent.

#### Syntax
* Using .NET type the following in the command line: *Example1.exe <name>*, where <name> is any name.
* Using Mono type the following in the command line: *mono Example1.exe <name>*, where <name> is any name.

<br/>Running the program with the following parameters:
```bash
Example1.exe Turing
```
will give the following output:

```bash
Hello student!
Turing, you are attending course 02148
```

<br/>

### Example2 - Dining Philosophers
This example show how to implement a solution to the [Dining philosophers problem](https://en.wikipedia.org/wiki/Dining_philosophers_problem).

#### Syntax
* Using .NET type the following in the command line: *Example2.exe*.
* Using Mono type the following in the command line: *mono Example2.exe*.

<br/>Running the program:
```bash
Example1.exe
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

### Example3 - Ping Pong
This example shows how to pass a tuple back and forth between two agents. In this case the tuple holds the string value "ping" or "pong" and the number of times the tuple has been exchanged.

#### Syntax
* Using .NET type the following in the command line: *Example3.exe*.
* Using Mono type the following in the command line: *mono Example3.exe*.

<br/>Running the program with the following parameters:
```bash
Example3.exe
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