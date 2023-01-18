# Goals

The goal is to select an existing driver class, and _make it accessible via the **API**_.  The class can either be one of the hardware driving classes(``mount``, ``camera``, ``focuser``, ``switch``) or a virtual one such as the ``unit`` class.

# Glossary

## ``Location``
A ``Location`` is a string that serves for addressing specific equipment elements.  It is meant to be simple but powerful enough as to allow access to any addressable entity within a _WIS_ (Weizmann Institute for Science) Astro Physics eco-system.

### Examples
Example: 
The ``Location`` **_LAST.2.mount2.camera1_** addresses:
* Camera #1
* On mount #2 (defaulting to the Eastern computer)
* On node #2 (Upper Papua Guinea)
* Of the **LAST** project

Example:
The ``Location`` **_WFAST.1.controller1_** addresses
* Control machine #1 (out of two)
* On node #1 (Neot Smadar)
* Of the **WFAST** project

### Aliases
The ``Location`` mechanism recognizes the following full-names and shortcuts (aliases) for naming the equipment:

|Full Name|Aliases|
|---------|-------|
|controller| ctlr, ctl|
|mount| mnt, m|
|switch| sw, s|
|camera| cam, c|
|focuser| foc, f|
|unit||
## ``Locator``
A ``Locator`` is an object that translates the ``Location`` string into workable information.

Example: The ``Location`` **LOCAL.foc3** addresses
* Focuser #3
* On the local development machine
```matlab
>> l = obs.api.Locator('Location', 'LOCAL.foc3')

l = 

  Locator with properties:

       Location: "LOCAL.focuser3"
    ProjectName: "LOCAL"
         NodeId: []
        MountId: []
      MountSide: [0×0 string]
      EquipType: Focuser
        EquipId: 3
       EquipPos: [0×0 string]
        Project: [1×1 obs.api.Project]
       Hostname: [0×0 string]
      IpAddress: [0×0 string]
    ForceRemote: 0
       IsRemote: 0
        IsLocal: 1
    DriverClass: "obs.focuser"

```

Example: The ``Location`` **LAST.1.mount2w.foc3** addresses:
* Focuser #3
* On mount #2 (specifically, the west computer of mount #2)
* In node #1 (the Neot Smadar site)
* Of project **LAST**

```matlab
> l = obs.api.Locator('Location', 'LAST.1.mount2w.foc3')

l = 

  Locator with properties:

       Location: "LAST.1.2.focuser3"
    ProjectName: "LAST"
         NodeId: 1
        MountId: 2
      MountSide: "w"
      EquipType: Focuser
        EquipId: 3
       EquipPos: "SW"
        Project: [1×1 obs.api.Project]
       Hostname: "last02w"
      IpAddress: "10.23.1.4"
    ForceRemote: 0
       IsRemote: 1
        IsLocal: 0
    DriverClass: [0×0 string]
```
_NOTE_: It has an empty ``DriverClass`` since it defines a ``Remote`` **API** interface (note that ``IsRemote`` is ``true``).  The actual ``DriverClass`` will be defined by the configuration on the remote machine (in this case: ``last02w``).

In the following examples we will detail the various stages for making the existing ``inst.CelestronFocuser`` class accessible via the **API** as a ``obs.api.wrappers.focuser`` class.

# Pick a class
The ``Locator`` mechanism is configured by the ``obs.api.Locator.yml`` file.  Let's assume the default content of the file is:
```yaml
---
#
# This configuration file defines default and specific values
#  for obs.api.Locator.DriverClass fields
#
# On a development machine the values can be locally changed to reflect
#  the hardware driver classes being used.
#
Default:
 mount:     obs.mount
 camera:    obs.camera
 focuser:   obs.focuser
 unit:      obs.unit

Specific:
 mount:     obs.mount
 focuser:   obs.focuser
```

In order to instruct the ``Locator`` to pick the ``inst.CelestronFocuser`` driver class instead of the default ``obs.focuser`` we change the last line into:

```yaml
...

Specific:
 mount:     obs.mount
 focuser:   inst.CelestronFocuser
```

After making the change we can test that the ``Locator`` mechanism will use our choice of ``DriverClass` instead of the default.
>> l = obs.api.Locator('Location', 'LOCAL.foc3')

l = 

  Locator with properties:

       Location: "LOCAL.focuser3"
    ProjectName: "LOCAL"
         NodeId: []
        MountId: []
      MountSide: [0×0 string]
      EquipType: Focuser
        EquipId: 3
       EquipPos: [0×0 string]
        Project: [1×1 obs.api.Project]
       Hostname: [0×0 string]
      IpAddress: [0×0 string]
    ForceRemote: 0
       IsRemote: 0
        IsLocal: 1
    DriverClass: "inst.CelestronFocuser"
```
