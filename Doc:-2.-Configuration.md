## 2.1 Overview

w4linux looks like usual WrmOS application. It can be divided into 2 parts:

* WrmOS part
* Linux part

## 2.2 WrmOS part of configuration

w4linux looks like usual WrmOS application. Therefore its configuration is usual configuration of WrmOS project.

Project parameters include:

* target system parameters (CPU, memory, base system devices, system clock frequency, ...);
* libraries build parameters (debug flags);
* kernel build parameters (debug flags, UART, timer, MMU);
* application build parameters (debug flags);
* applications list;
* Alpha run-time configuration.

See [WrmOS configuration](https://wrmlab.org/projects/wrmos/docs/configuration) clause for detail.

## 2.3 Linux part configuration

Configuration of Buildroot and its components/subprojects (busybox, Linux kernel and other) is the same as configuration original components/subprojects.

See the [Buildroot documentation](https://buildroot.org/downloads/manual/manual.html) for detail.