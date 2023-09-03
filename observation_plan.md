# Observation Plans

An `ObservationPlan` is a text file (YAML) that describes one scientific target for the **LAST** project.

The plan will be initially be hand-written.  In the future we may have a graphical utility to assist.

We will have a `PlanChecker` utily that checks a plan and suggests a list of items that need to be fixed.

The `PlanChecker` can be used:
* Manually by the plan developer to validate the plan during interactive development
* Automatically by the `Scheduler` to decide if to consider scheduling the plan at all.

We will have a template which can be copied and modified.  ALL the fields in the template will be fully commented.

NOTES:
* Lines can be totally commented out.
* Missing (or commented-out) fields are ignored by the decision algorithm
* Fields designated as MANDATORY must be provided (with valid values) otherwise the `PlanChecker` will reject the plan 

## Template

```yml
Plan:
  Name:              "string"                 # [MANDATORY]
  Description:       "string"                 # [MANDATORY]
  Owner:             "Name Surname <user@some.where>"

#
# The 'Constraints' section defines all the parameters to consider when scheduling this plan
# It is mainly used by the Scheduler software
#
Constraints:
  AirMass:
    Minimum:           decimal                 # [OPTIONAL] (default: 1)
    Maximum:           decimal                 # [OPTIONAL] (default: 2.5)
  MinimalMoonDistance: decimal                 # [OPTIONAL] (default: None)  
  OTAArangement:       ("parallel"|"open")     # [MANDATORY] (no-default)

# The plan must contain at least one target, no upper limit on the amount
Targets:
  - Target1:
      Name:            "string"                # [MANDATORY]

      #
      # Units selection
      #
      # If a MandatoryList of units is specified, the plan will be scheduled if-and-only-if
      #  the specified units are available.
      # Else (no `Mandatory` list was specified)
      #  If an OptimalAmount of units (any of them) are available, schedule the plan
      #  Else, if a MinimalAmount of units (any of them) are available, schedule the plan
      # Else, don't schedule the plan
      #

      Units:
        MandatoryList: [list of units]
        OptimalAmount: integer                 # The optimal number of required units
        MinimalAmount: integer                 # [OPTIONAL] The minimal number of required units

      Coordinates:
        RA:            sexagesimal or decimal  # [MANDATORY]
        DEC:           sexagesimal or decimal  # [MANDATORY]

      Cameras:
        Use:           1,2,3,4                 # [OPTIONAL] Comma separated list of cameras to use (default: all four)
        CenterOn:      [1..4]                  # [OPTIONAL] The camera to center on (default: 1, TBD: open or parallel modes)

      Exposure:
        Time:          decimal                 # [OPTIONAL] seconds (default: 20)
        Number:        integer                 # [OPTIONAL] Number of exposures needed for this target (default: 20)
        Cycles:        integer                 # [OPTIONAL] How many times to return to this target (default: 1, "Inf" for infinity)

      When:
        Start:         datetime                # [OPTIONAL] (default: any-time)
        Stop:          datetime                # [OPTIONAL] (default: any-time)

      #
      # If TotalExposure.Minimum is specified it obsoletes Exposure.Number and Exposure.Cycles.  It specifies the minimal accumulated 
      # exposure time required by this target, Exposure.Time per exposure.
      #
      TotalExposure:
        Minimum:       duration
        Maximum:       duration
```