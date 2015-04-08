# Overview - listOMVG

The aim of this software is the creation of the file lists.txt needed by openMVG to run the matches computation.

## Usage

See [<b>Usage page</b>](Usage) <br />

## Dependencies

The listomvg comes with the following dependencies : 

*  __libfastcal 1.1.2__ <[libfastcal repository](https://github.com/FoxelSA/libfastcal)> (provided as sub-module)
*  __libstlplus3__ (provided as submodule)
*  __Doxygen___ (for the documentation)

## Installation

To clone the repository, use the command : 

    git clone https://github.com/FoxelSA/listomvg.git --recursive
    cd listomvg

To build the binaries using cmake, use the command : 

    mkdir build; cd build; cmake .. && make all

To build the documentation, in the build folder, type

    make doc

And the doc will be generated in a doc/ folder, at the root of the repository (i.e. at the same level that src/ and master CMakeLists.txt)

Now update your bash with the following command. !!! WARNING !!!  Please update the following
command with the correct path of the listomvg folder !!!

    echo 'export PATH=$PATH:/home/user/listomvg/path/listomvg/build/' >> /home/user/.bashrc 
    bash

