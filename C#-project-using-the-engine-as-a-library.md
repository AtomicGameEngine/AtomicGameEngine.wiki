# WIP
# WIP
# WIP
# WIP

A NuGet Package is in the works, while it doesn't arrive, here is how you can use Atomic as a library in C#:

**NOTE: Make sure you're building for the same architecture explicitly. AnyCPU won't work without some code intelligence (more details below).**

# Building the Dependencies
- Clone Atomic, Cmake it, and open the project/solution, in this example I'm using VS2017
- Build the following projects:
  - AtomicNETNative
    - This will generate the native library that contains the Atomic Engine (AtomicNETNative.dll)
  - GenerateAtomicNET
    - This will generate a C# project named AtomicNET that contains the bindings to the native library
- Open the AtomicNET solution and build it. It will output a managed binary named AtomicNET.dll along with a XML file with the same name, containing the code documentation. It may not be on the same folder, in which case you'll want to copy it there so when you reference the managed library your editor will find the docs.

# Using the Libraries
- Create a new C# project
- Add a reference to the AtomicNET.dll 



# Dealing with different architectures
TODO