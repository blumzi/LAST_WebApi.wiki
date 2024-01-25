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
The ``Location`` mechanism recognizes the following canonical-names and shortcuts (aliases) for naming the equipment:

|Canonical Name|Aliases|
|---------|-------|
|controller| ctlr, ctl|
|mount| mnt, m|
|pswitch| psw, ps|
|camera| cam, c|
|focuser| foc, f|
|unit|u|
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
    DriverClass: "inst.CelestronFocuser"
```

So, we convinced the ``Locator`` to use our class, moving on ...

# Decorate the class
Our ``inst.CelestronFocuser`` may have a ornucopia of properties and methods for its own, private life cycle.

We need to select the properties and methods that will be exported to the **API**.  Only they will be included into the **API** wrapper.

More on **API** decorations [here](WrappedEquipment#decorations).

To test that our **API** decorations actually do what we expect them to do, we can make the **API** object and check the resulting ``obs.api.wrappers.focuser`` object.

# Make an **API** wrapper

**API** wrappers are actually Matlab classes that get created on-the-fly when we call the ``obs.api.makeApi`` function.

We define two classes in this context:
* The **_wrapped-class-_**, in our case ``inst.CelestronFocuser``
* The **_wrapper-class_**, in our case ``obs.api.wrappers.focuser``

The following apply:
* The wrapper source files reside in ``~/matlab/LAST/LAST_Api/+obs/+api/+wrappers/<wrapper-class>.m``
* If the **_wrapper-class_** source file exists and is not out-of-date, it is used
* If the **_wrapper-class_** source file doesn't exist or is out-of-date, it is created (or overwritten).
* The **_wrapper-class_** source file is out-of-date if one or more of the following applies
  * Any of the **_wrapped-class_** source files is newer than the **_wrapper-class_** source file.
  * The **_wrapper-class_** source file doesn't exist at all
* The **_wrapper-class_** source file may be deleted at any stage (it is ignored by ``git``) and will be created when the next ``obs.api.makeApi()`` is called

The next step will be to test the **API** wrapper object.

# Test local **API**

Let's create an **API** object for our focuser

```matlab
>> f = obs.api.makeApi('Location', 'LOCAL.foc3')
10:32:13.153 [INF] Wrapper.make: Using existing wrapper for 'inst.CelestronFocuser' in '/home/ocs/matlab/LAST/LAST_Api/+obs/+api/+wrappers/focuser.m'
{inst.CelestronFocuser} Expected configuration obs.focuser/obs.focuser..create.yml not found, using default values
Release the mirror of the telescope using the two black knobs at the bottom!!!
Is the mirror unlocked? [y/n]
y
10:32:14.598 [INF] Created semaphore with 'Key'=0xBABE5003 (3133034499) for EquipType='Focuser' EquipId=3
10:32:14.601 [INF] ApiBase.createDispatch: Created 'focuser' API (DriverClass=inst.CelestronFocuser) for Location='LOCAL.focuser3'

f = 

  focuser with properties:

              Created: '2023-01-17 14:55:57.435'
         WrapperClass: "obs.api.wrappers.focuser"
    WrappedProperties: [0×1 containers.Map]
       WrappedMethods: [0×1 containers.Map]
     WrappedClassMeta: [1×1 meta.class]
              Locator: [1×1 obs.api.Locator]
                Local: [1×1 inst.CelestronFocuser]
               Remote: []
         WrappedClass: "inst.CelestronFocuser"
```
If this example were derived from a work-in-progress case (at least some of the properties and/or methods of the ``WrappedClass`` were decorated with the ``**api**`` tag, the ``WrappedProperties`` and ``WrappedMethods`` would hold the respective lists.

We can examine the ``f.Locator`` object and check it has the right contents.

The ``f.Local`` object is actually an instance of the ``WrappedClass``, in our case ``inst.CelestronFocuser``.

We can check the object's class with:
```matlab
>> class(f)

ans =

    'obs.api.wrappers.focuser'
```

We can have a look at the source with:
```matlab
edit obs.api.wrappers.focuser
```

Assuming the ``Position`` property was decorated with an **api** tag, we can get its value with
```matlab
f.Position
```

# Test a remote **API**

# Examples of working urls:

*  http://127.0.0.1:5000/ocs/api/v1/focuser/1/Limits

# Guidelines
This is a bunch of guidelines for developing a well-behaved hardware driver to be employed under the `Lipp` wrapper.

## Reminders
* The driver will run as an obs.api.makeApi object, and as such:
  * Only the method and properties decorated as `api` will be used
  * The object's `Logger` field will be auto-populated and the `reportXXX` methods (inherited from `LAST_Handle`) will use it.
    * `report(msg)` will produce a `LogLevel.Info` message
    * `reportError(msg)` will produce a `LogLevel.Error` message
    * `reportException(ex, msg)` will produce a `LogLevel.Error` message and throw `ex`.  Best used in `catch` blocks to log and propagate the caught exception.
* The driver will run under a `obs.api.Lipp.loop()` which
  * Receives a request (method or property call with optional parameters)
  * Calls the driver's respective method or property
  * Bundles the resulting output(s) or exception and sends the response back
* Only the `mount`, `camera` and `focuser` drivers are used.

## Guidelines
* A device driver receives a `Locator` object as a constructor parameter.  It should attempt to connect **_ONLY_** to the interface (serial port/SDK unit) defined in the configuration file (derived from the `Locator.EquipmentId` field).  Searching for other serial ports may lead it to lock resources destined to other `EquipmentId`s
* Device drivers **MUST** implement a `deviceInfo()` method that returns a structure with stuff such as:
  * The serial port and baud rate used
  * The maker, model and serial number of the detected device
  * Any other information that may identify the detected device
* Should implement the [Activities](https://github.com/blumzi/LAST_WebApi/wiki/Activities) policies.
* Settable properties should be specifically [decorated](https://github.com/blumzi/LAST_WebApi/wiki/WrappedEquipment#property-decorations)
* The `focuser` driver should provide an `OptimalPosition` property.
  * The getter reads it from the focuser's config file.  Returns empty if no value exists.
  * The setter saves the value in the focuser's config file.
* Example for use of an `onTimer` functionality (in this case, for a `focuser` driver)
```matlab
import obs.api.activities.FocuserActivities

class FocuserDriver < Last_Handle & obs.api.activities.Activity
  LastStatusTic = intmax('uint64')
  InterStatusInterval = 5 % seconds

  %
  % A driver specific structure for this driver's status, in this case may contain
  %  the focuser's position.  Will be incorporated in Obj.status() responses.
  %
  LatestStatus

  function onTimer(Obj)
      ...
      if Obj.isActive(FocuserActivities.Moving) && focuserIsNotMoving
         Obj.endActivity(FocuserActivities.Moving);
      end

      %
      % Check if end conditions for any in-progress activities are met and
      %  use Obj.endActivity accordingly.
      %

      if Obj.LastStatusTic == intmax('uint64') or toc(Obj.LastStatusTic) >= Obj.InterStatusInterval
        Obj.LatestStatus = getStatus();
        Obj.LastStatusTic = tic;
      end
      ...
  end

end
```
* _**Device probing**_:  The **Lipp** matlab wrapper will periodically attempt to probe the underlying device.  This is an attempt to deal with non-responsive devices, cabling problems, etc.  It will report to the upstream (python) layer, via a dedicated socket, the status of the probe.  The following need to happen:
  * The matlab device driver **SHOULD** implement a method named ``probe()`` returning a boolean.  The method will attempt to communicate with the actual device (some benign dialogue, send it something, get something back).  This **MUST** be done in a non-blocking (or under timeout) manner.  The returned boolean reflects whether the dialogue succeeded or not.
  * The upstream (python) layer will have a dedicated thread that will blockingly listen for the ``probe()`` results and update the `AnswersToProbe` field in the device's status (along with the time of the last positive response)
  * **_Note_**: the existing ``Lipp`` implementation whines if the device's class does not provide a ``probe()`` method.
  * _Suggestion_: for a more meaningful probing mechanism, I suggest the device driver will return a JSON dictionary, as follows:
```json
{
   "Responds": true # or false
   "Fault": {
      "Symptoms": null # [ "list", "of", "symptoms", "one", "per", "line" ]
      "Recovery": null # or one of "in-progress", "succeeded", "failed"
      "Action":   null # or one of "restart-driver", "power-cycle" (implies driver restart)
   }
}
```