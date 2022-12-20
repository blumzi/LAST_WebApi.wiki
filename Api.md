# WTF is an API

Well, in general terms, an **API** is good for you.  It is basically a **contract** between two interacting pieces of software.
* The **_server_** is the one that implements the interactions
* The **_client_** is the one that can use them.

An **API**:
* Defines what kind of interactions can be performed (the methods _provided_ by the **_server_** and _callable_ by the **_client_**)
* Defines the parameters for each method (sometimes their types as well)
* Defines the possible return values from each method
* Defines a mechanism for error reporting

Some more about **API**s, from [RedHat](https://www.redhat.com/en/topics/api/what-are-application-programming-interfaces).

**_NOTE_**:
<p> Usually an API deals with the low level interaction between entities in an ecosystem, not so much with the higher level (the business logic) of the interactions, such as:

* When should the **_client_** call these beautiful methods?
* What are valid sequences?
* How should the **_client_** deal with failures?
</p>

# What is the **_LAST_** **API**?

The **_LAST_** **API** is a unified definition of:
* The entities available in a **_LAST_** ecosystem
* How can these entities be addressed
* What methods and properties does each entity provide
* A mechanism of using these entities, whether they are local to the machine on which the **_client_** runs or remote.