![](https://s21.postimg.org/80je3ivon/build_Atomic_quickandeasy.png)

### Quick and Easy Way:

---

#### Windows
<img align="left" src="http://image.flaticon.com/icons/svg/220/220215.svg" height="40" hspace="8" vspace="0">
1) Make sure to have Visual Studio 2015 installed with a C++ compiler and have CMAKE on your PATH. <br/>
2) Clone the AtomicGameEngine repository recursively:
```
git clone --recursive https://github.com/AtomicGameEngine/AtomicGameEngine
```
3) Double click **Build_AtomicEditor.bat** in the root folder or use
```
Build_AtomicEditor.bat
```
> You can add flags to this command - read more about that [here](https://github.com/AtomicGameEngine/AtomicGameEngine/wiki/Detailed-instructions-for-building-on-Linux) <br/>

4) Your build of the AtomicEditor will be built in Artifacts/AtomicEditor.

---

#### Mac
<img align="left" src="http://image.flaticon.com/icons/svg/9/9526.svg" height="40" hspace="8" vspace="0">
1) Install XCode and CMAKE, making sure CMAKE is on your path  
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

<img align="left" src="http://image.flaticon.com/icons/svg/101/101667.svg" height="40" hspace="9" vspace="0">
1)  Install prerequisite packages:  
**Ubuntu 14.04 LTS 64 bit, Debian Jessie 8.* 64 bit:** 
 
```
sudo apt-get install build-essential cmake nodejs libgtk-3-dev libasound2-dev libxrandr-dev libgl1-mesa-dev libglu1-mesa-dev
```  
<img align="left" src="http://findicons.com/files/icons/2773/pictonic_free/512/lin_fedora.png" height="38" hspace="7" vspace="0">
1)  Install prerequisite packages:  
**Fedora/CentOS 7.2 64 bit:**  

```
sudo yum install gcc gcc-c++ libgcc cmake ccache nodejs gtk3-devel alsa-lib-devel libXrandr-devel mesa-libGL-devel mesa-libGLU-devel  
```
2) Clone the AtomicGameEngine repository recursively: 
```
git clone --recursive https://github.com/AtomicGameEngine/AtomicGameEngine
```
3) 3) Open a shell and change directory (`cd`) to the root repository. From here, run<br/> 
```
sh Build_AtomicEditor.sh
```  
4) The AtomicEditor executable will be built in Artifacts/AtomicEditor  

### Building with an IDE

Please see [https://qa.atomicgameengine.com/28/how-to-build-from-source-in-debug](https://qa.atomicgameengine.com/28/how-to-build-from-source-in-debug)

**Please note:** Building from source code is intended for users who need to customize the C++ runtime and editor.  For most users, we recommend the **binary releases** available for [download](http://atomicgameengine.com/download) on the Atomic Game Engine website.
