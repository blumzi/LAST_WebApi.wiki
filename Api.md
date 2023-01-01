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

# Addressability
As much as we need a friend's address in order to send her/him a package, we need to be able to uniquely identify each and every addressable entity within the ecosystem.

We currently define the following addressable entities:
* _``Projects``_ - Our addressing scheme covers the currently known projects, i.e. ``LAST``, ``MAST``, ``PAST``, ``WFAST``
* _``Nodes``_ - Projects such as **_LAST_** will hopefully have more than one _Nodes_ (sites), all over the globe.
* _``Controllers``_ - Central computers that control the site's operations.  There may be one or more per _Node_.  The current **_LAST_** definition includes one machine (``last0``).  We need to address them for central stuff, such as the roof control, weather stations, etc.
* _``Mounts``_ - The current (and only) **_LAST_** node will have 12 mounts. We need to tell them to point to targets, track, park, give us the current coordinates.  The current **_LAST_** project defines 4 telescopes per mount.
* _``Focusers``_ - One per telescope, so 4 per mount.  We need their current position an tell to move to another one
* _``Cameras``_ - One per telescope, so 4 per mount.  We need to tell them to start/stope exposures, etc.

The **_LAST_** **API** defines:

## Equipment
The [Equipment](https://github.com/blumzi/LAST_Api/blob/9ff272b8d3a68018ee75908d32ba71d67eaf802f/%2Bobs/%2Bapi/Equipment.m#L25) class defines the following types:

| Canonical name | Accepted aliases |
|----------|:-------------:|
| ctlr | controller, ctl |
| cam | camera, c |
| foc | focuser, f |
| mount | mnt, m |
| switch | sw |
| unit | u |

## ``Location``

A ``Location`` is a ``strin`` containing the following elements:
* ``<project>`` is one of ``LAST``, ``MAST``, ``PAST``, ``WFAST``
* ``<node#>`` is a number denoting the node-id (site number) withing the above specified ``<project>``
* ``<mount#>[<side>]`` is the mount number within the specified ``node#``.  The mount number can (optoinally) have a ``<side>`` designator. This can be either ``e`` or ``w`` (defaults to ``e``).  When wanting to address a mount control box that is connected to the ``w`` computer (not the default ``e``) one can specify it with, for example ``LAST.1.3w``.
* ``<equip-type>`` is one of the equipment types in the table above (both canonical names and aliases are accepted)
* ``<equip-id>`` is the equipment number, (e.g. camera2 addresses the camera number 2)

The elements can be separated by `.` (dot) delimiters.

### Mount locations
A string with the format ``<project>.<node#>.<mount#>``

Examples:

| Location | Specifies |
|----------|:-------------:|
| LAST.3.2 | Mount #2, in node #3 (Northern Papua Guinea) of project ``LAST`` |
| LAST.3.2w |: Same as above, but accessed via the Western computer |
| MAST.2.4 | Mount #4 in node (site) #2 (nearby Machu Pichu) of project ``MAST`` |

### Equipment locations
A string with the format ``<project>.<node#>.<mount#>.<equip-type><equip-id>``

Examples:

| Location | Specifies |
|----------|:-------------:|
| LAST.3.2.cam3 | Camera #3, Mount #2, in node #3 (Northern Papua Guinea) of project ``LAST`` |
| MAST.2.4.foc4 | Focuser #4, Mount #4 in node (site) #2 (nearby Machu Pichu) of project ``MAST`` |


## Locator

```mermaid
classDiagram
class Locator {
  <<class>>
        Location:    string
        ProjectName: string
        NodeId:      uint32 
        MountId:     uint32
        EquipType:   string
        EquipId:     uint32
        EquipPos:    string
        
        Project:     obs.api.Project
        Hostname:    string
        IpAddress:   string
        IsRemote:    logical
}
```

The [Locator()](https://github.com/blumzi/LAST_Api/blob/9ff272b8d3a68018ee75908d32ba71d67eaf802f/%2Bobs/%2Bapi/Locator.m#L51) constructor parses a ``'Location'`` string into its components.  If the location is on a remote machine, it also populates the remote machine's ``Hostname`` and ``IpAddress`` and sets ``IsRemote`` to ``true``.

Many **_LAST_** **API** class constructors can get either a ``Location`` or a ``Locator`` parameter.  A ``Location`` is internally transformed into a ``Locator``.