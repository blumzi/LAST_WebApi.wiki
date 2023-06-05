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
* _``Units``_ *complete*
* _``Mounts``_ - The current (and only) **_LAST_** node will have 12 mounts. We need to tell them to point to targets, track, park, give us the current coordinates.  The current **_LAST_** project defines 4 telescopes per mount.
* _``Focusers``_ - One per telescope, so 4 per mount.  We need their current position an tell to move to another one
* _``Cameras``_ - One per telescope, so 4 per mount.  We need to tell them to start/stope exposures, etc.
* _``Power switches``_ - Ip accessible power switches.  We use them to power on/off our mounts, cameras or focusers.

The **_LAST_** **API** defines:

## Equipment
The [Equipment](https://github.com/blumzi/LAST_Api/blob/9ff272b8d3a68018ee75908d32ba71d67eaf802f/%2Bobs/%2Bapi/Equipment.m#L25) class defines the following types:

| Canonical name | Accepted aliases |
|----------|:-------------:|
| ctlr | controller, ctl |
| cam | camera, c |
| foc | focuser, f |
| mount | mnt, m |
| pswitch | psw,ps |
| unit | u |

## ``Location``

The following paragraphs use the following notations:
* ``<field-name>``: Placeholder for a variable field name
* {``alt1``|``alt2``|``alt3``}: Three alternative literals
* [``<field-name>``]: Optional field name


The following location types are supported

### Controller locations

At each project node there may be one or more controler machines.  For example, the **LAST** project has a single controller machine at the _Neot Smadar_ site.  It is named **``last0``**.

**_Canonical_**: 
* ``<project-name>``.``<node#>``.{``controller``|``ctlr``|``ctl``}[``<id>``]

**_Examples_**:
* ``LAST.1.controller1``
* ``MAST.1.ctlr2``


### Mount locations

At each project node there may be one or more mounts.  For example, the **LAST** project has:
* Twelve mounts at the _Neot Smadar_ site.
* Each mount has two addressable machines, one on each ``<mount-side>`` the Eastern and the Western one.
* If no ``<mount-side>`` is specified, the default is East (``e``)
* The _mount location_ addresses the mount control box, which is connected to the ``<mount-side>`` machine

**_Canonical_**: 
* ``<project-name>``.``<node#>``.{``mount``|``mnt``|``m``}``<mount-id>``[``<mount-side>``]

**_Examples_**:
* ``LAST.1.mount07e``
* ``MAST.1.m12w``

### Unit locations

A unit is a logical entity that wraps under its wide wings all the intricacies of the per-mount hardware (i.e. the mount controllers, cameras and focusers).  The **LAST** project has one unit per mount, thus 12 units in total.

The unit will supply per-mount services, such as:
* startup - energizes mount motors (if not already energized), cools-down the cameras (if above set-point) and sets things like readout-mode.
* shutdown - reverses the startup procedure
* autofocus - runs the autofocus loop on all the focuser/camera pairs

Guidelines:
* There will be only one unit entity per mount (even though there are two computers)
* The unit location string does not have a mount-side
* On each of the two computers there will be only one unit object that controls local hardware (mount, cameras, focusers) and forwards requests to its peer unit on the seconds computer

**_Canonical_**: 
* ``<project-name>``.``<node#>``.{``unit``|``u``}``<unit-id>``

**_Examples_**:
* ``LAST.1.unit07``
* ``LAST.1.u12``

### Power switch locations

Each of the **LAST** project mounts has two IP addressable power switches, one per mount side (either '**e**' or '**w**')

**_Canonical_**: 
* ``<project-name>``.``<node#>``.{``pswitch``|``ps``|``p``}``<pswitch-id>``[``<pswitch-side>``]

**_Examples_**:
* ``LAST.1.pswitch07e``
* ``MAST.1.ps12w``


### Equipment location

The machines on each ``<mount-side>`` control:
* Physical equipments (e.g. focusers, cameras)
* Virtual equipments (e.g. units)
Each of these equipment items a located via their specific machine.

**_Canonical_**:
* ``<project-name>``.``<node#>``.{``mount``|``mnt``|``m``}``<mount-id>``[``<mount-side>``].``<equip-type><equip-id>``

**_Examples_**:
* **``LAST.1.mount2.camera1``** - Camera #1 of mount #2

|Field|Value|
|-----|-----|
|ProjectName|**LAST**| 
|NodeId|**1**|
|MountId|**2**|
|MountSide|**e**|
|EquipType|**Camera**|
|EquipId|**1**|

* **``LAST.1.mount3.focuser3``** - Focuser #3 of mount #3

|Field|Value|
|-----|-----|
|ProjectName|**LAST**| 
|NodeId|**1**|
|MountId|**3**|
|MountSide|**w**|
|EquipType|**Focuser**|
|EquipId|**3**|

## Locator


The [Locator()](https://github.com/blumzi/LAST_Api/blob/9ff272b8d3a68018ee75908d32ba71d67eaf802f/%2Bobs/%2Bapi/Locator.m#L51) constructor parses a ``'Location'`` string into its components.  It then:
* Veryfies the ``Location`` is valid.
* Produces a canonical version of the ``Location`` (which can use shortcuts and aliases for the various name components)
* Populates the various ``Locator`` fields, so they can be used in a programmatic manner
* Verifies that the numerical values are within bounds (using ``Project.ScopesPerMount`` and ``Node.Mounts``)
* Verifies that EquipId and MountSide correspond to the **LAST** project definition (camera and focuser IDs **1** and **2** on the **_East_** side, **3** and **4** on the **_West_** side)
* Decides based on the ``MountId`` and ``MountSide`` what the ``Hostname`` will be and resoves the respective ``IpAddress``
* Based on the ``IpAddress`` decides whether a ``Local`` (when ``IpAddress == 127.0.0.1``) or a ``Remote`` (when IpAddress is not the ``localhost`` or the ``ForceRemote`` argument was ``true``) API object will be used to reach this specific ``Location``
* The last step is to find which driver object will be used o access this ``Location``.  This uses the ``LAST_config/config/Locator.yml`` configuration file.

_Example_:
```matlab
>> l = obs.api.Locator('Location', 'LAST.1.mount12w.focuser4')

l = 

  Locator with properties:

      Canonical: "LAST.1.mount12w.focuser4"
    ProjectName: "LAST"
         NodeId: 1
        MountId: 12
      MountSide: "w"
      EquipType: Focuser
        EquipId: 4
       Quadrant: NW
        Project: [1×1 obs.api.Project]
           Node: [1×1 obs.api.Node]
       Hostname: "last12w"
      IpAddress: "127.0.0.1"
       IsRemote: 0
        IsLocal: 1
    DriverClass: "inst.CelestronFocuser"

>> l.Project

ans = 

  Project with properties:

               Dialect: LAST
        ScopesPerMount: 4
    ConfiguredProjects: [1×4 struct]

>> l.Node

ans = 

  Node with properties:

           Name: "Neot Smadar"
    ProjectName: "LAST"
         NodeId: 1
         Mounts: 12
```
### Configuration
The ``Locator`` object can be configured via the ``LAST_config/config/obs.api.Locator.yml`` file (see sample below)
```yaml
---
#
# This file configures values for obs.api.Locator.DriverClass field
#
# If a specific overwrite exists, it takes precedence.  If not, the respective
#  default is used.
#
# NOTE:
#   The equipment names must be canonical (i.e.: mount, camera, focuser, unit)
#

default:
 mount:     obs.mount
 camera:    obs.camera
 focuser:   inst.CelestronFocuser
 pswitch:   inst.tinycontrolIPpowerSocket
 unit:      obs.unit

#
# Per-host overwrites.  The example below shows, for host last02e:
#  - A specific focuser class
#  - A default focuser class
#  - A default camera class
#  - Other, not specified, equipment types will get their value(s) from
#     the defaults above.
#
# last02e:
#   focuser2: specific.class.for.focuser.2.on.last02e
#   focuser:  default.focuser.class.on.last02e
#   camera:   default.camera.class.on.last02e
#

#
# Entries for the 'LOCAL' project.  This is used for local (on the current host)
#  development of API entities.
#
# NOTES:
#  - The LOCAL section should ALWAYS be commented-out when checked-in
#  - The LOCAL entry actally FAKES a real machine and, as such it MUST
#     fake some more information:
#      NodeId and ProjectName - are taken from config/obs.api.Nodes.yml/This.{NodeId,ProjectName}
#
#      MountId, MountSide - must be supplied in the 'LOCAL' entry below
#
#
#LOCAL:
# focuser: inst.CelestronFocuser
# MountId: 7
# MountSide: e
```
The file serves two purposes:
* Specify the driver class to be used each-and-every equipment on **LAST** hosts.  This should deal both with _in-the-field_ and _development-time_ configuration.  There is a **``default``** entry (mandatory) and _host-specific_ entries that can override the defaults.
* Configure the special case of the ``LOCAL`` development machine (allows development on a machine which is not a **LAST** machine.