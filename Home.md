# Welcome to the SEA-SAFARI wiki!

This is a continuation of [SAFARI](https://github.com/SINS-Lab/SAFARI), written in C++, in an object oriented fashion.

This version allows for more easily editing of the data-structures used for the lattice and ions, allowing for future optimizations of the code.

## New features in Sea-Safari
* Proper support for generating lattices with particular face cuts
* XYZ output for entire lattice, with consistent site ordering
* More options on trajectory error detection/culling

## Improvements on old SAFARI
* Better support for loading in pre-generated lattices, this time allowing arbitrary sizes
* Order of magnitude or two faster site lookups on large lattices
* Improvement on documentation on how the routines work

## Disadvantages from old SAFARI
* Slower at running trajectories on extremely tiny lattices.
* Order of magnitude or two increase in RAM use.