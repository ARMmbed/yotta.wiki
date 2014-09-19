
(this documentation is temporary, and will be converted to a github site with custom styling)

>> check the links in here after publishing!
>> check all the ARM-RD/simplelog references

# Introduction to yotta
Yotta is a way of building better software for C-family languages (that's C, C++ and Objective-C). It's a command line tool `yotta`, but also a culture of building software components that do one thing well, declare a clear interface, and can be re-used.

# Installing
> pip install yotta?
> what about the compiler?
> for launch we should have some osx- linux- native targets that don't need a bundled compiler. (yotta defaults to the native target when nothing else is set)

# Getting Started
```sh
yotta init
echo 'void myModuleFoo(){ printf("hello yotta!\n”); }' > source/foo.c
yotta build
yotta publish
```

# Tutorial
There are two sorts of things that yotta builds: modules, and executables. Modules are re-usable, and the source code for them is distributed in the yotta registry. Executables are stand-alone programs that depend on modules, and which are not normally published themselves.

We’ll look at creating and publishing a module, then using that module in a simple command line executable.

## Creating a Module
Before creating a module you should always check the [yotta registry](http://yottabuild.org) to see if another module already exists that does the same thing. If it does, think about submitting a pull-request to that module first.

Let’s create a module that provides a really simple logging framework:

### yotta init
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
Keywords: <> logging
Author: James Crosby <james.crosby@arm.com>
Repository url: ssh://git@github.com/ARM-RD/simplelog
Homepage: http://github.com/ARM-RD/simplelog
What is the license for this project (ISC, MIT, Apache-2 etc.)?  <ISC>
Is this module an executable? <no>
simplelog james$
```

### Module Structure
`yotta init` also creates some directories for us to put things in:
```sh
simplelog james$ ls -l
total 4
-rw-r--r--  1 james  staff   420B 15 Sep 16:55 module.json
drwxr-xr-x  4 james  staff   136B 15 Sep 16:35 simplelog
drwxr-xr-x  4 james  staff   136B 15 Sep 16:41 source
drwxr-xr-x  4 james  staff   136B 15 Sep 16:41 test
```
Any source files placed in the `source` directory will be compiled automatically by yotta, when we build, and each source file placed into the `test` directory will be compiled into a separate executable.

Headers that define the interface to your module should be placed in the directory with the same name as your module (`simplelog` in this case). This pattern forces headers to be included with their full paths e.g. `#include "simplelog/log.h"`, instead of just `#include "log.h"`, which might be a header name that multiple different modules use.

### implement!
The implementation of our logging module is just three files, a header file, an implementation file and a test:

The header file, `./simplelog/log.h`, declares the public interface to our module. It’s important to keep the public interface to the bare minimum (avoid including unnecessary headers, for example), as all users of your module (direct and indirect) will be exposed to the contents of your public header files.

For the same reason we prefix everything in the public header with the name of our module. Here we’re using the conventions that types are `UpperCamelCase`, functions are `lowerCamelCase`, and global variables are `Upper_Case_Underscore_Separated`. The exact conventions you use are up to you, but you **must** prefix all exported symbols.
```C
// header guard: C and C++ headers must guard themselves against multiple
// inclusion.
#ifndef SIMPLELOG_LOG_H
#define SIMPLELOG_LOG_H

// Log levels: note that we prefix everything with the module name. It's OK to
// use various Casing and underscore separated conventions to denote different
// types of symbols, since module names are forced to be lower case, and cannot
// include underscores (only - characters).
enum SimpleLogLevel{
    Simple_Log_Critical = 0,
    Simple_Log_Notice   = 1,
    Simple_Log_Error    = 2,
    Simple_Log_Warning  = 3,
    Simple_Log_Info     = 4,
    Simple_Log_Debug    = 100
};

// log the message at the given level
void simpleLog(enum SimpleLogLevel level, const char* msg);

// shortcut functions, still prefixed
void simpleLogError(const char* msg);
void simpleLogWarning(const char* msg);
void simpleLogInfo(const char* msg);
void simpleLogDebug(const char* msg);

// end the header inclusion guard
#endif // ndef SIMPLELOG_LOG_H
```

The source file, `./source/log.c`, simply implements the header, using `printf` to log messages:
```C
// include the libc header for printf
#include <stdio.h>

// include our own public header
#include "simplelog/log.h"

const char* prefixForLevel(enum SimpleLogLevel level){
    if(level <= Simple_Log_Critical){
        return "[critical]";
    }else if(level <= Simple_Log_Notice){
        return "[notice]";
    }else if(level <= Simple_Log_Error){
        return "[error]";
    }else if(level <= Simple_Log_Warning){
        return "[warning]";
    }else if(level <= Simple_Log_Info){
        return "[info]";
    }else{
        return "[debug]";
    }
}

// log the message at the given level
void simpleLog(enum SimpleLogLevel level, const char* msg){
    printf("%s %s\n", prefixForLevel(level), msg);
}

void simpleLogError(const char* msg){
    return simpleLog(Simple_Log_Error, msg);
}
void simpleLogWarning(const char* msg){
    return simpleLog(Simple_Log_Warning, msg);
}
void simpleLogInfo(const char* msg){
    return simpleLog(Simple_Log_Info, msg);
}
void simpleLogDebug(const char* msg){
    return simpleLog(Simple_Log_Debug, msg);
}
```

### yotta build
Now we have a header and implementation file, we can build our module!

```sh
simplelog james$ yotta build
info: generate for target: x86-osx-native 0.0.3 at /Dev/simplelog/yotta_targets/x86-osx-native
-- Configuring done
-- Generating done
-- Build files have been written to: /Dev/simplelog/build/x86-osx-native
Scanning dependencies of target simplelog
[100%] Building C object source/CMakeFiles/simplelog.dir/Dev/simplelog/source/simplelog.c.o
Linking C static library libsimplelog.a
[100%] Built target simplelog
```

Great, we’ve built our library! What next? Testing it, of course.

#### Test Test Test
Our module is not complete without a test that it’s working. For now we’ll just add a simple program, but ideally you would exercise all of your module’s API in one or more tests.

`yotta build` scans the `./test` directory, and will build a separate executable for each source file found there, so to add our test we can add a file called `./test/basic.c` with the following `main()` routine:
```C
#include "simplelog/log.h"

int main(){
    simpleLogDebug("hello simplelog!");
    return 0;
}
```

Now, when we run `yotta build`, yotta will also build our test:
```sh
yotta build
simplelog james$ yotta build
info: generate for target: x86-osx-native 0.0.3 at /Dev/simplelog/yotta_targets/x86-osx-native
-- Configuring done
-- Generating done
-- Build files have been written to: /Dev/simplelog/build/x86-osx-native
[ 50%] Built target simplelog
Scanning dependencies of target simplelog-basic
[100%] Building C object test/CMakeFiles/simplelog-basic.dir/Dev/simplelog/test/basic.c.o
Linking C executable simplelog-basic
[100%] Built target simplelog-basic
```

Now let’s run our test, you’ll find it at `./build/x86-osx-native/test/simplelog-basic` (more on that path name later):

```sh
simplelog james$ ./build/x86-osx-native/test/simplelog-basic
[debug] hello simplelog!
```

Looks like things are working! Now, more on that path. It’s made up of three parts:

 * **`./build/`**: the build directory, everything that yotta generates when building is placed in here.
 * `./build/`**`x86-osx-native`**: this is the *target* that yotta was building for. If you don’t explicitly set the target, then yotta builds to run on the current computer. (If you built on a linux or windows computer `x86-osx-native` would be different.)
 * `./build/x86-osx-native/`**`test/simplelog-basic`**: the path to the test. The test name is automatically prefixed with `<modulename>-` as executable names must be globally unique.

### A Few Words About Targets
In ARM we use yotta to build software for embedded devices – not just desktop computers. When you’re compiling the same software for lots of different devices you need a mechanism to do different things, and often to include different dependencies, for each of the different devices.

The `yotta target` command lets you do this. It defaults to the system you’re building on (`x86-osx-native` on mac, `x86-linux-native` on linux, etc.) You can display the current target by running `yotta target` with no arguments:`

```sh
simplelog james$ yotta target
x86-osx-native
```

If you set a different target, by running `yotta target <targetname>`, then yotta will build code for that target instead.

### yotta publish
The most important part of yotta is the ability to publish our module so other can use it. Now that we’ve tested our module, lets do that!

```
simplelog james$ yotta publish
info: generate archive extracting to "simplelog-0.0.0"
warning: no readme.md file detected
info: published latest version: 0.0.0
```

Now anyone can install and use our module in their own program. We should probably add some documentation, too. Do this by creating a readme.md that uses Markdown to describe what your module does.

Publishing publishes the *source* of the module, not the built binaries (as the binaries would only be useful to people building on exactly the same platform).

Note that if you also created a module called simplelog you won't be able to publish it – only one module can exist in the public registry with any given name, so if you've created a better logging module (simplelog doesn't make the bar very high), then you'll need to think of a new name and change it by editing your module.json file. See the [module.json reference](!!! FIXME) for details.

## Creating an Executable
Executables are runnable programs that depend on any number of other modules, and add their own code to build a program that does something useful. Yotta isn’t designed for *distributing* executables, so they shouldn’t normally be published to the public registry, but it works great for building them.

### yotta init
Let’s start by creating a new directory for our executable, and running yotta init again, if you previously created the `simplelog` module, then cd up one directory first: `cd ..`

```sh
projects james$ mkdir helloyotta
projects james$ cd helloyotta
helloyotta james$ yotta init
Enter the module name: <helloyotta>
...
Is this module an executable? <no> yes
```

Note that this time we answered **yes** to the last question. This makes yotta add a `"bin"` property in the `module.json` module description file that it generates. If we open this file in a text editor, we'll see that it says to create a binary executable out of the contents of the `./source` directory:
```json
{
  "name": "helloyotta",
  ...
  "bin": "./source"
}
```

### Add Dependencies!
Now we can tell yotta that we want to use the module we created earlier, `simplelog`.

```sh
helloyotta james$ yotta install --save simplelog
info: get versions for x86-osx-native
info: get versions for simplelog
info: download simplelog
```

This has saved `simplelog` as a dependency in the `module.json` file, specifying that the version should be approximately equal to the current version. See the [`yotta install`](!!!FIXME) documentation for more details.
```json
  "dependencies": {
    "simplelog": "~0.0.0"
  },
```

`yotta install` also creates a `yotta_modules` directory in the module's directory, which it uses to store your dependencies. This, along with a corresponding `yotta_targets directory`, and the `build` directory, may be overwritten by yotta at any time, so generally shouldn't be modified, and you should not create files in them.

### Implement
When yotta builds, it will automatically arrange that our executable is linked against the dependencies we've specified, and that their header files are available, so we can create a single file in the `./source` directory to get a working executable:

```C
#include "simplelog/log.h"

int main(){
    simpleLog(Simple_Log_Info, "Hello yotta!");
    return 0;
}
```

### Build
Just like building a module, when we run `yotta build` yotta will arrange for everything necessary to be compiled, and produce a result:

```sh
info: generate for target: x86-osx-native 0.0.3 at /Dev/helloyotta/yotta_targets/x86-osx-native
-- Configuring done
-- Generating done
-- Build files have been written to: /Dev/helloyotta/build/x86-osx-native
Scanning dependencies of target simplelog
[ 33%] Building C object simplelog/source/CMakeFiles/simplelog.dir/Dev/helloyotta/yotta_modules/simplelog/source/simplelog.c.o
Linking C static library libsimplelog.a
[ 33%] Built target simplelog
Scanning dependencies of target simplelog-basic
[ 66%] Building C object simplelog/test/CMakeFiles/simplelog-basic.dir/Dev/helloyotta/yotta_modules/simplelog/test/basic.c.o
Linking C executable simplelog-basic
[ 66%] Built target simplelog-basic
Scanning dependencies of target helloyotta
[100%] Building C object source/CMakeFiles/helloyotta.dir/Dev/helloyotta/source/hello.c.o
Linking C executable helloyotta
[100%] Built target helloyotta
```

Notice that yotta also built simplelog's library: as yotta modules are distributed as source, they need to be compiled too.

Our executable will have been placed in `./build/x86-osx-native/source`, (or `./build/<targetname>/source` if you're compiling for a different target.). Let's run it:

```sh
helloyotta james$ ./build/x86-osx-native/source/helloyotta
[info] Hello yotta!
```

That's all of the basic principles of using yotta, for more information check out the full [command reference](!!! FIXME).

## Writing Re-usable Software
> this section still needs some TODO, and distilling. >3 rules is too many.

Writing re-usable software is means much more than just bundling your software as a yotta module. It's a culture (or cult, if you prefer ;) with a set of rules that make software more re-usable. In C/C++ software development these rules are rarely followed – and our favourite languages even ship with standard libraries that break them – but to yotta they are essential.

 1. All publicly exposed names must be prefixed or name-spaced.
 2. Avoid global state where possible.
 3. All memory allocated in a module must be freed in the same module.
 4. Public header files must not change their behaviour based on #-defines

We don't care about the way you indent code or the way you name your private variables, yotta is not that sort of religion, but we do care about the things that matter when someone else wants to use your code.

## Command Reference
### yotta
synonyms: `yt`
The yotta command is always run with a subcommand in order to do something, `yotta` with no subcommand will only display help and version information with the `--help` and `--version` options.
`yt` can be used as a shortcut for `yotta` in all commands.

Options:
 
 * `yotta --version`: Display the version of yotta.
 * `yotta --help`: Display help for yotta, including a list of subcommands.
 * `yotta <subcommand> --help`: display help for a specific subcommand.

### yotta init
#### Synopsis
```
yotta init
```
#### Description
Create a new `module.json` module-description file based on a set of questions. If a `module.json` file already exists, the values in it will be used as defaults, and it will not delete anything from the file.

### yotta build
#### Synopsis
```
yotta build [--generate-only / -g] [--release-build / -r] [--cmake-generator / -G <cmake-generator-name>]
```
#### Description
Build the current module and its dependencies. Missing dependencies will be automatically installed first.

yotta uses [CMake](http://www.cmake.org) to control the build, the basic process is:

 1) yotta installs the target description for the build target
 2) yotta installs all module dependencies (which may depend on which target is being built for)
 3) yotta generates CMakeLists.txt describing the libraries and executables to build
 4) yotta instructs CMake to generate the make files / ninja files / IDE project file (depending on `--cmake-generator`)
 5) yotta instructs CMake to execute the build. The compiler used depends on the CMake Toolchain file provided by the active `yotta target`.

Options:

 * `--generate-only`, `-g`: only generate the CMakeLists, don't build
 * `--release-build`, `-r`: build a release (optimised) build. The exact effects depend on the toolchain.
 * `--cmake-generator`, `-G`: specify the CMake Generator. CMake can generate project files for various editors and IDEs, though some IDEs may not be able to use non-standard compilers defined by yotta targets without additional plugins. The available generators depend on whether yotta is running on OS X, Linux, or Windows.

#### Examples
```
yotta build -r
yotta build -r -G "Sublime Text 2 - Ninja"
```

### yotta debug
#### Synopsis
```
yotta debug <program>
```
#### Description

If the target description supports it, launch a debugger attached to the specified executable.

#### Examples
```
yotta debug test/simplelog-test
yotta debug source/helloyotta
```

### yotta target
#### Synopsis
```
yotta target
yotta target <targetname>[,url-or-version-spec]
```
#### Description
Display or set the current target. Yotta will look for and install a target description from the yotta registry when building or installing dependencies.

Targets define the options and commands that yotta uses to compile modules and executables. Currently only `x86-osx-native` and `x86-linux-native` targets are available.

A target must define a CMake Toolchain file describing all of the rules that yotta uses to build software, it may also define commands to launch a debugger (used by `yotta debug`).

### yotta install
synonyms: `yotta in`, `yotta i`
#### Synopsis
```
(in a module directory)
yotta install
yotta install <module>[@<version>] [--save | --save-target]
(anywhere)
yotta install <module>[@<version>] --global
```
#### Description
Install a module, including modules that it depends on.

Typical usage is:
```
yotta install <module> --save
```
Which installs `<module>` and its dependencies, and saves it in the current module's description.

A `<module>` is one of:
 * a name, in which case the module is installed from the public registry (<yottabuild.org>)
 * a github spec (username/reponame), in which case the module is installed directly from github. This can include private github URLs.

##### yotta install (no arguments, in a module folder)
In a module directory, `yotta install` will check for and install any missing dependencies of the current module. Options:

 * `--install-linked`: also traverse into any linked modules, and install their dependencies. By default linked modules are not modified. Note that without this option all the required dependencies to build may not be installed.

##### yotta install <module> (in a module folder)
In a module directory, `yotta install <module>` will install the specified module, and any missing dependencies for it. Accepts the following options:

 * `--save`: saves the installed version of the module to the module.json file. This uses the `^` semantic-version specifier to specify that only minor version updates are allowed to be installed, **unless** the module has a 0.x.x version number, in which case the `~` semantic-version specifier is used restrict updates to patch versions only.
 * `--save-target`: saves the installed version of the module (as `--save`), but only when building for the current target. See the `targetDependencies` section of the [module.json reference](#!!!FIXME).

##### yotta install <module> (anywhere)
Download the specified dependency, and install it in a subdirectory of the current directory. Options:

 * `--global`: install the specified module into the global modules directory instead.

##### Examples
```
yotta install simpleog
yotta install ARM-RD/simplelog@0.0.0 --save
```

### yotta update
synonyms: `yotta up`
#### Synopsis
```
yotta update
yotta update <module>
```
#### Description
Update all of the current modules dependencies to the latest matching versions. Or, if a module is specified, update only that module and its dependencies.

Options:
 * `--update-linked`: update the dependencies of linked modules too.

### yotta version
synonyms: `yotta v`
#### Synopsis
```
yotta version [patch | minor | major | <version>]
```
#### Description
Bump the current module's version, set a new version, or display the current version. `patch`, `minor` and `major` declare which part of the major.minor.patch version number to bump.

If the current module is version-controlled by mercurial or git, then the new version is tagged. If the module is version controlled but the working directory is not clean, then an error message is printed.

### yotta login
#### Synopsis
```
yotta login
```
#### Description
Authenticate with the yotta registry. yotta will open a browser to an OAuth login page on the yotta registry, where you can then log in with either GitHub or mbed. This process generates a secret access token that is saved in your yotta configuration file, and which yotta can use to pull from private repositories that you have access to on GitHub or mbed.

You must log in before you can publish modules. Access control for publishing is based on email addresses verified by GitHub/mbed, you can see the email address of the owners with permission to publish a given module using the `yotta owners` command.

No information other than your email address, and a public key generated by your yotta client, is stored by the yotta registry. Even someone with access to the yotta registry's database would not be able to publish modules in your name without stealing information that never leaves your computer!


### yotta logout
#### Synopsis
```
yotta logout
```
#### Description
Remove all saved authentication information from the current computer. Does not revoke access tokens, as GitHub returns the same access token for each computer that you log into yotta on. If you wish to revoke access tokens you can do so on your GitHub account page.


### yotta publish
#### Synopsis
```
yotta publish
```
#### Description
Publish the current module or target to the public yotta registry, where other people will be able to search for and install it.



### yotta link
synonyms: `yotta ln`
#### Synopsis
```
yotta link (in a module directory)
yotta link <modulename>
```
#### Description
Module linking allows you to use local versions of modules when building other modules – it's useful when fixing a bug in a dependency that is most easily reproduced when that dependency is used by another module.

To link a module you need to perform two steps. First, in the directory of the dependency:
```
yotta link
```
This will ensure it has all of its own dependencies installed, and then create a symlink from the global modules directory to the current module.

Then, in the module that you would like to use the linked version of the dependency, run:
```
yotta link <depended-on-module-name>
```
When you run `yotta build` it will then pick up the linked module.

This works for direct and indirect dependencies: you can link to a module that your module does not use directly, but a dependency of your module does.


### yotta link-target
#### Synopsis
```
yotta link-target (in a target directory)
yotta link-target <targetename>
```
#### Description
Like module linking, target linking allows you to use local versions of targets when building modules – it's useful when developing and testing target descriptions.

To link a target you need to perform two steps. First, in the directory of the target:
```
yotta link-target
```
This will create a symlink from the global targets directory to the current target.

Then, in the module that you would like to use the linked version of the target, run:
```
yotta link-target <targetename>
```
When you run `yotta build` (provided you've set `yotta target` to `<targetname>`), the linked target description will be used.

### yotta list
synonyms: `yotta ls`
#### Synopsis
```
yotta list [--all]
```
#### Description
List the installed dependencies of the current module, including information on the installed versions. Unless `--all` is specified, dependencies are only listed under the modules that first use them, with `--all` dependencies that are used my multiple modules are listed multiple times (but all modules will use the same installed instance of the dependency).

### yotta uninstall
synonyms: `yotta unlink`, `yotta rm`
#### Synopsis
```
yotta uninstall <module>
```
#### Description
Remove the specified dependency of the current module (or destroy the symlink if it was linked).

### yotta owners
synonyms: `yotta owner`
#### Synopsis
```
yotta owners list [<modulename>]
yotta owner add <email> [<modulename>]
yotta owner remove <email> [<modulename>]
```
#### Description
List, add, or remove owners from the specified module or target. Owners are people with permission to publish new versions of a module, and to add/remove other owners.

If the current directory is a module or target, then the module name is optional, and defaults to the current module.


## module.json Reference
The `module.json` is used to describe all yotta modules and executables, it lists the dependencies, specifies the license under which the module can be used, and provides other information about the module.




## target.json Reference