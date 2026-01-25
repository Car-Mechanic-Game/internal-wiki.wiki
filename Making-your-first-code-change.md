When you want to make a code change, a number of things need to be configured first so your development flow actually works correctly.

First, you need to make sure that Visual Studio is setup correctly : https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-development-environment-for-cplusplus-projects-in-unreal-engine

It is not suggested that you enable the `Visual Studio Integration Tool` as this just seems to break everything.

Additionally, you should set your settings in the VS toolbar to be using `Development Editor | Win64`. This will ensure that when you rebuild the code in VS it actually gets loaded by Unreal Engine.

If you are editing any header files, then you should close the Unreal editor, then build in VS, then re-open the editor to ensure that the changes get loaded properly. This is because the hot reload / live coding compilations don't work with header files so should only be used when editing `.cpp` files.

Code is split into two folders, `/Private` & `/Public`. When you create a new C++ class, if the definitions are needed by other modules it goes into Public. This means that your C++ header (`.h`) file goes into the public directory so any other classes can see your declarations, but the actual implementation in the `.cpp` file will be in the private directory.

Also, make sure you have live coding disabled as its just annoying : https://dev.epicgames.com/documentation/en-us/unreal-engine/using-live-coding-to-recompile-unreal-engine-applications-at-runtime#configuration

## Making the code change
1. In UE, you can create a new C++ class via the `Tools` menu. This will present a wizard where you can select what you want your class based off.
2. On the next page you can name your class (You don't need any prefix letters as it will add it for you, eg. `MyActor` will become `AMyActor`), here you can also select Public or Private directories.
3. Once open in VS you can make your code changes (See our [coding standards](coding-standards))
4. Compile the source with ctrl+b in VS. This should be all you need to do to compile.
5. Return back to Unreal and test your changes