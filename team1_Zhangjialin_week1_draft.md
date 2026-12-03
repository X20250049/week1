# Week 1 Lab Report

**Name:** Zhang Jialin
**Team:** Team 1
**Date:** December 2, 2026

**github repository location**
https://github.com/X20250049/week1

## 1. Lab Tasks
The main objectives for this week are:
1. Install a dual-boot system (Windows 11 + Ubuntu 20.04).
2. Set up the C++ development environment in VS Code and run a "Hello World" program.
3. Learn basic Git operations for code management.
4. Write a lab report using Markdown.

## 2. Implementation Process

### 2.1 Dual Boot Installation
First, I adjusted the BIOS settings (UEFI, Secure Boot) and created a bootable USB drive. I compressed a partition in Windows and installed Ubuntu 20.04.

**GRUB Boot Menu:**
![GRUB Boot Menu](imgs/grub.png)

**Ubuntu Desktop:**
![Ubuntu Desktop](imgs/desktop.png)

### 2.2 VSCode and C++ Environment
I installed VS Code in Ubuntu and installed the official Microsoft C/C++ extension. Then, I wrote a simple C++ program.

**C++ Extension in VS Code:**
![C++ Extension](imgs/c++.png)

**C++ Source Code (`hello.cpp`):**
```cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

**Running Hello World Output:**
![Hello World Output](imgs/hello.png)