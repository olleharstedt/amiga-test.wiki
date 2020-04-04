## GCC 6.5 Cross Compiler

Follow the instructions in the ReadMe.md file at https://github.com/bebbo/amiga-gcc

## VBCC and VASM

The following guide worked without any problems on my Ubuntu (RockPro64) system:

https://blitterstudio.com/setting-up-an-amiga-cross-compiler/

Must also download NDK and copy includes and libs to relevant folder.

Set path in bash:

    $ export VBCC=<your vbcc folder>

Simple hello world without depencies:

    $ vc +aos68k -o hello helloworld.c

To link with Amiga libs:

    $ vc +aos68k -o screen -lauto -lamiga screen.c

## Resources

Some nice slides from Amiga Ireland 2020: http://www.jeacle.ie/pub/articles/vbcc/kj-vbcc.pdf