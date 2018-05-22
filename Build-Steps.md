Quick overview, how to recompile the package for people, who are not using Visual Studio on a regular Basis.
Might be helpful, as the package needs to be recompiled for each new Maya version.

1. Open up the Project in Visual Studio.
2. Right Click on the Project Name in the **Solution Explorer** (The big inspector on the right side) to open its Property Window (Alt + Enter).
3. Replace the default location in the **"Additional Include Directories"** Field under **"Configuration Properties > C/C++"** with the installation location of your desired Maya version. (Replace Only the part up to the Maya main folder and keep the rest)
4. Do the same under the "Linker" tab on the side.
5. Build the package for your Maya version. (F6)