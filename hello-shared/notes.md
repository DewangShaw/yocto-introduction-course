#Homework: Shared Library

##Toolchain
- Toolchain: Bootlin AArch64 GNU/Linux
- Compiler prefix: aarch64-linux-
- Target architecture: AArch64 Linux

##Build Command
export CROSS_COMPILE=aarch64-linux-
make clean
make

##Position Independent Code
Used -fPIC while compiling message.c because shared libraries can be loaded at different memory addresses.

##Runtime Library Search Path
Used $ORIGIN through the linker option:
	-Wl,-rpath,'$ORIGIN'
This allows the dynamic loader to find libmessage.so in the same directory as the hello executable.
No absolute host-specific library path is required.

##Output
The application calls print_message() from libmessage.so.
The library uses printf() from libc.so.6.
