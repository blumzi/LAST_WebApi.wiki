# Activities
An activity is a non-momentary endeavour that:
* Starts
* Continues
* Ends

A few examples:
* `Moving` is a `focuser` activity that:
  * Starts when `focuser.relMove` is called
  * Continues while the focuser moves to the specified position
  * Ends when the focuser reaches the target vicinity and stops
* `StartingUp` may be a `unit` activity that:
  * Starts when `unit.startup()` is called
  * Continues while all the `unit`'s sub-components go through their `startup` procedures
  * Ends when all the sub-components have ended their `startup` procedures (their own `StartingUp` activity has ended)
* `Parking` is a `mount`-specific activity that exists while the `mount` is parking.

# How are they used?
Orchestrating components (e.g. `units`, `super-units`)
 * Initiate their own activities (e.g. `start_activity(UnitActivities.StartingUp)`)
   * Initiate activities within their sub-components by calling their respective **API** functions (e.g. `mount.startup(); for c in cameras: s.startup(); for f in focusers; f.startup()`)
   * Monitor the status of the sub-component activities by calling the sub-components' `status()` **API** function and checking the `activities` field in the response.
 * End their own activities (e.g. `end_activity(UnitActivities.StartingUp)`) when all the sub-components' activities have ended (as reported by the `status()` **API** function)

# Cross language implications
Some components (orchestrators such as `unit`, `superunit`, `monitor`) are written in `python` while others (the actual equipment drives, `mount`, `focuser`, `camera`) are written in `matlab`.  The components share information via `JSON` encoded messages.

The `activities` fields:
* Are declared as `IntFlag` in python`
* Are declared as `enumeration` in `matlab`
* Allow bitwise operations (e.g. `or`, `and`, `xor`) in both languages
* Are transported as integers in `JSON` `status()` responses
* **_MUST_** use the **SAME** name-to-value convention in both languages.  When the `camera` driver (matlab) reports that the activity `CameraActivities.Exposing` (`(1 << 4)`) is active, the `unit` **MUST** understand the very same thing.

This is the state-of-art of the python definitions as per Dec. 6th, 2023:
```python
from enum import IntFlag

class UnitActivities(IntFlag):
    StartingUp = (1 << 0)
    ShuttingDown = (1 << 1)
    Slewing = (1 << 2)
    Autofocusing = (1 << 3)
    Exposing = (1 << 4)
    Aborting = (1 << 5)

class MountActivities(IntFlag):
    StartingUp = (1 << 0)
    ShuttingDown = (1 << 1)
    Slewing = (1 << 2)
    Parking = (1 << 3)
    Homing = (1 << 4)

class CameraActivities(IntFlag):
    StartingUp = (1 << 0)
    ShuttingDown = (1 << 1)
    CoolingDown = (1 << 2)
    WarmingUp = (1 << 3)
    Exposing = (1 << 4)

class FocuserActivities(IntFlag):
    Moving = (1 << 0)
    Calibrating = (1 << 1)
```

Matlab usage.  We use the `CelestronFocuser` code in the example below. 

* The class definition subclasses, in addition to `obs.focuser`, also `obs.api.activities.Activity`.
```matlab

classdef CelestronFocuser < obs.focuser & obs.api.activities.Activity
...
```

* The function `moveRelative` starts the activity
```matlab
import obs.api.activities.FocuserActivities

function moveRelative(F, Increment)
% Make a relative focuser motion
    F.startActivity(FocuserActivities.Moving);
    F.Pos = F.Pos + Increment;
end
```

* The timer handler will end the activity after the focuser stops moving.
```matlab
import obs.api.activities.FocuserActivities

function onTimer()
...
    if F.isActive(FocuserActivities.Moving) && focuserIsNotMoving
       F.endActivity(FocuserActivities.Moving);
    end
...
end
```
# Reporting activities status
* **ALL** Matlab drivers will report the current state of their activities via an `Activities` field in their `status()` responses.
* The field is an integer (actually a bitwise `or` of all their on-going activities)
* The orchestarting component (`unit` or `superunit`) will use the field to decide whether its sub-components:
  * Are busy (`Activities != Idle`)
  * Are ready to accept commands (`Activities == Idle`)
  * Should be sent an `abort()` command, which hopefully will make them `Idle`