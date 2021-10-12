The util folder contains a few parts which are used throughout the codebase. 

bigWigUtil contains helper functions for interfacing with the bigWigUtils like bigWigSummary

PLConfig is where all config options are defined with default values and loaded from the config file.

The most important things which might need to be changed are the client_id, client_secret, and auth_redirect. The client_id and client_secret are generated on google cloud platform. The auth_redirect needs to be changed from localhost:8080 to whatever url is being used to serve the application.

PLdb is where the different databases are defined. Each db inherits from classes defined in [simpleBDB](https://github.com/deltarod/simpleBDB). 