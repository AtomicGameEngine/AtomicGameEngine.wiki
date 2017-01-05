![](https://raw.githubusercontent.com/wiki/AtomicGameEngine/AtomicGameEngine/images/repo/scripting/basics-scripting-in-csharp/header.png)

## Basic scripting in CSharp

In this article, we'll be using C# to move a [node](node) at runtime when a key is pressed on the keyboard.<br/>
Before we dive in, make sure you've got what is needed to proceed with C#: <br/>

**1) A copy of Visual Studio 2015 or 2017 RC** (with C# features installed) <br/>
**2) A project in the Atomic Game Engine** (read more [here](https://github.com/AtomicGameEngine/AtomicGameEngine/wiki/The-Atomic-Editor#creating-a-new-project))

----
### So, how does it work?
When working with code, you're either working with **Scripts** or *Logic* **Components**. Where you'd usually use Scripts with the back-end of your project, Logic Components are used as attachments to nodes. You can read more about components in general [here](components). <br/>
In this article, we will create a Logic Component and attach it to a node. In that Logic Component, we will instruct the node to move position when a key is pressed on the keyboard.

----
### Getting started
I created a project in the Atomic Game Engine using the Basic3D example. You may do so also, but you can use any other project as well. <br/>
<img src="https://raw.githubusercontent.com/wiki/AtomicGameEngine/AtomicGameEngine/images/repo/scripting/basics-scripting-in-csharp/projectOverview.png" vspace="25"> <br/>
<img src="https://raw.githubusercontent.com/wiki/AtomicGameEngine/AtomicGameEngine/images/repo/scripting/basics-scripting-in-csharp/createComponent.PNG" align="left" width="312" vspace"10">**Creating a new component**<br/> Now, in the [Project Section](https://github.com/AtomicGameEngine/AtomicGameEngine/wiki/The-Atomic-Editor#opening-a-project), right click on `Resources > Components` and click `Create Component`. You will be prompted to name this new component of yours. In this case I'll name mine "moveChest", but you may call it whatever you like. Where it says `Component Template`, make sure to pick `Basic - C#`, as that'll be the language we'll be working with. 

----

<img src="https://raw.githubusercontent.com/wiki/AtomicGameEngine/AtomicGameEngine/images/repo/scripting/basics-scripting-in-csharp/componentAdded.png" align="left">
**Opening it in Visual Studio**<br/>The Project Section should now list the newly created component in the folder you created it in (in my case, it is the `Components` folder). Visual Studio might also have opened your new component up automatically since this type of component is a `.cs` file. If not, click on the component in the Project Section, and Visual Studio will boot it up for ya.

----

### Start coding
Now that our component is ready to use, let's start coding. Since we chose the `Basic - C#` template, the code should currently look like this: <br/>
```
using System;
using AtomicEngine;

public class Component : CSComponent
{

    void Update(float timeStep)
    {

    }

}
```
If you're just a bit familiar with programming, you'll have an idea of what's up here. But if you do not, fear not, it's not as bad as it looks. Don't worry too much about what is going on here, we'll be focusing mostly on what happens here: <br/>
```
void Update(float timeStep)
    {

    }
```
Whatever goes inside these two curly braces "`{ }`" will be updated at every frame at runtime - which basically means all the time. So let's add instructions inside of here that, all the time, checks if a key is being pressed - and if so, then moves the node that this component is attached to (we will attach this component to a node later on). <br/><br/>
But first of all, we need to tell Atomic what keyboard input is. And this doesn't have to happen every frame, so let's add that line of code just above where it says `void Update(float timeStep)`. <br/>
```
Input input = AtomicNET.GetSubsystem<Input>();
```
So your code should look something like this now:
```
using System;
using AtomicEngine;

public class Component : CSComponent
{
    Input input = AtomicNET.GetSubsystem<Input>();
    void Update(float timeStep)
    {

    }

}
```
`Input` is a type of variable, just like an integer or a float. Then we name that variable `input`, and that variable is equal to an internal subsystem called `Input`. When we access this variable, it will allow us to access that subsystem, and then use its functions - checking whether a key is down or not, for example. <br/><br/>
Now, inside of the `void Update(float timeStep)` curly braces, let's make magic happen. First, we need to check whether or not a key is being held down on the keyboard:
```
if ( input.GetKeyDown(Constants.KEY_D) )
        {

        }
``` 
Here, we access the variable named `input` we just created, and access one of its functions called `GetKeyDown`. This function checks whether a key is being held down or not - there is also another function called `GetKeyPress`, but that only returns true once, while `GetKeyDown` keeps returning true while a key is being held down. <br/>
Then we access something called `Constants` and specify the keyboard key we would like to monitor - in this case, the "D" key.