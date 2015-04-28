### Prerequisites 

The Atomic Editor is very easy to build and requires minimal setup.  You'll need Visual Studio 2013 from Microsoft and CMake: [http://www.cmake.org/download](http://www.cmake.org/download)

### Step 1: Clone and generate the Visual Studio solution

Open a command prompt and clone the Atomic Game Engine source and examples repositories.

    git clone https://github.com/AtomicGameEngine/AtomicGameEngine
    git clone https://github.com/AtomicGameEngine/AtomicExamples

Make a build directory, change directory to it, and run cmake.

    mkdir AtomicGameEngine-build
    cd AtomicGameEngine-build
    cmake ../AtomicGameEngine -G "Visual Studio 12 2013 Win64" -DATOMIC_BUILD_2D=0

This will generate an the Visual Studio solution which you can now open.

[[images/build/vs2013/commandlinestuff.png]]

### Step 2: Build the Solution

Navigate to your build folder and open Atomic.sln

[[images/build/vs2013/open_solution.png]]

Once opened, select Build Solution from the Build menu

[[images/build/vs2013/build_solution.png]]

### Step 3: Run the Editor and activate

Once built, select the Atomic Editor as the current project and run it by pressing CTRL-F5 or selecting Start without Debugging from the Debug menu

[[images/build/vs2013/run_atomic_editor.png]]

If you have not activated, you will need to activate using your product key.  You can get a free product key from the [Atomic Game Engine Store](https://store.atomicgameengine.com/site)

[[images/build/vs2013/product_activation.png]]

### Step 4: Open the Physics Platformer example

From the Welcome Screen, select **Open Project** and navigate to your clone of the Atomic Examples, choose the Physics Platformer example

[[images/build/vs2013/open_physics_platformer.png]]

The Platformer will open in the editor

[[images/build/vs2013/Platformer_Loaded.png]]

### Step 5: Press Play!

You are now ready to start developing using your custom build of the Atomic Editor, press play!

[[images/build/vs2013/platformer_running.png]]
