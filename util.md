The util folder contains a few parts which are used throughout the codebase. 

bigWigUtil contains helper functions for interfacing with the bigWigUtils like bigWigSummary

PLConfig is where all config options are defined with default values and loaded from the config file.

PLdb is where the different databases are defined. Each db inherits from classes defined in [simpleBDB](https://github.com/deltarod/simpleBDB). 