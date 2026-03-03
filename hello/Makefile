############################################################
# Project: Hello Program
# Description: Simple Makefile to build hello.c
############################################################:

# Compiler
CC = gcc
# CC is a variable.
# It stores the name of the compiler program to use.
# Instead of writing "gcc" everywhere, we use $(CC).
# This makes it easy to change compiler later (e.g., clang).

# Compiler flags
CFLAGS = -Wall -Wextra -std=c11
# CFLAGS is another variable.
# These are options passed to the compiler:
# -Wall     → Enable most warning messages
# -Wextra   → Enable additional warnings
# -std=c11  → Compile using C11 standard

# Target executable name
TARGET = hello
# TARGET is the name of the final output file (executable).
# This will create a file named "hello"

# Default target
all: $(TARGET)
# "all" is the default target.
# When you run `make` without arguments,
# make tries to build the first target in the file.
# So running `make` is same as running `make all`.
# It says: to build "all", build $(TARGET).

# Rule to build the executable
$(TARGET): hello.c
# This is a rule.
# Format: target : dependencies
#
# It means:
# To build "hello", it depends on hello.c.
# If hello.c changes, hello must be rebuilt.

	$(CC) $(CFLAGS) hello.c -o $(TARGET)
# This is the command executed to build the target.
# IMPORTANT: This line must begin with a TAB.
#
# Expands to:
# gcc -Wall -Wextra -std=c11 hello.c -o hello
#
# -o hello → tells compiler to name output file "hello"

# Clean build files
clean:
# "clean" is another target.
# It has no dependencies.
# It is usually used to remove generated files.

	rm -f $(TARGET)
# rm → remove file
# -f → force (no error if file doesn't exist)
#
# Expands to:
# rm -f hello
#
# So running `make clean` deletes the executable.
