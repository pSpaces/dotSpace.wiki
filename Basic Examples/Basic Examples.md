This section will contain the basic examples, covering usage of the tuple space as a local datastructure and agents as lightweight processes that access the shared resource.

### Getting started
To try the examples you can either download the complete source and recompile them, or download the compiled versions from the following link: <a href="https://github.com/pSpaces/dotSpace/releases">Latest-release</a>.
However, please note that the compiled versions might not run using mono.

<br/>

## Example1 - Hello
This [Example](https://github.com/pSpaces/dotSpace/tree/master/Example1) show how to setup a simple application using an agent.
<br/> The initialization and startup is done in [Main.cs](https://github.com/pSpaces/dotSpace/blob/master/Example1/Program.cs), while the [Student.cs](https://github.com/pSpaces/dotSpace/blob/master/Example1/Student.cs) is the agent accessing the shared resource.

#### Syntax
* Using .NET type the following in the command line: *Example1.exe <name>*, where \<name> is a single parameter.
* Using Mono type the following in the command line: *mono Example1.exe <name>*, where \<name> is a single parameter.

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

## Example2 - Dining Philosophers
This [Example](https://github.com/pSpaces/dotSpace/tree/master/Example2) show how to implement a solution to the [Dining philosophers problem](https://en.wikipedia.org/wiki/Dining_philosophers_problem).
<br/> The initialization and startup is done in [Main.cs](https://github.com/pSpaces/dotSpace/blob/master/Example2/Program.cs), while the [Philosopher.cs](https://github.com/pSpaces/dotSpace/blob/master/Example2/Philosopher.cs) is the philosophers/agents struggling to eat the spaghetti only using their forks.

#### Syntax
* Using .NET type the following in the command line: *Example2.exe*.
* Using Mono type the following in the command line: *mono Example2.exe*.

<br/>Running the program:
```bash
Example2.exe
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

## Example3 - Ping Pong
This [Example](https://github.com/pSpaces/dotSpace/tree/master/Example3) shows how to pass a tuple back and forth between two agents. In this case the tuple holds the string value "ping" or "pong" and the number of times the tuple has been exchanged.
<br/> The initialization and startup is done in [Main.cs](https://github.com/pSpaces/dotSpace/blob/master/Example3/Program.cs), while the [PingPong.cs](https://github.com/pSpaces/dotSpace/blob/master/Example3/PingPong.cs) is the agent passing the message back and forth.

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

## Example4 - Producer Consumer
This [Example](https://github.com/pSpaces/dotSpace/tree/master/Example4) show how to implement a solution to the [Producer-Consumer problem](https://en.wikipedia.org/wiki/Producer%E2%80%93consumer_problem).
<br/> The initialization and startup is done in [Main.cs](https://github.com/pSpaces/dotSpace/blob/master/Example4/Program.cs).forth.
The program implements one producer agent in [Producer.cs](https://github.com/pSpaces/dotSpace/blob/master/Example4/Producer.cs), and three types of consumer agents in [Food.cs](https://github.com/pSpaces/dotSpace/blob/master/Example4/FoodConsumer.cs), [Drug.cs](https://github.com/pSpaces/dotSpace/blob/master/Example4/DrugConsumer.cs) and [Any.cs](https://github.com/pSpaces/dotSpace/blob/master/Example4/AnyConsumer.cs).

#### Syntax
* Using .NET type the following in the command line: *Example4.exe*.
* Using Mono type the following in the command line: *mono Example4.exe*.

<br/>Running the program:
```bash
Example4.exe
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