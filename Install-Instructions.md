Please see https://github.com/jp9000/obs-studio/wiki/install-instructions to get yourself started for building obs-studio

***

After setting up your build environment clone or download this repo.

Create a folder "rematrix-filter" inside obs-studio\plugins

Copy [rematrix-filter.c](https://github.com/Andersama/rematrix-filter/blob/master/rematrix-filter.c) and [CMakeLists.txt](https://github.com/Andersama/rematrix-filter/blob/master/CMakeLists.txt) inside

Modify the CMakeLists.txt in obs-studio\plugins by adding
```c++
add_subdirectory(rematrix-filter)
```

Run cmake and generate the new project, obs is now set to build and include rematrix-filter as a plugin.

>Build Debug or Release 

The plugin library should now be included in the build folder for obs studio, if you're using VC++ you can quickly reach this folder by right clicking the rematrix-filter project in the solution explorer and clicking

>Open Folder in File Explorer

You should now have a window open with a folder path like:
```
\build\plugins\rematrix-filter
```

The library files will be in Debug or Release folder. You may copy paste these into your own obs-studio installation at

```
obs-studio\obs-plugins\64bit
```

Copy and Paste the included ini files to their respective data folder