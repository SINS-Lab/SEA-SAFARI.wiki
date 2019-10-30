## Here we have a discussion of the input file format used for Sea-Safari.

This file format is very similar to the one for SAFARI, and is directly based on it, it has had some changes however.

A sample input file, with comments describing the settings, can be found here: [Sample Input File](https://github.com/SINS-Lab/SEA-SAFARI/blob/master/bin/Debug/sample.input)

The input file consists of three main types of lines:
1. Comment lines, these all start with a #
2. Blank lines
3. Settings lines, these must be in a particular order

### Comment lines
These start with a #, and can contain anything else afterwards, these are ignored by the input file parser.

### Settings lines
These lines must occur in a specific order, as they are sequentially parsed, and are assumed to contain specific sets of values, based on the order in which they are encountered.

Numeric values use standard parsing to read the file, note that some values are integers, others are floating point.
Boolean values consider "t" to be true, and all else to be false.