# Assignment 2 - Operating Systems (CSE233)

This repository contains the code and explanations for **Assignment 2** of the Operating Systems course (CSE233). The main goal is to implement the exercises from Lab 5, practice process management, and work with simple C programs using standard Linux development tools.

## Overview

The assignment covers:

- Creating a process using `fork()`
- Managing processes in the background, stopping, and resuming them from the terminal
- Linking multiple C files into a single program
- Inspecting dynamic libraries with `ldd`
- Using a Makefile to compile all programs
- Understanding the roles of the linker and loader

## How to Build

To compile all programs, simply run:

```bash
make all


To remove compiled files :


 make clean

For the process creation example:


./result

For the linked program:


./output

For the simple program:


./result1



Process Management Example (Task 2):


sleep 200 &
jobs -l
kill -STOP <PID>
kill -CONT <PID>
kill <PID>


Repository Structure:


.
├── FirsProject.c
├── file1.c
├── file2.c
├── youssef.c
├── Makefile
├── answers.txt
├── LICENSE
└── screenshots/

