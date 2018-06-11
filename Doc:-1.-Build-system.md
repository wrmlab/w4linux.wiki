## 1.1 Overview

w4linux looks like usual WrmOS application. It can be divided into 2 parts:

* WrmOS part
* Linux part

w4linux has [make](https://en.wikipedia.org/wiki/Make_(software)) based building system for WrmOS part of project and [Buildroot](https://buildroot.org/) based building system for Linux part of project.

**w4linux application contains the next directories and files:**

* **Makefile** — Application makefile.
* **cxx_support.patch** — Patch for Linux kernel to support C++ sources.
* **br/** — Directory with Buildroot configurations.
* **w4sparc/** — Directory with paravirtualized part of Linux kernel.

**During building the following steps are taken:**

1. Starts to build WrmOS project (configuration files, libraries, kernel, applications, bootloader);
1. While building application linux:
    * downloads Buildroot sources from its git repository;
    * configures original Buildroot;
    * builds original Buildroot (libc, busybox, linux, ...);
    * copes paravirtualized part of Linux to original Linux kernel;
    * rebuilds Buildroot for architecture w4sparc;
1. Builds bootloader containing RAMFS image with app/linux/linux.elf.

## 1.2 Configuration

**WrmOS part of configuration**

w4linux looks like usual WrmOS application. Therefore its configuration is usual [configuration](https://github.com/sergey-worm/wrmos/wiki/Doc:-2.-Configuration) of WrmOS project.

Project parameters include:

* target system parameters (CPU, memory, base system devices, system clock frequency, ...);
* libraries build parameters (debug flags);
* kernel build parameters (debug flags, UART, timer, MMU);
* application build parameters (debug flags);
* applications list;
* Alpha run-time configuration.

See [WrmOS configuration](https://wrmlab.org/projects/wrmos/docs/configuration) and [w4linux configuration](https://wrmlab.org/projects/w4linux/docs/configuration) clauses for detail.

**Linux part configuration**

Configuration of Buildroot and its components/subprojects (busybox, Linux kernel and other) is the same as configuration original components/subprojects.

See the [Buildroot documentation](https://buildroot.org/downloads/manual/manual.html) for detail.

## 1.3 Build options

Build options are command line or shell environment variables. Generally build starts by such command:

    make build P=cfg/prj/linux-qemu-leon3.prj W=../wrmos B=../build/linux-qemu-leon3 -j V=1

Build system supports the next options:

    target                   mandatory  can be build, clean or rebuild (clean & build)
    P=project-file-name.prj  mandatory  specifies project file
    B=build-dir-name         mandatory  specifies build directory, all build files will be here
    W=wrmos-dir-name         mandatory  specifies original WrmOS source directory
    V=0|1                    optional   verbose flag, allows hide detail of building or print it
    -j                       optional   make parameter, allows to do parallel building and make it faster

## 1.4 Building

w4linux is external WrmOS project. It can be build from both 1) the original WrmOS source directory and 2) the w4linux project directory.

From WrmOS source directory building starts by command:

    cd wrmos
    make build P=../w4linux/cfg/prj/linux-qemu-leon3.prj B=../build/linux-qemu-leon3 E=../w4linux -j

From w4linux project directory building starts by command:

    cd w4linux
    make build P=cfg/prj/linux-qemu-leon3.prj W=../wrmos B=../build/linux-qemu-leon3 -j

It is assumed that directories wrmos and w4linux are near.

Intermediate build files (generated headers, objects, ELFs) will be in build directory that was specified. The main building result is bootloader executable file:

    ../build/linux-qemu-leon3/ldr/bootloader.elf

or bootloader disk image:

    ../build/linux-qemu-leon3/ldr/bootloader.img

This file may be loaded on target board or run on [QEMU](https://en.wikipedia.org/wiki/QEMU) virtual machine:

    qemu-system-sparc -M leon3_generic -display none -serial stdio \
                      -kernel ../build/linux-qemu-leon3/ldr/bootloader.elf

See additional information in the article [Running w4linux](https://github.com/sergey-worm/w4linux/wiki/Article:--Running-w4linux).