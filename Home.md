Welcome to the os wiki!

# Java OS

This is a Java OS project. It is based on [JX](https://en.wikipedia.org/wiki/JX_(operating_system)) project. It is a GenAI based self evolving operating system.

## Build

Run following command to get the source code:

    git clone git://s55969da3.adsl.online.nl/jx/os.git

This is a [NetBeans](https://netbeans.org/) project. It requires [compiler](https://github.com/sPyOpenSource/compiler) and [jcore](https://github.com/sPyOpenSource/jcore).

# Tutorial

This project is a dedicated **Java Operating System** built on top of the `jcore` *microkernel architecture*. Its primary goal is providing the foundational environment (the `zero` core) and a *minimal Java Development Kit* (JDK) necessary for running Java applications natively. Core OS services, such as the **Memory Manager** for resource handling and the **Buffer Cache** for optimizing I/O operations, are essential components accessed through a central **Naming Service**.


## Visual Overview

```mermaid
flowchart TD
    A0["JX Microkernel Interface
"]
    A1["Memory Manager
"]
    A2["Cache for Disk
"]
    A3["Minimal JDK
"]
    A4["Initial Naming Service
"]
    A0 -- "Hosts Service" --> A4
    A4 -- "Look up Service" --> A1
    A2 -- "Requests Allocation" --> A1
    A0 -- "Supports Runtime" --> A3
    A3 -- "Provides Base Utility" --> A2
```

## Chapters

1. [JX Microkernel
](Microkernel)
2. [Initial Naming Service
](Initial-Naming-Service)
3. [Memory Manager
](Memory-Manager)
4. [Cache for Disks
](Cache-for-Disks)
5. [Minimal JDK
](Minimal-JDK)

# Contribute

Join us on: [Discord](https://discord.gg/w4fkPgg9) or [Git Server](http://s55969da3.adsl.online.nl/git/index.html#item/39)