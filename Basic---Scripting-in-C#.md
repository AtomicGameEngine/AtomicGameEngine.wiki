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
The Project Section should now list the newly created component in the folder you created it in. Visual Studio might also have opened your new component up automatically (since this type of component is a .cs file). If not, click on the component in the Project Section, and Visual Studio will boot it up for ya.