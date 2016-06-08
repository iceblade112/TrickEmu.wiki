# How to Build

## Unix-like systems
1. Install mono (4.x) and make sure xbuild is available in your PATH.
2. Open a terminal window.
3. Change directory to the TrickEmu folder
4. Restore NuGet packages using the command below:
```
nuget restore TrickEmu.sln
```
5. Compile TrickEmu using the command below:
```
xbuild /p:Configuration=Release /p:TargetFrameworkVersion=v4.5 TrickEmu.sln
```

## Windows
1. Install Visual Studio 2015 (or 2012/2013) or SharpDevelop.
2. Open `TrickEmu.sln`.
3. Run a NuGet package restore.
4. Compile the project.