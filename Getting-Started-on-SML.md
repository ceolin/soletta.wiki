# Overview

If you're new to Soletta Machine Learning (SML), here are a few steps to create a simple software using its [C API](http://solettaproject.github.io/docs/sml-api/). 

See [[Soletta Machine Learning]] for a introduction to the project and learn a bit about machine learning.

For instructions on how to use machine learning on flows written with Soletta, see [[How to add machine learning to flows]]

 * [Building](#building)
 * [Modeling the solution](modeling-the-solution)
 * [Coding](#coding)
 * [Fine tunning](#fine-tuning)
 * [Code samples](#code-samples)

# Building

Start by cloning Soletta Machine Learning [git](https://git-scm.com/) repository:

    $ git clone git@github.com:solettaproject/soletta-machine-learning.git

Install the dependencies: fuzzylite, fann and soletta

fuzzylite is fuzzy logic control library written in C++:
 * Web site: http://www.fuzzylite.com/
 * github: https://github.com/fuzzylite/fuzzylite.git
 * you may need to tweak fuzzylite.pc.in a bit (change Cflags: -I${includedir}/fl for Cflags: -I${includedir})
 * you may find packages for your distro as well

FANN is a neural network library.
 * Web site: http://leenissen.dk/fann/wp/
 * github: https://github.com/libfann/fann
 * some distros like Fedora, has Fann in its rpm repository.

Soletta is a framework for making IoT devices. Some Soletta's data types are used by SML. Also SML provides a module for Soletta that depends on it.
 * Web site: http://solettaproject.org/
 * github: https://github.com/solettaproject/soletta

[CMake](http://www.cmake.org/) building system is used to build SML, so it's required to install it.

After dependencies are properly installed, it's time to build SML:

    $ cd soletta-machine-learning/
    $ mkdir build/
    $ cd build/
    $ cmake ..
    $ make

# Modeling the solution

Before start coding, it's a good idea to think about the problem and try to answer a few questions:
 * What is it trying to learn?
 * What would be the input and output variables?
 * What engine is better to this specific problem? See [this section](https://github.com/solettaproject/soletta/wiki/Soletta-Machine-Learning#engines-comparison) to learn about their differences.
 * (For fuzzy only) How can these variables change? Take on consideration the type of variables, ranges, how should they be separated on terms.

# Coding

The SML main flow consist in the following steps:

 * [Choose an engine (ANN or Fuzzy)](#choose-engines)
 * [Create the inputs and outputs variables](#add-variables)
 * [Register the read callback](#register-read-callback)
 * [Register the change callback](#register-change-callback)
 * [Read the variable value, set it in SML and call process()](#call-process)

## Choose engines

## Add variables

## Register read callback

## Register change callback

## Call process()

# Fine tuning

SML supports a lot of customization, even some options specific for each engine.

To learn more about it, check the project's [online API](http://solettaproject.github.io/docs/sml-api/)

If you prefer, it's possible to build it online

    $ cd machine-learning/build/ 
    $ make doc

It depends on [Doxygen](http://www.stack.nl/~dimitri/doxygen/)

# Code samples

There is a directory inside soletta-machine-learning repository with a few code samples:

    $ cd machine-learning/examples/

List:
 * [Simple input/output](https://github.com/solettaproject/soletta-machine-learning/blob/master/examples/example_in_out.c)
 * [Simple neural network](https://github.com/solettaproject/soletta-machine-learning/blob/master/examples/example_ann.c)
 * [Light dimmer](https://github.com/solettaproject/soletta-machine-learning/blob/master/examples/example_simple_dimmer.c)
 * [Air conditioner](https://github.com/solettaproject/soletta-machine-learning/blob/master/examples/example_air_conditioner.c)
 * [Foosball score](https://github.com/solettaproject/soletta-machine-learning/blob/master/examples/foosball_example.c)
