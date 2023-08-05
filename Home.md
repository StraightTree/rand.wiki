Welcome to the rand wiki!

# Goal
The objective of this project is to create a versatile random generator for the terminal which runs on all major platforms.
I actively chose to write all the code for argument parsing on my own to gather more experience in TDD and to avoid dependencies.

## Why
Why would somebody invest time in developing a random generator? Well, the main idea came while studying for an exam, where many example questions were available. As a highly motivated student I of course answered all the questions before writing my exam, and did not randomly pick some example question, solved them, an reasoned that, if those were all correct, I probably would have solved the others correct as well ;)
Furthermore, I also like to randomly pick the location for my lunch which also cost me some seconds to open the browser, navigate to a website which provides a random generator, etc. Instead I could have just typed a command in my terminal which is open anyway.

## Features
This project is currently in development, hence some features might be missing or not working as expected. If you find any unexpected behavior, please do not hesitate to open a related _BUG_ issue. 

Here is an overview of currently available and potential future features:
| Brief | Verbose     | Description                                                                            | Available   | Release  | Note |
|-------|-------------|----------------------------------------------------------------------------------------|-------------|----------|------|
| `-h`  | `-help`     | Prints the help page which gives an overview over all available commands               | :full_moon: | `v1.0.0` |      |
| `-r`  | `-random`   | Generates a random number. Additional parameter can specify upper- and lower-bound     | :full_moon: | `v1.0.0` |      |
| `-s`  | `-string`   | Generates a random string. Additional parameter can tail which character set gets used | :full_moon: | `v1.0.0` |      |
| `-l`  | `-length`   | Specifies the exact length of the generated string                                     | :full_moon: | `v1.0.0` |      |
| `-n`  | `-numerous` | Creates multiple outputs with the previously specified action.                         | :full_moon: | `v1.0.1` |      |
| `-c`  | `-choose`   | Chooses one or more items from a given list of items                                   | :new_moon:  |          |      |
| `-g`  | `-group`    | Groups a list of items in same-sized groups                                            | :new_moon:  |          |      |
| `-p`  | `-permute`  | Generates a random permutation of a given list of items                                | :new_moon:  |          |      |
| `-f`  | `-file`     | Instead of specifying a list, a file containing items can be used                      | :new_moon:  |          |      |
| ` -v` | `-version`  | Displays the currently used version                                                    | :new_moon:  |          |      |
| `-b`  | `-beautify` | Beautifies the output                                                                  | :new_moon:  |          |      |

A description of available features for a certain version can be found in the corresponding [README.md](https://github.com/StraightTree/rand/blob/main/README.md) of each release.

## Installation 
Currently there is no installer available, hence you need to checkout the desired version and compile it by yourself. To do so, you can use the already available `CMakeList` file. After successful compiling and linking the application, you can create an entry in the PATH variable to instantaneous launch the application when needed, without having to remember the path where it is located.


## Collaboration
If you want to collaborate or have some feature ideas, either contact me, or just open a pull-request with the desired changes.

> Note: To make it easier for collaborators, a uniform notation should be used. Therefore, the the [Google Style Guide for C++](https://google.github.io/styleguide/cppguide.html#File_Names) must be followed!