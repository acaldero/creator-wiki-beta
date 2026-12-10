---
icon: fontawesome/solid/memory
---

# CREATOR Library
CREATOR allows you to save the image of several assembly routines—which have previously been compiled without errors—to a file.
This file, containing the binary code of several assembly routines, represents a library in CREATOR.

This library can be loaded into CREATOR during a subsequent work session, allowing you to call the assembly routines without needing to have the assembly code itself.
Libraries are useful in various scenarios where you want to hide the assembly code of a base module—for example, to conceal the complexity of a function that needs to be used but whose internal workings do not need to be understood.

As an example of how useful libraries can be, the [**Arduino module**](arduino.md) is itself a library.


## How to create a library
To save routines as a library, first check the following two items:
 (1) You must comment out (or delete) any _main:_ routine, since the main routine is not part of a library.
 (2) You must add the _.globl_ directive (for RISC-V and MIPS) followed by the list of tags that will be visible outside the library.

![Arduino library functions](img/lib/lib_prepare.png){ width="400" loading=lazy }
/// caption
Library: checking _main_ and _.globl_
///

Then, in the Editor view, go to _Library_ → _Save as Library..._.

![Arduino library functions](img/lib/lib_create.png){ width="400" loading=lazy }
/// caption
Library menu: save as library option.
///

In the save dialogbox, fill the file name, the descriptions, and click in _Save to File_ button:

![Arduino library functions](img/lib/lib_saveas.png){ width="400" loading=lazy }
/// caption
Library menu: dialogbox.
///

If it has been saved successfully, a message saying “Library saved successfully” will appear in the lower-right corner.
Then, click  _Cancel_ to close this dialogobox:

![Arduino library functions](img/lib/lib_saveasok.png){ width="400" loading=lazy }
/// caption
Library menu: _Save as_ has worked successfully.
///


## How to load a library
In the Editor view, go to _Library_ → _Load Library..._.

![Arduino library functions](img/lib/lib_load.png){ width="400" loading=lazy }
/// caption
Library menu: functions available after loading a library on the right.
///

Then, select the file and click in the _Load from this File_ button:

![Arduino library functions](img/lib/lib_loadfrom.png){ width="400" loading=lazy }
/// caption
Library menu: load dialogbox.
///

The available number of functions will be displayed on the upper-right corner.
Click the _Library_ upper-right corner button to show the list of symbols loaded:

![Arduino library functions](img/lib/lib_help.png){ width="400" loading=lazy }
/// caption
Library menu: loaded functions.
///

You can use the subroutines loaded into the library as if they were part of the assembly code you wrote.


## How to remove a loaded library
In the Editor view, go to _Library_ → _Remove Library..._.

![Arduino library functions](img/lib/lib_delete.png){ width="400" loading=lazy }
/// caption
Library menu: remove a loaded library.
///

