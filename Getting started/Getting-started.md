This tutorial will guide you to setup your environment so you can use dotSpaces for your very own project.
You can chose to either work directly with the binaries using the nuget packet manager, or download the complete source and compile it yourself.
Both can be obtained from the following link: <a href="https://github.com/pSpaces/dotSpace/releases">Latest-release</a>. You can also obtain the sources by cloning the github repository [dotSpaces](https://github.com/pSpaces/dotSpace). If you want to work with the examples, you must download their source code.

## Using dotSpaces with Windows, Linux and Mac
You are free to chose from either [Visual Studio](https://www.visualstudio.com/) or [MonoDevelop](http://www.monodevelop.com/). Both are freely available, and run on all platforms.
However, if you are running Linux or Mac then you have to rely on *Mono*, whereas Windows natively runs *.NET* and can optionally run *Mono*.
You are even able to develop crossplatform, as both Visual Studio and MonoDevelop integrate seamlessly. I.e. developing a project on Windows using *Visual Studio* is fully executable on a Mac using *MonoDevelop* and *Mono*.

The following links can be used for downloading the development environment:<br/>
* [MonoDevelop](http://www.monodevelop.com)
* [Visual Studio for Linux/Mac](https://www.visualstudio.com/vs/visual-studio-mac)
* [Visual Studio for Windows](https://cn.inside.dtu.dk/cnnet/Software)

## Creating a new project using dotSpaces
The following section will illustrate how to get started with dotSpaces using Visual Studio 2015. Please note that minor discrepancies might occur with different versions of Visual Studio. This tutorial should also be somewhat applicable with MonoDevelop.

1) Start Vistual Studio 

2) Select *File* &rarr; *New* &rarr; *Project*

![alttext](Images/newproject1.png)

**A window opens and prompts you to select a project type.**

3) In the left pane, select *Visual C#* &rarr; *Windows*, then in the right pane select *Console Application*

![alttext](Images/newproject2.png)

4) Name your project. e.g. 'Hello World'
5) Select a suitable path for storing your project
6) Select a name for your solution. e.g. 'TupleSpaces-101'

**You have now created a simple console application, in order to proceed with dotSpaces we need to add a reference to the binaries.**

7) To the right in the *Solution Explorer* pane, expand the project. 
8) Then right click on the *Manage Nuget Packages* and select *Add Reference*.

![alttext](Images/addpackage2.png)

9) Select 'Browse' and write 'sotSpace' in the listbox below.
10) Select the 'dotSpace by Shane McLean' and press 'Install'

![alttext](Images/addpackage2.png)


## Testing the setup
To test that you have completed the above steps correctly, replace the existing class *Program* with the one below:

```cs
    class Program
    {
        static void Main(string[] args)
        {
            SequentialSpace dtu = new SequentialSpace();
            dtu.Put("Hello world!");
            ITuple tuple = dtu.Get(typeof(string));
            Console.WriteLine(tuple);
            Console.Read();
        }
    }
```

We also need to specify the namespaces that we access. This is done at the top of the source file.

```cs
using dotSpace.Interfaces.Space;
using dotSpace.Objects.Space;
using System;


```

Compile and run the program. You should hopefully see the following message in the console window: "<Hello world!>". 
If not, contact a TA or the teacher.

**You are now ready to work with dotSpace!**
