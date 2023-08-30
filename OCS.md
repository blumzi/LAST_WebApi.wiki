# Roles
## Planner
The planner is a piece of GUI software that manages observation plans.  Through it one can add, modify or delete observation plans.  We will start with manually created plans (see below Observation Plans Format) 
## Scheduler
The scheduler is a long lived (never ending) piece of software that:
* Monitors:
  * Weather conditions
  * Time-of-day
  * Sun altitude
* Initiates:
  * Start of observing session (according to weather conditions and/or sun-altitude).  This may occur a few times per night, according to weather fluctuations.
    * Open the enclosure
    * Take flats (at specific sun altitude, if weather permits, otherwise no flats)
  * End of observing session (either due to bad weather or sun-altitude)
    * Abort running observations
    * Close enclosure
* Schedules observations.  The Scheduler will periodically (every minute ?!?):
  * Look for Observation Plans that can be scheduled according to their Constraints.
  * For each of the selected candidates, the Scheduler will create an OCS object and give it:
    * The Observation Plan
    * The resources that have been allocated (units and telescopes).  An Observation Plan can either ask for specific units and telescopes or just specify the amount and type of resources (e.g. parallel or open mounts) and let the scheduler allocate them according to availability
  
## The OCS (Observatory Control Subsystem) object
* Gets an Observation Plan and a list of resources from the Scheduler
* Creates and uses a SuperUnit object to communicate with the allocated units.
* Sequentially performs the steps in the Observation Plan and records them in the LAST database.  This will allow continuation of interrupted Observation Plans at a further time.
* Uses the SuperUnit to:
  * Monitor the units' status.
  * If all the units are ready, initiate the next step in the Observation Plan
  * If any of the resources are not ready (mount, focuser(s), camera(s)) decide whether to abort the Observation Plan or keep going

## The SuperUnit
This object performs the actual communications with one or more units