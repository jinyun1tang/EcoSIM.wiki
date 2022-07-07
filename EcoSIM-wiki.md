**Welcome to the EcoSIM wiki!**

The following is the development roadmap of EcoSIM.

**Task 1**: Create the development environment: Integrate ecosys with CMake system, and establish regression tests to ensure reproduction. (Almost done)

1. Establish example cases (done)

1. Enable input files and model outputs to be at different locations (done)

1. Implement the cmake system (done)

1. Implement capability to write files required by regression tests. And create reference files for regression tests. (Done)

1. Introduce python scripts to do regression tests (Done)

1. Modify Makefile to integrate regression tests into the compile, build and test workflow. (done)

1. Create ecosys.setup and ecosys.build scripts to automatically configure different platforms. (To be done, not needed at the moment)

1. Create more standard tests. (to be done)

Q: should xml file be used?

**Task 2**: Modularize Ecosys modules (Done)

1. Modularize each files 
Step 1: implicit none is implemented for all files.
Step 2: Turn big subroutine files into module based files
Check instructions at https://gist.github.com/jinyun1tang/ee7a229ab75db4d5ade449745b6a9066

Only modularize the codes that are too long.

DayMod.f (asg, done)

ErosionMod.f (asg, done)

ExecMod.f

ExtractMod.f (asg, done)

GrosubMod.f (jyt, done)

HfuncMod.f (asg)

Hour1Mod.f (jyt, Done)

NitroMod.f  (jyt, DONE)

RedistMod.f (jyt, Done)

SoluteMod.f (Jyt, DONE)

StarteMod.f (asg, done)

StartqMod.f (asg, done)

StartsMod.f (jyt, DONE)

StomateMod.f (jyt, done)

TrnsfrMod.f (asg, done)

TrnsfrsMod.f (jyt, done)

UptakeMod.f (Jyt, DONE)

VisualMod.f

WatsubMod.f (jyt, Done)

WthrMod.f (jyt, done)

1. Integrate netcdf for input files. (partially done)

1. Separate parameter files for different submodules. (partially done)


**Task 3**: Create APIs to call plant and microbial bgc

1. create apis to call plant bgc (done)

1. separate the last microbial complex (done)

1. create apis to call microbial bgc (done)

**Task 4**: Create standalone bgc drivers

1. Create driver for standalone microbial bgc (in progress)

1. Create driver for standalone plant bgc (in progress)

