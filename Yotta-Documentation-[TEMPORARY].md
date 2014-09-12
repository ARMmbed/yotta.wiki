(this documentation is temporary, and will be converted to a github site with custom styling)

## Introduction to yotta
Yotta is a way of building better software for C-family languages (that's C, C++ and Objective-C). It's a command line tool `yotta`, but also a culture of building software components that do one thing well, declare a clear interface, and can be re-used.


## Installing



## Getting Started
```sh
yotta init
yotta build
yotta publish
```

## Tutorial

## Writing Re-usable Software
Writing re-usable software is means much more than just bundling your software as a yotta module. It's a culture (or cult, if you prefer ;) with a set of rules that make software more re-usable. In C/C++ software development these rules are rarely followed – and our favourite languages even ship with standard libraries that break them – but to yotta they are essential.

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

