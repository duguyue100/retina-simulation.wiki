This package is written in `Python`, therefore you are suggested to setup a `Python` environment on your machine.
Note that the package is developed within `*nix` OS, so the supports for `*nix` distributions such as `Ubuntu`, `Fedora`, `Mac OS X` are prioritized.

## Anaconda Python Distribution

Major `*nix` distributions have their default `Python` installations which are using for running some system scripts. It's not a good idea of messing with them. Instead, we strongly suggest that you should setup your `Python` environment using `Anaconda`, a specific `Python` distribution for Scientific Computing and Data Analysis. You can get `Anaconda` from [here](https://www.continuum.io/downloads). And please follow the installation instructions carefully.

`Anaconda` will decompress itself to some folder, and this folder contains all the packages you will need to run your `Python` scripts. And because `Anaconda` is located at a folder, you can simply remove the folder when you want to uninstall it.

## Get Required Packages

_We assumed that you are using `Anaconda` as your `Python` distribution._

+ `OpenCV3`: follow the install instruction from [here](https://anaconda.org/menpo/opencv3)

   `OpenCV3` is the key `Python` package you need in order to run our code. Although it's possible to build `OpenCV3` from scratch through the source code, it's fairly complex if you are new to `*nix` systems. Note that this `Anaconda` binary build does not include `FFMEPG` support.

+ `FFMPEG`: follow the install instruction from [here](https://anaconda.org/soft-matter/ffmpeg)

   `FFMPEG` is a powerful solution to record, convert and stream audio and video. Although there are various way of install it from `*nix` distributions packaging systems. If you are looking for a safe play, you can straightaway use the build from `Anaconda`.

+ `PyAV`: follow the install instruction from [here](https://anaconda.org/soft-matter/pyav)

   `PyAV` is that package that wraps most `FFMPEG` functions and allows you to work with video files easily.


## Developer Guide

If you want to contribute to this project, please follow this guide strictly.

Writing __Good Code__ is fairly hard. It involves in serious algorithm design, your taste of code and your style of writing. Here we present a relatively soft approach for keeping the code quality.

1. All the codes must follow [PEP-8](https://www.python.org/dev/peps/pep-0008/) style guide.
2. All the codes must be tested and passed before merging to the code base.
3. All the codes must contain doc-strings where all parameters are documented.
4. Project versioning is following [Semantic Versioning 2.0.0](http://semver.org/)

### Suggested development environment setup

[Atom](https://atom.io/) is so far the best editor I found for writing `Python` scripts.
It has been improved significantly recently and the configuration can be easily learned.

You can install following packages for great `Python` support:

+ `autocomplete-python`: for autocomplete service
+ `python-tools`: for some convenient functions such as Go To Definition, etc.
+ `script`: for running `Python` script.
+ `terminal-plus`: for running extra terminal commands
+ `linter`: code checker
+ `linter-flake8`: checking if `Python` code matches PEP-8 standard. (VERY IMPORTANT)
+ `git-plus`: a easy-to-use tool for Git in Atom.
+ `atom-beautify`: auto-formatting
+ `minimap`: landscape of entire script

The above mentioned packages should give you a comfortable development environment.
(I didn't mention debugger since I don't really use debugger that much with `Python`)
And it will force you fit into PEP-8 standard while you are coding.

### Social Coding with Git

It's important to understand and use `Git` for source code control all the time.
It really helps everyone to keep track everything.

A typical coding paradigm would be:

1. Fork original repo/create a branch
2. Make your changes
3. Send a pull request if you want your changes to be included in the original repo
4. Sync your fork to-date by following [here](https://help.github.com/articles/syncing-a-fork/)
5. Go back to step 2

GitHub has provided a great introduction on this [flow](https://guides.github.com/introduction/flow/).
Please read it carefully.