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
* **_MUST_** use the **SAME** name-to-value convention in both languages.  When the `camera` driver (matlab) reports that the activity `CameraActivities.WarmingUp` (`(1 << 4)`) is active, the `unit` **MUST** understand the very same thing.