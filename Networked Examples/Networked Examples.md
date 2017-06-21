This section will contain the basic examples, covering usage of the tuple space as a networked datastructure and agents as lightweight processes that access the shared resource.

## Getting started
To try the examples you can either download the complete source and recompile them, or download the compiled versions from the following link: <a href="https://github.com/pSpaces/dotSpace/releases">Latest-release</a>.
However, please note that the compiled versions might not run using mono.

<br/>

## Example5 - Hello
This [Example](https://github.com/pSpaces/dotSpace/tree/master/Example5) show how to setup a networked application using a [SpaceRepository](SpaceRepository-Class) and a [RemoteSpace](RemoteSpace-Class). The agent then obtains access to the space through a connection.
<br/> The initialization and startup is done in [Main.cs](https://github.com/pSpaces/dotSpace/blob/master/Example5/Program.cs), while the [Student.cs](https://github.com/pSpaces/dotSpace/blob/master/Example5/Student.cs) is the agent accessing the shared resource.

#### Syntax
* Using .NET type the following in the command line: *Example5.exe \<param>*.
* Using Mono type the following in the command line: *mono Example5.exe \<param>*.

<br/>where \<param> is a any name.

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
This [Example](https://github.com/pSpaces/dotSpace/tree/master/Example6) show how to implement a solution to the [Dining philosophers problem](https://en.wikipedia.org/wiki/Dining_philosophers_problem).
<br/> The initialization and startup is done in [Main.cs](https://github.com/pSpaces/dotSpace/blob/master/Example6/Program.cs), while the [Philosopher.cs](https://github.com/pSpaces/dotSpace/blob/master/Example6/Philosopher.cs) is the philosophers/agents struggling to eat the spaghetti only using their forks. In this example, the agents are struggling to obtain access to the shared resources over a persistent tcp connection. All agents share the same connection in this example.

#### Syntax
* Using .NET type the following in the command line: *Example6.exe \<param>*.
* Using Mono type the following in the command line: *mono Example6.exe \<param>*.

<br/>where \<param> is either 'table' or 'philosopher'

<br/>Running the programs in each console:
```bash
Example6.exe table
Example6.exe philosopher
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
This [Example](https://github.com/pSpaces/dotSpace/tree/master/Example7) shows how to pass a tuple back and forth between two agents. In this case the tuple holds the string value "ping" or "pong" and the number of times the tuple has been exchanged.
<br/> The initialization and startup is done in [Main.cs](https://github.com/pSpaces/dotSpace/blob/master/Example7/Program.cs), while the [PingPong.cs](https://github.com/pSpaces/dotSpace/blob/master/Example7/PingPong.cs) is the agent passing the message back and forth. In this example the agents do not share the same tcp connection, but have an individual persistent tcp connection.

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
This [Example](https://github.com/pSpaces/dotSpace/tree/master/Example8) show how to implement a solution to the [Producer-Consumer problem](https://en.wikipedia.org/wiki/Producer%E2%80%93consumer_problem).
<br/> The initialization and startup is done in [Main.cs](https://github.com/pSpaces/dotSpace/blob/master/Example8/Program.cs).forth.
The program implements one producer agent in [Producer.cs](https://github.com/pSpaces/dotSpace/blob/master/Example8/Producer.cs), and three types of consumer agents in [Food.cs](https://github.com/pSpaces/dotSpace/blob/master/Example8/FoodConsumer.cs), [Drug.cs](https://github.com/pSpaces/dotSpace/blob/master/Example8/DrugConsumer.cs) and [Any.cs](https://github.com/pSpaces/dotSpace/blob/master/Example8/AnyConsumer.cs). All the agents in this example share the same [RemoteSpace](RemoteSpace-Class), but connections are created for each request. See [ConnectionMode](ConnectionMode-Enum) for a description of the different connections modes.

#### Syntax
* Using .NET type the following in the command line: *Example8.exe \<param>*.
* Using Mono type the following in the command line: *mono Example8.exe \<param>*.

<br/>where \<param> is either 'producer' or 'consumer'

<br/>Running the programs in each console:
```bash
Example8.exe producer
Example8.exe consumer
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