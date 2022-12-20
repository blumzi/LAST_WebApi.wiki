# WTF is an API

Well, in general terms, an API is good for you.  It is basically a contract between two interacting pieces of software.
* The **_server_** is the one that implements the interactions
* The **_client_** is the one that can use them.

An API:
* Defines what kind of interactions can be performed (the methods _provided_ by the **_server_** and _callable_ by the **_client_**)
* Defines the parameters for each method (sometimes their types as well)
* Defines the possible return values from each method
* Defines a mechanism for error reporting