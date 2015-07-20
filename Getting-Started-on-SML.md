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

Let's consider a very simple scenario, a product composed by a presence sensor, a switch and a light bulb.
So when the user gets in the her room presence sensor reads "on", the user press the switch turning the light on.
When the user is leaving the room she disable the switch, turning the lights out, and the presence sensor reads "off".

The SML main flow consist in the following steps:

 * [Choose an engine (ANN or Fuzzy)](#choose-an-engine)
 * [Create the inputs and outputs variables](#add-variables)
 * [Register the read callback](#register-read-callback)
 * [Register the change callback](#register-change-callback)
 * [Read the variable value, set it in SML and call process()](#call-process)

## Choose an engine

Let's use fuzzy engine for demonstration purposes, but both engines should be do fine for such scenario.

Start creating a file hello_world.c including general purpose header sml.h and sml_fuzzy specific for
the chosen engine. sml_ann.h would be included if neural network would be used.

Also, create the main() function. For now, just create a sml instance and delete it later.
This instance will be used to add variables, receive values, and process this data making it possible to predict output.

    #include <sml.h>
    #include <sml_fuzzy.h>
    
    int 
    main(int argc, char **argv) {
        Sml *sml;

        sml = sml_fuzzy_new();

        // TODO: everything else

        sml_free(sml);

        return 0;
    }

So after compiling it:

    $ gcc hello_world.c -o hello_world `pkg-config --cflags --libs sml`

You should be able to run it:

    $ ./hello_world

but it won't do anything useful yet.

## Add variables

In this scenario, there are only two variables:
 * one input variable, the presence sensor, that may be 0 or 1
 * one output variable, the light state, that also can be 0 or 1 (representing on / off)

So let's declare these variables:

    Sml_Variable *sensor, *light;

And add them to our example, after the sml instance creation and before its deletion - where was marked with _TODO_. The range (from 0 to 1), and terms must to be defined.

Terms are a way to split the values in the range in meaningful parts. Fuzzy supports some functions to describe them, as ramps, triangles and others. Since they're binary variables, using two ramps, one starting on 0 and other ending on 1, with a small overlap between them, seems good enough. This way, it will try to predict the output for any possible value being more certain about it on extremities.

To learn more about terms, see [[https://github.com/solettaproject/soletta/wiki/Soletta-Machine-Learning#terms]].

We don't need to explicitly delete this variables or terms later, since it'll be done when sml_free() is called.

    sensor = sml_new_input(sml, "PresenceSensor");
    sml_variable_set_range(sml, sensor, 0, 1);
    sml_fuzzy_variable_add_term_ramp(sml, sensor, "Off", 0, 0.6, 1);
    sml_fuzzy_variable_add_term_ramp(sml, sensor, "On", 0.4, 1.0, 1);
    
    light = sml_new_output(sml, "Light");
    sml_variable_set_range(sml, light, 0, 1);
    sml_fuzzy_variable_add_term_ramp(sml, light, "Off", 0, 0.6, 1);
    sml_fuzzy_variable_add_term_ramp(sml, light, "On", 0.4, 1.0, 1);

## Register read callback

## Register change callback

## Call process()

## Final code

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
