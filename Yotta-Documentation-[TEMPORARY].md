
(this documentation is temporary, and will be converted to a github site with custom styling)

>> check the links in here after publishing!

## Introduction to yotta
Yotta is a way of building better software for C-family languages (that's C, C++ and Objective-C). It's a command line tool `yotta`, but also a culture of building software components that do one thing well, declare a clear interface, and can be re-used.

## Installing
> pip install yotta?
> what about the compiler?
> for launch we should have some osx- linux- native targets that don't need a bundled compiler. (yotta should default to the native target when it is first installed)

## Getting Started
```sh
yotta init
echo “void myModuleFoo(){printf(“hello yotta!\n");}” >> source/foo.c
yotta build
yotta publish
```

## Tutorial
There are two sorts of things that yotta builds: modules, and executables. Modules are re-usable, and the source code for them is distributed in the yotta registry. Executables

We’ll look at creating and publishing a module, then using that module in a simple command line executable.

### Creating a Module
Before creating a module you should always check the [yotta registry](http://yottabuild.org) to see if another module already exists that does the same thing. If it does, think about submitting a pull-request to that module first.

Let’s create a module that provides a really simple logging framework:

#### yotta init
First create a directory with the name we want, and `cd` into it.
```sh
mkdir simplelog
cd simplelog
```

[yotta init](#yotta-init), will create the module description for us, after asking a few questions. It’ll provide some helpful defaults, too.
```sh
simplelog james$ yotta init
Enter the module name: <simplelog>
Enter the initial version: <0.0.0>
Short description: Really simple logging.
Author: James Crosby <james.crosby@arm.com>
Repository url: ssh://git@github.com/ARM-RD/simplelog
Homepage: http://github.com/ARM-RD/simplelog
What is the license for this project (ISC, MIT, Apache-2 etc.)?  <ISC>
Is this module an executable? <no>
simplelog james$
```

#### yotta module structure
`yotta init` also creates some directories for us to put things in:
```sh
simplelog james$ ls -l
simplelog jamcro01$ ls -l
total 4
-rw-r--r--  1 james  staff   420B 15 Sep 16:55 module.json
drwxr-xr-x  4 james  staff   136B 15 Sep 16:35 simplelog
drwxr-xr-x  4 james  staff   136B 15 Sep 16:41 source
drwxr-xr-x  4 james  staff   136B 15 Sep 16:41 test
```
Any source files placed in the `source` directory will be compiled automatically by yotta, when we build, and each source file placed into the `test` directory will be compiled into a separate executable.

Headers that define the interface to your module should be placed in the directory with the same name as your module (`simplelog` in this case). This pattern forces headers to be included with their full paths e.g. `#include “simplelog/log.h”`, instead of just `#include “log.h”`, which might be a header name that multiple different modules use.


#### yotta build

#### test test test

> … seque into targets by pointing out the target name in the build directory.

#### a word about targets
In ARM we use yotta to build software for embedded devices – not just computers. When you’re compiling the same software for lots of different devices you need a mechanism to do different things, and often to include different dependencies, for each of the different devices.

The `yotta target` command lets you do this. It defaults to the system you’re building on (`x86-osx-native` on mac, `x86-linux-native` on linux, etc.) You can display the current target by running `yotta target` with no arguments:`

```sh
> yotta target
x86-osx-native
```

If you set a different target, by running `yotta target <targetname>`, then yotta will build code for that target

#### yotta publish

### Creating an Executable
Executables are runnable programs that depend on any number of other modules, and add their own code to build a program that does something useful. Yotta isn’t designed for *distributing* executables, so they shouldn’t normally be published to the public registry, but it works great for building them.

## Writing Re-usable Software
Writing re-usable software is means much more than just bundling your software as a yotta module. It's a culture (or cult, if you prefer ;) with a set of rules that make software more re-usable. In C/C++ software development these rules are rarely followed – and our favourite languages even ship with standard libraries that break them – but to yotta they are essential.

 1. All publicly exposed names must be prefixed or name-spaced.
 2. Avoid global state where possible.
 3. All memory allocated in a module must be freed in the same module.
 4. Public header files must not change their behaviour based on #-defines

We don't care about the way you indent code or the way you name your private variables, yotta is not that sort of religion, but we do care about the things that matter when someone else wants to use your code.

## Command Reference
### yotta
synonyms: `yt`
### yotta init
### yotta build
### yotta install
### yotta update
synonyms: `yotta up`
### yotta version
synonyms: `yotta v`
### yotta login
### yotta logout
### yotta publish
### yotta link
### yotta link-target
### yotta list
synonyms: `yotta ls`
### yotta uninstall
synonyms: `yotta unlink`, `yotta rm`

## module.json Reference

## target.json Reference