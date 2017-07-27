## Semantic Versioning and Branching Model

[Semantic Versioning and Branching Model](https://github.com/JeffersonLab/remoll/wiki/Semantic-Versioning-and-Branching-Model)

## Requirements

Packages to build this:

* >=Geant4.9.6 (also working with v >4.10)
* cmake > 2.8
* root
* python
* git (optional)
* boost (optional)

##Build Instructions

To build, create the directory you would like to 
build in, say build

`mkdir build`

`cd build`

`cmake <path to remoll>`

`make`

A field map is required (location [ below](https://github.com/JeffersonLab/remoll/wiki#field-maps) )

An example macro will be found in 

`macros/`

You need to load libremollroot.so if you want to access 
the classes written out to the ROOT files.  Building
remoll will create a rootlogon.C which will do this
automatically.

##Field Maps
Field maps can be found here:

http://hallaweb.jlab.org/12GeV/Moller/downloads/remoll/

##Visualization

Visualization macros are found in vis/

To run, execute

`./remoll `

which should bring up a graphical command interface

To see the geometry you have to say:

`/run/initialize`

then 

`/control/execute vis/Qt.mac`

##[Output Variables](https://github.com/JeffersonLab/remoll/wiki/Output-Description)