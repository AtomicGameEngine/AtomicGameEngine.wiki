![](images/repo/setting-up-atomic/detailed-instructions-for-building-on-linux/header.png)

**Introduction** <br/>
The Atomic Game Engine can also be installed on Linux. For JavaScript and TypeScript, the built-in [Monaco](https://github.com/Microsoft/monaco-editor) editor can be used, and bundled with [MonoDevelop](https://github.com/mono/monodevelop), C# can be utilized as well. These instructions are for Debian-based distributions.

> If you want to skip installing MonoDevelop and build the engine without C# support, you can skip this first step.

**1) Installing MonoDevelop (Optional)** <br/> <br/>
<img align="left" src="images/repo/setting-up-atomic/detailed-instructions-for-building-on-linux/monoDevelopLogo.png" height="50" hspace="10" vspace="3">Before you can start building the engine itself, you will need to install MonoDevelop. Start by adding the Mono Project GPG signing key and the package repository to your system:

    # sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
    
    # echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list
    
    # sudo apt-get update 

If you're using Ubuntu 13.10/Debian 8.0 or later, you will also need to add the mod_mono and libgdiplus repository to your system:

    # echo "deb http://download.mono-project.com/repo/debian wheezy-apache24-compat main" | sudo tee -a /etc/apt/sources.list.d/mono-xamarin.list
    
    # echo "deb http://download.mono-project.com/repo/debian wheezy-libjpeg62-compat main" | sudo tee -a /etc/apt/sources.list.d/mono-xamarin.list

For older Ubuntu releases (12.04 or 12.10), to enable installation, you'll have to add the following repository:

    # echo "deb http://download.mono-project.com/repo/debian wheezy-libtiff-compat main" | sudo tee -a /etc/apt/sources.list.d/mono-xamarin.list

Now, run `sudo apt-get update`.
After this, you can install all the packages you need:

    # sudo apt-get install referenceassemblies-pcl mono-devel mono-complete monodevelop

**2) Installing the Atomic Game Engine** <br/> <br/>
<img align="left" src="images/repo/setting-up-atomic/detailed-instructions-for-building-on-linux/atomicGameEngineLogo.png" height="60" hspace="5" vspace="3">Now it's time to start building the engine itself.
The process lies within cloning the repository via git, running the build command, and voila - there you have it. So let's get to it:

Start by cloning the AtomicGameEngine repository recursively via git (you may need to install git with `sudo apt-get install git` first):

    # git clone --recursive https://github.com/AtomicGameEngine/AtomicGameEngine /home/YOUR_USER/SPECIFY_LOCATION

If you do not specify a location, it will automatically get pulled down to /home/AtomicGameEngine. 
When it has finished cloning the repository, change directory to where it has been cloned to - e.g.:

    cd /home/YOUR_USER/Documents/AtomicGameEngine

Now, we can run the build script which is called "Build_AtomicEditor.sh":

    sh Build_AtomicEditor.sh

You can add flags to this command according to your needs:

## Flags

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

When it has finished building, navigate to the installation directory - the Atomic Editor is inside /Artifacts/AtomicEditor.
