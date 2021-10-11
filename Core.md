The core folder is where a majority of the codebase is. It contains multiple modules, which contain routes and code for different actions which can be performed. The util module contains files which are used in the other modules, like the db or configuration.

The main file is where all the routes are registered with fastAPI, as well as the opening of the database. The Authentication file is where the OAuth2 login is generated.

