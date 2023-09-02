# Units

The **LAST** project employs any given number of **LAST** Stations located at a **LAST** Node (location)

Every **LAST** Station includes the following `Equipment` elements:
* Two peer computers (Eastern and Western) with CPUs, memories, USB and serial ports, network cards, etc.  The computers' hostnames are standardized as
**`last<unit-id><unit-side>`** where:
  * **`<unit-id>`** is a two digit, zero left-padded, decimal value of the unit ID [1..12]
  * **`<unit-id>`** is either **`e`** (east) or **`w`** (west)
* Two IP controlled Power Switches.  Their hostnames are **`pswitch<unit-id><unit-side>`**, similar to the computers' hostnames.
* Four OTAs (Optical Tube Assemblies)
* Four computer-controlled focuser/camera pairs (one pair per OTA, two pairs per computer)

A `Unit` is a logical, software-based entity, that:
* Exists on each of the two computers and provides transparent access to the equipment elements on the peer computer.  This particularly means that one can programatically access the cameras and focusers on the East side computer via the unit object on the West side computer (and vice-versa).
* Manages the various `Equipment` components of a **LAST** station
* Provides programatic Properties and Methods as defined by the `UnitApi` (see below)

## The `UnitApi`

### Configuration

A `Unit`'s configuration is spread-out in its separate equipments' configuration files.  We acknowledge the following configuration elements:
* `Unit.numOTAs`: integer.  Number of OTAs on this unit.  If not specified should be taken from the current Project's configuration.
* `Mount.Separation`:  Either **`Parallel`** or **`Open`**
* `Mount.MinAltitude`: Degrees.  The lowest the mount can go before its field of view get obstructed by something (walls, other equipment, etc).  We actually need an horizon curve (dependent on azimuth), but that's harder (or is it?)
* `Mount.Parking.Ha`: Degrees
* `Mount.Parking.Dec`: Degrees
* `Camera.Default.SetPoint`: decimal Centigrades.  Default SetPoint.
* `Camera[i].SetPoint`: decimal Centigrades.  Camera-specific setPoint.

### UnitActivities
These are a pre-defined set of long-running unit procedures.  Each has:
* A StartTime
* A well-defined EndCondition.  Once the activity is started the EndCondition is periodically checked.  As soon as the EndCondition becomes **`true`**, the activity is ended.  The StartActivity and EndActivity events are recorded to the database.
* An EndTime

The currently defined UnitActivities are:
* `UnitActivity.Idle`: no other UnitActivity is in progress
* `UnitActivity.StartUp`: Started by `Unit.startUp()`.  Active while any of the controlled-subsystems is working on its `startUp()` procedure
* `UnitActivity.ShutDown`: Started by `Unit.shutDown()`. Active while any of the controlled-subsystems is working on its `shutDown()` procedure
* `UnitActivity.TakingFlats`: Started by `Unit.takeFlats()`.
* `UnitActivity.Exposing`: Started by `Unit.expose()`
* `UnitActivity.Aborting`: Started by `Unit.abort()`
* `UnitActivity.MovingToTarget`: Started by `Unit.goTo()`
* `UnitActivity.Parking`: Started by `Unit.park()`

### Constructor
```matlab
methods
  function Obj = Unit()
    Obj.config = readConfiguration();
    Obj.Mount = Mount();
    for i = 1:Obj.config.numOTAs
      Obj.Focuser(i) = Focuser(i);
      Obj.Camera(i) = Camera(i);
    end
  end
end
```

### Status

```matlab
classdef UnitStatus
  properties
    Ready         logical
    WhyNotReady   strings[]
    Activities    UnitActivity[]
    MountStatus   MountStatus
    FocuserStatus FocuserStatus[numOTAs]
    CameraStatus  CameraStatus[numOTAs]
  end
end

classdef MountStatus
  properties
    Ready         logical
    WhyNotReady   strings[]
    Activities    MountActivity[]
  end
end

classdef FocuserStatus
  properties
    Ready         logical
    WhyNotReady   strings[]
    Activities    FocuserActivity[]
  end
end

classdef CameraStatus
  properties
    Ready         logical
    WhyNotReady   strings[]
    Activities    CameraActivity[]
  end
end
```

### StartUp
```matlab
methods
  function startUp(Obj)
    arguments
      Obj
    end
    Obj.startActivity(UnitActivity.StartingUp);
  end
end
```

### ShutDown
```matlab
methods
  function shutDown(Obj)
    arguments
      Obj
    end
    Obj.startActivity(UnitActivity.ShutingDown);
  end
end
```

### Abort
Aborts any on-going activities.  Returns the unit to the **`Ready`** state
```matlab
methods
  function abort(Obj)
    arguments
      Obj
    end
    Obj.startActivity(UnitActivity.Aborting);
  end
end
```

### TakeFlats
```matlab
methods
  function takeFlats(Obj, Args)
    arguments
      Obj
      Args.???
    end
    Obj.startActivity(UnitActivity.TakingFlats);
  end
end
```

### Expose
```matlab
methods
  function expose(Obj, Duration)
    arguments
      Obj
      Args.Duration duration
    end
    Obj.startActivity(UnitActivity.Exposing);
  end
end
```

### Autofocus
```matlab
methods
  function autofocus(Obj, Duration)
    arguments
      Obj
      Args.Duration duration
    end
    Obj.startActivity(UnitActivity.AutoFocusing);
  end
end
```

### GoTo
```matlab
methods
  function goTo(Obj, Args)
    arguments
      Obj
      Args.Ra decimal
      Args.Dec decimal
    end
    Obj.startActivity(UnitActivity.MovingToTarget);
  end
end
```

### Park
```matlab
methods
  function park(Obj)
    arguments
      Obj
    end
    Obj.startActivity(UnitActivity.Parking);
  end
end
```

