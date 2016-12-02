![](https://s14.postimg.org/vrmefjfbl/debugbuild_header.png)

# Debug Development Builds

If you're keen on it, you can build the Atomic Game Engine for yourself. <br/>
A development build pulls resources from the source tree, which is convenient when working on the Atomic Editor.  Development builds can also be used to debug Atomic projects. <br/>

**Jump to:** [QTCreator on Linux and macOS](https://github.com/AtomicGameEngine/AtomicGameEngine/wiki/How-to-set-up-a-Debug-Development-Build#setting-up-a-development-build-with-qtcreator-linux--macos-) <br/>
**Jump to:** [Visual Studio on Windows](https://github.com/AtomicGameEngine/AtomicGameEngine/wiki/How-to-set-up-a-Debug-Development-Build#setting-up-a-development-build-with-visual-studio-20152017-on-windows-)

## Clone the repository (for all platforms) <br/>

Before we can build the engine, we need to clone the [repository](https://github.com/AtomicGameEngine/AtomicGameEngine) recursively. To do this, you must have `git` installed. <br/>
To clone the repository, use this command: <br/>
```
git clone --recursive https://github.com/AtomicGameEngine/AtomicGameEngine
```

## Setting up a development build with QTCreator [Linux & macOS] <br/>
**Install QTCreator** <br/>
First, you need to download and install QTCreator. You can get it @ [https://www.qt.io/download/](https://www.qt.io/download/). <br/> You may install it without a runtime, since it won't be necessary in this case.

**Configure the project** <br/>
Open QTCreator and select `File > Open File or Project`. <br/>
<img src="https://s15.postimg.org/mvkswqegb/open_QT.png" vspace="10"> <br/>
Navigate to the root of the repository you just pulled down, and open `CMakeLists.txt`. <br/>
<img src="https://s13.postimg.org/s9wv2n4lz/select_CMake_Lists.png" vspace="10"> <br/>
At this point, leave everything as-is and click `Configure Project`. <br/>
Wait until QT is finished setting up the project for you. Now, in order to speed up compilation time, navigate to `Project > Build Steps` and add the `-j4` argument. <br/>
<img src="https://s11.postimg.org/h95cl1os3/ezgif_com_video_to_gif_1.gif" vspace="10"> <br/>
**Start debugging** <br/>
Select `Debug` and choose `Atomic Editor` in the lower left of QTCreator. <br/>
<img src="https://s12.postimg.org/jq48jhl3x/select_Debug.png" vspace="10"> <br/>
Build the project by navigating to `Build > Build All` or using `CMD`/`CTRL + SHIFT + B`.
<img src="https://s11.postimg.org/ce0wmwvqb/image.png" vspace="10"> <br/>
Navigate to whatever file you'd like to debug and create a *breakpoint* by clicking a line of code in the left gutter.
<img src="https://s15.postimg.org/br8zb4fnv/breakpoint.png" vspace="10"> <br/>
Finally, you can start debugging the engine by navigating to `Debug > Start Debugging` or using `F5`. <br/>
<img src="https://s11.postimg.org/9e2rggxv7/startdebugging.png" vspace="10"> <br/>
QTCreator should start debugging for you, and once the breakpoint has been hit, you will be able to inspect variables and view the callstack. <br/>
<img src="https://s15.postimg.org/cgdecfa3f/local_Callstack.png" vspace="10"> <br/>
You can also debug an Atomic project by launching the editor in player mode. To do so, select the `Project` tab on the left and under the `Run` settings, add the `--player` and `--project` flag followed by the absolute path to your project. Ensure that you have loaded the project at least once into the editor first, to generate the cache. <br/>
<img src="https://s18.postimg.org/d61trllh5/run_Settings.png" vspace="10"> <br/>

## Setting up a development build with Visual Studio 2015/2017 on Windows <br/>
**Install Visual Studio** <br/>
You may either install Visual Studio 2015 or 2017 - they can both be downloaded @ [https://www.visualstudio.com/downloads/](https://www.visualstudio.com/downloads/). In the installer, make sure to install a C++ compiler as well. <br/>
Additionally, you also need to download and install CMake which can be downloaded @ [https://cmake.org/download/](https://cmake.org/download/). In the installer, make sure you allow it to add itself to `PATH`. <br/>

**Configure the project** <br/>
Open `cmd` and change directory to the root of the repository you just pulled down:
```
cd C:\Users\User\path_to_repository
```
Now, type in `CMake_VS2015.bat` or `CMake_VS2017.bat` depending on the version of Visual Studio you have. <br/>
<img src="https://s13.postimg.org/i88rv5zrb/firstcommands.png" vspace="10"> <br/>
When it's finished, it'll have created a new folder for you in the same location as the root repository folder. From here, open `Atomic.sln` with Visual Studio. <br/>
<img src="https://s11.postimg.org/byakdgnhv/directory.png" vspace="10"> <br/>
Once the solution is prepared for you, set `AtomicEditor` as the startup project. <br/>
<img src="https://s14.postimg.org/od4ik3box/startup_Project.png" vspace="10"> <br/>
Build the solution by navigating to `Build > Build Solution` or using `F6`. <br/>
<img src="https://s17.postimg.org/gkollg3of/build_Solution.png" vspace="10"> <br/>

**Start debugging** <br/>
Once the build is complete, open the source file you want to debug and set a *breakpoint* by clicking on a line of code in the left gutter. <br/>
<img src="https://s14.postimg.org/nddsszn2p/set_Breakpoint.png" vspace="10"> <br/>
Now, you can start debugging the project by navigating to `Debug > Start Debugging` or using `F5`. <br/>
<img src="https://s12.postimg.org/ajhky9lcd/start_Debugging.png" vspace="10"> <br/>
Visual Studio should now start debugging the engine. Once the breakpoint has been hit, you'll be able to inspect variables and view the callstack. <br/>
<img src="https://s15.postimg.org/rsnhpxz0r/local_callstack.png" vspace="10"> <br/>
You can also debug an Atomic project by launching the editor in player mode. To do so, navigate to the project properties and add the `--player` and `--project` flag followed by the absolute path to your project. Ensure that you have loaded the project at least once into the editor first, to generate the cache. <br/>
<img src="https://s18.postimg.org/jq4izljfd/project_Arguments.png" vspace="10">

