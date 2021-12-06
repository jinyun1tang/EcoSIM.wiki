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

**Task 2**: Modularize Ecosys modules (in progress)

1. Modularize each files 

The old subroutines are in the following format
e.g. exsub.f

      subroutine exsub
      use xx_mod, only : var
      implicit none
      #include "head1.h"

      integer :: int_v1
      real(r8) :: real_v1, real_arr(10)

C execution part

C     ex_block1

      int_v1=20.
      real_v1=real(int_v1)*10._r8

C     ex_block2

C     ex_block_3

      end subroutine exsub

In the modularized form, it becomes
file: exsubMod.f

      module exsubMod
      use xx_mod, only : var
      implicit none
      #include "head1.h"

      private
      integer :: int_v1
      real(r8) :: real_v1, real_arr(10)
      public :: exsub
      contains
 
      subroutine exsub
      implicit none
 

      call ex_block1

      call ex_block2

      call ex_block3

      end subroutine exsub      

      subroutine ex_block1
      implicit none
C     execution statements

      end subroutine ex_block1

      subroutine ex_block2
      implicit none
C     execution statements

      end subroutine ex_block2

      subroutine ex_block3
      implicit none
C     execution statements

      end subroutine ex_block3
      end module exsubMod

To invoke exsub in other modules, use

      use exsubMod, only : exsub


1. Integrate netcdf for input files.

1. Separate parameter files for different submodules.


Task 3: