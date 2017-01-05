[Back to Cookbook](Atomic-Cookbook)

# Preparing a project for an external editor

* Create a new TypeScript project in the Atomic Game Engine
* Click _“Developer -> Plugins -> TypeScript -> Create External Editor Project"_ This will generate a tsconfig.json file and copy over the latest Atomic.d.ts into your project directory

## Using Atom as an external editor

* You will need a copy of the Atom editor: [https://atom.io/](https://atom.io/)
* Also, you will need the TypeScript extension: [https://atom.io/packages/atom-typescript](https://atom.io/packages/atom-typescript)
* After creating a TypeScript project in the Atomic Game Editor, open up Atom and then open the root of your project directory.
* Now you should be able to edit your TypeScript and add new scripts in Atom.  To Build, press F6

Additionally, you can use a linter to help identify some style and best practice violations in your code:  
[https://atom.io/packages/linter](https://atom.io/packages/linter)  
[https://atom.io/packages/linter-tslint](https://atom.io/packages/linter-tslint)  

## Using VSCode as an external editor

* You will need a copy of VSCode: [https://code.visualstudio.com/](https://code.visualstudio.com/)
* After creating a TypeScript project in the Atomic Game Editor, open up VSCode and and then open the root of your project directory.
* You will need to configure a Task Runner by selecting _“Tasks: Configure Task Runner”_ in the Command Palette (Ctrl/CMD + Shift + P)
* Select _“TypeScript: tsconfig.json”_ in the task runners available
* Now you should be able to edit your TypeScript and add new scripts in VSCode.  To Build, press Ctrl/CMD+SHIFT+B

Additionally, you can use a linter to help identify some style and best practice violations in your code: [https://marketplace.visualstudio.com/items?itemName=eg2.tslint](https://marketplace.visualstudio.com/items?itemName=eg2.tslint)