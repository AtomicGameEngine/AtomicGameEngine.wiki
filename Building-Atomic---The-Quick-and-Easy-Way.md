[[images/repo/setting-up-atomic/building-atomic-the-quick-and-easy-way/header.png]]

### Quick and Easy Way:

---

#### Windows
<img align="left" src="https://raw.githubusercontent.com/wiki/AtomicGameEngine/AtomicGameEngine/images/repo/setting-up-atomic/building-atomic-the-quick-and-easy-way/windowsIcon.png" height="40" hspace="8" vspace="0">
1) Make sure to have Visual Studio 2015 or 2017 installed with a C++ compiler and when using VS2015 have CMake on your PATH. <br/>
2) Clone the AtomicGameEngine repository recursively:
```
git clone --recursive https://github.com/AtomicGameEngine/AtomicGameEngine
```
3) Double click **Build_AtomicEditor.bat** in the root folder or use
```
Build_AtomicEditor.bat
```
If you're using Visual Studio 2017, use the ``--vs2017`` flag at the end of the command.
> You can add flags to this command - read more about that [here](https://github.com/AtomicGameEngine/AtomicGameEngine/wiki/Detailed-instructions-for-building-on-Linux#flags) <br/>

4) Your build of the AtomicEditor will be built in Artifacts/AtomicEditor.

---

#### Mac
<img align="left" src="https://raw.githubusercontent.com/wiki/AtomicGameEngine/AtomicGameEngine/images/repo/setting-up-atomic/building-atomic-the-quick-and-easy-way/macIcon.png" height="40" hspace="8" vspace="0">
1) Install XCode and CMake, making sure CMake is on your path  
2) Clone the AtomicGameEngine repository recursively:  
```
git clone --recursive https://github.com/AtomicGameEngine/AtomicGameEngine
```
3) Open a shell and change directory (`cd`) to the root repository. <br/> 
4) Build the Atomic Game Engine using 
```
./Build_AtomicEditor.sh
```  
4) The latest AtomicEditor.app will be built in Artifacts/AtomicEditor  

---

#### Linux
The following instructions will install the Atomic Game Engine without C# support.
To install with C# support, read [this page](https://github.com/AtomicGameEngine/AtomicGameEngine/wiki/Detailed-instructions-for-building-on-Linux).

<img align="left" src="https://raw.githubusercontent.com/wiki/AtomicGameEngine/AtomicGameEngine/images/repo/setting-up-atomic/building-atomic-the-quick-and-easy-way/debianIcon.png" height="40" hspace="9" vspace="0">
1)  Install prerequisite packages:  
**Ubuntu 14.04 LTS 64 bit, Debian Jessie 8.* 64 bit:** 
 
```
sudo apt-get install build-essential cmake nodejs libgtk-3-dev libasound2-dev libxrandr-dev libgl1-mesa-dev libglu1-mesa-dev
```  
<img align="left" src="https://raw.githubusercontent.com/wiki/AtomicGameEngine/AtomicGameEngine/images/repo/setting-up-atomic/building-atomic-the-quick-and-easy-way/fedoraIcon.png" height="38" hspace="7" vspace="0">
1)  Install prerequisite packages:  
**Fedora/CentOS 7.2 64 bit:**  

```
sudo yum install gcc gcc-c++ libgcc cmake ccache nodejs gtk3-devel alsa-lib-devel libXrandr-devel mesa-libGL-devel mesa-libGLU-devel  
```
2) Clone the AtomicGameEngine repository recursively: 
```
git clone --recursive https://github.com/AtomicGameEngine/AtomicGameEngine
```
3) Open a shell and change directory (`cd`) to the root repository. From here, run<br/> 
```
sh Build_AtomicEditor.sh
```  
4) The AtomicEditor executable will be built in Artifacts/AtomicEditor  

### Atomic Editor Build Flags (Advanced)

The following build flags are supported by the ```Build_AtomicEditor(.sh/.bat)``` commands:

| Flag               | Description                                             |
| ------------------ | --------------------------------------------------------|
| `--help`           | Displays all these flags                                |
| `--with-android`   | Build with Android platform support                     |
| `--with-ios`       | Build with iOS platform support                         | 
| `--with-web`       | Build with web platform support                         |
| `--opengl`         | Enable OpenGL renderer (if on Windows)                  |
| `--d3d11`          | Enable DirectX 11 renderer (if on Windows)              |
| `--debug`          | Build debug version of the editor and associated platform runtimes |
| `--noclean`        | Do not clean before building, useful during development |
| `--nonet`          | Build without AtomicNET C# scripting support            |
| `--with-docs`      | Build and install API documents into the editor (requires npm on path) |
| `--noexamples`    | Don't include examples with editor                      |
| `--task=name`     | Build the specified task (for development)              |
| `--package`          | Packages the editor to Artifacts/Dist                   |

> The `--nonet` flag will automatically be applied if MonoDevelop isn't installed by this point

For example, if you want to build the engine without examples, use:

    sh Build_AtomicEditor.sh --noexamples

### Building with an IDE

Please see [https://qa.atomicgameengine.com/28/how-to-build-from-source-in-debug](https://qa.atomicgameengine.com/28/how-to-build-from-source-in-debug)

**Please note:** Building from source code is intended for users who need to customize the C++ runtime and editor.  For most users, we recommend the **binary releases** available for [download](http://atomicgameengine.com/download) on the Atomic Game Engine website.
