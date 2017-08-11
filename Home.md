# For Users

## Compilation

Before you can run the simulation, you must compile it. Details about that procedure are available on a dedicated [compilation](https://github.com/JeffersonLab/remoll/wiki/Compilation) page.

## Running

Some information for the simulation is not included in this repository and must be downloaded separately. In particular you will need field maps, which can be found on the [MOLLER downloads](http://hallaweb.jlab.org/12GeV/Moller/downloads/remoll/) page. Typically we place these field maps in a directory called `map_directory`. The following commands will run the necessary commands (from the top level of the source directory):
```
mkdir map_directory
wget --directory-prefix=map_directory http://hallaweb.jlab.org/12GeV/Moller/downloads/remoll/blockyHybrid_rm_3.0.txt
wget --directory-prefix=map_directory http://hallaweb.jlab.org/12GeV/Moller/downloads/remoll/blockyUpstream_rm_1.1.txt
```

Finally, to run the simulation just execute the command `remoll` which will be located in your build directory:
```
build/remoll
```
This will bring up a graphical command interface. You can type geant4 commands in the bottom command line.

The simulation does not automatically load the geometry. This allows you to change the geometry before initialization. If you just want to use the default geometry, enter the command
```
/run/initialize
```

You can find many example macros in the `macros` directory.

## Analysis

The simulation produces ROOT files with variables. You can find the definition of the output variables on the [output description](https://github.com/JeffersonLab/remoll/wiki/Output-Description) page.

You will need to load libremollroot.so in ROOT if you want to access the classes written out to the ROOT files.  Building remoll will create a rootlogon.C which will do this automatically.

# For Developers

If you want to do more than just running the simulation (for example changing geometry, adding event generators or output variables, etc), you will need to know a bit more about the development environment. See below for some additional reading.

## Semantic Versioning and Branching Model

To facilitate collaboration we use [semantic versioning and a specific branching model](https://github.com/JeffersonLab/remoll/wiki/Semantic-Versioning-and-Branching-Model).

## Developing new features in dedicated branches

If you would like to develop a new feature, first create a new branch from the `develop` branch.

For your branch to be merged back into the `develop` branch, you will need to rebase it to the HEAD of the `develop` branch. You can do this by running the following command inside your branch:
```
git rebase develop
```
It may be that you are asked to resolve conflicts, but they will be in your branch and you are best suited to do so.

Once you have rebased your branch to the HEAD of `develop`, you can generate a pull request to get your feature branch merged into `develop`.

## Online Doxygen Documentation

Periodically the [doxygen documentation](http://jeffersonlab.github.io/remoll) is regenerated. Do not rely on it for an up-to-date view of the code, though.