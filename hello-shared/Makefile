#Cross-compilation toolchain-prefix
CROSS_COMPILE ?= aarch64-linux-

#Compiler
CC := $(CROSS_COMPILE)gcc

#Compiler flags
CFLAGS ?= -Wall -Wextra -O2

#Default target
all : hello libmessage.so

#Compile message.c
message.o : message.c message.h 
	$(CC) $(CFLAGS) -fPIC -c message.c -o message.o

#Create shared library
libmessage.so : message.o
	$(CC) -shared -o libmessage.so message.o

#Compile main.c
main.o : main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

#Link against shared library
hello : main.o libmessage.so
	$(CC) -o hello main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'

#Remove generated files
clean :
	rm -rf hello libmessage.so *.o

.PHONY: all clean
