# Who's who
## Planner
The Planner is a piece of GUI software that manages observation plans.  Through it one can add, modify or delete observation plans.

We will start with manually created plans (see [ObservationPlans](observation_plan)) 

## `SafetyMonitor`
A MATLAB object that at any given time supplies:
* An `IsSafe` boolean property reflecting whether it is currently safe to operate the observatory.  It incorporates the following sources:
  * Weather sensors
  * Safety sensors (door is open, there are people in the enclosure, lights are on, etc.)
  * Sun altitude, calculated
  * Human intervention.  Allows a human to intervene and prevent observations.  Usually for maintenance or unforeseen reasons.

The `SafetyMonitor` integrates its sources over time:
* `IsSafe` starts up as **`false`** and becomes true only when all the sources are _safe_
* `IsSafe` becomes **`false`** as soon as any of the sources becomes _unsafe_
* `IsSafe` turns to **`true`** from **`false`** only after ALL the sources have been _safe_ for a pre-defined period of time (e.g. 10 minutes).  This prevents jitter (e.g. be _safe_ only after the wind speed was below limit for 10 minutes)

The `SafetyMonitor` also provides a `Reasons` property (list-of-strings).  It details why the `IsSafe` property is **`false`**.  It is empty when `IsSafe` is **`true`**.

## Scheduler
The scheduler is a long lived (never ending) process that:
* Monitors the [SafetyMonitor](OCS#safetymonitor)
* Initiates:
  * `ObservingSession.Start` (according to `SafetyMonitor.IsSafe`).  This may occur a few times per night, according to weather fluctuations.
    * `Enclosure.Open`
    * `SuperUnit(AllUnits).TakeFlats` (at specific sun altitude, if weather permits, otherwise no flats)
  * `ObservingSession.End` (either due to bad weather or sun-altitude)
    * `ObservingSession.Abort`
    * `Enclosure.Close`
* Schedules observations.  The Scheduler will periodically (every minute ?!?):
  * Look for `ObservationPlans` (in the `Plans/Submitted` folder) that can be scheduled at this point-in-time:
    * The plan's `Constrains` should be met during the whole run.  Specifically the `AirMass` and the `Horizon` limitations.
    * TBD: Can we implement a `BestEffort` policy?  The target's AirMass or `Horizon` requirements will only be met for a fraction of the total required exposure time (what fraction?  is %50 relevants), should we schedule the target?
  * For each of the selected candidates, the `Scheduler` will create an `OCS` object and give it:
    * The `ObservationPlan`
    * The resources that have been allocated (units and OTAs).  An `ObservationPlan` can either ask for specific units and telescopes or just specify the amount and type of resources (e.g. parallel or open mounts) and let the scheduler allocate them according to availability
  
## The `OCS` (ObservatoryControlSubsystem) object
* Gets an `ObservationPlan` and a list of controlled-units from the Scheduler
* Creates and uses a `SuperUnit` object to communicate with the controlled-units.
* Sequentially performs the steps in the `ObservationPlan` and records them in the LAST database (to allow continuation of interrupted `ObservationPlans` at a later time)
* Uses the `SuperUnit` to:
  * Monitor the controlled-units' status.
  * If all the controlled-units are ready, initiate the next step in the Observation Plan
  * If any of the resources are not ready (mount, focuser(s), camera(s)) decide whether to abort the Observation Plan or keep going
* A successfully completed `ObservationPlan` will be moved to the `Plans/Completed` folder
* A failed `ObservationPlan` will be moved to the `Plans/Failed` folder

## The `SuperUnit`
This MATLAB object performs the actual communications with one or more units.

It implements the [Unit Api](units#api) logics (same Properties and Methods).  It:
* Gets a list of controlled-units as arguments to the Constructor
* Opens communication channels to all the controlled-units
* Gets a `Status` from each and every controlled-unit and decides:
  * Which of the controlled-units is alive/dead
  * On which of the two computers (East or West) is the mount controller connected.  The `SuperUnit` can prefer to perform mount-related communications with that specific computer.
  * Which of the configured resources (cameras and focusers) were actually detected
* Implements the Resources Availability Policy.
* Dispatches Property and Method calls to the controlled-units (preferably in a parallel, non-blocking manner)
* When asked to get the status of the controlled units it returns a combined status that reflects the super-unit's capability to accept tasks (according to the Resource Availability Policy)

## The Resource Availability Policy
Lots of:
* Arms waving
* Wishful thinking
* Hopes that someone else will do it

Basically a policy for an automatic decision on whether the current `ObservationPlan` step can be performed with the currently available resources.

